# 06 — kube-controller-manager: 控制器管理器

> 控制器管理器是 K8s 控制平面的「大脑」，内部运行了 30+ 个控制器，每个控制器负责一种资源的生命周期管理。

**源码位置**：
- 入口：`cmd/kube-controller-manager/app/controllermanager.go`
- 控制器实现：`pkg/controller/`

---

## 启动流程

```
cmd/kube-controller-manager/controller-manager.go
  └─ app.NewControllerManagerCommand()
       └─ Run(ctx, config)
            ├─ CreateControllerContext()    // 创建共享上下文
            ├─ BuildControllers()          // 构建所有控制器
            ├─ InformerFactory.Start()     // 启动 Informer
            └─ RunControllers()            // 启动所有控制器
```

### ControllerContext — 共享资源

所有控制器共享以下资源：
- **InformerFactory**：共享的 Informer 工厂（缓存）
- **ClientBuilder**：创建客户端的工厂
- **RESTMapper**：GVK ↔ GVR 映射
- **ResyncPeriod**：重同步周期（带抖动，避免惊群效应）

### 控制器描述符模式（`controller_descriptor.go`）

```go
type ControllerDescriptor struct {
    name                      string
    constructor               ControllerConstructor  // 构造函数
    requiredFeatureGates      []featuregate.Feature  // 所需 Feature Gate
    aliases                   []string               // 别名
    isDisabledByDefault       bool                   // 默认是否禁用
}
```

---

## 控制器通用模式

**每个控制器都遵循完全相同的结构**：

```go
// 1. 结构体
type XxxController struct {
    client     clientset.Interface           // API 客户端
    xxxLister  xxxlisters.XxxLister          // 本地缓存 Lister
    xxxSynced  cache.InformerSynced          // 缓存同步标志
    queue      workqueue.RateLimitingInterface // 工作队列
    syncHandler func(ctx, key string) error  // 同步处理函数
    recorder    record.EventRecorder         // 事件记录器
}

// 2. 构造函数
func NewXxxController(informer, client) *XxxController {
    controller := &XxxController{...}

    // 注册事件处理器
    informer.AddEventHandler(cache.ResourceEventHandlerFuncs{
        AddFunc:    controller.addXxx,
        UpdateFunc: controller.updateXxx,
        DeleteFunc: controller.deleteXxx,
    })

    controller.syncHandler = controller.syncXxx
    return controller
}

// 3. Run 方法
func (c *XxxController) Run(ctx, workers int) {
    cache.WaitForCacheSync(...)       // 等待缓存同步
    for i := 0; i < workers; i++ {
        go wait.UntilWithContext(ctx, c.worker, time.Second)
    }
    <-ctx.Done()
}

// 4. Worker 循环
func (c *XxxController) worker(ctx) {
    for c.processNextWorkItem(ctx) {}
}

func (c *XxxController) processNextWorkItem(ctx) bool {
    key, quit := c.queue.Get()
    if quit { return false }
    defer c.queue.Done(key)

    err := c.syncHandler(ctx, key)
    c.handleErr(err, key)
    return true
}

// 5. Sync 处理器（核心逻辑）
func (c *XxxController) syncXxx(ctx, key string) error {
    namespace, name, _ := cache.SplitMetaNamespaceKey(key)
    obj, _ := c.xxxLister.Xxx(namespace).Get(name)
    // ... 协调逻辑 ...
}
```

---

## Deployment 控制器

**文件**：`pkg/controller/deployment/deployment_controller.go`

### 结构体

```go
type DeploymentController struct {
    rsControl     controller.RSControlInterface  // ReplicaSet 操控器
    client        clientset.Interface
    dLister       appslisters.DeploymentLister   // Deployment 缓存
    rsLister      appslisters.ReplicaSetLister   // ReplicaSet 缓存
    podLister     corelisters.PodLister          // Pod 缓存
    queue         workqueue.TypedRateLimitingInterface[string]
    syncHandler   func(ctx, key string) error
}
```

### 事件处理

```go
// Watch 了三种资源
dInformer.AddEventHandler(...)  // Deployment 变更 → 入队
rsInformer.AddEventHandler(...) // ReplicaSet 变更 → 找到父 Deployment，入队
podInformer.AddEventHandler(...)// Pod 删除 → 找到父 RS → 找到父 Deployment，入队
```

### syncDeployment — 核心协调逻辑

