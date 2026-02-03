# 10 — 准入控制

> 准入控制是 API Server 请求处理链中的最后一道关卡，在对象持久化到 etcd 之前对其进行变更和验证。

**源码位置**：`staging/src/k8s.io/apiserver/pkg/admission/`

---

## 准入控制的位置

```
请求 → 认证 → 授权 → 准入控制 → 持久化
                       │
                       ├── Mutation Phase（变更阶段）
                       │   修改对象（注入 sidecar、添加默认值等）
                       │
                       └── Validation Phase（验证阶段）
                           只读检查（配额、策略等）
```

---

## 核心接口

**文件**：`interfaces.go`

### 基础接口（`interfaces.go:123-127`）

```go
type Interface interface {
    Handles(operation Operation) bool  // 是否处理此操作
}
```

### 变更接口（`interfaces.go:129-135`）

```go
type MutationInterface interface {
    Interface
    Admit(ctx context.Context, a Attributes, o ObjectInterfaces) error
}
```

### 验证接口（`interfaces.go:137-144`）

```go
type ValidationInterface interface {
    Interface
    Validate(ctx context.Context, a Attributes, o ObjectInterfaces) error
}
```

### 准入属性（`interfaces.go:31-77`）

```go
type Attributes interface {
    GetName() string                      // 对象名称
    GetNamespace() string                 // 命名空间
    GetResource() schema.GroupVersionResource // 资源类型
    GetOperation() Operation              // CREATE/UPDATE/DELETE/CONNECT
    GetObject() runtime.Object            // 新对象
    GetOldObject() runtime.Object         // 旧对象（UPDATE/DELETE）
    GetUserInfo() user.Info               // 请求者信息
    IsDryRun() bool                       // 是否 dry-run
}
```

### 操作类型

```go
const (
    Create  Operation = "CREATE"
    Update  Operation = "UPDATE"
    Delete  Operation = "DELETE"
    Connect Operation = "CONNECT"
)
```

---

## 准入链

**文件**：`chain.go`

```go
type chainAdmissionHandler []Interface

// Admit — 变更阶段（顺序执行，任一失败则终止）
func (admissionHandler chainAdmissionHandler) Admit(ctx, a, o) error {
    for _, handler := range admissionHandler {
        if !handler.Handles(a.GetOperation()) { continue }
        if mutator, ok := handler.(MutationInterface); ok {
            err := mutator.Admit(ctx, a, o)
            if err != nil { return err }  // 失败即停
        }
    }
    return nil
}

// Validate — 验证阶段（顺序执行，任一失败则终止）
func (admissionHandler chainAdmissionHandler) Validate(ctx, a, o) error {
    for _, handler := range admissionHandler {
        if !handler.Handles(a.GetOperation()) { continue }
        if validator, ok := handler.(ValidationInterface); ok {
            err := validator.Validate(ctx, a, o)
            if err != nil { return err }  // 失败即停
        }
    }
    return nil
}
```

---

## 内置准入插件

**位置**：`staging/src/k8s.io/apiserver/pkg/admission/plugin/`

| 插件 | 类型 | 说明 |
|------|------|------|
| NamespaceLifecycle | Admit+Validate | 防止在删除中的命名空间创建资源 |
| ResourceQuota | Validate | 检查资源配额 |
| ValidatingAdmissionPolicy | Validate | CEL 表达式验证策略 |
| MutatingAdmissionPolicy | Admit | CEL 表达式变更策略 |
| Webhook | Admit/Validate | 调用外部 Webhook |

### NamespaceLifecycle 示例（`namespace/lifecycle/admission.go`）

```go
type Lifecycle struct {
    *admission.Handler
    client             kubernetes.Interface
    immortalNamespaces sets.String  // 不可删除的命名空间
    namespaceLister    corelisters.NamespaceLister
}

func (l *Lifecycle) Admit(ctx, a, o) error {
    // 禁止删除永久命名空间（default, kube-system, kube-public）
    if a.GetOperation() == admission.Delete &&
       a.GetKind().GroupKind() == v1.SchemeGroupVersion.WithKind("Namespace").GroupKind() &&
       l.immortalNamespaces.Has(a.GetName()) {
        return errors.NewForbidden(...)
    }
    // 禁止在正在删除的命名空间中创建资源
    // ...
}
```

---

## Webhook 准入控制

Webhook 允许通过 HTTP 调用外部服务来做准入控制：

### MutatingWebhookConfiguration

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingWebhookConfiguration
metadata:
  name: my-mutating-webhook
webhooks:
  - name: my-webhook.example.com
    clientConfig:
      service:
        name: my-webhook-service
        namespace: default
        path: "/mutate"
      caBundle: <base64-encoded-ca>
    rules:
      - operations: ["CREATE"]
        apiGroups: [""]
        apiVersions: ["v1"]
        resources: ["pods"]
    failurePolicy: Fail  # 或 Ignore
    sideEffects: None
```

### ValidatingWebhookConfiguration

类似 MutatingWebhookConfiguration，但只能拒绝请求，不能修改对象。

---

## Pod 安全准入（Pod Security Admission）

**位置**：`staging/src/k8s.io/pod-security-admission/`

替代已废弃的 PodSecurityPolicy，通过命名空间标签强制执行安全策略：

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: my-namespace
  labels:
    pod-security.kubernetes.io/enforce: restricted  # 强制
    pod-security.kubernetes.io/audit: restricted     # 审计
    pod-security.kubernetes.io/warn: restricted      # 警告
```

三个安全级别：
| 级别 | 说明 |
|------|------|
| `privileged` | 无限制 |
| `baseline` | 禁止已知的特权提升 |
| `restricted` | 严格限制（最佳实践） |

### 核心实现（`admission/admission.go:51-73`）

```go
type Admission struct {
    Configuration    *admissionapi.PodSecurityConfiguration
    Evaluator        policy.Evaluator
    PodSpecExtractor PodSpecExtractor  // 从各种资源中提取 PodSpec
    NamespaceGetter  NamespaceGetter
}
```

PodSpecExtractor 支持从以下资源中提取 PodSpec：
- Pod, PodTemplate
- Deployment, ReplicaSet, StatefulSet, DaemonSet
- Job, CronJob
- ReplicationController

---

## 编写自定义准入插件

参考 `staging/src/k8s.io/sample-apiserver/pkg/admission/plugin/banflunder/admission.go`：

```go
// 1. 注册插件
func Register(plugins *admission.Plugins) {
    plugins.Register("BanFlunder", func(config io.Reader) (admission.Interface, error) {
        return New()
    })
}

// 2. 定义结构体
type DisallowFlunder struct {
    *admission.Handler                    // 嵌入基础 Handler
    lister listers.FischerLister          // 本地缓存
}

// 3. 实现 Admit 方法
func (d *DisallowFlunder) Admit(ctx, a, o) error {
    if a.GetKind().GroupKind() != wardle.Kind("Flunder") {
        return nil  // 不关心的资源，直接放行
    }
    // 业务逻辑检查...
    return nil  // 或返回 errors.NewForbidden(...)
}

// 4. 实现初始化验证
func (d *DisallowFlunder) ValidateInitialization() error {
    if d.lister == nil {
        return fmt.Errorf("missing lister")
    }
    return nil
}
```

---

## 下一步

建议阅读 [11 — API 扩展机制](11-api-extension.md)，了解 CRD 和 API 聚合。
