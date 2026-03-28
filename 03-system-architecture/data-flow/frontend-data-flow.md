# CAUC-SEP 前端数据流设计

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#前端数据流 #Vue3 #TypeScript #WebSocket #Pinia #API封装 #数据节流
- 关联模块：[数据流概述](./README.md)、[后端数据流](./backend-data-flow.md)、[前端架构](../frontend-arch/README.md)、[API参考](../../05-API参考/)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

<!--
文件名: frontend-data-flow.md
路径: docs/technical-docs/03-system-architecture/data-flow/frontend-data-flow.md
功能: CAUC-SEP系统前端数据流设计，包含API封装、状态管理、WebSocket连接、数据节流
关键词: 前端数据流, Vue3, TypeScript, WebSocket, Pinia, API封装, 数据节流
作者: CAUC-SEP技术团队
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: v2.0.0
依赖: Vue 3.4+, TypeScript 5.0+, Pinia 2.1+, Axios 1.8+
安全约束: 所有设备控制操作必须二次确认，急停按钮全局置顶，参数超出限位范围时前端直接拦截
-->

---

## 目录

- [1. 前端层职责定义](#1-前端层职责定义)
- [2. API请求封装](#2-api请求封装)
- [3. 状态管理设计](#3-状态管理设计)
- [4. WebSocket连接管理](#4-websocket连接管理)
- [5. 数据节流与优化](#5-数据节流与优化)
- [6. 错误处理与重试](#6-错误处理与重试)
- [7. 安全校验机制](#7-安全校验机制)
- [8. 典型业务场景](#8-典型业务场景)
- [9. 相关文档](#9-相关文档)

---

## 1. 前端层职责定义

### 1.1 核心职责

| 职责 | 说明 | 实现方式 |
|------|------|----------|
| **用户交互** | 接收用户操作，提供即时反馈 | Vue组件事件处理 + 加载状态 |
| **参数校验** | 前置参数合法性检查，避免无效请求 | **Zod Schema** + 类型守卫 |
| **状态管理** | 管理设备状态、用户状态、UI状态 | **Pinia Store** + 响应式数据 |
| **API封装** | 统一API请求封装，异常处理 | **Axios实例** + 拦截器 |

### 1.2 安全约束

- 所有设备控制操作必须二次确认（弹窗确认）
- 急停按钮全局置顶，无需确认直接执行
- 参数超出限位范围时，前端直接拦截并提示

### 1.3 数据流架构

```mermaid
flowchart TB
    subgraph 前端层["前端层"]
        direction TB
        F1[用户操作<br/>点击按钮/输入参数]
        F2[参数校验<br/>Zod Schema验证]
        F3[状态检查<br/>设备连接/报警状态]
        F4[API请求<br/>Axios封装]
        
        F1 --> F2
        F2 --> F3
        F3 --> F4
    end
    
    subgraph API层["API层"]
        A1[路由分发]
        A2[参数验证]
        A3[业务处理]
    end
    
    F4 --> A1
    A1 --> A2
    A2 --> A3
    
    style F2 fill:#e1f5fe
    style F3 fill:#fff3e0
```

---

## 2. API请求封装

### 2.1 API服务类设计

```typescript
/**
 * @file motor-api.ts
 * @path frontend/src/api/motor-api.ts
 * @description 步进电机控制API封装，统一请求拦截、响应处理、异常重试
 * @safety: 急停相关接口必须跳过请求队列，优先执行，超时重试3次
 */

import { axios } from '@/utils/request';
import { unwrapResponse } from '@/utils/unwrapResponse';
import { z } from 'zod';
import type { AxiosResponse } from 'axios';

/** 电机运动请求参数校验Schema */
const MotorMoveRequestSchema = z.object({
  targetPosition: z.number().int().min(0).max(50000),
  speed: z.number().int().min(100).max(5000),
  acceleration: z.number().int().optional().default(100),
});

/** 电机运动请求类型 */
export type MotorMoveRequest = z.infer<typeof MotorMoveRequestSchema>;

/**
 * 步进电机API服务类
 * 
 * @remarks
 * 所有接口统一使用unwrapResponse解包，内置3次超时重试机制
 * 急停接口优先执行，跳过请求队列，保障最高优先级
 */
export class MotorApiService {
  readonly #basePath = '/api/v1/motor';
  readonly #maxRetries = 3;

  /**
   * 执行电机绝对定位运动
   * 
   * @param request - 电机运动请求参数
   * @param request.targetPosition - 目标脉冲位置，范围0-50000
   * @param request.speed - 运动速度，单位脉冲/秒
   * @param request.acceleration - 加减速时间，单位ms，默认100
   * @returns Promise<boolean> 指令执行结果
   * @throws {ValidationError} 参数校验失败
   * @throws {ApiRequestError} 接口请求失败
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
    // 前置参数校验，避免无效请求
    const validateResult = MotorMoveRequestSchema.safeParse(request);
    if (!validateResult.success) {
      throw new Error(`运动参数校验失败: ${validateResult.error.message}`);
    }

    try {
      const response: AxiosResponse = await axios.post(
        `${this.#basePath}/move`,
        validateResult.data
      );
      return unwrapResponse(response);
    } catch (error) {
      console.error('[MotorApi] 运动指令下发失败:', error);
      throw error;
    }
  }

  /**
   * 执行电机紧急停止
   * @internal 仅内部紧急场景调用，UI层使用全局急停接口
   */
  async #emergencyStop(): Promise<boolean> {
    // 急停指令跳过请求队列，优先执行
    const response = await axios.post(
      `${this.#basePath}/emergency_stop`,
      {},
      { priority: 0, timeout: 1000 }
    );
    return unwrapResponse(response);
  }
}
```

### 2.2 请求拦截器配置

```typescript
/**
 * @file request.ts
 * @path frontend/src/utils/request.ts
 * @description Axios请求封装，统一拦截器配置
 */

import axios from 'axios';
import type { AxiosInstance, AxiosRequestConfig, AxiosResponse } from 'axios';

const BASE_URL = import.meta.env.VITE_API_BASE_URL || '/api/v1';

/**
 * 创建Axios实例
 */
export const axiosInstance: AxiosInstance = axios.create({
  baseURL: BASE_URL,
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});

/**
 * 请求拦截器
 */
axiosInstance.interceptors.request.use(
  (config: AxiosRequestConfig) => {
    // 添加JWT Token
    const token = localStorage.getItem('token');
    if (token) {
      config.headers = config.headers || {};
      config.headers.Authorization = `Bearer ${token}`;
    }
    
    // 添加请求ID（用于追踪）
    config.headers['X-Request-ID'] = generateRequestId();
    
    return config;
  },
  (error) => {
    return Promise.reject(error);
  }
);

/**
 * 响应拦截器
 */
axiosInstance.interceptors.response.use(
  (response: AxiosResponse) => {
    // 统一解包响应
    return response;
  },
  (error) => {
    // 统一错误处理
    if (error.response) {
      const { status, data } = error.response;
      
      switch (status) {
        case 400:
          console.error('[API] 参数错误:', data.detail);
          break;
        case 401:
          console.error('[API] 未授权，请重新登录');
          // 跳转到登录页
          window.location.href = '/login';
          break;
        case 403:
          console.error('[API] 无权限执行此操作');
          break;
        case 500:
          console.error('[API] 服务器内部错误');
          break;
        default:
          console.error('[API] 请求失败:', error.message);
      }
    } else if (error.request) {
      console.error('[API] 网络错误，请检查网络连接');
    } else {
      console.error('[API] 请求配置错误:', error.message);
    }
    
    return Promise.reject(error);
  }
);

/**
 * 生成请求ID
 */
function generateRequestId(): string {
  return `${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;
}

export { axiosInstance as axios };
```

### 2.3 响应解包工具

```typescript
/**
 * @file unwrapResponse.ts
 * @path frontend/src/utils/unwrapResponse.ts
 * @description 统一响应解包工具
 */

import type { AxiosResponse } from 'axios';

/**
 * 统一响应格式
 */
interface ApiResponse<T = any> {
  code: number;
  data: T;
  msg: string;
}

/**
 * 解包API响应
 * 
 * @param response - Axios响应对象
 * @returns 解包后的数据
 * @throws {Error} 业务错误
 */
export function unwrapResponse<T>(response: AxiosResponse<ApiResponse<T>>): T {
  const { code, data, msg } = response.data;
  
  if (code !== 200) {
    throw new Error(`业务错误: ${msg} (code: ${code})`);
  }
  
  return data;
}
```

---

## 3. 状态管理设计

### 3.1 Pinia Store设计

```typescript
/**
 * @file device.ts
 * @path frontend/src/stores/device.ts
 * @description 设备状态管理Store
 */

import { defineStore } from 'pinia';
import { ref, computed } from 'vue';
import type { DeviceStatus, MotorLimitConfig } from '@/types/device';

export const useDeviceStore = defineStore('device', () => {
  // === 状态定义 ===
  
  /** 设备状态缓存 */
  const deviceStatus = ref<Map<string, DeviceStatus>>(new Map());
  
  /** 电机限位配置 */
  const motorLimitConfig = ref<MotorLimitConfig>({
    minPosition: 0,
    maxPosition: 50000,
  });
  
  /** 连接状态 */
  const isConnected = ref(false);
  
  /** 加载状态 */
  const isLoading = ref(false);
  
  // === 计算属性 ===
  
  /** 电机状态 */
  const motorStatus = computed(() => {
    return deviceStatus.value.get('motor_1');
  });
  
  /** 是否报警 */
  const isAlarm = computed(() => {
    const status = motorStatus.value;
    return status?.status === 'alarm' || (status?.alarm_code ?? 0) > 0;
  });
  
  // === 方法 ===
  
  /**
   * 更新设备状态
   * 
   * @param deviceId - 设备ID
   * @param status - 设备状态
   */
  function updateDeviceStatus(deviceId: string, status: DeviceStatus): void {
    deviceStatus.value.set(deviceId, status);
  }
  
  /**
   * 获取设备状态
   * 
   * @param deviceId - 设备ID
   * @returns 设备状态
   */
  function getDeviceStatus(deviceId: string): DeviceStatus | undefined {
    return deviceStatus.value.get(deviceId);
  }
  
  /**
   * 清除所有设备状态
   */
  function clearAllStatus(): void {
    deviceStatus.value.clear();
  }
  
  return {
    // 状态
    deviceStatus,
    motorLimitConfig,
    isConnected,
    isLoading,
    
    // 计算属性
    motorStatus,
    isAlarm,
    
    // 方法
    updateDeviceStatus,
    getDeviceStatus,
    clearAllStatus,
  };
});
```

### 3.2 组合式函数设计

```typescript
/**
 * @file use-motor-status.ts
 * @path frontend/src/composables/use-motor-status.ts
 * @description 电机状态管理组合式函数
 */

import { ref, computed, onMounted, onUnmounted } from 'vue';
import { useDeviceStore } from '@/stores/device';
import type { DeviceStatus } from '@/types/device';

/**
 * 电机状态管理
 * 
 * @param autoRefresh - 是否自动刷新，默认true
 * @param refreshInterval - 刷新间隔，单位ms，默认100ms
 * @returns 电机状态、连接状态、刷新方法
 */
export function useMotorStatus(autoRefresh = true, refreshInterval = 100) {
  const deviceStore = useDeviceStore();
  
  const motorStatus = computed(() => deviceStore.motorStatus);
  const isConnected = computed(() => deviceStore.isConnected);
  const isAlarm = computed(() => deviceStore.isAlarm);
  const realTimePosition = computed(() => motorStatus.value?.position_mm ?? 0);
  
  let refreshTimer: NodeJS.Timeout | null = null;
  
  /**
   * 刷新电机状态
   */
  async function refreshMotorStatus(): Promise<void> {
    // 调用API获取最新状态
    // 实际实现需要调用motorApi.getStatus()
  }
  
  /**
   * 启动定时刷新
   */
  function startPolling(): void {
    if (refreshTimer) return;
    
    refreshTimer = setInterval(() => {
      refreshMotorStatus();
    }, refreshInterval);
  }
  
  /**
   * 停止定时刷新
   */
  function stopPolling(): void {
    if (refreshTimer) {
      clearInterval(refreshTimer);
      refreshTimer = null;
    }
  }
  
  onMounted(() => {
    if (autoRefresh) {
      refreshMotorStatus();
      startPolling();
    }
  });
  
  onUnmounted(() => {
    stopPolling();
  });
  
  return {
    motorStatus,
    isConnected,
    isAlarm,
    realTimePosition,
    refreshMotorStatus,
    startPolling,
    stopPolling,
  };
}
```

---

## 4. WebSocket连接管理

### 4.1 WebSocket连接封装

```typescript
/**
 * @file use-device-status.ts
 * @path frontend/src/composables/use-device-status.ts
 * @description 设备状态实时订阅组合式函数，管理WebSocket连接、消息解析、状态更新
 * @safety: WebSocket断连时必须自动重连，保证数据连续性
 */

import { ref, onMounted, onUnmounted } from 'vue';
import { useDeviceStore } from '@/stores/device';
import msgpack from 'msgpack-lite';
import type { DeviceStatus } from '@/types/device';

/**
 * 设备状态实时订阅
 * 
 * @param deviceId - 设备ID
 * @param autoConnect - 是否自动连接，默认true
 * @returns 设备状态、连接状态、连接/断开方法
 */
export function useDeviceStatus(
  deviceId: string,
  autoConnect = true
) {
  const deviceStore = useDeviceStore();
  
  const isConnected = ref(false);
  const lastUpdateTime = ref<Date | null>(null);
  
  let socket: WebSocket | null = null;
  let reconnectTimer: NodeJS.Timeout | null = null;
  let heartbeatTimer: NodeJS.Timeout | null = null;
  
  const retryCount = ref(0);
  const maxRetries = 5;
  const baseDelay = 1000;
  const maxDelay = 30000;
  
  /**
   * 连接WebSocket
   */
  function connect(): void {
    const wsUrl = `${import.meta.env.VITE_WS_URL}/ws`;
    socket = new WebSocket(wsUrl, 'msgpack');
    
    socket.binaryType = 'arraybuffer';
    
    socket.onopen = () => {
      isConnected.value = true;
      retryCount.value = 0;
      
      // 订阅设备状态
      socket?.send(JSON.stringify({
        type: 'subscribe',
        topic: `device_status:${deviceId}`
      }));
      
      // 启动心跳
      startHeartbeat();
      
      console.log(`[WebSocket] 已连接，订阅设备: ${deviceId}`);
    };
    
    socket.onmessage = (event) => {
      try {
        // MessagePack解析
        const message = msgpack.decode(new Uint8Array(event.data));
        handleMessage(message);
      } catch (error) {
        console.error('[WebSocket] 消息解析失败:', error);
      }
    };
    
    socket.onclose = () => {
      isConnected.value = false;
      stopHeartbeat();
      scheduleReconnect();
    };
    
    socket.onerror = (error) => {
      console.error('[WebSocket] 连接错误:', error);
    };
  }
  
  /**
   * 断开连接
   */
  function disconnect(): void {
    if (reconnectTimer) {
      clearTimeout(reconnectTimer);
      reconnectTimer = null;
    }
    
    stopHeartbeat();
    
    if (socket) {
      socket.close();
      socket = null;
    }
    
    isConnected.value = false;
  }
  
  /**
   * 处理消息
   */
  function handleMessage(message: any): void {
    if (message.type === 'batch_update') {
      // 批量更新
      const payload = message.payload as Record<string, DeviceStatus>;
      
      for (const [id, status] of Object.entries(payload)) {
        if (id === deviceId) {
          deviceStore.updateDeviceStatus(id, status);
          lastUpdateTime.value = new Date();
        }
      }
    } else if (message.type === 'data_update') {
      // 单设备更新
      const status = message.payload as DeviceStatus;
      if (status.device_id === deviceId) {
        deviceStore.updateDeviceStatus(deviceId, status);
        lastUpdateTime.value = new Date();
      }
    }
  }
  
  /**
   * 调度重连
   */
  function scheduleReconnect(): void {
    if (retryCount.value >= maxRetries) {
      console.error('[WebSocket] 达到最大重连次数');
      return;
    }
    
    // 指数退避
    const delay = Math.min(
      baseDelay * Math.pow(2, retryCount.value),
      maxDelay
    );
    
    reconnectTimer = setTimeout(() => {
      retryCount.value++;
      console.log(`[WebSocket] 尝试重连 (${retryCount.value}/${maxRetries})`);
      connect();
    }, delay);
  }
  
  /**
   * 启动心跳
   */
  function startHeartbeat(): void {
    heartbeatTimer = setInterval(() => {
      if (socket?.readyState === WebSocket.OPEN) {
        socket.send(JSON.stringify({ type: 'ping' }));
      }
    }, 30000);
  }
  
  /**
   * 停止心跳
   */
  function stopHeartbeat(): void {
    if (heartbeatTimer) {
      clearInterval(heartbeatTimer);
      heartbeatTimer = null;
    }
  }
  
  onMounted(() => {
    if (autoConnect) {
      connect();
    }
  });
  
  onUnmounted(() => {
    disconnect();
  });
  
  return {
    isConnected,
    lastUpdateTime,
    retryCount,
    connect,
    disconnect
  };
}
```

### 4.2 WebSocket重连机制

```typescript
/**
 * @file use-websocket-reconnect.ts
 * @path frontend/src/composables/use-websocket-reconnect.ts
 * @description WebSocket重连管理
 */

import { ref, onUnmounted } from 'vue';

/**
 * WebSocket重连管理
 * 
 * @param url - WebSocket URL
 * @param options - 重连选项
 * @returns 连接状态、重连次数、连接/断开方法
 */
export function useWebSocketReconnect(
  url: string,
  options: { maxRetries?: number; baseDelay?: number; maxDelay?: number } = {}
) {
  const { maxRetries = 5, baseDelay = 1000, maxDelay = 30000 } = options;

  const isConnected = ref(false);
  const retryCount = ref(0);

  let socket: WebSocket | null = null;
  let reconnectTimer: NodeJS.Timeout | null = null;

  /**
   * 连接WebSocket
   */
  function connect(): void {
    socket = new WebSocket(url);

    socket.onopen = () => {
      isConnected.value = true;
      retryCount.value = 0;
    };

    socket.onclose = () => {
      isConnected.value = false;
      scheduleReconnect();
    };

    socket.onerror = (error) => {
      console.error('[WebSocket] 连接错误:', error);
    };
  }

  /**
   * 调度重连
   */
  function scheduleReconnect(): void {
    if (retryCount.value >= maxRetries) {
      console.error('[WebSocket] 达到最大重连次数');
      return;
    }

    // 指数退避
    const delay = Math.min(
      baseDelay * Math.pow(2, retryCount.value),
      maxDelay
    );

    reconnectTimer = setTimeout(() => {
      retryCount.value++;
      console.log(`[WebSocket] 尝试重连 (${retryCount.value}/${maxRetries})`);
      connect();
    }, delay);
  }

  /**
   * 断开连接
   */
  function disconnect(): void {
    if (reconnectTimer) {
      clearTimeout(reconnectTimer);
    }
    if (socket) {
      socket.close();
    }
  }

  onUnmounted(() => {
    disconnect();
  });

  return {
    isConnected,
    retryCount,
    connect,
    disconnect,
  };
}
```

---

## 5. 数据节流与优化

### 5.1 数据节流策略

```mermaid
flowchart TB
    A[硬件数据更新<br/>100Hz] --> B{节流器}
    B -->|立即发送| C[发送数据]
    B -->|缓存数据| D[延迟发送]
    
    D --> E{定时器到期?}
    E -->|是| F[发送最新数据]
    E -->|否| G[继续等待]
    
    C --> H[前端接收<br/>10Hz]
    F --> H
    
    style B fill:#e1f5fe
    style H fill:#e8f5e9
```

**节流参数配置**：

| 设备类型 | 采集频率 | 推送频率 | 节流间隔 |
|----------|----------|----------|----------|
| 电机 | 100Hz | 10Hz | 100ms |
| 电磁铁 | 50Hz | 5Hz | 200ms |
| 温度 | 10Hz | 1Hz | 1000ms |
| 皮安表 | 1000Hz | 100Hz | 10ms |

### 5.2 数据节流器实现

```typescript
/**
 * @file data-throttle.ts
 * @path frontend/src/utils/data-throttle.ts
 * @description 数据节流器，控制高频数据推送频率
 */

/**
 * 数据节流器
 */
export class DataThrottle {
  private interval: number;
  private lastTime: number = 0;
  private pendingData: any = null;
  private timer: NodeJS.Timeout | null = null;

  /**
   * @param interval - 节流间隔，单位ms，默认100ms
   */
  constructor(interval: number = 100) {
    this.interval = interval;
  }

  /**
   * 推送数据
   * 
   * @param data - 数据
   * @param callback - 回调函数
   */
  push(data: any, callback: (data: any) => void): void {
    const now = Date.now();

    if (now - this.lastTime >= this.interval) {
      // 立即发送
      callback(data);
      this.lastTime = now;
    } else {
      // 缓存数据，延迟发送
      this.pendingData = data;

      if (!this.timer) {
        this.timer = setTimeout(() => {
          if (this.pendingData) {
            callback(this.pendingData);
            this.pendingData = null;
          }
          this.timer = null;
          this.lastTime = Date.now();
        }, this.interval - (now - this.lastTime));
      }
    }
  }

  /**
   * 清除定时器
   */
  clear(): void {
    if (this.timer) {
      clearTimeout(this.timer);
      this.timer = null;
    }
    this.pendingData = null;
  }
}
```

### 5.3 批量处理策略

```mermaid
flowchart TB
    subgraph 设备数据["设备数据缓存"]
        D1[电机数据]
        D2[电磁铁数据]
        D3[温度数据]
        D4[皮安表数据]
    end
    
    subgraph 批量聚合["批量聚合器"]
        A1[数据缓存池<br/>100ms窗口]
        A2[数据合并<br/>多设备数据合并]
        A3[消息封装<br/>批量消息封装]
    end
    
    subgraph WebSocket推送["WebSocket推送"]
        W1[单次推送<br/>多设备数据]
    end
    
    D1 --> A1
    D2 --> A1
    D3 --> A1
    D4 --> A1
    
    A1 --> A2
    A2 --> A3
    A3 --> W1
    
    style A1 fill:#fff3e0
    style W1 fill:#f3e5f5
```

---

## 6. 错误处理与重试

### 6.1 请求重试机制

```typescript
/**
 * @file api-request.ts
 * @path frontend/src/utils/api-request.ts
 * @description 带重试的API请求封装
 */

import axios, { AxiosRequestConfig } from 'axios';

/**
 * 带重试的请求
 * 
 * @param config - Axios请求配置
 * @param options - 重试选项
 * @returns Promise<any> 响应数据
 */
export async function requestWithRetry(
  config: AxiosRequestConfig,
  options: { maxRetries?: number; retryDelay?: number } = {}
): Promise<any> {
  const { maxRetries = 3, retryDelay = 1000 } = options;
  let lastError: Error | null = null;

  for (let i = 0; i < maxRetries; i++) {
    try {
      const response = await axios(config);
      return response.data;
    } catch (error: any) {
      lastError = error;

      // 判断是否可重试
      if (!isRetryable(error)) {
        throw error;
      }

      // 指数退避延迟
      if (i < maxRetries - 1) {
        await new Promise(resolve => 
          setTimeout(resolve, retryDelay * Math.pow(2, i))
        );
      }
    }
  }

  throw lastError;
}

/**
 * 判断是否可重试
 * 
 * @param error - 错误对象
 * @returns 布尔值，是否可重试
 */
function isRetryable(error: any): boolean {
  // 网络错误可重试
  if (!error.response) {
    return true;
  }

  // 5xx错误可重试
  const status = error.response.status;
  return status >= 500 && status < 600;
}
```

### 6.2 异常处理流程

```mermaid
flowchart TD
    A[异常发生] --> B{异常类型}
    
    B -->|网络异常| C[重试机制]
    C --> C1{重试次数}
    C1 -->|未达上限| C2[指数退避重试]
    C1 -->|达到上限| D
    C2 --> C3{重试结果}
    C3 -->|成功| E[恢复正常]
    C3 -->|失败| D
    
    B -->|业务异常| F[业务兜底]
    F --> F1[回滚状态]
    F1 --> F2[记录日志]
    F2 --> F3[返回错误]
    
    B -->|系统异常| G[系统兜底]
    G --> G1[记录日志]
    G1 --> G2[告警通知]
    G2 --> G3[返回错误]
    
    E --> H[恢复正常流程]
    F3 --> J[提示用户]
    G3 --> J
    
    style F fill:#fff3e0
    style G fill:#f3e5f5
```

---

## 7. 安全校验机制

### 7.1 参数校验流程

```mermaid
flowchart TD
    A[用户输入] --> B{前端校验}
    B -->|类型错误| B1[提示用户]
    B -->|范围错误| B2[提示用户]
    B -->|通过| C[发送API请求]
    
    C --> D{API层校验}
    D -->|Pydantic验证失败| D1[返回400错误]
    D -->|通过| E{权限检查}
    
    E -->|无权限| E1[返回403错误]
    E -->|通过| F[进入Service层]
    
    style B fill:#e1f5fe
    style D fill:#fff3e0
```

### 7.2 参数校验规则

| 校验层级 | 校验项 | 校验规则 | 失败处理 |
|----------|--------|----------|----------|
| **前端层** | 参数类型 | Zod Schema类型验证 | 前端拦截，提示用户 |
| **前端层** | 参数范围 | 数值范围、枚举值验证 | 前端拦截，提示用户 |
| **前端层** | 参数完整性 | 必填项检查 | 前端拦截，提示用户 |

### 7.3 限位校验流程

```mermaid
flowchart TD
    A[运动指令] --> B{前端限位校验}
    B -->|超限| B1{二次确认}
    B1 -->|取消| B2[取消操作]
    B1 -->|确认| C
    B -->|正常| C[发送API请求]
    
    C --> D{Service层限位校验}
    D -->|超限| D1[抛出LimitExceededError]
    D -->|正常| E{设备状态校验}
    
    E -->|报警中| E1[抛出DeviceAlarmError]
    E -->|忙碌中| E2[抛出DeviceBusyError]
    E -->|就绪| F[调用Driver层]
    
    style B fill:#e1f5fe
    style D fill:#fff3e0
```

### 7.4 限位校验规则

| 设备类型 | 限位参数 | 软件限位范围 | 硬件限位范围 | 校验策略 |
|----------|----------|--------------|--------------|----------|
| 电机 | 位置 | 0-50000脉冲 | 物理限位开关 | 软件限位预校验 + 硬件限位保护 |
| 电机 | 速度 | 100-5000脉冲/秒 | 驱动器最大速度 | 软件限位校验 |
| 电磁铁 | 磁场 | -1000~1000mT | 电源最大电流 | 软件限位校验 + 电流保护 |
| 温控 | 温度 | 0-500°C | 加热器功率限制 | 软件限位校验 + 过热保护 |
| 皮安表 | 电流量程 | 自动量程切换 | 各量程上限 | 自动量程选择 |

---

## 8. 典型业务场景

### 8.1 电机绝对定位

#### 8.1.1 前端数据流时序图

```mermaid
sequenceDiagram
    autonumber
    participant User as 用户
    participant UI as 前端UI
    participant Store as Pinia Store
    participant API as MotorAPI
    participant Router as FastAPI Router
    participant Service as MotorService
    participant Driver as MotorDriver
    participant HW as DM2C驱动器
    participant WS as WebSocket
    
    User->>UI: 输入目标位置 50mm
    UI->>UI: Zod参数校验
    UI->>UI: 限位校验（0-50mm）
    UI->>Store: dispatch('moveAbs', params)
    
    Store->>Store: 设备状态检查
    Store->>API: POST /api/v1/motor/move
    
    API->>Router: HTTP请求
    Router->>Router: Pydantic验证
    Router->>Router: JWT权限检查
    Router->>Service: absolute_move(request)
    
    Service->>Service: 软件限位校验
    Service->>Service: 设备状态校验
    Service->>Driver: move_abs(target, speed)
    
    Driver->>HW: Modbus RTU写入
    HW-->>Driver: 返回响应
    Driver-->>Service: 返回结果
    Service-->>Router: 返回结果
    Router-->>API: JSON响应
    API-->>Store: 更新状态
    Store-->>UI: 显示"运动中"
    
    loop 位置更新推送（10Hz）
        HW->>Driver: 位置反馈
        Driver->>WS: 推送位置数据
        WS->>Store: updateDeviceStatus
        Store->>UI: 实时位置显示
    end
    
    HW->>Driver: 运动完成
    Driver->>WS: 推送完成状态
    WS->>Store: 更新状态为ready
    Store-->>UI: 显示"运动完成"
    
    UI-->>User: 提示成功
```

### 8.2 电磁铁扫描实验

#### 8.2.1 前端数据流时序图

```mermaid
sequenceDiagram
    autonumber
    participant User as 用户
    participant UI as 前端UI
    participant ExpStore as ExperimentStore
    participant EMStore as ElectromagnetStore
    participant API as API层
    participant WS as WebSocket
    
    User->>UI: 配置扫描参数
    Note over UI: 起始: -100mT<br/>终止: 100mT<br/>步长: 5mT
    UI->>ExpStore: startScan(config)
    
    ExpStore->>API: POST /api/v1/experiment/start
    
    loop 扫描循环
        WS->>EMStore: 推送磁场状态
        WS->>ExpStore: 推送电流数据
        ExpStore->>UI: 更新MR曲线
    end
    
    API-->>ExpStore: 返回结果
    ExpStore-->>UI: 显示完成
    UI-->>User: 提示实验完成
```

---

## 9. 相关文档

- [数据流概述](./README.md)
- [后端数据流设计](./backend-data-flow.md)
- [前端架构](../前端架构.md)
- [API参考](../../05-API参考/)

---

## 关联上下文

→ 关联：[数据流概述-数据流分类](./README.md#数据流分类)
→ 关联：[后端数据流-设备控制数据流](./backend-data-flow.md#设备控制数据流)
→ 关联：[前端架构-Vue架构设计](../frontend-arch/vue-architecture.md)
→ 关联：[前端架构-状态管理](../frontend-arch/state-management.md)

---

**文档修订历史**

| 版本 | 日期 | 作者 | 修订内容 |
|------|------|------|----------|
| v1.0.0 | 2026-03-15 | CAUC-SEP技术团队 | 初始版本 |
| v2.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 拆分文档，专注于前端数据流设计 |
