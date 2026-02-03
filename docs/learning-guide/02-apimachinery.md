# 02 — apimachinery: 类型系统基石

> apimachinery 是 K8s 一切的基础。理解这里的核心概念，后续阅读其他模块就会顺畅很多。

**源码位置**：`staging/src/k8s.io/apimachinery/`

---

## 核心概念总览

```
runtime.Object ←→ Scheme ←→ GVK (Group/Version/Kind)
      ↓                           ↓
  所有 K8s 对象             类型的身份标识
  的统一接口              （如 apps/v1/Deployment）
```

---

## 1. runtime.Object — 万物之祖

**文件**：`pkg/runtime/interfaces.go:337-340`

```go
type Object interface {
    GetObjectKind() schema.ObjectKind
    DeepCopyObject() Object
}
```

所有 K8s API 对象（Pod、Service、Deployment 等）都实现了这个接口。它只有两个方法：
- `GetObjectKind()` — 返回对象的类型信息（GVK）
- `DeepCopyObject()` — 深拷贝（由代码生成器自动生成）

### 相关接口

| 接口 | 文件位置 | 作用 |
|------|---------|------|
| `ObjectCreater` | `interfaces.go:294-297` | 根据 GVK 创建新对象 |
| `ObjectTyper` | `interfaces.go:281-292` | 查询对象的 GVK |
| `ObjectConvertor` | `interfaces.go:265-279` | 不同版本间转换 |
| `Encoder` | `interfaces.go:52-70` | 序列化对象 |
| `Decoder` | `interfaces.go:104-113` | 反序列化对象 |

---

## 2. Scheme — 类型注册表（核心中的核心）

**文件**：`pkg/runtime/scheme.go:50-95`

Scheme 是一个类型注册表，维护 Go struct 和 GVK 之间的双向映射：

```go
type Scheme struct {
    // GVK → Go 类型（正向映射）
    gvkToType map[schema.GroupVersionKind]reflect.Type

    // Go 类型 → GVK（反向映射）
    typeToGVK map[reflect.Type][]schema.GroupVersionKind

    // 默认值函数
    defaulterFuncs map[reflect.Type]func(interface{})

    // 类型转换器
    converter *conversion.Converter

    // 版本优先级
    versionPriority map[string][]string
}
```

### 关键方法

#### 注册类型 — `AddKnownTypes`（`scheme.go:147-161`）

```go
func (s *Scheme) AddKnownTypes(gv schema.GroupVersion, types ...Object) {
    for _, obj := range types {
        t := reflect.TypeOf(obj).Elem()
        s.AddKnownTypeWithName(gv.WithKind(t.Name()), obj)
    }
}
```

**使用示例**（各 API 包的 `register.go`）：
```go
scheme.AddKnownTypes(SchemeGroupVersion,
    &Pod{},
    &PodList{},
    &Service{},
    &ServiceList{},
)
```

#### 创建对象 — `New`（`scheme.go:304-315`）

```go
func (s *Scheme) New(kind schema.GroupVersionKind) (Object, error) {
    if t, exists := s.gvkToType[kind]; exists {
        return reflect.New(t).Interface().(Object), nil
    }
    return nil, NewNotRegisteredErrForKind(s.schemeName, kind)
}
```

根据 GVK 创建一个新的空对象实例。这就是为什么每个类型都要注册到 Scheme 中。

#### 查询类型 — `ObjectKinds`（`scheme.go:252-281`）

```go
func (s *Scheme) ObjectKinds(obj Object) ([]schema.GroupVersionKind, bool, error) {
    t := reflect.TypeOf(obj).Elem()
    gvks, ok := s.typeToGVK[t]
    if !ok {
        return nil, false, NewNotRegisteredErrForType(s.schemeName, t)
    }
    return gvks, unversionedType, nil
}
```

#### 版本转换 — `ConvertToVersion`（`scheme.go:477-479`）

```go
func (s *Scheme) ConvertToVersion(in Object, target GroupVersioner) (Object, error) {
    return s.convertToVersion(true, in, target)
}
```

在不同 API 版本之间转换对象（如 v1beta1 → v1）。

#### 设置默认值 — `Default`（`scheme.go:354-359`）

