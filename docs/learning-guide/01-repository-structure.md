# 01 — 仓库结构总览

> 在阅读源码之前，先建立对整个仓库的宏观认知。

---

## 顶层目录结构

```
kubernetes/
├── cmd/          # 所有可执行二进制的入口 (main.go)
├── pkg/          # 核心业务逻辑（内部包，不对外发布）
├── staging/      # 可独立发布的库（client-go、apimachinery 等）
├── api/          # OpenAPI 规范和 API 验证规则
├── hack/         # ~100 个开发辅助脚本（构建、测试、代码生成、验证）
├── build/        # 构建基础设施（Docker 镜像、release 脚本）
├── test/         # 集成测试、E2E 测试、模糊测试
├── vendor/       # Go vendor 依赖
├── plugin/       # 插件基础设施
├── cluster/      # 集群部署脚本
├── third_party/  # 第三方代码
├── docs/         # 文档
├── logo/         # Kubernetes 标志
├── CHANGELOG/    # 发布日志
├── go.mod        # Go 模块定义
├── go.work       # Go Workspace（单仓多模块协调）
└── Makefile      # 构建入口（-> build/root/Makefile）
```

---

## cmd/ — 二进制入口

每个子目录对应一个可执行文件。所有组件都遵循相同的启动模式：

```go
func main() {
    command := app.NewXxxCommand()  // 创建 Cobra 命令
    code := cli.Run(command)        // 执行
    os.Exit(code)
}
```

### 核心组件

| 组件 | 入口文件 | 命令构建 | 说明 |
|------|---------|---------|------|
| **kube-apiserver** | `cmd/kube-apiserver/apiserver.go` | `cmd/kube-apiserver/app/server.go` | API 服务器 |
| **kube-controller-manager** | `cmd/kube-controller-manager/controller-manager.go` | `cmd/kube-controller-manager/app/controllermanager.go` | 控制器管理器 |
| **kube-scheduler** | `cmd/kube-scheduler/scheduler.go` | `cmd/kube-scheduler/app/server.go` | 调度器 |
| **kubelet** | `cmd/kubelet/kubelet.go` | `cmd/kubelet/app/server.go` | 节点代理 |
| **kube-proxy** | `cmd/kube-proxy/proxy.go` | `cmd/kube-proxy/app/` | 网络代理 |
| **kubectl** | `cmd/kubectl/kubectl.go` | `staging/.../kubectl/pkg/cmd/` | CLI 客户端 |
| **kubeadm** | `cmd/kubeadm/kubeadm.go` | `cmd/kubeadm/app/` | 集群初始化工具 |

### 工具命令

| 命令 | 作用 |
|------|------|
| `kubectl-convert` | API 版本转换 |
| `kubemark` | 空心节点模拟（用于性能测试） |
| `gendocs / genman / genkubedocs` | 文档生成 |
| `import-boss / importverifier` | 导入规则验证 |
| `dependencycheck` | 依赖检查 |

> **阅读建议**：先读 `cmd/kube-apiserver/apiserver.go`，只有十几行，看清启动骨架。

---

## pkg/ — 核心业务逻辑

```
pkg/
├── apis/                    # 26 个 API Group 的内部类型定义和验证
│   ├── core/                #   Pod、Service、ConfigMap、Node 等核心类型
│   ├── apps/                #   Deployment、StatefulSet、DaemonSet
│   ├── batch/               #   Job、CronJob
│   ├── networking/          #   Ingress、NetworkPolicy
│   ├── rbac/                #   Role、ClusterRole、Binding
│   ├── storage/             #   StorageClass、PV、CSI
│   └── ...                  #   还有 20+ 个 API Group
│
├── controller/              # 38 个控制器的实现
│   ├── deployment/          #   Deployment 控制器
│   ├── replicaset/          #   ReplicaSet 控制器
│   ├── job/                 #   Job 控制器
│   ├── daemon/              #   DaemonSet 控制器
│   ├── statefulset/         #   StatefulSet 控制器
│   ├── garbagecollector/    #   垃圾回收控制器
│   ├── namespace/           #   Namespace 控制器
│   └── ...
│
├── kubelet/                 # kubelet 实现（46 个子目录）
│   ├── kubelet.go           #   主结构体
│   ├── pod_workers.go       #   Pod Worker 状态机
│   ├── pleg/                #   Pod 生命周期事件生成器
│   ├── probe/               #   健康检查
│   ├── eviction/            #   驱逐管理
│   └── ...
│
├── scheduler/               # 调度器实现
│   ├── scheduler.go         #   主结构体
│   ├── schedule_one.go      #   调度一个 Pod 的完整流程
│   └── framework/           #   调度框架和插件
│
├── registry/                # 各资源类型的 REST 存储实现（etcd 操作）
├── controlplane/            # 控制平面启动逻辑
├── kubeapiserver/           # API Server 特有配置
├── proxy/                   # kube-proxy 实现
├── volume/                  # 存储卷实现
├── auth/                    # 认证实现
├── printers/                # 输出格式化
├── features/                # Feature Gate 定义
└── util/                    # 26 个通用工具包
```

