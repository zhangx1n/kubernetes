# Kubernetes 源码学习指南

> 面向 K8s 初学者的源码阅读路线图，帮助你从零开始系统地理解 Kubernetes 的设计与实现。

---

## 目录

- [第一阶段：准备工作](#第一阶段准备工作)
- [第二阶段：理解仓库结构](#第二阶段理解仓库结构)
- [第三阶段：核心概念与基础库](#第三阶段核心概念与基础库)
- [第四阶段：按组件深入](#第四阶段按组件深入)
- [第五阶段：控制器模式精读](#第五阶段控制器模式精读)
- [第六阶段：进阶主题](#第六阶段进阶主题)
- [实战练习建议](#实战练习建议)
- [推荐阅读顺序总结](#推荐阅读顺序总结)

---

## 第一阶段：准备工作

### 1.1 前置知识

在阅读源码之前，请确保你对以下内容有基本了解：

- **Go 语言基础**：interface、goroutine、channel、context、struct embedding
- **K8s 使用经验**：能用 kubectl 做基本的 CRUD 操作（创建 Pod、Deployment、Service 等）
- **K8s 架构概念**：了解 Master/Node 架构、etcd 的角色、各组件的职责
- **HTTP/REST API**：理解 RESTful 设计和 HTTP 动词（GET/POST/PUT/DELETE/PATCH）

### 1.2 本地环境搭建

```bash
# 构建所有组件
make

# 只构建某个组件（推荐初学者先从 kubectl 开始）
make WHAT=cmd/kubectl

# 运行单元测试
make test

# 本地启动一个开发集群（不需要 Docker 镜像）
hack/local-up-cluster.sh
```

> **提示**：构建相关文档见 `build/README.md`，开发脚本说明见 `hack/README.md`。

### 1.3 代码导航技巧

- 善用 IDE 的「Go to Definition」和「Find Usages」功能
- K8s 大量使用**代码生成**（deepcopy、client、informer、lister），看到 `zz_generated_*` 文件可以先跳过
- 接口（interface）是理解架构的钥匙——先找接口定义，再看具体实现

---

## 第二阶段：理解仓库结构

### 2.1 顶层目录地图

```
kubernetes/
├── cmd/          # 所有可执行二进制的入口 main.go
├── pkg/          # 核心业务逻辑（内部包，不对外发布）
├── staging/      # 可独立发布的库（client-go, apimachinery 等）
├── api/          # OpenAPI 规范和 API 规则
├── hack/         # 开发辅助脚本（构建、测试、代码生成）
├── build/        # 构建基础设施
├── test/         # 集成测试和 E2E 测试
├── vendor/       # Go 依赖（vendor 模式）
├── plugin/       # 插件基础设施
└── cluster/      # 集群部署脚本
```

### 2.2 最重要的三个目录

| 目录 | 作用 | 学习优先级 |
|------|------|-----------|
| `cmd/` | 各组件的启动入口，可以从这里追踪启动流程 | ⭐⭐⭐⭐⭐ |
| `pkg/` | 核心实现（控制器、调度器、kubelet、API 注册等） | ⭐⭐⭐⭐⭐ |
| `staging/src/k8s.io/` | 独立发布的基础库（client-go、apimachinery） | ⭐⭐⭐⭐⭐ |

### 2.3 cmd/ — 各组件入口

每个组件都遵循相同的模式：`main.go` → `NewXxxCommand()` → `Run()`

| 组件 | 入口文件 | 启动命令构建 |
|------|---------|-------------|
| kube-apiserver | `cmd/kube-apiserver/apiserver.go` | `cmd/kube-apiserver/app/server.go` |
| kube-scheduler | `cmd/kube-scheduler/scheduler.go` | `cmd/kube-scheduler/app/` |
| kube-controller-manager | `cmd/kube-controller-manager/controller-manager.go` | `cmd/kube-controller-manager/app/controllermanager.go` |
| kubelet | `cmd/kubelet/kubelet.go` | `cmd/kubelet/app/` |
| kubectl | `cmd/kubectl/kubectl.go` | `staging/src/k8s.io/kubectl/pkg/cmd/` |
| kube-proxy | `cmd/kube-proxy/proxy.go` | `cmd/kube-proxy/app/` |

> **阅读建议**：先读 `cmd/kube-apiserver/apiserver.go`，只有几十行，能看清启动的骨架。

### 2.4 staging/ — 独立发布的基础库

这些库会被发布为独立的 Go module（如 `k8s.io/client-go`），位于 `staging/src/k8s.io/` 下：

**必读库（按优先级排序）**：

1. **`apimachinery`** — K8s 的类型系统基石（ObjectMeta、TypeMeta、runtime.Object、Scheme）
2. **`api`** — 所有 API 资源的类型定义（Pod、Service、Deployment 的 Go struct）
3. **`client-go`** — Go 客户端库（Informer、Lister、WorkQueue，控制器的基础）
4. **`apiserver`** — 通用 API Server 框架
5. **`code-generator`** — 代码生成工具链

**值得参考的示例**：
- **`sample-controller`** — 完整的控制器示例，**强烈建议作为第一个精读项目**
- **`sample-apiserver`** — 自定义 API Server 的示例

---

## 第三阶段：核心概念与基础库

### 3.1 第一站：apimachinery — 类型系统

**路径**：`staging/src/k8s.io/apimachinery/`

这是 K8s 一切的基础。需要理解以下核心概念：

```
重点文件/目录：
├── pkg/runtime/
│   ├── interfaces.go      # runtime.Object 接口 — 所有 K8s 对象的父接口
│   ├── scheme.go          # Scheme — 类型注册表，核心中的核心
│   └── types.go           # TypeMeta、RawExtension 等基础类型
├── pkg/apis/meta/v1/
│   ├── types.go           # ObjectMeta — 每个 K8s 对象都有的元数据
│   └── objectmeta.go      # ObjectMeta 的方法
├── pkg/api/resource/
│   └── quantity.go        # 资源量的表示（如 "100m", "1Gi"）
└── pkg/watch/
    └── watch.go           # Watch 机制的接口定义
```

**关键概念**：
- **`runtime.Object`**：所有 K8s API 对象都实现这个接口
- **`Scheme`**：类型注册表，负责 Go struct ↔ GVK（Group/Version/Kind）的映射
- **`ObjectMeta`**：每个 K8s 对象的通用元数据（name、namespace、labels、annotations 等）
- **GVK 和 GVR**：Group-Version-Kind（类型标识）和 Group-Version-Resource（API 路径标识）

### 3.2 第二站：api — 资源类型定义

**路径**：`staging/src/k8s.io/api/`

以 Pod 为例，理解一个 API 类型的结构：

```go
// staging/src/k8s.io/api/core/v1/types.go

type Pod struct {
    metav1.TypeMeta   `json:",inline"`      // apiVersion + kind
    metav1.ObjectMeta `json:"metadata"`     // name, namespace, labels ...
    Spec              PodSpec   `json:"spec"`    // 期望状态
    Status            PodStatus `json:"status"`  // 实际状态
}
```

**K8s API 对象的统一模式**：
- `TypeMeta` — 告诉系统「我是什么」
- `ObjectMeta` — 告诉系统「我叫什么、在哪里」
- `Spec` — **期望状态**（用户声明的）
- `Status` — **实际状态**（系统观察到的）

> 这个 Spec/Status 的分离是 K8s 声明式 API 的核心设计。

### 3.3 第三站：client-go — 客户端与控制器基础

**路径**：`staging/src/k8s.io/client-go/`

**架构文档**：先读 `staging/src/k8s.io/client-go/ARCHITECTURE.md`

核心组件的数据流：

```
    API Server
        │
        ▼
    Reflector (List & Watch)
        │
        ▼
    DeltaFIFO (变更队列)
        │
        ▼
    Indexer / Store (本地缓存)
        │
        ▼
    Event Handler (OnAdd/OnUpdate/OnDelete)
        │
        ▼
    WorkQueue (去重的工作队列)
        │
        ▼
    Controller (业务逻辑处理)
```

**重点阅读**：

```
staging/src/k8s.io/client-go/
├── tools/cache/
│   ├── reflector.go        # Reflector：从 API Server List+Watch 数据
│   ├── delta_fifo.go       # DeltaFIFO：变更事件队列
│   ├── store.go            # Store/Indexer：本地缓存接口
│   ├── thread_safe_store.go # 线程安全的存储实现
│   └── controller.go       # 基础 Controller 循环
├── informers/              # SharedInformer 工厂（自动生成的）
├── listers/                # Lister 从本地缓存读取（自动生成的）
├── kubernetes/             # Clientset — 类型安全的客户端（自动生成的）
└── util/workqueue/
    ├── queue.go            # 基础工作队列
    ├── rate_limiting_queue.go  # 限速队列（控制器常用）
    └── delaying_queue.go   # 延迟队列
```

> **核心理念**：Informer 机制让每个控制器在本地缓存维护集群状态的副本，
> 避免每次都请求 API Server，这是 K8s 高可扩展性的关键设计。

---

## 第四阶段：按组件深入

### 4.1 kube-apiserver — API 服务器

**架构文档**：先读 `staging/src/k8s.io/apiserver/ARCHITECTURE.md`

**请求处理链**：

```
客户端请求
  → Authentication（认证：你是谁？）
    → Authorization（授权：你能做什么？）
      → Admission Control（准入控制：变更/验证请求）
        → Validation（校验：请求合法吗？）
          → etcd Storage（持久化存储）
```

**关键源码路径**：

```
# 通用 API Server 框架
staging/src/k8s.io/apiserver/
├── pkg/server/
│   ├── genericapiserver.go  # GenericAPIServer — 核心服务器结构
│   └── config.go            # 服务器配置
├── pkg/endpoints/
│   ├── installer.go         # 路由注册：把 API 资源映射到 HTTP 路径
│   └── handlers/            # REST 动词的处理器（create, get, list, update, delete）
├── pkg/registry/rest/
│   └── rest.go              # REST 存储接口定义
├── pkg/authentication/      # 认证链
├── pkg/authorization/       # 授权链
└── pkg/admission/           # 准入控制

# kube-apiserver 特有的逻辑
pkg/kubeapiserver/           # K8s 特定的 API Server 配置
pkg/controlplane/            # 控制平面启动逻辑
pkg/registry/                # 各资源类型的 REST 存储实现
```

**阅读路线**：
1. 从 `cmd/kube-apiserver/app/server.go` 的 `Run()` 方法开始
2. 追踪到 `CreateServerChain()` — 三层 API Server 的构建
3. 看 `InstallAPIs()` — 理解 API 资源如何被注册为 HTTP 路由
4. 深入某个资源的 `pkg/registry/core/pod/` — 看 Pod 的 REST 存储实现

### 4.2 kube-controller-manager — 控制器管理器

**入口**：`cmd/kube-controller-manager/app/controllermanager.go`

控制器管理器是一个「控制器的容器」，里面运行了 30+ 个控制器：

```
pkg/controller/
├── deployment/              # Deployment 控制器
│   └── deployment_controller.go
├── replicaset/              # ReplicaSet 控制器
│   └── replica_set.go
├── job/                     # Job 控制器
│   └── job_controller.go
├── cronjob/                 # CronJob 控制器
├── daemon/                  # DaemonSet 控制器
├── statefulset/             # StatefulSet 控制器
├── namespace/               # Namespace 控制器（负责级联删除）
├── garbagecollector/        # 垃圾回收控制器（OwnerReference 级联删除）
├── endpointslice/           # EndpointSlice 控制器
├── serviceaccount/          # ServiceAccount 控制器
└── ... (30+ 个控制器)
```

**每个控制器的通用结构**：

```go
// 1. 构造函数：创建 Informer + WorkQueue
func NewDeploymentController(informers ...) *DeploymentController {
    // 注册 EventHandler
    deploymentInformer.AddEventHandler(cache.ResourceEventHandlerFuncs{
        AddFunc:    dc.addDeployment,
        UpdateFunc: dc.updateDeployment,
        DeleteFunc: dc.deleteDeployment,
    })
    return dc
}

// 2. Run：启动 worker goroutine
func (dc *DeploymentController) Run(ctx context.Context, workers int) {
    // 等待 Informer 缓存同步
    cache.WaitForCacheSync(...)
    // 启动多个 worker
    for i := 0; i < workers; i++ {
        go wait.UntilWithContext(ctx, dc.worker, time.Second)
    }
}

// 3. worker：从 WorkQueue 取出 key，调用 syncHandler
func (dc *DeploymentController) worker(ctx context.Context) {
    for dc.processNextWorkItem(ctx) {}
}

// 4. syncHandler：核心协调逻辑（Reconcile）
func (dc *DeploymentController) syncDeployment(ctx context.Context, key string) error {
    // 获取当前状态 → 计算差异 → 执行动作
}
```

**推荐阅读顺序**：
1. **Deployment 控制器** `pkg/controller/deployment/` — 最经典，涉及 ReplicaSet 管理、滚动更新
2. **Job 控制器** `pkg/controller/job/` — 相对简单，适合理解控制器模式
3. **GarbageCollector** `pkg/controller/garbagecollector/` — 理解 OwnerReference 和级联删除

### 4.3 kube-scheduler — 调度器

**入口**：`cmd/kube-scheduler/app/`

```
pkg/scheduler/
├── scheduler.go             # 调度器主循环
├── schedule_one.go          # 调度一个 Pod 的完整流程
├── framework/               # 调度框架（插件化架构）
│   ├── interface.go         # 所有扩展点的接口定义
│   └── plugins/             # 内置调度插件
│       ├── noderesources/   # 节点资源匹配
│       ├── nodeaffinity/    # 节点亲和性
│       ├── podtopologyspread/ # Pod 拓扑分布
│       └── ...
└── internal/queue/          # 调度队列
```

**调度流程**：

```
待调度 Pod 进入调度队列
  → PreFilter（预过滤）
    → Filter（过滤：排除不合适的节点）
      → PostFilter（后过滤：如抢占）
        → PreScore（预打分）
          → Score（打分：给节点排序）
            → Reserve（预留资源）
              → Bind（绑定 Pod 到节点）
```

### 4.4 kubelet — 节点代理

**入口**：`cmd/kubelet/app/`

kubelet 是最复杂的组件（46+ 子目录），建议选择性阅读：

```
pkg/kubelet/
├── kubelet.go               # 主结构体和启动逻辑
├── kubelet_pods.go          # Pod 生命周期管理
├── pod_workers.go           # Pod Worker — 并发处理 Pod 状态同步
├── container/               # 容器运行时抽象
├── cm/                      # 容器管理器（cgroups）
├── eviction/                # 驱逐管理器
├── images/                  # 镜像管理
├── lifecycle/               # 生命周期处理（Hooks）
├── probe/                   # 健康检查（Liveness/Readiness/Startup）
├── status/                  # 状态管理器
├── volume*/                 # 卷管理
└── server/                  # kubelet HTTP 服务
```

---

## 第五阶段：控制器模式精读

这是理解 K8s 设计哲学最重要的部分。

### 5.1 声明式 API + 控制循环

K8s 的核心设计模式：

```
用户声明期望状态（Spec）
        ↓
控制器观察当前状态（Status）
        ↓
控制器计算差异（Diff）
        ↓
控制器执行动作，使实际状态趋近期望状态
        ↓
循环往复（Reconcile Loop）
```

### 5.2 推荐精读：sample-controller

**路径**：`staging/src/k8s.io/sample-controller/`

这是官方提供的控制器范例，代码量小，结构清晰，包含了一个控制器需要的所有要素：

1. CRD 类型定义
2. Informer 和 Lister 的使用
3. WorkQueue 的使用
4. Reconcile 逻辑
5. Event Recording

**强烈建议**：把 sample-controller 完整读一遍，然后对照着看 Deployment 控制器。

### 5.3 理解 Informer 机制

Informer 是 K8s 控制器的「眼睛」，理解它至关重要：

```
staging/src/k8s.io/client-go/tools/cache/

阅读顺序：
1. reflector.go      — 理解 List+Watch 机制
2. delta_fifo.go     — 理解变更事件如何排队
3. store.go          — 理解本地缓存
4. controller.go     — 理解 Informer 的控制循环
5. shared_informer.go — 理解 SharedInformer（多个 handler 共享一个连接）
```

---

## 第六阶段：进阶主题

当你对以上内容有一定理解后，可以深入以下主题：

### 6.1 准入控制（Admission Control）

```
# Webhook 准入控制
staging/src/k8s.io/apiserver/pkg/admission/

# Pod 安全准入
staging/src/k8s.io/pod-security-admission/

# 内置准入插件
pkg/admission/
```

### 6.2 API 扩展机制

```
# CRD (Custom Resource Definition) 实现
staging/src/k8s.io/apiextensions-apiserver/

# API 聚合
staging/src/k8s.io/kube-aggregator/
```

### 6.3 代码生成

```
# 代码生成工具链
staging/src/k8s.io/code-generator/

# 理解这些生成器的作用：
# - deepcopy-gen: 生成 DeepCopy 方法
# - client-gen: 生成类型安全的客户端
# - informer-gen: 生成 SharedInformer
# - lister-gen: 生成 Lister
```

### 6.4 Feature Gates（特性门控）

```
pkg/features/              # 特性门控定义
# K8s 用 Feature Gate 来管理功能的生命周期：Alpha → Beta → GA
```

---

## 实战练习建议

### 练习 1：追踪一个 kubectl 命令

```
问题：当你执行 kubectl create deployment nginx --image=nginx 时，发生了什么？

追踪路线：
1. cmd/kubectl/kubectl.go → 入口
2. staging/.../kubectl/pkg/cmd/create/ → create 子命令
3. client-go 发送 HTTP 请求
4. kube-apiserver 接收 → 认证 → 授权 → 准入 → 存储到 etcd
5. kube-controller-manager 的 Deployment 控制器 Watch 到变化
6. 创建 ReplicaSet → ReplicaSet 控制器创建 Pod
7. kube-scheduler Watch 到未调度的 Pod → 调度
8. kubelet Watch 到被调度到本节点的 Pod → 通过 CRI 创建容器
```

### 练习 2：阅读一个完整的控制器

选择 `pkg/controller/job/job_controller.go`，回答以下问题：
- 它 Watch 了哪些资源？
- WorkQueue 的 key 是什么格式？
- syncHandler 的核心逻辑是什么？
- 如何处理错误和重试？

### 练习 3：理解 API 资源的注册

追踪 Pod 类型是如何从 Go struct 变成可以通过 HTTP 访问的 REST API 的：
1. `staging/src/k8s.io/api/core/v1/types.go` — Pod struct 定义
2. `pkg/apis/core/` — 内部类型和转换
3. `pkg/registry/core/pod/` — REST 存储实现
4. `pkg/controlplane/instance.go` — API 安装

### 练习 4：写一个简单的控制器

参考 `staging/src/k8s.io/sample-controller/`，尝试写一个简单的控制器：
- Watch ConfigMap 的变化
- 当 ConfigMap 有特定 annotation 时，自动创建一个对应的 Secret

---

## 推荐阅读顺序总结

```
Week 1-2：基础概念
  ├── 阅读 staging/src/k8s.io/apimachinery/pkg/runtime/ (runtime.Object, Scheme)
  ├── 阅读 staging/src/k8s.io/api/core/v1/types.go (Pod, Service 的类型定义)
  └── 阅读 staging/src/k8s.io/client-go/ARCHITECTURE.md

Week 3-4：Informer 和控制器模式
  ├── 精读 staging/src/k8s.io/sample-controller/
  ├── 阅读 client-go/tools/cache/ (Reflector, DeltaFIFO, Informer)
  └── 阅读 client-go/util/workqueue/

Week 5-6：核心控制器
  ├── 阅读 pkg/controller/job/ (相对简单的控制器)
  ├── 阅读 pkg/controller/deployment/ (经典控制器)
  └── 阅读 cmd/kube-controller-manager/app/ (控制器如何启动)

Week 7-8：API Server
  ├── 阅读 staging/src/k8s.io/apiserver/ARCHITECTURE.md
  ├── 从 cmd/kube-apiserver/app/server.go 追踪启动流程
  └── 阅读 pkg/registry/core/pod/ (一个资源的 REST 存储)

Week 9-10：调度器
  ├── 阅读 pkg/scheduler/scheduler.go 和 schedule_one.go
  ├── 理解调度框架 pkg/scheduler/framework/
  └── 阅读几个调度插件的实现

Week 11-12：Kubelet（选读）
  ├── 从 cmd/kubelet/app/ 追踪启动流程
  ├── 阅读 pkg/kubelet/kubelet_pods.go
  └── 阅读 pkg/kubelet/probe/ (健康检查实现)
```

---

## 有用的仓库内资源

| 资源 | 路径 |
|------|------|
| API Server 架构文档 | `staging/src/k8s.io/apiserver/ARCHITECTURE.md` |
| client-go 架构文档 | `staging/src/k8s.io/client-go/ARCHITECTURE.md` |
| 构建指南 | `build/README.md` |
| 开发脚本说明 | `hack/README.md` |
| 控制器示例 | `staging/src/k8s.io/sample-controller/` |
| API Server 示例 | `staging/src/k8s.io/sample-apiserver/` |
| kubectl 插件示例 | `staging/src/k8s.io/sample-cli-plugin/` |
| 代码生成文档 | `staging/src/k8s.io/code-generator/docs/DEVELOPMENT.md` |
| 贡献指南 | `CONTRIBUTING.md` |

---

## 学习心法

1. **不要试图一次读懂所有代码**。K8s 有数百万行代码，选择一个组件/流程深入。
2. **从 cmd/ 入口开始**，跟着 `main()` → `NewCommand()` → `Run()` 的调用链走。
3. **先理解接口（interface）**，再看实现。K8s 大量使用面向接口编程。
4. **忽略生成代码**。`zz_generated_*` 文件都是工具自动生成的，不需要阅读。
5. **带着问题读代码**。例如：「Pod 是如何被调度的？」，然后追踪相关代码。
6. **善用 git log**。看某个文件的历史，了解它为什么演变成现在的样子。
7. **结合测试读代码**。测试用例往往是理解函数行为的最佳文档。

> 记住：K8s 源码的核心设计思想是**声明式 API + 控制循环（Reconcile Loop）**。
> 一旦你理解了这个模式，整个系统的逻辑就会变得清晰。

---

## 详细分章文档

如需更深入的学习，请参阅 [`docs/learning-guide/`](docs/learning-guide/README.md) 目录下的分章详解文档：

| 编号 | 主题 | 文档 |
|------|------|------|
| 01 | 仓库结构总览 | [01-repository-structure.md](docs/learning-guide/01-repository-structure.md) |
| 02 | apimachinery 核心机制 | [02-apimachinery.md](docs/learning-guide/02-apimachinery.md) |
| 03 | API 类型定义详解 | [03-api-types.md](docs/learning-guide/03-api-types.md) |
| 04 | client-go 架构详解 | [04-client-go.md](docs/learning-guide/04-client-go.md) |
| 05 | kube-apiserver 源码解析 | [05-kube-apiserver.md](docs/learning-guide/05-kube-apiserver.md) |
| 06 | kube-controller-manager 源码解析 | [06-kube-controller-manager.md](docs/learning-guide/06-kube-controller-manager.md) |
| 07 | kube-scheduler 源码解析 | [07-kube-scheduler.md](docs/learning-guide/07-kube-scheduler.md) |
| 08 | kubelet 源码解析 | [08-kubelet.md](docs/learning-guide/08-kubelet.md) |
| 09 | 控制器模式精读 | [09-controller-pattern.md](docs/learning-guide/09-controller-pattern.md) |
| 10 | 准入控制 | [10-admission-control.md](docs/learning-guide/10-admission-control.md) |
| 11 | API 扩展机制 | [11-api-extension.md](docs/learning-guide/11-api-extension.md) |
| 12 | 代码生成 | [12-code-generation.md](docs/learning-guide/12-code-generation.md) |
| 13 | 实战练习 | [13-practical-exercises.md](docs/learning-guide/13-practical-exercises.md) |
