# 13 — 实战练习

> 阅读源码的最好方式是带着问题阅读。以下练习帮助你在真实代码中追踪 K8s 的核心流程。

---

## 练习 1：追踪一个 kubectl 命令

**问题**：执行 `kubectl create deployment nginx --image=nginx` 时，从命令输入到 Pod 在节点上运行，经历了哪些步骤？

### 追踪路线

```
1. kubectl 入口
   cmd/kubectl/kubectl.go
   └─ staging/.../kubectl/pkg/cmd/create/create_deployment.go

2. kubectl 发送 HTTP 请求
   staging/.../client-go/rest/ → POST /apis/apps/v1/namespaces/default/deployments

3. kube-apiserver 接收请求
   Handler Chain: 认证 → 授权 → 准入 → 存储
   └─ staging/.../apiserver/pkg/endpoints/handlers/create.go

4. 写入 etcd
   pkg/registry/apps/deployment/storage/storage.go

5. Deployment 控制器 Watch 到变化
   pkg/controller/deployment/deployment_controller.go
   └─ syncDeployment() → 创建 ReplicaSet

6. ReplicaSet 控制器 Watch 到变化
   pkg/controller/replicaset/replica_set.go
   └─ syncReplicaSet() → 创建 Pod

7. kube-scheduler Watch 到未调度的 Pod
   pkg/scheduler/schedule_one.go
   └─ ScheduleOne() → Filter → Score → Bind

8. kubelet Watch 到被调度到本节点的 Pod
   pkg/kubelet/kubelet.go
   └─ SyncPod() → 通过 CRI 创建容器
```

### 动手操作

1. 从 `cmd/kubectl/kubectl.go` 开始，追踪 `create` 子命令
2. 在 `pkg/controller/deployment/deployment_controller.go` 的 `syncDeployment` 中加日志
3. 在 `pkg/scheduler/schedule_one.go` 的 `ScheduleOne` 中加日志
4. 用 `hack/local-up-cluster.sh` 启动本地集群，观察日志

---

## 练习 2：阅读 Job 控制器

**目标**：完整理解一个简单控制器的实现。

**文件**：`pkg/controller/job/job_controller.go`

### 回答以下问题

1. **它 Watch 了哪些资源？**
   - 提示：看 `NewController` 函数中的 `AddEventHandler` 调用

2. **WorkQueue 的 key 是什么格式？**
   - 提示：看 `enqueue` 和 `KeyFunc` 的使用

3. **syncJob 的核心逻辑是什么？**
   - 提示：追踪 `syncJob` 方法的完整流程
   - 它如何计算需要创建/删除的 Pod 数？
   - 它如何判断 Job 是否完成？

4. **如何处理错误和重试？**
   - 提示：看 `handleErr` 方法和 `queue.AddRateLimited`

5. **Expectations 是什么？**
   - 提示：看 `expectations` 字段和 `controller.ControllerExpectationsInterface`
   - 为什么需要这个机制？

### 验证理解

```bash
# 创建一个 Job
kubectl create job test --image=busybox -- echo "hello"

# 观察 Job 控制器的行为
kubectl describe job test
kubectl get pods --show-labels
```

---

## 练习 3：理解 Pod 从创建到运行的完整路径

**目标**：追踪一个 Pod 从 API Server 存储到 kubelet 启动容器的完整代码路径。

### 关键代码位置

```
API Server 端：
├── pkg/registry/core/pod/storage/storage.go     → Pod 存储
├── pkg/registry/core/pod/strategy.go            → Pod 策略（验证、默认值）
└── pkg/apis/core/validation/validation.go       → Pod 验证

调度器端：
├── pkg/scheduler/schedule_one.go                → 调度入口
├── pkg/scheduler/framework/plugins/             → 调度插件
└── pkg/scheduler/schedule_one.go: bind()        → 绑定 Pod 到节点

kubelet 端：
├── pkg/kubelet/kubelet.go: syncLoop()           → 主循环
├── pkg/kubelet/pod_workers.go                   → Pod Worker
├── pkg/kubelet/kubelet_pods.go: SyncPod()       → Pod 同步
└── CRI 调用                                     → 实际创建容器
```

### 追踪练习

