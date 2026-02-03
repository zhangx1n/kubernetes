# 09 — 控制器模式精读

> 控制器模式是 K8s 最核心的设计模式。理解了它，就理解了 K8s 的灵魂。

---

## 声明式 API + 控制循环

```
用户声明期望状态（Spec）
        ↓
控制器观察实际状态（Status）
        ↓
控制器计算差异（Diff）
        ↓
控制器执行动作，使实际状态趋近期望状态
        ↓
循环往复（Reconcile Loop）
```

这个模式也叫 **Level-Triggered**（水平触发）：控制器不关心「发生了什么事件」，只关心「当前状态和期望状态的差异」。即使错过事件，下次循环仍能收敛到正确状态。

---

## sample-controller — 控制器范例

**强烈建议作为第一个精读项目**

**文件**：`staging/src/k8s.io/sample-controller/`

### 结构体（`controller.go:69-89`）

```go
type Controller struct {
    kubeclientset   kubernetes.Interface       // K8s 客户端
    sampleclientset clientset.Interface        // 自定义资源客户端

    deploymentsLister appslisters.DeploymentLister  // Deployment 缓存
    deploymentsSynced cache.InformerSynced          // 缓存同步标志
    foosLister        listers.FooLister             // Foo（自定义资源）缓存
    foosSynced        cache.InformerSynced

    workqueue workqueue.TypedRateLimitingInterface[cache.ObjectName] // 工作队列
    recorder  record.EventRecorder                                   // 事件记录器
}
```

### 构造函数（`controller.go:92-124`）

```go
func NewController(ctx context.Context, ...) *Controller {
    controller := &Controller{
        kubeclientset:   kubeclientset,
        sampleclientset: sampleclientset,
        deploymentsLister: deploymentInformer.Lister(),
        deploymentsSynced: deploymentInformer.Informer().HasSynced,
        foosLister:        fooInformer.Lister(),
        foosSynced:        fooInformer.Informer().HasSynced,
        workqueue:         workqueue.NewTypedRateLimitingQueue(ratelimiter),
        recorder:          recorder,
    }

    // 注册事件处理器：Foo 变更 → 入队
    fooInformer.Informer().AddEventHandler(cache.ResourceEventHandlerFuncs{
        AddFunc: controller.enqueueFoo,
        UpdateFunc: func(old, new interface{}) {
            controller.enqueueFoo(new)
        },
    })

    // 注册事件处理器：Deployment 变更 → 找到父 Foo → 入队
    deploymentInformer.Informer().AddEventHandler(cache.ResourceEventHandlerFuncs{
        AddFunc: controller.handleObject,
        UpdateFunc: func(old, new interface{}) { controller.handleObject(new) },
        DeleteFunc: controller.handleObject,
    })

    return controller
}
```

### Run — 启动（`controller.go` Run 方法）

```go
func (c *Controller) Run(ctx context.Context, workers int) error {
    defer c.workqueue.ShutDown()

    // 等待 Informer 缓存同步
    if ok := cache.WaitForCacheSync(ctx.Done(), c.deploymentsSynced, c.foosSynced); !ok {
        return fmt.Errorf("failed to wait for caches to sync")
    }

    // 启动 worker
    for i := 0; i < workers; i++ {
        go wait.UntilWithContext(ctx, c.runWorker, time.Second)
    }

    <-ctx.Done()
    return nil
}

func (c *Controller) runWorker(ctx context.Context) {
    for c.processNextWorkItem(ctx) {}
}
```

### processNextWorkItem — 取出并处理

```go
func (c *Controller) processNextWorkItem(ctx context.Context) bool {
    objRef, shutdown := c.workqueue.Get()
    if shutdown { return false }
    defer c.workqueue.Done(objRef)

    err := c.syncHandler(ctx, objRef)  // 核心协调逻辑
    if err == nil {
        c.workqueue.Forget(objRef)     // 成功 → 清除重试计数
        return true
    }

    // 失败 → 重新入队（限速重试）
    c.workqueue.AddRateLimited(objRef)
    return true
}
```

### syncHandler — 核心协调逻辑

```go
func (c *Controller) syncHandler(ctx context.Context, objectRef cache.ObjectName) error {
    // 1. 从缓存获取 Foo 对象
    foo, err := c.foosLister.Foos(objectRef.Namespace).Get(objectRef.Name)
    if errors.IsNotFound(err) {
        return nil  // 已删除，不需要处理
    }

    // 2. 获取期望的 Deployment 名称
    deploymentName := foo.Spec.DeploymentName

    // 3. 尝试获取对应的 Deployment
    deployment, err := c.deploymentsLister.Deployments(foo.Namespace).Get(deploymentName)

    // 4. 如果 Deployment 不存在 → 创建
    if errors.IsNotFound(err) {
        deployment, err = c.kubeclientset.AppsV1().Deployments(foo.Namespace).Create(
            ctx, newDeployment(foo), metav1.CreateOptions{})
    }

    // 5. 如果 Deployment 的副本数和 Foo.Spec 不一致 → 更新
    if foo.Spec.Replicas != nil && *foo.Spec.Replicas != *deployment.Spec.Replicas {
        deployment, err = c.kubeclientset.AppsV1().Deployments(foo.Namespace).Update(
            ctx, newDeployment(foo), metav1.UpdateOptions{})
    }

    // 6. 更新 Foo 的 Status
    err = c.updateFooStatus(ctx, foo, deployment)

    // 7. 记录事件
    c.recorder.Event(foo, corev1.EventTypeNormal, SuccessSynced, MessageResourceSynced)
    return nil
}
```

