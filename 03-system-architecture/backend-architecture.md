<!--
文件名: backend-architecture.md
路径: docs/technical-docs/03-system-architecture/backend-architecture.md
功能: 后端架构文档索引重定向页
作者: CAUC-SEP技术团队
创建日期: 2026-03-28
更新说明: 文档已拆分为多个子文档，请访问 backend-arch/ 目录
-->

# 后端架构

## 📌 元数据
- 文档版本：v2.1.0
- 最后更新：2026-03-28
- 检索标签：#后端架构 #四层架构 #FastAPI #PyModbus #分层设计 #依赖注入
- 关联模块：[整体架构](./architecture-overview/README.md)、[前端架构](./frontend-arch/README.md)、[数据流设计](./data-flow/README.md)、[API参考](../07-api-reference/00-api-overview.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 📌 文档迁移通知

> 本文档已拆分为多个专题子文档，便于独立阅读和维护。请访问以下目录获取最新内容：

**新文档目录**：[backend-arch/](./backend-arch/README.md)

---

## 文档结构

| 文档 | 内容概述 | 链接 |
|------|----------|------|
| **索引文档** | 后端架构总览与导航 | [README.md](./backend-arch/README.md) |
| **API路由层** | 接口定义、参数校验、响应包装 | [api-layer.md](./backend-arch/api-layer.md) |
| **Service业务层** | 业务编排、异常处理、安全兜底 | [service-layer.md](./backend-arch/service-layer.md) |
| **Driver驱动层** | 硬件通信、协议转换、寄存器操作 | [driver-layer.md](./backend-arch/driver-layer.md) |
| **Model数据层** | 数据持久化、缓存管理、Schema定义 | [model-layer.md](./backend-arch/model-layer.md) |
| **分层反模式警示** | 常见错误示例与正确实践 | [anti-pattern-warning.md](./backend-arch/anti-pattern-warning.md) |

---

## 快速导航

### 架构概述

后端采用**四层架构**设计，从上到下分为 **API路由层**、**Service业务层**、**Driver驱动层**、**Model数据层**。

```
API路由层 → Service业务层 → Driver驱动层 → Model数据层
```

### 分层职责

| 层级 | 核心职责 |
|------|----------|
| **API路由层** | 接口定义、参数校验、响应包装 |
| **Service业务层** | 业务编排、异常处理、日志记录、安全兜底 |
| **Driver驱动层** | 硬件通信、协议转换、寄存器操作 |
| **Model数据层** | 数据持久化、缓存管理、数据校验 |

---

## 相关文档

- [整体架构设计](./overall-architecture.md) - 六层架构全景与安全约束
- [前端架构](./frontend-arch/README.md) - Vue3组件架构与状态管理
- [数据流设计](./data-flow/README.md) - 前后端数据流向与WebSocket通信
- [依赖注入容器](./dependency-injection/di-container.md) - DI容器实现与模块解耦

---

**文档修订历史**

| 版本 | 日期 | 作者 | 修订内容 |
|------|------|------|----------|
| v1.0.0 | 2026-03-15 | CAUC-SEP技术团队 | 初始版本 |
| v2.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 增补元数据、加粗核心术语、完善关联上下文 |
| v2.1.0 | 2026-03-28 | CAUC-SEP技术团队 | 文档拆分为子文档，本文件改为索引重定向页 |
