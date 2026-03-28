<!--

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#异常处理 #处理逻辑 #异常捕获 #日志记录 #告警通知
- 关联模块：异常分类、兜底机制、结构化日志系统
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

文件名: handling-logic.md
路径: docs/technical-docs/13-security-protection/exception-handling/handling-logic.md
功能: 分级保护动作与统一异常处理器详细说明
关键词: 保护动作, 降额运行, 自动停机, 异常处理器, 急停
作者: Agent
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: v1.0.0
依赖: Python 3.11+, FastAPI 0.109+, Pydantic 2.5+
安全等级: 核心安全机制
-->

# 分级处理逻辑

**版本**: v1.0.0  
**更新日期**: 2026-03-28  
**所属模块**: [异常分级处理模块](./README.md)

---

## 目录

- [分级保护动作体系](#分级保护动作体系)
- [预警级保护动作](#预警级保护动作)
- [报警级保护动作](#报警级保护动作)
- [致命级保护动作](#致命级保护动作)
- [统一异常处理器](#统一异常处理器)

---

## 分级保护动作体系

分级保护动作体系包含四种核心保护动作：

| 保护动作 | 触发等级 | 执行优先级 | 执行时间 | 典型场景 |
|---------|---------|-----------|---------|---------|
| **告警通知** | 预警级 | 低 | < 100ms | 参数接近限位、通信延迟 |
| **降额运行** | 报警级 | 中 | < 500ms | 温度过高、负载过大 |
| **自动停机** | 报警级 | 高 | < 100ms | 限位触发、设备故障 |
| **数据保存** | 致命级 | 最高 | < 1000ms | 系统崩溃、数据丢失风险 |

---

## 预警级保护动作

### 告警通知

告警通知是预警级异常的核心保护动作，通过多种渠道通知操作人员。

```python
# backend/services/protection_actions/warning_actions.py

from typing import Dict, Any, Optional
from datetime import datetime
from backend.exceptions.exceptions import WarningException
from backend.utils.logger import get_logger
from backend.services.websocket_manager import websocket_manager

logger = get_logger(__name__)


class WarningProtectionAction:
    """
    预警级保护动作执行器
    
    执行告警通知、状态更新等轻量级保护动作。
    """
    
    def execute(self, exception: WarningException) -> Dict[str, Any]:
        """
        执行预警级保护动作
        
        Args:
            exception: 预警级异常对象
        
        Returns:
            Dict[str, Any]: 执行结果
        
        执行步骤：
        1. 记录预警日志
        2. 发送预警通知（WebSocket）
        3. 更新设备预警状态
        4. 记录审计日志
        """
        execution_result = {
            "exception_id": self._generate_exception_id(),
            "exception_type": type(exception).__name__,
            "exception_level": "warning",
            "start_time": datetime.now().isoformat(),
            "actions": []
        }
        
        try:
            # 第一步：记录预警日志
            self._log_warning(exception)
            execution_result["actions"].append({
                "action": "log_warning",
                "status": "success"
            })
            
            # 第二步：发送预警通知
            self._send_warning_notification(exception)
            execution_result["actions"].append({
                "action": "send_notification",
                "status": "success"
            })
            
            # 第三步：更新设备预警状态
            self._update_device_warning_status(exception)
            execution_result["actions"].append({
                "action": "update_status",
                "status": "success"
            })
            
            # 第四步：记录审计日志
            self._record_audit_log(exception, execution_result)
            execution_result["actions"].append({
                "action": "record_audit",
                "status": "success"
            })
            
            execution_result["status"] = "success"
            execution_result["end_time"] = datetime.now().isoformat()
            
        except Exception as e:
            execution_result["status"] = "failed"
            execution_result["error"] = str(e)
            execution_result["end_time"] = datetime.now().isoformat()
            logger.error(f"预警级保护动作执行失败: {str(e)}", exc_info=True)
        
        return execution_result
    
    def _log_warning(self, exception: WarningException):
        """记录预警日志"""
        logger.warning(
            f"预警级异常 | 类型: {type(exception).__name__} | "
            f"设备: {exception.device_id or 'N/A'} | "
            f"详情: {str(exception)}",
            extra={
                "exception_type": "warning",
                "exception_class": type(exception).__name__,
                "device_id": exception.device_id,
                "exception_detail": str(exception)
            }
        )
    
    def _send_warning_notification(self, exception: WarningException):
        """发送预警通知"""
        notification = {
            "type": "exception_notification",
            "level": "warning",
            "title": f"预警: {type(exception).__name__}",
            "message": str(exception),
            "device_id": exception.device_id,
            "timestamp": datetime.now().isoformat(),
            "requires_action": False,
            "auto_dismiss": True,
            "dismiss_timeout": 5000
        }
        
        websocket_manager.broadcast(notification)
        logger.info(f"预警通知已发送 | 设备: {exception.device_id}")
    
    def _update_device_warning_status(self, exception: WarningException):
        """更新设备预警状态"""
        if not exception.device_id:
            return
        
        from backend.services.device_manager import device_manager
        
        device = device_manager.get_device(exception.device_id)
        if device:
            device.set_warning_status(
                warning_type=type(exception).__name__,
                warning_message=str(exception),
                warning_time=datetime.now().isoformat()
            )
    
    def _record_audit_log(self, exception: WarningException, execution_result: Dict):
        """记录审计日志"""
        from backend.services.audit_log_service import audit_log_service
        
        audit_log_service.record_exception_event(
            exception=exception,
            context={
                "device_id": exception.device_id,
                "exception_level": "warning",
                "execution_result": execution_result
            }
        )
    
    def _generate_exception_id(self) -> str:
        """生成异常ID"""
        import uuid
        return f"EXC-{datetime.now().strftime('%Y%m%d%H%M%S')}-{uuid.uuid4().hex[:8]}"
```

---

## 报警级保护动作

### 降额运行

降额运行是报警级异常的一种保护动作，在异常状态下以降低性能参数的方式继续运行。

```python
# backend/services/protection_actions/alarm_actions.py

from typing import Dict, Any, Optional, Literal
from datetime import datetime
from backend.exceptions.exceptions import AlarmException
from backend.utils.logger import get_logger

logger = get_logger(__name__)


class DegradedOperationConfig:
    """降额运行配置"""
    
    DEGRADED_PARAMS: Dict[str, Dict[str, Any]] = {
        "temperature_high": {
            "speed_ratio": 0.5,
            "acceleration_ratio": 0.7,
            "max_duty_cycle": 0.6,
            "duration_limit": 300,
        },
        "communication_degraded": {
            "speed_ratio": 0.3,
            "acceleration_ratio": 0.5,
            "max_duty_cycle": 0.4,
            "duration_limit": 60,
        },
        "load_overload": {
            "speed_ratio": 0.4,
            "acceleration_ratio": 0.6,
            "max_duty_cycle": 0.5,
            "duration_limit": 120,
        }
    }


class AlarmProtectionAction:
    """
    报警级保护动作执行器
    
    执行降额运行、自动停机等中等强度保护动作。
    """
    
    def execute(
        self, 
        exception: AlarmException,
        action_type: Literal["degraded_operation", "auto_stop"] = "auto_stop"
    ) -> Dict[str, Any]:
        """
        执行报警级保护动作
        
        Args:
            exception: 报警级异常对象
            action_type: 保护动作类型（degraded_operation/auto_stop）
        
        Returns:
            Dict[str, Any]: 执行结果
        """
        if action_type == "degraded_operation":
            return self._execute_degraded_operation(exception)
        else:
            return self._execute_auto_stop(exception)
    
    def _execute_degraded_operation(self, exception: AlarmException) -> Dict[str, Any]:
        """执行降额运行保护动作"""
        execution_result = {
            "exception_id": self._generate_exception_id(),
            "exception_type": type(exception).__name__,
            "exception_level": "alarm",
            "action_type": "degraded_operation",
            "start_time": datetime.now().isoformat(),
            "actions": []
        }
        
        try:
            degraded_type = self._determine_degraded_type(exception)
            execution_result["degraded_type"] = degraded_type
            
            degraded_params = DegradedOperationConfig.DEGRADED_PARAMS.get(
                degraded_type, 
                DegradedOperationConfig.DEGRADED_PARAMS["temperature_high"]
            )
            execution_result["degraded_params"] = degraded_params
            
            self._apply_degraded_params(exception.device_id, degraded_params)
            execution_result["actions"].append({
                "action": "apply_degraded_params",
                "status": "success",
                "params": degraded_params
            })
            
            self._log_alarm(exception, action="degraded_operation")
            execution_result["actions"].append({
                "action": "log_alarm",
                "status": "success"
            })
            
            self._send_degraded_notification(exception, degraded_params)
            execution_result["actions"].append({
                "action": "send_notification",
                "status": "success"
            })
            
            self._start_degraded_monitor(exception.device_id, degraded_params)
            execution_result["actions"].append({
                "action": "start_monitor",
                "status": "success"
            })
            
            execution_result["status"] = "success"
            execution_result["end_time"] = datetime.now().isoformat()
            
        except Exception as e:
            execution_result["status"] = "failed"
            execution_result["error"] = str(e)
            execution_result["end_time"] = datetime.now().isoformat()
            logger.error(f"降额运行保护动作执行失败: {str(e)}", exc_info=True)
            self._execute_auto_stop(exception)
        
        return execution_result
    
    def _execute_auto_stop(self, exception: AlarmException) -> Dict[str, Any]:
        """执行自动停机保护动作"""
        execution_result = {
            "exception_id": self._generate_exception_id(),
            "exception_type": type(exception).__name__,
            "exception_level": "alarm",
            "action_type": "auto_stop",
            "start_time": datetime.now().isoformat(),
            "actions": []
        }
        
        try:
            self._stop_device(exception.device_id, reason=str(exception))
            execution_result["actions"].append({
                "action": "stop_device",
                "status": "success"
            })
            
            self._log_alarm(exception, action="auto_stop")
            execution_result["actions"].append({
                "action": "log_alarm",
                "status": "success"
            })
            
            self._send_alarm_notification(exception)
            execution_result["actions"].append({
                "action": "send_notification",
                "status": "success"
            })
            
            if self._should_trigger_emergency_stop(exception):
                self._trigger_device_emergency_stop(exception.device_id, reason=str(exception))
                execution_result["actions"].append({
                    "action": "emergency_stop",
                    "status": "success"
                })
            
            self._record_audit_log(exception, execution_result)
            execution_result["actions"].append({
                "action": "record_audit",
                "status": "success"
            })
            
            execution_result["status"] = "success"
            execution_result["end_time"] = datetime.now().isoformat()
            
        except Exception as e:
            execution_result["status"] = "failed"
            execution_result["error"] = str(e)
            execution_result["end_time"] = datetime.now().isoformat()
            logger.error(f"自动停机保护动作执行失败: {str(e)}", exc_info=True)
        
        return execution_result
    
    def _determine_degraded_type(self, exception: AlarmException) -> str:
        """判定降额类型"""
        from backend.exceptions.exceptions import (
            TemperatureHighWarning,
            CommunicationDelayWarning
        )
        
        if isinstance(exception, TemperatureHighWarning):
            return "temperature_high"
        elif isinstance(exception, CommunicationDelayWarning):
            return "communication_degraded"
        else:
            return "load_overload"
    
    def _apply_degraded_params(self, device_id: str, params: Dict[str, Any]):
        """应用降额参数"""
        from backend.services.device_manager import device_manager
        
        device = device_manager.get_device(device_id)
        if device:
            device.apply_degraded_params(params)
            logger.info(
                f"设备 {device_id} 已进入降额运行模式 | "
                f"速度比: {params['speed_ratio']} | "
                f"最长运行时间: {params['duration_limit']}秒"
            )
    
    def _start_degraded_monitor(self, device_id: str, params: Dict[str, Any]):
        """启动降额运行监控"""
        from backend.services.degraded_monitor import degraded_monitor
        
        degraded_monitor.start_monitor(
            device_id=device_id,
            duration_limit=params["duration_limit"],
            on_timeout=lambda: self._on_degraded_timeout(device_id)
        )
    
    def _on_degraded_timeout(self, device_id: str):
        """降额运行超时回调"""
        logger.warning(f"设备 {device_id} 降额运行超时，触发自动停机")
        self._stop_device(device_id, reason="degraded_operation_timeout")
    
    def _stop_device(self, device_id: str, reason: str):
        """停止设备运行"""
        from backend.services.device_manager import device_manager
        
        device = device_manager.get_device(device_id)
        if device:
            device.stop(reason=reason)
            logger.info(f"设备 {device_id} 已停止运行 | 原因: {reason}")
    
    def _should_trigger_emergency_stop(self, exception: AlarmException) -> bool:
        """判断是否需要触发急停"""
        from backend.exceptions.exceptions import (
            PositionLimitError,
            CommunicationError
        )
        
        return isinstance(exception, (PositionLimitError, CommunicationError))
    
    def _trigger_device_emergency_stop(self, device_id: str, reason: str):
        """触发设备急停"""
        from backend.services.device_manager import device_manager
        
        device = device_manager.get_device(device_id)
        if device:
            device.emergency_stop(reason=reason)
            logger.critical(f"设备 {device_id} 已触发急停 | 原因: {reason}")
    
    def _log_alarm(self, exception: AlarmException, action: str):
        """记录报警日志"""
        logger.error(
            f"报警级异常 | 类型: {type(exception).__name__} | "
            f"设备: {exception.device_id or 'N/A'} | "
            f"动作: {action} | "
            f"详情: {str(exception)}",
            extra={
                "exception_type": "alarm",
                "exception_class": type(exception).__name__,
                "device_id": exception.device_id,
                "action": action,
                "exception_detail": str(exception)
            },
            exc_info=True
        )
    
    def _send_alarm_notification(self, exception: AlarmException):
        """发送报警通知"""
        from backend.services.websocket_manager import websocket_manager
        
        notification = {
            "type": "exception_notification",
            "level": "alarm",
            "title": f"报警: {type(exception).__name__}",
            "message": str(exception),
            "device_id": exception.device_id,
            "timestamp": datetime.now().isoformat(),
            "requires_action": True,
            "auto_dismiss": False
        }
        
        websocket_manager.broadcast(notification)
        logger.info(f"报警通知已发送 | 设备: {exception.device_id}")
    
    def _send_degraded_notification(self, exception: AlarmException, params: Dict[str, Any]):
        """发送降额运行通知"""
        from backend.services.websocket_manager import websocket_manager
        
        notification = {
            "type": "exception_notification",
            "level": "alarm",
            "title": f"降额运行: {type(exception).__name__}",
            "message": f"{str(exception)} | 设备已进入降额运行模式",
            "device_id": exception.device_id,
            "timestamp": datetime.now().isoformat(),
            "requires_action": True,
            "auto_dismiss": False,
            "degraded_params": params
        }
        
        websocket_manager.broadcast(notification)
        logger.info(f"降额运行通知已发送 | 设备: {exception.device_id}")
    
    def _record_audit_log(self, exception: AlarmException, execution_result: Dict):
        """记录审计日志"""
        from backend.services.audit_log_service import audit_log_service
        
        audit_log_service.record_exception_event(
            exception=exception,
            context={
                "device_id": exception.device_id,
                "exception_level": "alarm",
                "execution_result": execution_result
            }
        )
    
    def _generate_exception_id(self) -> str:
        """生成异常ID"""
        import uuid
        return f"EXC-{datetime.now().strftime('%Y%m%d%H%M%S')}-{uuid.uuid4().hex[:8]}"
```

---

## 致命级保护动作

### 立即停机与数据保存

致命级异常触发最高级别保护动作，立即停止所有设备并保存关键数据。

```python
# backend/services/protection_actions/fatal_actions.py

from typing import Dict, Any, List
from datetime import datetime
from backend.exceptions.exceptions import FatalException
from backend.utils.logger import get_logger

logger = get_logger(__name__)


class FatalProtectionAction:
    """
    致命级保护动作执行器
    
    执行立即停机、数据保存、系统锁止等最高级别保护动作。
    """
    
    CRITICAL_DATA_TYPES: List[str] = [
        "experiment_data",
        "device_status",
        "system_status",
        "audit_logs",
        "configuration",
    ]
    
    def execute(self, exception: FatalException) -> Dict[str, Any]:
        """
        执行致命级保护动作
        
        Args:
            exception: 致命级异常对象
        
        Returns:
            Dict[str, Any]: 执行结果
        
        执行步骤（按优先级顺序）：
        1. 记录致命日志
        2. 全局急停（最高优先级）
        3. 保存关键数据
        4. 发送致命通知
        5. 记录审计日志
        6. 触发系统锁止
        """
        execution_result = {
            "exception_id": self._generate_exception_id(),
            "exception_type": type(exception).__name__,
            "exception_level": "fatal",
            "start_time": datetime.now().isoformat(),
            "actions": []
        }
        
        try:
            self._log_fatal(exception)
            execution_result["actions"].append({
                "action": "log_fatal",
                "status": "success"
            })
            
            emergency_stop_result = self._global_emergency_stop(reason=str(exception))
            execution_result["actions"].append({
                "action": "global_emergency_stop",
                "status": "success",
                "detail": emergency_stop_result
            })
            
            data_save_result = self._save_critical_data()
            execution_result["actions"].append({
                "action": "save_critical_data",
                "status": "success",
                "detail": data_save_result
            })
            
            self._send_fatal_notification(exception)
            execution_result["actions"].append({
                "action": "send_notification",
                "status": "success"
            })
            
            self._record_audit_log(exception, execution_result)
            execution_result["actions"].append({
                "action": "record_audit",
                "status": "success"
            })
            
            self._lock_system()
            execution_result["actions"].append({
                "action": "lock_system",
                "status": "success"
            })
            
            execution_result["status"] = "success"
            execution_result["end_time"] = datetime.now().isoformat()
            
        except Exception as e:
            execution_result["status"] = "failed"
            execution_result["error"] = str(e)
            execution_result["end_time"] = datetime.now().isoformat()
            logger.critical(f"致命级保护动作执行失败: {str(e)}", exc_info=True)
            
            try:
                self._lock_system()
            except Exception:
                pass
        
        return execution_result
    
    def _log_fatal(self, exception: FatalException):
        """记录致命日志"""
        logger.critical(
            f"致命级异常 | 类型: {type(exception).__name__} | "
            f"设备: {exception.device_id or 'N/A'} | "
            f"详情: {str(exception)}",
            extra={
                "exception_type": "fatal",
                "exception_class": type(exception).__name__,
                "device_id": exception.device_id,
                "exception_detail": str(exception)
            },
            exc_info=True
        )
    
    def _global_emergency_stop(self, reason: str) -> Dict[str, Any]:
        """执行全局急停"""
        logger.critical(f"触发全局急停 | 原因: {reason}")
        
        from backend.services.device_manager import device_manager
        
        result = {
            "total_devices": 0,
            "success_count": 0,
            "failed_count": 0,
            "failed_devices": []
        }
        
        devices = device_manager.get_all_devices()
        result["total_devices"] = len(devices)
        
        for device_id, device in devices.items():
            try:
                device.emergency_stop(reason=reason)
                result["success_count"] += 1
                logger.info(f"设备 {device_id} 急停成功")
            except Exception as e:
                result["failed_count"] += 1
                result["failed_devices"].append({
                    "device_id": device_id,
                    "error": str(e)
                })
                logger.error(f"设备 {device_id} 急停失败: {str(e)}", exc_info=True)
        
        logger.critical(
            f"全局急停完成 | 成功: {result['success_count']} | "
            f"失败: {result['failed_count']}"
        )
        
        return result
    
    def _save_critical_data(self) -> Dict[str, Any]:
        """保存关键数据"""
        logger.info("开始保存关键数据...")
        
        result = {
            "start_time": datetime.now().isoformat(),
            "data_types": {}
        }
        
        try:
            self._save_experiment_data()
            result["data_types"]["experiment_data"] = "success"
            
            self._save_device_status()
            result["data_types"]["device_status"] = "success"
            
            self._save_system_status()
            result["data_types"]["system_status"] = "success"
            
            self._save_audit_logs()
            result["data_types"]["audit_logs"] = "success"
            
            self._save_configuration()
            result["data_types"]["configuration"] = "success"
            
            result["status"] = "success"
            result["end_time"] = datetime.now().isoformat()
            
            logger.info("关键数据保存完成")
            
        except Exception as e:
            result["status"] = "failed"
            result["error"] = str(e)
            result["end_time"] = datetime.now().isoformat()
            logger.critical(f"关键数据保存失败: {str(e)}", exc_info=True)
        
        return result
    
    def _save_experiment_data(self):
        """保存实验数据"""
        from backend.services.data_manager import data_manager
        data_manager.save_experiment_data()
        logger.info("实验数据保存完成")
    
    def _save_device_status(self):
        """保存设备状态"""
        from backend.services.device_manager import device_manager
        device_manager.save_all_device_status()
        logger.info("设备状态保存完成")
    
    def _save_system_status(self):
        """保存系统状态"""
        from backend.services.system_manager import system_manager
        system_manager.save_system_status()
        logger.info("系统状态保存完成")
    
    def _save_audit_logs(self):
        """保存审计日志"""
        from backend.services.audit_log_service import audit_log_service
        audit_log_service.flush_logs()
        logger.info("审计日志保存完成")
    
    def _save_configuration(self):
        """保存配置信息"""
        from backend.services.config_manager import config_manager
        config_manager.save_configuration()
        logger.info("配置信息保存完成")
    
    def _send_fatal_notification(self, exception: FatalException):
        """发送致命通知"""
        from backend.services.websocket_manager import websocket_manager
        
        notification = {
            "type": "exception_notification",
            "level": "fatal",
            "title": f"致命异常: {type(exception).__name__}",
            "message": str(exception),
            "device_id": exception.device_id,
            "timestamp": datetime.now().isoformat(),
            "requires_immediate_action": True,
            "system_locked": True
        }
        
        websocket_manager.broadcast(notification)
        logger.info("致命通知已发送")
    
    def _record_audit_log(self, exception: FatalException, execution_result: Dict):
        """记录审计日志"""
        from backend.services.audit_log_service import audit_log_service
        
        audit_log_service.record_exception_event(
            exception=exception,
            context={
                "device_id": exception.device_id,
                "exception_level": "fatal",
                "execution_result": execution_result
            }
        )
    
    def _lock_system(self):
        """触发系统锁止"""
        from backend.services.system_manager import system_manager
        
        logger.critical("系统已锁止，需要管理员手动解锁")
        system_manager.lock_system(reason="fatal_exception")
    
    def _generate_exception_id(self) -> str:
        """生成异常ID"""
        import uuid
        return f"EXC-{datetime.now().strftime('%Y%m%d%H%M%S')}-{uuid.uuid4().hex[:8]}"
```

---

## 统一异常处理器

### 异常处理器架构

```python
# backend/services/exception_handler.py

from typing import Dict, Any
from backend.exceptions.exceptions import (
    ExceptionLevel,
    WarningException,
    AlarmException,
    FatalException
)
from backend.services.exception_classifier import ExceptionClassifier
from backend.services.protection_actions.warning_actions import WarningProtectionAction
from backend.services.protection_actions.alarm_actions import AlarmProtectionAction
from backend.services.protection_actions.fatal_actions import FatalProtectionAction
from backend.utils.logger import get_logger

logger = get_logger(__name__)


class ExceptionHandler:
    """
    全局异常处理器
    
    统一处理所有异常，根据异常等级执行对应的保护动作。
    """
    
    def __init__(self):
        self._warning_action = WarningProtectionAction()
        self._alarm_action = AlarmProtectionAction()
        self._fatal_action = FatalProtectionAction()
    
    def handle(self, exception: Exception) -> Dict[str, Any]:
        """
        处理异常
        
        Args:
            exception: 异常对象
        
        Returns:
            Dict[str, Any]: 处理结果
        
        处理流程：
        1. 判定异常等级
        2. 执行对应保护动作
        3. 返回处理结果
        """
        level = ExceptionClassifier.classify(exception)
        
        logger.info(
            f"异常处理开始 | 类型: {type(exception).__name__} | "
            f"等级: {level.value}"
        )
        
        if level == ExceptionLevel.WARNING:
            result = self._handle_warning(exception)
        elif level == ExceptionLevel.ALARM:
            result = self._handle_alarm(exception)
        else:
            result = self._handle_fatal(exception)
        
        logger.info(
            f"异常处理完成 | 状态: {result.get('status')} | "
            f"异常ID: {result.get('exception_id')}"
        )
        
        return result
    
    def _handle_warning(self, exception: Exception) -> Dict[str, Any]:
        """处理预警级异常"""
        if not isinstance(exception, WarningException):
            exception = WarningException(str(exception))
        
        return self._warning_action.execute(exception)
    
    def _handle_alarm(self, exception: Exception) -> Dict[str, Any]:
        """处理报警级异常"""
        if not isinstance(exception, AlarmException):
            exception = AlarmException(str(exception))
        
        action_type = self._determine_alarm_action_type(exception)
        
        return self._alarm_action.execute(exception, action_type=action_type)
    
    def _handle_fatal(self, exception: Exception) -> Dict[str, Any]:
        """处理致命级异常"""
        if not isinstance(exception, FatalException):
            exception = FatalException(str(exception))
        
        return self._fatal_action.execute(exception)
    
    def _determine_alarm_action_type(self, exception: AlarmException) -> str:
        """判定报警级异常的保护动作类型"""
        from backend.exceptions.exceptions import (
            PositionLimitError,
            DeviceAlarmError,
            CommunicationError
        )
        
        auto_stop_exceptions = (PositionLimitError, DeviceAlarmError, CommunicationError)
        
        if isinstance(exception, auto_stop_exceptions):
            return "auto_stop"
        else:
            return "degraded_operation"


exception_handler = ExceptionHandler()
```

---

## 相关文档

- [返回模块概述](./README.md)
- [异常分级系统](./exception-classification.md)
- [兜底机制](./fallback-mechanisms.md)
- [急停机制设计](../急停机制设计.md)

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本，从原大文件拆分创建 | Agent |

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本，定义预警级、报警级、致命级保护动作 |

---

*CAUC-SEP 自旋电子器件实验平台 | 安全防护*
*版本 0.3.0 | (c) 2025-2026 版权所有*