---

## staging/ — 可独立发布的库

位于 `staging/src/k8s.io/`，这些包会被发布为独立的 Go module。

### 必读库（按优先级排序）

| 包名 | 说明 | 优先级 |
|------|------|--------|
| `apimachinery` | 类型系统基石：runtime.Object、Scheme、ObjectMeta | ⭐⭐⭐⭐⭐ |
| `api` | 所有 API 资源的外部类型定义 | ⭐⭐⭐⭐⭐ |
| `client-go` | Go 客户端：Informer、Lister、WorkQueue | ⭐⭐⭐⭐⭐ |
| `apiserver` | 通用 API Server 框架 | ⭐⭐⭐⭐ |
| `code-generator` | 代码生成工具链 | ⭐⭐⭐ |
| `kubectl` | kubectl 命令实现 | ⭐⭐⭐ |

### 示例项目（强烈推荐）

| 包名 | 说明 |
|------|------|
| `sample-controller` | 完整的控制器示例，**初学者必读** |
| `sample-apiserver` | 自定义 API Server 示例 |
| `sample-cli-plugin` | kubectl 插件示例 |

### 其他重要库

| 包名 | 说明 |
|------|------|
| `apiextensions-apiserver` | CRD 支持 |
| `kube-aggregator` | API 聚合 |
| `component-base` | 组件通用工具（日志、指标、Feature Gate） |
| `cri-api` | 容器运行时接口（CRI） |
| `pod-security-admission` | Pod 安全准入 |
| `dynamic-resource-allocation` | 动态资源分配 |

---

## 构建系统

### Makefile 常用目标

```bash
# 构建所有组件
make

# 只构建特定组件
make WHAT=cmd/kubectl
make WHAT=cmd/kube-apiserver

# 运行单元测试
make test

# 运行特定包的测试
make test WHAT=./pkg/controller/deployment/...

# 代码验证（格式、lint、导入等）
make verify
```

### hack/ 常用脚本

```bash
# 本地启动开发集群（不需要 Docker 镜像）
hack/local-up-cluster.sh

# 更新所有生成代码
hack/update-codegen.sh

# 更新 vendor 依赖
hack/update-vendor.sh

# 验证所有规则
hack/verify-all.sh
```

---

## Go Workspace

K8s 使用 Go 1.18+ 的 Workspace 模式（`go.work`），将主模块和 31 个 staging 包组合在一起：

```go
// go.work
go 1.24.0

use .
use ./staging/src/k8s.io/api
use ./staging/src/k8s.io/apimachinery
use ./staging/src/k8s.io/client-go
// ... 28 个更多的 staging 包
```

这种设计允许：
- **单仓开发**：所有代码在一个仓库中修改
- **独立发布**：staging 包可以发布为独立的 Go module
- **版本协调**：所有包使用一致的版本

---

## 测试结构

```
test/
├── e2e/              # 端到端测试（27 个子目录，覆盖所有功能）
├── integration/      # 集成测试（63 个子目录）
├── e2e_node/         # 节点级别 E2E 测试
├── e2e_kubeadm/      # kubeadm 测试
├── framework/        # 测试框架和工具
├── conformance/      # 一致性测试套件
├── fuzz/             # 模糊测试
├── images/           # 测试用容器镜像
├── fixtures/         # 测试数据
└── utils/            # 测试工具
```

---

## 下一步

理解了仓库结构后，建议阅读 [02 — apimachinery 类型系统基石](02-apimachinery.md)。
