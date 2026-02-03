# 12 — 代码生成

> K8s 使用代码生成器自动生成大量样板代码，包括 DeepCopy、客户端、Informer、Lister 等。理解标签系统和生成流程对于开发 CRD 和 Operator 很重要。

**源码位置**：`staging/src/k8s.io/code-generator/`

---

## 代码生成器一览

| 生成器 | 作用 | 输出文件 |
|--------|------|---------|
| `deepcopy-gen` | 生成 `DeepCopy()` 和 `DeepCopyInto()` 方法 | `zz_generated.deepcopy.go` |
| `client-gen` | 生成类型安全的客户端（Clientset） | `client-go/kubernetes/` |
| `informer-gen` | 生成 SharedInformer | `client-go/informers/` |
| `lister-gen` | 生成 Lister（从缓存读取） | `client-go/listers/` |
| `register-gen` | 生成类型注册函数 | `zz_generated.register.go` |
| `conversion-gen` | 生成版本转换函数 | `zz_generated.conversion.go` |
| `defaulter-gen` | 生成默认值设置函数 | `zz_generated.defaults.go` |
| `validation-gen` | 生成验证函数 | `zz_generated.validation.go` |

---

## 标签系统（Tags）

代码生成器通过 Go 注释中的标签来控制行为。

### 包级标签（`doc.go`）

```go
// staging/src/k8s.io/api/core/v1/doc.go

// +k8s:deepcopy-gen=package          // 为包中所有类型生成 DeepCopy
// +k8s:protobuf-gen=package          // 生成 protobuf 序列化
// +k8s:openapi-gen=true              // 生成 OpenAPI 文档
// +k8s:prerelease-lifecycle-gen=true  // 生成预发布生命周期信息
// +groupName=                         // API Group 名称

package v1
```

### 类型级标签

```go
// +k8s:deepcopy-gen=true       // 为此类型生成 DeepCopy
// +k8s:deepcopy-gen=false      // 不为此类型生成 DeepCopy
// +k8s:deepcopy-gen:interfaces=k8s.io/apimachinery/pkg/runtime.Object
//   ↑ 生成 DeepCopyObject() 接口实现
```

### 字段级标签

```go
type PodSpec struct {
    // +optional                          // 字段可选
    // +patchMergeKey=name                // 合并时使用的 key
    // +patchStrategy=merge               // 合并策略
    // +listType=map                      // 列表类型（map / atomic / set）
    // +listMapKey=name                   // 列表的 map key
    Containers []Container `json:"containers" patchStrategy:"merge" patchMergeKey:"name"`

    // +k8s:conversion-gen=false          // 跳过此字段的转换生成
    StringData map[string]string `json:"stringData,omitempty"`
}
```

---

## deepcopy-gen — DeepCopy 生成器

### 触发标签

```go
// 包级：为包中所有导出类型生成
// +k8s:deepcopy-gen=package

// 类型级：为单个类型生成
// +k8s:deepcopy-gen=true

// 生成 runtime.Object 接口
// +k8s:deepcopy-gen:interfaces=k8s.io/apimachinery/pkg/runtime.Object
```

### 生成结果示例

```go
// zz_generated.deepcopy.go

func (in *Pod) DeepCopyInto(out *Pod) {
    *out = *in
    out.TypeMeta = in.TypeMeta
    in.ObjectMeta.DeepCopyInto(&out.ObjectMeta)
    in.Spec.DeepCopyInto(&out.Spec)
    in.Status.DeepCopyInto(&out.Status)
}

func (in *Pod) DeepCopy() *Pod {
    if in == nil { return nil }
    out := new(Pod)
    in.DeepCopyInto(out)
    return out
}

// 实现 runtime.Object 接口
func (in *Pod) DeepCopyObject() runtime.Object {
    if c := in.DeepCopy(); c != nil {
        return c
    }
    return nil
}
```

---

## client-gen — 客户端生成器

生成类型安全的客户端，如 `clientset.Interface`。

### 使用示例

```go
// 生成的客户端
clientset, _ := kubernetes.NewForConfig(config)

// 类型安全的 CRUD 操作
pod, err := clientset.CoreV1().Pods("default").Get(ctx, "my-pod", metav1.GetOptions{})
_, err = clientset.AppsV1().Deployments("default").Create(ctx, deployment, metav1.CreateOptions{})
```

---

## informer-gen 和 lister-gen

### Informer 使用

```go
// 生成的 Informer 工厂
factory := informers.NewSharedInformerFactory(clientset, 30*time.Second)

// 类型安全的 Informer
podInformer := factory.Core().V1().Pods()
deploymentInformer := factory.Apps().V1().Deployments()
```

### Lister 使用

```go
// 生成的 Lister（从本地缓存读取）
podLister := podInformer.Lister()
pod, err := podLister.Pods("default").Get("my-pod")

deploymentLister := deploymentInformer.Lister()
deployments, err := deploymentLister.Deployments("").List(labels.Everything())
```

---

## 执行代码生成

**脚本**：`hack/update-codegen.sh`

```bash
# 运行所有代码生成
hack/update-codegen.sh

# 验证生成的代码是最新的
hack/verify-codegen.sh
```

### 生成流程（简化）

```bash
function codegen::deepcopy() {
    deepcopy-gen \
        --go-header-file "${BOILERPLATE_FILENAME}" \
        --output-file "zz_generated.deepcopy.go" \
        --bounding-dirs "k8s.io/kubernetes,k8s.io/api" \
        "${tag_pkgs[@]}"
}

function codegen::clients() {
    client-gen \
        --output-dir "staging/src/k8s.io/client-go" \
        --clientset-name "kubernetes" \
        --input-base "k8s.io/api" \
        $(printf -- " --input %s" "${gv_dirs[@]}")
}

function codegen::listers() {
    lister-gen \
        --output-dir "staging/src/k8s.io/client-go/listers" \
        "${ext_apis[@]}"
}

function codegen::informers() {
    informer-gen \
        --output-dir "staging/src/k8s.io/client-go/informers" \
        --versioned-clientset-package "k8s.io/client-go/kubernetes" \
        --listers-package "k8s.io/client-go/listers" \
        "${ext_apis[@]}"
}
```

---

## 为自定义类型生成代码

如果你在开发 CRD Operator，可以使用 `code-generator` 为你的自定义类型生成客户端代码：

### 1. 定义类型

```go
// pkg/apis/mygroup/v1/types.go

// +genclient
// +k8s:deepcopy-gen:interfaces=k8s.io/apimachinery/pkg/runtime.Object
type MyResource struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`
    Spec              MyResourceSpec   `json:"spec"`
    Status            MyResourceStatus `json:"status"`
}
```

### 2. 编写 doc.go

```go
// +k8s:deepcopy-gen=package
// +groupName=mygroup.example.com
package v1
```

### 3. 运行代码生成

使用 `kube_codegen.sh` 脚本生成：
- `zz_generated.deepcopy.go` — DeepCopy 方法
- `clientset/` — 类型安全客户端
- `informers/` — SharedInformer
- `listers/` — 缓存 Lister

---

## 识别生成代码

所有生成的文件都有以下特征：
- 文件名以 `zz_generated.` 开头
- 文件头部有 `// Code generated ... DO NOT EDIT.` 注释
- 不应手动修改这些文件

在阅读源码时，**可以跳过生成代码**，专注于手写的业务逻辑。

---

## 下一步

建议阅读 [13 — 实战练习](13-practical-exercises.md)，通过动手实践巩固所学知识。
