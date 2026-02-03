# 04 — client-go: 客户端库与 Informer 机制

> client-go 是 K8s 控制器的基础设施。理解 Informer 机制是理解所有控制器的前提。

**源码位置**：`staging/src/k8s.io/client-go/`

**架构文档**：`staging/src/k8s.io/client-go/ARCHITECTURE.md`

---

## 核心数据流

```
                            API Server
                                │
                    ┌───────────┴───────────┐
                    │      Reflector        │   List + Watch
                    │  (reflector.go)       │
                    └───────────┬───────────┘
                                │
                    ┌───────────┴───────────┐
                    │      DeltaFIFO       │   变更事件队列
                    │  (delta_fifo.go)     │
                    └───────────┬───────────┘
                                │
                    ┌───────────┴───────────┐
                    │   Indexer / Store     │   本地缓存
                    │  (store.go)          │
                    └───────────┬───────────┘
                                │
                    ┌───────────┴───────────┐
                    │   Event Handlers     │   OnAdd / OnUpdate / OnDelete
                    │                      │
                    └───────────┬───────────┘
                                │
                    ┌───────────┴───────────┐
                    │     WorkQueue        │   去重的工作队列
                    │  (workqueue/)        │
                    └───────────┬───────────┘
                                │
                    ┌───────────┴───────────┐
                    │  Controller Logic    │   Reconcile（业务逻辑）
                    │  (你的 syncHandler)   │
                    └──────────────────────┘
```

---

## 1. Reflector — 从 API Server 获取数据

**文件**：`tools/cache/reflector.go`

Reflector 负责 List + Watch API Server，将数据推入 DeltaFIFO。

### 结构体（`reflector.go:87-148`）

```go
type Reflector struct {
    name               string               // 标识名称
    store              ReflectorStore        // 目标存储（DeltaFIFO）
    listerWatcher      ListerWatcherWithContext // List+Watch 接口
    backoffManager     wait.BackoffManager   // 重试退避
    resyncPeriod       time.Duration         // 全量重同步周期
    lastSyncResourceVersion string           // 上次同步的版本号
    WatchListPageSize  int64                 // 分页大小
}
```

### 核心方法

#### `Run`（`reflector.go:357-373`）

```go
func (r *Reflector) RunWithContext(ctx context.Context) {
    wait.BackoffUntil(func() {
        if err := r.ListAndWatchWithContext(ctx); err != nil {
            r.watchErrorHandler(ctx, r, err)
        }
    }, r.backoffManager, true, ctx.Done())
}
```

#### `ListAndWatch`（`reflector.go:408-447`）

工作流程：
1. **List**：获取资源的完整列表，建立基线
2. **Watch**：从 List 返回的 ResourceVersion 开始，监听后续变更
3. 如果 Watch 断开，重新 List + Watch

---

## 2. DeltaFIFO — 变更事件队列

**文件**：`tools/cache/delta_fifo.go`

DeltaFIFO 是一个特殊的队列：对同一个对象的多次变更会被合并到一起。

### 事件类型（`delta_fifo.go:166-193`）

```go
type DeltaType string

const (
    Added       DeltaType = "Added"
    Updated     DeltaType = "Updated"
    Deleted     DeltaType = "Deleted"
    Replaced    DeltaType = "Replaced"   // List 替换
    Sync        DeltaType = "Sync"       // 周期性重同步
)

type Delta struct {
    Type   DeltaType
    Object interface{}
}

type Deltas []Delta  // 同一对象的多个变更
```

### 结构体（`delta_fifo.go:104-146`）

```go
type DeltaFIFO struct {
    lock   sync.RWMutex
    cond   sync.Cond
    items  map[string]Deltas  // key → 变更列表
    queue  []string           // FIFO 顺序
    keyFunc KeyFunc           // 对象 → key 的函数
}
```

### 关键方法

```go
// 添加对象变更
func (f *DeltaFIFO) Add(obj interface{}) error    // 添加 Added 事件
func (f *DeltaFIFO) Update(obj interface{}) error  // 添加 Updated 事件
func (f *DeltaFIFO) Delete(obj interface{}) error  // 添加 Deleted 事件

// 消费事件（阻塞）
func (f *DeltaFIFO) Pop(process PopProcessFunc) (interface{}, error)
```

`Pop` 方法会阻塞直到队列非空，取出一个对象的所有 Deltas 交给处理函数。

---

## 3. Store / Indexer — 本地缓存

**文件**：`tools/cache/store.go`

### Store 接口（`store.go:41-73`）

```go
type Store interface {
    Add(obj interface{}) error
    Update(obj interface{}) error
    Delete(obj interface{}) error
    List() []interface{}
    ListKeys() []string
    Get(obj interface{}) (item interface{}, exists bool, err error)
    GetByKey(key string) (item interface{}, exists bool, err error)
    Replace([]interface{}, string) error
    Resync() error
}
```

### Indexer 接口（扩展 Store，支持索引）

```go
type Indexer interface {
    Store
    // 按索引查询
    Index(indexName string, obj interface{}) ([]interface{}, error)
    IndexKeys(indexName, indexedValue string) ([]string, error)
    ByIndex(indexName, indexedValue string) ([]interface{}, error)
    GetIndexers() Indexers
    AddIndexers(newIndexers Indexers) error
}
```

### 线程安全实现（`thread_safe_store.go:239-245`）

```go
type threadSafeMap struct {
    lock  sync.RWMutex
    items map[string]interface{}   // key → 对象
    index *storeIndex              // 索引
}
```

**重要概念**：控制器从 Indexer/Lister 读取数据时，读的是**本地缓存**，不是 API Server。这大幅减少了 API Server 的压力。

---

## 4. SharedInformer — 共享的事件分发器

**文件**：`tools/cache/shared_informer.go`

