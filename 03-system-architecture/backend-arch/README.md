<!--
文件名: README.md
路径: docs/technical-docs/03-system-architecture/backend-arch/README.md
功能: 后端架构文档索引，提供四层架构导航
作者: CAUC-SEP技术团队
创建日期: 2026-03-28
-->

# 后端架构文档

## 📌 元数据
- **文档版本**：v2.1.0
- **最后更新**：2026-03-28
- **检索标签**：#后端架构 #四层架构 #FastAPI #分层设计 #文档索引
- **关联模块**：[整体架构](../architecture-overview/README.md)、[数据流设计](../data-flow/README.md)、[依赖注入容器](../dependency-injection/di-container.md)、[API接口文档](../../07-api-reference/00-api-overview.md)
- **适用范围**：Trae Agent 提示词、RAG检索、项目开发

---

## 文档结构

本目录将后端架构文档拆分为多个专题子文档，便于独立阅读和维护：

| 文档 | 内容概述 | 行数 |
|------|----------|------|
| [api-layer.md](./api-layer.md) | API路由层：接口定义、参数校验、响应包装 | ~300行 |
| [service-layer.md](./service-layer.md) | Service业务层：业务编排、异常处理、安全兜底 | ~350行 |
| [driver-layer.md](./driver-layer.md) | Driver驱动层：硬件通信、协议转换、寄存器操作 | ~400行 |
| [model-layer.md](./model-layer.md) | Model数据层：数据持久化、缓存管理、Schema定义 | ~350行 |
| [anti-pattern-warning.md](./anti-pattern-warning.md) | 分层反模式警示：常见错误示例与正确实践 | ~300行 |

---

## 架构概述

后端采用**四层架构**设计，从上到下分为 **API路由层**、**Service业务层**、**Driver驱动层**、**Model数据层**。各层职责明确，通过**依赖注入**实现松耦合，严格遵循**单向依赖原则**。

### 分层架构图

```mermaid
graph TB
    subgraph "API路由层 (Router Layer)"
        A1[motor.py]
        A2[electromagnet.py]
        A3[temperature.py]
        A4[piezo.py]
        A5[ammeter.py]
        A6[device.py]
        A7[experiment.py]
    end

    subgraph "Service业务层 (Service Layer)"
        S1[motor_advanced_service.py]
        S2[electromagnet_advanced_service.py]
        S3[temperature_advanced_service.py]
        S4[emergency_stop_service.py]
        S5[limit_protection_service.py]
        S6[data_acquisition_service.py]
        S7[experiment_lifecycle_service.py]
    end

    subgraph "Driver驱动层 (Driver Layer)"
        D1[dm2c_driver.py]
        D2[electromagnet_driver.py]
        D3[temperature_controller.py]
        D4[piezo_controller.py]
        D5[picoammeter.py]
    end

    subgraph "Model数据层 (Model Layer)"
        M1[(SQLite)]
        M2[(HDF5)]
        M3[models/]
        M4[schemas/]
    end

    A1 --> S1
    A2 --> S2
    A3 --> S3
    A4 --> S4
    A5 --> S6
    A6 --> S4
    A7 --> S7

    S1 --> D1
    S2 --> D2
    S3 --> D3
    S4 --> D1
    S5 --> D1

    D1 --> M1
    D2 --> M1
    S6 --> M2
    S7 --> M1

    M3 --> M1
    M4 --> A1
```

### 分层职责总览

| 层级 | 目录 | 核心职责 | 禁止事项 |
|------|------|----------|----------|
| **API路由层** | `backend/api/` | 接口定义、参数校验、响应包装 | 业务逻辑、硬件通信、数据持久化 |
| **Service业务层** | `backend/services/` | 业务编排、异常处理、日志记录、安全兜底 | 硬件通信协议、直接数据库操作 |
| **Driver驱动层** | `backend/core/` | 硬件通信、协议转换、寄存器操作 | 业务逻辑、数据持久化 |
| **Model数据层** | `backend/models/`, `backend/schemas/` | 数据持久化、缓存管理、数据校验 | 业务逻辑、硬件通信 |

---

## 设计原则

### 单向依赖原则

```
API路由层 → Service业务层 → Driver驱动层 → Model数据层
```

- **上层依赖下层**：API层可调用Service层，Service层可调用Driver层
- **禁止反向依赖**：Driver层禁止直接调用Service层或API层
- **禁止跨层调用**：API层禁止直接调用Driver层（急停接口除外）

### 职责单一原则

每层仅负责特定职责，禁止越界操作：

```mermaid
graph LR
    A[HTTP请求] --> B[API路由层]
    B --> |参数校验| C[Service业务层]
    C --> |业务编排| D[Driver驱动层]
    D --> |协议转换| E[硬件设备]

    E --> |原始数据| D
    D --> |结构化数据| C
    C --> |业务结果| B
    B --> |统一响应| F[HTTP响应]
```

---

## 相关文档

- [整体架构设计](../overall-architecture.md) - 六层架构全景与安全约束
- [前端架构](../frontend-arch/README.md) - Vue3组件架构与状态管理
- [数据流设计](../data-flow/README.md) - 前后端数据流向与WebSocket通信
- [依赖注入容器](../dependency-injection/di-container.md) - DI容器实现与模块解耦
- [API接口文档](../../07-api-reference/00-api-overview.md) - RESTful API详细规范

---

## 关联上下文

→ 关联：[整体架构设计](../overall-architecture.md) - 后端四层架构在六层架构中的定位
→ 关联：[数据流设计-后端数据流](../data-flow/backend-data-flow.md) - API→Service→Driver调用链详解
→ 关联：[依赖注入-模块解耦](../dependency-injection/module-decoupling.md) - Service层与Driver层解耦实践

---

**文档修订历史**

| 版本 | 日期 | 作者 | 修订内容 |
|------|------|------|----------|
| v2.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 初始版本，从backend-architecture.md拆分 |
| v2.1.0 | 2026-03-28 | CAUC-SEP技术团队 | 创建独立索引文档，优化导航结构 |
