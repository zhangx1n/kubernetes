# 08 — kubelet: 节点代理

> kubelet 是运行在每个节点上的代理，负责 Pod 的实际生命周期管理。它是 K8s 中最复杂的组件（46+ 子目录）。

**源码位置**：
- 入口：`cmd/kubelet/app/server.go`
- 核心实现：`pkg/kubelet/`

---

## 架构总览

```
                         API Server
                             │
                    ┌────────┴────────┐
                    │    kubelet      │
                    │                 │
                    ├─ podManager     │  管理 Pod 期望状态
                    ├─ podWorkers     │  Pod 生命周期状态机
                    ├─ PLEG           │  监控容器运行时状态变更
                    ├─ probeManager   │  健康检查
                    ├─ statusManager  │  同步状态到 API Server
                    ├─ volumeManager  │  卷挂载/卸载
                    ├─ imageManager   │  镜像拉取/GC
                    ├─ evictionManager│  资源压力驱逐
                    └─ containerManager│  cgroups 管理
                             │
                    ┌────────┴────────┐
                    │  Container      │
                    │  Runtime (CRI)  │
                    └─────────────────┘
```

---

## Kubelet 主结构体

**文件**：`pkg/kubelet/kubelet.go:1141-1529`

```go
type Kubelet struct {
    // 基本标识
    hostname string
    nodeName types.NodeName

    // API 客户端
    kubeClient      clientset.Interface
    heartbeatClient clientset.Interface

    // Pod 管理
    podManager    kubepod.Manager
    podWorkers    PodWorkers
    probeManager  prober.Manager
    statusManager status.Manager

    // 容器运行时
    containerRuntime kubecontainer.Runtime
    runtimeService   internalapi.RuntimeService

    // 生命周期事件
    pleg       pleg.PodLifecycleEventGenerator
    podCache   kubecontainer.Cache

    // 资源管理
    volumeManager    volumemanager.VolumeManager
    evictionManager  eviction.Manager
    containerManager cm.ContainerManager
    imageManager     images.ImageGCManager

    // 探针结果
    livenessManager  proberesults.Manager
    readinessManager proberesults.Manager
    startupManager   proberesults.Manager

    // 配置和秘钥
    secretManager    secret.Manager
    configMapManager configmap.Manager
}
```

---

## 主运行循环

**文件**：`pkg/kubelet/kubelet.go:1783-1899`

```go
func (kl *Kubelet) Run(updates <-chan kubetypes.PodUpdate) {
    // 初始化内部模块
    kl.initializeModules(ctx)

    // 启动各子系统
    go kl.volumeManager.Run(ctx, kl.sourcesReady)
    go kl.syncNodeStatus(...)          // 同步节点状态
    go kl.nodeLeaseController.Run(...) // 维护节点 Lease

    kl.statusManager.Start(ctx)
    kl.pleg.Start()                    // 启动 PLEG

    // 进入主同步循环
    kl.syncLoop(ctx, updates, kl)
}
```

---

## Pod Workers — Pod 生命周期状态机

**文件**：`pkg/kubelet/pod_workers.go`

### Pod 状态（`pod_workers.go:105-131`）

```go
type PodWorkerState int
const (
    SyncPod        PodWorkerState = iota  // 正常运行
    TerminatingPod                        // 正在终止
    TerminatedPod                         // 已终止
)
```

### PodWorkers 接口（`pod_workers.go:156-256`）

```go
type PodWorkers interface {
    UpdatePod(options UpdatePodOptions)       // 通知 Pod 变更
    SyncKnownPods(desiredPods []*v1.Pod)     // 同步期望 Pod 列表
    IsPodKnownTerminated(uid types.UID) bool // 是否已终止
    CouldHaveRunningContainers(uid) bool     // 可能有运行中的容器
    ShouldPodBeFinished(uid) bool            // 是否应该完成
}
```

### Pod 同步接口（`pod_workers.go:264-285`）

```go
type podSyncer interface {
    // SyncPod — 确保 Pod 正常运行
    SyncPod(ctx, updateType, pod, mirrorPod, podStatus) (bool, error)

    // SyncTerminatingPod — 停止容器
    SyncTerminatingPod(ctx, pod, podStatus, gracePeriod) error

    // SyncTerminatedPod — 释放资源
    SyncTerminatedPod(ctx, pod, podStatus) error
}
```

**Pod 生命周期**：
```
Pod 配置到达
  → SyncPod（创建/更新容器）
    → 运行中...
      → 删除信号
        → SyncTerminatingPod（停止容器）
          → SyncTerminatedPod（清理资源）
```

---

## PLEG — Pod 生命周期事件生成器

**文件**：`pkg/kubelet/pleg/pleg.go`

PLEG 定期检查容器运行时，生成 Pod 生命周期事件：

```go
type PodLifeCycleEventType string
const (
    ContainerStarted PodLifeCycleEventType = "ContainerStarted"
    ContainerDied    PodLifeCycleEventType = "ContainerDied"
    ContainerRemoved PodLifeCycleEventType = "ContainerRemoved"
    PodSync          PodLifeCycleEventType = "PodSync"
)

type PodLifecycleEvent struct {
    ID   types.UID             // Pod UID
    Type PodLifeCycleEventType // 事件类型
    Data interface{}           // 附加数据
}

type PodLifecycleEventGenerator interface {
    Start()
    Watch() chan *PodLifecycleEvent
    Healthy() (bool, error)
}
```