```go
func (s *Scheme) Default(src Object) {
    if fn, ok := s.defaulterFuncs[reflect.TypeOf(src)]; ok {
        fn(src)
    }
}
```

---

## 3. GVK 和 GVR

### GVK — Group/Version/Kind（类型标识）

```
例子：apps/v1/Deployment
      ↓    ↓    ↓
    Group Version Kind
```

- **Group**：API 组（如 `apps`、`batch`、`networking.k8s.io`，核心组为空 `""`）
- **Version**：版本（如 `v1`、`v1beta1`）
- **Kind**：类型名（如 `Deployment`、`Pod`）

### GVR — Group/Version/Resource（API 路径标识）

```
例子：apps/v1/deployments
      ↓    ↓       ↓
    Group Version Resource（通常是 Kind 的小写复数形式）
```

GVR 决定了 REST API 的路径：
```
/apis/{group}/{version}/namespaces/{ns}/{resource}/{name}
/apis/apps/v1/namespaces/default/deployments/nginx
```

核心组的路径特殊：
```
/api/v1/namespaces/default/pods/my-pod
```

---

## 4. TypeMeta — 对象的类型标识

**文件**：`pkg/runtime/types.go:38-43`

```go
type TypeMeta struct {
    APIVersion string `json:"apiVersion,omitempty"`
    Kind       string `json:"kind,omitempty"`
}
```

每个 K8s 对象的 JSON/YAML 中都有这两个字段：

```yaml
apiVersion: apps/v1    # Group/Version
kind: Deployment       # Kind
```

---

## 5. ObjectMeta — 对象的通用元数据

**文件**：`pkg/apis/meta/v1/types.go:111-276`

```go
type ObjectMeta struct {
    Name                       string            // 对象名称
    GenerateName               string            // 名称前缀（自动生成后缀）
    Namespace                  string            // 命名空间
    UID                        types.UID         // 全局唯一标识
    ResourceVersion            string            // 乐观并发版本号
    Generation                 int64             // Spec 变更计数器
    CreationTimestamp          Time              // 创建时间
    DeletionTimestamp          *Time             // 删除时间（优雅删除）
    DeletionGracePeriodSeconds *int64            // 优雅删除等待秒数
    Labels                     map[string]string // 标签（用于选择器匹配）
    Annotations                map[string]string // 注解（存储非标识性元数据）
    OwnerReferences            []OwnerReference  // 所有者引用（级联删除）
    Finalizers                 []string          // 终结器（删除前的清理钩子）
    ManagedFields              []ManagedFieldsEntry // 字段管理器（SSA）
}
```

### 关键字段解析

| 字段 | 作用 | 使用场景 |
|------|------|---------|
| `ResourceVersion` | etcd 的修改版本号 | 乐观并发控制、Watch 断点续传 |
| `Generation` | Spec 变更的计数器 | 控制器判断是否有新的期望状态 |
| `OwnerReferences` | 指向父对象 | ReplicaSet → Deployment，Pod → ReplicaSet |
| `Finalizers` | 删除保护 | Namespace 删除前清理所有资源 |
| `Labels` | 键值对标签 | Service 通过 label selector 选择 Pod |
| `Annotations` | 键值对注解 | 存储 Ingress 配置、部署历史等 |

### OwnerReference

**文件**：`types.go:295-320`

```go
type OwnerReference struct {
    APIVersion         string    // 所有者的 API 版本
    Kind               string    // 所有者的类型
    Name               string    // 所有者的名称
    UID                types.UID // 所有者的 UID
    Controller         *bool     // 是否是控制器
    BlockOwnerDeletion *bool     // 是否阻塞所有者删除
}
```

这是 K8s 级联删除的基础：删除 Deployment 时，通过 OwnerReference 找到并删除它的 ReplicaSet，进而删除 Pod。

---

## 6. ListMeta — 列表的元数据

**文件**：`types.go:61-95`

```go
type ListMeta struct {
    ResourceVersion    string // 列表的版本号
    Continue           string // 分页继续令牌
    RemainingItemCount *int64 // 剩余项数
}
```

用于 List 操作的分页：
```
GET /api/v1/pods?limit=100&continue=xxxxx
```