```go
func (dc *DeploymentController) syncDeployment(ctx, key string) error {
    deployment, _ := dc.dLister.Deployments(namespace).Get(name)
    d := deployment.DeepCopy()  // 深拷贝，避免修改缓存

    // 获取关联的 ReplicaSet 和 Pod
    rsList, _ := dc.getReplicaSetsForDeployment(ctx, d)
    podMap, _ := dc.getPodMapForDeployment(d, rsList)

    // 处理删除中的 Deployment
    if d.DeletionTimestamp != nil {
        return dc.syncStatusOnly(ctx, d, rsList)
    }

    // 处理暂停
    if d.Spec.Paused {
        return dc.sync(ctx, d, rsList)
    }

    // 处理回滚
    if getRollbackTo(d) != nil {
        return dc.rollback(ctx, d, rsList)
    }

    // 处理扩缩容
    scalingEvent, _ := dc.isScalingEvent(ctx, d, rsList)
    if scalingEvent {
        return dc.sync(ctx, d, rsList)
    }

    // 根据策略执行部署
    switch d.Spec.Strategy.Type {
    case apps.RecreateDeploymentStrategyType:
        return dc.rolloutRecreate(ctx, d, rsList, podMap)
    case apps.RollingUpdateDeploymentStrategyType:
        return dc.rolloutRolling(ctx, d, rsList)
    }
}
```

### 滚动更新（`rolling.go`）

```go
func (dc *DeploymentController) rolloutRolling(ctx, d, rsList) error {
    newRS, oldRSs, _ := dc.getAllReplicaSetsAndSyncRevision(ctx, d, rsList, true)

    // 1. 尝试扩大新 ReplicaSet
    scaledUp, _ := dc.reconcileNewReplicaSet(ctx, allRSs, newRS, d)
    if scaledUp { return dc.syncRolloutStatus(...) }

    // 2. 尝试缩小旧 ReplicaSet
    scaledDown, _ := dc.reconcileOldReplicaSets(ctx, allRSs, oldRSs, newRS, d)
    if scaledDown { return dc.syncRolloutStatus(...) }

    // 3. 检查是否完成
    if deploymentutil.DeploymentComplete(d, &d.Status) {
        dc.cleanupDeployment(ctx, oldRSs, d)
    }

    return dc.syncRolloutStatus(...)
}
```

---

## Job 控制器（更简单的例子）

**文件**：`pkg/controller/job/job_controller.go`

```go
type Controller struct {
    kubeClient   clientset.Interface
    podControl   controller.PodControlInterface  // 创建/删除 Pod
    jobLister    batchv1listers.JobLister
    podStore     corelisters.PodLister
    queue        workqueue.TypedRateLimitingInterface[string]
    expectations controller.ControllerExpectationsInterface
    syncHandler  func(ctx, key string) error
}
```

Job 控制器的 syncJob 逻辑相对简单：
1. 获取 Job 和关联的 Pod
2. 计算活跃/成功/失败的 Pod 数
3. 如果需要更多 Pod → 创建
4. 如果 Pod 超出 → 删除
5. 检查完成条件 → 更新 Status

---

## 垃圾回收控制器（GarbageCollector）

**文件**：`pkg/controller/garbagecollector/garbagecollector.go`

```go
type GarbageCollector struct {
    dependencyGraphBuilder *GraphBuilder  // 依赖图构建器
    attemptToDelete workqueue.TypedRateLimitingInterface[*node]
    attemptToOrphan workqueue.TypedRateLimitingInterface[*node]
}
```

GC 控制器的独特之处：
- 维护一个**依赖关系图**（OwnerReference 构成的有向图）
- 使用 **metadata-only informer**（只关心元数据，不关心 Spec/Status）
- 实现级联删除（Foreground/Background/Orphan 三种策略）

---

## 控制器列表

**文件**：`cmd/kube-controller-manager/app/` 下各文件

| 控制器 | 注册文件 | 说明 |
|--------|---------|------|
| Deployment | `apps.go` | 管理 ReplicaSet 的创建和滚动更新 |
| ReplicaSet | `apps.go` | 管理 Pod 副本数 |
| StatefulSet | `apps.go` | 管理有状态应用 |
| DaemonSet | `apps.go` | 确保每个节点运行一个 Pod |
| Job | `batch.go` | 管理批处理任务 |
| CronJob | `batch.go` | 管理定时任务 |
| Namespace | `core.go` | 命名空间删除时清理所有资源 |
| ServiceAccount | `core.go` | 自动创建 ServiceAccount |
| Endpoint | `core.go` | 维护 Service 的 Endpoint |
| EndpointSlice | `discovery.go` | 新版 Endpoint 管理 |
| GarbageCollector | `core.go` | OwnerReference 级联删除 |
| Node | `core.go` | 节点生命周期管理 |
| PV/PVC | `core.go` | 持久卷绑定 |
| ResourceQuota | `core.go` | 资源配额 |
| HPA | `autoscaling.go` | 水平自动扩缩容 |

---

## 推荐阅读顺序

```
1. cmd/.../app/controllermanager.go       → 启动流程
2. pkg/controller/job/job_controller.go   → 最简单的控制器
3. pkg/controller/deployment/             → 最经典的控制器
4. pkg/controller/garbagecollector/       → 独特的图算法
```

---

## 下一步

建议阅读 [09 — 控制器模式精读](09-controller-pattern.md)，深入理解控制器的设计模式。
