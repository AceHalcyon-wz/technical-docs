<!--
文件名: overall-architecture.md
路径: docs/technical-docs/03-system-architecture/overall-architecture.md
功能: CAUC-SEP整体架构设计索引重定向文档
作者: Agent
创建日期: 2026-03-28
说明: 本文档已拆分为多个子文档，请访问 architecture-overview/ 目录查看
-->

# CAUC-SEP 整体架构设计

## 📌 元数据
- 文档版本：v2.1.0
- 最后更新：2026-03-28
- 检索标签：#系统架构 #六层架构 #分层设计 #依赖注入 #安全机制
- 关联模块：[后端架构](./backend-architecture.md)、[前端架构](./frontend-arch/README.md)、[数据流设计](./data-flow/README.md)、[依赖注入容器](./dependency-injection/di-container.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

> **文档重构通知**
>
> 本文档已拆分为多个专题子文档，便于独立阅读和维护。
>
> 请访问 **[architecture-overview/](./architecture-overview/)** 目录查看完整架构文档。

---

## 文档索引

| 文档 | 描述 | 路径 |
|------|------|------|
| **架构概述** | 索引文档、设计原则、技术栈边界、架构决策记录 | [README.md](./architecture-overview/README.md) |
| **六层架构设计** | 架构全景图、各层职责定义、目录结构、扩展性设计 | [six-layer-architecture.md](./architecture-overview/six-layer-architecture.md) |
| **分层通信规范** | 通信协议矩阵、数据流向规范、统一响应格式 | [layer-communication.md](./architecture-overview/layer-communication.md) |
| **依赖注入规范** | 依赖注入架构、FastAPI/Service/前端实现 | [dependency-injection.md](./architecture-overview/dependency-injection.md) |
| **架构反模式警示** | 反模式清单、错误示例与修正方案 | [anti-patterns.md](./architecture-overview/anti-patterns.md) |
| **安全约束与职责边界** | 各层安全职责、急停机制、限位校验、高危操作 | [security-constraints.md](./architecture-overview/security-constraints.md) |

---

## 快速导航

### 按角色导航

| 角色 | 推荐阅读顺序 |
|------|--------------|
| 前端开发者 | [六层架构设计](./architecture-overview/six-layer-architecture.md) → [分层通信规范](./architecture-overview/layer-communication.md) → [依赖注入规范](./architecture-overview/dependency-injection.md) |
| 后端开发者 | [六层架构设计](./architecture-overview/six-layer-architecture.md) → [依赖注入规范](./architecture-overview/dependency-injection.md) → [安全约束与职责边界](./architecture-overview/security-constraints.md) |
| 架构师 | 全部文档 → [架构反模式警示](./architecture-overview/anti-patterns.md) |
| 新成员 | [架构概述](./architecture-overview/README.md) → [六层架构设计](./architecture-overview/six-layer-architecture.md) → [安全约束与职责边界](./architecture-overview/security-constraints.md) |

### 按场景导航

| 场景 | 推荐文档 |
|------|----------|
| 新增设备驱动 | [六层架构设计](./architecture-overview/six-layer-architecture.md) §2.2.4 Driver驱动层 |
| 新增API接口 | [分层通信规范](./architecture-overview/layer-communication.md) §4 统一响应格式 |
| 实现依赖注入 | [依赖注入规范](./architecture-overview/dependency-injection.md) |
| 排查架构问题 | [架构反模式警示](./architecture-overview/anti-patterns.md) |
| 安全机制设计 | [安全约束与职责边界](./architecture-overview/security-constraints.md) |

---

## 相关文档

- [后端架构设计](./backend-architecture.md) - 后端分层架构详解
- [前端架构设计](./frontend-arch/README.md) - 前端分层架构详解
- [数据流设计](./data-flow/README.md) - 数据流向与通信规范
- [依赖注入容器](./dependency-injection/di-container.md) - 依赖注入实现细节
- [核心模块详解](../04-核心模块/) - 各层核心模块实现
- [API接口文档](../07-api-reference/00-api-overview.md) - API接口规范

---

**文档结束**

*本文档遵循CAUC-SEP项目文档规范，所有代码示例均来自项目实际实现。*
