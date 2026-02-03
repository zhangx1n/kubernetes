# 07 — kube-scheduler: 调度器

> 调度器决定每个 Pod 运行在哪个节点上。它使用插件化的调度框架，通过 Filter（过滤）和 Score（打分）两个阶段选择最优节点。

**源码位置**：
- 入口：`cmd/kube-scheduler/app/server.go`
- 核心实现：`pkg/scheduler/`
- 框架接口：`pkg/scheduler/framework/interface.go`

---

## 调度流程总览

```
待调度 Pod 进入调度队列
  │
  ▼ ScheduleOne()
  │
  ├── PreFilter     预过滤（计算 Pod 资源需求等）
  │
  ├── Filter ★      过滤（排除不满足条件的节点）—— 并行执行
  │
  ├── PostFilter    后过滤（如果没有节点通过，尝试抢占）
  │
  ├── PreScore      预打分
  │
  ├── Score ★       打分（给可行节点排序）—— 并行执行
  │
  ├── Reserve       预留资源
  │
  ├── Permit        准入门控（允许/拒绝/等待）
  │
  └── 异步绑定：
      ├── PreBind   绑定前准备
      ├── Bind ★    绑定（写入 Pod.Spec.NodeName）
      └── PostBind  绑定后通知
```

---

## 启动流程

```
cmd/kube-scheduler/scheduler.go
  └─ app.NewSchedulerCommand()
       └─ Setup()
            ├─ 加载调度配置（KubeSchedulerConfiguration）
            ├─ scheduler.New()           // 创建调度器
            │   ├─ 构建插件注册表
            │   ├─ 创建调度队列
            │   ├─ 创建调度缓存
            │   └─ 构建 Framework
            └─ Run()
                 ├─ 启动 Informer
                 └─ sched.Run(ctx)       // 主循环
```

---

## Scheduler 结构体

**文件**：`pkg/scheduler/scheduler.go:68-124`

```go
type Scheduler struct {
    Cache           internalcache.Cache   // 节点/Pod 快照缓存
    Extenders       []fwk.Extender        // 外部扩展
    NextPod         func() (*QueuedPodInfo, error) // 从队列取 Pod
    SchedulePod     func(ctx, fwk, state, pod) (ScheduleResult, error)
    SchedulingQueue internalqueue.SchedulingQueue  // 调度队列
    Profiles        profile.Map           // 调度配置 → Framework 映射
}

type ScheduleResult struct {
    SuggestedHost  string  // 选中的节点
    EvaluatedNodes int     // 评估了多少节点
    FeasibleNodes  int     // 多少节点可行
}
```

### Run 方法（`scheduler.go:531-559`）

```go
func (sched *Scheduler) Run(ctx context.Context) {
    sched.SchedulingQueue.Run(logger)
    go wait.UntilWithContext(ctx, sched.ScheduleOne, 0)  // 主循环
    <-ctx.Done()
}
```

---

## ScheduleOne — 调度一个 Pod

**文件**：`pkg/scheduler/schedule_one.go:64-136`

```go
func (sched *Scheduler) ScheduleOne(ctx context.Context) {
    // 1. 从队列取出一个 Pod
    podInfo, _ := sched.NextPod(logger)
    pod := podInfo.Pod

    // 2. 获取对应的调度框架
    fwk, _ := sched.frameworkForPod(pod)

    // 3. 执行调度周期
    scheduleResult, assumedPodInfo, status := sched.schedulingCycle(ctx, state, fwk, podInfo)

    if !status.IsSuccess() {
        // 调度失败 → 处理失败（可能触发抢占）
        sched.FailureHandler(ctx, fwk, assumedPodInfo, status, ...)
        return
    }

    // 4. 异步执行绑定周期
    go func() {
        status := sched.bindingCycle(ctx, state, fwk, scheduleResult, assumedPodInfo)
        if !status.IsSuccess() {
            sched.handleBindingCycleError(...)
        }
    }()
}
```

### schedulingCycle — 过滤 + 打分（`schedule_one.go:140-266`）

```go
func (sched *Scheduler) schedulingCycle(...) {
    // 1. 执行调度（Filter + Score）
    scheduleResult, err := sched.SchedulePod(ctx, fwk, state, pod)
    if err != nil {
        // 没有可行节点 → 运行 PostFilter（抢占）
        result, status := fwk.RunPostFilterPlugins(ctx, state, pod, ...)
        return ...
    }

    // 2. 在缓存中假设 Pod 已调度（Assume）
    sched.assume(logger, assumedPod, scheduleResult.SuggestedHost)

    // 3. 运行 Reserve 插件
    fwk.RunReservePluginsReserve(ctx, state, assumedPod, host)

    // 4. 运行 Permit 插件
    fwk.RunPermitPlugins(ctx, state, assumedPod, host)

    return scheduleResult, assumedPodInfo, nil
}
```

### schedulePod — 核心过滤和打分（`schedule_one.go:423-483`）

