# Vue架构与组件规范

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#Vue3 #组件三级拆分 #基础组件 #业务组件 #页面组件 #路由配置 #样式架构 #反模式
- 关联模块：[前端架构概述](./README.md)、[状态管理](./state-management.md)、[组件库文档](../../08-frontend-components/component-library-overview.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

<!--
文件名: vue-architecture.md
路径: docs/technical-docs/03-system-architecture/frontend-arch/vue-architecture.md
功能: Vue架构与组件规范详细文档
关键词: 组件三级拆分, 基础组件, 业务组件, 页面组件, 路由配置, 样式架构, 反模式
作者: CAUC-SEP技术团队
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: v2.0.0
依赖: Vue 3.4+, TypeScript 5.0+, Element Plus 2.5+
安全约束: 所有设备控制组件必须包含异常兜底逻辑、参数合法性校验
-->

---

## 目录

- [1. 组件三级拆分规范](#1-组件三级拆分规范)
  - [1.1 组件层级定义](#11-组件层级定义)
  - [1.2 一级：基础通用组件](#12-一级基础通用组件)
  - [1.3 二级：业务通用组件](#13-二级业务通用组件)
  - [1.4 三级：页面组件](#14-三级页面组件)
- [2. 路由配置](#2-路由配置)
- [3. 样式架构](#3-样式架构)
- [4. 前端架构反模式](#4-前端架构反模式)
- [5. 相关文档](#5-相关文档)

---

## 1. 组件三级拆分规范

### 1.1 组件层级定义

| 层级 | 目录 | 职责 | 命名规范 | 示例 |
|------|------|------|----------|------|
| **一级** | `components/common/` | 基础通用组件，无业务逻辑，高度可复用 | PascalCase | `BaseButton`, `StatusTag`, `GlassCard` |
| **二级** | `components/business/` | 业务通用组件，包含业务逻辑，跨模块复用 | PascalCase | `DeviceStatusCard`, `CurveChart` |
| **三级** | `views/` | 页面组件，组合业务组件，处理页面级逻辑 | PascalCase | `MotorControl`, `ElectromagnetControl` |

### 1.2 一级：基础通用组件（components/common/）

#### 1.2.1 定义与职责

基础通用组件是构建UI的基础单元，具有以下特征：

- **无业务逻辑**：不包含任何特定业务逻辑，仅负责UI渲染
- **高度可复用**：可在任何项目中复用，不依赖项目上下文
- **Props驱动**：完全通过Props控制行为，通过Emits触发事件
- **样式隔离**：使用scoped样式，不依赖全局样式

#### 1.2.2 目录结构

```
components/common/
├── buttons/                      # 按钮组件
│   ├── BaseButton.vue            # 基础按钮
│   ├── EmergencyStopButton.vue   # 急停按钮（安全组件）
│   ├── IconButton.vue            # 图标按钮
│   └── index.ts
├── cards/                        # 卡片组件
│   ├── GlassCard.vue             # 玻璃态卡片
│   ├── CollapsibleCard.vue       # 可折叠卡片
│   ├── StatusCard.vue            # 状态卡片
│   └── index.ts
├── status/                       # 状态组件
│   ├── StatusIndicator.vue       # 状态指示器
│   ├── StatusTag.vue             # 状态标签
│   ├── ConnectionBadge.vue       # 连接徽章
│   ├── AlarmBanner.vue           # 报警横幅
│   └── index.ts
├── forms/                        # 表单组件
│   └── index.ts
├── layout/                       # 布局组件
│   ├── PageHeader.vue            # 页面头部
│   └── index.ts
├── feedback/                     # 反馈组件
│   ├── LoadingOverlay.vue        # 加载遮罩
│   ├── ErrorAlert.vue            # 错误提示
│   └── index.ts
└── index.ts                      # 统一导出
```

#### 1.2.3 代码示例：基础通用组件

```vue
<!-- components/common/buttons/EmergencyStopButton.vue -->
<script setup lang="ts">
/**
 * @file EmergencyStopButton.vue
 * @path src/components/common/buttons/EmergencyStopButton.vue
 * @description 紧急停止按钮组件，全局安全组件，最高优先级执行
 * @author Agent
 * @date 2026-03-25
 * @safety: 急停指令必须优先执行，跳过请求队列，保障最高优先级
 */

import { ref, computed } from 'vue'
import { ElMessageBox, ElMessage } from 'element-plus'
import { DeviceApiService } from '@/api/services'

const deviceApi = new DeviceApiService()

// ==================== Props定义 ====================

interface Props {
  /** 按钮尺寸 */
  size?: 'small' | 'default' | 'large'
  /** 是否禁用 */
  disabled?: boolean
  /** 是否显示确认弹窗 */
  showConfirm?: boolean
  /** 确认消息 */
  confirmMessage?: string
}

const props = withDefaults(defineProps<Props>(), {
  size: 'default',
  disabled: false,
  showConfirm: true,
  confirmMessage: '确定要执行紧急停止吗？所有设备将立即停止运行！',
})

// ==================== Emits定义 ====================

const emit = defineEmits<{
  (e: 'stop-success'): void
  (e: 'stop-error', error: Error): void
}>()

// ==================== 响应式状态 ====================

const isLoading = ref(false)

// ==================== 计算属性 ====================

const buttonSize = computed(() => {
  const sizeMap = {
    small: { width: '80px', height: '40px', fontSize: '14px' },
    default: { width: '120px', height: '60px', fontSize: '18px' },
    large: { width: '160px', height: '80px', fontSize: '22px' },
  }
  return sizeMap[props.size]
})

// ==================== 方法 ====================

/**
 * 执行紧急停止
 * @safety 急停指令必须优先执行
 */
async function handleEmergencyStop(): Promise<void> {
  // 二次确认
  if (props.showConfirm) {
    try {
      await ElMessageBox.confirm(props.confirmMessage, '紧急停止确认', {
        confirmButtonText: '确认急停',
        cancelButtonText: '取消',
        type: 'warning',
        customClass: 'emergency-stop-confirm-dialog',
      })
    } catch {
      return
    }
  }

  isLoading.value = true
  try {
    await deviceApi.emergencyStopAll()
    ElMessage.success('紧急停止指令已下发')
    emit('stop-success')
  } catch (error) {
    ElMessage.error(`紧急停止失败: ${(error as Error).message || '未知错误'}`)
    emit('stop-error', error as Error)
  } finally {
    isLoading.value = false
  }
}
</script>

<template>
  <el-button
    class="emergency-stop-button"
    :style="buttonSize"
    type="danger"
    :loading="isLoading"
    :disabled="disabled"
    @click="handleEmergencyStop"
  >
    <span class="stop-icon">⏻</span>
    <span class="stop-text">紧急停止</span>
  </el-button>
</template>

<style scoped lang="scss">
.emergency-stop-button {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  background: linear-gradient(145deg, #ff4444, #cc0000) !important;
  border: 4px solid #8b0000 !important;
  box-shadow:
    0 4px 15px rgba(255, 0, 0, 0.4),
    inset 0 2px 4px rgba(255, 255, 255, 0.2);
  transition: all 0.2s ease;
  cursor: pointer;

  &:hover:not(:disabled) {
    transform: scale(1.05);
    box-shadow:
      0 6px 20px rgba(255, 0, 0, 0.6),
      inset 0 2px 4px rgba(255, 255, 255, 0.3);
  }

  &:active:not(:disabled) {
    transform: scale(0.95);
  }

  &:disabled {
    opacity: 0.6;
    cursor: not-allowed;
  }

  .stop-icon {
    font-size: v-bind('buttonSize.fontSize');
    margin-bottom: 4px;
  }

  .stop-text {
    font-size: calc(v-bind('buttonSize.fontSize') * 0.7);
    font-weight: bold;
    color: #fff;
    text-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);
  }
}
</style>
```

### 1.3 二级：业务通用组件（components/business/）

#### 1.3.1 定义与职责

业务通用组件包含特定业务逻辑，具有以下特征：

- **包含业务逻辑**：封装特定业务场景的通用逻辑
- **跨模块复用**：可在多个页面/模块中复用
- **依赖基础组件**：组合基础通用组件构建
- **类型完整**：定义完整的Props和Emits类型

#### 1.3.2 目录结构

```
components/business/
├── device/                       # 设备业务组件
│   ├── DeviceStatusCard.vue      # 设备状态卡片
│   ├── DeviceControlPanel.vue    # 设备控制面板
│   ├── DeviceConnectionPanel.vue # 设备连接面板
│   └── index.ts
├── experiment/                   # 实验业务组件
│   ├── index.ts
│   └── ...
└── index.ts
```

#### 1.3.3 代码示例：业务通用组件

```vue
<!-- components/business/device/DeviceStatusCard.vue -->
<script setup lang="ts">
/**
 * @file DeviceStatusCard.vue
 * @path src/components/business/device/DeviceStatusCard.vue
 * @description 设备状态卡片业务组件，展示设备连接状态、运行状态、报警信息
 * @author Agent
 * @date 2026-03-25
 */

import { computed } from 'vue'
import { GlassCard } from '@/components/common/cards'
import { StatusIndicator, StatusTag } from '@/components/common/status'
import type { DeviceInfo, DeviceStatus, DeviceConnectionStatus } from '@/types/device'

// ==================== Props定义 ====================

interface Props {
  /** 设备信息 */
  device: DeviceInfo
  /** 设备状态 */
  status: DeviceStatus
  /** 连接状态 */
  connectionStatus: DeviceConnectionStatus
}

const props = defineProps<Props>()

// ==================== Emits定义 ====================

const emit = defineEmits<{
  (e: 'click'): void
  (e: 'refresh'): void
}>()

// ==================== 计算属性 ====================

const statusItems = computed(() => [
  { label: '设备ID', value: props.device.id },
  { label: '设备类型', value: props.device.type },
  { label: '连接状态', value: getConnectionLabel(props.connectionStatus) },
])

const alarmCount = computed(() => {
  return props.status.alarms?.length || 0
})

const hasAlarm = computed(() => alarmCount.value > 0)

// ==================== 方法 ====================

function getConnectionLabel(status: DeviceConnectionStatus): string {
  const labels: Record<DeviceConnectionStatus, string> = {
    connected: '已连接',
    connecting: '连接中',
    disconnected: '未连接',
    error: '错误',
  }
  return labels[status]
}

function getStatusType(
  status: DeviceConnectionStatus
): 'success' | 'warning' | 'danger' | 'info' {
  const map: Record<DeviceConnectionStatus, 'success' | 'warning' | 'danger' | 'info'> = {
    connected: 'success',
    connecting: 'warning',
    disconnected: 'info',
    error: 'danger',
  }
  return map[status]
}
</script>

<template>
  <GlassCard class="device-status-card" @click="emit('click')">
    <template #header>
      <div class="card-header">
        <div class="header-left">
          <span class="device-icon">{{ device.icon || '🔌' }}</span>
          <h4 class="device-name">{{ device.name }}</h4>
        </div>
        <div class="header-right">
          <StatusIndicator
            :status="getStatusType(connectionStatus)"
            :pulse="connectionStatus === 'connecting'"
          />
          <StatusTag v-if="hasAlarm" type="danger" :label="`${alarmCount} 报警`" round />
        </div>
      </div>
    </template>

    <div class="card-body">
      <div v-for="item in statusItems" :key="item.label" class="status-row">
        <span class="status-label">{{ item.label }}</span>
        <span class="status-value">{{ item.value }}</span>
      </div>

      <slot />
    </div>

    <template v-if="$slots.footer" #footer>
      <slot name="footer" />
    </template>
  </GlassCard>
</template>

<style scoped lang="scss">
.device-status-card {
  cursor: pointer;
  transition: all 0.2s ease;

  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
  }

  .card-header {
    display: flex;
    align-items: center;
    justify-content: space-between;

    .header-left {
      display: flex;
      align-items: center;
      gap: 8px;

      .device-icon {
        font-size: 20px;
      }

      .device-name {
        font-size: 14px;
        font-weight: 600;
        color: var(--color-text-primary);
        margin: 0;
      }
    }

    .header-right {
      display: flex;
      align-items: center;
      gap: 8px;
    }
  }

  .card-body {
    .status-row {
      display: flex;
      justify-content: space-between;
      padding: 8px 0;
      border-bottom: 1px solid var(--color-border-light);

      &:last-child {
        border-bottom: none;
      }

      .status-label {
        font-size: 12px;
        color: var(--color-text-secondary);
      }

      .status-value {
        font-size: 12px;
        font-weight: 500;
        color: var(--color-text-primary);
      }
    }
  }
}
</style>
```

### 1.4 三级：页面组件（views/）

#### 1.4.1 定义与职责

页面组件是路由入口组件，具有以下特征：

- **页面级逻辑**：处理页面级状态、生命周期、路由参数
- **组合业务组件**：组合一级、二级组件构建完整页面
- **状态管理集成**：使用Pinia Store管理全局状态
- **组合式函数调用**：使用composables封装可复用逻辑

#### 1.4.2 目录结构

```
views/
├── experiment/                   # 实验控制视图
│   ├── MotorControl.vue          # 电机控制页面
│   ├── ElectromagnetControl.vue  # 电磁铁控制页面
│   ├── TemperatureControl.vue    # 温度控制页面
│   ├── PiezoControl.vue          # 压电控制页面
│   └── AmmeterControl.vue        # 皮安表控制页面
├── device/                       # 设备管理视图
│   ├── Connection.vue            # 连接配置页面
│   ├── Status.vue                # 设备状态页面
│   └── PRPath.vue                # PR路径配置页面
├── analysis/                     # 数据分析视图
│   ├── Realtime.vue              # 实时分析
│   ├── History.vue               # 历史数据
│   └── Charts.vue                # 图表分析
├── settings/                     # 系统设置视图
│   ├── Profile.vue               # 用户配置
│   ├── Config.vue                # 系统配置
│   └── Audit.vue                 # 审计日志
├── Layout.vue                    # 主布局
└── Login.vue                     # 登录页面
```

#### 1.4.3 代码示例：页面组件

```vue
<!-- views/experiment/MotorControl.vue -->
<script setup lang="ts">
/**
 * @file MotorControl.vue
 * @path src/views/experiment/MotorControl.vue
 * @description 电机控制页面，集成连接控制、运动控制、位置监测和实验记录功能
 * @author Agent
 * @date 2026-03-27
 * @version 4.0.0
 */

// ==================== 导入顺序规范 ====================
// 1. Vue核心库
import { ref, computed, onMounted, onUnmounted } from 'vue'
// 2. 第三方UI库
import { ElMessage } from 'element-plus'
import { QuestionFilled } from '@element-plus/icons-vue'
// 3. 状态管理
import { useMotorStore } from '@/stores/motor'
// 4. 组合式函数
// 5. API服务
// 6. 本地组件（按层级：common → business → device → experiment）
import { ConnectionPanel, PositionDisplay, PositionChart, IOConfig } from '@/components/device'
import { MotorControl as MotorControlPanel } from '@/components/experiment/motor'
import { ExperimentPanel } from '@/components/experiment'
import { PageHeader, CollapsibleCard, StatusTag } from '@/components/common'
// 7. 类型定义
import type { DeviceConnectionStatus } from '@/types/device'

// ==================== 类型定义 ====================

interface ConnectionStatus {
  type: 'success' | 'warning' | 'danger' | 'info'
  text: string
}

interface HeaderAction {
  key: string
  label: string
  icon?: string
  type?: 'primary' | 'success' | 'warning' | 'danger' | 'info' | 'default'
  loading?: boolean
  disabled?: boolean
}

// ==================== Store引入 ====================

const motorStore = useMotorStore()

// ==================== 响应式状态 ====================

/** 刷新状态 */
const refreshing = ref(false)

/** 状态面板折叠状态 */
const statusCollapsed = ref(false)

/** 图表面板折叠状态 */
const chartCollapsed = ref(false)

/** 图表引用 */
const chartRef = ref<InstanceType<typeof PositionChart> | null>(null)

// ==================== 计算属性 ====================

/**
 * 连接状态计算属性
 */
const connectionStatus = computed<ConnectionStatus>(() => {
  if (motorStore.isConnected) {
    return { type: 'success', text: '已连接' }
  } else if (motorStore.isConnecting) {
    return { type: 'warning', text: '连接中...' }
  } else {
    return { type: 'danger', text: '未连接' }
  }
})

/**
 * 连接状态类型（用于 PageHeader）
 */
const connectionStatusType = computed<'success' | 'warning' | 'danger' | 'info' | 'default'>(() => {
  return connectionStatus.value.type
})

/**
 * 电机状态类型
 */
const motorStatusType = computed<'success' | 'warning' | 'danger' | 'info' | 'primary'>(() => {
  const statusMap: Record<string, 'success' | 'warning' | 'danger' | 'info' | 'primary'> = {
    ready: 'success',
    running: 'primary',
    error: 'danger',
    emergency_stop: 'danger',
    disconnected: 'info',
  }
  return statusMap[motorStore.status] || 'info'
})

/**
 * 页面头部操作按钮
 */
const headerActions = computed<HeaderAction[]>(() => [
  {
    key: 'refresh',
    label: '刷新数据',
    loading: refreshing.value,
  },
  {
    key: 'export',
    label: '导出数据',
  },
])

// ==================== 方法 ====================

/**
 * 格式化位置显示
 */
function formatPosition(value: number | undefined | null): string {
  if (value === undefined || value === null) return '--'
  return Number(value).toFixed(3)
}

/**
 * 处理页面头部操作
 */
async function handleHeaderAction(key: string): Promise<void> {
  switch (key) {
    case 'refresh':
      await handleRefresh()
      break
    case 'export':
      await handleExport()
      break
  }
}

/**
 * 刷新数据
 */
async function handleRefresh(): Promise<void> {
  refreshing.value = true
  try {
    await motorStore.fetchStatus()
    ElMessage.success('数据已刷新')
  } catch (error) {
    ElMessage.error(`刷新失败：${(error as Error).message}`)
  } finally {
    refreshing.value = false
  }
}

/**
 * 导出数据
 */
async function handleExport(): Promise<void> {
  try {
    const exportData = {
      timestamp: new Date().toISOString(),
      device: 'motor',
      status: {
        connected: motorStore.isConnected,
        status: motorStore.status,
        position_steps: motorStore.positionSteps,
        position_mm: motorStore.positionMm,
        velocity: motorStore.velocity,
        limits: motorStore.limits,
      },
    }

    const jsonStr = JSON.stringify(exportData, null, 2)
    const blob = new Blob([jsonStr], { type: 'application/json' })
    const url = URL.createObjectURL(blob)
    const link = document.createElement('a')
    link.href = url
    link.download = `motor-data-${new Date().toISOString().slice(0, 10)}.json`
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)
    URL.revokeObjectURL(url)

    ElMessage.success('数据导出成功')
  } catch (error) {
    console.error('导出失败:', error)
    ElMessage.error(`导出失败：${(error as Error).message}`)
  }
}

// ==================== 生命周期 ====================

onMounted(() => {
  motorStore.fetchStatus()
})

onUnmounted(() => {
  // 清理资源
})
</script>

<template>
  <div class="motor-control-page">
    <!-- 页面头部 -->
    <PageHeader
      title="电机控制"
      subtitle="精密电机运动控制系统"
      :status="connectionStatusType"
      :actions="headerActions"
      @action="handleHeaderAction"
    />

    <!-- 主内容区域 -->
    <div class="main-content">
      <el-row :gutter="24">
        <!-- 左侧：控制区域 -->
        <el-col :xs="24" :sm="24" :lg="8">
          <ConnectionPanel class="control-card" />
          <MotorControlPanel class="control-card" />
          <PositionDisplay class="monitor-card" />
          <IOConfig class="control-card" />
          <ExperimentPanel class="monitor-card" />
        </el-col>

        <!-- 右侧：实时数据展示区域 -->
        <el-col :xs="24" :sm="24" :lg="16">
          <!-- 设备状态卡片 -->
          <CollapsibleCard
            title="设备状态"
            v-model:collapsed="statusCollapsed"
            class="status-card"
          >
            <div class="status-grid">
              <div class="status-group">
                <div class="status-group-title">运行状态</div>
                <div class="status-items">
                  <div class="status-item">
                    <span class="status-label">连接状态</span>
                    <StatusTag :type="connectionStatus.type" :label="connectionStatus.text" />
                  </div>
                  <div class="status-item">
                    <span class="status-label">运行状态</span>
                    <StatusTag :type="motorStatusType" :label="motorStore.status || '未知'" />
                  </div>
                </div>
              </div>
            </div>
          </CollapsibleCard>

          <!-- 实时曲线卡片 -->
          <CollapsibleCard
            title="实时曲线"
            v-model:collapsed="chartCollapsed"
            class="chart-card"
          >
            <div class="chart-container">
              <PositionChart ref="chartRef" height="300px" />
            </div>
          </CollapsibleCard>
        </el-col>
      </el-row>
    </div>
  </div>
</template>

<style scoped lang="scss">
.motor-control-page {
  min-height: 100%;
  display: flex;
  flex-direction: column;
  background-color: var(--color-bg-secondary);
}

.main-content {
  flex: 1;
  padding: var(--spacing-6);
  max-width: var(--content-max-width);
  margin: 0 auto;
  width: 100%;
}

.control-card,
.monitor-card {
  margin-bottom: var(--spacing-4);
}

.status-card {
  margin-bottom: var(--spacing-4);
}

.status-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: var(--spacing-6);
}

.status-group {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-3);
}

.status-group-title {
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-semibold);
  color: var(--color-text-secondary);
  padding-bottom: var(--spacing-2);
  border-bottom: 1px solid var(--color-border-primary);
}

.status-items {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-3);
}

.status-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: var(--spacing-2) 0;
}

.status-label {
  font-size: var(--font-size-sm);
  color: var(--color-text-secondary);
}

.chart-container {
  height: 320px;
}

@media (max-width: 768px) {
  .main-content {
    padding: var(--spacing-4);
  }

  .status-grid {
    grid-template-columns: 1fr;
  }
}
</style>
```

---

## 2. 路由配置

### 2.1 路由结构

```javascript
/**
 * @file router/index.js
 * @description 路由配置
 */

import { createRouter, createWebHistory } from 'vue-router'
import { lazy } from './lazy'

const routes = [
  {
    path: '/',
    component: () => import('@/views/Layout.vue'),
    redirect: '/experiment/motor',
    children: [
      // 实验控制
      {
        path: 'experiment',
        children: [
          { path: 'motor', component: lazy('experiment/MotorControl') },
          { path: 'electromagnet', component: lazy('experiment/ElectromagnetControl') },
          { path: 'temperature', component: lazy('experiment/TemperatureControl') },
          { path: 'piezo', component: lazy('experiment/PiezoControl') },
          { path: 'ammeter', component: lazy('experiment/AmmeterControl') },
        ],
      },
      // 设备管理
      {
        path: 'device',
        children: [
          { path: 'status', component: lazy('device/Status') },
          { path: 'connection', component: lazy('device/Connection') },
          { path: 'pr-path', component: lazy('device/PRPath') },
        ],
      },
      // 数据分析
      {
        path: 'analysis',
        children: [
          { path: '', redirect: 'realtime' },
          { path: 'realtime', component: lazy('analysis/Realtime') },
          { path: 'history', component: lazy('analysis/History') },
          { path: 'charts', component: lazy('analysis/Charts') },
        ],
      },
      // 系统设置
      {
        path: 'settings',
        children: [
          { path: 'profile', component: lazy('settings/Profile') },
          { path: 'config', component: lazy('settings/Config') },
          { path: 'audit', component: lazy('settings/Audit') },
          { path: 'performance', component: lazy('settings/Performance') },
          { path: 'users', component: lazy('settings/UserManagement') },
          { path: 'about', component: lazy('settings/About') },
        ],
      },
    ],
  },
  { path: '/login', component: lazy('Login') },
  { path: '/:pathMatch(.*)*', component: lazy('NotFound') },
]

const router = createRouter({
  history: createWebHistory(),
  routes,
})

export default router
```

---

## 3. 样式架构

### 3.1 目录结构

```
styles/
├── design-tokens.css          # 设计令牌（CSS变量）
├── design-system.css          # 设计系统
├── global.css                 # 全局样式
├── layout.css                 # 布局样式
├── animations.scss            # 动画样式
├── page-layout.scss           # 页面布局
├── _components-enhanced.scss  # 组件增强样式
└── variables.scss             # SCSS变量
```

### 3.2 设计令牌

```css
/* design-tokens.css */
:root {
  /* 颜色 */
  --color-primary: #409EFF;
  --color-success: #67C23A;
  --color-warning: #E6A23C;
  --color-danger: #F56C6C;
  --color-info: #909399;

  /* 背景 */
  --color-bg-primary: #FFFFFF;
  --color-bg-secondary: #F5F7FA;
  --color-bg-tertiary: #E4E7ED;

  /* 边框 */
  --color-border: #DCDFE6;
  --color-border-light: #E4E7ED;

  /* 文字 */
  --color-text-primary: #303133;
  --color-text-regular: #606266;
  --color-text-secondary: #909399;
  --color-text-placeholder: #C0C4CC;

  /* 间距 */
  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;
  --spacing-xl: 32px;

  /* 圆角 */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;

  /* 阴影 */
  --shadow-sm: 0 2px 4px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 8px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 8px 16px rgba(0, 0, 0, 0.15);

  /* 过渡 */
  --transition-fast: 0.15s ease;
  --transition-normal: 0.3s ease;
  --transition-slow: 0.5s ease;
}
```

---

## 4. 前端架构反模式

### 4.1 反模式清单

| 反模式 | 问题描述 | 正确做法 |
|--------|----------|----------|
| **组件中直接调用axios** | 组件直接使用axios发送请求，无法统一处理错误、重试 | 封装API服务类，组件调用服务类方法 |
| **重复定义类型** | 多个组件重复定义相同类型，导致类型不一致 | 类型定义集中在`types/`目录，统一导出 |
| **Store中直接操作DOM** | Store中直接操作DOM元素，违反单向数据流 | Store只管理状态，DOM操作在组件中完成 |
| **组件间透传复杂状态** | 通过props逐层传递复杂状态，难以维护 | 使用Pinia Store管理全局状态 |
| **未释放定时器/订阅** | 组件销毁时未清理定时器、事件监听、WebSocket订阅 | 在onUnmounted中清理所有资源 |
| **使用any类型** | 使用any类型绕过类型检查，失去类型安全 | 定义完整类型，禁止any |
| **魔法数字/字符串** | 代码中硬编码数字、字符串，难以维护 | 定义常量，使用枚举 |
| **模板中复杂表达式** | 模板中编写复杂计算逻辑，难以调试 | 提取为计算属性或方法 |

### 4.2 反模式示例与修正

#### 4.2.1 反模式：组件中直接调用axios

```vue
<!-- ❌ 错误示例：组件中直接调用axios -->
<script setup lang="ts">
import axios from 'axios'
import { ref } from 'vue'

const position = ref(0)

async function moveMotor() {
  try {
    // 直接在组件中调用axios，无法统一处理错误、重试
    const response = await axios.post('/api/v1/motor/move', {
      position: position.value,
      speed: 500
    })
    console.log(response.data)
  } catch (error) {
    // 错误处理分散在各个组件中
    console.error(error)
  }
}
</script>
```

```vue
<!-- ✅ 正确示例：使用API服务类 -->
<script setup lang="ts">
import { ref } from 'vue'
import { MotorApiService } from '@/api/services'
import { ElMessage } from 'element-plus'

const motorApi = new MotorApiService('default')
const position = ref(0)

async function moveMotor() {
  try {
    // 使用API服务类，统一处理请求、错误、重试
    const result = await motorApi.absoluteMove({
      targetPosition: position.value,
      speed: 500
    })
    
    if (result) {
      ElMessage.success('运动指令下发成功')
    }
  } catch (error) {
    // 统一的错误处理
    ElMessage.error(`运动指令下发失败: ${(error as Error).message}`)
  }
}
</script>
```

#### 4.2.2 反模式：重复定义类型

```typescript
// ❌ 错误示例：多个文件重复定义相同类型

// components/motor/MotorControl.vue
interface MotorStatus {
  position: number
  speed: number
  isMoving: boolean
}

// components/motor/MotorStatusCard.vue
interface MotorStatus {
  position: number      // 重复定义
  velocity: number      // 命名不一致！
  moving: boolean       // 命名不一致！
}

// stores/motor.js
interface MotorStatus {
  position_mm: number   // 命名风格不一致！
  speed: number
  is_moving: boolean    // 命名风格不一致！
}
```

```typescript
// ✅ 正确示例：类型定义集中在types/目录

// types/device.ts
export interface MotorStatus {
  /** 当前位置 (mm) */
  positionMm: number
  /** 当前位置 (steps) */
  positionSteps: number
  /** 是否正在移动 */
  isMoving: boolean
  /** 移动速度 (mm/s) */
  velocityMmS: number
  /** 报警代码 */
  alarmCode: number
  /** 报警文本 */
  alarmText: string
  /** 是否已连接 */
  connected: boolean
}

// components/motor/MotorControl.vue
import type { MotorStatus } from '@/types/device'

// components/motor/MotorStatusCard.vue
import type { MotorStatus } from '@/types/device'

// stores/motor.js
import type { MotorStatus } from '@/types/device'
```

#### 4.2.3 反模式：未释放定时器

```vue
<!-- ❌ 错误示例：未释放定时器导致内存泄漏 -->
<script setup lang="ts">
import { ref, onMounted } from 'vue'

const data = ref(null)

onMounted(() => {
  // 定时器未保存引用，无法在组件销毁时清理
  setInterval(() => {
    fetchData()
  }, 1000)
})

async function fetchData() {
  // ...
}
</script>
```

```vue
<!-- ✅ 正确示例：在onUnmounted中释放定时器 -->
<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const data = ref(null)
let pollingTimer: ReturnType<typeof setInterval> | null = null

onMounted(() => {
  startPolling()
})

onUnmounted(() => {
  // 组件销毁时必须清理定时器
  stopPolling()
})

function startPolling(): void {
  if (pollingTimer) return
  
  pollingTimer = setInterval(() => {
    fetchData()
  }, 1000)
}

function stopPolling(): void {
  if (pollingTimer) {
    clearInterval(pollingTimer)
    pollingTimer = null
  }
}

async function fetchData() {
  // ...
}
</script>
```

#### 4.2.4 反模式：使用any类型

```typescript
// ❌ 错误示例：使用any类型

// 失去类型检查
function processData(data: any) {
  return data.value  // data可能没有value属性，但编译通过
}

// 组件中使用any
const motorStatus = ref<any>(null)  // 失去类型提示
```

```typescript
// ✅ 正确示例：定义完整类型

import type { MotorStatus } from '@/types/device'

function processData(data: MotorStatus) {
  return data.positionMm  // 有完整的类型提示和检查
}

// 组件中使用具体类型
const motorStatus = ref<MotorStatus | null>(null)
```

#### 4.2.5 反模式：魔法数字/字符串

```vue
<!-- ❌ 错误示例：魔法数字/字符串 -->
<script setup lang="ts">
const status = ref('ready')  // 魔法字符串

function checkPosition(pos: number) {
  if (pos > 50000) {  // 魔法数字
    // ...
  }
}

function moveMotor() {
  // 魔法数字
  await motorApi.absoluteMove({
    targetPosition: position.value,
    speed: 500,
    acceleration: 100
  })
}
</script>
```

```vue
<!-- ✅ 正确示例：定义常量/枚举 -->
<script setup lang="ts">
import { DeviceStatus } from '@/types/device'

// 定义常量
const MOTOR_MAX_POSITION = 50000
const MOTOR_DEFAULT_SPEED = 500
const MOTOR_DEFAULT_ACCELERATION = 100

const status = ref<DeviceStatus>(DeviceStatus.READY)

function checkPosition(pos: number) {
  if (pos > MOTOR_MAX_POSITION) {
    // ...
  }
}

function moveMotor() {
  await motorApi.absoluteMove({
    targetPosition: position.value,
    speed: MOTOR_DEFAULT_SPEED,
    acceleration: MOTOR_DEFAULT_ACCELERATION
  })
}
</script>
```

#### 4.2.6 反模式：模板中复杂表达式

```vue
<!-- ❌ 错误示例：模板中复杂表达式 -->
<template>
  <div>
    <!-- 复杂的三元表达式，难以阅读和调试 -->
    <span>
      {{ motorStore.status === 'ready' ? '就绪' : 
         motorStore.status === 'running' ? '运行中' : 
         motorStore.status === 'error' ? '错误' : '未知' }}
    </span>
    
    <!-- 复杂的计算逻辑 -->
    <span>
      {{ (motorStore.positionSteps * 0.01).toFixed(3) + ' mm' }}
    </span>
  </div>
</template>
```

```vue
<!-- ✅ 正确示例：提取为计算属性 -->
<script setup lang="ts">
import { computed } from 'vue'
import { useMotorStore } from '@/stores/motor'

const motorStore = useMotorStore()

const statusText = computed(() => {
  const statusMap: Record<string, string> = {
    ready: '就绪',
    running: '运行中',
    error: '错误',
    disconnected: '未连接',
  }
  return statusMap[motorStore.status] || '未知'
})

const formattedPosition = computed(() => {
  return (motorStore.positionSteps * 0.01).toFixed(3) + ' mm'
})
</script>

<template>
  <div>
    <span>{{ statusText }}</span>
    <span>{{ formattedPosition }}</span>
  </div>
</template>
```

---

## 5. 相关文档

- [前端架构概述](./README.md)
- [状态管理与API封装](./state-management.md)
- [整体架构设计](../overall-architecture.md)
- [后端架构](../backend-architecture.md)
- [组件库文档](../../08-frontend-components/component-library-overview.md)

---

## 关联上下文

→ 关联：[前端架构概述-架构分层图](./README.md#架构分层图)
→ 关联：[状态管理与API封装-Pinia Store设计](./state-management.md#pinia-store-设计原则)
→ 关联：[数据流设计-前端数据流](../data-flow/frontend-data-flow.md)
→ 关联：[组件库文档-基础组件](../../08-frontend-components/component-library-overview.md)

---

**文档修订历史**

| 版本 | 日期 | 作者 | 修订内容 |
|------|------|------|----------|
| v1.0.0 | 2026-03-15 | CAUC-SEP技术团队 | 初始版本 |
| v2.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 拆分文档结构，独立为Vue架构与组件规范文档 |
