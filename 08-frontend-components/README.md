# 前端组件库

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#前端组件 #Vue3 #ElementPlus #设备控制 #数据可视化 #布局组件
- 关联模块：API参考、开发指南、UI/UX设计
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 模块概述

前端组件库模块提供CAUC-SEP项目所有Vue3组件的完整文档，涵盖布局组件、设备控制组件、数据可视化组件和组合式函数。

---

## 文档索引

| 文档 | 说明 | 主要内容 |
|------|------|----------|
| [component-library-overview.md](./component-library-overview.md) | **组件库概览** | 组件分类、技术栈、设计风格、组件清单 |
| [layout-components.md](./layout-components.md) | **布局组件** | SidebarIDE、TopbarIDE、StatusBarIDE |
| [device-control-components.md](./device-control-components.md) | **设备控制组件** | 连接配置、状态监控、电机控制、PR路径配置 |
| [data-visualization-components.md](./data-visualization-components.md) | **数据可视化组件** | 波形图表、实时曲线、磁滞回线图、3D可视化 |
| [composable-functions.md](./composable-functions.md) | **组合式函数** | useDeviceStatus、useWebSocket、useExperiment |

---

## 组件分类概览

### 布局组件 (Layout)

提供IDE风格的应用框架结构。

| 组件 | 功能描述 |
|------|----------|
| **SidebarIDE** | IDE风格侧边栏，Activity Bar + Side Panel设计 |
| **TopbarIDE** | IDE风格顶部栏，面包屑导航、全局搜索、命令面板 |
| **StatusBarIDE** | IDE风格状态栏，系统健康、设备状态、资源监控 |

### 设备控制组件 (Device)

管理实验设备的连接、配置和状态监控。

| 组件 | 功能描述 |
|------|----------|
| **ConnectionConfig** | 设备连接配置表单 |
| **ConnectionPanel** | 设备连接面板 |
| **DeviceStatusDashboard** | 设备状态仪表板 |
| **MotorControl** | 电机控制面板（绝对定位、JOG点动、回零、急停） |
| **PRPathConfig** | PR路径配置表单 |

### 数据可视化组件 (Visualization)

提供专业的数据可视化能力。

| 组件 | 功能描述 |
|------|----------|
| **WaveformChart** | 实时波形图表 |
| **HysteresisLoopChart** | 磁滞回线图 |
| **RealtimeCurve** | 实时数据曲线 |
| **DataHeatmap** | 数据热力图 |

### 组合式函数 (Composables)

封装可复用的响应式逻辑。

| 函数 | 功能描述 |
|------|----------|
| **useDeviceStatus** | 设备状态管理 |
| **useWebSocket** | WebSocket连接管理 |
| **useExperiment** | 实验流程控制 |
| **useNotification** | 通知消息管理 |

---

## 技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Vue | 3.4+ | 前端框架 |
| TypeScript | 5.3+ | 类型系统 |
| Element Plus | 2.x | UI组件库 |
| Ant Design Vue | 4.x | UI组件库 |
| ECharts | 5.x | 图表库 |
| Pinia | 2.x | 状态管理 |

---

## 设计风格

采用**科技深蓝主题**，强调数据可视化和实验仪器的专业性。

### 主题色

| 颜色 | 用途 |
|------|------|
| `#1890ff` | 主色调 |
| `#52c41a` | 成功状态 |
| `#faad14` | 警告状态 |
| `#ff4d4f` | 错误/急停状态 |

---

## 相关文档

- [API参考](../07-api-reference/README.md) - 后端API接口文档
- [开发指南](../09-development-guide/README.md) - 前端开发规范
- [UI/UX设计](../20-ui-ux-design/README.md) - 设计规范与交互指南

---

## 关联上下文

→ 关联：[07-api-reference-设备控制API]
→ 关联：[09-development-guide-TypeScript/Vue代码规范]
→ 关联：[20-ui-ux-design-组件设计]

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Tech Writer | 初始版本，创建模块索引文档 |