---

## 控制器的六要素

从 sample-controller 和所有内置控制器中，可以提炼出控制器的六个核心要素：

### 1. Informer + Lister（本地缓存）

```go
// 从 Informer 工厂获取
fooInformer := exampleInformerFactory.Samplecontroller().V1alpha1().Foos()

// Lister 从本地缓存读取（不访问 API Server）
foo, err := c.foosLister.Foos(namespace).Get(name)

// Synced 标志表示缓存是否完成初始同步
c.foosSynced = fooInformer.Informer().HasSynced
```

### 2. Event Handler（事件处理器）

```go
informer.AddEventHandler(cache.ResourceEventHandlerFuncs{
    AddFunc:    func(obj interface{}) { ... },
    UpdateFunc: func(old, new interface{}) { ... },
    DeleteFunc: func(obj interface{}) { ... },
})
```

Event Handler 的职责：**不做业务逻辑**，只负责将相关对象的 key 放入 WorkQueue。

### 3. WorkQueue（工作队列）

```go
queue := workqueue.NewTypedRateLimitingQueue(rateLimiter)
queue.Add(key)            // 入队
key, _ := queue.Get()     // 出队（阻塞）
queue.Done(key)           // 标记完成
queue.Forget(key)         // 清除重试计数
queue.AddRateLimited(key) // 限速重入队
```

WorkQueue 提供：
- **去重**：同一 key 不会重复入队
- **限速重试**：失败后指数退避重试
- **并发安全**：多个 worker 可以安全地并发消费

### 4. Worker（工作协程）

```go
for i := 0; i < workers; i++ {
    go wait.UntilWithContext(ctx, c.worker, time.Second)
}

func (c *Controller) worker(ctx context.Context) {
    for c.processNextWorkItem(ctx) {}
}
```

多个 worker 并行处理队列中的项，提高吞吐量。

### 5. Sync Handler（核心协调逻辑）

```go
func (c *Controller) syncXxx(ctx context.Context, key string) error {
    namespace, name, _ := cache.SplitMetaNamespaceKey(key)

    // 从缓存获取对象
    obj, err := c.xxxLister.Xxx(namespace).Get(name)
    if errors.IsNotFound(err) {
        return nil  // 已删除
    }

    // 计算期望状态和实际状态的差异
    // 执行创建/更新/删除操作
    // 更新 Status

    return nil
}
```

### 6. Event Recorder（事件记录器）

```go
recorder := eventBroadcaster.NewRecorder(scheme.Scheme,
    v1.EventSource{Component: "my-controller"})

// 记录事件
recorder.Event(obj, v1.EventTypeNormal, "Synced", "Resource synced")
recorder.Eventf(obj, v1.EventTypeWarning, "Failed", "Failed: %v", err)
```

通过 `kubectl describe` 可以看到控制器记录的事件。

---

## 设计原则

### 1. 只操作本地缓存读，API Server 写

```go
// 读 → 从 Lister（本地缓存）
obj, _ := c.xxxLister.Xxx(ns).Get(name)

// 写 → 通过 API Client
c.kubeClient.AppsV1().Deployments(ns).Create(ctx, obj, opts)
```

### 2. 深拷贝后再修改

```go
// 从缓存获取的对象不能直接修改！
obj := cachedObj.DeepCopy()
obj.Spec.Replicas = ptr.To[int32](3)
```

### 3. 幂等性

Sync Handler 可能被多次调用（重试、重同步），必须是幂等的：
- 创建前检查是否已存在
- 更新前检查是否需要更新
- 删除前检查是否已删除

### 4. Owner Reference 和终结器

```go
// 设置 OwnerReference → 级联删除
ownerRef := *metav1.NewControllerRef(foo, schema.GroupVersionKind{...})
deployment.OwnerReferences = append(deployment.OwnerReferences, ownerRef)

// 添加 Finalizer → 删除前清理
controllerutil.AddFinalizer(obj, "my-finalizer")
```

### 5. 错误处理

```go
func (c *Controller) handleErr(err error, key string) {
    if err == nil {
        c.queue.Forget(key)     // 成功 → 清除重试计数
        return
    }
    if c.queue.NumRequeues(key) < maxRetries {
        c.queue.AddRateLimited(key)  // 重试
        return
    }
    c.queue.Forget(key)    // 超过重试次数 → 放弃
    utilruntime.HandleError(err)
}
```

---

## 从 sample-controller 到内置控制器

| 特性 | sample-controller | Deployment 控制器 |
|------|------------------|------------------|
| Watch 的资源 | Foo + Deployment | Deployment + ReplicaSet + Pod |
| WorkQueue key | ObjectName | string (namespace/name) |
| Sync 逻辑 | 创建/更新 Deployment | 滚动更新、扩缩容、回滚 |
| 事件处理 | 简单入队 | 通过 OwnerRef 找到父对象入队 |
| 并发 Worker | 2 | 可配置 |

所有控制器的**骨架完全相同**，只有 Sync Handler 的业务逻辑不同。

---

## 推荐学习路径

```
1. 精读 staging/src/k8s.io/sample-controller/（完整读一遍）
2. 对照 pkg/controller/job/job_controller.go（简单的内置控制器）
3. 再看 pkg/controller/deployment/deployment_controller.go（复杂的内置控制器）
```

---

## 下一步

建议阅读 [13 — 实战练习](13-practical-exercises.md)，亲手实践控制器模式。