---

## 7. Condition — 通用条件类型

**文件**：`types.go:1589-1635`

```go
type Condition struct {
    Type               string          // 条件类型（如 "Ready", "Available"）
    Status             ConditionStatus // True / False / Unknown
    ObservedGeneration int64           // 观察到的 Generation
    LastTransitionTime Time            // 最后状态转换时间
    Reason             string          // 机器可读的原因
    Message            string          // 人类可读的消息
}
```

Condition 是 K8s 对象状态报告的标准方式。例如 Deployment 的 Status 中会有 `Available`、`Progressing` 等条件。

---

## 8. Watch — 实时变更通知

**文件**：`pkg/watch/watch.go:29-83`

```go
type Interface interface {
    Stop()
    ResultChan() <-chan Event
}

type EventType string
const (
    Added    EventType = "ADDED"
    Modified EventType = "MODIFIED"
    Deleted  EventType = "DELETED"
    Bookmark EventType = "BOOKMARK"
    Error    EventType = "ERROR"
)

type Event struct {
    Type   EventType
    Object runtime.Object
}
```

Watch 是 K8s 的核心通信机制。控制器通过 Watch API Server 获取资源变更通知，而不是轮询。

---

## 9. Quantity — 资源量表示

**文件**：`pkg/api/resource/quantity.go:103-114`

```go
type Quantity struct {
    i int64Amount   // 整数表示（精确）
    d infDecAmount  // 小数表示（大数）
    s string        // 字符串缓存
    Format          // 格式（BinarySI / DecimalSI）
}
```

K8s 使用定点数（而非浮点数）表示资源量，确保精确计算：

| 格式 | 示例 | 含义 |
|------|------|------|
| BinarySI | `128Mi` | 128 * 2^20 = 134,217,728 |
| DecimalSI | `500m` | 0.5（千分之五百）|
| DecimalSI | `1.5Gi` | 1.5 * 10^9 |

---

## 10. Label Selector — 标签选择器

**文件**：`pkg/labels/selector.go:63-90`

```go
type Selector interface {
    Matches(Labels) bool
    Empty() bool
    String() string
    Add(r ...Requirement) Selector
    Requirements() (requirements Requirements, selectable bool)
    RequiresExactMatch(label string) (value string, found bool)
}
```

支持的操作符：
- `In` / `NotIn` — 集合匹配
- `Equals` / `NotEquals` — 精确匹配
- `Exists` / `DoesNotExist` — 存在性检查
- `GreaterThan` / `LessThan` — 数值比较

---

## 11. Sets — 集合工具

**文件**：`pkg/util/sets/set.go`

```go
type Set[T comparable] map[T]Empty

// 常用操作
s := sets.New[string]("a", "b", "c")
s.Has("a")              // true
s.Insert("d")           // 添加
s.Delete("a")           // 删除
s.Difference(other)     // 差集
s.Union(other)          // 并集
s.Intersection(other)   // 交集
```

这个泛型 Set 在整个 K8s 代码库中被广泛使用。

---

## 总结：关键概念关系图

```
                    ┌─────────────┐
                    │   Scheme    │
                    │ (类型注册表)  │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              ↓            ↓            ↓
        AddKnownTypes    New()    ConvertToVersion
              ↓            ↓            ↓
     ┌────────────┐  ┌─────────┐  ┌──────────┐
     │ Go struct  │  │ 创建对象 │  │ 版本转换  │
     │ ←→ GVK    │  │ by GVK  │  │ v1↔v1beta1│
     └────────────┘  └─────────┘  └──────────┘

    每个 K8s 对象:
    ┌─────────────────────────────────────┐
    │ TypeMeta    (apiVersion + kind)     │ ← 我是什么类型
    │ ObjectMeta  (name, namespace, ...)  │ ← 我叫什么、在哪里
    │ Spec        (期望状态)               │ ← 用户声明的
    │ Status      (实际状态)               │ ← 系统观察的
    └─────────────────────────────────────┘
```

---

## 下一步

理解了类型系统后，建议阅读 [03 — API 资源类型定义](03-api-types.md)，看看具体的 Pod、Deployment 等类型长什么样。
