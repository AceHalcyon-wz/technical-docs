# WebSocket 实时数据同步机制

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#通信协议 #WebSocket #后端推送 #性能优化 #反压控制 #安全规范 #故障排除
- 关联模块：[WebSocket协议概述](./README.md)、[连接管理](./connection-management.md)、[消息协议](./message-protocol.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发


**文件名**: real-time-sync.md  
**路径**: docs/technical-docs/06-communication-protocol/websocket/real-time-sync.md  
**功能**: 后端WebSocket推送、性能优化与监控、安全规范详细说明  
**关键词**: 后端推送, 性能优化, 反压控制, 安全规范, 故障排除  
**作者**: Agent  
**创建日期**: 2026-03-28  
**最后更新**: 2026-03-28  
**版本**: v2.0  

---

## 目录

- [1. 后端WebSocket推送完整示例](#1-后端websocket推送完整示例)
- [2. 性能优化与监控](#2-性能优化与监控)
- [3. 安全规范](#3-安全规范)

---

## 1. 后端WebSocket推送完整示例

[返回目录](#目录)

### 1.1 连接管理器实现

#### 1.1.1 连接管理器代码

```python
"""
文件名: connection_manager.py
路径: backend/websocket/connection_manager.py
功能: WebSocket连接管理器，管理所有客户端连接和订阅
作者: Agent
创建日期: 2026-03-28
依赖: FastAPI 0.109+, Pydantic 2.5+
安全约束: 所有连接必须经过身份验证，连接超时必须自动断开
"""

import asyncio
import logging
import time
from collections import defaultdict
from typing import Dict, Set, Optional, Any
from fastapi import WebSocket, WebSocketDisconnect

logger = logging.getLogger(__name__)


class ConnectionManager:
    """
    WebSocket连接管理器。
    
    管理所有客户端连接、订阅关系、消息推送。
    支持主题订阅机制，实现精细化消息推送。
    """
    
    def __init__(self) -> None:
        """初始化连接管理器。"""
        self.active_connections: Dict[str, WebSocket] = {}
        self.subscriptions: Dict[str, Set[str]] = defaultdict(set)
        self.client_subscriptions: Dict[str, Set[str]] = defaultdict(set)
        self.connection_info: Dict[str, Dict[str, Any]] = {}
        self.heartbeat_interval = 10
        self.heartbeat_timeout = 30
        self.message_queue_size = 100
        self.high_watermark = 0.8
        self.low_watermark = 0.5
    
    async def connect(self, websocket: WebSocket, client_id: str) -> None:
        """
        建立WebSocket连接。
        
        Args:
            websocket: WebSocket连接对象
            client_id: 客户端唯一标识
        """
        await websocket.accept()
        
        self.active_connections[client_id] = websocket
        self.connection_info[client_id] = {
            "connected_at": time.time(),
            "last_message_time": time.time(),
            "messages_sent": 0,
            "messages_received": 0,
        }
        
        logger.info(
            f"[ConnectionManager] 客户端连接: {client_id}, "
            f"当前连接数: {len(self.active_connections)}"
        )
        
        asyncio.create_task(self._heartbeat_monitor(client_id))
    
    async def disconnect(self, client_id: str) -> None:
        """
        断开WebSocket连接。
        
        Args:
            client_id: 客户端唯一标识
        """
        if client_id in self.active_connections:
            del self.active_connections[client_id]
        
        if client_id in self.client_subscriptions:
            topics = self.client_subscriptions[client_id]
            for topic in topics:
                if topic in self.subscriptions:
                    self.subscriptions[topic].discard(client_id)
            del self.client_subscriptions[client_id]
        
        if client_id in self.connection_info:
            del self.connection_info[client_id]
        
        logger.info(
            f"[ConnectionManager] 客户端断开: {client_id}, "
            f"当前连接数: {len(self.active_connections)}"
        )
    
    async def subscribe(self, client_id: str, topic: str) -> None:
        """
        订阅主题。
        
        Args:
            client_id: 客户端唯一标识
            topic: 主题名称
        """
        self.subscriptions[topic].add(client_id)
        self.client_subscriptions[client_id].add(topic)
        
        logger.info(f"[ConnectionManager] 客户端 {client_id} 订阅主题: {topic}")
        
        await self.send_to_client(client_id, {
            "type": "subscription_confirmed",
            "topic": topic,
            "timestamp": self._get_timestamp(),
        })
    
    async def unsubscribe(self, client_id: str, topic: str) -> None:
        """
        取消订阅主题。
        
        Args:
            client_id: 客户端唯一标识
            topic: 主题名称
        """
        if topic in self.subscriptions:
            self.subscriptions[topic].discard(client_id)
        
        if client_id in self.client_subscriptions:
            self.client_subscriptions[client_id].discard(topic)
        
        logger.info(f"[ConnectionManager] 客户端 {client_id} 取消订阅主题: {topic}")
        
        await self.send_to_client(client_id, {
            "type": "unsubscription_confirmed",
            "topic": topic,
            "timestamp": self._get_timestamp(),
        })
    
    async def batch_subscribe(self, client_id: str, topics: list[str]) -> None:
        """
        批量订阅主题。
        
        Args:
            client_id: 客户端唯一标识
            topics: 主题列表
        """
        for topic in topics:
            self.subscriptions[topic].add(client_id)
            self.client_subscriptions[client_id].add(topic)
        
        logger.info(
            f"[ConnectionManager] 客户端 {client_id} 批量订阅主题: {topics}"
        )
        
        await self.send_to_client(client_id, {
            "type": "subscription_confirmed",
            "topics": topics,
            "timestamp": self._get_timestamp(),
        })
    
    async def send_to_client(self, client_id: str, message: Dict[str, Any]) -> bool:
        """
        发送消息给指定客户端。
        
        Args:
            client_id: 客户端唯一标识
            message: 消息内容
        
        Returns:
            bool: 发送是否成功
        """
        websocket = self.active_connections.get(client_id)
        
        if not websocket:
            logger.warning(f"[ConnectionManager] 客户端 {client_id} 不存在")
            return False
        
        try:
            await websocket.send_json(message)
            
            if client_id in self.connection_info:
                self.connection_info[client_id]["messages_sent"] += 1
                self.connection_info[client_id]["last_message_time"] = time.time()
            
            return True
            
        except Exception as e:
            logger.error(f"[ConnectionManager] 发送消息失败: {e}")
            await self.disconnect(client_id)
            return False
    
    async def broadcast_to_topic(self, topic: str, message: Dict[str, Any]) -> int:
        """
        向订阅了指定主题的所有客户端广播消息。
        
        Args:
            topic: 主题名称
            message: 消息内容
        
        Returns:
            int: 成功发送的客户端数量
        """
        client_ids = self.subscriptions.get(topic, set())
        
        if not client_ids:
            return 0
        
        success_count = 0
        
        for client_id in client_ids.copy():
            if await self.send_to_client(client_id, message):
                success_count += 1
        
        logger.debug(
            f"[ConnectionManager] 广播消息到主题 {topic}, "
            f"成功: {success_count}/{len(client_ids)}"
        )
        
        return success_count
    
    async def broadcast_all(self, message: Dict[str, Any]) -> int:
        """
        向所有客户端广播消息。
        
        Args:
            message: 消息内容
        
        Returns:
            int: 成功发送的客户端数量
        """
        success_count = 0
        
        for client_id in list(self.active_connections.keys()):
            if await self.send_to_client(client_id, message):
                success_count += 1
        
        return success_count
    
    async def _heartbeat_monitor(self, client_id: str) -> None:
        """
        心跳监控任务。
        
        Args:
            client_id: 客户端唯一标识
        """
        while client_id in self.active_connections:
            await asyncio.sleep(self.heartbeat_interval)
            
            if client_id not in self.connection_info:
                break
            
            time_since_last_msg = (
                time.time() - self.connection_info[client_id]["last_message_time"]
            )
            
            if time_since_last_msg > self.heartbeat_timeout:
                logger.warning(f"[ConnectionManager] 客户端 {client_id} 心跳超时")
                await self.disconnect(client_id)
                break
            
            await self.send_to_client(client_id, {
                "type": "ping",
                "timestamp": self._get_timestamp(),
            })
    
    def _get_timestamp(self) -> str:
        """获取当前时间戳（ISO 8601格式）。"""
        from datetime import datetime, timezone
        return datetime.now(timezone.utc).isoformat()
    
    def get_connection_count(self) -> int:
        """获取当前连接数。"""
        return len(self.active_connections)
    
    def get_subscription_count(self, topic: str) -> int:
        """获取指定主题的订阅者数量。"""
        return len(self.subscriptions.get(topic, set()))


connection_manager = ConnectionManager()
```

### 1.2 主题订阅管理

#### 1.2.1 WebSocket端点实现

```python
"""
文件名: websocket_endpoint.py
路径: backend/api/v1/websocket.py
功能: WebSocket端点实现，处理连接、订阅、消息
作者: Agent
创建日期: 2026-03-28
依赖: FastAPI 0.109+
安全约束: 所有连接必须经过身份验证，消息必须校验格式
"""

import json
import logging
from typing import Optional
from fastapi import APIRouter, WebSocket, WebSocketDisconnect, Query
from pydantic import ValidationError

from backend.websocket.connection_manager import connection_manager
from backend.core.security import verify_websocket_token

logger = logging.getLogger(__name__)

router = APIRouter()


@router.websocket("/ws")
async def websocket_endpoint(
    websocket: WebSocket,
    token: Optional[str] = Query(None),
    protocol: str = Query("json"),
    ack: bool = Query(False),
):
    """
    统一WebSocket端点。
    
    Args:
        websocket: WebSocket连接对象
        token: 身份验证令牌
        protocol: 协议类型（json/msgpack）
        ack: 是否启用消息确认
    """
    if not token or not verify_websocket_token(token):
        await websocket.close(code=4001, reason="Unauthorized")
        return
    
    client_id = f"client_{id(websocket)}"
    
    await connection_manager.connect(websocket, client_id)
    
    try:
        while True:
            data = await websocket.receive_text()
            
            if client_id in connection_manager.connection_info:
                connection_manager.connection_info[client_id]["messages_received"] += 1
            
            try:
                message_data = json.loads(data)
            except json.JSONDecodeError as e:
                logger.error(f"[WebSocket] 消息解析失败: {e}")
                await connection_manager.send_to_client(client_id, {
                    "type": "error",
                    "message": "Invalid message format",
                    "timestamp": connection_manager._get_timestamp(),
                })
                continue
            
            await handle_message(client_id, message_data)
            
    except WebSocketDisconnect:
        logger.info(f"[WebSocket] 客户端主动断开: {client_id}")
    except Exception as e:
        logger.error(f"[WebSocket] 连接异常: {e}")
    finally:
        await connection_manager.disconnect(client_id)


async def handle_message(client_id: str, message_data: dict) -> None:
    """
    处理WebSocket消息。
    
    Args:
        client_id: 客户端唯一标识
        message_data: 消息数据
    """
    message_type = message_data.get("type")
    
    if message_type == "pong":
        logger.debug(f"[WebSocket] 收到客户端 {client_id} 的pong响应")
        return
    
    if message_type == "subscribe":
        topic = message_data.get("topic")
        if topic:
            await connection_manager.subscribe(client_id, topic)
        return
    
    if message_type == "unsubscribe":
        topic = message_data.get("topic")
        if topic:
            await connection_manager.unsubscribe(client_id, topic)
        return
    
    if message_type == "batch_subscribe":
        topics = message_data.get("data", {}).get("topics", [])
        if topics:
            await connection_manager.batch_subscribe(client_id, topics)
        return
    
    logger.warning(f"[WebSocket] 未知消息类型: {message_type}")
```

### 1.3 消息推送服务

#### 1.3.1 消息推送服务实现

```python
"""
文件名: message_push_service.py
路径: backend/services/websocket/message_push_service.py
功能: WebSocket消息推送服务，封装消息推送逻辑
作者: Agent
创建日期: 2026-03-28
依赖: FastAPI 0.109+, Pydantic 2.5+
安全约束: 所有推送消息必须包含时间戳，敏感数据必须脱敏
"""

import logging
import uuid
from datetime import datetime, timezone
from typing import Dict, Any, Optional, List

from backend.websocket.connection_manager import connection_manager

logger = logging.getLogger(__name__)


class MessagePushService:
    """
    WebSocket消息推送服务。
    
    封装各类消息的推送逻辑，提供统一的推送接口。
    """
    
    @staticmethod
    def _get_timestamp() -> str:
        """获取当前时间戳（ISO 8601格式）。"""
        return datetime.now(timezone.utc).isoformat()
    
    @staticmethod
    def _generate_message_id() -> str:
        """生成消息ID。"""
        return f"msg_{uuid.uuid4().hex[:12]}"
    
    async def push_device_status(
        self,
        device_id: str,
        device_type: str,
        status: str,
        connected: bool,
        simulation: bool,
        parameters: Optional[Dict[str, Any]] = None,
        alarm_code: Optional[int] = None,
        alarm_message: Optional[str] = None,
    ) -> int:
        """
        推送设备状态消息。
        
        Args:
            device_id: 设备ID
            device_type: 设备类型
            status: 设备状态
            connected: 是否连接
            simulation: 是否仿真模式
            parameters: 设备参数
            alarm_code: 报警代码
            alarm_message: 报警信息
        
        Returns:
            int: 成功推送的客户端数量
        """
        topic = f"device.status.{device_type}"
        
        message = {
            "type": "device_status",
            "topic": topic,
            "timestamp": self._get_timestamp(),
            "message_id": self._generate_message_id(),
            "data": {
                "device_id": device_id,
                "device_type": device_type,
                "status": status,
                "connected": connected,
                "simulation": simulation,
                "parameters": parameters or {},
                "alarm_code": alarm_code or 0,
                "alarm_message": alarm_message or "",
            },
        }
        
        success_count = await connection_manager.broadcast_to_topic(topic, message)
        await connection_manager.broadcast_to_topic("device.status.all", message)
        
        logger.debug(
            f"[MessagePushService] 推送设备状态: {device_id}, 成功: {success_count}"
        )
        
        return success_count
    
    async def push_waveform_data(
        self,
        device_id: str,
        device_type: str,
        sample_rate: float,
        data_points: List[Dict[str, Any]],
        channel: Optional[int] = None,
    ) -> int:
        """
        推送波形数据消息。
        
        Args:
            device_id: 设备ID
            device_type: 设备类型
            sample_rate: 采样率
            data_points: 数据点列表
            channel: 通道号（可选）
        
        Returns:
            int: 成功推送的客户端数量
        """
        topic = f"waveform.{device_type}"
        if channel is not None:
            topic += f".channel{channel}"
        
        message = {
            "type": "waveform_data",
            "topic": topic,
            "timestamp": self._get_timestamp(),
            "message_id": self._generate_message_id(),
            "data": {
                "device_id": device_id,
                "device_type": device_type,
                "sample_rate": sample_rate,
                "data_points": data_points,
            },
        }
        
        success_count = await connection_manager.broadcast_to_topic(topic, message)
        
        logger.debug(
            f"[MessagePushService] 推送波形数据: {device_id}, "
            f"数据点数: {len(data_points)}, 成功: {success_count}"
        )
        
        return success_count
    
    async def push_alarm_event(
        self,
        device_id: str,
        device_type: str,
        alarm_level: str,
        alarm_code: str,
        alarm_message: str,
        recoverable: bool,
        suggested_action: Optional[str] = None,
    ) -> int:
        """
        推送报警事件消息。
        
        Args:
            device_id: 设备ID
            device_type: 设备类型
            alarm_level: 报警级别
            alarm_code: 报警代码
            alarm_message: 报警信息
            recoverable: 是否可恢复
            suggested_action: 建议操作
        
        Returns:
            int: 成功推送的客户端数量
        """
        topic = f"alarm.device.{device_type}"
        
        message = {
            "type": "alarm_event",
            "topic": topic,
            "timestamp": self._get_timestamp(),
            "message_id": self._generate_message_id(),
            "data": {
                "device_id": device_id,
                "device_type": device_type,
                "alarm_level": alarm_level,
                "alarm_code": alarm_code,
                "alarm_message": alarm_message,
                "alarm_time": self._get_timestamp(),
                "recoverable": recoverable,
                "suggested_action": suggested_action,
            },
        }
        
        success_count = await connection_manager.broadcast_to_topic(topic, message)
        await connection_manager.broadcast_to_topic("alarm.all", message)
        
        logger.warning(
            f"[MessagePushService] 推送报警事件: {device_id}, "
            f"级别: {alarm_level}, 代码: {alarm_code}, 成功: {success_count}"
        )
        
        return success_count
    
    async def push_experiment_progress(
        self,
        experiment_id: int,
        experiment_name: str,
        progress: float,
        current_step: int,
        total_steps: int,
        elapsed_time: float,
        estimated_remaining: float,
        status: str,
        current_step_description: Optional[str] = None,
    ) -> int:
        """
        推送实验进度消息。
        
        Args:
            experiment_id: 实验ID
            experiment_name: 实验名称
            progress: 进度百分比
            current_step: 当前步骤
            total_steps: 总步骤数
            elapsed_time: 已用时间
            estimated_remaining: 预计剩余时间
            status: 实验状态
            current_step_description: 当前步骤描述
        
        Returns:
            int: 成功推送的客户端数量
        """
        topic = "experiment.progress"
        
        message = {
            "type": "experiment_progress",
            "topic": topic,
            "timestamp": self._get_timestamp(),
            "message_id": self._generate_message_id(),
            "data": {
                "experiment_id": experiment_id,
                "experiment_name": experiment_name,
                "progress": progress,
                "current_step": current_step,
                "total_steps": total_steps,
                "elapsed_time": elapsed_time,
                "estimated_remaining": estimated_remaining,
                "status": status,
                "current_step_description": current_step_description,
            },
        }
        
        success_count = await connection_manager.broadcast_to_topic(topic, message)
        
        logger.debug(
            f"[MessagePushService] 推送实验进度: {experiment_id}, "
            f"进度: {progress:.2%}, 成功: {success_count}"
        )
        
        return success_count


message_push_service = MessagePushService()
```

### 1.4 设备状态推送

#### 1.4.1 设备状态推送任务

```python
"""
文件名: device_status_pusher.py
路径: backend/services/websocket/device_status_pusher.py
功能: 设备状态定时推送任务
作者: Agent
创建日期: 2026-03-28
依赖: FastAPI 0.109+, asyncio
安全约束: 推送频率必须受控，避免过度推送
"""

import asyncio
import logging
from typing import Dict, Any

from backend.services.websocket.message_push_service import message_push_service

logger = logging.getLogger(__name__)


class DeviceStatusPusher:
    """
    设备状态定时推送器。
    
    定时采集设备状态并推送到WebSocket客户端。
    """
    
    def __init__(self, interval: float = 0.1) -> None:
        """
        初始化设备状态推送器。
        
        Args:
            interval: 推送间隔（秒），默认0.1秒（100ms）
        """
        self.interval = interval
        self._running = False
        self._task = None
    
    async def start(self) -> None:
        """启动推送任务。"""
        if self._running:
            logger.warning("[DeviceStatusPusher] 推送任务已在运行")
            return
        
        self._running = True
        self._task = asyncio.create_task(self._push_loop())
        
        logger.info(f"[DeviceStatusPusher] 推送任务已启动，间隔: {self.interval}s")
    
    async def stop(self) -> None:
        """停止推送任务。"""
        self._running = False
        
        if self._task:
            self._task.cancel()
            try:
                await self._task
            except asyncio.CancelledError:
                pass
        
        logger.info("[DeviceStatusPusher] 推送任务已停止")
    
    async def _push_loop(self) -> None:
        """推送循环。"""
        while self._running:
            try:
                await self._push_all_device_status()
                await asyncio.sleep(self.interval)
            except asyncio.CancelledError:
                break
            except Exception as e:
                logger.error(f"[DeviceStatusPusher] 推送异常: {e}")
                await asyncio.sleep(1)
    
    async def _push_all_device_status(self) -> None:
        """推送所有设备状态。"""
        # 这里应该调用设备管理器获取所有设备状态
        # 示例代码，实际实现需要根据项目结构调整
        pass


device_status_pusher = DeviceStatusPusher()
```

### 1.5 报警事件推送

#### 1.5.1 报警事件推送集成

```python
"""
文件名: alarm_pusher.py
路径: backend/services/websocket/alarm_pusher.py
功能: 报警事件推送集成
作者: Agent
创建日期: 2026-03-28
依赖: FastAPI 0.109+
安全约束: 报警事件必须实时推送，不可延迟
"""

import logging
from typing import Optional

from backend.services.websocket.message_push_service import message_push_service

logger = logging.getLogger(__name__)


class AlarmPusher:
    """
    报警事件推送器。
    
    实时推送设备报警事件到WebSocket客户端。
    """
    
    async def push_device_alarm(
        self,
        device_id: str,
        device_type: str,
        alarm_code: str,
        alarm_message: str,
        alarm_level: str = "warning",
        recoverable: bool = True,
        suggested_action: Optional[str] = None,
    ) -> int:
        """
        推送设备报警事件。
        
        Args:
            device_id: 设备ID
            device_type: 设备类型
            alarm_code: 报警代码
            alarm_message: 报警信息
            alarm_level: 报警级别（info/warning/error/critical）
            recoverable: 是否可恢复
            suggested_action: 建议操作
        
        Returns:
            int: 成功推送的客户端数量
        """
        logger.warning(
            f"[AlarmPusher] 设备报警: {device_id}, "
            f"级别: {alarm_level}, 代码: {alarm_code}, 信息: {alarm_message}"
        )
        
        return await message_push_service.push_alarm_event(
            device_id=device_id,
            device_type=device_type,
            alarm_level=alarm_level,
            alarm_code=alarm_code,
            alarm_message=alarm_message,
            recoverable=recoverable,
            suggested_action=suggested_action,
        )
    
    async def push_system_alarm(
        self,
        alarm_code: str,
        alarm_message: str,
        alarm_level: str = "error",
        recoverable: bool = False,
        suggested_action: Optional[str] = None,
    ) -> int:
        """
        推送系统报警事件。
        
        Args:
            alarm_code: 报警代码
            alarm_message: 报警信息
            alarm_level: 报警级别
            recoverable: 是否可恢复
            suggested_action: 建议操作
        
        Returns:
            int: 成功推送的客户端数量
        """
        logger.error(
            f"[AlarmPusher] 系统报警: "
            f"级别: {alarm_level}, 代码: {alarm_code}, 信息: {alarm_message}"
        )
        
        return await message_push_service.push_alarm_event(
            device_id="system",
            device_type="system",
            alarm_level=alarm_level,
            alarm_code=alarm_code,
            alarm_message=alarm_message,
            recoverable=recoverable,
            suggested_action=suggested_action,
        )


alarm_pusher = AlarmPusher()
```

---

## 2. 性能优化与监控

[返回目录](#目录)

### 2.1 反压控制机制

#### 2.1.1 反压控制实现

```python
"""
文件名: backpressure_controller.py
路径: backend/websocket/backpressure_controller.py
功能: WebSocket反压控制器，防止客户端缓冲区溢出
作者: Agent
创建日期: 2026-03-28
依赖: asyncio
安全约束: 队列使用率超过阈值必须触发节流，避免消息丢失
"""

import asyncio
import logging
from collections import deque
from typing import Deque, Dict, Any, Optional

logger = logging.getLogger(__name__)


class BackpressureController:
    """
    反压控制器。
    
    监控消息队列使用率，超过阈值时触发节流机制。
    """
    
    def __init__(
        self,
        max_queue_size: int = 100,
        high_watermark: float = 0.8,
        low_watermark: float = 0.5,
    ) -> None:
        """
        初始化反压控制器。
        
        Args:
            max_queue_size: 队列最大容量
            high_watermark: 高水位线（触发节流）
            low_watermark: 低水位线（恢复正常）
        """
        self.max_queue_size = max_queue_size
        self.high_watermark = high_watermark
        self.low_watermark = low_watermark
        
        self.message_queue: Deque[Dict[str, Any]] = deque(maxlen=max_queue_size)
        self.is_throttled = False
        self.messages_dropped = 0
        self.messages_sent = 0
    
    async def enqueue(self, message: Dict[str, Any]) -> bool:
        """
        消息入队。
        
        Args:
            message: 消息内容
        
        Returns:
            bool: 是否成功入队
        """
        queue_usage = len(self.message_queue) / self.max_queue_size
        
        if queue_usage >= self.high_watermark and not self.is_throttled:
            self.is_throttled = True
            logger.warning(
                f"[BackpressureController] 队列使用率 {queue_usage:.2%} "
                f"超过高水位线 {self.high_watermark:.2%}，启动节流"
            )
        
        if len(self.message_queue) >= self.max_queue_size:
            self.messages_dropped += 1
            logger.warning(f"[BackpressureController] 队列已满，丢弃消息")
            return False
        
        self.message_queue.append(message)
        return True
    
    async def dequeue(self) -> Optional[Dict[str, Any]]:
        """
        消息出队。
        
        Returns:
            Optional[Dict[str, Any]]: 消息内容，队列为空时返回None
        """
        if not self.message_queue:
            return None
        
        message = self.message_queue.popleft()
        self.messages_sent += 1
        
        queue_usage = len(self.message_queue) / self.max_queue_size
        
        if queue_usage <= self.low_watermark and self.is_throttled:
            self.is_throttled = False
            logger.info(
                f"[BackpressureController] 队列使用率 {queue_usage:.2%} "
                f"低于低水位线 {self.low_watermark:.2%}，恢复正常"
            )
        
        return message
    
    def get_status(self) -> Dict[str, Any]:
        """
        获取反压状态。
        
        Returns:
            Dict[str, Any]: 反压状态信息
        """
        queue_usage = len(self.message_queue) / self.max_queue_size
        
        return {
            "queue_usage": queue_usage,
            "is_throttled": self.is_throttled,
            "queue_size": self.max_queue_size,
            "queued_messages": len(self.message_queue),
            "total_messages_sent": self.messages_sent,
            "total_messages_dropped": self.messages_dropped,
        }
```

### 2.2 性能监控指标

#### 2.2.1 性能监控实现

```python
"""
文件名: performance_monitor.py
路径: backend/websocket/performance_monitor.py
功能: WebSocket性能监控
作者: Agent
创建日期: 2026-03-28
依赖: asyncio
安全约束: 监控数据必须脱敏，不可泄露敏感信息
"""

import asyncio
import logging
import time
from typing import Dict, Any, List
from collections import defaultdict

logger = logging.getLogger(__name__)


class PerformanceMonitor:
    """
    WebSocket性能监控器。
    
    收集和统计WebSocket性能指标。
    """
    
    def __init__(self) -> None:
        """初始化性能监控器。"""
        self.message_counts: Dict[str, int] = defaultdict(int)
        self.message_sizes: Dict[str, List[int]] = defaultdict(list)
        self.message_latencies: Dict[str, List[float]] = defaultdict(list)
        self.error_counts: Dict[str, int] = defaultdict(int)
        
        self._start_time = time.time()
    
    def record_message_sent(self, client_id: str, message_size: int) -> None:
        """
        记录消息发送。
        
        Args:
            client_id: 客户端ID
            message_size: 消息大小（字节）
        """
        self.message_counts[client_id] += 1
        self.message_sizes[client_id].append(message_size)
    
    def record_message_latency(self, client_id: str, latency: float) -> None:
        """
        记录消息延迟。
        
        Args:
            client_id: 客户端ID
            latency: 延迟时间（秒）
        """
        self.message_latencies[client_id].append(latency)
    
    def record_error(self, client_id: str) -> None:
        """
        记录错误。
        
        Args:
            client_id: 客户端ID
        """
        self.error_counts[client_id] += 1
    
    def get_statistics(self) -> Dict[str, Any]:
        """
        获取统计信息。
        
        Returns:
            Dict[str, Any]: 统计信息
        """
        total_messages = sum(self.message_counts.values())
        total_errors = sum(self.error_counts.values())
        
        avg_latencies = {}
        for client_id, latencies in self.message_latencies.items():
            if latencies:
                avg_latencies[client_id] = sum(latencies) / len(latencies)
        
        avg_sizes = {}
        for client_id, sizes in self.message_sizes.items():
            if sizes:
                avg_sizes[client_id] = sum(sizes) / len(sizes)
        
        return {
            "uptime": time.time() - self._start_time,
            "total_messages": total_messages,
            "total_errors": total_errors,
            "client_count": len(self.message_counts),
            "average_latencies": avg_latencies,
            "average_message_sizes": avg_sizes,
        }
    
    def reset(self) -> None:
        """重置统计数据。"""
        self.message_counts.clear()
        self.message_sizes.clear()
        self.message_latencies.clear()
        self.error_counts.clear()
        self._start_time = time.time()


performance_monitor = PerformanceMonitor()
```

### 2.3 故障排除指南

#### 2.3.1 常见问题诊断

##### 1. 连接失败

**症状**: 无法建立WebSocket连接

**排查步骤**:
1. 检查服务端是否启动
2. 确认端点路径正确
3. 检查防火墙设置
4. 查看浏览器控制台错误

**解决方案**:
```typescript
// 检查连接状态
const ws = new WebSocket(url);
ws.onerror = (error) => {
  console.error('Connection error:', error);
};
```

##### 2. 频繁断开重连

**症状**: 连接不稳定，频繁断开

**排查步骤**:
1. 检查网络稳定性
2. 确认心跳响应正常
3. 查看服务端日志
4. 检查反压状态

**解决方案**:
```typescript
// 增加心跳超时时间
const wsManager = WebSocketManager.getInstance();
await wsManager.connectUnified('ws://localhost:8000', {
  heartbeatInterval: 15000,  // 15秒
  heartbeatTimeout: 45000,   // 45秒
});
```

##### 3. 消息丢失

**症状**: 部分消息未收到

**排查步骤**:
1. 检查是否触发反压
2. 确认订阅了正确的主题
3. 查看丢弃消息统计

**解决方案**:
```typescript
// 监听反压警告
wsManager.on('backpressure_warning', (data) => {
  console.warn('Backpressure detected:', data);
  // 降低处理频率或启用消息确认
});
```

##### 4. 高延迟

**症状**: 消息接收延迟明显

**排查步骤**:
1. 检查网络延迟
2. 确认服务端负载
3. 查看队列积压情况

**解决方案**:
```typescript
// 使用MessagePack协议减少传输时间
await wsManager.connectUnified('ws://localhost:8000', {
  protocol: 'msgpack',
});
```

#### 2.3.2 性能监控命令

```python
# 查看连接统计
connection_count = connection_manager.get_connection_count()
print(f"当前连接数: {connection_count}")

# 查看主题订阅统计
topic = "device.status.motor"
subscription_count = connection_manager.get_subscription_count(topic)
print(f"主题 {topic} 订阅者数: {subscription_count}")

# 查看性能统计
stats = performance_monitor.get_statistics()
print(f"总消息数: {stats['total_messages']}")
print(f"总错误数: {stats['total_errors']}")
print(f"平均延迟: {stats['average_latencies']}")
```

---

## 3. 安全规范

[返回目录](#目录)

### 3.1 身份验证

#### 3.1.1 连接时身份验证

**强制要求**: 所有WebSocket连接必须经过身份验证。

**实现方式**:
```python
from backend.core.security import verify_websocket_token

@router.websocket("/ws")
async def websocket_endpoint(
    websocket: WebSocket,
    token: Optional[str] = Query(None),
):
    # 验证身份令牌
    if not token or not verify_websocket_token(token):
        await websocket.close(code=4001, reason="Unauthorized")
        return
    
    # 身份验证通过，建立连接
    await connection_manager.connect(websocket, client_id)
```

#### 3.1.2 令牌验证实现

```python
"""
文件名: security.py
路径: backend/core/security.py
功能: WebSocket身份验证
"""

import jwt
from datetime import datetime, timedelta
from typing import Optional

SECRET_KEY = "your-secret-key"  # 实际项目中应从环境变量读取
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 60


def create_websocket_token(user_id: str) -> str:
    """
    创建WebSocket连接令牌。
    
    Args:
        user_id: 用户ID
    
    Returns:
        str: JWT令牌
    """
    expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    payload = {
        "sub": user_id,
        "exp": expire,
        "type": "websocket",
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)


def verify_websocket_token(token: str) -> Optional[str]:
    """
    验证WebSocket连接令牌。
    
    Args:
        token: JWT令牌
    
    Returns:
        Optional[str]: 用户ID，验证失败返回None
    """
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        if payload.get("type") != "websocket":
            return None
        return payload.get("sub")
    except jwt.ExpiredSignatureError:
        return None
    except jwt.InvalidTokenError:
        return None
```

### 3.2 数据加密

#### 3.2.1 传输层加密

**强制要求**: 生产环境必须使用WSS（WebSocket Secure）协议。

**配置方式**:
```nginx
# Nginx反向代理配置
server {
    listen 443 ssl;
    server_name example.com;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    location /ws {
        proxy_pass http://localhost:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

#### 3.2.2 敏感数据脱敏

**强制要求**: 日志中必须脱敏处理敏感信息。

**实现方式**:
```python
import re

def sanitize_message(message: dict) -> dict:
    """
    脱敏处理消息中的敏感信息。
    
    Args:
        message: 原始消息
    
    Returns:
        dict: 脱敏后的消息
    """
    sensitive_fields = ["password", "token", "api_key", "secret"]
    
    sanitized = message.copy()
    
    for field in sensitive_fields:
        if field in sanitized.get("data", {}):
            sanitized["data"][field] = "***REDACTED***"
    
    return sanitized
```

### 3.3 访问控制

#### 3.3.1 主题访问控制

**强制要求**: 用户只能订阅有权限访问的主题。

**实现方式**:
```python
from typing import Set

# 用户权限配置
USER_PERMISSIONS = {
    "user_001": {
        "device.status.motor",
        "device.status.temperature",
        "alarm.all",
    },
    "user_002": {
        "device.status.all",
        "waveform.all",
        "alarm.all",
        "experiment.progress",
    },
}


def check_topic_permission(user_id: str, topic: str) -> bool:
    """
    检查用户是否有权限访问指定主题。
    
    Args:
        user_id: 用户ID
        topic: 主题名称
    
    Returns:
        bool: 是否有权限
    """
    permissions = USER_PERMISSIONS.get(user_id, set())
    return topic in permissions or "all" in permissions


async def subscribe_with_permission_check(
    client_id: str,
    user_id: str,
    topic: str,
) -> bool:
    """
    订阅主题（带权限检查）。
    
    Args:
        client_id: 客户端ID
        user_id: 用户ID
        topic: 主题名称
    
    Returns:
        bool: 是否订阅成功
    """
    if not check_topic_permission(user_id, topic):
        logger.warning(f"[WebSocket] 用户 {user_id} 无权限访问主题 {topic}")
        return False
    
    await connection_manager.subscribe(client_id, topic)
    return True
```

#### 3.3.2 速率限制

**强制要求**: 限制客户端消息发送频率，防止滥用。

**实现方式**:
```python
import time
from collections import defaultdict

# 速率限制配置
RATE_LIMITS = {
    "messages_per_second": 10,
    "messages_per_minute": 100,
}


class RateLimiter:
    """速率限制器。"""
    
    def __init__(self) -> None:
        self.message_times: dict[str, list[float]] = defaultdict(list)
    
    def check_rate_limit(self, client_id: str) -> bool:
        """
        检查是否超过速率限制。
        
        Args:
            client_id: 客户端ID
        
        Returns:
            bool: 是否允许发送
        """
        current_time = time.time()
        
        # 清理过期记录
        self.message_times[client_id] = [
            t for t in self.message_times[client_id]
            if current_time - t < 60
        ]
        
        # 检查每秒限制
        recent_messages = [
            t for t in self.message_times[client_id]
            if current_time - t < 1
        ]
        if len(recent_messages) >= RATE_LIMITS["messages_per_second"]:
            return False
        
        # 检查每分钟限制
        if len(self.message_times[client_id]) >= RATE_LIMITS["messages_per_minute"]:
            return False
        
        # 记录消息时间
        self.message_times[client_id].append(current_time)
        return True


rate_limiter = RateLimiter()
```

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v2.0.0 | 2026-03-28 | Agent | 新增后端WebSocket推送完整示例、性能优化与监控、反压控制机制、安全规范、故障排除指南 |
| v1.0.0 | 2026-03-15 | Agent | 初始版本 |

---

## 导航

- [返回上级](../websocket-protocol.md)
- [返回索引](./README.md)
- [上一章：消息格式和通信协议](./message-protocol.md)
