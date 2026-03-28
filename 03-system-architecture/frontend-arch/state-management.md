# 状态管理与API封装

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#Pinia #Store设计 #组合式函数 #API封装 #TypeScript类型 #WebSocket #状态管理
- 关联模块：[前端架构概述](./README.md)、[Vue架构](./vue-architecture.md)、[数据流设计](../data-flow/README.md)、[API参考](../../07-api-reference/00-api-overview.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

<!--
文件名: state-management.md
路径: docs/technical-docs/03-system-architecture/frontend-arch/state-management.md
功能: 状态管理与API封装详细文档
关键词: Pinia Store, 组合式函数, API服务类, TypeScript类型定义, 状态管理
作者: CAUC-SEP技术团队
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: v2.0.0
依赖: Pinia 2.1+, Vue 3.4+, TypeScript 5.0+, Axios 1.8+
安全约束: 所有设备控制API必须包含参数校验、异常重试、急停优先执行
-->

---

## 目录

- [1. 状态管理规范](#1-状态管理规范)
  - [1.1 Pinia Store 设计原则](#11-pinia-store-设计原则)
  - [1.2 Store 目录结构](#12-store-目录结构)
  - [1.3 Store 代码示例](#13-store-代码示例)
  - [1.4 Store 说明表](#14-store-说明表)
- [2. 组合式函数规范](#2-组合式函数规范)
  - [2.1 设计原则](#21-设计原则)
  - [2.2 目录结构](#22-目录结构)
  - [2.3 代码示例](#23-代码示例)
  - [2.4 组合式函数说明表](#24-组合式函数说明表)
- [3. API封装规范](#3-api封装规范)
  - [3.1 设计原则](#31-设计原则)
  - [3.2 目录结构](#32-目录结构)
  - [3.3 代码示例：基础API服务类](#33-代码示例基础api服务类)
  - [3.4 代码示例：电机API服务类](#34-代码示例电机api服务类)
  - [3.5 API服务说明表](#35-api服务说明表)
- [4. 类型定义规范](#4-类型定义规范)
  - [4.1 设计原则](#41-设计原则)
  - [4.2 目录结构](#42-目录结构)
  - [4.3 代码示例](#43-代码示例)
- [5. 相关文档](#5-相关文档)

---

## 1. 状态管理规范

### 1.1 Pinia Store 设计原则

| 原则 | 说明 |
|------|------|
| **按设备模块拆分** | 每个设备类型对应独立Store（motor、electromagnet、temperature等） |
| **组合式API风格** | 使用`defineStore` + Setup Store语法 |
| **类型完整** | 所有状态、方法必须有完整TypeScript类型 |
| **操作日志** | 关键操作必须记录日志，支持审计追溯 |
| **WebSocket集成** | 实时状态通过WebSocket更新，Store管理连接生命周期 |

### 1.2 Store 目录结构

```
stores/
├── motor.js              # 电机状态Store
├── electromagnet.js      # 电磁铁状态Store
├── temperature.js        # 温度控制器状态Store
├── piezo.js              # 压电控制器状态Store
├── ammeter.js            # 皮安表状态Store
├── devices.js            # 设备统一管理Store
├── experiment.js         # 实验状态Store
├── analysis.js           # 数据分析状态Store
├── user.js               # 用户状态Store
├── settings.js           # 系统设置Store
├── audit.js              # 审计日志Store
└── index.js              # Store入口
```

### 1.3 Store 代码示例

```javascript
/**
 * @file motor.js
 * @path src/stores/motor.js
 * @description 电机控制状态管理Store，封装电机操作、状态监控、PR路径等功能
 * @author Agent
 * @date 2024-03-07
 * @dependencies pinia, vue, composables, utils
 */

import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import { useDeviceBase } from '../composables/useDeviceBase'
import { useWebSocket } from '../composables/useWebSocket'
import { get, post } from '../utils/apiRequest'
import { WS_BASE_URL } from '../config/api'

export const useMotorStore = defineStore('motor', () => {
  // ==================== 组合式函数调用 ====================

  /**
   * 使用设备基础状态管理
   * 提供通用的连接状态、告警、加载状态管理
   */
  const {
    isConnected,
    isConnecting,
    status,
    alarmMessage,
    wsConnected,
    loading,
    canControl: _baseCanControl,
    showError,
    clearAlarm,
    setLoading,
    resetState,
    _updateStatus,
  } = useDeviceBase('motor')

  // ==================== 电机特有状态 ====================

  /** 电机位置（步数） */
  const positionSteps = ref(0)

  /** 电机位置（毫米） */
  const positionMm = ref(0)

  /** 电机速度 */
  const velocity = ref(0)

  /** 电机限位配置 */
  const limits = ref({
    positive_mm: 50,
    negative_mm: -50,
    positive_steps: 80000,
    negative_steps: -80000,
  })

  /** 报警代码 */
  const alarmCode = ref(null)

  /** 报警文本 */
  const alarmText = ref('')

  /** PR路径配置 */
  const prPaths = ref({})

  /** 位置历史记录 */
  const positionHistory = ref([])

  /** 最大位置历史记录数量 */
  const MAX_POSITION_HISTORY_COUNT = 500

  // ==================== 计算属性 ====================

  /**
   * 是否允许控制电机
   * 覆盖基础canControl，增加状态检查
   */
  const canControl = computed(() => {
    return isConnected.value && status.value === 'ready'
  })

  /**
   * 是否处于急停状态
   */
  const isEmergencyStopped = computed(() => {
    return status.value === 'emergency_stop'
  })

  /**
   * 限位状态描述
   */
  const limitStatus = computed(() => {
    if (positionMm.value >= limits.value.positive_mm - 1) return '正向限位'
    if (positionMm.value <= limits.value.negative_mm + 1) return '负向限位'
    return '正常'
  })

  /**
   * 限位状态类型（用于UI显示）
   */
  const limitStatusType = computed(() => {
    if (limitStatus.value === '正常') return 'success'
    return 'warning'
  })

  // ==================== WebSocket 连接管理 ====================

  /**
   * WebSocket消息处理函数
   *
   * @param {Object} data - WebSocket接收到的数据
   */
  function handleWebSocketMessage(data) {
    // 处理心跳消息
    if (data.type === 'ping' || data.ping) {
      motorWS.send({ type: 'pong' })
      return
    }

    // 处理设备状态更新
    if (data.position_steps !== undefined) {
      positionSteps.value = data.position_steps
      positionMm.value = data.position_mm
      status.value = data.status
      isConnected.value = data.status !== 'disconnected'

      // 添加到位置历史记录
      if (data.position_mm !== undefined) {
        const positionRecord = {
          timestamp: Date.now(),
          value: data.position_mm,
          steps: data.position_steps,
        }
        positionHistory.value.push(positionRecord)

        // 限制历史记录长度
        if (positionHistory.value.length > MAX_POSITION_HISTORY_COUNT) {
          positionHistory.value = positionHistory.value.slice(-MAX_POSITION_HISTORY_COUNT)
        }
      }
    }

    // 处理报警消息
    if (data.alarm_code !== undefined && data.alarm_code !== 0) {
      alarmCode.value = data.alarm_code
      alarmText.value = data.alarm_text || ''
      showError(`报警: ${data.alarm_text || `代码 ${data.alarm_code}`}`)
    }
  }

  /**
   * 初始化WebSocket连接
   */
  const motorWS = useWebSocket({
    url: `${WS_BASE_URL}/ws/motor`,
    onMessage: handleWebSocketMessage,
    onOpen: () => {
      console.log('Motor WebSocket connected')
    },
    onClose: () => {
      console.log('Motor WebSocket disconnected')
    },
    onError: (error) => {
      console.error('Motor WebSocket error:', error)
    },
    reconnectInterval: 3000,
    heartbeatInterval: 30000,
  })

  // ==================== API 操作方法 ====================

  /**
   * 获取电机状态
   *
   * @returns {Promise<Object|null>} 状态数据或null
   */
  async function fetchStatus() {
    const result = await get('/api/v1/motor/status', null, {
      onError: (msg) => {
        console.error('Failed to fetch status:', msg)
        isConnected.value = false
        status.value = 'disconnected'
      },
    })

    if (result.success && result.data) {
      const data = result.data
      status.value = data.status
      positionSteps.value = data.position_steps
      positionMm.value = data.position_mm
      limits.value.positive_steps = data.limit_positive
      limits.value.negative_steps = data.limit_negative
      isConnected.value = data.connected
      return data
    }

    return null
  }

  /**
   * 连接电机
   *
   * @returns {Promise<boolean>} 连接是否成功
   */
  async function connectMotor() {
    isConnecting.value = true

    const result = await post('/motor/connect', null, {
      onError: (msg) => showError('连接错误: ' + msg),
    })

    if (result.success && result.data?.success) {
      isConnected.value = true
      status.value = result.data.status
      await fetchStatus()
      motorWS.connect()
      isConnecting.value = false
      return true
    }

    isConnecting.value = false
    showError('连接失败: ' + (result.message || '未知错误'))
    return false
  }

  /**
   * 绝对定位运动
   *
   * @param {number} positionMm - 目标位置（毫米）
   * @param {number} velocityMmS - 运动速度（毫米/秒）
   * @returns {Promise<boolean>} 运动是否成功
   */
  async function moveAbsolute(positionMm, velocityMmS) {
    if (!canControl.value) {
      showError('电机未就绪，无法运动')
      return false
    }

    const result = await post(
      '/motor/move',
      {
        position_mm: positionMm,
        velocity_mm_s: velocityMmS,
      },
      {
        onError: (msg) => showError('运动错误: ' + msg),
      }
    )

    return result.success && result.data?.success
  }

  /**
   * 急停
   *
   * @returns {Promise<boolean>} 急停是否成功
   */
  async function emergencyStop() {
    const result = await post('/motor/emergency_stop', null, {
      onLoading: setLoading,
      loadingKey: 'emergencyStop',
      onError: (msg) => showError('急停错误: ' + msg),
    })

    if (result.success) {
      status.value = 'emergency_stop'
    }

    return result.success && result.data?.success
  }

  // ==================== 导出 ====================

  return {
    // 基础状态
    isConnected,
    isConnecting,
    status,
    alarmMessage,
    wsConnected,
    loading,

    // 电机特有状态
    positionSteps,
    positionMm,
    velocity,
    limits,
    alarmCode,
    alarmText,
    prPaths,
    positionHistory,

    // 计算属性
    canControl,
    isEmergencyStopped,
    limitStatus,
    limitStatusType,

    // 基础方法
    showError,
    clearAlarm,
    setLoading,

    // 电机操作方法
    fetchStatus,
    connectMotor,
    moveAbsolute,
    emergencyStop,

    // WebSocket方法
    connectWebSocket: motorWS.connect,
    disconnectWebSocket: motorWS.disconnect,
  }
})
```

### 1.4 Store 说明表

| Store | 功能说明 | 主要状态 | 主要方法 |
|-------|----------|----------|----------|
| `motor.js` | 电机状态管理 | positionSteps, positionMm, velocity, limits | moveAbsolute, jog, emergencyStop, home |
| `electromagnet.js` | 电磁铁状态管理 | current, targetCurrent, maxCurrent | setCurrent, startScan, calibrate |
| `temperature.js` | 温度状态管理 | currentTemp, targetTemp, isHeating | setTemperature, setPID, startProgram |
| `piezo.js` | 压电状态管理 | voltages, displacements, channels | setVoltage, calibrate |
| `ammeter.js` | 皮安表状态管理 | current, range, sampleRate, isSampling | startSampling, stopSampling, setRange |
| `devices.js` | 设备统一管理 | deviceRegistry, connectionStatus | registerDevice, unregisterDevice |
| `user.js` | 用户状态管理 | isLoggedIn, userInfo, permissions | login, logout, checkPermission |

---

## 2. 组合式函数规范

### 2.1 设计原则

| 原则 | 说明 |
|------|------|
| **单一职责** | 每个composable只负责一个特定功能 |
| **生命周期管理** | 定时器、事件监听、WebSocket订阅必须在组件销毁时自动释放 |
| **参数可配置** | 通过options参数提供配置灵活性 |
| **返回值规范** | 返回对象包含响应式状态、计算属性、方法 |
| **类型完整** | 所有参数、返回值必须有完整TypeScript类型 |

### 2.2 目录结构

```
composables/
├── use-motor-status.ts           # 电机状态管理
├── use-electromagnet-status.ts   # 电磁铁状态管理
├── use-temperature-status.ts     # 温度状态管理
├── use-piezo-status.ts           # 压电状态管理
├── use-ammeter-status.ts         # 皮安表状态管理
├── use-device-status.ts          # 通用设备状态管理
├── use-device-connection.ts      # 设备连接管理
├── use-device-status-ws.ts       # 设备状态WebSocket订阅
├── use-polling.ts                # 轮询管理
├── use-alarm-manager.ts          # 报警管理
├── useWebSocket.js               # WebSocket连接管理
├── useDeviceBase.js              # 设备基础功能
├── useErrorHandler.js            # 错误处理
├── useOperationFeedback.js       # 操作反馈
├── useKeyboardShortcuts.js       # 键盘快捷键
└── index.ts
```

### 2.3 代码示例

```typescript
/**
 * @file use-motor-status.ts
 * @path src/composables/use-motor-status.ts
 * @description 电机状态管理组合式函数，封装状态获取、轮询、WebSocket订阅
 * @author Agent
 * @date 2026-03-25
 * @dependencies @/api/services, @/types/device
 */

import { ref, computed, onMounted, onUnmounted, type Ref, type ComputedRef } from 'vue'
import { MotorApiService } from '@/api/services'
import type { MotorStatus, MotorConfig } from '@/types/device'

// ==================== 类型定义 ====================

/**
 * 电机状态管理选项
 */
export interface UseMotorStatusOptions {
  /** 电机ID */
  motorId?: string
  /** 是否自动刷新状态 */
  autoRefresh?: boolean
  /** 刷新间隔（毫秒） */
  refreshInterval?: number
  /** 是否在组件挂载时立即获取状态 */
  immediate?: boolean
}

/**
 * 电机状态管理返回值
 */
export interface UseMotorStatusReturn {
  /** 电机状态 */
  motorStatus: Ref<MotorStatus | null>
  /** 电机配置 */
  motorConfig: Ref<MotorConfig | null>
  /** 是否正在加载 */
  isLoading: Ref<boolean>
  /** 是否已连接 */
  isConnected: ComputedRef<boolean>
  /** 是否处于报警状态 */
  isAlarm: ComputedRef<boolean>
  /** 实时位置 */
  realTimePosition: ComputedRef<number>
  /** 实时速度 */
  realTimeSpeed: ComputedRef<number>
  /** 错误信息 */
  error: Ref<Error | null>
  /** 刷新电机状态 */
  refreshMotorStatus: () => Promise<void>
  /** 获取电机配置 */
  fetchMotorConfig: () => Promise<void>
  /** 开始轮询 */
  startPolling: () => void
  /** 停止轮询 */
  stopPolling: () => void
}

// ==================== 组合式函数实现 ====================

/**
 * 电机状态管理组合式函数
 *
 * @param options - 配置选项
 * @returns 电机状态管理方法和状态
 *
 * @example
 * ```typescript
 * const {
 *   motorStatus,
 *   isConnected,
 *   isAlarm,
 *   realTimePosition,
 *   refreshMotorStatus
 * } = useMotorStatus({ motorId: 'default', autoRefresh: true });
 * ```
 */
export function useMotorStatus(options: UseMotorStatusOptions = {}): UseMotorStatusReturn {
  // 参数解构与默认值
  const { motorId = 'default', autoRefresh = true, refreshInterval = 100, immediate = true } = options

  // API服务实例
  const motorApi = new MotorApiService(motorId)

  // ==================== 响应式状态 ====================

  const motorStatus = ref<MotorStatus | null>(null)
  const motorConfig = ref<MotorConfig | null>(null)
  const isLoading = ref(false)
  const error = ref<Error | null>(null)

  // 轮询定时器
  let pollingTimer: ReturnType<typeof setInterval> | null = null

  // ==================== 计算属性 ====================

  const isConnected = computed(() => {
    return motorStatus.value?.connected ?? false
  })

  const isAlarm = computed(() => {
    return (motorStatus.value?.alarmCode ?? 0) !== 0
  })

  const realTimePosition = computed(() => {
    return motorStatus.value?.positionMm ?? 0
  })

  const realTimeSpeed = computed(() => {
    return motorStatus.value?.velocityMmS ?? 0
  })

  // ==================== 方法 ====================

  /**
   * 刷新电机状态
   */
  async function refreshMotorStatus(): Promise<void> {
    try {
      const result = await motorApi.getStatus()
      motorStatus.value = result
      error.value = null
    } catch (e) {
      error.value = e as Error
      console.error('[useMotorStatus] 获取电机状态失败:', e)
    }
  }

  /**
   * 获取电机配置
   */
  async function fetchMotorConfig(): Promise<void> {
    isLoading.value = true

    try {
      const result = await motorApi.getConfig()
      motorConfig.value = result
      error.value = null
    } catch (e) {
      error.value = e as Error
      console.error('[useMotorStatus] 获取电机配置失败:', e)
    } finally {
      isLoading.value = false
    }
  }

  /**
   * 开始轮询
   */
  function startPolling(): void {
    if (pollingTimer) return

    pollingTimer = setInterval(() => {
      refreshMotorStatus()
    }, refreshInterval)
  }

  /**
   * 停止轮询
   */
  function stopPolling(): void {
    if (pollingTimer) {
      clearInterval(pollingTimer)
      pollingTimer = null
    }
  }

  // ==================== 生命周期 ====================

  onMounted(() => {
    if (immediate) {
      refreshMotorStatus()
      fetchMotorConfig()
    }
    if (autoRefresh) {
      startPolling()
    }
  })

  onUnmounted(() => {
    // 组件销毁时必须停止轮询，避免内存泄漏
    stopPolling()
  })

  // ==================== 返回值 ====================

  return {
    motorStatus,
    motorConfig,
    isLoading,
    isConnected,
    isAlarm,
    realTimePosition,
    realTimeSpeed,
    error,
    refreshMotorStatus,
    fetchMotorConfig,
    startPolling,
    stopPolling,
  }
}

export default useMotorStatus
```

### 2.4 组合式函数说明表

| Composable | 功能说明 | 主要返回值 |
|------------|----------|------------|
| `useMotorStatus` | 电机状态管理 | motorStatus, isConnected, isAlarm, realTimePosition |
| `useElectromagnetStatus` | 电磁铁状态管理 | electromagnetStatus, current, isOutputEnabled |
| `useTemperatureStatus` | 温度状态管理 | temperatureStatus, currentTemp, isHeating |
| `useDeviceConnection` | 设备连接管理 | isConnected, isConnecting, connect, disconnect |
| `usePolling` | 轮询管理 | startPolling, stopPolling, isPolling |
| `useAlarmManager` | 报警管理 | alarms, hasAlarm, acknowledgeAlarm, clearAlarms |
| `useWebSocket` | WebSocket连接管理 | isConnected, subscribe, unsubscribe, send |

---

## 3. API封装规范

### 3.1 设计原则

| 原则 | 说明 |
|------|------|
| **服务类模式** | 按设备模块封装API服务类，继承BaseApiService |
| **统一请求处理** | 复用unwrapResponse工具函数解包响应 |
| **异常重试机制** | 内置3次指数退避重试，急停接口优先执行 |
| **参数校验前置** | 所有接口入参必须校验，非法参数直接拦截 |
| **类型完整** | 所有请求参数、响应数据必须有完整TypeScript类型 |

### 3.2 目录结构

```
api/
├── services/                     # API服务类
│   ├── base-api-service.ts       # 基础API服务类
│   ├── motor-api-service.ts      # 电机API服务
│   ├── electromagnet-api-service.ts
│   ├── temperature-api-service.ts
│   ├── piezo-api-service.ts
│   ├── ammeter-api-service.ts
│   ├── device-api-service.ts     # 设备通用API服务
│   ├── user-api-service.ts
│   ├── analysis-api-service.ts
│   ├── update-api-service.ts
│   └── index.ts
├── client.ts                     # Axios客户端配置
├── websocket-optimized.ts        # WebSocket客户端
└── websocket.js                  # WebSocket连接管理
```

### 3.3 代码示例：基础API服务类

```typescript
/**
 * @file base-api-service.ts
 * @path src/api/services/base-api-service.ts
 * @description API服务基础类，提供统一的请求处理、错误处理、重试机制
 * @author Agent
 * @date 2026-03-25
 * @dependencies ../client, @/types/api
 */

import { request } from '../client'
import type { RequestResult, RequestOptions } from '@/types/api'

// ==================== 类型定义 ====================

/**
 * API服务配置
 */
export interface ApiServiceConfig {
  /** API基础路径 */
  basePath: string
  /** 默认超时时间 */
  timeout?: number
  /** 默认重试次数 */
  retries?: number
  /** 是否使用缓存 */
  useCache?: boolean
  /** 缓存TTL */
  cacheTTL?: number
}

// ==================== 基础API服务类 ====================

/**
 * API服务基础类
 *
 * @remarks
 * 所有设备API服务类应继承此类，提供统一的请求处理、错误处理、重试机制
 * 子类应实现具体的业务方法
 */
export abstract class BaseApiService {
  protected readonly basePath: string
  protected readonly timeout: number
  protected readonly retries: number
  protected readonly useCache: boolean
  protected readonly cacheTTL: number

  constructor(config: ApiServiceConfig) {
    this.basePath = config.basePath
    this.timeout = config.timeout ?? 30000
    this.retries = config.retries ?? 3
    this.useCache = config.useCache ?? false
    this.cacheTTL = config.cacheTTL ?? 30000
  }

  /**
   * 发送GET请求
   *
   * @param path - 请求路径（相对于basePath）
   * @param params - 查询参数
   * @param options - 额外请求选项
   * @returns 请求结果
   */
  protected async get<T>(
    path: string,
    params: Record<string, unknown> | null = null,
    options: Partial<RequestOptions> = {}
  ): Promise<RequestResult<T>> {
    return request<T>({
      method: 'GET',
      url: this.buildUrl(path),
      params,
      timeout: this.timeout,
      retries: this.retries,
      useCache: this.useCache,
      cacheTTL: this.cacheTTL,
      ...options,
    })
  }

  /**
   * 发送POST请求
   *
   * @param path - 请求路径（相对于basePath）
   * @param data - 请求体数据
   * @param options - 额外请求选项
   * @returns 请求结果
   */
  protected async post<T>(
    path: string,
    data: Record<string, unknown> | null = null,
    options: Partial<RequestOptions> = {}
  ): Promise<RequestResult<T>> {
    return request<T>({
      method: 'POST',
      url: this.buildUrl(path),
      data,
      timeout: this.timeout,
      retries: this.retries,
      ...options,
    })
  }

  /**
   * 发送PUT请求
   */
  protected async put<T>(
    path: string,
    data: Record<string, unknown> | null = null,
    options: Partial<RequestOptions> = {}
  ): Promise<RequestResult<T>> {
    return request<T>({
      method: 'PUT',
      url: this.buildUrl(path),
      data,
      timeout: this.timeout,
      retries: this.retries,
      ...options,
    })
  }

  /**
   * 发送DELETE请求
   */
  protected async del<T>(
    path: string,
    options: Partial<RequestOptions> = {}
  ): Promise<RequestResult<T>> {
    return request<T>({
      method: 'DELETE',
      url: this.buildUrl(path),
      timeout: this.timeout,
      retries: this.retries,
      ...options,
    })
  }

  /**
   * 构建完整URL
   */
  protected buildUrl(path: string): string {
    const normalizedBase = this.basePath.endsWith('/')
      ? this.basePath.slice(0, -1)
      : this.basePath
    const normalizedPath = path.startsWith('/') ? path : `/${path}`
    return `${normalizedBase}${normalizedPath}`
  }

  /**
   * 解包响应数据
   *
   * @param result - 请求结果
   * @returns 解包后的数据或null
   * @throws Error 当请求失败时抛出错误
   */
  protected unwrap<T>(result: RequestResult<T>): T | null {
    if (result.success) {
      return result.data ?? null
    }
    throw new ApiError(result.message || '请求失败', result.error)
  }

  /**
   * 检查请求是否成功
   */
  protected isSuccess<T>(result: RequestResult<T>): boolean {
    return result.success
  }
}

// ==================== 错误类定义 ====================

/**
 * API错误类
 */
export class ApiError extends Error {
  public readonly errorInfo?: {
    status?: number
    code?: string
    type?: string
  }

  constructor(message: string, errorInfo?: { status?: number; code?: string; type?: string }) {
    super(message)
    this.name = 'ApiError'
    this.errorInfo = errorInfo
  }
}

/**
 * 设备通信错误类
 */
export class DeviceCommunicationError extends ApiError {
  constructor(message: string, deviceId?: string) {
    super(message, { code: 'DEVICE_COMMUNICATION_ERROR' })
    this.name = 'DeviceCommunicationError'
  }
}

/**
 * 设备报警错误类
 */
export class DeviceAlarmError extends ApiError {
  public readonly alarmCode?: number

  constructor(message: string, alarmCode?: number) {
    super(message, { code: 'DEVICE_ALARM' })
    this.name = 'DeviceAlarmError'
    this.alarmCode = alarmCode
  }
}

/**
 * 参数校验错误类
 */
export class ValidationError extends ApiError {
  constructor(message: string) {
    super(message, { code: 'VALIDATION_ERROR' })
    this.name = 'ValidationError'
  }
}

export default BaseApiService
```

### 3.4 代码示例：电机API服务类

```typescript
/**
 * @file motor-api-service.ts
 * @path src/api/services/motor-api-service.ts
 * @description 步进电机API服务类，提供统一的电机控制接口
 * @author Agent
 * @date 2026-03-25
 * @dependencies ./base-api-service, @/types/device
 * @safety: 急停接口必须跳过请求队列，优先执行，超时重试3次
 */

import { BaseApiService, DeviceAlarmError, ValidationError } from './base-api-service'
import type { MotorStatus, MotorConfig } from '@/types/device'

// ==================== 类型定义 ====================

/**
 * 电机运动请求参数
 */
export interface MotorMoveRequest {
  /** 目标脉冲位置，范围0-50000 */
  targetPosition: number
  /** 运动速度，单位脉冲/秒 */
  speed: number
  /** 加减速时间，单位ms，默认100 */
  acceleration?: number
}

/**
 * 电机JOG请求参数
 */
export interface MotorJogRequest {
  /** JOG方向 */
  direction: '+' | '-'
  /** JOG速度 */
  speed?: number
}

/**
 * 软件限位配置
 */
export interface SoftLimitConfig {
  /** 正向限位(步数) */
  positiveLimitSteps: number
  /** 负向限位(步数) */
  negativeLimitSteps: number
  /** 是否已同步到驱动器 */
  synced: boolean
}

// ==================== 电机API服务类 ====================

/**
 * 步进电机API服务类
 *
 * @remarks
 * 所有接口统一使用unwrapResponse解包，内置3次超时重试机制
 * 急停接口优先执行，跳过请求队列，保障最高优先级
 */
export class MotorApiService extends BaseApiService {
  private readonly deviceId: string

  constructor(deviceId = 'default') {
    super({
      basePath: '/motor',
      timeout: 30000,
      retries: 3,
      useCache: false,
    })
    this.deviceId = deviceId
  }

  /**
   * 获取电机实时状态
   *
   * @returns 电机状态信息
   * @throws {ApiError} 接口请求失败
   */
  async getStatus(): Promise<MotorStatus | null> {
    const result = await this.get<MotorStatus>(`/${this.deviceId}/status`)
    return this.unwrap(result)
  }

  /**
   * 获取电机配置
   */
  async getConfig(): Promise<MotorConfig | null> {
    const result = await this.get<MotorConfig>(`/${this.deviceId}/config`)
    return this.unwrap(result)
  }

  /**
   * 执行电机绝对定位运动
   *
   * @param request - 电机运动请求参数
   * @returns 指令执行结果
   * @throws {ValidationError} 参数校验失败
   * @throws {DeviceAlarmError} 驱动器处于报警状态
   * @throws {ApiError} 接口请求失败
   *
   * @example
   * ```typescript
   * const motorApi = new MotorApiService();
   * const result = await motorApi.absoluteMove({
   *   targetPosition: 10000,
   *   speed: 500
   * });
   * ```
   */
  async absoluteMove(request: MotorMoveRequest): Promise<boolean> {
    // 前置参数校验
    this.validateMoveRequest(request)

    const result = await this.post<{ success: boolean }>('/move/abs', {
      motor_id: this.deviceId,
      target_position: request.targetPosition,
      speed: request.speed,
      acceleration: request.acceleration ?? 100,
    })

    if (result.success && result.data?.success) {
      return true
    }

    // 检查是否为报警状态
    if (result.message?.includes('alarm') || result.message?.includes('报警')) {
      throw new DeviceAlarmError('驱动器处于报警状态，请先复位报警')
    }

    return false
  }

  /**
   * 执行电机相对定位运动
   */
  async relativeMove(request: MotorMoveRequest): Promise<boolean> {
    this.validateMoveRequest(request)

    const result = await this.post<{ success: boolean }>('/move/rel', {
      motor_id: this.deviceId,
      target_position: request.targetPosition,
      speed: request.speed,
      acceleration: request.acceleration ?? 100,
    })

    return result.success && (result.data?.success ?? false)
  }

  /**
   * 启动JOG点动运动
   */
  async startJog(request: MotorJogRequest): Promise<boolean> {
    if (request.direction !== '+' && request.direction !== '-') {
      throw new ValidationError('JOG方向必须为 + 或 -')
    }

    const result = await this.post<{ success: boolean }>('/jog', {
      motor_id: this.deviceId,
      direction: request.direction,
      speed: request.speed ?? 500,
    })

    return result.success && (result.data?.success ?? false)
  }

  /**
   * 停止JOG点动运动
   */
  async stopJog(): Promise<boolean> {
    const result = await this.post<{ success: boolean }>('/jog/stop', {
      motor_id: this.deviceId,
    })

    return result.success && (result.data?.success ?? false)
  }

  /**
   * 停止电机
   */
  async stop(): Promise<boolean> {
    const result = await this.post<{ success: boolean }>(`/${this.deviceId}/stop`)

    return result.success && (result.data?.success ?? false)
  }

  /**
   * 执行电机紧急停止
   *
   * @returns 指令执行结果
   * @throws {ApiError} 接口请求失败
   *
   * @internal 急停指令跳过请求队列，优先执行
   * @safety 急停接口必须最高优先级执行
   */
  async emergencyStop(): Promise<boolean> {
    // 急停指令优先执行，跳过请求队列
    const result = await this.post<{ success: boolean }>(
      `/${this.deviceId}/emergency-stop`,
      null,
      {
        timeout: 5000,
        retries: 3,
      }
    )

    return result.success && (result.data?.success ?? false)
  }

  /**
   * 电机归零
   */
  async home(): Promise<boolean> {
    const result = await this.post<{ success: boolean }>(`/${this.deviceId}/home`)

    return result.success && (result.data?.success ?? false)
  }

  /**
   * 清除电机报警
   */
  async clearAlarm(): Promise<boolean> {
    const result = await this.post<{ success: boolean }>(`/${this.deviceId}/clear-errors`)

    return result.success && (result.data?.success ?? false)
  }

  /**
   * 获取软件限位配置
   */
  async getSoftLimit(): Promise<SoftLimitConfig | null> {
    const result = await this.get<SoftLimitConfig>('/driver_soft_limit')
    return this.unwrap(result)
  }

  /**
   * 设置软件限位配置
   */
  async setSoftLimit(config: Partial<SoftLimitConfig>): Promise<SoftLimitConfig | null> {
    if (config.positiveLimitSteps !== undefined && config.positiveLimitSteps < 0) {
      throw new ValidationError('正向限位必须大于等于0')
    }
    if (config.negativeLimitSteps !== undefined && config.negativeLimitSteps > 0) {
      throw new ValidationError('负向限位必须小于等于0')
    }

    const result = await this.post<SoftLimitConfig>('/driver_soft_limit', {
      positive_limit_steps: config.positiveLimitSteps,
      negative_limit_steps: config.negativeLimitSteps,
    })

    return this.unwrap(result)
  }

  /**
   * 校验运动请求参数
   *
   * @param request - 运动请求参数
   * @throws {ValidationError} 参数校验失败
   */
  private validateMoveRequest(request: MotorMoveRequest): void {
    if (request.targetPosition < 0 || request.targetPosition > 50000) {
      throw new ValidationError('目标位置必须在0-50000范围内')
    }
    if (request.speed < 100 || request.speed > 5000) {
      throw new ValidationError('运动速度必须在100-5000范围内')
    }
    if (
      request.acceleration !== undefined &&
      (request.acceleration < 10 || request.acceleration > 1000)
    ) {
      throw new ValidationError('加减速时间必须在10-1000范围内')
    }
  }
}

export default MotorApiService
```

### 3.5 API服务说明表

| 服务类 | 基础路径 | 主要方法 |
|--------|----------|----------|
| `MotorApiService` | `/motor` | getStatus, absoluteMove, startJog, emergencyStop, home |
| `ElectromagnetApiService` | `/electromagnet` | getStatus, setCurrent, startScan, calibrate |
| `TemperatureApiService` | `/temperature` | getStatus, setTemperature, setPID, startProgram |
| `PiezoApiService` | `/piezo` | getStatus, setVoltage, calibrate |
| `AmmeterApiService` | `/ammeter` | getStatus, startSampling, stopSampling, setRange |
| `DeviceApiService` | `/device` | getDevices, emergencyStopAll, getConnectionStatus |
| `UserApiService` | `/user` | login, logout, getCurrentUser, updateProfile |

---

## 4. 类型定义规范

### 4.1 设计原则

| 原则 | 说明 |
|------|------|
| **集中管理** | 所有类型定义集中在`types/`目录 |
| **语义化命名** | 接口使用`I`前缀，类型使用语义化名称 |
| **完整注释** | 所有属性必须有JSDoc注释 |
| **导出统一** | 通过`index.ts`统一导出 |

### 4.2 目录结构

```
types/
├── device.ts          # 设备类型定义
├── api.ts             # API类型定义
├── experiment.ts      # 实验类型定义
├── chart.ts           # 图表类型定义
├── forms.ts           # 表单类型定义
├── events.ts          # 事件类型定义
├── websocket.ts       # WebSocket类型定义
├── global.d.ts        # 全局类型声明
├── generated.ts       # 自动生成的类型
└── index.ts           # 统一导出
```

### 4.3 代码示例

```typescript
/**
 * @file device.ts
 * @path src/types/device.ts
 * @description 设备相关类型定义
 * @author Agent
 * @date 2024-03-16
 */

// ==================== 枚举定义 ====================

/** 设备状态枚举 */
export enum DeviceStatus {
  DISCONNECTED = 'disconnected',
  CONNECTING = 'connecting',
  READY = 'ready',
  RUNNING = 'running',
  ERROR = 'error',
  EMERGENCY_STOP = 'emergency_stop',
  MAINTENANCE = 'maintenance',
}

/** 设备连接状态类型 */
export type DeviceConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'error'

/** 设备类型枚举 */
export enum DeviceType {
  STEPPER = 'stepper',
  ELECTROMAGNET = 'electromagnet',
  TEMPERATURE = 'temperature',
  PIEZO = 'piezo',
  AMMETER = 'ammeter',
}

// ==================== 基础接口 ====================

/** 设备基础信息 */
export interface DeviceInfo {
  /** 设备唯一标识 */
  id: string
  /** 设备名称 */
  name: string
  /** 设备类型 */
  type: DeviceType
  /** 当前状态 */
  status: DeviceStatus
  /** 是否已连接 */
  connected: boolean
  /** 是否仿真模式 */
  simulation: boolean
  /** 连接时间 */
  connectedAt?: string
  /** 最后活动时间 */
  lastActivity?: string
  /** 错误信息 */
  errorMessage?: string
}

/** 设备连接配置 */
export interface DeviceConnectionConfig {
  /** 通信端口 */
  port: string
  /** 波特率 */
  baudRate?: number
  /** 从站 ID */
  slaveId?: number
  /** 超时时间(ms) */
  timeout?: number
  /** 是否启用仿真模式 */
  simulation?: boolean
}

// ==================== 步进电机相关类型 ====================

/** 步进电机状态 */
export interface StepperMotorStatus extends DeviceInfo {
  type: DeviceType.STEPPER
  /** 当前位置 (mm) */
  position: number
  /** 目标位置 (mm) */
  targetPosition: number
  /** 当前速度 (steps/s) */
  speed: number
  /** 是否正在移动 */
  isMoving: boolean
  /** 正向软限位 (mm) */
  positiveLimit: number
  /** 负向软限位 (mm) */
  negativeLimit: number
  /** 是否使能 */
  enabled: boolean
}

/** 电机状态（别名，兼容 MotorStatus） */
export interface MotorStatus {
  /** 设备 ID */
  deviceId: string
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
  /** 是否仿真模式 */
  simulation: boolean
}

/** 移动请求参数 */
export interface MoveRequest {
  /** 目标位置 (mm) */
  positionMm: number
  /** 移动速度 (mm/s) */
  velocityMmS?: number
}

/** JOG 请求参数 */
export interface JogRequest {
  /** 方向 (1: 正向, -1: 负向) */
  direction: 1 | -1
  /** 移动速度 (mm/s) */
  velocityMmS?: number
}

/** 限位配置 */
export interface PositionLimits {
  /** 正向限位 (mm) */
  positiveMm: number
  /** 负向限位 (mm) */
  negativeMm: number
  /** 是否启用 */
  enabled: boolean
}

/** 电机配置 */
export interface MotorConfig {
  /** 电机 ID */
  motorId: string
  /** 波特率 */
  baudRate: number
  /** 从站地址 */
  slaveId: number
  /** 数据类型 */
  dataType: number
  /** 正向限位 (mm) */
  positiveLimitMm: number
  /** 负向限位 (mm) */
  negativeLimitMm: number
  /** 正向限位 (steps) */
  positiveLimitSteps: number
  /** 负向限位 (steps) */
  negativeLimitSteps: number
}

// ==================== 联合类型 ====================

/** 设备状态联合类型 */
export type AnyDeviceStatus =
  | StepperMotorStatus
  | ElectromagnetStatus
  | TemperatureControllerStatus
  | PiezoControllerStatus
  | PicoammeterStatus
```

---

## 5. 相关文档

- [前端架构概述](./README.md)
- [Vue架构与组件规范](./vue-architecture.md)
- [整体架构设计](../overall-architecture.md)
- [后端架构](../backend-architecture.md)
- [API接口文档](../../07-api-reference/00-api-overview.md)

---

## 关联上下文

→ 关联：[前端架构概述-架构分层图](./README.md#架构分层图)
→ 关联：[Vue架构与组件规范-组件三级拆分](./vue-architecture.md#组件三级拆分规范)
→ 关联：[数据流设计-前端数据流](../data-flow/frontend-data-flow.md)
→ 关联：[后端架构-Service层职责](../backend-architecture.md#service层职责)

---

**文档修订历史**

| 版本 | 日期 | 作者 | 修订内容 |
|------|------|------|----------|
| v1.0.0 | 2026-03-15 | CAUC-SEP技术团队 | 初始版本 |
| v2.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 拆分文档结构，独立为状态管理与API封装文档 |