1. 在 `pkg/registry/core/pod/strategy.go` 中找到 `PrepareForCreate` 方法，看 API Server 在存储 Pod 前做了什么
2. 在 `pkg/scheduler/schedule_one.go` 中找到 `findNodesThatFitPod`，理解 Filter 阶段
3. 在 `pkg/kubelet/kubelet_pods.go` 中找到 `SyncPod`，理解 kubelet 的容器创建流程

---

## 练习 4：对比 Deployment 的两种更新策略

**目标**：理解 Recreate 和 RollingUpdate 策略的实现差异。

**文件**：
- `pkg/controller/deployment/recreate.go`
- `pkg/controller/deployment/rolling.go`

### 问题

1. Recreate 策略的步骤是什么？
   - 先缩容旧 ReplicaSet 到 0 → 再扩容新 ReplicaSet

2. RollingUpdate 策略如何控制节奏？
   - MaxUnavailable 和 MaxSurge 是如何计算和应用的？

3. 如何判断 Deployment 是否完成？
   - 看 `deploymentutil.DeploymentComplete()` 函数

### 验证

```bash
# 创建 Deployment
kubectl create deployment nginx --image=nginx --replicas=3

# 观察 RollingUpdate
kubectl set image deployment/nginx nginx=nginx:1.19 --record
kubectl rollout status deployment/nginx

# 观察 Recreate
kubectl patch deployment nginx -p '{"spec":{"strategy":{"type":"Recreate"}}}'
kubectl set image deployment/nginx nginx=nginx:1.20
```

---

## 练习 5：理解 Informer 的 List+Watch 机制

**目标**：通过阅读代码理解 Informer 如何保持本地缓存与 API Server 同步。

**文件**：`staging/src/k8s.io/client-go/tools/cache/reflector.go`

### 问题

1. `ListAndWatch` 的流程是什么？
2. 当 Watch 连接断开时如何恢复？
3. ResourceVersion 在 List+Watch 中扮演什么角色？
4. DeltaFIFO 的 `Replace` 操作做了什么？（List 重新同步时调用）

---

## 练习 6：为 K8s 源码写一个简单的修改

**目标**：亲身体验 K8s 的开发流程。

### 任务

在 Job 控制器中添加一个新的 Event：当 Job 的所有 Pod 都完成时，记录一个包含总执行时间的事件。

### 步骤

1. 找到 Job 完成的判断逻辑（`pkg/controller/job/job_controller.go`）
2. 在合适的位置添加 `recorder.Eventf()`
3. 运行测试：`make test WHAT=./pkg/controller/job/...`
4. 运行构建：`make WHAT=cmd/kube-controller-manager`

---

## 练习 7：阅读调度插件

**目标**：理解调度插件的接口设计。

**选择一个插件阅读**：
- `pkg/scheduler/framework/plugins/noderesources/fit.go`（资源匹配）
- `pkg/scheduler/framework/plugins/nodeaffinity/node_affinity.go`（节点亲和性）

### 问题

1. 它实现了哪些扩展点接口？
2. PreFilter 阶段做了什么预处理？
3. Filter 阶段的判断逻辑是什么？
4. Score 阶段如何计算分数？

---

## 学习心法总结

1. **不要试图一次读懂所有代码**。K8s 有数百万行代码，选择一个组件深入。

2. **从 `cmd/` 入口开始**，跟着调用链走。`main()` → `NewCommand()` → `Run()` 是标准路径。

3. **先理解接口**，再看实现。`interface` 是 K8s 架构的骨架。

4. **忽略生成代码**。`zz_generated_*` 文件是工具自动生成的。

5. **带着问题读代码**。比如「Pod 是如何被调度的？」然后追踪相关代码。

6. **善用 `git log`**。看某个文件的历史，了解它为什么变成现在的样子。
   ```bash
   git log --oneline -20 pkg/controller/deployment/deployment_controller.go
   ```

7. **结合测试读代码**。测试用例是理解函数行为的最佳文档。
   ```bash
   # 找到测试文件
   ls pkg/controller/deployment/*_test.go
   ```

8. **使用 IDE 的导航功能**。`Go to Definition` 和 `Find Usages` 是读大型代码库的利器。

---

> 记住 K8s 的核心理念：**声明式 API + 控制循环（Reconcile Loop）**。
> 一旦理解了这个模式，整个系统的逻辑就会变得清晰。
