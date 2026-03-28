# WebSocket 消息格式与通信协议

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#通信协议 #WebSocket #消息格式 #序列化协议 #JSON #MessagePack #前端示例
- 关联模块：[WebSocket协议概述](./README.md)、[连接管理](./connection-management.md)、[实时数据同步](./real-time-sync.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发


**文件名**: message-protocol.md  
**路径**: docs/technical-docs/06-communication-protocol/websocket/message-protocol.md  
**功能**: WebSocket消息格式定义、序列化协议、前端使用示例  
**关键词**: 消息格式, 序列化, JSON, MessagePack, 前端示例  
**作者**: Agent  
**创建日期**: 2026-03-28  
**最后更新**: 2026-03-28  
**版本**: v2.0  

---

## 目录

- [1. 消息格式统一规范](#1-消息格式统一规范)
- [2. 前端WebSocket使用完整示例](#2-前端websocket使用完整示例)

---

## 1. 消息格式统一规范

[返回目录](#目录)

### 1.1 消息类型定义

#### 1.1.1 消息类型枚举

```typescript
/**
 * WebSocket消息类型枚举
 */
export enum MessageType {
  // 设备状态类
  /** 设备状态推送 */
  DEVICE_STATUS = 'device_status',
  
  /** 设备参数更新 */
  DEVICE_PARAM = 'device_param',
  
  // 波形数据类
  /** 波形数据推送 */
  WAVEFORM_DATA = 'waveform_data',
  
  // 报警事件类
  /** 报警事件推送 */
  ALARM_EVENT = 'alarm_event',
  
  /** 报警恢复通知 */
  ALARM_RECOVERED = 'alarm_recovered',
  
  // 实验进度类
  /** 实验进度推送 */
  EXPERIMENT_PROGRESS = 'experiment_progress',
  
  /** 实验步骤更新 */
  EXPERIMENT_STEP = 'experiment_step',
  
  // 系统日志类
  /** 操作日志推送 */
  OPERATION_LOG = 'operation_log',
  
  /** 错误日志推送 */
  ERROR_LOG = 'error_log',
  
  // 心跳类
  /** 心跳请求 */
  PING = 'ping',
  
  /** 心跳响应 */
  PONG = 'pong',
  
  // 订阅管理类
  /** 订阅请求 */
  SUBSCRIBE = 'subscribe',
  
  /** 取消订阅请求 */
  UNSUBSCRIBE = 'unsubscribe',
  
  /** 批量订阅请求 */
  BATCH_SUBSCRIBE = 'batch_subscribe',
  
  /** 订阅确认 */
  SUBSCRIPTION_CONFIRMED = 'subscription_confirmed',
  
  /** 取消订阅确认 */
  UNSUBSCRIPTION_CONFIRMED = 'unsubscription_confirmed',
  
  // 消息确认类
  /** 消息确认 */
  MSG_ACK = 'msg_ack',
  
  // 流量控制类
  /** 反压警告 */
  BACKPRESSURE_WARNING = 'backpressure_warning',
  
  /** 流量控制 */
  FLOW_CONTROL = 'flow_control',
}
```

#### 1.1.2 消息类型分类

| 分类 | 消息类型 | 方向 | 说明 |
|------|----------|------|------|
| 设备状态 | `device_status` | 服务端→客户端 | 设备状态实时推送 |
| 设备状态 | `device_param` | 服务端→客户端 | 设备参数更新推送 |
| 波形数据 | `waveform_data` | 服务端→客户端 | 实时波形数据推送 |
| 报警事件 | `alarm_event` | 服务端→客户端 | 报警事件推送 |
| 报警事件 | `alarm_recovered` | 服务端→客户端 | 报警恢复通知 |
| 实验进度 | `experiment_progress` | 服务端→客户端 | 实验进度推送 |
| 实验进度 | `experiment_step` | 服务端→客户端 | 实验步骤更新 |
| 系统日志 | `operation_log` | 服务端→客户端 | 操作日志推送 |
| 系统日志 | `error_log` | 服务端→客户端 | 错误日志推送 |
| 心跳检测 | `ping` | 双向 | 心跳请求 |
| 心跳检测 | `pong` | 双向 | 心跳响应 |
| 订阅管理 | `subscribe` | 客户端→服务端 | 订阅主题请求 |
| 订阅管理 | `unsubscribe` | 客户端→服务端 | 取消订阅请求 |
| 订阅管理 | `batch_subscribe` | 客户端→服务端 | 批量订阅请求 |
| 订阅管理 | `subscription_confirmed` | 服务端→客户端 | 订阅确认 |
| 订阅管理 | `unsubscription_confirmed` | 服务端→客户端 | 取消订阅确认 |
| 消息确认 | `msg_ack` | 客户端→服务端 | 消息确认响应 |
| 流量控制 | `backpressure_warning` | 服务端→客户端 | 反压警告 |
| 流量控制 | `flow_control` | 服务端→客户端 | 流量控制通知 |

### 1.2 消息结构规范

#### 1.2.1 基础消息结构

```typescript
/**
 * WebSocket基础消息接口
 */
export interface IWebSocketMessage {
  /** 消息类型 */
  type: MessageType;
  
  /** 消息主题 */
  topic: string;
  
  /** 时间戳（ISO 8601格式） */
  timestamp: string;
  
  /** 消息ID（可选，用于消息确认） */
  message_id?: string;
  
  /** 消息数据 */
  data?: any;
}
```

#### 1.2.2 设备状态消息

```typescript
/**
 * 设备状态消息接口
 */
export interface IDeviceStatusMessage extends IWebSocketMessage {
  type: MessageType.DEVICE_STATUS;
  topic: string;
  timestamp: string;
  message_id?: string;
  
  data: {
    /** 设备ID */
    device_id: string;
    
    /** 设备类型 */
    device_type: DeviceType;
    
    /** 设备状态 */
    status: DeviceStatus;
    
    /** 是否连接 */
    connected: boolean;
    
    /** 是否仿真模式 */
    simulation: boolean;
    
    /** 设备参数（根据设备类型不同） */
    parameters?: Record<string, any>;
    
    /** 报警代码 */
    alarm_code?: number;
    
    /** 报警信息 */
    alarm_message?: string;
  };
}

/**
 * 设备状态消息示例
 */
const deviceStatusMessage: IDeviceStatusMessage = {
  type: MessageType.DEVICE_STATUS,
  topic: 'device.status.motor',
  timestamp: '2026-03-28T10:30:00.000Z',
  message_id: 'msg_001',
  data: {
    device_id: 'motor_01',
    device_type: 'stepper',
    status: 'ready',
    connected: true,
    simulation: false,
    parameters: {
      position: 10000,
      speed: 500,
      acceleration: 100,
    },
    alarm_code: 0,
    alarm_message: '',
  },
};
```

#### 1.2.3 波形数据消息

```typescript
/**
 * 波形数据点接口
 */
export interface IWaveformDataPoint {
  /** 通道号 */
  channel: number;
  
  /** 数据值 */
  value: number;
  
  /** 时间戳 */
  timestamp: number;
}

/**
 * 波形数据消息接口
 */
export interface IWaveformMessage extends IWebSocketMessage {
  type: MessageType.WAVEFORM_DATA;
  topic: string;
  timestamp: string;
  message_id?: string;
  
  data: {
    /** 设备ID */
    device_id: string;
    
    /** 设备类型 */
    device_type: DeviceType;
    
    /** 采样率 */
    sample_rate: number;
    
    /** 数据点列表 */
    data_points: IWaveformDataPoint[];
  };
}

/**
 * 波形数据消息示例
 */
const waveformMessage: IWaveformMessage = {
  type: MessageType.WAVEFORM_DATA,
  topic: 'waveform.ammeter.channel0',
  timestamp: '2026-03-28T10:30:00.000Z',
  message_id: 'msg_002',
  data: {
    device_id: 'ammeter_01',
    device_type: 'ammeter',
    sample_rate: 100.0,
    data_points: [
      {
        channel: 0,
        value: 1.5e-9,
        timestamp: 1711621800.0,
      },
      {
        channel: 0,
        value: 1.6e-9,
        timestamp: 1711621800.01,
      },
    ],
  },
};
```

#### 1.2.4 报警事件消息

```typescript
/**
 * 报警级别枚举
 */
export enum AlarmLevel {
  /** 信息 */
  INFO = 'info',
  
  /** 警告 */
  WARNING = 'warning',
  
  /** 错误 */
  ERROR = 'error',
  
  /** 致命 */
  CRITICAL = 'critical',
}

/**
 * 报警事件消息接口
 */
export interface IAlarmEventMessage extends IWebSocketMessage {
  type: MessageType.ALARM_EVENT;
  topic: string;
  timestamp: string;
  message_id?: string;
  
  data: {
    /** 设备ID */
    device_id: string;
    
    /** 设备类型 */
    device_type: DeviceType;
    
    /** 报警级别 */
    alarm_level: AlarmLevel;
    
    /** 报警代码 */
    alarm_code: string;
    
    /** 报警信息 */
    alarm_message: string;
    
    /** 报警时间 */
    alarm_time: string;
    
    /** 是否可恢复 */
    recoverable: boolean;
    
    /** 建议操作 */
    suggested_action?: string;
  };
}

/**
 * 报警事件消息示例
 */
const alarmEventMessage: IAlarmEventMessage = {
  type: MessageType.ALARM_EVENT,
  topic: 'alarm.device.motor',
  timestamp: '2026-03-28T10:30:00.000Z',
  message_id: 'msg_003',
  data: {
    device_id: 'motor_01',
    device_type: 'stepper',
    alarm_level: AlarmLevel.WARNING,
    alarm_code: 'OVER_CURRENT',
    alarm_message: '电机电流超过安全阈值',
    alarm_time: '2026-03-28T10:30:00.000Z',
    recoverable: true,
    suggested_action: '请检查电机负载是否过大，或降低运动速度',
  },
};
```

#### 1.2.5 实验进度消息

```typescript
/**
 * 实验状态枚举
 */
export enum ExperimentStatus {
  /** 待运行 */
  PENDING = 'pending',
  
  /** 运行中 */
  RUNNING = 'running',
  
  /** 已暂停 */
  PAUSED = 'paused',
  
  /** 已完成 */
  COMPLETED = 'completed',
  
  /** 已取消 */
  CANCELLED = 'cancelled',
  
  /** 失败 */
  FAILED = 'failed',
}

/**
 * 实验进度消息接口
 */
export interface IExperimentProgressMessage extends IWebSocketMessage {
  type: MessageType.EXPERIMENT_PROGRESS;
  topic: string;
  timestamp: string;
  message_id?: string;
  
  data: {
    /** 实验ID */
    experiment_id: number;
    
    /** 实验名称 */
    experiment_name: string;
    
    /** 进度百分比（0-1） */
    progress: number;
    
    /** 当前步骤 */
    current_step: number;
    
    /** 总步骤数 */
    total_steps: number;
    
    /** 已用时间（秒） */
    elapsed_time: number;
    
    /** 预计剩余时间（秒） */
    estimated_remaining: number;
    
    /** 实验状态 */
    status: ExperimentStatus;
    
    /** 当前步骤描述 */
    current_step_description?: string;
  };
}

/**
 * 实验进度消息示例
 */
const experimentProgressMessage: IExperimentProgressMessage = {
  type: MessageType.EXPERIMENT_PROGRESS,
  topic: 'experiment.progress',
  timestamp: '2026-03-28T10:30:00.000Z',
  message_id: 'msg_004',
  data: {
    experiment_id: 1,
    experiment_name: '磁场扫描实验',
    progress: 0.5,
    current_step: 5,
    total_steps: 10,
    elapsed_time: 300.0,
    estimated_remaining: 300.0,
    status: ExperimentStatus.RUNNING,
    current_step_description: '正在设置磁场强度为500 Oe',
  },
};
```

### 1.3 消息序列化协议

#### 1.3.1 JSON协议

**默认协议，兼容性好**

**优点**:
- 兼容性好，所有浏览器支持
- 易于调试，可读性强
- 无需额外依赖

**缺点**:
- 数据体积较大
- 序列化/反序列化速度较慢

**使用场景**:
- 低频数据传输（< 10Hz）
- 调试阶段
- 数据量较小的场景

**示例**:
```json
{
  "type": "device_status",
  "topic": "device.status.motor",
  "timestamp": "2026-03-28T10:30:00.000Z",
  "message_id": "msg_001",
  "data": {
    "device_id": "motor_01",
    "device_type": "stepper",
    "status": "ready",
    "connected": true,
    "simulation": false,
    "parameters": {
      "position": 10000,
      "speed": 500
    }
  }
}
```

#### 1.3.2 MessagePack协议

**高性能二进制协议，适合高频数据传输**

**优点**:
- 数据体积减少30-50%
- 序列化/反序列化速度提升2-5倍
- 适合高频数据传输场景

**缺点**:
- 需要额外依赖
- 不可读，调试困难

**使用场景**:
- 高频数据传输（> 10Hz）
- 波形数据传输
- 数据量较大的场景

**连接方式**:
```
ws://localhost:8000/ws?protocol=msgpack
```

**JavaScript序列化示例**:
```typescript
import * as msgpack from '@msgpack/msgpack';

/**
 * 序列化消息
 * 
 * @param message - 消息对象
 * @returns Uint8Array 序列化后的二进制数据
 */
function encodeMessage(message: IWebSocketMessage): Uint8Array {
  return msgpack.encode(message);
}

/**
 * 反序列化消息
 * 
 * @param data - 二进制数据
 * @returns IWebSocketMessage 消息对象
 */
function decodeMessage(data: Uint8Array): IWebSocketMessage {
  return msgpack.decode(data) as IWebSocketMessage;
}
```

**Python序列化示例**:
```python
import msgpack

def encode_message(message: dict) -> bytes:
    """
    序列化消息
    
    Args:
        message: 消息字典
    
    Returns:
        bytes: 序列化后的二进制数据
    """
    return msgpack.packb(message, use_bin_type=True)

def decode_message(data: bytes) -> dict:
    """
    反序列化消息
    
    Args:
        data: 二进制数据
    
    Returns:
        dict: 消息字典
    """
    return msgpack.unpackb(data, raw=False)
```

### 1.4 消息校验机制

#### 1.4.1 消息校验规则

**强制要求**:
1. 所有消息必须包含`type`字段
2. 所有消息必须包含`timestamp`字段
3. `timestamp`必须为ISO 8601格式
4. `type`必须为有效的消息类型枚举值
5. 数据消息必须包含`topic`字段

#### 1.4.2 消息校验实现

```typescript
import { z } from 'zod';

/**
 * WebSocket消息校验Schema
 */
const WebSocketMessageSchema = z.object({
  type: z.nativeEnum(MessageType),
  topic: z.string().optional(),
  timestamp: z.string().datetime(),
  message_id: z.string().optional(),
  data: z.any().optional(),
});

/**
 * 校验消息格式
 * 
 * @param message - 消息对象
 * @returns boolean 是否有效
 * @throws ValidationError 校验失败时抛出异常
 */
function validateMessage(message: unknown): message is IWebSocketMessage {
  const result = WebSocketMessageSchema.safeParse(message);
  
  if (!result.success) {
    console.error('[WebSocket] 消息校验失败:', result.error);
    throw new Error(`消息格式无效: ${result.error.message}`);
  }
  
  return true;
}

/**
 * 校验设备状态消息
 */
const DeviceStatusDataSchema = z.object({
  device_id: z.string(),
  device_type: z.string(),
  status: z.string(),
  connected: z.boolean(),
  simulation: z.boolean(),
  parameters: z.record(z.any()).optional(),
  alarm_code: z.number().optional(),
  alarm_message: z.string().optional(),
});

/**
 * 校验波形数据消息
 */
const WaveformDataSchema = z.object({
  device_id: z.string(),
  device_type: z.string(),
  sample_rate: z.number().positive(),
  data_points: z.array(z.object({
    channel: z.number().int().nonnegative(),
    value: z.number(),
    timestamp: z.number(),
  })),
});
```

---

## 2. 前端WebSocket使用完整示例

[返回目录](#目录)

### 2.1 全局连接管理器

#### 2.1.1 完整实现代码

```typescript
/**
 * @file websocket-manager.ts
 * @path frontend/src/utils/websocket/websocket-manager.ts
 * @description WebSocket全局连接管理器，单例模式实现
 * @author Agent
 * @date 2026-03-28
 * @dependencies ws, @msgpack/msgpack, eventemitter3
 * @safety: 所有连接操作必须包含异常处理，连接失败必须触发重连机制
 */

import { EventEmitter } from 'eventemitter3';
import * as msgpack from '@msgpack/msgpack';

/**
 * WebSocket连接状态枚举
 */
export enum ConnectionStatus {
  DISCONNECTED = 'disconnected',
  CONNECTING = 'connecting',
  CONNECTED = 'connected',
  RECONNECTING = 'reconnecting',
  ERROR = 'error',
}

/**
 * 消息处理函数类型
 */
export type MessageHandler = (message: WebSocketMessage) => void | Promise<void>;

/**
 * 取消订阅函数类型
 */
export type UnsubscribeFunction = () => void;

/**
 * WebSocket消息接口
 */
export interface WebSocketMessage {
  type: string;
  topic?: string;
  timestamp: string;
  message_id?: string;
  data?: any;
}

/**
 * 连接配置选项
 */
export interface ConnectionOptions {
  protocol?: 'json' | 'msgpack';
  ackEnabled?: boolean;
  heartbeatInterval?: number;
  heartbeatTimeout?: number;
  autoReconnect?: boolean;
  maxReconnectAttempts?: number;
  initialTopics?: string[];
}

/**
 * 订阅信息接口
 */
interface ISubscription {
  topic: string;
  subscriberId: string;
  handler: MessageHandler;
  subscribedAt: Date;
  enabled: boolean;
}

/**
 * WebSocket管理器单例类
 */
export class WebSocketManager extends EventEmitter {
  private static instance: WebSocketManager | null = null;
  private connection: WebSocket | null = null;
  private url: string | null = null;
  private options: ConnectionOptions = {};
  private subscriptions: Map<string, Set<ISubscription>> = new Map();
  private status: ConnectionStatus = ConnectionStatus.DISCONNECTED;
  private reconnectTimer: NodeJS.Timeout | null = null;
  private reconnectAttempts: number = 0;
  private heartbeatTimer: NodeJS.Timeout | null = null;
  private heartbeatTimeoutTimer: NodeJS.Timeout | null = null;
  private heartbeatFailureCount: number = 0;
  private lastConnectedTime: Date | null = null;
  private lastDisconnectedTime: Date | null = null;
  private subscriberIdCounter: number = 0;
  
  private readonly MAX_RECONNECT_ATTEMPTS = 10;
  private readonly BASE_RECONNECT_DELAY = 1000;
  private readonly MAX_RECONNECT_DELAY = 30000;
  private readonly DEFAULT_HEARTBEAT_INTERVAL = 10000;
  private readonly DEFAULT_HEARTBEAT_TIMEOUT = 30000;
  private readonly MAX_HEARTBEAT_FAILURES = 3;
  
  private constructor() {
    super();
  }
  
  public static getInstance(): WebSocketManager {
    if (!WebSocketManager.instance) {
      WebSocketManager.instance = new WebSocketManager();
    }
    return WebSocketManager.instance;
  }
  
  public async connectUnified(baseUrl: string, options?: ConnectionOptions): Promise<void> {
    const endpoint = '/ws';
    const params = this.buildConnectionParams(options);
    const url = `${baseUrl}${endpoint}?${params}`;
    await this.connect(url, options);
    if (options?.initialTopics && options.initialTopics.length > 0) {
      this.subscribeTopics(options.initialTopics);
    }
  }
  
  public async connect(url: string, options?: ConnectionOptions): Promise<void> {
    if (this.status === ConnectionStatus.CONNECTED || 
        this.status === ConnectionStatus.CONNECTING) {
      console.warn('[WebSocketManager] 连接已存在，跳过重复连接');
      return;
    }
    
    this.status = ConnectionStatus.CONNECTING;
    this.url = url;
    this.options = { ...options };
    
    return new Promise((resolve, reject) => {
      try {
        this.connection = new WebSocket(url);
        
        this.connection.onopen = () => {
          console.log('[WebSocketManager] 连接成功');
          this.status = ConnectionStatus.CONNECTED;
          this.lastConnectedTime = new Date();
          this.reconnectAttempts = 0;
          this.heartbeatFailureCount = 0;
          this.restoreSubscriptions();
          this.startHeartbeat();
          this.emit('statusChange', {
            status: this.status,
            previousStatus: ConnectionStatus.CONNECTING,
            timestamp: new Date(),
          });
          resolve();
        };
        
        this.connection.onmessage = (event: MessageEvent) => {
          this.handleMessage(event.data);
        };
        
        this.connection.onclose = (event: CloseEvent) => {
          console.log(`[WebSocketManager] 连接关闭: ${event.reason}`);
          this.handleDisconnect(event.reason);
        };
        
        this.connection.onerror = (error: Event) => {
          console.error('[WebSocketManager] 连接错误:', error);
          this.status = ConnectionStatus.ERROR;
          this.emit('error', error);
          reject(new Error('WebSocket连接失败'));
        };
      } catch (error) {
        this.status = ConnectionStatus.ERROR;
        reject(error);
      }
    });
  }
  
  public subscribe(topic: string, handler: MessageHandler): UnsubscribeFunction {
    if (!topic || typeof topic !== 'string') {
      throw new Error('主题名称不能为空');
    }
    if (!handler || typeof handler !== 'function') {
      throw new Error('消息处理函数不能为空');
    }
    
    if (!this.subscriptions.has(topic)) {
      this.subscriptions.set(topic, new Set());
    }
    
    const topicHandlers = this.subscriptions.get(topic)!;
    const subscription: ISubscription = {
      topic,
      subscriberId: this.generateSubscriberId(),
      handler,
      subscribedAt: new Date(),
      enabled: true,
    };
    
    topicHandlers.add(subscription);
    console.log(`[WebSocketManager] 订阅主题: ${topic}, 订阅者ID: ${subscription.subscriberId}`);
    
    if (this.isConnected()) {
      this.sendSubscriptionRequest(topic);
    }
    
    return () => {
      this.unsubscribe(topic, handler);
    };
  }
  
  public subscribeTopics(topics: string[], handler: MessageHandler): UnsubscribeFunction[] {
    return topics.map(topic => this.subscribe(topic, handler));
  }
  
  public unsubscribe(topic: string, handler?: MessageHandler): void {
    const topicHandlers = this.subscriptions.get(topic);
    if (!topicHandlers) {
      console.warn(`[WebSocketManager] 主题 ${topic} 不存在订阅`);
      return;
    }
    
    if (handler) {
      const subscription = Array.from(topicHandlers).find(s => s.handler === handler);
      if (subscription) {
        topicHandlers.delete(subscription);
        console.log(`[WebSocketManager] 取消订阅: ${topic}, 订阅者ID: ${subscription.subscriberId}`);
      }
    } else {
      topicHandlers.clear();
      console.log(`[WebSocketManager] 取消主题所有订阅: ${topic}`);
    }
    
    if (topicHandlers.size === 0) {
      this.subscriptions.delete(topic);
      if (this.isConnected()) {
        this.sendUnsubscriptionRequest(topic);
      }
    }
  }
  
  public send(message: WebSocketMessage): void {
    if (!this.isConnected() || !this.connection) {
      console.warn('[WebSocketManager] 连接未建立，无法发送消息');
      return;
    }
    
    try {
      if (this.options.protocol === 'msgpack') {
        const encoded = msgpack.encode(message);
        this.connection.send(encoded);
      } else {
        this.connection.send(JSON.stringify(message));
      }
    } catch (error) {
      console.error('[WebSocketManager] 发送消息失败:', error);
    }
  }
  
  public disconnect(): void {
    if (this.connection) {
      this.connection.close(1000, 'manual_disconnect');
      this.connection = null;
    }
    this.status = ConnectionStatus.DISCONNECTED;
    this.lastDisconnectedTime = new Date();
    this.stopHeartbeat();
    this.clearReconnectTimer();
    this.emit('statusChange', {
      status: this.status,
      previousStatus: ConnectionStatus.CONNECTED,
      timestamp: new Date(),
    });
  }
  
  public isConnected(): boolean {
    return this.status === ConnectionStatus.CONNECTED;
  }
  
  public getStatus(): ConnectionStatus {
    return this.status;
  }
  
  private buildConnectionParams(options?: ConnectionOptions): string {
    const params = new URLSearchParams();
    if (options?.protocol) params.append('protocol', options.protocol);
    if (options?.ackEnabled) params.append('ack', 'true');
    if (options?.heartbeatInterval) {
      params.append('heartbeat_interval', options.heartbeatInterval.toString());
    }
    return params.toString();
  }
  
  private handleDisconnect(reason: string): void {
    this.status = ConnectionStatus.DISCONNECTED;
    this.lastDisconnectedTime = new Date();
    this.stopHeartbeat();
    this.emit('statusChange', {
      status: this.status,
      previousStatus: ConnectionStatus.CONNECTED,
      timestamp: new Date(),
      info: { reason },
    });
    if (reason !== 'manual_disconnect' && this.options.autoReconnect !== false) {
      this.scheduleReconnect();
    }
  }
  
  private handleMessage(data: string | ArrayBuffer): void {
    try {
      const message = this.parseMessage(data);
      if (message.type === 'ping') {
        this.handlePing(message);
        return;
      }
      if (message.type === 'pong') {
        this.handlePong(message);
        return;
      }
      if (message.type === 'subscription_confirmed') {
        this.emit('subscriptionConfirmed', message);
        return;
      }
      
      const topic = message.topic;
      if (!topic) {
        console.warn('[WebSocketManager] 消息缺少主题字段:', message);
        return;
      }
      
      const topicHandlers = this.subscriptions.get(topic);
      if (!topicHandlers || topicHandlers.size === 0) return;
      
      topicHandlers.forEach(subscription => {
        if (subscription.enabled) {
          try {
            const result = subscription.handler(message);
            if (result instanceof Promise) {
              result.catch(error => {
                console.error(
                  `[WebSocketManager] 订阅者 ${subscription.subscriberId} 处理消息异常:`,
                  error
                );
              });
            }
          } catch (error) {
            console.error(
              `[WebSocketManager] 订阅者 ${subscription.subscriberId} 处理消息异常:`,
              error
            );
          }
        }
      });
    } catch (error) {
      console.error('[WebSocketManager] 解析消息失败:', error);
    }
  }
  
  private parseMessage(data: string | ArrayBuffer): WebSocketMessage {
    if (this.options.protocol === 'msgpack' && data instanceof ArrayBuffer) {
      return msgpack.decode(new Uint8Array(data)) as WebSocketMessage;
    } else {
      return JSON.parse(data as string) as WebSocketMessage;
    }
  }
  
  private handlePing(message: WebSocketMessage): void {
    const pongMessage: WebSocketMessage = {
      type: 'pong',
      timestamp: new Date().toISOString(),
    };
    this.send(pongMessage);
  }
  
  private handlePong(message: WebSocketMessage): void {
    this.heartbeatFailureCount = 0;
    if (this.heartbeatTimeoutTimer) {
      clearTimeout(this.heartbeatTimeoutTimer);
      this.heartbeatTimeoutTimer = null;
    }
  }
  
  private startHeartbeat(): void {
    this.stopHeartbeat();
    const interval = this.options.heartbeatInterval || this.DEFAULT_HEARTBEAT_INTERVAL;
    this.heartbeatTimer = setInterval(() => {
      this.sendPing();
    }, interval);
  }
  
  private stopHeartbeat(): void {
    if (this.heartbeatTimer) {
      clearInterval(this.heartbeatTimer);
      this.heartbeatTimer = null;
    }
    if (this.heartbeatTimeoutTimer) {
      clearTimeout(this.heartbeatTimeoutTimer);
      this.heartbeatTimeoutTimer = null;
    }
  }
  
  private sendPing(): void {
    if (!this.isConnected()) return;
    const pingMessage: WebSocketMessage = {
      type: 'ping',
      timestamp: new Date().toISOString(),
    };
    this.send(pingMessage);
    const timeout = this.options.heartbeatTimeout || this.DEFAULT_HEARTBEAT_TIMEOUT;
    this.heartbeatTimeoutTimer = setTimeout(() => {
      this.handleHeartbeatTimeout();
    }, timeout);
  }
  
  private handleHeartbeatTimeout(): void {
    this.heartbeatFailureCount++;
    console.warn(
      `[WebSocketManager] 心跳超时，失败次数: ` +
      `${this.heartbeatFailureCount}/${this.MAX_HEARTBEAT_FAILURES}`
    );
    if (this.heartbeatFailureCount >= this.MAX_HEARTBEAT_FAILURES) {
      console.error('[WebSocketManager] 心跳连续失败，触发断线处理');
      if (this.connection) {
        this.connection.close(1000, 'heartbeat_timeout');
      }
    }
  }
  
  private scheduleReconnect(): void {
    if (this.reconnectAttempts >= this.MAX_RECONNECT_ATTEMPTS) {
      console.error(
        `[WebSocketManager] 达到最大重连次数 ${this.MAX_RECONNECT_ATTEMPTS}，停止重连`
      );
      this.status = ConnectionStatus.ERROR;
      this.emit('reconnectFailed', {
        totalAttempts: this.reconnectAttempts,
        timestamp: new Date(),
      });
      return;
    }
    
    const delay = Math.min(
      this.BASE_RECONNECT_DELAY * Math.pow(2, this.reconnectAttempts),
      this.MAX_RECONNECT_DELAY
    );
    
    console.log(
      `[WebSocketManager] 计划重连，第 ${this.reconnectAttempts + 1} 次，延迟 ${delay}ms`
    );
    
    this.status = ConnectionStatus.RECONNECTING;
    this.emit('statusChange', {
      status: this.status,
      previousStatus: ConnectionStatus.DISCONNECTED,
      timestamp: new Date(),
      info: { reconnectAttempt: this.reconnectAttempts + 1 },
    });
    
    this.reconnectTimer = setTimeout(() => {
      this.reconnect();
    }, delay);
  }
  
  private async reconnect(): Promise<void> {
    this.reconnectAttempts++;
    console.log(`[WebSocketManager] 开始重连，第 ${this.reconnectAttempts} 次`);
    try {
      await this.connect(this.url!, this.options);
      console.log('[WebSocketManager] 重连成功');
      this.reconnectAttempts = 0;
      this.emit('reconnected', {
        attemptCount: this.reconnectAttempts,
        timestamp: new Date(),
      });
    } catch (error) {
      console.error(`[WebSocketManager] 重连失败:`, error);
      this.scheduleReconnect();
    }
  }
  
  private clearReconnectTimer(): void {
    if (this.reconnectTimer) {
      clearTimeout(this.reconnectTimer);
      this.reconnectTimer = null;
    }
  }
  
  private restoreSubscriptions(): void {
    if (this.subscriptions.size === 0) return;
    const topics = Array.from(this.subscriptions.keys());
    const message: WebSocketMessage = {
      type: 'batch_subscribe',
      topic: 'system',
      timestamp: new Date().toISOString(),
      data: { topics },
    };
    this.send(message);
    console.log(`[WebSocketManager] 已发送订阅恢复请求，主题数: ${topics.length}`);
  }
  
  private sendSubscriptionRequest(topic: string): void {
    const message: WebSocketMessage = {
      type: 'subscribe',
      topic,
      timestamp: new Date().toISOString(),
    };
    this.send(message);
  }
  
  private sendUnsubscriptionRequest(topic: string): void {
    const message: WebSocketMessage = {
      type: 'unsubscribe',
      topic,
      timestamp: new Date().toISOString(),
    };
    this.send(message);
  }
  
  private generateSubscriberId(): string {
    return `sub_${++this.subscriberIdCounter}_${Date.now()}`;
  }
}
```

### 2.2 主题订阅管理

#### 2.2.1 主题常量定义

```typescript
/**
 * @file topics.ts
 * @path frontend/src/utils/websocket/topics.ts
 * @description WebSocket主题常量定义
 */

export const DEVICE_STATUS_TOPICS = {
  ALL: 'device.status.all',
  MOTOR: 'device.status.motor',
  ELECTROMAGNET: 'device.status.electromagnet',
  TEMPERATURE: 'device.status.temperature',
  PIEZO: 'device.status.piezo',
  AMMETER: 'device.status.ammeter',
} as const;

export const WAVEFORM_TOPICS = {
  ALL: 'waveform.all',
  AMMETER: 'waveform.ammeter',
  AMMETER_CHANNEL_0: 'waveform.ammeter.channel0',
  AMMETER_CHANNEL_1: 'waveform.ammeter.channel1',
} as const;

export const ALARM_TOPICS = {
  ALL: 'alarm.all',
  DEVICE: 'alarm.device',
  SYSTEM: 'alarm.system',
} as const;

export const EXPERIMENT_TOPICS = {
  PROGRESS: 'experiment.progress',
  STEP: 'experiment.step',
} as const;
```

### 2.3 消息处理器

#### 2.3.1 消息处理器实现

```typescript
/**
 * @file message-handlers.ts
 * @path frontend/src/utils/websocket/message-handlers.ts
 * @description WebSocket消息处理器
 */

import type { WebSocketMessage } from './websocket-manager';
import { useDeviceStore } from '@/stores/device';
import { useAlarmStore } from '@/stores/alarm';
import { useExperimentStore } from '@/stores/experiment';
import { ElMessage, ElNotification } from 'element-plus';

/**
 * 设备状态消息处理器
 */
export function handleDeviceStatus(message: WebSocketMessage): void {
  const deviceStore = useDeviceStore();
  const { device_id, device_type, status, connected, parameters, alarm_code, alarm_message } = message.data;
  
  deviceStore.updateDeviceStatus(device_id, {
    status,
    connected,
    parameters,
    alarmCode: alarm_code,
    alarmMessage: alarm_message,
  });
  
  if (!connected) {
    ElMessage.warning(`设备 ${device_id} 已断开连接`);
  }
  
  if (alarm_code && alarm_code !== 0) {
    ElMessage.error(`设备 ${device_id} 报警: ${alarm_message}`);
  }
}

/**
 * 波形数据消息处理器
 */
export function handleWaveformData(message: WebSocketMessage): void {
  const deviceStore = useDeviceStore();
  const { device_id, sample_rate, data_points } = message.data;
  deviceStore.updateWaveformData(device_id, data_points);
}

/**
 * 报警事件消息处理器
 */
export function handleAlarmEvent(message: WebSocketMessage): void {
  const alarmStore = useAlarmStore();
  const { device_id, alarm_level, alarm_code, alarm_message, recoverable, suggested_action } = message.data;
  
  alarmStore.addAlarm({
    deviceId: device_id,
    level: alarm_level,
    code: alarm_code,
    message: alarm_message,
    recoverable,
    suggestedAction: suggested_action,
    timestamp: new Date(),
  });
  
  const notificationType = alarm_level === 'critical' || alarm_level === 'error' ? 'error' : 'warning';
  
  ElNotification({
    title: `${alarm_level.toUpperCase()} 报警`,
    message: alarm_message,
    type: notificationType,
    duration: 0,
    position: 'top-right',
  });
}

/**
 * 实验进度消息处理器
 */
export function handleExperimentProgress(message: WebSocketMessage): void {
  const experimentStore = useExperimentStore();
  const { experiment_id, experiment_name, progress, current_step, total_steps, status } = message.data;
  
  experimentStore.updateProgress({
    experimentId: experiment_id,
    experimentName: experiment_name,
    progress,
    currentStep: current_step,
    totalSteps: total_steps,
    status,
  });
}
```

### 2.4 Vue组合式函数封装

#### 2.4.1 useWebSocket组合式函数

```typescript
/**
 * @file use-websocket.ts
 * @path frontend/src/composables/use-websocket.ts
 * @description WebSocket组合式函数，封装连接管理和订阅管理
 */

import { ref, onMounted, onUnmounted } from 'vue';
import { WebSocketManager, ConnectionStatus } from '@/utils/websocket/websocket-manager';

export function useWebSocket(autoConnect = true) {
  const wsManager = WebSocketManager.getInstance();
  const isConnected = ref(false);
  const connectionStatus = ref<ConnectionStatus>(ConnectionStatus.DISCONNECTED);
  const reconnectAttempts = ref(0);
  
  const handleStatusChange = (event: any) => {
    connectionStatus.value = event.status;
    isConnected.value = event.status === ConnectionStatus.CONNECTED;
    if (event.info?.reconnectAttempt) {
      reconnectAttempts.value = event.info.reconnectAttempt;
    }
  };
  
  const handleReconnected = () => {
    reconnectAttempts.value = 0;
  };
  
  const connect = async (baseUrl: string) => {
    await wsManager.connectUnified(baseUrl, {
      protocol: 'json',
      autoReconnect: true,
    });
  };
  
  const disconnect = () => {
    wsManager.disconnect();
  };
  
  onMounted(() => {
    wsManager.on('statusChange', handleStatusChange);
    wsManager.on('reconnected', handleReconnected);
  });
  
  onUnmounted(() => {
    wsManager.off('statusChange', handleStatusChange);
    wsManager.off('reconnected', handleReconnected);
  });
  
  return {
    isConnected,
    connectionStatus,
    reconnectAttempts,
    connect,
    disconnect,
    wsManager,
  };
}
```

#### 2.4.2 useDeviceStatus组合式函数

```typescript
/**
 * @file use-device-status.ts
 * @path frontend/src/composables/use-device-status.ts
 * @description 设备状态订阅组合式函数
 */

import { ref, onMounted, onUnmounted } from 'vue';
import { WebSocketManager } from '@/utils/websocket/websocket-manager';
import { DEVICE_STATUS_TOPICS } from '@/utils/websocket/topics';
import type { WebSocketMessage } from '@/utils/websocket/websocket-manager';

interface DeviceStatus {
  deviceId: string;
  deviceType: string;
  status: string;
  connected: boolean;
  simulation: boolean;
  parameters: Record<string, any>;
  alarmCode: number;
  alarmMessage: string;
}

export function useDeviceStatus(deviceId?: string) {
  const wsManager = WebSocketManager.getInstance();
  const deviceStatus = ref<DeviceStatus | null>(null);
  const isLoading = ref(false);
  
  let unsubscribe: (() => void) | null = null;
  
  const handleMessage = (message: WebSocketMessage) => {
    const data = message.data;
    if (deviceId && data.device_id !== deviceId) return;
    
    deviceStatus.value = {
      deviceId: data.device_id,
      deviceType: data.device_type,
      status: data.status,
      connected: data.connected,
      simulation: data.simulation,
      parameters: data.parameters || {},
      alarmCode: data.alarm_code || 0,
      alarmMessage: data.alarm_message || '',
    };
  };
  
  const startSubscribe = () => {
    if (unsubscribe) return;
    isLoading.value = true;
    const topic = deviceId 
      ? `device.status.${deviceId.split('_')[0]}`
      : DEVICE_STATUS_TOPICS.ALL;
    unsubscribe = wsManager.subscribe(topic, handleMessage);
    isLoading.value = false;
  };
  
  const stopSubscribe = () => {
    if (unsubscribe) {
      unsubscribe();
      unsubscribe = null;
    }
  };
  
  onMounted(() => {
    startSubscribe();
  });
  
  onUnmounted(() => {
    stopSubscribe();
  });
  
  return {
    deviceStatus,
    isLoading,
    startSubscribe,
    stopSubscribe,
  };
}
```

### 2.5 完整使用示例

#### 2.5.1 主应用初始化

```typescript
/**
 * @file main.ts
 * @path frontend/src/main.ts
 * @description 应用入口文件，初始化WebSocket连接
 */

import { createApp } from 'vue';
import { createPinia } from 'pinia';
import App from './App.vue';
import router from './router';
import { WebSocketManager } from '@/utils/websocket/websocket-manager';

const app = createApp(App);
const pinia = createPinia();

app.use(pinia);
app.use(router);

const wsManager = WebSocketManager.getInstance();

wsManager.on('statusChange', (event) => {
  console.log(`[App] WebSocket状态变化: ${event.status}`);
});

wsManager.on('reconnectFailed', (event) => {
  console.error('[App] WebSocket重连失败，请刷新页面');
});

wsManager.connectUnified('ws://localhost:8000', {
  protocol: 'json',
  autoReconnect: true,
  initialTopics: [
    'device.status.all',
    'alarm.all',
    'experiment.progress',
  ],
}).then(() => {
  console.log('[App] WebSocket连接成功');
}).catch((error) => {
  console.error('[App] WebSocket连接失败:', error);
});

app.mount('#app');
```

#### 2.5.2 设备控制页面示例

```vue
<!--
  @file MotorControlPanel.vue
  @path frontend/src/views/MotorControlPanel.vue
  @description 步进电机控制页面，展示WebSocket实时状态更新
-->

<script setup lang="ts">
import { ref, computed, watch, onMounted, onUnmounted } from 'vue';
import { ElMessage, ElMessageBox } from 'element-plus';
import { useWebSocket } from '@/composables/use-websocket';
import { useDeviceStatus } from '@/composables/use-device-status';
import { useDeviceStore } from '@/stores/device';
import EmergencyStopButton from '@/components/common/EmergencyStopButton.vue';
import MotorStatusCard from '@/components/motor/MotorStatusCard.vue';

const { isConnected, connectionStatus, reconnectAttempts } = useWebSocket();
const { deviceStatus: motorStatus, isLoading } = useDeviceStatus('motor_01');
const deviceStore = useDeviceStore();

const targetPosition = ref(0);
const moveSpeed = ref(500);
const isMoveLoading = ref(false);

const isPositionInLimit = computed(() => {
  if (!motorStatus.value) return true;
  const { minPosition, maxPosition } = deviceStore.motorLimitConfig;
  return targetPosition.value >= minPosition && targetPosition.value <= maxPosition;
});

const moveButtonDisabled = computed(() => {
  return !isConnected.value || 
         !motorStatus.value?.connected || 
         motorStatus.value?.alarmCode !== 0 ||
         !isPositionInLimit.value || 
         isMoveLoading.value;
});

async function handleAbsoluteMove() {
  if (!isPositionInLimit.value) {
    ElMessage.error('目标位置超出软件限位范围');
    return;
  }

  try {
    await ElMessageBox.confirm(
      `确认执行绝对定位运动？\n目标位置: ${targetPosition.value} 脉冲\n速度: ${moveSpeed.value} 脉冲/秒`,
      '运动确认',
      { type: 'warning' }
    );
  } catch {
    return;
  }

  isMoveLoading.value = true;
  try {
    await deviceStore.motorApi.absoluteMove({
      targetPosition: targetPosition.value,
      speed: moveSpeed.value,
    });
    ElMessage.success('运动指令下发成功');
  } catch (error) {
    ElMessage.error(`运动指令下发失败: ${error.message}`);
  } finally {
    isMoveLoading.value = false;
  }
}

watch(() => motorStatus.value?.alarmCode, (alarmCode) => {
  if (alarmCode && alarmCode !== 0) {
    ElMessage.error(`电机报警: ${motorStatus.value?.alarmMessage}`);
  }
});

watch(isConnected, (connected) => {
  if (!connected) {
    ElMessage.warning('WebSocket连接已断开，正在重连...');
  }
});
</script>

<template>
  <div class="motor-control-panel">
    <header class="panel-header">
      <h2>步进电机控制</h2>
      <div class="connection-status">
        <el-tag :type="isConnected ? 'success' : 'danger'">
          {{ isConnected ? '已连接' : '未连接' }}
        </el-tag>
        <el-tag v-if="reconnectAttempts > 0" type="warning">
          重连中 ({{ reconnectAttempts }})
        </el-tag>
      </div>
      <EmergencyStopButton class="emergency-stop-btn" />
    </header>

    <MotorStatusCard
      v-if="motorStatus"
      :status="motorStatus"
      :is-loading="isLoading"
    />

    <div class="control-area">
      <el-form label-width="120px">
        <el-form-item label="目标位置" :error="!isPositionInLimit ? '超出限位范围' : ''">
          <el-input-number
            v-model="targetPosition"
            :min="deviceStore.motorLimitConfig.minPosition"
            :max="deviceStore.motorLimitConfig.maxPosition"
            :disabled="moveButtonDisabled"
          />
          <span class="unit">脉冲</span>
        </el-form-item>
        
        <el-form-item label="运动速度">
          <el-input-number
            v-model="moveSpeed"
            :min="100"
            :max="5000"
            :disabled="moveButtonDisabled"
          />
          <span class="unit">脉冲/秒</span>
        </el-form-item>
      </el-form>

      <div class="control-buttons">
        <el-button
          type="primary"
          :loading="isMoveLoading"
          :disabled="moveButtonDisabled"
          @click="handleAbsoluteMove"
        >
          绝对定位
        </el-button>
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
.motor-control-panel {
  padding: 16px 24px;
  background: var(--color-bg-page);
  min-height: 100vh;

  .panel-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 16px;
    padding-bottom: 16px;
    border-bottom: 1px solid var(--color-border-light);

    .connection-status {
      display: flex;
      gap: 8px;
    }

    .emergency-stop-btn {
      width: 120px;
      height: 60px;
      font-size: 18px;
      font-weight: bold;
    }
  }

  .control-area {
    margin-top: 16px;
    padding: 16px;
    background: var(--color-bg-container);
    border-radius: 8px;

    .unit {
      margin-left: 8px;
      color: var(--color-text-secondary);
    }

    .control-buttons {
      margin-top: 16px;
      display: flex;
      gap: 8px;
    }
  }
}
</style>
```

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v2.0.0 | 2026-03-28 | Agent | 新增消息类型定义、消息结构规范、序列化协议（JSON/MessagePack）、消息校验机制、前端WebSocket完整示例 |
| v1.0.0 | 2026-03-15 | Agent | 初始版本 |

---

## 导航

- [返回上级](../websocket-protocol.md)
- [返回索引](./README.md)
- [上一章：连接管理和心跳机制](./connection-management.md)
- [下一章：实时数据同步机制](./real-time-sync.md)
