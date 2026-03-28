# WebSocket 协议规范

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#通信协议 #WebSocket #实时通信 #主题订阅 #消息推送
- 关联模块：[WebSocket连接管理](./connection-management.md)、[消息协议](./message-protocol.md)、[实时数据同步](./real-time-sync.md)、[REST API设计](../rest-api-design.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发


**文件名**: README.md  
**路径**: docs/technical-docs/06-communication-protocol/websocket/README.md  
**功能**: CAUC-SEP自旋电子器件实验平台WebSocket实时通信协议概述与索引  
**关键词**: WebSocket, 实时通信, 主题订阅, 心跳检测, 自动重连  
**作者**: Agent  
**创建日期**: 2026-03-28  
**最后更新**: 2026-03-28  
**版本**: v2.0  

---

## 文档索引

本WebSocket协议规范文档已拆分为以下四个部分：

| 文档 | 说明 | 行数 |
|------|------|------|
| [README.md](./README.md) | 协议概述和索引（本文档） | ~200 |
| [connection-management.md](./connection-management.md) | 连接管理和心跳机制 | ~1200 |
| [message-protocol.md](./message-protocol.md) | 消息格式和通信协议 | ~1500 |
| [real-time-sync.md](./real-time-sync.md) | 实时数据同步机制 | ~1400 |

---

## 1. 概述

CAUC-SEP自旋电子器件实验平台采用WebSocket协议实现前后端实时数据通信。WebSocket提供全双工通信能力，支持服务器主动推送设备状态、波形数据、报警事件等实时信息。

### 1.1 协议特点

| 特性 | 说明 | 技术指标 |
|------|------|----------|
| 全双工通信 | 服务端可主动推送数据，无需客户端轮询 | 延迟降低90%以上 |
| 低延迟传输 | 相比HTTP轮询，实时性显著提升 | 平均延迟<50ms |
| 高效序列化 | 支持JSON和MessagePack两种格式 | MessagePack体积减少30-50% |
| 反压控制 | 防止客户端缓冲区溢出 | 队列容量100条，高水位线80% |
| 自动重连 | 断线自动重连，订阅自动恢复 | 指数退避，最大延迟30秒 |
| 主题订阅 | 精细化订阅管理，避免冗余数据传输 | 支持20+主题类型 |

### 1.2 设计原则

#### 1.2.1 全局连接复用原则

**强制要求**: 前端应用必须使用全局唯一的WebSocket连接实例，禁止创建多个连接。

**设计理由**:
- 避免浏览器连接数限制（同域名最大6个连接）
- 减少服务端资源占用
- 统一管理订阅状态，避免重复订阅
- 简化连接状态管理，便于监控和调试

**实现方式**:
- 前端使用单例模式创建全局WebSocket管理器
- 通过主题订阅机制实现数据隔离
- 不同模块订阅不同主题，共享同一连接

#### 1.2.2 主题隔离原则

**强制要求**: 所有数据推送必须基于主题订阅，未订阅的主题不推送数据。

**设计理由**:
- 减少不必要的数据传输
- 降低客户端处理负担
- 实现模块间数据隔离
- 支持动态订阅管理

#### 1.2.3 自动恢复原则

**强制要求**: 连接断开后必须自动重连，并恢复之前的订阅状态。

**设计理由**:
- 提升用户体验，无需手动刷新
- 保证数据连续性
- 避免订阅状态丢失

### 1.3 适用场景

| 场景 | 数据类型 | 推送频率 | 主题示例 |
|------|----------|----------|----------|
| 设备状态监控 | 设备状态、位置、报警 | 100-500ms | `device.status.motor` |
| 波形数据采集 | 实时电流、电压、磁场 | 10-100ms | `waveform.ammeter` |
| 实验进度跟踪 | 实验步骤、进度百分比 | 1-5s | `experiment.progress` |
| 报警事件通知 | 报警代码、级别、消息 | 实时推送 | `alarm.device` |
| 系统日志推送 | 操作日志、错误日志 | 实时推送 | `log.system` |

---

## 2. 核心概念

### 2.1 主题订阅机制

WebSocket采用主题订阅机制实现精细化数据推送。客户端订阅特定主题后，服务端仅推送该主题相关的数据。

**主题格式**: `<category>.<subcategory>.<entity>`

**主题树结构**:

```
根主题
├── device                    # 设备状态
│   ├── status
│   │   ├── all              # 所有设备状态
│   │   ├── motor            # 电机状态
│   │   ├── electromagnet    # 电磁铁状态
│   │   ├── temperature      # 温控系统状态
│   │   ├── piezo            # 压电陶瓷状态
│   │   └── ammeter          # 微电流计状态
│   └── control
│       └── *                # 设备控制响应
├── waveform                  # 波形数据
│   ├── all                  # 所有波形数据
│   └── ammeter
│       ├── channel0         # 微电流计通道0
│       └── channel1         # 微电流计通道1
├── alarm                     # 报警事件
│   ├── all                  # 所有报警
│   ├── device               # 设备报警
│   └── system               # 系统报警
├── experiment                # 实验进度
│   ├── progress             # 实验进度
│   └── step                 # 实验步骤
└── log                       # 系统日志
    ├── all                  # 所有日志
    ├── operation            # 操作日志
    └── error                # 错误日志
```

### 2.2 连接生命周期

```
┌─────────────┐
│ DISCONNECTED│
└──────┬──────┘
       │ connect()
       ▼
┌─────────────┐
│ CONNECTING  │
└──────┬──────┘
       │ onopen
       ▼
┌─────────────┐      onclose      ┌──────────────┐
│  CONNECTED  │ ─────────────────> │ RECONNECTING │
└──────┬──────┘                    └──────┬───────┘
       │                                   │
       │ disconnect()                      │ 重连成功
       │                                   │
       ▼                                   ▼
┌─────────────┐                    ┌─────────────┐
│ DISCONNECTED│                    │  CONNECTED  │
└─────────────┘                    └─────────────┘
       ▲                                   │
       │                                   │ 重连失败达到最大次数
       │                                   │
       └───────────────────────────────────┘
```

### 2.3 消息类型

| 分类 | 消息类型 | 方向 | 说明 |
|------|----------|------|------|
| 设备状态 | `device_status` | 服务端→客户端 | 设备状态实时推送 |
| 设备状态 | `device_param` | 服务端→客户端 | 设备参数更新推送 |
| 波形数据 | `waveform_data` | 服务端→客户端 | 实时波形数据推送 |
| 报警事件 | `alarm_event` | 服务端→客户端 | 报警事件推送 |
| 报警事件 | `alarm_recovered` | 服务端→客户端 | 报警恢复通知 |
| 实验进度 | `experiment_progress` | 服务端→客户端 | 实验进度推送 |
| 心跳检测 | `ping` | 双向 | 心跳请求 |
| 心跳检测 | `pong` | 双向 | 心跳响应 |
| 订阅管理 | `subscribe` | 客户端→服务端 | 订阅主题请求 |
| 订阅管理 | `unsubscribe` | 客户端→服务端 | 取消订阅请求 |

---

## 3. 快速开始

### 3.1 前端连接示例

```typescript
import { WebSocketManager } from '@/utils/websocket/websocket-manager';

const wsManager = WebSocketManager.getInstance();

wsManager.on('statusChange', (event) => {
  console.log(`WebSocket状态变化: ${event.status}`);
});

await wsManager.connectUnified('ws://localhost:8000', {
  protocol: 'json',
  autoReconnect: true,
  initialTopics: ['device.status.all', 'alarm.all'],
});

const unsubscribe = wsManager.subscribe('device.status.motor', (message) => {
  console.log('电机状态:', message.data);
});
```

### 3.2 后端推送示例

```python
from backend.services.websocket.message_push_service import message_push_service

await message_push_service.push_device_status(
    device_id='motor_01',
    device_type='motor',
    status='ready',
    connected=True,
    simulation=False,
)
```

---

## 4. 技术依赖

| 依赖 | 版本 | 说明 |
|------|------|------|
| WebSocket | RFC 6455 | WebSocket协议标准 |
| FastAPI | 0.109+ | 后端Web框架 |
| Vue | 3.4+ | 前端框架 |
| TypeScript | 5.3+ | 前端类型系统 |
| @msgpack/msgpack | 3.0+ | MessagePack序列化库 |

---

## 5. 安全约束

- 所有WebSocket连接必须经过身份验证
- 敏感数据传输必须加密
- 连接超时必须自动断开
- 生产环境必须使用WSS协议

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v2.0.0 | 2026-03-28 | Agent | 文档拆分为四个独立文件，新增全局连接复用规范、主题订阅管理、自动重连机制、消息格式统一规范、前后端完整示例、性能优化与监控、安全规范 |
| v1.0.0 | 2026-03-15 | Agent | 初始版本，完整的消息格式定义 |
