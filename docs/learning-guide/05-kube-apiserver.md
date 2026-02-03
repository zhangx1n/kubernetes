# 05 — kube-apiserver: API 服务器

> API Server 是 K8s 的大门，所有操作都要经过它。理解请求处理链是理解 K8s 安全和扩展机制的关键。

**源码位置**：
- 入口：`cmd/kube-apiserver/app/server.go`
- 通用框架：`staging/src/k8s.io/apiserver/`
- K8s 特有逻辑：`pkg/controlplane/`、`pkg/registry/`
- 架构文档：`staging/src/k8s.io/apiserver/ARCHITECTURE.md`

---

## 启动流程

```
cmd/kube-apiserver/apiserver.go
  └─ app.NewAPIServerCommand()
       └─ Run()                          // server.go:147-173
            ├─ NewConfig()               // 创建配置
            ├─ config.Complete()         // 补全默认值
            ├─ CreateServerChain()       // 创建三层服务器链
            ├─ server.PrepareRun()       // 准备运行
            └─ prepared.Run(ctx)         // 启动 HTTP 服务
```

### CreateServerChain — 三层服务器（`server.go:175-197`）

```go
func CreateServerChain(config CompletedConfig) (*aggregatorapiserver.APIAggregator, error) {
    // 第三层：处理 404 的兜底
    notFoundHandler := notfoundhandler.New(...)

    // 第二层：API 扩展服务器（处理 CRD）
    apiExtensionsServer, _ := config.ApiExtensions.New(
        genericapiserver.NewEmptyDelegateWithCustomHandler(notFoundHandler))

    // 第一层：核心 API 服务器
    kubeAPIServer, _ := config.KubeAPIs.New(apiExtensionsServer.GenericAPIServer)

    // 第零层：聚合服务器（代理到外部 API Server）
    aggregatorServer, _ := controlplaneapiserver.CreateAggregatorServer(...)

    return aggregatorServer, nil
}
```

请求按以下顺序处理：
```
请求 → Aggregator → KubeAPI → Extensions → 404 NotFound
```

---

## 请求处理链（Handler Chain）

**文件**：`staging/src/k8s.io/apiserver/pkg/server/config.go` `DefaultBuildHandlerChain`（约 `config.go:1015-1097`）

每个请求经过的过滤器链（从外到内执行）：

```
请求到达
  │
  ├── AuditInit              # 初始化审计上下文
  ├── PanicRecovery          # panic 恢复
  ├── RequestInfo            # 解析 URL → namespace/resource/verb
  ├── HTTPLogging            # HTTP 请求日志
  ├── Timeout                # 请求超时控制
  │
  ├── Authentication ★       # 认证：你是谁？
  │   ├── X.509 证书
  │   ├── Bearer Token
  │   ├── OIDC
  │   └── ServiceAccount Token
  │
  ├── CORS                   # 跨域资源共享
  ├── Audit                  # 审计日志
  ├── Impersonation          # 用户模拟
  │
  ├── PriorityAndFairness ★  # 流量控制和优先级
  │
  ├── Authorization ★        # 授权：你能做什么？
  │   ├── RBAC
  │   ├── Node
  │   ├── ABAC
  │   └── Webhook
  │
  └── → REST Handler         # 实际的 API 处理
        │
        ├── Admission ★      # 准入控制
        │   ├── Mutation     # 变更（注入 sidecar 等）
        │   └── Validation   # 验证（合法性检查）
        │
        └── etcd Storage     # 持久化到 etcd
```

---

## 认证（Authentication）

**文件**：`staging/src/k8s.io/apiserver/pkg/authentication/`

```go
// 认证器接口
type Request interface {
    AuthenticateRequest(req *http.Request) (*Response, bool, error)
}

type Response struct {
    User      user.Info  // 认证的用户信息
    Audiences Audiences  // Token 受众
}
```

多个认证器组成联合链，**任意一个成功就通过**（`request/union/union.go`）。

---

## 授权（Authorization）

**文件**：`staging/src/k8s.io/apiserver/pkg/authorization/authorizer/interfaces.go`

```go
type Authorizer interface {
    Authorize(ctx context.Context, a Attributes) (Decision, string, error)
}

type Decision int
const (
    DecisionDeny      Decision = iota  // 拒绝
    DecisionAllow                      // 允许
    DecisionNoOpinion                  // 无意见（交给下一个）
)

// 授权属性
type Attributes interface {
    GetUser() user.Info
    GetVerb() string            // get, list, watch, create, update, delete
    GetNamespace() string
    GetResource() string
    GetName() string
    GetAPIGroup() string
    IsResourceRequest() bool
}
```

