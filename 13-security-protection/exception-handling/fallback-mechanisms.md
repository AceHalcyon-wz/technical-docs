<!--

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#异常处理 #兜底机制 #安全兜底 #故障恢复 #降级运行
- 关联模块：异常分类、安全防护体系、急停机制设计
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

文件名: fallback-mechanisms.md
路径: docs/technical-docs/13-security-protection/exception-handling/fallback-mechanisms.md
功能: 通信中断安全兜底与异常事件追溯详细说明
关键词: 通信中断, 重连机制, 状态锁止, 事件追溯, 根因分析
作者: Agent
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: v1.0.0
依赖: Python 3.11+, FastAPI 0.109+, Pydantic 2.5+
安全等级: 核心安全机制
-->

# 兜底机制

**版本**: v1.0.0  
**更新日期**: 2026-03-28  
**所属模块**: [异常分级处理模块](./README.md)

---

## 目录

- [通信中断安全兜底逻辑](#通信中断安全兜底逻辑)
  - [通信中断检测机制](#通信中断检测机制)
  - [重连机制](#重连机制)
  - [超时处理](#超时处理)
  - [状态锁止](#状态锁止)
  - [通信恢复流程](#通信恢复流程)
- [异常事件追溯机制](#异常事件追溯机制)
  - [异常日志规范](#异常日志规范)
  - [事件链追踪](#事件链追踪)
  - [根因分析](#根因分析)
  - [事件查询接口](#事件查询接口)
- [完整代码示例](#完整代码示例)

---

## 通信中断安全兜底逻辑

### 通信中断检测机制

通信中断检测机制实时监测通信状态，检测到中断时立即触发兜底逻辑。

```python
# backend/drivers/communication_monitor.py

from typing import Optional, Callable, Dict, Any
from enum import Enum
from datetime import datetime
from dataclasses import dataclass, field
from backend.utils.logger import get_logger

logger = get_logger(__name__)


class CommunicationStatus(Enum):
    """通信状态枚举"""
    NORMAL = "normal"
    DEGRADED = "degraded"
    INTERRUPTED = "interrupted"
    RECOVERING = "recovering"


@dataclass
class CommunicationMetrics:
    """通信指标数据类"""
    total_requests: int = 0
    success_requests: int = 0
    failed_requests: int = 0
    consecutive_failures: int = 0
    last_success_time: Optional[datetime] = None
    last_failure_time: Optional[datetime] = None
    avg_response_time_ms: float = 0.0
    max_response_time_ms: float = 0.0


class CommunicationMonitor:
    """
    通信状态监控器
    
    实时监测通信状态，检测通信中断并触发兜底逻辑。
    """
    
    MAX_CONSECUTIVE_FAILURES = 3
    MAX_COMMUNICATION_DELAY_MS = 1000.0
    FAILURE_RATE_THRESHOLD = 0.3
    DEGRADED_DELAY_THRESHOLD_MS = 500.0
    
    def __init__(self, device_id: str):
        self._device_id = device_id
        self._status = CommunicationStatus.NORMAL
        self._metrics = CommunicationMetrics()
        self._on_status_change_callbacks: list[Callable] = []
    
    def record_request(
        self, 
        success: bool, 
        response_time_ms: float
    ) -> CommunicationStatus:
        """
        记录请求结果
        
        Args:
            success: 请求是否成功
            response_time_ms: 响应时间（ms）
        
        Returns:
            CommunicationStatus: 当前通信状态
        """
        self._metrics.total_requests += 1
        
        if success:
            self._metrics.success_requests += 1
            self._metrics.consecutive_failures = 0
            self._metrics.last_success_time = datetime.now()
            self._update_response_time_stats(response_time_ms)
        else:
            self._metrics.failed_requests += 1
            self._metrics.consecutive_failures += 1
            self._metrics.last_failure_time = datetime.now()
        
        self._check_communication_status()
        
        return self._status
    
    def _update_response_time_stats(self, response_time_ms: float):
        """更新响应时间统计"""
        if self._metrics.avg_response_time_ms == 0:
            self._metrics.avg_response_time_ms = response_time_ms
        else:
            self._metrics.avg_response_time_ms = (
                self._metrics.avg_response_time_ms * 0.9 + 
                response_time_ms * 0.1
            )
        
        if response_time_ms > self._metrics.max_response_time_ms:
            self._metrics.max_response_time_ms = response_time_ms
    
    def _check_communication_status(self):
        """检查通信状态"""
        previous_status = self._status
        
        if self._is_interrupted():
            self._status = CommunicationStatus.INTERRUPTED
            self._on_status_changed(previous_status, self._status)
            return
        
        if self._is_degraded():
            self._status = CommunicationStatus.DEGRADED
            self._on_status_changed(previous_status, self._status)
            return
        
        self._status = CommunicationStatus.NORMAL
        if previous_status != self._status:
            self._on_status_changed(previous_status, self._status)
    
    def _is_interrupted(self) -> bool:
        """判定是否通信中断"""
        if self._metrics.consecutive_failures >= self.MAX_CONSECUTIVE_FAILURES:
            return True
        
        if self._metrics.total_requests >= 10:
            failure_rate = self._metrics.failed_requests / self._metrics.total_requests
            if failure_rate >= self.FAILURE_RATE_THRESHOLD:
                return True
        
        return False
    
    def _is_degraded(self) -> bool:
        """判定是否通信降级"""
        if self._metrics.avg_response_time_ms > self.DEGRADED_DELAY_THRESHOLD_MS:
            return True
        
        if self._metrics.max_response_time_ms > self.MAX_COMMUNICATION_DELAY_MS:
            return True
        
        return False
    
    def _on_status_changed(
        self, 
        old_status: CommunicationStatus, 
        new_status: CommunicationStatus
    ):
        """通信状态变更回调"""
        logger.warning(
            f"通信状态变更 | 设备: {self._device_id} | "
            f"旧状态: {old_status.value} | 新状态: {new_status.value}"
        )
        
        for callback in self._on_status_change_callbacks:
            try:
                callback(old_status, new_status, self._metrics)
            except Exception as e:
                logger.error(f"状态变更回调执行失败: {str(e)}", exc_info=True)
    
    def register_status_change_callback(self, callback: Callable):
        """注册状态变更回调"""
        self._on_status_change_callbacks.append(callback)
    
    def get_status(self) -> CommunicationStatus:
        """获取当前通信状态"""
        return self._status
    
    def get_metrics(self) -> CommunicationMetrics:
        """获取通信指标"""
        return self._metrics
    
    def reset_metrics(self):
        """重置通信指标"""
        self._metrics = CommunicationMetrics()
        self._status = CommunicationStatus.NORMAL
```

### 重连机制

重连机制在通信中断后自动尝试重新建立连接。

```python
# backend/drivers/reconnection_manager.py

from typing import Optional, Callable
from enum import Enum
from datetime import datetime
import time
import random
from backend.utils.logger import get_logger

logger = get_logger(__name__)


class ReconnectionStatus(Enum):
    """重连状态枚举"""
    IDLE = "idle"
    RECONNECTING = "reconnecting"
    SUCCESS = "success"
    FAILED = "failed"


class ReconnectionConfig:
    """重连配置"""
    
    MAX_RETRIES = 5
    INITIAL_DELAY_MS = 1000
    MAX_DELAY_MS = 30000
    BACKOFF_MULTIPLIER = 2.0
    JITTER_FACTOR = 0.1


class ReconnectionManager:
    """
    重连管理器
    
    实现指数退避重连机制，在通信中断后自动尝试重新建立连接。
    """
    
    def __init__(
        self, 
        device_id: str,
        connect_func: Callable[[], bool],
        on_reconnect_success: Optional[Callable] = None,
        on_reconnect_failed: Optional[Callable] = None
    ):
        """
        初始化重连管理器
        
        Args:
            device_id: 设备ID
            connect_func: 连接函数，返回连接结果
            on_reconnect_success: 重连成功回调
            on_reconnect_failed: 重连失败回调
        """
        self._device_id = device_id
        self._connect_func = connect_func
        self._on_reconnect_success = on_reconnect_success
        self._on_reconnect_failed = on_reconnect_failed
        
        self._status = ReconnectionStatus.IDLE
        self._retry_count = 0
        self._last_reconnect_time: Optional[datetime] = None
    
    def start_reconnection(self) -> bool:
        """
        启动重连流程
        
        Returns:
            bool: 重连是否成功
        """
        self._status = ReconnectionStatus.RECONNECTING
        self._retry_count = 0
        
        logger.info(f"开始重连流程 | 设备: {self._device_id}")
        
        while self._retry_count < ReconnectionConfig.MAX_RETRIES:
            self._retry_count += 1
            self._last_reconnect_time = datetime.now()
            
            delay_ms = self._calculate_delay()
            
            logger.info(
                f"重连尝试 {self._retry_count}/{ReconnectionConfig.MAX_RETRIES} | "
                f"设备: {self._device_id} | 延迟: {delay_ms}ms"
            )
            
            time.sleep(delay_ms / 1000.0)
            
            try:
                if self._connect_func():
                    self._status = ReconnectionStatus.SUCCESS
                    logger.info(f"重连成功 | 设备: {self._device_id}")
                    
                    if self._on_reconnect_success:
                        self._on_reconnect_success()
                    
                    return True
                else:
                    logger.warning(
                        f"重连失败（尝试 {self._retry_count}）| "
                        f"设备: {self._device_id}"
                    )
            except Exception as e:
                logger.error(
                    f"重连异常（尝试 {self._retry_count}）| "
                    f"设备: {self._device_id} | 错误: {str(e)}",
                    exc_info=True
                )
        
        self._status = ReconnectionStatus.FAILED
        logger.error(
            f"重连失败（已达到最大重试次数 {ReconnectionConfig.MAX_RETRIES}）| "
            f"设备: {self._device_id}"
        )
        
        if self._on_reconnect_failed:
            self._on_reconnect_failed()
        
        return False
    
    def _calculate_delay(self) -> float:
        """计算重连延迟（指数退避 + 抖动）"""
        base_delay = ReconnectionConfig.INITIAL_DELAY_MS * (
            ReconnectionConfig.BACKOFF_MULTIPLIER ** (self._retry_count - 1)
        )
        
        base_delay = min(base_delay, ReconnectionConfig.MAX_DELAY_MS)
        
        jitter = random.uniform(
            -ReconnectionConfig.JITTER_FACTOR,
            ReconnectionConfig.JITTER_FACTOR
        )
        delay = base_delay * (1 + jitter)
        
        return delay
    
    def get_status(self) -> ReconnectionStatus:
        """获取重连状态"""
        return self._status
    
    def get_retry_count(self) -> int:
        """获取重试次数"""
        return self._retry_count
    
    def reset(self):
        """重置重连状态"""
        self._status = ReconnectionStatus.IDLE
        self._retry_count = 0
        self._last_reconnect_time = None
```

### 超时处理

```python
# backend/drivers/timeout_handler.py

from typing import TypeVar, Callable, Optional
from functools import wraps
import threading
from backend.utils.logger import get_logger
from backend.exceptions.exceptions import CommunicationError

logger = get_logger(__name__)

T = TypeVar('T')


class TimeoutHandler:
    """
    超时处理器
    
    为通信操作添加超时控制，避免长时间阻塞。
    """
    
    DEFAULT_TIMEOUT_MS = 1000
    READ_TIMEOUT_MS = 500
    WRITE_TIMEOUT_MS = 1000
    EMERGENCY_STOP_TIMEOUT_MS = 100
    
    @staticmethod
    def with_timeout(
        timeout_ms: float,
        error_message: str = "操作超时"
    ):
        """
        超时装饰器
        
        Args:
            timeout_ms: 超时时间（ms）
            error_message: 超时错误消息
        """
        def decorator(func: Callable[..., T]) -> Callable[..., T]:
            @wraps(func)
            def wrapper(*args, **kwargs) -> T:
                result: list[Optional[T]] = [None]
                exception: list[Optional[Exception]] = [None]
                
                def target():
                    try:
                        result[0] = func(*args, **kwargs)
                    except Exception as e:
                        exception[0] = e
                
                thread = threading.Thread(target=target)
                thread.daemon = True
                thread.start()
                thread.join(timeout=timeout_ms / 1000.0)
                
                if thread.is_alive():
                    logger.error(
                        f"操作超时 | 函数: {func.__name__} | "
                        f"超时时间: {timeout_ms}ms"
                    )
                    raise CommunicationError(
                        device_id="unknown",
                        error_type="timeout",
                        error_detail=f"{error_message}（超时时间: {timeout_ms}ms）"
                    )
                
                if exception[0]:
                    raise exception[0]
                
                return result[0]
            
            return wrapper
        return decorator
    
    @staticmethod
    def execute_with_timeout(
        func: Callable[..., T],
        timeout_ms: float,
        *args,
        **kwargs
    ) -> T:
        """执行带超时的函数"""
        result: list[Optional[T]] = [None]
        exception: list[Optional[Exception]] = [None]
        
        def target():
            try:
                result[0] = func(*args, **kwargs)
            except Exception as e:
                exception[0] = e
        
        thread = threading.Thread(target=target)
        thread.daemon = True
        thread.start()
        thread.join(timeout=timeout_ms / 1000.0)
        
        if thread.is_alive():
            logger.error(
                f"操作超时 | 函数: {func.__name__} | "
                f"超时时间: {timeout_ms}ms"
            )
            raise CommunicationError(
                device_id="unknown",
                error_type="timeout",
                error_detail=f"操作超时（超时时间: {timeout_ms}ms）"
            )
        
        if exception[0]:
            raise exception[0]
        
        return result[0]
```

### 状态锁止

```python
# backend/drivers/device_lock.py

from typing import Optional, Dict, Any
from datetime import datetime
from enum import Enum
from backend.utils.logger import get_logger

logger = get_logger(__name__)


class LockReason(Enum):
    """锁止原因枚举"""
    COMMUNICATION_INTERRUPTED = "communication_interrupted"
    EMERGENCY_STOP = "emergency_stop"
    FATAL_EXCEPTION = "fatal_exception"
    MANUAL_LOCK = "manual_lock"
    SAFETY_VIOLATION = "safety_violation"


class DeviceLock:
    """
    设备状态锁止器
    
    在通信中断、急停触发等场景下锁定设备状态，禁止任何操作。
    """
    
    def __init__(self, device_id: str):
        self._device_id = device_id
        self._locked = False
        self._lock_reason: Optional[LockReason] = None
        self._lock_time: Optional[datetime] = None
        self._lock_detail: Dict[str, Any] = {}
    
    def lock(
        self, 
        reason: LockReason, 
        detail: Optional[Dict[str, Any]] = None
    ) -> bool:
        """
        锁止设备
        
        Args:
            reason: 锁止原因
            detail: 锁止详情
        
        Returns:
            bool: 锁止是否成功
        """
        if self._locked:
            logger.warning(
                f"设备已处于锁止状态 | 设备: {self._device_id} | "
                f"原因: {self._lock_reason.value}"
            )
            return False
        
        self._locked = True
        self._lock_reason = reason
        self._lock_time = datetime.now()
        self._lock_detail = detail or {}
        
        logger.critical(
            f"设备已锁止 | 设备: {self._device_id} | "
            f"原因: {reason.value} | 时间: {self._lock_time.isoformat()}"
        )
        
        return True
    
    def unlock(self, force: bool = False) -> bool:
        """
        解锁设备
        
        Args:
            force: 是否强制解锁（跳过安全检查）
        
        Returns:
            bool: 解锁是否成功
        """
        if not self._locked:
            logger.warning(f"设备未处于锁止状态 | 设备: {self._device_id}")
            return False
        
        if not force:
            if self._lock_reason == LockReason.EMERGENCY_STOP:
                logger.error(
                    f"急停锁止必须手动复位后才能解锁 | 设备: {self._device_id}"
                )
                return False
            
            if self._lock_reason == LockReason.FATAL_EXCEPTION:
                logger.error(
                    f"致命异常锁止必须管理员确认后才能解锁 | 设备: {self._device_id}"
                )
                return False
        
        logger.critical(
            f"设备已解锁 | 设备: {self._device_id} | "
            f"原锁止原因: {self._lock_reason.value} | "
            f"解锁时间: {datetime.now().isoformat()} | "
            f"强制解锁: {force}"
        )
        
        self._locked = False
        self._lock_reason = None
        self._lock_time = None
        self._lock_detail = {}
        
        return True
    
    def is_locked(self) -> bool:
        """检查设备是否锁止"""
        return self._locked
    
    def get_lock_info(self) -> Dict[str, Any]:
        """获取锁止信息"""
        return {
            "locked": self._locked,
            "reason": self._lock_reason.value if self._lock_reason else None,
            "lock_time": self._lock_time.isoformat() if self._lock_time else None,
            "detail": self._lock_detail
        }
```

### 通信恢复流程

```python
# backend/drivers/communication_recovery.py

from typing import Dict, Any
from datetime import datetime
from backend.utils.logger import get_logger
from backend.drivers.device_lock import LockReason

logger = get_logger(__name__)


class CommunicationRecoveryManager:
    """
    通信恢复管理器
    
    在通信中断后执行完整的安全校验流程，确保设备安全恢复运行。
    """
    
    def __init__(self, device_id: str):
        self._device_id = device_id
        from backend.drivers.device_lock import DeviceLock
        self._device_lock = DeviceLock(device_id)
    
    def recover(self) -> Dict[str, Any]:
        """
        执行通信恢复流程
        
        Returns:
            Dict[str, Any]: 恢复结果
        """
        recovery_result = {
            "device_id": self._device_id,
            "start_time": datetime.now().isoformat(),
            "steps": []
        }
        
        try:
            if not self._device_lock.is_locked():
                logger.warning(f"设备未锁止，无需恢复 | 设备: {self._device_id}")
                recovery_result["status"] = "skipped"
                recovery_result["reason"] = "device_not_locked"
                return recovery_result
            
            recovery_result["steps"].append({
                "step": "check_lock_status",
                "status": "success"
            })
            
            reconnect_result = self._execute_reconnection()
            if not reconnect_result["success"]:
                recovery_result["status"] = "failed"
                recovery_result["reason"] = "reconnection_failed"
                recovery_result["steps"].append({
                    "step": "reconnection",
                    "status": "failed",
                    "detail": reconnect_result
                })
                return recovery_result
            
            recovery_result["steps"].append({
                "step": "reconnection",
                "status": "success",
                "detail": reconnect_result
            })
            
            validation_result = self._validate_device_status()
            if not validation_result["valid"]:
                recovery_result["status"] = "failed"
                recovery_result["reason"] = "device_status_invalid"
                recovery_result["steps"].append({
                    "step": "validate_status",
                    "status": "failed",
                    "detail": validation_result
                })
                return recovery_result
            
            recovery_result["steps"].append({
                "step": "validate_status",
                "status": "success",
                "detail": validation_result
            })
            
            unlock_result = self._unlock_device()
            if not unlock_result:
                recovery_result["status"] = "failed"
                recovery_result["reason"] = "unlock_failed"
                recovery_result["steps"].append({
                    "step": "unlock_device",
                    "status": "failed"
                })
                return recovery_result
            
            recovery_result["steps"].append({
                "step": "unlock_device",
                "status": "success"
            })
            
            self._resume_normal_operation()
            recovery_result["steps"].append({
                "step": "resume_operation",
                "status": "success"
            })
            
            recovery_result["status"] = "success"
            recovery_result["end_time"] = datetime.now().isoformat()
            
            logger.info(f"通信恢复成功 | 设备: {self._device_id}")
            
        except Exception as e:
            recovery_result["status"] = "failed"
            recovery_result["error"] = str(e)
            recovery_result["end_time"] = datetime.now().isoformat()
            logger.error(
                f"通信恢复失败 | 设备: {self._device_id} | 错误: {str(e)}",
                exc_info=True
            )
        
        return recovery_result
    
    def _execute_reconnection(self) -> Dict[str, Any]:
        """执行重连"""
        from backend.services.device_manager import device_manager
        from backend.drivers.reconnection_manager import ReconnectionManager
        
        device = device_manager.get_device(self._device_id)
        if not device:
            return {"success": False, "reason": "device_not_found"}
        
        reconnection_manager = ReconnectionManager(
            device_id=self._device_id,
            connect_func=device.connect,
            on_reconnect_success=lambda: logger.info(f"设备重连成功 | 设备: {self._device_id}"),
            on_reconnect_failed=lambda: logger.error(f"设备重连失败 | 设备: {self._device_id}")
        )
        
        success = reconnection_manager.start_reconnection()
        
        return {
            "success": success,
            "retry_count": reconnection_manager.get_retry_count()
        }
    
    def _validate_device_status(self) -> Dict[str, Any]:
        """验证设备状态"""
        from backend.services.device_manager import device_manager
        
        device = device_manager.get_device(self._device_id)
        if not device:
            return {"valid": False, "reason": "device_not_found"}
        
        try:
            status = device.get_status()
            
            validation_result = {
                "valid": True,
                "status": status,
                "warnings": []
            }
            
            if status.get("emergency_stop") == "emergency":
                validation_result["valid"] = False
                validation_result["warnings"].append("device_in_emergency_stop")
            
            if status.get("alarm_code", 0) != 0:
                validation_result["warnings"].append(
                    f"device_alarm_code_{status['alarm_code']}"
                )
            
            if status.get("limit_triggered", False):
                validation_result["warnings"].append("limit_triggered")
            
            return validation_result
            
        except Exception as e:
            return {"valid": False, "reason": str(e)}
    
    def _unlock_device(self) -> bool:
        """解锁设备"""
        return self._device_lock.unlock(force=False)
    
    def _resume_normal_operation(self):
        """恢复正常运行"""
        from backend.services.device_manager import device_manager
        
        device = device_manager.get_device(self._device_id)
        if device:
            device.resume_operation()
            logger.info(f"设备已恢复正常运行 | 设备: {self._device_id}")
```

---

## 异常事件追溯机制

### 异常日志规范

异常日志必须记录完整的上下文信息，支持事后追溯分析。

```python
# backend/services/audit_log_service.py

from typing import Dict, Any, Optional, List
from datetime import datetime
import json
import traceback
import os
import threading
from backend.utils.logger import get_logger
from backend.exceptions.exceptions import ExceptionLevel

logger = get_logger(__name__)


class AuditLogService:
    """
    审计日志服务
    
    记录所有异常事件的完整上下文信息，支持事后追溯分析。
    """
    
    def __init__(self):
        self._db_path = "data/audit_logs.db"
        self._ensure_database()
    
    def record_exception_event(
        self,
        exception: Exception,
        context: Optional[Dict[str, Any]] = None
    ) -> str:
        """
        记录异常事件
        
        Args:
            exception: 异常对象
            context: 异常上下文信息
        
        Returns:
            str: 事件ID
        """
        event_id = self._generate_event_id()
        
        event_record = {
            "event_id": event_id,
            "event_type": "exception",
            "event_time": datetime.now().isoformat(),
            "exception": {
                "type": type(exception).__name__,
                "module": type(exception).__module__,
                "message": str(exception),
                "stack_trace": traceback.format_exc(),
                "level": getattr(exception, 'level', ExceptionLevel.ALARM).value
            },
            "context": context or {},
            "environment": {
                "system_time": datetime.now().isoformat(),
                "process_id": os.getpid(),
                "thread_id": threading.current_thread().ident,
                "thread_name": threading.current_thread().name
            },
            "protection_actions": [],
            "event_chain": []
        }
        
        self._insert_event(event_record)
        
        logger.info(
            f"异常事件已记录 | 事件ID: {event_id} | "
            f"异常类型: {type(exception).__name__} | "
            f"异常等级: {event_record['exception']['level']}"
        )
        
        return event_id
    
    def record_protection_action(
        self,
        event_id: str,
        action_type: str,
        action_detail: Dict[str, Any]
    ):
        """记录保护动作"""
        action_record = {
            "action_type": action_type,
            "action_time": datetime.now().isoformat(),
            "action_detail": action_detail
        }
        
        self._append_protection_action(event_id, action_record)
        
        logger.info(
            f"保护动作已记录 | 事件ID: {event_id} | "
            f"动作类型: {action_type}"
        )
    
    def link_events(
        self,
        parent_event_id: str,
        child_event_id: str,
        relationship: str
    ):
        """关联事件（构建事件链）"""
        link_record = {
            "parent_event_id": parent_event_id,
            "child_event_id": child_event_id,
            "relationship": relationship,
            "link_time": datetime.now().isoformat()
        }
        
        self._append_event_chain(child_event_id, link_record)
        
        logger.info(
            f"事件已关联 | 父事件: {parent_event_id} | "
            f"子事件: {child_event_id} | 关系: {relationship}"
        )
    
    def query_events(
        self,
        query: Dict[str, Any],
        limit: int = 100
    ) -> List[Dict[str, Any]]:
        """查询异常事件"""
        return self._query_events(query, limit)
    
    def get_event_by_id(self, event_id: str) -> Optional[Dict[str, Any]]:
        """根据ID获取事件详情"""
        return self._get_event_by_id(event_id)
    
    def flush_logs(self):
        """刷新日志缓冲区"""
        logger.info("审计日志已刷新")
    
    def _generate_event_id(self) -> str:
        """生成事件ID"""
        import uuid
        return f"EVT-{datetime.now().strftime('%Y%m%d%H%M%S')}-{uuid.uuid4().hex[:8]}"
    
    def _ensure_database(self):
        """确保数据库存在"""
        import sqlite3
        
        conn = sqlite3.connect(self._db_path)
        cursor = conn.cursor()
        
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS exception_events (
                event_id TEXT PRIMARY KEY,
                event_type TEXT NOT NULL,
                event_time TEXT NOT NULL,
                exception_data TEXT NOT NULL,
                context_data TEXT,
                environment_data TEXT,
                protection_actions TEXT,
                event_chain TEXT
            )
        """)
        
        cursor.execute("""
            CREATE INDEX IF NOT EXISTS idx_event_time 
            ON exception_events(event_time)
        """)
        
        conn.commit()
        conn.close()
    
    def _insert_event(self, event_record: Dict[str, Any]):
        """插入事件记录"""
        import sqlite3
        
        conn = sqlite3.connect(self._db_path)
        cursor = conn.cursor()
        
        cursor.execute("""
            INSERT INTO exception_events 
            (event_id, event_type, event_time, exception_data, 
             context_data, environment_data, protection_actions, event_chain)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?)
        """, (
            event_record["event_id"],
            event_record["event_type"],
            event_record["event_time"],
            json.dumps(event_record["exception"]),
            json.dumps(event_record["context"]),
            json.dumps(event_record["environment"]),
            json.dumps(event_record["protection_actions"]),
            json.dumps(event_record["event_chain"])
        ))
        
        conn.commit()
        conn.close()
    
    def _append_protection_action(self, event_id: str, action_record: Dict[str, Any]):
        """追加保护动作"""
        import sqlite3
        
        conn = sqlite3.connect(self._db_path)
        cursor = conn.cursor()
        
        cursor.execute(
            "SELECT protection_actions FROM exception_events WHERE event_id = ?",
            (event_id,)
        )
        result = cursor.fetchone()
        
        if result:
            actions = json.loads(result[0])
            actions.append(action_record)
            
            cursor.execute(
                "UPDATE exception_events SET protection_actions = ? WHERE event_id = ?",
                (json.dumps(actions), event_id)
            )
            conn.commit()
        
        conn.close()
    
    def _append_event_chain(self, event_id: str, link_record: Dict[str, Any]):
        """追加事件链"""
        import sqlite3
        
        conn = sqlite3.connect(self._db_path)
        cursor = conn.cursor()
        
        cursor.execute(
            "SELECT event_chain FROM exception_events WHERE event_id = ?",
            (event_id,)
        )
        result = cursor.fetchone()
        
        if result:
            chain = json.loads(result[0])
            chain.append(link_record)
            
            cursor.execute(
                "UPDATE exception_events SET event_chain = ? WHERE event_id = ?",
                (json.dumps(chain), event_id)
            )
            conn.commit()
        
        conn.close()
    
    def _query_events(self, query: Dict[str, Any], limit: int) -> List[Dict[str, Any]]:
        """查询事件"""
        import sqlite3
        
        conn = sqlite3.connect(self._db_path)
        cursor = conn.cursor()
        
        sql = "SELECT * FROM exception_events WHERE 1=1"
        params = []
        
        if "event_time" in query:
            if "$gte" in query["event_time"]:
                sql += " AND event_time >= ?"
                params.append(query["event_time"]["$gte"])
            if "$lte" in query["event_time"]:
                sql += " AND event_time <= ?"
                params.append(query["event_time"]["$lte"])
        
        sql += f" ORDER BY event_time DESC LIMIT {limit}"
        
        cursor.execute(sql, params)
        results = cursor.fetchall()
        
        events = []
        for row in results:
            events.append({
                "event_id": row[0],
                "event_type": row[1],
                "event_time": row[2],
                "exception": json.loads(row[3]),
                "context": json.loads(row[4]) if row[4] else {},
                "environment": json.loads(row[5]) if row[5] else {},
                "protection_actions": json.loads(row[6]) if row[6] else [],
                "event_chain": json.loads(row[7]) if row[7] else []
            })
        
        conn.close()
        return events
    
    def _get_event_by_id(self, event_id: str) -> Optional[Dict[str, Any]]:
        """根据ID获取事件"""
        import sqlite3
        
        conn = sqlite3.connect(self._db_path)
        cursor = conn.cursor()
        
        cursor.execute(
            "SELECT * FROM exception_events WHERE event_id = ?",
            (event_id,)
        )
        row = cursor.fetchone()
        
        conn.close()
        
        if row:
            return {
                "event_id": row[0],
                "event_type": row[1],
                "event_time": row[2],
                "exception": json.loads(row[3]),
                "context": json.loads(row[4]) if row[4] else {},
                "environment": json.loads(row[5]) if row[5] else {},
                "protection_actions": json.loads(row[6]) if row[6] else [],
                "event_chain": json.loads(row[7]) if row[7] else []
            }
        
        return None


audit_log_service = AuditLogService()
```

### 事件链追踪

```python
# backend/services/event_chain_tracker.py

from typing import Dict, Any, List, Optional
from datetime import datetime
from backend.utils.logger import get_logger

logger = get_logger(__name__)


class EventChainTracker:
    """
    事件链追踪器
    
    记录异常事件的完整因果链，支持根因分析。
    """
    
    def __init__(self):
        self._active_chains: Dict[str, Dict[str, Any]] = {}
    
    def start_chain(
        self, 
        root_event_id: str, 
        root_event: Dict[str, Any]
    ) -> str:
        """
        启动事件链
        
        Args:
            root_event_id: 根事件ID
            root_event: 根事件详情
        
        Returns:
            str: 事件链ID
        """
        chain_id = f"CHAIN-{datetime.now().strftime('%Y%m%d%H%M%S')}"
        
        self._active_chains[chain_id] = {
            "chain_id": chain_id,
            "root_event_id": root_event_id,
            "root_event": root_event,
            "events": [
                {
                    "event_id": root_event_id,
                    "event": root_event,
                    "timestamp": datetime.now().isoformat(),
                    "position": 0,
                    "parent_event_id": None
                }
            ],
            "start_time": datetime.now().isoformat(),
            "status": "active"
        }
        
        logger.info(
            f"事件链已启动 | 链ID: {chain_id} | "
            f"根事件: {root_event_id}"
        )
        
        return chain_id
    
    def add_event(
        self,
        chain_id: str,
        event_id: str,
        event: Dict[str, Any],
        parent_event_id: str,
        relationship: str = "triggered_by"
    ):
        """添加事件到事件链"""
        if chain_id not in self._active_chains:
            logger.warning(f"事件链不存在 | 链ID: {chain_id}")
            return
        
        chain = self._active_chains[chain_id]
        position = len(chain["events"])
        
        chain["events"].append({
            "event_id": event_id,
            "event": event,
            "timestamp": datetime.now().isoformat(),
            "position": position,
            "parent_event_id": parent_event_id,
            "relationship": relationship
        })
        
        logger.info(
            f"事件已添加到链 | 链ID: {chain_id} | "
            f"事件: {event_id} | 父事件: {parent_event_id}"
        )
    
    def end_chain(self, chain_id: str) -> Optional[Dict[str, Any]]:
        """结束事件链"""
        if chain_id not in self._active_chains:
            logger.warning(f"事件链不存在 | 链ID: {chain_id}")
            return None
        
        chain = self._active_chains[chain_id]
        chain["status"] = "completed"
        chain["end_time"] = datetime.now().isoformat()
        
        logger.info(
            f"事件链已结束 | 链ID: {chain_id} | "
            f"事件数: {len(chain['events'])}"
        )
        
        completed_chain = self._active_chains.pop(chain_id)
        
        return completed_chain
    
    def get_chain(self, chain_id: str) -> Optional[Dict[str, Any]]:
        """获取事件链"""
        return self._active_chains.get(chain_id)
    
    def get_event_path(self, chain_id: str, event_id: str) -> List[Dict[str, Any]]:
        """获取事件路径（从根事件到指定事件）"""
        chain = self.get_chain(chain_id)
        if not chain:
            return []
        
        event_map = {e["event_id"]: e for e in chain["events"]}
        
        path = []
        current_event_id = event_id
        
        while current_event_id:
            if current_event_id not in event_map:
                break
            
            event = event_map[current_event_id]
            path.append(event)
            current_event_id = event["parent_event_id"]
        
        path.reverse()
        
        return path


event_chain_tracker = EventChainTracker()
```

### 根因分析

```python
# backend/services/root_cause_analyzer.py

from typing import Dict, Any, List
from datetime import datetime
from backend.utils.logger import get_logger
from backend.services.event_chain_tracker import event_chain_tracker

logger = get_logger(__name__)


class RootCauseType:
    """根因类型"""
    HARDWARE_FAILURE = "hardware_failure"
    SOFTWARE_BUG = "software_bug"
    CONFIGURATION_ERROR = "configuration_error"
    COMMUNICATION_ISSUE = "communication_issue"
    EXTERNAL_FACTOR = "external_factor"
    USER_ERROR = "user_error"
    UNKNOWN = "unknown"


class RootCauseAnalyzer:
    """
    根因分析器
    
    基于事件链追踪结果，自动分析异常的根本原因。
    """
    
    EXCEPTION_TO_ROOT_CAUSE_MAP = {
        "HardwareFailureError": RootCauseType.HARDWARE_FAILURE,
        "SafetyMechanismFailureError": RootCauseType.HARDWARE_FAILURE,
        "CommunicationError": RootCauseType.COMMUNICATION_ISSUE,
        "CommunicationDelayWarning": RootCauseType.COMMUNICATION_ISSUE,
        "PositionLimitError": RootCauseType.USER_ERROR,
        "DeviceAlarmError": RootCauseType.HARDWARE_FAILURE,
        "DataLossError": RootCauseType.SOFTWARE_BUG,
    }
    
    def analyze(self, chain_id: str) -> Dict[str, Any]:
        """分析事件链的根因"""
        chain = event_chain_tracker.get_chain(chain_id)
        if not chain:
            return {
                "chain_id": chain_id,
                "status": "failed",
                "reason": "chain_not_found"
            }
        
        root_event = chain["root_event"]
        
        root_cause_type = self._determine_root_cause_type(root_event)
        root_cause_detail = self._analyze_root_cause_detail(chain, root_cause_type)
        
        analysis_result = {
            "chain_id": chain_id,
            "analysis_time": datetime.now().isoformat(),
            "root_cause": {
                "type": root_cause_type,
                "detail": root_cause_detail,
                "confidence": self._calculate_confidence(chain, root_cause_type)
            },
            "event_chain_summary": self._summarize_event_chain(chain),
            "recommendations": self._generate_recommendations(root_cause_type, root_cause_detail)
        }
        
        logger.info(
            f"根因分析完成 | 链ID: {chain_id} | "
            f"根因类型: {root_cause_type} | "
            f"置信度: {analysis_result['root_cause']['confidence']:.2%}"
        )
        
        return analysis_result
    
    def _determine_root_cause_type(self, root_event: Dict[str, Any]) -> str:
        """判定根因类型"""
        exception_type = root_event.get("exception", {}).get("type", "")
        
        return self.EXCEPTION_TO_ROOT_CAUSE_MAP.get(
            exception_type, 
            RootCauseType.UNKNOWN
        )
    
    def _analyze_root_cause_detail(
        self, 
        chain: Dict[str, Any], 
        root_cause_type: str
    ) -> Dict[str, Any]:
        """分析根因详情"""
        detail = {
            "root_event": chain["root_event"],
            "contributing_factors": [],
            "timeline": []
        }
        
        for event in chain["events"][1:]:
            if event.get("relationship") == "triggered_by":
                detail["contributing_factors"].append({
                    "event_id": event["event_id"],
                    "event_type": event["event"].get("exception", {}).get("type"),
                    "timestamp": event["timestamp"]
                })
        
        for event in chain["events"]:
            detail["timeline"].append({
                "timestamp": event["timestamp"],
                "event_id": event["event_id"],
                "event_type": event["event"].get("exception", {}).get("type"),
                "position": event["position"]
            })
        
        return detail
    
    def _calculate_confidence(self, chain: Dict[str, Any], root_cause_type: str) -> float:
        """计算置信度"""
        base_confidence = 0.7
        
        event_count = len(chain["events"])
        if event_count == 1:
            confidence = base_confidence * 0.8
        elif event_count <= 3:
            confidence = base_confidence * 0.9
        else:
            confidence = base_confidence * 1.0
        
        if root_cause_type == RootCauseType.UNKNOWN:
            confidence *= 0.5
        
        return min(confidence, 1.0)
    
    def _summarize_event_chain(self, chain: Dict[str, Any]) -> Dict[str, Any]:
        """总结事件链"""
        return {
            "total_events": len(chain["events"]),
            "duration_seconds": self._calculate_duration(chain),
            "event_types": list(set(
                e["event"].get("exception", {}).get("type", "unknown")
                for e in chain["events"]
            ))
        }
    
    def _calculate_duration(self, chain: Dict[str, Any]) -> float:
        """计算事件链持续时间"""
        if len(chain["events"]) < 2:
            return 0.0
        
        start_time = datetime.fromisoformat(chain["events"][0]["timestamp"])
        end_time = datetime.fromisoformat(chain["events"][-1]["timestamp"])
        
        return (end_time - start_time).total_seconds()
    
    def _generate_recommendations(
        self, 
        root_cause_type: str, 
        root_cause_detail: Dict[str, Any]
    ) -> List[str]:
        """生成修复建议"""
        recommendations = []
        
        if root_cause_type == RootCauseType.HARDWARE_FAILURE:
            recommendations.extend([
                "检查设备硬件连接状态",
                "查看设备报警代码并参考设备手册",
                "联系设备供应商进行维修",
                "考虑更换故障设备"
            ])
        
        elif root_cause_type == RootCauseType.COMMUNICATION_ISSUE:
            recommendations.extend([
                "检查通信线缆连接状态",
                "检查通信参数配置（波特率、数据位等）",
                "检查通信端口是否被占用",
                "考虑更换通信线缆或端口"
            ])
        
        elif root_cause_type == RootCauseType.USER_ERROR:
            recommendations.extend([
                "检查操作参数是否正确",
                "确认设备限位配置是否合理",
                "参考用户手册进行正确操作",
                "考虑添加操作确认提示"
            ])
        
        elif root_cause_type == RootCauseType.SOFTWARE_BUG:
            recommendations.extend([
                "收集异常日志并提交给开发团队",
                "检查软件版本是否为最新",
                "考虑回退到稳定版本",
                "提供复现步骤以便修复"
            ])
        
        else:
            recommendations.append("需要进一步分析以确定根因")
        
        return recommendations


root_cause_analyzer = RootCauseAnalyzer()
```

### 事件查询接口

```python
# backend/api/v1/audit_log.py

from fastapi import APIRouter, Query, HTTPException
from typing import List, Optional
from datetime import datetime

router = APIRouter(prefix="/api/v1/audit", tags=["audit-log"])


@router.get("/exceptions", summary="查询异常事件")
async def query_exception_events(
    start_time: Optional[datetime] = Query(None, description="开始时间"),
    end_time: Optional[datetime] = Query(None, description="结束时间"),
    exception_type: Optional[str] = Query(None, description="异常类型"),
    device_id: Optional[str] = Query(None, description="设备ID"),
    level: Optional[str] = Query(None, description="异常等级"),
    limit: int = Query(100, ge=1, le=1000, description="返回数量限制")
):
    """查询异常事件"""
    from backend.services.audit_log_service import audit_log_service
    
    query = {}
    
    if start_time or end_time:
        query["event_time"] = {}
        if start_time:
            query["event_time"]["$gte"] = start_time.isoformat()
        if end_time:
            query["event_time"]["$lte"] = end_time.isoformat()
    
    if exception_type:
        query["exception.type"] = exception_type
    
    if device_id:
        query["context.device_id"] = device_id
    
    if level:
        query["exception.level"] = level
    
    events = audit_log_service.query_events(query, limit=limit)
    
    return {
        "code": 200,
        "data": events,
        "msg": f"查询到 {len(events)} 条异常事件"
    }


@router.get("/exceptions/{event_id}", summary="查询异常事件详情")
async def get_exception_event_detail(event_id: str):
    """查询异常事件详情"""
    from backend.services.audit_log_service import audit_log_service
    
    event = audit_log_service.get_event_by_id(event_id)
    
    if event is None:
        raise HTTPException(status_code=404, detail=f"事件 {event_id} 不存在")
    
    return {
        "code": 200,
        "data": event,
        "msg": "查询成功"
    }


@router.get("/chains/{chain_id}/analysis", summary="查询事件链根因分析")
async def get_event_chain_analysis(chain_id: str):
    """查询事件链根因分析"""
    from backend.services.root_cause_analyzer import root_cause_analyzer
    
    analysis_result = root_cause_analyzer.analyze(chain_id)
    
    if analysis_result.get("status") == "failed":
        raise HTTPException(
            status_code=404, 
            detail=f"事件链 {chain_id} 不存在"
        )
    
    return {
        "code": 200,
        "data": analysis_result,
        "msg": "分析完成"
    }
```

---

## 完整代码示例

### 业务层集成示例

```python
# backend/services/motor_control_service.py

from typing import Dict, Any
from backend.schemas.motor import MotorMoveRequest
from backend.exceptions.exceptions import (
    PositionLimitError,
    PositionNearLimitWarning,
    DeviceAlarmError,
    CommunicationError
)
from backend.services.exception_handler import exception_handler
from backend.services.audit_log_service import audit_log_service
from backend.services.event_chain_tracker import event_chain_tracker
from backend.utils.logger import get_logger

logger = get_logger(__name__)


class MotorControlService:
    """
    步进电机控制服务
    
    提供电机运动控制能力，集成完整的异常处理流程。
    """
    
    MIN_POSITION_LIMIT = 0
    MAX_POSITION_LIMIT = 50000
    WARNING_THRESHOLD = 1000
    
    def absolute_move_with_exception_handling(
        self,
        request: MotorMoveRequest
    ) -> Dict[str, Any]:
        """
        执行绝对定位运动（带完整异常处理）
        
        Args:
            request: 电机运动请求
        
        Returns:
            Dict[str, Any]: 执行结果
        """
        chain_id = None
        event_id = None
        
        try:
            self._validate_move_request(request)
            self._check_position_warning(request.target_position)
            self._check_device_status()
            
            result = self._driver.absolute_move(
                target_position=request.target_position,
                speed=request.speed
            )
            
            return {
                "success": result,
                "event_id": event_id,
                "chain_id": chain_id
            }
            
        except PositionNearLimitWarning as e:
            event_id = audit_log_service.record_exception_event(
                exception=e,
                context={
                    "device_id": self._driver.device_id,
                    "target_position": request.target_position,
                    "exception_level": "warning"
                }
            )
            
            logger.warning(f"位置接近限位预警 | 事件ID: {event_id}")
            
            result = self._driver.absolute_move(
                target_position=request.target_position,
                speed=request.speed
            )
            
            return {
                "success": result,
                "event_id": event_id,
                "chain_id": chain_id,
                "warning": str(e)
            }
            
        except PositionLimitError as e:
            event_id = audit_log_service.record_exception_event(
                exception=e,
                context={
                    "device_id": self._driver.device_id,
                    "target_position": request.target_position,
                    "exception_level": "alarm"
                }
            )
            
            chain_id = event_chain_tracker.start_chain(
                root_event_id=event_id,
                root_event={
                    "exception": {
                        "type": type(e).__name__,
                        "message": str(e)
                    }
                }
            )
            
            exception_handler.handle(e)
            
            return {
                "success": False,
                "error": str(e),
                "event_id": event_id,
                "chain_id": chain_id
            }
            
        except Exception as e:
            event_id = audit_log_service.record_exception_event(
                exception=e,
                context={
                    "device_id": self._driver.device_id,
                    "exception_level": "fatal"
                }
            )
            
            chain_id = event_chain_tracker.start_chain(
                root_event_id=event_id,
                root_event={
                    "exception": {
                        "type": type(e).__name__,
                        "message": str(e)
                    }
                }
            )
            
            exception_handler.handle(e)
            
            return {
                "success": False,
                "error": f"未知异常: {str(e)}",
                "event_id": event_id,
                "chain_id": chain_id
            }
    
    def _validate_move_request(self, request: MotorMoveRequest):
        """校验运动请求参数"""
        if request.target_position < self.MIN_POSITION_LIMIT:
            raise PositionLimitError(
                position=request.target_position,
                min_limit=self.MIN_POSITION_LIMIT,
                max_limit=self.MAX_POSITION_LIMIT,
                device_id=self._driver.device_id
            )
        
        if request.target_position > self.MAX_POSITION_LIMIT:
            raise PositionLimitError(
                position=request.target_position,
                min_limit=self.MIN_POSITION_LIMIT,
                max_limit=self.MAX_POSITION_LIMIT,
                device_id=self._driver.device_id
            )
    
    def _check_position_warning(self, target_position: int):
        """检查位置预警"""
        distance_to_min = target_position - self.MIN_POSITION_LIMIT
        distance_to_max = self.MAX_POSITION_LIMIT - target_position
        
        if distance_to_min <= self.WARNING_THRESHOLD or distance_to_max <= self.WARNING_THRESHOLD:
            raise PositionNearLimitWarning(
                position=target_position,
                min_limit=self.MIN_POSITION_LIMIT,
                max_limit=self.MAX_POSITION_LIMIT,
                distance=min(distance_to_min, distance_to_max),
                device_id=self._driver.device_id
            )
    
    def _check_device_status(self):
        """检查设备状态"""
        status = self._driver.get_status()
        
        if status.get("alarm_code", 0) != 0:
            raise DeviceAlarmError(
                device_id=self._driver.device_id,
                alarm_code=status["alarm_code"],
                alarm_message=status.get("alarm_message", "Unknown alarm")
            )
```

---

## 相关文档

- [返回模块概述](./README.md)
- [异常分级系统](./exception-classification.md)
- [分级处理逻辑](./handling-logic.md)
- [急停机制设计](../急停机制设计.md)
- [日志审计规范](../../05-开发规范/日志审计规范.md)

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本，从原大文件拆分创建 | Agent |

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本，定义通信中断兜底与异常事件追溯机制 |

---

*CAUC-SEP 自旋电子器件实验平台 | 安全防护*
*版本 0.3.0 | (c) 2025-2026 版权所有*