### GenericPLEG（`pleg/generic.go:53-145`）

```go
type GenericPLEG struct {
    runtime      kubecontainer.Runtime   // 容器运行时
    eventChannel chan *PodLifecycleEvent  // 事件通道
    podRecords   podRecords              // Pod 状态记录
    cache        kubecontainer.Cache     // 运行时状态缓存
    relistDuration *RelistDuration       // 重列举周期
}
```

PLEG 每秒检查一次（`genericPlegRelistPeriod = 1s`），比较新旧容器状态，生成事件。

---

## 探针管理器

**文件**：`pkg/kubelet/prober/prober_manager.go:71-139`

```go
type Manager interface {
    AddPod(ctx, pod *v1.Pod)           // 为 Pod 创建探针 worker
    RemovePod(pod *v1.Pod)             // 移除探针 worker
    UpdatePodStatus(ctx, pod, status)  // 根据探针结果更新 Pod 状态
}
```

### 探针 Worker（`prober/worker.go:35-84`）

```go
type worker struct {
    pod            *v1.Pod
    container      v1.Container
    spec           *v1.Probe        // 探针配置
    probeType      probeType        // liveness/readiness/startup
    resultsManager results.Manager  // 结果存储
    lastResult     results.Result   // 上次结果
    resultRun      int              // 连续相同结果次数
}
```

三种探针的初始值：
| 探针 | 初始值 | 含义 |
|------|--------|------|
| Liveness | Success | 默认存活，失败后重启容器 |
| Readiness | Failure | 默认不就绪，成功后接收流量 |
| Startup | Unknown | 启动探针成功后其他探针才开始 |

---

## 状态管理器

**文件**：`pkg/kubelet/status/status_manager.go:49-150`

```go
type Manager interface {
    Start(ctx)
    SetPodStatus(pod, status)           // 更新 Pod 状态
    SetContainerReadiness(podUID, containerID, ready bool)
    SetContainerStartup(podUID, containerID, started bool)
    TerminatePod(pod)                   // 终止 Pod 状态
}
```

Status Manager 将本地 Pod 状态定期同步到 API Server。

---

## 驱逐管理器

**文件**：`pkg/kubelet/eviction/eviction_manager.go:65-143`

```go
type managerImpl struct {
    config           Config               // 驱逐配置（阈值）
    killPodFunc      KillPodFunc          // 杀 Pod 的函数
    imageGC          ImageGC              // 镜像 GC
    containerGC      ContainerGC          // 容器 GC
    summaryProvider  stats.SummaryProvider // 资源使用统计
    nodeConditions   []v1.NodeConditionType // 当前节点条件
    thresholdsMet    []evictionapi.Threshold // 已触发的阈值
}
```

当节点资源压力（内存、磁盘、PID 等）超过阈值时：
1. 设置节点条件（如 `MemoryPressure`）
2. 按优先级排序 Pod
3. 驱逐低优先级 Pod 以释放资源

---

## CRI — 容器运行时接口

**文件**：`staging/src/k8s.io/cri-api/pkg/apis/`

kubelet 通过 CRI gRPC 接口与容器运行时通信：

```protobuf
service RuntimeService {
    rpc RunPodSandbox(RunPodSandboxRequest) returns (RunPodSandboxResponse);
    rpc StopPodSandbox(StopPodSandboxRequest) returns (StopPodSandboxResponse);
    rpc CreateContainer(CreateContainerRequest) returns (CreateContainerResponse);
    rpc StartContainer(StartContainerRequest) returns (StartContainerResponse);
    rpc StopContainer(StopContainerRequest) returns (StopContainerResponse);
    rpc ListContainers(ListContainersRequest) returns (ListContainersResponse);
    rpc ContainerStatus(ContainerStatusRequest) returns (ContainerStatusResponse);
    // ...
}

service ImageService {
    rpc PullImage(PullImageRequest) returns (PullImageResponse);
    rpc ListImages(ListImagesRequest) returns (ListImagesResponse);
    rpc RemoveImage(RemoveImageRequest) returns (RemoveImageResponse);
    // ...
}
```

---

## 关键常量

```go
const (
    maxWaitForContainerRuntime = 30 * time.Second  // 等待运行时就绪
    nodeStatusUpdateRetry      = 5                 // 节点状态更新重试次数
    DefaultContainerLogsDir    = "/var/log/containers"
    housekeepingPeriod         = 2 * time.Second   // 清理周期
    evictionMonitoringPeriod   = 10 * time.Second  // 驱逐监控周期
    genericPlegRelistPeriod    = 1 * time.Second   // PLEG 检查周期
    plegChannelCapacity        = 1000              // PLEG 事件通道容量
    backOffPeriod              = 10 * time.Second  // Pod 同步退避
)
```

---

## 推荐阅读顺序

```
1. cmd/kubelet/app/server.go         → 启动流程
2. pkg/kubelet/kubelet.go            → Kubelet struct 和 Run()
3. pkg/kubelet/pod_workers.go        → Pod 状态机
4. pkg/kubelet/pleg/generic.go       → PLEG 实现
5. pkg/kubelet/prober/worker.go      → 探针实现
6. pkg/kubelet/eviction/             → 驱逐管理
```

---

## 下一步

建议阅读 [09 — 控制器模式精读](09-controller-pattern.md)，或直接去 [13 — 实战练习](13-practical-exercises.md) 动手实践。