```go
func (sched *Scheduler) schedulePod(ctx, fwk, state, pod) (ScheduleResult, error) {
    // 更新节点快照
    sched.Cache.UpdateSnapshot(sched.nodeInfoSnapshot)

    // 1. 过滤：找到可行节点
    feasibleNodes, diagnosis, _ := sched.findNodesThatFitPod(ctx, fwk, state, pod)
    if len(feasibleNodes) == 0 {
        return result, &framework.FitError{...}
    }

    // 只有一个可行节点，直接选
    if len(feasibleNodes) == 1 {
        return ScheduleResult{SuggestedHost: feasibleNodes[0].Node().Name}, nil
    }

    // 2. 打分：给可行节点排序
    priorityList, _ := prioritizeNodes(ctx, sched.Extenders, fwk, state, pod, feasibleNodes)

    // 3. 选择最高分的节点
    node := selectHost(priorityList)
    return ScheduleResult{SuggestedHost: node}, nil
}
```

---

## 调度框架（Scheduling Framework）

**文件**：`pkg/scheduler/framework/interface.go`

### 扩展点接口

```go
// PreFilter — 预处理，计算 Pod 级别的共享数据
type PreFilterPlugin interface {
    PreFilter(ctx, state CycleState, pod *v1.Pod) (*PreFilterResult, *Status)
}

// Filter — 判断节点是否可行
type FilterPlugin interface {
    Filter(ctx, state CycleState, pod *v1.Pod, nodeInfo NodeInfo) *Status
}

// PostFilter — 过滤后处理（通常是抢占）
type PostFilterPlugin interface {
    PostFilter(ctx, state, pod, filteredNodes) (*PostFilterResult, *Status)
}

// PreScore — 打分前预处理
type PreScorePlugin interface {
    PreScore(ctx, state, pod, nodes []NodeInfo) *Status
}

// Score — 给节点打分（0-100）
type ScorePlugin interface {
    Score(ctx, state, pod, nodeName string) (int64, *Status)
    ScoreExtensions() ScoreExtensions  // 归一化
}

// Reserve — 预留资源
type ReservePlugin interface {
    Reserve(ctx, state, pod, nodeName) *Status
    Unreserve(ctx, state, pod, nodeName)  // 回滚
}

// Permit — 准入门控
type PermitPlugin interface {
    Permit(ctx, state, pod, nodeName) (*Status, time.Duration)
}

// Bind — 绑定 Pod 到节点
type BindPlugin interface {
    Bind(ctx, state, pod, nodeName) *Status
}
```

---

## 内置调度插件

**文件**：`pkg/scheduler/framework/plugins/`

| 插件 | 扩展点 | 作用 |
|------|--------|------|
| **NodeResourcesFit** | PreFilter, Filter, Score | 检查节点 CPU/内存是否充足 |
| **NodeAffinity** | Filter, Score | Pod 的节点亲和性规则 |
| **PodTopologySpread** | PreFilter, Filter, Score | Pod 拓扑分布约束 |
| **TaintToleration** | Filter | Pod 容忍 vs 节点污点 |
| **InterPodAffinity** | PreFilter, Filter, Score | Pod 间亲和/反亲和 |
| **ImageLocality** | Score | 偏好已有镜像的节点 |
| **VolumeBind** | PreFilter, Filter, Reserve | 卷绑定 |
| **NodePorts** | Filter | 端口可用性 |
| **NodeName** | Filter | Pod.Spec.NodeName 匹配 |
| **NodeUnschedulable** | Filter | 节点不可调度标记 |
| **DefaultPreemption** | PostFilter | 默认抢占逻辑 |
| **DefaultBinder** | Bind | 默认绑定逻辑 |
| **PrioritySort** | QueueSort | 按优先级排序队列 |

---

## 调度队列

**文件**：`pkg/scheduler/backend/queue/scheduling_queue.go`

```go
type PriorityQueue struct {
    activeQ           activeQueuer         // 等待调度的 Pod
    backoffQ          backoffQueuer        // 调度失败后退避的 Pod
    unschedulablePods *unschedulablePods   // 不可调度的 Pod
}
```

Pod 在三个子队列间流转：
```
新 Pod → activeQ → 调度成功 → 绑定
                  → 调度失败 → backoffQ → (退避结束) → activeQ
                              → unschedulablePods → (集群变更) → activeQ/backoffQ
```

---

## 调度器配置

**文件**：`staging/src/k8s.io/kube-scheduler/config/v1/types.go`

```go
type KubeSchedulerConfiguration struct {
    Parallelism            *int32     // 并行度（默认 16）
    PercentageOfNodesToScore *int32   // 评估节点的百分比
    PodInitialBackoffSeconds *int64   // 初始退避（默认 1s）
    PodMaxBackoffSeconds    *int64    // 最大退避（默认 10s）
    Profiles               []KubeSchedulerProfile // 调度配置文件
}

type KubeSchedulerProfile struct {
    SchedulerName *string      // 调度器名称
    Plugins       *Plugins     // 各扩展点的插件配置
    PluginConfig  []PluginConfig // 插件参数
}
```

Pod 通过 `spec.schedulerName` 选择使用哪个调度配置。

---

## 推荐阅读顺序

```
1. pkg/scheduler/scheduler.go          → Scheduler 结构和 Run
2. pkg/scheduler/schedule_one.go       → ScheduleOne 完整流程
3. pkg/scheduler/framework/interface.go → 插件接口定义
4. pkg/scheduler/framework/plugins/noderesources/fit.go → 资源匹配插件
```

---

## 下一步

建议阅读 [08 — kubelet 节点代理](08-kubelet.md)，了解 Pod 被调度到节点后如何实际运行。
