# 03 — API 资源类型定义

> 理解 K8s 中 Pod、Deployment、Service 等核心资源的 Go struct 定义。

**源码位置**：`staging/src/k8s.io/api/`

---

## K8s 对象的统一模式

每个 K8s API 对象都遵循相同的 Spec/Status 模式：

```go
type Xxx struct {
    metav1.TypeMeta   `json:",inline"`      // apiVersion + kind
    metav1.ObjectMeta `json:"metadata"`     // name, namespace, labels ...
    Spec              XxxSpec   `json:"spec"`    // 期望状态
    Status            XxxStatus `json:"status"`  // 实际状态
}
```

- **Spec** = 用户声明「我希望系统是什么样」
- **Status** = 系统报告「实际是什么样」
- 控制器的工作就是让 Status 趋近于 Spec

---

## 1. Pod — 最基本的调度和执行单元

**文件**：`core/v1/types.go:5467-5486`

```go
type Pod struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`
    Spec              PodSpec   `json:"spec,omitempty"`
    Status            PodStatus `json:"status,omitempty"`
}
```

### PodSpec（`core/v1/types.go:4121-4220`）

```go
type PodSpec struct {
    Volumes                       []Volume                // 卷声明
    InitContainers                []Container             // 初始化容器（按序执行）
    Containers                    []Container             // 应用容器（并行运行）
    EphemeralContainers           []EphemeralContainer    // 临时容器（调试用）
    RestartPolicy                 RestartPolicy           // 重启策略: Always/OnFailure/Never
    TerminationGracePeriodSeconds *int64                  // 优雅终止等待（默认 30s）
    ActiveDeadlineSeconds         *int64                  // Pod 最大运行时间
    DNSPolicy                     DNSPolicy               // DNS 策略
    NodeSelector                  map[string]string       // 节点选择器
    ServiceAccountName            string                  // 使用的 ServiceAccount
    NodeName                      string                  // 调度结果：分配到哪个节点
    SchedulerName                 string                  // 使用哪个调度器
    Tolerations                   []Toleration            // 容忍（配合 Taint 使用）
    Affinity                      *Affinity               // 亲和性规则
    TopologySpreadConstraints     []TopologySpreadConstraint // 拓扑分布约束
    // ... 更多字段
}
```

### Container（`core/v1/types.go:2899-2960`）

```go
type Container struct {
    Name            string                  // 容器名称
    Image           string                  // 镜像地址
    Command         []string                // 入口命令（覆盖 ENTRYPOINT）
    Args            []string                // 参数（覆盖 CMD）
    WorkingDir      string                  // 工作目录
    Ports           []ContainerPort         // 暴露的端口
    EnvFrom         []EnvFromSource         // 批量环境变量来源
    Env             []EnvVar                // 环境变量
    Resources       ResourceRequirements    // 资源请求/限制
    VolumeMounts    []VolumeMount           // 卷挂载
    LivenessProbe   *Probe                  // 存活探针
    ReadinessProbe  *Probe                  // 就绪探针
    StartupProbe    *Probe                  // 启动探针
    ImagePullPolicy PullPolicy              // 镜像拉取策略
    SecurityContext *SecurityContext         // 安全上下文
}
```

---

## 2. Deployment — 声明式应用部署

**文件**：`apps/v1/types.go:362-418`

```go
type Deployment struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`
    Spec              DeploymentSpec   `json:"spec,omitempty"`
    Status            DeploymentStatus `json:"status,omitempty"`
}

type DeploymentSpec struct {
    Replicas             *int32               // 期望副本数（默认 1）
    Selector             *metav1.LabelSelector // Pod 选择器
    Template             v1.PodTemplateSpec   // Pod 模板
    Strategy             DeploymentStrategy   // 更新策略
    MinReadySeconds      int32                // Pod 就绪最短时间
    RevisionHistoryLimit *int32               // 保留的历史版本数（默认 10）
    Paused               bool                 // 是否暂停
}
```

### 更新策略

```go
type DeploymentStrategy struct {
    Type          DeploymentStrategyType // Recreate 或 RollingUpdate
    RollingUpdate *RollingUpdateDeployment
}

type RollingUpdateDeployment struct {
    MaxUnavailable *intstr.IntOrString // 最大不可用数（如 "25%"）
    MaxSurge       *intstr.IntOrString // 最大超出数（如 "25%"）
}
```

### 所有权链

```
Deployment
  └─ OwnerReference → ReplicaSet
                        └─ OwnerReference → Pod
```

---

## 3. Service — 服务发现和负载均衡

**文件**：`core/v1/types.go:6255-6273`

