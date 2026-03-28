# 组件库概览

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#前端组件 #组件库 #Vue3 #ElementPlus #AntDesignVue
- 关联模块：[布局组件](./layout-components.md)、[设备控制组件](./device-control-components.md)、[数据可视化组件](./data-visualization-components.md)、[组合式函数](./composable-functions.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

## 概述

CAUC-SEP 前端采用 **Vue 3 Composition API** + **Element Plus** + **Ant Design Vue** 组件库，按功能模块组织。UI 设计采用**科技深蓝主题**，强调数据可视化和实验仪器的专业性。

## 组件分类

### 1. 布局组件 (Layout)

布局组件提供应用的整体框架结构，参考 VS Code、PyCharm、Cursor 等 IDE 的设计风格。

| 组件 | 文件 | 功能描述 |
|------|------|----------|
| **SidebarIDE** | [SidebarIDE.vue](../../../frontend/src/components/layout/SidebarIDE.vue) | IDE 风格侧边栏，**Activity Bar** + **Side Panel** 设计 |
| **TopbarIDE** | [TopbarIDE.vue](../../../frontend/src/components/layout/TopbarIDE.vue) | IDE 风格顶部栏，面包屑导航、全局搜索、命令面板 |
| **StatusBarIDE** | [StatusBarIDE.vue](../../../frontend/src/components/layout/StatusBarIDE.vue) | IDE 风格状态栏，系统健康、设备状态、资源监控 |

### 2. 设备控制组件 (Device)

设备控制组件用于管理实验设备的连接、配置和状态监控。

| 组件 | 文件 | 功能描述 |
|------|------|----------|
| **ConnectionConfig** | [ConnectionConfig.vue](../../../frontend/src/components/device/ConnectionConfig.vue) | 设备连接配置表单 |
| **ConnectionPanel** | [ConnectionPanel.vue](../../../frontend/src/components/device/ConnectionPanel.vue) | 设备连接面板 |
| **DeviceStatusDashboard** | [DeviceStatusDashboard.vue](../../../frontend/src/components/device/DeviceStatusDashboard.vue) | 设备状态仪表板 |
| **DeviceStatusMonitor** | [DeviceStatusMonitor.vue](../../../frontend/src/components/device/DeviceStatusMonitor.vue) | 设备状态监控 |
| **PRPathConfig** | [PRPathConfig.vue](../../../frontend/src/components/device/PRPathConfig.vue) | **PR路径**配置表单 |
| **PRPathEditor** | [PRPathEditor.vue](../../../frontend/src/components/device/PRPathEditor.vue) | **PR路径**可视化编辑器 |

### 3. 实验控制组件 (Experiment)

实验控制组件提供各类实验设备的操作界面。

#### 电机控制

| 组件 | 文件 | 功能描述 |
|------|------|----------|
| **MotorControl** | [MotorControl.vue](../../../frontend/src/components/experiment/motor/MotorControl.vue) | 电机控制面板（**绝对定位**、**JOG点动**、**回零**、**急停**） |
| **MotorHistoryPanel** | [MotorHistoryPanel.vue](../../../frontend/src/components/experiment/motor/MotorHistoryPanel.vue) | 操作历史面板 |
| **MotorPositionPreset** | [MotorPositionPreset.vue](../../../frontend/src/components/experiment/motor/MotorPositionPreset.vue) | 位置预设 |
| **MotorTrajectoryPreview** | [MotorTrajectoryPreview.vue](../../../frontend/src/components/experiment/motor/MotorTrajectoryPreview.vue) | 轨迹预览 |

#### 电磁铁控制

| 组件 | 文件 | 功能描述 |
|------|------|----------|
| **ElectromagnetControl** | [ElectromagnetControl.vue](../../../frontend/src/components/experiment/electromagnet/ElectromagnetControl.vue) | 电磁铁控制面板（**电流设置**、**扫描模式**、**校准曲线**） |
| **ElectromagnetFieldMap** | [ElectromagnetFieldMap.vue](../../../frontend/src/components/experiment/electromagnet/ElectromagnetFieldMap.vue) | 磁场分布图 |
| **ElectromagnetScanConfig** | [ElectromagnetScanConfig.vue](../../../frontend/src/components/experiment/electromagnet/ElectromagnetScanConfig.vue) | 扫描配置 |

#### 温度控制

| 组件 | 文件 | 功能描述 |
|------|------|----------|
| **TemperatureControl** | [TemperatureControl.vue](../../../frontend/src/components/experiment/temperature/TemperatureControl.vue) | 温度控制面板 |
| **TemperatureCurve** | [TemperatureCurve.vue](../../../frontend/src/components/experiment/temperature/TemperatureCurve.vue) | 温度曲线图 |
| **TemperatureProgram** | [TemperatureProgram.vue](../../../frontend/src/components/experiment/temperature/TemperatureProgram.vue) | 温度程序配置 |

#### 压电陶瓷控制

| 组件 | 文件 | 功能描述 |
|------|------|----------|
| **PiezoControl** | [PiezoControl.vue](../../../frontend/src/components/experiment/piezo/PiezoControl.vue) | 压电控制面板 |
| **PiezoCalibrationEditor** | [PiezoCalibrationEditor.vue](../../../frontend/src/components/experiment/piezo/PiezoCalibrationEditor.vue) | 校准编辑器 |
| **PiezoVoltageMap** | [PiezoVoltageMap.vue](../../../frontend/src/components/experiment/piezo/PiezoVoltageMap.vue) | 电压-位移映射图 |

#### 皮安表控制

| 组件 | 文件 | 功能描述 |
|------|------|----------|
| **AmmeterControl** | [AmmeterControl.vue](../../../frontend/src/components/experiment/ammeter/AmmeterControl.vue) | 皮安表控制面板 |
| **AmmeterChannelConfig** | [AmmeterChannelConfig.vue](../../../frontend/src/components/experiment/ammeter/AmmeterChannelConfig.vue) | 通道配置 |
| **AmmeterDisplay** | [AmmeterDisplay.vue](../../../frontend/src/components/experiment/ammeter/AmmeterDisplay.vue) | 电流值显示 |
| **AmmeterWaveform** | [AmmeterWaveform.vue](../../../frontend/src/components/experiment/ammeter/AmmeterWaveform.vue) | 电流波形图 |

### 4. 数据分析组件 (Analysis)

数据分析组件提供图表展示、数据处理和分析功能。

| 组件 | 文件 | 功能描述 |
|------|------|----------|
| **ChartAnalysis** | [ChartAnalysis.vue](../../../frontend/src/components/analysis/ChartAnalysis.vue) | 图表分析主组件（多种图表类型、交互式缩放平移、数据标注） |
| **ChartToolbar** | [ChartToolbar.vue](../../../frontend/src/components/analysis/ChartToolbar.vue) | 图表工具栏（缩放、导出、刷新） |
| **DataAnalysis** | [DataAnalysis.vue](../../../frontend/src/components/analysis/DataAnalysis.vue) | 数据分析面板（信号平滑、拟合） |
| **HistoryQuery** | [HistoryQuery.vue](../../../frontend/src/components/analysis/HistoryQuery.vue) | 历史数据查询 |
| **RealtimeAnalysis** | [RealtimeAnalysis.vue](../../../frontend/src/components/analysis/RealtimeAnalysis.vue) | 实时数据分析 |

### 5. 通用组件 (Common)

通用组件提供错误处理、操作反馈、加载状态等基础功能。

| 组件 | 文件 | 功能描述 |
|------|------|----------|
| **ErrorDisplay** | [ErrorDisplay.vue](../../../frontend/src/components/common/ErrorDisplay.vue) | 错误信息展示 |
| **ErrorSolution** | [ErrorSolution.vue](../../../frontend/src/components/common/ErrorSolution.vue) | 错误解决方案提示 |
| **GlobalLoading** | [GlobalLoading.vue](../../../frontend/src/components/common/GlobalLoading.vue) | 全局加载指示器 |
| **OperationFeedback** | [OperationFeedback.vue](../../../frontend/src/components/common/OperationFeedback.vue) | 操作反馈（成功/失败提示） |
| **OperationProgress** | [OperationProgress.vue](../../../frontend/src/components/common/OperationProgress.vue) | 操作进度条 |
| **PageSkeleton** | [PageSkeleton.vue](../../../frontend/src/components/common/PageSkeleton.vue) | 页面骨架屏 |
| **ShortcutHelp** | [ShortcutHelp.vue](../../../frontend/src/components/common/ShortcutHelp.vue) | 快捷键帮助面板 |
| **UpdateNotification** | [UpdateNotification.vue](../../../frontend/src/components/common/UpdateNotification.vue) | 软件更新通知 |
| **UserGuide** | [UserGuide.vue](../../../frontend/src/components/common/UserGuide.vue) | 用户指南弹窗 |
| **VirtualList** | [VirtualList.vue](../../../frontend/src/components/common/VirtualList.vue) | 虚拟列表（大数据量优化） |
| **WebSocketStatusIndicator** | [WebSocketStatusIndicator.vue](../../../frontend/src/components/common/WebSocketStatusIndicator.vue) | **WebSocket**连接状态指示器 |

## 组件目录结构

```
src/components/
├── analysis/                    # 数据分析组件
│   ├── ChartAnalysis.vue        # 图表分析主组件
│   ├── ChartToolbar.vue         # 图表工具栏
│   ├── DataAnalysis.vue         # 数据分析面板
│   ├── HistoryQuery.vue         # 历史数据查询
│   ├── RealtimeAnalysis.vue     # 实时数据分析
│   └── index.js
│
├── common/                      # 通用组件
│   ├── ErrorDisplay.vue         # 错误信息展示
│   ├── ErrorSolution.vue        # 错误解决方案提示
│   ├── GlobalLoading.vue        # 全局加载指示器
│   ├── OperationFeedback.vue    # 操作反馈
│   ├── OperationProgress.vue    # 操作进度条
│   ├── PageSkeleton.vue         # 页面骨架屏
│   ├── RouteLoading.vue         # 路由加载动画
│   ├── ShortcutHelp.vue         # 快捷键帮助面板
│   ├── UpdateNotification.vue   # 软件更新通知
│   ├── UserGuide.vue            # 用户指南弹窗
│   ├── VirtualList.vue          # 虚拟列表
│   ├── VirtualScrollList.vue    # 虚拟滚动列表
│   ├── WebSocketStatusIndicator.vue  # WebSocket状态指示器
│   └── index.js
│
├── device/                      # 设备管理组件
│   ├── ConnectionConfig.vue     # 设备连接配置表单
│   ├── ConnectionPanel.vue      # 设备连接面板
│   ├── DeviceStatusDashboard.vue  # 设备状态仪表板
│   ├── DeviceStatusMonitor.vue  # 设备状态监控
│   ├── IOConfig.vue             # DI/DO端口配置
│   ├── PRPathConfig.vue         # PR路径配置表单
│   ├── PRPathEditor.vue         # PR路径可视化编辑器
│   ├── PositionChart.vue        # 位置曲线图
│   ├── PositionDisplay.vue      # 位置数值显示
│   └── index.js
│
├── experiment/                  # 实验控制组件
│   ├── ammeter/                 # 皮安表组件
│   │   ├── AmmeterChannelConfig.vue
│   │   ├── AmmeterControl.vue
│   │   ├── AmmeterDisplay.vue
│   │   ├── AmmeterWaveform.vue
│   │   └── index.js
│   ├── electromagnet/           # 电磁铁组件
│   │   ├── ElectromagnetControl.vue
│   │   ├── ElectromagnetFieldMap.vue
│   │   ├── ElectromagnetScanConfig.vue
│   │   └── index.js
│   ├── motor/                   # 电机组件
│   │   ├── MotorControl.vue
│   │   ├── MotorHistoryPanel.vue
│   │   ├── MotorPositionPreset.vue
│   │   ├── MotorTrajectoryPreview.vue
│   │   └── index.js
│   ├── piezo/                   # 压电组件
│   │   ├── PiezoCalibrationEditor.vue
│   │   ├── PiezoControl.vue
│   │   ├── PiezoVoltageMap.vue
│   │   └── index.js
│   ├── temperature/             # 温控组件
│   │   ├── TemperatureControl.vue
│   │   ├── TemperatureCurve.vue
│   │   ├── TemperatureProgram.vue
│   │   └── index.js
│   ├── ExperimentPanel.vue      # 实验总面板
│   ├── SafetyPanel.vue          # 安全控制面板
│   └── index.js
│
├── layout/                      # 布局组件
│   ├── Sidebar.vue              # 侧边栏导航
│   ├── SidebarIDE.vue           # IDE风格侧边栏
│   ├── StatusBar.vue            # 底部状态栏
│   ├── StatusBarIDE.vue         # IDE风格状态栏
│   ├── Topbar.vue               # 顶部工具栏
│   ├── TopbarIDE.vue            # IDE风格顶部栏
│   └── index.js
│
├── settings/                    # 设置组件
│   ├── AuditLog.vue             # 审计日志列表
│   ├── AuditLogFilter.vue       # 日志过滤器
│   ├── AuditLogStats.vue        # 日志统计图表
│   ├── ConfigEditor.vue         # 配置编辑器
│   ├── ConfigHistory.vue        # 配置变更历史
│   └── index.js
│
└── examples/                    # 示例组件
    ├── DesignSystemExamples.vue # 设计系统示例
    ├── DesignTokensExample.vue  # 设计令牌示例
    └── ErrorHandlerExample.vue  # 错误处理示例
```

## 组件使用规范

### 1. 组件导入

推荐使用按需导入方式：

```javascript
// 推荐：从 index.js 导入
import { MotorControl, TemperatureControl } from '@/components/experiment'

// 或直接导入单个组件
import MotorControl from '@/components/experiment/motor/MotorControl.vue'
```

### 2. 组件命名

- 组件文件使用 **PascalCase** 命名：`MotorControl.vue`
- 在模板中使用 **kebab-case**：`<motor-control />`
- 组件名称应具有描述性，反映其功能

### 3. Props 定义

```typescript
// 使用 TypeScript 接口定义 Props
interface Props {
  /** 设备ID */
  deviceId: string
  /** 是否禁用控制 */
  disabled?: boolean
  /** 初始值 */
  initialValue?: number
}

// 使用 withDefaults 设置默认值
const props = withDefaults(defineProps<Props>(), {
  disabled: false,
  initialValue: 0
})
```

### 4. Events 定义

```typescript
// 使用类型化的 Emits
const emit = defineEmits<{
  (e: 'update', value: number): void
  (e: 'error', error: Error): void
  (e: 'connect', deviceId: string): void
}>()
```

### 5. 组件通信

- 父子组件：使用 **Props** 和 **Emits**
- 跨层级组件：使用 **Pinia Store**
- 全局状态：使用 **Provide/Inject**

## 设计系统说明

### 色彩系统

| 类别 | 颜色名称 | 色值 | 用途 |
|------|----------|------|------|
| 主色 | **Primary 500** | #0077ff | 主要操作按钮、链接、高亮 |
| 主色 | **Primary 600** | #005fcc | 按钮悬停态 |
| 主色 | **Primary 700** | #004499 | 按钮按下态 |
| 辅助色 | **Secondary 500** | #06b6d4 | 辅助信息、图表配色 |
| 成功色 | **Success** | #22c55e | 成功状态、在线指示 |
| 警告色 | **Warning** | #f59e0b | 警告状态、注意事项 |
| 错误色 | **Error** | #ef4444 | 错误状态、离线指示 |

### 数据可视化色板

```css
--color-data-blue: #3b82f6;      /* 主数据系列 */
--color-data-cyan: #06b6d4;      /* 辅助数据系列 */
--color-data-teal: #14b8a6;      /* 第三数据系列 */
--color-data-green: #22c55e;     /* 正向/成功数据 */
--color-data-orange: #f97316;    /* 警告数据 */
--color-data-red: #ef4444;       /* 负向/错误数据 */
--color-data-purple: #8b5cf6;    /* 特殊标记 */
```

### 间距系统

```css
--spacing-1: 4px;
--spacing-2: 8px;
--spacing-3: 12px;
--spacing-4: 16px;
--spacing-5: 20px;
--spacing-6: 24px;
--spacing-8: 32px;
--spacing-10: 40px;
--spacing-12: 48px;
```

### 圆角系统

```css
--radius-sm: 4px;
--radius-base: 6px;
--radius-md: 8px;
--radius-lg: 12px;
--radius-xl: 16px;
--radius-full: 9999px;
```

### 阴影系统

```css
--shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
--shadow-card: 0 1px 3px rgba(0, 0, 0, 0.1), 0 1px 2px rgba(0, 0, 0, 0.06);
--shadow-md: 0 4px 6px rgba(0, 0, 0, 0.08);
--shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.08);
--shadow-modal: 0 20px 25px rgba(0, 0, 0, 0.1);
```

### 布局尺寸

```css
--sidebar-width: 260px;
--sidebar-collapsed-width: 80px;
--topbar-height: 48px;
--statusbar-height: 24px;
--content-max-width: 1440px;
```

## 性能优化建议

### 1. 组件懒加载

```javascript
// 路由级别懒加载
const MotorControl = () => import('@/views/experiment/MotorControl.vue')

// 组件级别懒加载
const HeavyChart = defineAsyncComponent(() => 
  import('@/components/analysis/HeavyChart.vue')
)
```

### 2. 虚拟列表

对于大数据量列表，使用 **VirtualList** 组件：

```vue
<template>
  <VirtualList
    :items="largeDataSet"
    :item-size="50"
    :buffer="10"
  >
    <template #default="{ item }">
      <DataItem :data="item" />
    </template>
  </VirtualList>
</template>
```

### 3. Keep-Alive 缓存

```vue
<template>
  <router-view v-slot="{ Component }">
    <keep-alive :include="['MotorControl', 'TemperatureControl']">
      <component :is="Component" />
    </keep-alive>
  </router-view>
</template>
```

---

## 关联上下文
→ 关联：[布局组件](./layout-components.md) - IDE风格布局架构详解
→ 关联：[设备控制组件](./device-control-components.md) - 电机/电磁铁/温控等设备控制面板
→ 关联：[数据可视化组件](./data-visualization-components.md) - ECharts图表组件与数据分析
→ 关联：[组合式函数](./composable-functions.md) - WebSocket/设备状态/错误处理等通用逻辑封装

---

## 📜 版本历史

| 版本 | 日期 | 变更说明 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本，完成组件库概览文档编写 | Agent |