多个控制器可以共享同一个 Informer（共享一个 API Server 连接和本地缓存）。

### 接口（`shared_informer.go:140-238`）

```go
type SharedInformer interface {
    // 注册事件处理器
    AddEventHandler(handler ResourceEventHandler) (ResourceEventHandlerRegistration, error)
    AddEventHandlerWithResyncPeriod(handler ResourceEventHandler, resyncPeriod time.Duration)

    // 获取本地缓存
    GetStore() Store

    // 启动
    Run(stopCh <-chan struct{})

    // 缓存是否同步完成
    HasSynced() bool
}

type SharedIndexInformer interface {
    SharedInformer
    AddIndexers(indexers Indexers) error
    GetIndexer() Indexer
}
```

### 事件处理器

```go
type ResourceEventHandler interface {
    OnAdd(obj interface{}, isInInitialList bool)
    OnUpdate(oldObj, newObj interface{})
    OnDelete(obj interface{})
}

// 便捷结构体
type ResourceEventHandlerFuncs struct {
    AddFunc    func(obj interface{})
    UpdateFunc func(oldObj, newObj interface{})
    DeleteFunc func(obj interface{})
}
```

### 内部实现（`shared_informer.go:420-460`）

```go
type sharedIndexInformer struct {
    indexer    Indexer         // 本地缓存
    controller Controller     // 管理 Reflector
    processor  *sharedProcessor // 事件分发给多个 handler
}
```

---

## 5. WorkQueue — 工作队列

**文件**：`util/workqueue/`

### 基础队列（`queue.go:30-38`）

```go
type TypedInterface[T comparable] interface {
    Add(item T)             // 添加项
    Len() int               // 队列长度
    Get() (item T, shutdown bool) // 获取项（阻塞）
    Done(item T)            // 标记完成
    ShutDown()              // 关闭
    ShuttingDown() bool     // 是否正在关闭
}
```

**去重机制**：同一个 key 在队列中只会出现一次。如果正在处理某个 key 时又收到该 key 的变更，会在 `Done()` 后重新入队。

```go
type Typed[t comparable] struct {
    queue      Queue[t]        // 待处理的有序列表
    dirty      sets.Set[t]     // 已添加但未处理的集合
    processing sets.Set[t]     // 正在处理的集合
}
```

### Add 方法（`queue.go:227-251`）

```go
func (q *Typed[T]) Add(item T) {
    if q.shuttingDown { return }
    if q.dirty.Has(item) {    // 已在 dirty 集合中，不重复添加
        return
    }
    q.dirty.Insert(item)
    if q.processing.Has(item) { // 正在处理中，等 Done 后重新入队
        return
    }
    q.queue.Push(item)
    q.cond.Signal()            // 唤醒等待的 Get()
}
```

### 延迟队列（`delaying_queue.go:37-41`）

```go
type TypedDelayingInterface[T comparable] interface {
    TypedInterface[T]
    AddAfter(item T, duration time.Duration)  // 延迟入队
}
```

### 限速队列（`rate_limiting_queue.go:26-40`）

```go
type TypedRateLimitingInterface[T comparable] interface {
    TypedDelayingInterface[T]
    AddRateLimited(item T)    // 按限速规则入队
    Forget(item T)            // 清除重试计数
    NumRequeues(item T) int   // 查看重试次数
}
```

限速队列是控制器最常用的队列类型，支持指数退避重试。

---

## 6. REST Config — 客户端配置

**文件**：`rest/config.go:55-165`

```go
type Config struct {
    Host        string          // API Server 地址
    APIPath     string          // API 路径前缀
    Username    string          // Basic Auth 用户名
    Password    string          // Basic Auth 密码
    BearerToken string          // Bearer Token
    TLSClientConfig             // TLS 证书配置
    QPS         float32         // 请求限速（默认 5）
    Burst       int             // 突发请求数（默认 10）
    Timeout     time.Duration   // 请求超时
}
```

### 加载 kubeconfig

```go
// 从 kubeconfig 文件加载配置
config, err := clientcmd.BuildConfigFromFlags("", kubeConfigPath)

// 在 Pod 内使用 ServiceAccount
config, err := rest.InClusterConfig()
```

---

## 7. 完整使用示例

```go
// 1. 创建客户端
config, _ := clientcmd.BuildConfigFromFlags("", kubeconfig)
clientset, _ := kubernetes.NewForConfig(config)

// 2. 创建 Informer 工厂
factory := informers.NewSharedInformerFactory(clientset, 30*time.Second)

// 3. 获取特定资源的 Informer
podInformer := factory.Core().V1().Pods()

// 4. 注册事件处理器
podInformer.Informer().AddEventHandler(cache.ResourceEventHandlerFuncs{
    AddFunc: func(obj interface{}) {
        pod := obj.(*v1.Pod)
        fmt.Printf("Pod added: %s\n", pod.Name)
    },
    UpdateFunc: func(old, new interface{}) { ... },
    DeleteFunc: func(obj interface{}) { ... },
})

// 5. 启动 Informer
factory.Start(stopCh)
factory.WaitForCacheSync(stopCh)

// 6. 从缓存读取（不访问 API Server）
pod, _ := podInformer.Lister().Pods("default").Get("my-pod")
```

---

## 推荐阅读顺序

```
1. reflector.go      — List+Watch 机制
2. delta_fifo.go     — 变更事件队列
3. store.go          — 本地缓存接口
4. shared_informer.go — SharedInformer 实现
5. workqueue/queue.go — 工作队列
6. workqueue/rate_limiting_queue.go — 限速队列
```

---

## 下一步

理解了 client-go 后，建议阅读 [09 — 控制器模式精读](09-controller-pattern.md)，看看这些组件是如何组装成一个完整控制器的。
