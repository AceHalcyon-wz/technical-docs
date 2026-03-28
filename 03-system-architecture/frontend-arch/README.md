# 前端架构

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#前端架构 #Vue3 #CompositionAPI #TypeScript #Pinia #组件三级拆分 #状态管理
- 关联模块：[整体架构](../architecture-overview/README.md)、[后端架构](../backend-architecture.md)、[数据流设计](../data-flow/README.md)、[组件库文档](../../08-frontend-components/component-library-overview.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

<!--
文件名: README.md
路径: docs/technical-docs/03-system-architecture/frontend-arch/README.md
功能: CAUC-SEP前端架构概述与索引
关键词: 前端架构, Vue3, Composition API, TypeScript, Pinia, 组件规范
作者: CAUC-SEP技术团队
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: v2.0.0
依赖: Vue 3.4+, TypeScript 5.0+, Pinia 2.1+
安全约束: 所有设备控制组件必须包含异常兜底逻辑、参数合法性校验
-->

---

## 目录

- [1. 架构概述](#1-架构概述)
  - [1.1 设计原则](#11-设计原则)
  - [1.2 架构分层图](#12-架构分层图)
  - [1.3 目录结构](#13-目录结构)
- [2. 文档索引](#2-文档索引)
- [3. 相关文档](#3-相关文档)

---

## 1. 架构概述

前端采用 **Vue 3 + Composition API + TypeScript** 架构，结合 Pinia 状态管理，构建响应式的实验控制界面。

### 1.1 设计原则

| 原则 | 说明 |
|------|------|
| **组件三级拆分** | 基础通用组件 → 业务通用组件 → 页面组件 |
| **状态集中管理** | Pinia Store 按设备模块拆分，统一管理全局状态 |
| **逻辑复用优先** | 组合式函数封装可复用逻辑，避免组件间代码重复 |
| **API服务化封装** | 按设备模块封装API服务类，统一请求处理与错误处理 |
| **类型安全强制** | TypeScript严格模式，禁止any类型 |

### 1.2 架构分层图

```mermaid
graph TB
    subgraph 视图层[视图层 Views]
        V1[MotorControl.vue]
        V2[ElectromagnetControl.vue]
        V3[TemperatureControl.vue]
        V4[AnalysisView.vue]
    end

    subgraph 业务组件层[业务组件层 Business]
        B1[DeviceStatusCard]
        B2[CurveChart]
        B3[ExperimentPanel]
    end

    subgraph 基础组件层[基础组件层 Common]
        C1[BaseButton]
        C2[StatusTag]
        C3[GlassCard]
        C4[PageHeader]
    end

    subgraph 状态层[状态管理层 Stores]
        S1[motor.js]
        S2[electromagnet.js]
        S3[devices.js]
        S4[user.js]
    end

    subgraph 组合式函数层[组合式函数层 Composables]
        CF1[useMotorStatus]
        CF2[useDeviceConnection]
        CF3[useWebSocket]
        CF4[usePolling]
    end

    subgraph API服务层[API服务层 Services]
        A1[MotorApiService]
        A2[ElectromagnetApiService]
        A3[DeviceApiService]
        A4[BaseApiService]
    end

    subgraph 类型定义层[类型定义层 Types]
        T1[device.ts]
        T2[api.ts]
        T3[experiment.ts]
    end

    V1 --> B1
    V1 --> B2
    V1 --> C1
    V1 --> C3
    V1 --> S1
    V1 --> CF1

    B1 --> C2
    B1 --> C3

    S1 --> A1
    CF1 --> A1
    CF3 --> A3

    A1 --> A4
    A1 --> T1

    S1 --> CF3
```

### 1.3 目录结构

```
frontend/src/
├── api/                          # API层
│   ├── services/                 # API服务类
│   │   ├── base-api-service.ts   # 基础API服务类
│   │   ├── motor-api-service.ts  # 电机API服务
│   │   ├── device-api-service.ts # 设备API服务
│   │   └── index.ts              # 导出入口
│   ├── client.ts                 # Axios客户端配置
│   └── websocket-optimized.ts    # WebSocket客户端
│
├── components/                   # 组件层
│   ├── common/                   # 一级：基础通用组件
│   │   ├── buttons/              # 按钮组件
│   │   ├── cards/                # 卡片组件
│   │   ├── status/               # 状态组件
│   │   ├── forms/                # 表单组件
│   │   ├── layout/               # 布局组件
│   │   └── index.ts
│   ├── business/                 # 二级：业务通用组件
│   │   ├── device/               # 设备业务组件
│   │   ├── experiment/           # 实验业务组件
│   │   └── index.ts
│   ├── device/                   # 设备专用组件
│   ├── experiment/               # 实验专用组件
│   ├── layout/                   # 布局组件
│   └── index.ts
│
├── composables/                  # 组合式函数层
│   ├── use-motor-status.ts       # 电机状态管理
│   ├── use-device-status.ts      # 设备状态管理
│   ├── use-device-connection.ts  # 设备连接管理
│   ├── use-polling.ts            # 轮询管理
│   ├── useWebSocket.js           # WebSocket连接
│   └── index.ts
│
├── stores/                       # 状态管理层
│   ├── motor.js                  # 电机状态Store
│   ├── electromagnet.js          # 电磁铁状态Store
│   ├── devices.js                # 设备统一管理Store
│   ├── user.js                   # 用户状态Store
│   └── index.js
│
├── types/                        # 类型定义层
│   ├── device.ts                 # 设备类型定义
│   ├── api.ts                    # API类型定义
│   ├── experiment.ts             # 实验类型定义
│   └── index.ts
│
├── views/                        # 视图层（三级：页面组件）
│   ├── experiment/               # 实验控制视图
│   ├── device/                   # 设备管理视图
│   ├── analysis/                 # 数据分析视图
│   └── settings/                 # 系统设置视图
│
├── utils/                        # 工具函数
├── config/                       # 配置文件
├── styles/                       # 样式文件
└── router/                       # 路由配置
```

---

## 2. 文档索引

本目录包含以下文档，详细描述前端架构各层设计：

| 文档 | 说明 | 主要内容 |
|------|------|----------|
| [vue-architecture.md](./vue-architecture.md) | Vue架构与组件规范 | 组件三级拆分、路由配置、样式架构、架构反模式 |
| [state-management.md](./state-management.md) | 状态管理与API封装 | Pinia Store设计、组合式函数、API服务类、类型定义 |

### 2.1 Vue架构与组件规范

**文档路径**: [vue-architecture.md](./vue-architecture.md)

**主要内容**:
- 组件三级拆分规范（基础通用组件、业务通用组件、页面组件）
- 组件代码示例与最佳实践
- 路由配置规范
- 样式架构与设计令牌
- 前端架构反模式与修正

**适用场景**:
- 前端开发人员理解组件层级
- 新组件开发规范参考
- 代码审查与重构

### 2.2 状态管理与API封装

**文档路径**: [state-management.md](./state-management.md)

**主要内容**:
- Pinia Store设计原则与代码示例
- 组合式函数规范与实现
- API服务类封装规范
- TypeScript类型定义规范

**适用场景**:
- 状态管理开发
- API接口封装
- 类型定义管理

---

## 3. 相关文档

- [整体架构设计](../overall-architecture.md)
- [后端架构](../backend-architecture.md)
- [数据流设计](../data-flow/README.md)
- [组件库文档](../../08-frontend-components/component-library-overview.md)
- [API接口文档](../../07-api-reference/00-api-overview.md)

---

## 关联上下文

→ 关联：[Vue架构与组件规范-组件三级拆分](./vue-architecture.md#组件三级拆分规范)
→ 关联：[状态管理与API封装-Pinia Store设计](./state-management.md#pinia-store-设计原则)
→ 关联：[数据流设计-前端数据流](../data-flow/frontend-data-flow.md)
→ 关联：[后端架构-API层职责](../backend-architecture.md#api层职责)

---

**文档修订历史**

| 版本 | 日期 | 作者 | 修订内容 |
|------|------|------|----------|
| v1.0.0 | 2026-03-15 | CAUC-SEP技术团队 | 初始版本 |
| v2.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 拆分文档结构，创建独立的概述索引文件 |
