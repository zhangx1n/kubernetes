# 11 — API 扩展机制

> K8s 提供两种方式扩展 API：CRD（CustomResourceDefinition）和 API 聚合（APIService）。

---

## 两种扩展方式对比

| 特性 | CRD | API 聚合 |
|------|-----|----------|
| 复杂度 | 低 | 高 |
| 需要编写代码 | 否（只需 YAML） | 是（完整 API Server） |
| 存储 | 使用 K8s etcd | 自定义后端 |
| 验证 | OpenAPI Schema / Webhook | 自定义代码 |
| 子资源 | status, scale | 完全自定义 |
| 版本转换 | Webhook Conversion | 代码内转换 |
| 适用场景 | 大部分场景 | 需要自定义存储或复杂逻辑 |

---

## 1. CRD — CustomResourceDefinition

**源码位置**：`staging/src/k8s.io/apiextensions-apiserver/`

### CRD 类型定义（`pkg/apis/apiextensions/types.go`）

```go
type CustomResourceDefinition struct {
    metav1.TypeMeta
    metav1.ObjectMeta
    Spec   CustomResourceDefinitionSpec
    Status CustomResourceDefinitionStatus
}

type CustomResourceDefinitionSpec struct {
    Group      string                              // API 组
    Names      CustomResourceDefinitionNames       // Kind/Plural/Singular
    Scope      ResourceScope                       // Cluster 或 Namespaced
    Versions   []CustomResourceDefinitionVersion   // 版本列表
    Conversion *CustomResourceConversion           // 版本转换配置
}
```

### CRD 示例

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: foos.samplecontroller.k8s.io
spec:
  group: samplecontroller.k8s.io
  names:
    kind: Foo
    plural: foos
    singular: foo
    shortNames: [fo]
  scope: Namespaced
  versions:
    - name: v1alpha1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                deploymentName:
                  type: string
                replicas:
                  type: integer
```

### CRD 控制器

**Establishing Controller**（`pkg/controller/establish/`）：
- 当 CRD 被创建时，将其标记为 Established
- 使 API Server 开始为该资源提供服务

**Finalizer Controller**（`pkg/controller/finalizer/`）：
- 当 CRD 被删除时，先清理所有该类型的自定义资源
- 移除 finalizer 后完成删除

### CRD 存储（`pkg/registry/customresource/etcd.go`）

```go
type CustomResourceStorage struct {
    CustomResource *REST       // 主资源
    Status         *StatusREST // /status 子资源
    Scale          *ScaleREST  // /scale 子资源
}

// 使用 Unstructured 存储（不需要 Go struct）
func NewStorage(...) (CustomResourceStorage, error) {
    store := &genericregistry.Store{
        NewFunc: func() runtime.Object {
            ret := &unstructured.Unstructured{}
            ret.SetGroupVersionKind(kind)
            return ret
        },
        // ...
    }
}
```

---

## 2. API 聚合（APIService）

**源码位置**：`staging/src/k8s.io/kube-aggregator/`

### APIService 类型定义（`pkg/apis/apiregistration/types.go`）

```go
type APIService struct {
    metav1.TypeMeta
    metav1.ObjectMeta
    Spec   APIServiceSpec
    Status APIServiceStatus
}

type APIServiceSpec struct {
    Service              *ServiceReference // 后端服务引用
    Group                string            // API 组
    Version              string            // 版本
    InsecureSkipTLSVerify bool             // 跳过 TLS 验证
    CABundle             []byte            // CA 证书
    GroupPriorityMinimum int32             // 组优先级
    VersionPriority      int32             // 版本优先级
}

type ServiceReference struct {
    Namespace string
    Name      string
    Port      int32
}
```

### 工作原理

```
客户端 → kube-apiserver (Aggregator)
              │
              ├── 内置 API？→ KubeAPI Server 处理
              │
              ├── CRD？→ API Extensions Server 处理
              │
              └── APIService 指向外部？→ 代理到外部 API Server
                                              │
                                              └── 你的 API Server
```

### AutoRegister Controller（`pkg/controllers/autoregister/`）

```go
type autoRegisterController struct {
    apiServiceLister  listers.APIServiceLister
    apiServiceClient  apiregistrationclient.APIServicesGetter
    apiServicesToSync map[string]*v1.APIService
    queue             workqueue.TypedRateLimitingInterface[string]
}
```

自动注册控制器确保所有内置 API 组都有对应的 APIService。

---

## 3. sample-apiserver — 自定义 API Server 示例

**源码位置**：`staging/src/k8s.io/sample-apiserver/`

### 入口（`main.go`）

```go
func main() {
    ctx := genericapiserver.SetupSignalContext()
    options := server.NewWardleServerOptions(os.Stdout, os.Stderr)
    cmd := server.NewCommandStartWardleServer(ctx, options, false)
    code := cli.Run(cmd)
    os.Exit(code)
}
```

### 服务器选项（`pkg/cmd/server/start.go:53-64`）

```go
type WardleServerOptions struct {
    RecommendedOptions *genericoptions.RecommendedOptions
    SharedInformerFactory informers.SharedInformerFactory
}
```

### 关键步骤

1. **定义 API 类型**（Go struct + 注册到 Scheme）
2. **实现 REST 存储**（实现 `rest.Storage` 接口）
3. **创建 GenericAPIServer**（复用 apiserver 框架）
4. **注册 API Group**（`server.InstallAPIGroups()`）
5. **注册为 APIService**（让 kube-apiserver 代理到你的服务）

### 自定义准入插件

sample-apiserver 还展示了如何写自定义准入插件（BanFlunder）：

```go
type DisallowFlunder struct {
    *admission.Handler
    lister listers.FischerLister
}

func (d *DisallowFlunder) Admit(ctx, a, o) error {
    // 根据 Fischer 资源的配置，禁止创建特定名称的 Flunder
    fischers, _ := d.lister.List(labels.Everything())
    for _, fischer := range fischers {
        for _, disallowed := range fischer.DisallowedFlunders {
            if flunderName == disallowed {
                return errors.NewForbidden(...)
            }
        }
    }
    return nil
}
```

---

## 4. sample-controller — 完整的控制器示例

**源码位置**：`staging/src/k8s.io/sample-controller/`

这是一个完整的自定义控制器示例，配合 CRD 使用：
- 定义了 `Foo` CRD
- 当 Foo 创建时，自动创建对应的 Deployment
- 当 Foo 更新时，更新 Deployment 的副本数
- 使用完整的 Informer + WorkQueue 模式

详见 [09 — 控制器模式精读](09-controller-pattern.md)。

---

## CRD vs API 聚合：选择指南

```
你需要自定义 API 吗？
  │
  ├── 需要自定义存储后端（非 etcd）？
  │     → API 聚合
  │
  ├── 需要支持 protobuf 协议？
  │     → API 聚合
  │
  ├── 需要复杂的子资源或特殊 HTTP 行为？
  │     → API 聚合
  │
  └── 其他情况
        → CRD（更简单、推荐）
```

---

## 下一步

建议阅读 [12 — 代码生成](12-code-generation.md)，了解 K8s 如何自动生成大量样板代码。