```go
type Service struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`
    Spec              ServiceSpec   `json:"spec,omitempty"`
    Status            ServiceStatus `json:"status,omitempty"`
}
```

### ServiceSpec（`core/v1/types.go:5937-5996`）

```go
type ServiceSpec struct {
    Ports       []ServicePort         // 暴露的端口列表
    Selector    map[string]string     // 通过标签选择后端 Pod
    ClusterIP   string                // 集群内 IP
    ClusterIPs  []string              // 集群内 IP 列表（双栈）
    Type        ServiceType           // ClusterIP/NodePort/LoadBalancer/ExternalName
    ExternalIPs []string              // 外部 IP
    // ... 更多字段
}
```

| 类型 | 说明 |
|------|------|
| `ClusterIP` | 集群内部 IP（默认） |
| `NodePort` | 在每个节点上暴露端口 |
| `LoadBalancer` | 通过云提供商创建外部负载均衡器 |
| `ExternalName` | CNAME 映射到外部服务 |

---

## 4. StatefulSet — 有状态应用

**文件**：`apps/v1/types.go:49-64, 186-235`

```go
type StatefulSetSpec struct {
    Replicas             *int32                       // 副本数
    Selector             *metav1.LabelSelector        // Pod 选择器
    Template             v1.PodTemplateSpec           // Pod 模板
    VolumeClaimTemplates []v1.PersistentVolumeClaim   // 持久卷声明模板
    ServiceName          string                       // 管理此 StatefulSet 的 Headless Service
    PodManagementPolicy  PodManagementPolicyType      // OrderedReady 或 Parallel
}
```

StatefulSet 的特殊之处：
- Pod 有稳定的网络标识（`{name}-0`, `{name}-1`, ...）
- 每个 Pod 有独立的持久存储
- 有序部署和终止

---

## 5. Job 和 CronJob — 批处理任务

**文件**：`batch/v1/types.go:69-85, 303-362, 680-696`

```go
type JobSpec struct {
    Parallelism           *int32             // 并行度
    Completions           *int32             // 需要完成的 Pod 数
    ActiveDeadlineSeconds *int64             // 最长运行时间
    BackoffLimit          *int32             // 失败重试次数（默认 6）
    PodFailurePolicy      *PodFailurePolicy  // Pod 失败策略
    SuccessPolicy         *SuccessPolicy     // 成功策略
}

type CronJobSpec struct {
    Schedule                   string              // Cron 表达式
    TimeZone                   *string              // 时区
    StartingDeadlineSeconds    *int64               // 错过调度的容忍时间
    ConcurrencyPolicy          ConcurrencyPolicy    // Allow/Forbid/Replace
    JobTemplate                JobTemplateSpec      // Job 模板
    SuccessfulJobsHistoryLimit *int32               // 保留成功 Job 数
    FailedJobsHistoryLimit     *int32               // 保留失败 Job 数
}
```

---

## 6. ConfigMap 和 Secret — 配置管理

**文件**：`core/v1/types.go:8037-8066, 7894-7927`

```go
type ConfigMap struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`
    Immutable         *bool             // 是否不可变
    Data              map[string]string // 文本数据
    BinaryData        map[string][]byte // 二进制数据
}

type Secret struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`
    Immutable         *bool             // 是否不可变
    Data              map[string][]byte // 加密数据（Base64 编码）
    StringData        map[string]string // 明文数据（写入时转为 Data）
    Type              SecretType        // 类型（Opaque/TLS/DockerConfigJson 等）
}

const MaxSecretSize = 1 * 1024 * 1024  // Secret 最大 1MB
```

---

## 7. Ingress 和 NetworkPolicy — 网络

**文件**：`networking/v1/types.go`

```go
type IngressSpec struct {
    IngressClassName *string        // 使用哪个 Ingress 控制器
    DefaultBackend   *IngressBackend // 默认后端
    TLS              []IngressTLS   // TLS 配置
    Rules            []IngressRule  // 路由规则（域名 → 路径 → 服务）
}

type NetworkPolicySpec struct {
    PodSelector metav1.LabelSelector        // 策略应用到哪些 Pod
    Ingress     []NetworkPolicyIngressRule   // 入站规则
    Egress      []NetworkPolicyEgressRule    // 出站规则
    PolicyTypes []PolicyType                 // Ingress / Egress
}
```

---

## 8. 代码生成标签

每个 API 包的 `doc.go` 中都有代码生成标签：

```go
// staging/src/k8s.io/api/core/v1/doc.go

// +k8s:deepcopy-gen=package        // 为包中所有类型生成 DeepCopy
// +k8s:protobuf-gen=package        // 生成 protobuf 序列化
// +k8s:openapi-gen=true            // 生成 OpenAPI 文档
// +k8s:prerelease-lifecycle-gen=true
// +groupName=                       // API Group 名称（核心组为空）

package v1
```

---

## 9. 验证逻辑

每个 API 类型都有对应的验证函数：

**文件**：`pkg/apis/core/validation/validation.go`

```go
// ValidatePodSpec 验证 PodSpec 的合法性（validation.go:4627-4706）
func ValidatePodSpec(spec *core.PodSpec, ...) field.ErrorList {
    allErrs := field.ErrorList{}

    // 验证终止宽限期
    // 验证卷
    // 验证容器列表
    // 验证初始化容器
    // 验证 DNS 策略
    // 验证节点选择器
    // 验证安全上下文
    // 验证亲和性规则
    // 验证拓扑分布约束
    // ... 数十项验证

    return allErrs
}
```

验证函数位于 `pkg/apis/{group}/validation/validation.go`，返回 `field.ErrorList`，指出哪个字段有什么问题。

---

## 10. 内部类型 vs 外部类型

K8s 的 API 类型存在两套定义：

| 位置 | 用途 |
|------|------|
| `staging/src/k8s.io/api/{group}/{version}/` | **外部类型**：JSON tag、protobuf tag，用于序列化/网络传输 |
| `pkg/apis/{group}/` | **内部类型**：无 JSON tag，用于内部处理和验证 |

请求进入 API Server 时：
```
外部类型 (v1) → 反序列化 → 内部类型 → 验证 → 内部类型 → 序列化 → 外部类型 (v1) → 存储
```

转换函数由 `conversion-gen` 自动生成（`zz_generated.conversion.go`）。

---

## 下一步

理解了 API 类型后，建议阅读 [04 — client-go 客户端库与 Informer 机制](04-client-go.md)，了解如何在代码中操作这些对象。