多个授权器组成联合链，**Allow 或 Deny 立即返回**，NoOpinion 传递给下一个。

---

## 准入控制（Admission）

**文件**：`staging/src/k8s.io/apiserver/pkg/admission/`

详见 [10 — 准入控制](10-admission-control.md)。

---

## GenericAPIServer — 通用服务器结构

**文件**：`staging/src/k8s.io/apiserver/pkg/server/genericapiserver.go:108-304`

```go
type GenericAPIServer struct {
    // 准入控制
    admissionControl  admission.Interface

    // HTTP 处理
    Handler           *APIServerHandler

    // 安全
    Authorizer        authorizer.Authorizer
    SecureServingInfo *SecureServingInfo

    // 发现
    DiscoveryGroupManager discovery.GroupManager

    // OpenAPI
    OpenAPIVersionedService   *handler.OpenAPIService
    OpenAPIV3VersionedService *handler3.OpenAPIService

    // 生命周期钩子
    postStartHooks   map[string]postStartHookEntry
    preShutdownHooks map[string]preShutdownHookEntry

    // 委托链
    delegationTarget DelegationTarget
}
```

---

## REST 存储接口

**文件**：`staging/src/k8s.io/apiserver/pkg/registry/rest/rest.go`

每个 API 资源都实现一组 REST 接口：

```go
// 基础存储
type Storage interface {
    New() runtime.Object
    Destroy()
}

// 读操作
type Getter interface {
    Get(ctx, name, options) (runtime.Object, error)
}
type Lister interface {
    NewList() runtime.Object
    List(ctx, options) (runtime.Object, error)
}

// 写操作
type Creater interface {
    Create(ctx, obj, createValidation, options) (runtime.Object, error)
}
type GracefulDeleter interface {
    Delete(ctx, name, deleteValidation, options) (runtime.Object, bool, error)
}
```

### Pod 的 REST 存储实现

**文件**：`pkg/registry/core/pod/storage/storage.go:53-67`

```go
type PodStorage struct {
    Pod                 *REST              // 主资源
    Binding             *BindingREST       // /binding 子资源
    Status              *StatusREST        // /status 子资源
    Log                 *podrest.LogREST   // /log 子资源
    Exec                *podrest.ExecREST  // /exec 子资源
    Attach              *podrest.AttachREST // /attach 子资源
    PortForward         *podrest.PortForwardREST // /portforward
    Eviction            *EvictionREST      // /eviction 子资源
    EphemeralContainers *EphemeralContainersREST
}
```

---

## API 资源注册为 HTTP 路由

**文件**：`staging/src/k8s.io/apiserver/pkg/endpoints/installer.go`

```go
type APIInstaller struct {
    group  *APIGroupVersion
    prefix string  // 如 "/apis/apps/v1"
}

// Install 方法将每个资源注册为 HTTP 路由
func (a *APIInstaller) Install() ([]metav1.APIResource, ..., *restful.WebService, ...) {
    ws := a.newWebService()

    // 按字母顺序注册每个资源
    for _, path := range sortedPaths {
        apiResource, _ := a.registerResourceHandlers(path, storage[path], ws)
    }
    return apiResources, ..., ws, ...
}
```

映射关系：
```
GET    /api/v1/pods              → Lister.List()
GET    /api/v1/pods/{name}       → Getter.Get()
POST   /api/v1/pods              → Creater.Create()
PUT    /api/v1/pods/{name}       → Updater.Update()
DELETE /api/v1/pods/{name}       → GracefulDeleter.Delete()
GET    /api/v1/pods?watch=true   → Watcher.Watch()
```

---

## 推荐阅读路线

```
1. cmd/kube-apiserver/apiserver.go          → 入口（几十行）
2. cmd/kube-apiserver/app/server.go         → Run() 和 CreateServerChain()
3. apiserver/ARCHITECTURE.md                → 架构概述
4. apiserver/pkg/server/config.go           → DefaultBuildHandlerChain
5. apiserver/pkg/registry/rest/rest.go      → REST 存储接口
6. pkg/registry/core/pod/storage/storage.go → Pod 存储实现
```

---

## 下一步

理解了 API Server 后，建议阅读 [06 — kube-controller-manager](06-kube-controller-manager.md)，了解控制器如何响应 API Server 的变更。
