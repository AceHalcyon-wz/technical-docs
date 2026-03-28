# WebSocket 连接管理与心跳机制

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#通信协议 #WebSocket #连接管理 #心跳检测 #自动重连 #订阅恢复
- 关联模块：[WebSocket协议概述](./README.md)、[消息协议](./message-protocol.md)、[实时数据同步](./real-time-sync.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发


**文件名**: connection-management.md  
**路径**: docs/technical-docs/06-communication-protocol/websocket/connection-management.md  
**功能**: WebSocket连接管理、心跳检测、自动重连、订阅恢复机制详细规范  
**关键词**: 连接管理, 心跳检测, 自动重连, 订阅恢复, 单例模式  
**作者**: Agent  
**创建日期**: 2026-03-28  
**最后更新**: 2026-03-28  
**版本**: v2.0  

---

## 目录

- [1. 全局连接复用规范](#1-全局连接复用规范)
- [2. 主题订阅管理机制](#2-主题订阅管理机制)
- [3. 自动重连机制](#3-自动重连机制)
- [4. 连接状态通知](#4-连接状态通知)

---

## 1. 全局连接复用规范

[返回目录](#目录)

### 1.1 单例模式设计

#### 1.1.1 设计要求

**强制规范**:
1. 前端应用全局只能存在一个WebSocket连接实例
2. 连接实例必须通过单例模式创建
3. 所有模块必须通过统一接口访问连接实例
4. 连接实例必须支持多模块并发访问

#### 1.1.2 单例模式实现架构

```
┌─────────────────────────────────────────────────────────┐
│                    前端应用全局                           │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ┌────────────────────────────────────────────────┐     │
│  │      WebSocketManager (单例)                    │     │
│  │  ┌──────────────────────────────────────────┐  │     │
│  │  │  - connection: WebSocket                  │  │     │
│  │  │  - subscriptions: Map<topic, Set<handler>>│  │     │
│  │  │  - status: ConnectionStatus               │  │     │
│  │  │  - reconnectTimer: Timer                  │  │     │
│  │  └──────────────────────────────────────────┘  │     │
│  │                                                 │     │
│  │  Methods:                                      │     │
│  │  - connect()                                   │     │
│  │  - subscribe(topic, handler)                   │     │
│  │  - unsubscribe(topic, handler)                 │     │
│  │  - send(message)                               │     │
│  │  - disconnect()                                │     │
│  └────────────────────────────────────────────────┘     │
│                          ▲                               │
│                          │ 共享连接                       │
│         ┌────────────────┼────────────────┐              │
│         │                │                │              │
│  ┌──────┴──────┐  ┌─────┴──────┐  ┌─────┴──────┐       │
│  │ 电机控制模块 │  │ 温控模块   │  │ 数据采集模块│       │
│  └─────────────┘  └────────────┘  └────────────┘       │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

#### 1.1.3 单例模式代码规范

```typescript
/**
 * WebSocket管理器单例类
 * 
 * @remarks
 * 全局唯一WebSocket连接实例，所有模块共享同一连接
 * 通过主题订阅机制实现数据隔离
 * 
 * @example
 * ```typescript
 * // 获取单例实例
 * const wsManager = WebSocketManager.getInstance();
 * 
 * // 订阅主题
 * wsManager.subscribe('device.status.motor', handleMotorStatus);
 * 
 * // 取消订阅
 * wsManager.unsubscribe('device.status.motor', handleMotorStatus);
 * ```
 */
export class WebSocketManager {
  /** 单例实例 */
  private static instance: WebSocketManager | null = null;
  
  /** WebSocket连接实例 */
  private connection: WebSocket | null = null;
  
  /** 订阅管理器 */
  private subscriptions: Map<string, Set<MessageHandler>> = new Map();
  
  /** 连接状态 */
  private status: ConnectionStatus = ConnectionStatus.DISCONNECTED;
  
  /** 重连定时器 */
  private reconnectTimer: NodeJS.Timeout | null = null;
  
  /** 重连次数 */
  private reconnectAttempts: number = 0;
  
  /** 最大重连次数 */
  private readonly MAX_RECONNECT_ATTEMPTS: number = 10;
  
  /** 基础重连延迟（毫秒） */
  private readonly BASE_RECONNECT_DELAY: number = 1000;
  
  /** 最大重连延迟（毫秒） */
  private readonly MAX_RECONNECT_DELAY: number = 30000;
  
  /**
   * 私有构造函数，防止外部实例化
   */
  private constructor() {
    // 私有构造函数，确保单例模式
  }
  
  /**
   * 获取单例实例
   * 
   * @returns WebSocketManager单例实例
   */
  public static getInstance(): WebSocketManager {
    if (!WebSocketManager.instance) {
      WebSocketManager.instance = new WebSocketManager();
    }
    return WebSocketManager.instance;
  }
  
  /**
   * 建立WebSocket连接
   * 
   * @param url - WebSocket连接地址
   * @param options - 连接配置选项
   * @returns Promise<void> 连接结果
   */
  public async connect(url: string, options?: ConnectionOptions): Promise<void> {
    // 实现连接逻辑
  }
  
  /**
   * 订阅主题
   * 
   * @param topic - 主题名称
   * @param handler - 消息处理函数
   * @returns UnsubscribeFunction 取消订阅函数
   */
  public subscribe(topic: string, handler: MessageHandler): UnsubscribeFunction {
    // 实现订阅逻辑
  }
  
  /**
   * 取消订阅主题
   * 
   * @param topic - 主题名称
   * @param handler - 消息处理函数（可选，不传则取消该主题所有订阅）
   */
  public unsubscribe(topic: string, handler?: MessageHandler): void {
    // 实现取消订阅逻辑
  }
  
  /**
   * 发送消息
   * 
   * @param message - 消息内容
   */
  public send(message: WebSocketMessage): void {
    // 实现发送逻辑
  }
  
  /**
   * 断开连接
   */
  public disconnect(): void {
    // 实现断开逻辑
  }
}
```

### 1.2 连接生命周期管理

#### 1.2.1 连接状态定义

```typescript
/**
 * WebSocket连接状态枚举
 */
export enum ConnectionStatus {
  /** 未连接 */
  DISCONNECTED = 'disconnected',
  
  /** 连接中 */
  CONNECTING = 'connecting',
  
  /** 已连接 */
  CONNECTED = 'connected',
  
  /** 重连中 */
  RECONNECTING = 'reconnecting',
  
  /** 连接错误 */
  ERROR = 'error',
}
```

#### 1.2.2 连接生命周期代码实现

```typescript
/**
 * 建立WebSocket连接
 * 
 * @param url - WebSocket连接地址
 * @param options - 连接配置选项
 * @returns Promise<void> 连接结果
 */
public async connect(url: string, options?: ConnectionOptions): Promise<void> {
  // 如果已连接或正在连接，直接返回
  if (this.status === ConnectionStatus.CONNECTED || 
      this.status === ConnectionStatus.CONNECTING) {
    console.warn('[WebSocketManager] 连接已存在，跳过重复连接');
    return;
  }
  
  this.status = ConnectionStatus.CONNECTING;
  this.url = url;
  this.options = options || {};
  
  return new Promise((resolve, reject) => {
    try {
      // 创建WebSocket连接
      this.connection = new WebSocket(url);
      
      // 连接成功
      this.connection.onopen = () => {
        console.log('[WebSocketManager] 连接成功');
        this.status = ConnectionStatus.CONNECTED;
        this.reconnectAttempts = 0;
        
        // 恢复之前的订阅
        this.restoreSubscriptions();
        
        // 启动心跳检测
        this.startHeartbeat();
        
        // 触发连接状态变化事件
        this.emit('statusChange', this.status);
        
        resolve();
      };
      
      // 接收消息
      this.connection.onmessage = (event: MessageEvent) => {
        this.handleMessage(event.data);
      };
      
      // 连接关闭
      this.connection.onclose = (event: CloseEvent) => {
        console.log(`[WebSocketManager] 连接关闭: ${event.reason}`);
        this.handleDisconnect(event.reason);
      };
      
      // 连接错误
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

/**
 * 处理断开连接
 * 
 * @param reason - 断开原因
 */
private handleDisconnect(reason: string): void {
  this.status = ConnectionStatus.DISCONNECTED;
  
  // 停止心跳检测
  this.stopHeartbeat();
  
  // 触发连接状态变化事件
  this.emit('statusChange', this.status);
  
  // 如果不是主动断开，尝试重连
  if (reason !== 'manual_disconnect') {
    this.scheduleReconnect();
  }
}

/**
 * 主动断开连接
 */
public disconnect(): void {
  if (this.connection) {
    this.connection.close(1000, 'manual_disconnect');
    this.connection = null;
  }
  
  this.status = ConnectionStatus.DISCONNECTED;
  this.stopHeartbeat();
  this.clearReconnectTimer();
  
  // 触发连接状态变化事件
  this.emit('statusChange', this.status);
}
```

### 1.3 连接状态管理

#### 1.3.1 状态管理接口

```typescript
/**
 * 连接状态管理接口
 */
export interface IConnectionState {
  /** 当前连接状态 */
  status: ConnectionStatus;
  
  /** 连接地址 */
  url: string | null;
  
  /** 重连次数 */
  reconnectAttempts: number;
  
  /** 最后连接时间 */
  lastConnectedTime: Date | null;
  
  /** 最后断开时间 */
  lastDisconnectedTime: Date | null;
  
  /** 连接持续时间（毫秒） */
  connectionDuration: number;
}
```

#### 1.3.2 状态查询方法

```typescript
/**
 * 获取连接状态
 * 
 * @returns IConnectionState 连接状态对象
 */
public getConnectionState(): IConnectionState {
  return {
    status: this.status,
    url: this.url,
    reconnectAttempts: this.reconnectAttempts,
    lastConnectedTime: this.lastConnectedTime,
    lastDisconnectedTime: this.lastDisconnectedTime,
    connectionDuration: this.calculateConnectionDuration(),
  };
}

/**
 * 检查是否已连接
 * 
 * @returns boolean 是否已连接
 */
public isConnected(): boolean {
  return this.status === ConnectionStatus.CONNECTED;
}

/**
 * 计算连接持续时间
 * 
 * @returns number 连接持续时间（毫秒）
 */
private calculateConnectionDuration(): number {
  if (!this.lastConnectedTime || this.status !== ConnectionStatus.CONNECTED) {
    return 0;
  }
  return Date.now() - this.lastConnectedTime.getTime();
}
```

### 1.4 多端点统一接入

#### 1.4.1 端点定义

| 端点路径 | 功能说明 | 推送数据类型 |
|----------|----------|--------------|
| `/ws` | 统一接入端点 | 所有设备状态、报警、实验进度 |
| `/ws/device` | 设备状态端点 | 设备状态、位置、参数 |
| `/ws/waveform` | 波形数据端点 | 实时波形、采样数据 |
| `/ws/alarm` | 报警事件端点 | 设备报警、系统报警 |
| `/ws/experiment` | 实验进度端点 | 实验进度、步骤状态 |

#### 1.4.2 统一接入实现

```typescript
/**
 * 连接配置选项
 */
export interface ConnectionOptions {
  /** 协议类型 */
  protocol?: 'json' | 'msgpack';
  
  /** 是否启用消息确认 */
  ackEnabled?: boolean;
  
  /** 心跳间隔（毫秒） */
  heartbeatInterval?: number;
  
  /** 心跳超时（毫秒） */
  heartbeatTimeout?: number;
  
  /** 自动重连 */
  autoReconnect?: boolean;
  
  /** 最大重连次数 */
  maxReconnectAttempts?: number;
  
  /** 初始订阅主题列表 */
  initialTopics?: string[];
}

/**
 * 建立统一WebSocket连接
 * 
 * @param baseUrl - 基础URL（如：ws://localhost:8000）
 * @param options - 连接配置选项
 * @returns Promise<void> 连接结果
 */
public async connectUnified(
  baseUrl: string, 
  options?: ConnectionOptions
): Promise<void> {
  const endpoint = '/ws';  // 统一接入端点
  const params = this.buildConnectionParams(options);
  const url = `${baseUrl}${endpoint}?${params}`;
  
  await this.connect(url, options);
  
  // 如果有初始订阅主题，立即订阅
  if (options?.initialTopics && options.initialTopics.length > 0) {
    this.subscribeTopics(options.initialTopics);
  }
}

/**
 * 构建连接参数
 * 
 * @param options - 连接配置选项
 * @returns string URL参数字符串
 */
private buildConnectionParams(options?: ConnectionOptions): string {
  const params = new URLSearchParams();
  
  if (options?.protocol) {
    params.append('protocol', options.protocol);
  }
  
  if (options?.ackEnabled) {
    params.append('ack', 'true');
  }
  
  if (options?.heartbeatInterval) {
    params.append('heartbeat_interval', options.heartbeatInterval.toString());
  }
  
  return params.toString();
}
```

---

## 2. 主题订阅管理机制

[返回目录](#目录)

### 2.1 主题定义与分类

#### 2.1.1 主题命名规范

**主题格式**: `<category>.<subcategory>.<entity>`

**命名规则**:
- 全部小写字母
- 使用点号分隔层级
- 层级深度不超过4层
- 语义清晰，避免缩写

**示例**:
- `device.status.motor` - 电机设备状态
- `device.status.temperature` - 温控设备状态
- `waveform.ammeter.channel0` - 微电流计通道0波形数据
- `alarm.device.motor` - 电机设备报警
- `experiment.progress` - 实验进度

#### 2.1.2 主题分类定义

```typescript
/**
 * WebSocket主题分类枚举
 */
export enum TopicCategory {
  /** 设备状态 */
  DEVICE = 'device',
  
  /** 波形数据 */
  WAVEFORM = 'waveform',
  
  /** 报警事件 */
  ALARM = 'alarm',
  
  /** 实验进度 */
  EXPERIMENT = 'experiment',
  
  /** 系统日志 */
  LOG = 'log',
  
  /** 心跳检测 */
  HEARTBEAT = 'heartbeat',
}

/**
 * 设备状态主题定义
 */
export const DEVICE_STATUS_TOPICS = {
  /** 所有设备状态 */
  ALL: 'device.status.all',
  
  /** 电机状态 */
  MOTOR: 'device.status.motor',
  
  /** 电磁铁状态 */
  ELECTROMAGNET: 'device.status.electromagnet',
  
  /** 温控系统状态 */
  TEMPERATURE: 'device.status.temperature',
  
  /** 压电陶瓷状态 */
  PIEZO: 'device.status.piezo',
  
  /** 微电流计状态 */
  AMMETER: 'device.status.ammeter',
} as const;

/**
 * 波形数据主题定义
 */
export const WAVEFORM_TOPICS = {
  /** 所有波形数据 */
  ALL: 'waveform.all',
  
  /** 微电流计波形 */
  AMMETER: 'waveform.ammeter',
  
  /** 微电流计通道0 */
  AMMETER_CHANNEL_0: 'waveform.ammeter.channel0',
  
  /** 微电流计通道1 */
  AMMETER_CHANNEL_1: 'waveform.ammeter.channel1',
} as const;

/**
 * 报警事件主题定义
 */
export const ALARM_TOPICS = {
  /** 所有报警 */
  ALL: 'alarm.all',
  
  /** 设备报警 */
  DEVICE: 'alarm.device',
  
  /** 系统报警 */
  SYSTEM: 'alarm.system',
} as const;

/**
 * 实验进度主题定义
 */
export const EXPERIMENT_TOPICS = {
  /** 实验进度 */
  PROGRESS: 'experiment.progress',
  
  /** 实验步骤 */
  STEP: 'experiment.step',
} as const;
```

### 2.2 订阅操作规范

#### 2.2.1 订阅数据结构

```typescript
/**
 * 订阅信息接口
 */
export interface ISubscription {
  /** 主题名称 */
  topic: string;
  
  /** 订阅者ID */
  subscriberId: string;
  
  /** 消息处理函数 */
  handler: MessageHandler;
  
  /** 订阅时间 */
  subscribedAt: Date;
  
  /** 是否启用 */
  enabled: boolean;
}

/**
 * 消息处理函数类型
 */
export type MessageHandler = (message: WebSocketMessage) => void | Promise<void>;

/**
 * 取消订阅函数类型
 */
export type UnsubscribeFunction = () => void;
```

#### 2.2.2 订阅操作实现

```typescript
/**
 * 订阅主题
 * 
 * @param topic - 主题名称
 * @param handler - 消息处理函数
 * @returns UnsubscribeFunction 取消订阅函数
 * 
 * @example
 * ```typescript
 * const wsManager = WebSocketManager.getInstance();
 * 
 * // 订阅电机状态
 * const unsubscribe = wsManager.subscribe(
 *   'device.status.motor',
 *   (message) => {
 *     console.log('电机状态:', message.data);
 *   }
 * );
 * 
 * // 取消订阅
 * unsubscribe();
 * ```
 */
public subscribe(topic: string, handler: MessageHandler): UnsubscribeFunction {
  // 参数校验
  if (!topic || typeof topic !== 'string') {
    throw new Error('主题名称不能为空');
  }
  
  if (!handler || typeof handler !== 'function') {
    throw new Error('消息处理函数不能为空');
  }
  
  // 获取或创建主题订阅集合
  if (!this.subscriptions.has(topic)) {
    this.subscriptions.set(topic, new Set());
  }
  
  const topicHandlers = this.subscriptions.get(topic)!;
  
  // 创建订阅信息
  const subscription: ISubscription = {
    topic,
    subscriberId: this.generateSubscriberId(),
    handler,
    subscribedAt: new Date(),
    enabled: true,
  };
  
  // 添加订阅
  topicHandlers.add(subscription);
  
  console.log(`[WebSocketManager] 订阅主题: ${topic}, 订阅者ID: ${subscription.subscriberId}`);
  
  // 如果已连接，发送订阅请求到服务端
  if (this.isConnected()) {
    this.sendSubscriptionRequest(topic);
  }
  
  // 返回取消订阅函数
  return () => {
    this.unsubscribe(topic, handler);
  };
}

/**
 * 批量订阅主题
 * 
 * @param topics - 主题列表
 * @param handler - 消息处理函数
 * @returns UnsubscribeFunction[] 取消订阅函数列表
 */
public subscribeTopics(topics: string[], handler: MessageHandler): UnsubscribeFunction[] {
  return topics.map(topic => this.subscribe(topic, handler));
}

/**
 * 取消订阅主题
 * 
 * @param topic - 主题名称
 * @param handler - 消息处理函数（可选，不传则取消该主题所有订阅）
 */
public unsubscribe(topic: string, handler?: MessageHandler): void {
  const topicHandlers = this.subscriptions.get(topic);
  
  if (!topicHandlers) {
    console.warn(`[WebSocketManager] 主题 ${topic} 不存在订阅`);
    return;
  }
  
  if (handler) {
    // 取消特定处理函数的订阅
    const subscription = Array.from(topicHandlers).find(s => s.handler === handler);
    if (subscription) {
      topicHandlers.delete(subscription);
      console.log(`[WebSocketManager] 取消订阅: ${topic}, 订阅者ID: ${subscription.subscriberId}`);
    }
  } else {
    // 取消该主题所有订阅
    topicHandlers.clear();
    console.log(`[WebSocketManager] 取消主题所有订阅: ${topic}`);
  }
  
  // 如果主题订阅集合为空，发送取消订阅请求到服务端
  if (topicHandlers.size === 0) {
    this.subscriptions.delete(topic);
    if (this.isConnected()) {
      this.sendUnsubscriptionRequest(topic);
    }
  }
}

/**
 * 取消所有订阅
 */
public unsubscribeAll(): void {
  const topics = Array.from(this.subscriptions.keys());
  topics.forEach(topic => this.unsubscribe(topic));
  console.log('[WebSocketManager] 取消所有订阅');
}
```

### 2.3 主题隔离机制

#### 2.3.1 隔离设计原则

**强制要求**:
1. 不同模块订阅不同主题，数据互不干扰
2. 同一主题可以有多个订阅者，消息广播给所有订阅者
3. 订阅者只能接收到已订阅主题的消息
4. 未订阅的主题消息不会推送到客户端

#### 2.3.2 隔离实现架构

```
┌─────────────────────────────────────────────────────────┐
│              WebSocketManager (单例)                     │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  订阅管理器                                              │
│  ┌────────────────────────────────────────────────┐     │
│  │  Map<topic, Set<ISubscription>>                │     │
│  │                                                 │     │
│  │  'device.status.motor' → [                     │     │
│  │    { handler: fn1, subscriberId: '001' },      │     │
│  │    { handler: fn2, subscriberId: '002' }       │     │
│  │  ]                                              │     │
│  │                                                 │     │
│  │  'device.status.temperature' → [               │     │
│  │    { handler: fn3, subscriberId: '003' }       │     │
│  │  ]                                              │     │
│  └────────────────────────────────────────────────┘     │
│                                                          │
│  消息分发器                                              │
│  ┌────────────────────────────────────────────────┐     │
│  │  收到消息 → 解析主题 → 查找订阅者 → 调用handler │     │
│  └────────────────────────────────────────────────┘     │
│                                                          │
└─────────────────────────────────────────────────────────┘
         ▲                    ▲                    ▲
         │                    │                    │
    ┌────┴────┐          ┌────┴────┐          ┌────┴────┐
    │ 电机模块 │          │ 温控模块 │          │ 日志模块 │
    │         │          │         │          │         │
    │ 订阅:   │          │ 订阅:   │          │ 订阅:   │
    │ - motor │          │ - temp  │          │ - log   │
    └─────────┘          └─────────┘          └─────────┘
```

#### 2.3.3 消息分发实现

```typescript
/**
 * 处理接收到的消息
 * 
 * @param data - 消息数据
 */
private handleMessage(data: string | ArrayBuffer): void {
  try {
    // 解析消息
    const message: WebSocketMessage = this.parseMessage(data);
    
    // 处理心跳消息
    if (message.type === 'ping') {
      this.handlePing(message);
      return;
    }
    
    // 处理订阅确认消息
    if (message.type === 'subscription_confirmed') {
      this.handleSubscriptionConfirmed(message);
      return;
    }
    
    // 获取消息主题
    const topic = message.topic;
    
    if (!topic) {
      console.warn('[WebSocketManager] 消息缺少主题字段:', message);
      return;
    }
    
    // 查找主题订阅者
    const topicHandlers = this.subscriptions.get(topic);
    
    if (!topicHandlers || topicHandlers.size === 0) {
      console.warn(`[WebSocketManager] 主题 ${topic} 无订阅者，跳过消息`);
      return;
    }
    
    // 分发消息给所有订阅者
    topicHandlers.forEach(subscription => {
      if (subscription.enabled) {
        try {
          // 调用订阅者的处理函数
          const result = subscription.handler(message);
          
          // 如果是异步处理函数，捕获异常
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

/**
 * 解析消息
 * 
 * @param data - 消息数据
 * @returns WebSocketMessage 解析后的消息对象
 */
private parseMessage(data: string | ArrayBuffer): WebSocketMessage {
  if (this.options?.protocol === 'msgpack' && data instanceof ArrayBuffer) {
    // MessagePack反序列化
    return msgpack.decode(new Uint8Array(data));
  } else {
    // JSON反序列化
    return JSON.parse(data as string);
  }
}
```

### 2.4 订阅状态同步

#### 2.4.1 订阅状态定义

```typescript
/**
 * 订阅状态接口
 */
export interface ISubscriptionState {
  /** 已订阅主题列表 */
  subscribedTopics: string[];
  
  /** 每个主题的订阅者数量 */
  topicSubscriberCounts: Map<string, number>;
  
  /** 总订阅数 */
  totalSubscriptions: number;
  
  /** 最后订阅时间 */
  lastSubscribedTime: Date | null;
}
```

#### 2.4.2 订阅状态查询

```typescript
/**
 * 获取订阅状态
 * 
 * @returns ISubscriptionState 订阅状态对象
 */
public getSubscriptionState(): ISubscriptionState {
  const subscribedTopics = Array.from(this.subscriptions.keys());
  const topicSubscriberCounts = new Map<string, number>();
  let totalSubscriptions = 0;
  let lastSubscribedTime: Date | null = null;
  
  this.subscriptions.forEach((handlers, topic) => {
    const count = handlers.size;
    topicSubscriberCounts.set(topic, count);
    totalSubscriptions += count;
    
    // 查找最新的订阅时间
    handlers.forEach(subscription => {
      if (!lastSubscribedTime || subscription.subscribedAt > lastSubscribedTime) {
        lastSubscribedTime = subscription.subscribedAt;
      }
    });
  });
  
  return {
    subscribedTopics,
    topicSubscriberCounts,
    totalSubscriptions,
    lastSubscribedTime,
  };
}

/**
 * 检查是否订阅了指定主题
 * 
 * @param topic - 主题名称
 * @returns boolean 是否已订阅
 */
public isSubscribed(topic: string): boolean {
  const topicHandlers = this.subscriptions.get(topic);
  return topicHandlers !== undefined && topicHandlers.size > 0;
}

/**
 * 获取主题订阅者数量
 * 
 * @param topic - 主题名称
 * @returns number 订阅者数量
 */
public getSubscriberCount(topic: string): number {
  const topicHandlers = this.subscriptions.get(topic);
  return topicHandlers ? topicHandlers.size : 0;
}
```

#### 2.4.3 订阅恢复机制

```typescript
/**
 * 恢复订阅状态
 * 
 * @remarks
 * 连接断开后重连成功时，自动恢复之前的订阅状态
 */
private restoreSubscriptions(): void {
  if (this.subscriptions.size === 0) {
    console.log('[WebSocketManager] 无需恢复订阅，订阅列表为空');
    return;
  }
  
  console.log('[WebSocketManager] 开始恢复订阅状态...');
  
  const topics = Array.from(this.subscriptions.keys());
  
  // 批量发送订阅请求
  const message: BatchSubscriptionMessage = {
    type: 'batch_subscribe',
    topics,
    timestamp: new Date().toISOString(),
  };
  
  this.send(message);
  
  console.log(`[WebSocketManager] 已发送订阅恢复请求，主题数: ${topics.length}`);
}

/**
 * 批量订阅消息接口
 */
interface BatchSubscriptionMessage {
  /** 消息类型 */
  type: 'batch_subscribe';
  
  /** 主题列表 */
  topics: string[];
  
  /** 时间戳 */
  timestamp: string;
}
```

---

## 3. 自动重连机制

[返回目录](#目录)

### 3.1 心跳检测机制

#### 3.1.1 心跳配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| 心跳间隔 | 10秒 | 客户端发送ping间隔 |
| 心跳超时 | 30秒 | 无响应超时时间 |
| 最大心跳失败次数 | 3次 | 连续失败次数阈值 |

#### 3.1.2 心跳检测实现

```typescript
/**
 * 心跳检测管理器
 */
class HeartbeatManager {
  /** 心跳间隔（毫秒） */
  private interval: number;
  
  /** 心跳超时（毫秒） */
  private timeout: number;
  
  /** 最大失败次数 */
  private maxFailures: number;
  
  /** 心跳定时器 */
  private heartbeatTimer: NodeJS.Timeout | null = null;
  
  /** 超时定时器 */
  private timeoutTimer: NodeJS.Timeout | null = null;
  
  /** 连续失败次数 */
  private failureCount: number = 0;
  
  /** 最后心跳响应时间 */
  private lastPongTime: Date | null = null;
  
  /** 心跳失败回调 */
  private onHeartbeatFailed: (() => void) | null = null;
  
  /**
   * 构造函数
   * 
   * @param interval - 心跳间隔（毫秒）
   * @param timeout - 心跳超时（毫秒）
   * @param maxFailures - 最大失败次数
   */
  constructor(interval = 10000, timeout = 30000, maxFailures = 3) {
    this.interval = interval;
    this.timeout = timeout;
    this.maxFailures = maxFailures;
  }
  
  /**
   * 启动心跳检测
   * 
   * @param sendPing - 发送ping消息的函数
   * @param onFailed - 心跳失败回调
   */
  public start(sendPing: () => void, onFailed: () => void): void {
    this.onHeartbeatFailed = onFailed;
    this.failureCount = 0;
    
    // 启动心跳定时器
    this.heartbeatTimer = setInterval(() => {
      this.sendPing(sendPing);
    }, this.interval);
    
    console.log(`[HeartbeatManager] 心跳检测已启动，间隔: ${this.interval}ms`);
  }
  
  /**
   * 停止心跳检测
   */
  public stop(): void {
    if (this.heartbeatTimer) {
      clearInterval(this.heartbeatTimer);
      this.heartbeatTimer = null;
    }
    
    if (this.timeoutTimer) {
      clearTimeout(this.timeoutTimer);
      this.timeoutTimer = null;
    }
    
    console.log('[HeartbeatManager] 心跳检测已停止');
  }
  
  /**
   * 发送ping消息
   * 
   * @param sendPing - 发送ping消息的函数
   */
  private sendPing(sendPing: () => void): void {
    // 发送ping消息
    sendPing();
    
    // 启动超时定时器
    this.timeoutTimer = setTimeout(() => {
      this.handleTimeout();
    }, this.timeout);
    
    console.log('[HeartbeatManager] 已发送ping消息');
  }
  
  /**
   * 处理pong响应
   */
  public handlePong(): void {
    // 清除超时定时器
    if (this.timeoutTimer) {
      clearTimeout(this.timeoutTimer);
      this.timeoutTimer = null;
    }
    
    // 重置失败计数
    this.failureCount = 0;
    this.lastPongTime = new Date();
    
    console.log('[HeartbeatManager] 收到pong响应');
  }
  
  /**
   * 处理超时
   */
  private handleTimeout(): void {
    this.failureCount++;
    
    console.warn(
      `[HeartbeatManager] 心跳超时，失败次数: ${this.failureCount}/${this.maxFailures}`
    );
    
    // 如果连续失败次数达到阈值，触发失败回调
    if (this.failureCount >= this.maxFailures) {
      console.error('[HeartbeatManager] 心跳连续失败，触发断线处理');
      this.stop();
      this.onHeartbeatFailed?.();
    }
  }
  
  /**
   * 获取心跳状态
   * 
   * @returns IHeartbeatState 心跳状态
   */
  public getState(): IHeartbeatState {
    return {
      isRunning: this.heartbeatTimer !== null,
      failureCount: this.failureCount,
      lastPongTime: this.lastPongTime,
    };
  }
}

/**
 * 心跳状态接口
 */
interface IHeartbeatState {
  /** 是否运行中 */
  isRunning: boolean;
  
  /** 连续失败次数 */
  failureCount: number;
  
  /** 最后pong响应时间 */
  lastPongTime: Date | null;
}
```

#### 3.1.3 心跳消息格式

```typescript
/**
 * Ping消息
 */
interface PingMessage {
  type: 'ping';
  timestamp: string;
}

/**
 * Pong消息
 */
interface PongMessage {
  type: 'pong';
  timestamp: string;
}

/**
 * 处理ping消息
 * 
 * @param message - ping消息
 */
private handlePing(message: PingMessage): void {
  const pongMessage: PongMessage = {
    type: 'pong',
    timestamp: new Date().toISOString(),
  };
  
  this.send(pongMessage);
}

/**
 * 处理pong消息
 * 
 * @param message - pong消息
 */
private handlePong(message: PongMessage): void {
  this.heartbeatManager.handlePong();
}
```

### 3.2 断线重连策略

#### 3.2.1 重连策略设计

**指数退避算法**:
```
重连延迟 = min(base_delay * 2^retry_count, max_delay)
```

**重连策略参数**:

| 参数 | 默认值 | 说明 |
|------|--------|------|
| 基础延迟 | 1秒 | 初始重连延迟 |
| 最大延迟 | 30秒 | 最大重连延迟 |
| 最大重连次数 | 10次 | 达到后停止重连 |
| 重连因子 | 2 | 指数退避因子 |

**重连延迟示例**:
```
第1次重连: 1秒
第2次重连: 2秒
第3次重连: 4秒
第4次重连: 8秒
第5次重连: 16秒
第6次重连: 30秒（达到最大值）
第7次重连: 30秒
...
```

#### 3.2.2 重连实现

```typescript
/**
 * 计划重连
 */
private scheduleReconnect(): void {
  // 检查是否达到最大重连次数
  if (this.reconnectAttempts >= this.MAX_RECONNECT_ATTEMPTS) {
    console.error(
      `[WebSocketManager] 达到最大重连次数 ${this.MAX_RECONNECT_ATTEMPTS}，停止重连`
    );
    this.status = ConnectionStatus.ERROR;
    this.emit('reconnectFailed');
    return;
  }
  
  // 计算重连延迟（指数退避）
  const delay = Math.min(
    this.BASE_RECONNECT_DELAY * Math.pow(2, this.reconnectAttempts),
    this.MAX_RECONNECT_DELAY
  );
  
  console.log(
    `[WebSocketManager] 计划重连，第 ${this.reconnectAttempts + 1} 次，` +
    `延迟 ${delay}ms`
  );
  
  // 更新状态为重连中
  this.status = ConnectionStatus.RECONNECTING;
  this.emit('statusChange', this.status);
  
  // 设置重连定时器
  this.reconnectTimer = setTimeout(() => {
    this.reconnect();
  }, delay);
}

/**
 * 执行重连
 */
private async reconnect(): Promise<void> {
  this.reconnectAttempts++;
  
  console.log(`[WebSocketManager] 开始重连，第 ${this.reconnectAttempts} 次`);
  
  try {
    // 尝试重新连接
    await this.connect(this.url!, this.options);
    
    // 重连成功
    console.log('[WebSocketManager] 重连成功');
    this.reconnectAttempts = 0;
    this.emit('reconnected');
    
  } catch (error) {
    console.error(`[WebSocketManager] 重连失败:`, error);
    
    // 继续计划下一次重连
    this.scheduleReconnect();
  }
}

/**
 * 清除重连定时器
 */
private clearReconnectTimer(): void {
  if (this.reconnectTimer) {
    clearTimeout(this.reconnectTimer);
    this.reconnectTimer = null;
  }
}
```

#### 3.2.3 重连状态管理

```typescript
/**
 * 重连状态接口
 */
export interface IReconnectState {
  /** 是否正在重连 */
  isReconnecting: boolean;
  
  /** 当前重连次数 */
  currentAttempt: number;
  
  /** 最大重连次数 */
  maxAttempts: number;
  
  /** 下次重连延迟（毫秒） */
  nextDelay: number;
  
  /** 最后重连时间 */
  lastReconnectTime: Date | null;
}

/**
 * 获取重连状态
 * 
 * @returns IReconnectState 重连状态
 */
public getReconnectState(): IReconnectState {
  const nextDelay = Math.min(
    this.BASE_RECONNECT_DELAY * Math.pow(2, this.reconnectAttempts),
    this.MAX_RECONNECT_DELAY
  );
  
  return {
    isReconnecting: this.status === ConnectionStatus.RECONNECTING,
    currentAttempt: this.reconnectAttempts,
    maxAttempts: this.MAX_RECONNECT_ATTEMPTS,
    nextDelay,
    lastReconnectTime: this.lastReconnectTime,
  };
}
```

### 3.3 订阅恢复机制

#### 3.3.1 订阅恢复流程

```
连接断开
    ↓
保存当前订阅状态
    ↓
触发重连
    ↓
重连成功
    ↓
发送批量订阅请求
    ↓
服务端确认订阅
    ↓
订阅恢复完成
```

#### 3.3.2 订阅恢复实现

```typescript
/**
 * 订阅恢复管理器
 */
class SubscriptionRecoveryManager {
  /** 保存的订阅状态 */
  private savedSubscriptions: Map<string, Set<ISubscription>> = new Map();
  
  /** 是否已保存 */
  private isSaved: boolean = false;
  
  /**
   * 保存订阅状态
   * 
   * @param subscriptions - 当前订阅状态
   */
  public save(subscriptions: Map<string, Set<ISubscription>>): void {
    // 深拷贝订阅状态
    this.savedSubscriptions.clear();
    
    subscriptions.forEach((handlers, topic) => {
      const handlerSet = new Set<ISubscription>();
      handlers.forEach(handler => {
        handlerSet.add({ ...handler });
      });
      this.savedSubscriptions.set(topic, handlerSet);
    });
    
    this.isSaved = true;
    
    console.log(
      `[SubscriptionRecoveryManager] 已保存订阅状态，主题数: ${this.savedSubscriptions.size}`
    );
  }
  
  /**
   * 恢复订阅状态
   * 
   * @returns Map<string, Set<ISubscription>> 恢复的订阅状态
   */
  public restore(): Map<string, Set<ISubscription>> | null {
    if (!this.isSaved) {
      console.warn('[SubscriptionRecoveryManager] 无保存的订阅状态');
      return null;
    }
    
    console.log(
      `[SubscriptionRecoveryManager] 恢复订阅状态，主题数: ${this.savedSubscriptions.size}`
    );
    
    return this.savedSubscriptions;
  }
  
  /**
   * 清除保存的订阅状态
   */
  public clear(): void {
    this.savedSubscriptions.clear();
    this.isSaved = false;
    console.log('[SubscriptionRecoveryManager] 已清除保存的订阅状态');
  }
  
  /**
   * 获取保存的订阅主题列表
   * 
   * @returns string[] 主题列表
   */
  public getSavedTopics(): string[] {
    return Array.from(this.savedSubscriptions.keys());
  }
}
```

#### 3.3.3 订阅恢复集成

```typescript
/**
 * WebSocketManager类中集成订阅恢复
 */
export class WebSocketManager {
  /** 订阅恢复管理器 */
  private subscriptionRecoveryManager: SubscriptionRecoveryManager;
  
  /**
   * 处理断开连接（集成订阅恢复）
   * 
   * @param reason - 断开原因
   */
  private handleDisconnect(reason: string): void {
    // 保存订阅状态
    this.subscriptionRecoveryManager.save(this.subscriptions);
    
    this.status = ConnectionStatus.DISCONNECTED;
    
    // 停止心跳检测
    this.stopHeartbeat();
    
    // 触发连接状态变化事件
    this.emit('statusChange', this.status);
    
    // 如果不是主动断开，尝试重连
    if (reason !== 'manual_disconnect') {
      this.scheduleReconnect();
    }
  }
  
  /**
   * 恢复订阅状态
   */
  private restoreSubscriptions(): void {
    const savedTopics = this.subscriptionRecoveryManager.getSavedTopics();
    
    if (savedTopics.length === 0) {
      console.log('[WebSocketManager] 无需恢复订阅，订阅列表为空');
      return;
    }
    
    console.log('[WebSocketManager] 开始恢复订阅状态...');
    
    // 批量发送订阅请求
    const message: BatchSubscriptionMessage = {
      type: 'batch_subscribe',
      topics: savedTopics,
      timestamp: new Date().toISOString(),
    };
    
    this.send(message);
    
    console.log(`[WebSocketManager] 已发送订阅恢复请求，主题数: ${savedTopics.length}`);
  }
}
```

---

## 4. 连接状态通知

[返回目录](#目录)

### 4.1 状态通知接口

```typescript
/**
 * 连接状态变化事件
 */
export interface IConnectionStatusEvent {
  /** 当前状态 */
  status: ConnectionStatus;
  
  /** 之前状态 */
  previousStatus: ConnectionStatus | null;
  
  /** 时间戳 */
  timestamp: Date;
  
  /** 附加信息 */
  info?: {
    reason?: string;
    reconnectAttempt?: number;
  };
}

/**
 * 重连成功事件
 */
export interface IReconnectedEvent {
  /** 重连次数 */
  attemptCount: number;
  
  /** 时间戳 */
  timestamp: Date;
}

/**
 * 重连失败事件
 */
export interface IReconnectFailedEvent {
  /** 总重连次数 */
  totalAttempts: number;
  
  /** 时间戳 */
  timestamp: Date;
}
```

### 4.2 事件监听接口

```typescript
/**
 * WebSocket事件类型
 */
export type WebSocketEventType = 
  | 'statusChange'
  | 'reconnected'
  | 'reconnectFailed'
  | 'error'
  | 'message';

/**
 * WebSocket事件处理器
 */
export type WebSocketEventHandler<T = any> = (event: T) => void;

/**
 * 添加事件监听器
 * 
 * @param event - 事件类型
 * @param handler - 事件处理器
 * @returns UnsubscribeFunction 取消监听函数
 */
public on<T = any>(
  event: WebSocketEventType, 
  handler: WebSocketEventHandler<T>
): UnsubscribeFunction {
  // 实现事件监听逻辑
}

/**
 * 移除事件监听器
 * 
 * @param event - 事件类型
 * @param handler - 事件处理器
 */
public off<T = any>(
  event: WebSocketEventType, 
  handler: WebSocketEventHandler<T>
): void {
  // 实现移除监听逻辑
}
```

### 4.3 状态通知使用示例

```typescript
/**
 * 监听连接状态变化
 */
const wsManager = WebSocketManager.getInstance();

// 监听状态变化
wsManager.on('statusChange', (event: IConnectionStatusEvent) => {
  console.log(`连接状态变化: ${event.previousStatus} -> ${event.status}`);
  
  if (event.status === ConnectionStatus.CONNECTED) {
    // 连接成功，更新UI
    updateConnectionIndicator('connected');
  } else if (event.status === ConnectionStatus.RECONNECTING) {
    // 重连中，显示重连提示
    showReconnectingMessage(event.info?.reconnectAttempt);
  } else if (event.status === ConnectionStatus.DISCONNECTED) {
    // 连接断开，更新UI
    updateConnectionIndicator('disconnected');
  }
});

// 监听重连成功
wsManager.on('reconnected', (event: IReconnectedEvent) => {
  console.log(`重连成功，重连次数: ${event.attemptCount}`);
  showSuccessMessage('连接已恢复');
});

// 监听重连失败
wsManager.on('reconnectFailed', (event: IReconnectFailedEvent) => {
  console.error(`重连失败，总重连次数: ${event.totalAttempts}`);
  showErrorMessage('连接失败，请刷新页面重试');
});

// 监听错误
wsManager.on('error', (error: Event) => {
  console.error('WebSocket错误:', error);
  showErrorMessage('连接发生错误');
});
```

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v2.0.0 | 2026-03-28 | Agent | 新增单例模式设计、心跳检测机制、自动重连策略、订阅恢复机制、连接状态通知 |
| v1.0.0 | 2026-03-15 | Agent | 初始版本 |

---

## 导航

- [返回上级](../websocket-protocol.md)
- [返回索引](./README.md)
- [下一章：消息格式和通信协议](./message-protocol.md)
