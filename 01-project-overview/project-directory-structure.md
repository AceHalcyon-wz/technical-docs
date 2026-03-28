# 项目目录结构详解

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#目录结构 #架构分层 #模块边界 #文件组织 #代码规范
- 关联模块：[项目背景与目标](./project-background-goals.md)、[技术栈说明](./tech-stack.md)、[系统架构设计](../02-系统架构/architecture-design.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

- [1. 架构分层设计](#1-架构分层设计)
- [2. 项目根目录结构](#2-项目根目录结构)
- [3. 后端目录结构](#3-后端目录结构)
- [4. 前端目录结构](#4-前端目录结构)
- [5. 模块边界与依赖关系](#5-模块边界与依赖关系)
- [6. 文件功能对照表](#6-文件功能对照表)

---

## 1. 架构分层设计

### 1.1 分层架构概览

CAUC-SEP 采用经典的四层架构设计，实现关注点分离和模块解耦：

```
┌─────────────────────────────────────────────────────────────────┐
│                        架构分层设计                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    API 层 (接口层)                       │   │
│  │  职责: HTTP 路由定义、请求验证、响应格式化               │   │
│  │  组件: FastAPI Router、Pydantic Schema                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  Service 层 (服务层)                     │   │
│  │  职责: 业务逻辑编排、事务管理、跨设备协调               │   │
│  │  组件: 业务服务类、工作流引擎                            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  Driver 层 (驱动层)                      │   │
│  │  职责: 硬件通信协议实现、设备状态管理、异常处理         │   │
│  │  组件: 设备驱动类、Modbus 客户端、串口管理器            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  Model 层 (模型层)                       │   │
│  │  职责: 数据结构定义、持久化存储、数据访问               │   │
│  │  组件: SQLAlchemy Model、Pydantic Schema、HDF5 存储     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 各层职责说明

| 层级 | 职责 | 依赖方向 | 典型组件 |
|-----|------|---------|---------|
| **API层** | 接收HTTP请求，参数校验，调用服务层，返回响应 | 依赖 **Service层** | Router、Schema |
| **Service层** | 业务逻辑编排，事务管理，跨设备协调 | 依赖 **Driver层**、**Model层** | 业务服务类 |
| **Driver层** | 硬件通信协议实现，设备状态管理 | 依赖 **Model层** | 设备驱动类 |
| **Model层** | 数据结构定义，持久化存储 | 无外部依赖 | ORM Model、Schema |

### 1.3 分层原则

| 原则 | 说明 |
|-----|------|
| **单向依赖** | 上层依赖下层，下层不依赖上层 |
| **接口隔离** | 层与层之间通过接口通信，隐藏实现细节 |
| **职责单一** | 每层只负责特定职责，避免跨层功能 |
| **可测试性** | 每层可独立进行单元测试 |

---

## 2. 项目根目录结构

```
d:\cauc-sep/
├── assets/                    # 静态资源文件
│   └── icons/                 # 应用图标
│       └── icon.ico           # 主程序图标
├── backend/                   # Python 后端服务
├── docs/                      # 技术文档
├── electron/                  # Electron 桌面应用
├── frontend/                  # Vue 前端应用
├── scripts/                   # 项目脚本
├── .gitignore                 # Git 忽略配置
├── CHANGELOG.md               # 变更日志
├── README.md                  # 项目说明
└── pyproject.toml             # Python 项目配置
```

### 2.1 根目录职责

| 目录/文件 | 职责 | 说明 |
|----------|------|------|
| `assets/` | 静态资源存储 | 应用图标、图片等资源文件 |
| `backend/` | 后端服务代码 | Python FastAPI 后端实现 |
| `frontend/` | 前端应用代码 | Vue 3 前端实现 |
| `electron/` | 桌面应用封装 | Electron 主进程代码 |
| `docs/` | 技术文档 | 项目技术文档集 |
| `scripts/` | 工具脚本 | 构建、部署、维护脚本 |

---

## 3. 后端目录结构

### 3.1 目录概览

```
backend/
├── api/                       # API 层 - 接口路由
├── core/                      # Driver 层 - 设备驱动与核心功能
├── devices/                   # Driver 层 - 设备实例管理
├── drivers/                   # Driver 层 - 驱动进程
├── models/                    # Model 层 - 数据模型
├── schemas/                   # Model 层 - 数据模式定义
├── middleware/                # 中间件模块
├── migrations/                # 数据库迁移
├── tests/                     # 测试文件
├── examples/                  # 示例代码
├── monitoring/                # 监控配置
├── scripts/                   # 后端脚本
├── main.py                    # 应用入口
├── pyproject.toml             # 项目配置
└── requirements.txt           # 依赖清单
```

### 3.2 API 层目录详解

```
backend/api/                   # API 层 - 接口路由
├── __init__.py               # API 模块聚合入口
├── ammeter.py                # 皮安表采集 API
├── analysis.py               # 数据分析 API
├── cache_api.py              # 缓存管理 API
├── crash_report.py           # 崩溃报告 API
├── device.py                 # 设备管理 API
├── electromagnet.py          # 电磁铁控制 API
├── experiment.py             # 实验管理 API
├── health.py                 # 健康检查 API
├── logs.py                   # 日志查询 API
├── motor.py                  # 步进电机 API
├── performance.py            # 性能监控 API
├── piezo.py                  # 压电控制 API
├── schemas.py                # API 数据模式
├── temperature.py            # 温度控制 API
├── tracing.py                # 链路追踪 API
├── update.py                 # 更新管理 API
├── user.py                   # 用户管理 API
└── websocket.py              # WebSocket 处理器
```

**API层职责**：

| 职责 | 说明 |
|-----|------|
| **路由定义** | 定义 HTTP 端点和 WebSocket 端点 |
| **参数校验** | 使用 **Pydantic Schema** 进行请求参数校验 |
| **响应格式化** | 统一响应格式 `{code, data, msg}` |
| **异常处理** | 捕获并转换业务异常为 HTTP 响应 |
| **依赖注入** | 管理服务层实例的依赖注入 |

**模块边界**：

- 仅处理 HTTP/WebSocket 协议相关逻辑
- 不包含业务逻辑，业务逻辑委托给 **Service层**
- 不直接访问数据库或硬件设备

### 3.3 Driver 层目录详解

```
backend/core/                  # Driver 层 - 设备驱动与核心功能
├── cache/                     # 缓存系统
│   ├── __init__.py           # 缓存模块入口
│   ├── cache.py              # Redis 缓存管理器
│   ├── cache_strategy.py     # 缓存策略
│   └── local_cache.py        # 本地 TTL 缓存
├── device_management/         # 设备管理
│   ├── __init__.py           # 设备管理入口
│   ├── device_registry.py    # 设备注册表
│   ├── device_utils.py       # 设备工具函数
│   ├── driver_manager.py     # 驱动进程管理器
│   └── rt_scheduler.py       # 实时调度器
├── logging/                   # 日志系统
│   ├── __init__.py           # 日志模块入口
│   ├── crash_report.py       # 崩溃报告处理
│   ├── crash_upload.py       # 崩溃上传
│   └── logging_config.py     # 日志配置
├── monitoring/                # 监控系统
│   ├── __init__.py           # 监控模块入口
│   ├── metrics.py            # 指标收集
│   ├── profiler.py           # 性能分析器
│   ├── query_monitor.py      # 查询监控
│   └── tracing.py            # 链路追踪
├── storage/                   # 存储系统
│   ├── __init__.py           # 存储模块入口
│   ├── data_pipeline.py      # 数据管道
│   ├── data_storage.py       # 数据存储
│   ├── database.py           # 数据库连接
│   ├── index_optimizer.py    # 索引优化器
│   └── timeseries_storage.py # 时序存储
├── __init__.py               # 核心模块入口
├── abstract.py               # 设备抽象基类
├── analysis.py               # 物理数据分析引擎
├── dm2c_driver.py            # DM2C 步进驱动
├── electromagnet_driver.py   # 电磁铁驱动
├── error_recovery.py         # 错误恢复机制
├── picoammeter.py            # 微电流采集驱动
├── piezo_controller.py       # 压电陶瓷控制器
├── startup_config.py         # 启动配置
├── static_files.py           # 静态文件服务
└── temperature_controller.py # 温度控制器
```

**Driver层职责**：

| 职责 | 说明 |
|-----|------|
| **硬件通信** | 实现 **Modbus RTU**、串口等通信协议 |
| **设备抽象** | 定义统一的设备接口（**BaseDevice**） |
| **状态管理** | 管理设备连接状态、运行状态 |
| **异常处理** | 处理通信异常、设备故障 |
| **数据转换** | 寄存器数据与物理量转换 |

**模块边界**：

- 不包含业务逻辑，仅处理设备通信
- 不直接暴露 HTTP 接口
- 通过抽象基类统一设备接口

### 3.4 Model 层目录详解

```
backend/models/                # Model 层 - 数据模型
├── __init__.py               # 模型入口
├── device.py                 # 设备模型
├── experiment.py             # 实验模型
├── logs.py                   # 日志模型
├── operation_history.py      # 操作历史模型
└── user.py                   # 用户模型

backend/schemas/               # Model 层 - 数据模式定义
├── __init__.py               # 模式入口
├── ammeter.py                # 皮安表数据模式
├── analysis.py               # 分析数据模式
├── common.py                 # 通用数据模式
├── device.py                 # 设备数据模式
├── electromagnet.py          # 电磁铁数据模式
├── experiment.py             # 实验数据模式
├── motor.py                  # 电机数据模式
├── piezo.py                  # 压电数据模式
└── temperature.py            # 温度数据模式
```

**Model层职责**：

| 职责 | 说明 |
|-----|------|
| **数据结构定义** | 定义数据库表结构和 **Pydantic Schema** |
| **数据验证** | 使用 **Pydantic** 进行数据验证 |
| **持久化存储** | **SQLAlchemy ORM** 数据访问 |
| **数据序列化** | JSON/**MessagePack** 序列化支持 |

**模块边界**：

- 不包含业务逻辑
- 不直接访问硬件设备
- 提供数据访问接口供上层使用

### 3.5 设备实例与驱动进程

```
backend/devices/               # Driver 层 - 设备实例管理
├── __init__.py               # 设备模块入口
├── ammeter.py                # 皮安表设备
├── base.py                   # 设备基类
├── electromagnet.py          # 电磁铁设备
├── piezo.py                  # 压电设备
├── stepper.py                # 步进电机设备
└── temperature.py            # 温控设备

backend/drivers/               # Driver 层 - 驱动进程
├── __init__.py               # 驱动模块入口
├── base.py                   # 驱动基类
├── dm2c_process.py           # DM2C 驱动进程
├── electromagnet_process.py  # 电磁铁驱动进程
└── temperature_process.py    # 温控驱动进程
```

**设备实例与驱动进程职责**：

| 模块 | 职责 |
|-----|------|
| `devices/` | 设备实例管理，状态维护，单例模式 |
| `drivers/` | 独立驱动进程，进程间通信，实时调度 |

---

## 4. 前端目录结构

### 4.1 目录概览

```
frontend/
├── src/                       # 源代码
│   ├── api/                   # API 调用层
│   ├── components/            # UI 组件层
│   ├── composables/           # 组合式函数层
│   ├── stores/                # 状态管理层
│   ├── views/                 # 页面视图层
│   ├── router/                # 路由配置
│   ├── utils/                 # 工具函数
│   ├── styles/                # 样式文件
│   ├── config/                # 配置文件
│   ├── directives/            # 自定义指令
│   ├── i18n/                  # 国际化
│   ├── App.vue                # 根组件
│   └── main.js                # 应用入口
├── tests/                     # 测试文件
├── package.json               # 项目配置
├── vite.config.js             # Vite 配置
└── vitest.config.js           # Vitest 配置
```

### 4.2 前端分层架构

```
┌─────────────────────────────────────────────────────────────────┐
│                      前端分层架构                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Views 层 (页面层)                     │   │
│  │  职责: 页面布局、路由入口、页面级状态管理               │   │
│  │  文件: views/*.vue                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                 Components 层 (组件层)                   │   │
│  │  职责: UI 渲染、用户交互、组件级状态管理               │   │
│  │  文件: components/**/*.vue                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  Stores 层 (状态层)                      │   │
│  │  职责: 全局状态管理、API 调用、数据缓存                 │   │
│  │  文件: stores/*.js                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    API 层 (接口层)                       │   │
│  │  职责: HTTP 请求封装、WebSocket 连接管理               │   │
│  │  文件: api/*.js                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.3 各层职责说明

| 层级 | 职责 | 典型文件 |
|-----|------|---------|
| **Views层** | 页面布局、路由入口、页面级状态管理 | `views/*.vue` |
| **Components层** | UI 渲染、用户交互、组件级状态管理 | `components/**/*.vue` |
| **Stores层** | 全局状态管理、API 调用、数据缓存 | `stores/*.js` |
| **API层** | HTTP 请求封装、**WebSocket** 连接管理 | `api/*.js` |

### 4.4 组件目录详解

```
frontend/src/components/       # Components 层 - UI 组件
├── analysis/                 # 分析组件
│   ├── ChartAnalysis.vue    # 图表分析
│   ├── ChartToolbar.vue     # 图表工具栏
│   ├── DataAnalysis.vue     # 数据分析
│   ├── HistoryQuery.vue     # 历史查询
│   ├── RealtimeAnalysis.vue # 实时分析
│   └── index.js             # 组件导出
├── common/                   # 通用组件
│   ├── ErrorDisplay.vue     # 错误显示
│   ├── ErrorSolution.vue    # 错误解决方案
│   ├── GlobalLoading.vue    # 全局加载
│   ├── OperationFeedback.vue # 操作反馈
│   ├── OperationProgress.vue # 操作进度
│   ├── PageSkeleton.vue     # 页面骨架
│   ├── RouteLoading.vue     # 路由加载
│   ├── ShortcutHelp.vue     # 快捷键帮助
│   ├── UpdateNotification.vue # 更新通知
│   ├── UserGuide.vue        # 用户指南
│   ├── VirtualList.vue      # 虚拟列表
│   ├── VirtualScrollList.vue # 虚拟滚动列表
│   ├── WebSocketStatusIndicator.vue # WebSocket 状态指示器
│   └── index.js             # 组件导出
├── device/                   # 设备组件
│   ├── ConnectionConfig.vue # 连接配置
│   ├── ConnectionPanel.vue  # 连接面板
│   ├── DeviceStatusDashboard.vue # 设备状态仪表板
│   ├── DeviceStatusMonitor.vue # 设备状态监控
│   ├── IOConfig.vue         # IO 配置
│   ├── PRPathConfig.vue     # PR 路径配置
│   ├── PRPathEditor.vue     # PR 路径编辑器
│   ├── PositionChart.vue    # 位置图表
│   ├── PositionDisplay.vue  # 位置显示
│   └── index.js             # 组件导出
├── experiment/               # 实验控制组件
│   ├── ammeter/             # 皮安表组件
│   ├── electromagnet/       # 电磁铁组件
│   ├── motor/               # 电机组件
│   ├── piezo/               # 压电组件
│   ├── temperature/         # 温度组件
│   ├── ExperimentPanel.vue  # 实验面板
│   ├── SafetyPanel.vue      # 安全面板
│   └── index.js             # 组件导出
├── layout/                   # 布局组件
│   ├── Sidebar.vue          # 侧边栏
│   ├── SidebarIDE.vue       # IDE 侧边栏
│   ├── StatusBar.vue        # 状态栏
│   ├── StatusBarIDE.vue     # IDE 状态栏
│   ├── Topbar.vue           # 顶栏
│   ├── TopbarIDE.vue        # IDE 顶栏
│   └── index.js             # 组件导出
├── settings/                 # 设置组件
│   ├── AuditLog.vue         # 审计日志
│   ├── AuditLogFilter.vue   # 审计日志过滤器
│   ├── AuditLogStats.vue    # 审计日志统计
│   ├── ConfigEditor.vue     # 配置编辑器
│   ├── ConfigHistory.vue    # 配置历史
│   └── index.js             # 组件导出
└── index.js                  # 组件入口
```

---

## 5. 模块边界与依赖关系

### 5.1 后端模块依赖关系

```
┌─────────────────────────────────────────────────────────────────┐
│                    后端模块依赖关系                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│    ┌─────────┐                                                 │
│    │   API   │ ──────────────────────────────────────┐        │
│    └────┬────┘                                       │        │
│         │                                            │        │
│         ▼                                            │        │
│    ┌─────────┐      ┌─────────┐                     │        │
│    │ Service │ ───► │  Model  │                     │        │
│    └────┬────┘      └─────────┘                     │        │
│         │                                            │        │
│         ▼                                            │        │
│    ┌─────────┐                                       │        │
│    │ Driver  │ ◄─────────────────────────────────────┘        │
│    └────┬────┘                                                  │
│         │                                                       │
│         ▼                                                       │
│    ┌─────────┐                                                 │
│    │Hardware │                                                 │
│    └─────────┘                                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 模块边界定义

| 模块 | 对外接口 | 禁止访问 | 允许依赖 |
|-----|---------|---------|---------|
| **API层** | HTTP/WebSocket 端点 | 直接访问数据库、硬件 | **Service层**、Schema |
| **Service层** | 业务方法 | HTTP 协议处理 | **Driver层**、**Model层** |
| **Driver层** | 设备操作接口 | HTTP 协议处理 | **Model层**、硬件 |
| **Model层** | 数据访问接口 | 业务逻辑、硬件操作 | 无外部依赖 |

### 5.3 跨层通信规范

| 通信方向 | 通信方式 | 数据格式 |
|---------|---------|---------|
| API → Service | 方法调用 | **Pydantic Model** |
| Service → Driver | 方法调用 | 参数字典 |
| Driver → Model | 方法调用 | ORM Model |
| Model → 数据库 | ORM 操作 | SQL |

### 5.4 前端模块依赖关系

```
┌─────────────────────────────────────────────────────────────────┐
│                    前端模块依赖关系                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│    ┌─────────┐                                                 │
│    │  Views  │ ──────────────────────────────────────┐        │
│    └────┬────┘                                       │        │
│         │                                            │        │
│         ▼                                            │        │
│    ┌────────────┐                                    │        │
│    │ Components │ ───────────────────────────┐      │        │
│    └─────┬──────┘                            │      │        │
│          │                                   │      │        │
│          ▼                                   │      │        │
│    ┌─────────┐      ┌────────────┐          │      │        │
│    │ Stores  │ ───► │ Composables│          │      │        │
│    └────┬────┘      └────────────┘          │      │        │
│         │                                   │      │        │
│         ▼                                   │      │        │
│    ┌─────────┐                              │      │        │
│    │   API   │ ◄────────────────────────────┘      │        │
│    └────┬────┘                                     │        │
│         │                                          │        │
│         ▼                                          │        │
│    ┌─────────┐                                     │        │
│    │ Backend │ ◄───────────────────────────────────┘        │
│    └─────────┘                                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. 文件功能对照表

### 6.1 后端核心文件

| 文件路径 | 所属层级 | 功能描述 |
|---------|---------|---------|
| `backend/main.py` | 入口 | FastAPI 应用入口，路由注册，设备实例管理 |
| `backend/api/*.py` | API 层 | HTTP 路由定义，请求处理 |
| `backend/core/abstract.py` | Driver 层 | 设备抽象基类，定义统一设备接口 |
| `backend/core/dm2c_driver.py` | Driver 层 | DM2C 步进驱动 Modbus RTU 实现 |
| `backend/core/electromagnet_driver.py` | Driver 层 | 电磁铁驱动，恒流/扫描模式 |
| `backend/core/temperature_controller.py` | Driver 层 | 温控系统 PID 控制与程序控温 |
| `backend/core/piezo_controller.py` | Driver 层 | 压电陶瓷控制器，开环/闭环控制 |
| `backend/core/picoammeter.py` | Driver 层 | 微电流采集设备驱动 |
| `backend/core/analysis.py` | Driver 层 | 物理数据分析引擎（磁滞分析、曲线拟合） |
| `backend/models/*.py` | Model 层 | SQLAlchemy ORM 模型定义 |
| `backend/schemas/*.py` | Model 层 | Pydantic 数据模式定义 |

### 6.2 前端核心文件

| 文件路径 | 所属层级 | 功能描述 |
|---------|---------|---------|
| `frontend/src/main.js` | 入口 | Vue 应用入口，插件注册 |
| `frontend/src/App.vue` | 入口 | 根组件 |
| `frontend/src/router/index.js` | 路由层 | 路由配置 |
| `frontend/src/stores/*.js` | Stores 层 | Pinia 状态管理 |
| `frontend/src/api/*.js` | API 层 | HTTP 请求封装 |
| `frontend/src/composables/*.js` | Composables 层 | 组合式函数 |
| `frontend/src/views/*.vue` | Views 层 | 页面组件 |
| `frontend/src/components/**/*.vue` | Components 层 | UI 组件 |

### 6.3 Electron 核心文件

| 文件路径 | 功能描述 |
|---------|---------|
| `electron/src/main.js` | Electron 主进程入口 |
| `electron/src/preload.js` | 预加载脚本，暴露安全 API |
| `electron/electron-builder.yml` | Electron Builder 打包配置 |

---

## 关联上下文

→ 关联：[项目背景与目标-架构决策说明](./project-background-goals.md#4-架构决策说明)
→ 关联：[技术栈说明-后端技术栈](./tech-stack.md#3-后端技术栈)
→ 关联：[技术栈说明-前端技术栈](./tech-stack.md#4-前端技术栈)
→ 关联：[系统架构设计-架构分层设计](../02-系统架构/architecture-design.md#1-架构分层设计)

---

> **导航**: [返回目录](../00-索引与导航/README.md) | [上一章: 技术栈说明](./tech-stack.md)

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v2.0.0 | 2026-03-28 | Agent | 更新元数据格式，规范化文档结构 |
| v2.0 | 2026-03-27 | Agent | 完善目录结构说明，添加模块边界定义 |
| v1.0 | 2026-03-15 | Agent | 初始版本
