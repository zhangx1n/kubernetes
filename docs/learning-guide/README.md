# Kubernetes 源码学习指南

> 面向 K8s 初学者的源码阅读路线图，按模块分门别类，帮助你系统地掌握 Kubernetes 的设计与实现。

---

## 文档目录

| 编号 | 文档 | 内容 | 难度 |
|------|------|------|------|
| 01 | [仓库结构总览](01-repository-structure.md) | 顶层目录、cmd/、pkg/、staging/ 结构解析 | 入门 |
| 02 | [apimachinery — 类型系统基石](02-apimachinery.md) | runtime.Object、Scheme、ObjectMeta、GVK/GVR | 入门 |
| 03 | [API 资源类型定义](03-api-types.md) | Pod、Deployment、Service 等核心类型的 Go struct | 入门 |
| 04 | [client-go — 客户端库与 Informer 机制](04-client-go.md) | Reflector、DeltaFIFO、Indexer、WorkQueue | 进阶 |
| 05 | [kube-apiserver — API 服务器](05-kube-apiserver.md) | 请求链、认证/授权/准入、REST 存储 | 进阶 |
| 06 | [kube-controller-manager — 控制器管理器](06-kube-controller-manager.md) | 控制器启动、Deployment/Job 控制器实现 | 进阶 |
| 07 | [kube-scheduler — 调度器](07-kube-scheduler.md) | 调度框架、Filter/Score 插件、调度队列 | 进阶 |
| 08 | [kubelet — 节点代理](08-kubelet.md) | Pod 生命周期、PLEG、探针、驱逐 | 高级 |
| 09 | [控制器模式精读](09-controller-pattern.md) | Reconcile 循环、sample-controller、设计模式 | 核心 |
| 10 | [准入控制](10-admission-control.md) | Admission 接口、Webhook、Pod 安全准入 | 高级 |
| 11 | [API 扩展机制](11-api-extension.md) | CRD、API 聚合、sample-apiserver | 高级 |
| 12 | [代码生成](12-code-generation.md) | deepcopy-gen、client-gen、informer-gen、标签系统 | 高级 |
| 13 | [实战练习](13-practical-exercises.md) | 追踪 kubectl 命令、阅读控制器、编写控制器 | 实战 |

---

## 推荐学习顺序

```
第 1-2 周：基础概念
  01 仓库结构总览 → 02 apimachinery → 03 API 类型定义

第 3-4 周：Informer 与控制器模式
  04 client-go → 09 控制器模式精读

第 5-6 周：核心控制器
  06 kube-controller-manager → 13 实战练习 (练习 1-2)

第 7-8 周：API Server
  05 kube-apiserver → 10 准入控制

第 9-10 周：调度器
  07 kube-scheduler

第 11-12 周：Kubelet 与扩展
  08 kubelet → 11 API 扩展 → 12 代码生成
```

## 核心设计理念

Kubernetes 的核心设计思想可以用一句话概括：

> **声明式 API + 控制循环（Reconcile Loop）**

用户声明期望状态（Spec），控制器不断将实际状态（Status）向期望状态收敛。理解了这个模式，整个系统的逻辑就变得清晰。
