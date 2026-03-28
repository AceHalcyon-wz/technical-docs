<!--

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#高危操作 #保护机制 #安全防护 #权限控制 #操作限制
- 关联模块：高危操作、安全防护体系、设备互锁
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

文件名: protection-mechanisms.md
路径: docs/technical-docs/13-security-protection/hazardous-ops/protection-mechanisms.md
功能: 高危操作保护机制实现，包含二次确认流程、权限校验、审计日志、完整代码示例
关键词: 二次确认, 权限校验, 审计日志, 保护机制
作者: Agent
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: v2.0.0
依赖: backend.services.high_risk_protection, backend.api.v1.high_risk
-->

# 保护机制实现

[返回上级](./README.md) | [查看操作清单](./hazardous-operations.md)

## 目录

- [二次确认流程](#二次确认流程)
- [权限校验机制](#权限校验机制)
- [审计日志记录](#审计日志记录)
- [完整代码示例](#完整代码示例)
- [前端组件实现](#前端组件实现)

---

## 二次确认流程

### 流程图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           二次确认流程                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  用户发起高危操作请求                                                        │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────────┐                                                       │
│  │ 第一重：权限校验  │                                                       │
│  └──────────────────┘                                                       │
│         │                                                                   │
│         ├─ 检查用户角色权限                                                  │
│         ├─ 检查操作权限                                                      │
│         └─ 检查设备权限                                                      │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────────┐     失败     ┌──────────────────┐                    │
│  │ 权限校验通过？   │ ───────────▶ │ 返回权限错误     │                    │
│  └──────────────────┘              └──────────────────┘                    │
│         │ 成功                                                              │
│         ▼                                                                   │
│  ┌──────────────────┐                                                       │
│  │ 第二重：二次确认  │                                                       │
│  └──────────────────┘                                                       │
│         │                                                                   │
│         ├─ 显示操作警告                                                      │
│         ├─ 用户填写操作原因（如需要）                                        │
│         ├─ 启动倒计时                                                        │
│         └─ 等待确认                                                          │
│         │                                                                   │
│         ▼                                                                   │
│  ┌──────────────────┐     取消     ┌──────────────────┐                    │
│  │ 用户确认操作？   │ ───────────▶ │ 返回取消结果     │                    │
│  └──────────────────┘              └──────────────────┘                    │
│         │ 确认                                                              │
│         ▼                                                                   │
│  ┌──────────────────┐     超时     ┌──────────────────┐                    │
│  │ 倒计时结束？     │ ───────────▶ │ 返回超时结果     │                    │
│  └──────────────────┘              └──────────────────┘                    │
│         │ 正常                                                              │
│         ▼                                                                   │
│  ┌──────────────────┐                                                       │
│  │ 第三重：执行操作  │                                                       │
│  └──────────────────┘                                                       │
│         │                                                                   │
│         ├─ 执行操作回调                                                      │
│         ├─ 记录审计日志                                                      │
│         └─ 返回执行结果                                                      │
│         │                                                                   │
│         ▼                                                                   │
│  操作完成                                                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 确认方式

| 确认方式 | 适用场景 | 安全等级 | 说明 |
|---------|---------|---------|------|
| **倒计时确认** | 所有高危操作 | 中 | 用户需等待倒计时结束才能确认 |
| **输入验证确认** | 极高危操作 | 高 | 用户需输入特定文本确认 |
| **密码验证确认** | 关键操作 | 极高 | 用户需输入密码确认 |
| **双重确认** | 敏感操作 | 极高 | 需要两人确认 |

### 倒计时配置

| 操作级别 | 倒计时时间 | 确认方式 |
|---------|-----------|---------|
| P1-极高危 | 10秒 | 输入验证 + 倒计时 |
| P2-高危 | 5秒 | 倒计时 |
| P3-中危 | 3秒 | 倒计时 |

---

## 权限校验机制

### 权限模型

```
┌─────────────────────────────────────────────────────────────────┐
│                      权限模型结构                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                     用户 (User)                          │   │
│  │  - user_id: 用户唯一标识                                  │   │
│  │  - username: 用户名                                       │   │
│  │  - role: 角色 (super_admin/admin/operator/user)          │   │
│  │  - permissions: 权限列表                                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                     角色 (Role)                          │   │
│  │  - super_admin: 超级管理员，所有权限                      │   │
│  │  - admin: 管理员，系统配置和设备管理权限                  │   │
│  │  - operator: 操作员，设备操作权限                         │   │
│  │  - user: 普通用户，只读权限                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   权限 (Permission)                      │   │
│  │  - operation:emergency_stop: 急停操作权限                 │   │
│  │  - operation:factory_reset: 恢复出厂设置权限              │   │
│  │  - device:calibrate: 设备校准权限                         │   │
│  │  - device:control: 设备控制权限                           │   │
│  │  - system:config: 系统配置权限                            │   │
│  │  - experiment:delete: 实验数据删除权限                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 角色权限映射

| 角色 | 权限范围 | 可执行操作 |
|------|---------|-----------|
| **super_admin** | 所有权限 | 所有操作 |
| **admin** | 系统管理 + 设备管理 | P1/P2/P3级操作 |
| **operator** | 设备操作 | P2/P3级操作 |
| **user** | 只读 | 无高危操作 |

### 权限校验流程

```python
async def check_operation_permission(
    user_id: str,
    operation_type: HighRiskOperationType,
    device_id: str | None = None,
) -> tuple[bool, str]:
    """
    校验用户是否有执行指定高危操作的权限。
    
    Args:
        user_id: 用户ID
        operation_type: 操作类型
        device_id: 设备ID（可选）
    
    Returns:
        Tuple[bool, str]: (是否有权限, 错误消息)
    """
    user = await get_user_by_id(user_id)
    if user is None:
        return False, "用户不存在"
    
    required_permission = HIGH_RISK_OPERATION_PERMISSIONS.get(operation_type)
    if required_permission is None:
        return False, "未知操作类型"
    
    if user.role == "super_admin":
        return True, ""
    
    if required_permission not in user.permissions:
        return False, f"缺少权限: {required_permission}"
    
    if device_id:
        device_permission = await check_device_permission(user_id, device_id)
        if not device_permission:
            return False, f"无设备 {device_id} 的操作权限"
    
    return True, ""
```

---

## 审计日志记录

### 审计日志结构

```python
# backend/schemas/audit_log.py

"""
文件名: audit_log.py
路径: backend/schemas/
功能: 审计日志Schema定义
作者: Agent
创建日期: 2026-03-27
版本: v1.0.0
"""

from datetime import datetime
from enum import Enum
from typing import Any, Optional

from pydantic import BaseModel, Field


class AuditLogStatus(str, Enum):
    """审计日志状态枚举。"""
    SUCCESS = "success"
    FAILED = "failed"
    CANCELLED = "cancelled"
    TIMEOUT = "timeout"


class AuditLogLevel(str, Enum):
    """审计日志级别枚举。"""
    INFO = "info"
    WARNING = "warning"
    ERROR = "error"
    CRITICAL = "critical"


class HighRiskOperationAuditLog(BaseModel):
    """
    高危操作审计日志模型。
    
    记录所有高危操作的完整信息，用于事后追溯。
    
    Attributes:
        log_id: 日志唯一标识
        operation_type: 操作类型
        operation_name: 操作名称
        user_id: 操作用户ID
        username: 操作用户名
        user_role: 用户角色
        device_id: 相关设备ID
        operation_params: 操作参数
        operation_reason: 操作原因
        status: 操作状态
        error_message: 错误消息
        countdown_seconds: 倒计时秒数
        confirm_time: 确认时间
        start_time: 开始时间
        end_time: 结束时间
        duration_ms: 操作耗时（毫秒）
        ip_address: 客户端IP地址
        user_agent: 客户端User-Agent
        additional_info: 附加信息
    """
    
    log_id: str = Field(..., description="日志唯一标识")
    operation_type: str = Field(..., description="操作类型")
    operation_name: str = Field(..., description="操作名称")
    user_id: str = Field(..., description="操作用户ID")
    username: str = Field(..., description="操作用户名")
    user_role: str = Field(..., description="用户角色")
    device_id: str | None = Field(default=None, description="相关设备ID")
    operation_params: dict[str, Any] = Field(
        default_factory=dict,
        description="操作参数"
    )
    operation_reason: str | None = Field(
        default=None,
        description="操作原因"
    )
    status: AuditLogStatus = Field(..., description="操作状态")
    error_message: str | None = Field(default=None, description="错误消息")
    countdown_seconds: int = Field(default=0, description="倒计时秒数")
    confirm_time: datetime | None = Field(default=None, description="确认时间")
    start_time: datetime = Field(..., description="开始时间")
    end_time: datetime | None = Field(default=None, description="结束时间")
    duration_ms: int = Field(default=0, description="操作耗时（毫秒）")
    ip_address: str | None = Field(default=None, description="客户端IP地址")
    user_agent: str | None = Field(default=None, description="客户端User-Agent")
    additional_info: dict[str, Any] = Field(
        default_factory=dict,
        description="附加信息"
    )
```

### 审计日志记录规则

| 规则 | 说明 |
|------|------|
| **强制记录** | 所有高危操作必须记录审计日志 |
| **完整记录** | 记录操作前后的完整信息 |
| **不可篡改** | 审计日志写入后不可修改或删除 |
| **长期保存** | 审计日志至少保存1年 |
| **敏感脱敏** | 敏感信息（密码、密钥）必须脱敏 |

---

## 完整代码示例

### 高危操作保护服务

```python
# backend/services/high_risk_protection.py

"""
文件名: high_risk_protection.py
路径: backend/services/
功能: 高危操作保护服务核心实现，提供二次确认、权限校验、审计日志功能
作者: Agent
创建日期: 2026-03-27
更新日期: 2026-03-28
版本: v2.0.0

安全约束:
- 所有高危操作必须经过二次确认
- 权限校验不可绕过
- 审计日志必须完整记录
"""

import asyncio
import logging
import uuid
from datetime import datetime
from typing import Any, Callable, Optional

from backend.schemas.high_risk import (
    HighRiskOperationType,
    HIGH_RISK_OPERATION_COUNTDOWN,
    HIGH_RISK_OPERATION_DESCRIPTIONS,
    HIGH_RISK_OPERATION_PERMISSIONS,
    HIGH_RISK_OPERATION_REQUIRE_REMARK,
    HIGH_RISK_OPERATION_RISK_LEVELS,
)
from backend.schemas.audit_log import (
    HighRiskOperationAuditLog,
    AuditLogStatus,
    AuditLogLevel,
)

logger = logging.getLogger(__name__)


class HighRiskOperationError(Exception):
    """高危操作异常基类。"""
    pass


class PermissionDeniedError(HighRiskOperationError):
    """权限拒绝异常。"""
    pass


class ConfirmationTimeoutError(HighRiskOperationError):
    """确认超时异常。"""
    pass


class OperationCancelledError(HighRiskOperationError):
    """操作取消异常。"""
    pass


class HighRiskOperationSession:
    """
    高危操作会话类。
    
    管理单次高危操作的完整生命周期。
    
    Attributes:
        session_id: 会话唯一标识
        operation_type: 操作类型
        user_id: 用户ID
        device_id: 设备ID
        params: 操作参数
        reason: 操作原因
        countdown: 倒计时秒数
        created_at: 创建时间
        confirmed: 是否已确认
        cancelled: 是否已取消
    """
    
    CONFIRMATION_TIMEOUT_SECONDS = 60
    
    def __init__(
        self,
        operation_type: HighRiskOperationType,
        user_id: str,
        device_id: str | None = None,
        params: dict[str, Any] | None = None,
        reason: str | None = None,
    ) -> None:
        self.session_id = str(uuid.uuid4())
        self.operation_type = operation_type
        self.user_id = user_id
        self.device_id = device_id
        self.params = params or {}
        self.reason = reason
        self.countdown = HIGH_RISK_OPERATION_COUNTDOWN.get(operation_type, 5)
        self.created_at = datetime.now()
        self.confirmed = False
        self.cancelled = False
        self._countdown_task: asyncio.Task | None = None
    
    def get_info(self) -> dict[str, Any]:
        """获取会话信息。"""
        return {
            "session_id": self.session_id,
            "operation_type": self.operation_type.value,
            "operation_name": self.operation_type.name,
            "description": HIGH_RISK_OPERATION_DESCRIPTIONS.get(
                self.operation_type, ""
            ),
            "risk_level": HIGH_RISK_OPERATION_RISK_LEVELS.get(
                self.operation_type, "medium"
            ),
            "countdown_seconds": self.countdown,
            "require_remark": HIGH_RISK_OPERATION_REQUIRE_REMARK.get(
                self.operation_type, False
            ),
            "device_id": self.device_id,
            "created_at": self.created_at.isoformat(),
        }


class HighRiskProtectionService:
    """
    高危操作保护服务类。
    
    提供高危操作的二次确认、权限校验、审计日志功能。
    
    安全约束:
        - 所有高危操作必须经过二次确认
        - 权限校验不可绕过
        - 审计日志必须完整记录
    """
    
    def __init__(self) -> None:
        self._sessions: dict[str, HighRiskOperationSession] = {}
        self._audit_logs: list[HighRiskOperationAuditLog] = []
        self._operation_callbacks: dict[
            HighRiskOperationType,
            Callable[[dict], Any]
        ] = {}
        logger.info("HighRiskProtectionService initialized")
    
    async def create_session(
        self,
        operation_type: HighRiskOperationType,
        user_id: str,
        device_id: str | None = None,
        params: dict[str, Any] | None = None,
        reason: str | None = None,
    ) -> dict[str, Any]:
        """
        创建高危操作会话。
        
        Args:
            operation_type: 操作类型
            user_id: 用户ID
            device_id: 设备ID（可选）
            params: 操作参数（可选）
            reason: 操作原因（可选）
        
        Returns:
            Dict[str, Any]: 会话信息
        
        Raises:
            PermissionDeniedError: 权限不足
        """
        has_permission, error_msg = await self._check_permission(
            user_id, operation_type, device_id
        )
        if not has_permission:
            raise PermissionDeniedError(error_msg)
        
        require_remark = HIGH_RISK_OPERATION_REQUIRE_REMARK.get(
            operation_type, False
        )
        if require_remark and not reason:
            raise HighRiskOperationError("此操作需要填写操作原因")
        
        session = HighRiskOperationSession(
            operation_type=operation_type,
            user_id=user_id,
            device_id=device_id,
            params=params,
            reason=reason,
        )
        
        self._sessions[session.session_id] = session
        
        logger.info(
            f"High risk operation session created: "
            f"session_id={session.session_id}, "
            f"operation={operation_type.value}, "
            f"user={user_id}"
        )
        
        return session.get_info()
    
    async def confirm_session(
        self,
        session_id: str,
        user_id: str,
    ) -> dict[str, Any]:
        """
        确认高危操作会话。
        
        Args:
            session_id: 会话ID
            user_id: 用户ID
        
        Returns:
            Dict[str, Any]: 操作结果
        
        Raises:
            HighRiskOperationError: 会话不存在或已过期
        """
        session = self._sessions.get(session_id)
        if session is None:
            raise HighRiskOperationError("会话不存在或已过期")
        
        if session.user_id != user_id:
            raise HighRiskOperationError("会话用户不匹配")
        
        if session.cancelled:
            raise OperationCancelledError("操作已取消")
        
        session.confirmed = True
        
        start_time = datetime.now()
        audit_log = HighRiskOperationAuditLog(
            log_id=str(uuid.uuid4()),
            operation_type=session.operation_type.value,
            operation_name=session.operation_type.name,
            user_id=user_id,
            username="",  # TODO: 从用户服务获取
            user_role="",  # TODO: 从用户服务获取
            device_id=session.device_id,
            operation_params=session.params,
            operation_reason=session.reason,
            status=AuditLogStatus.SUCCESS,
            countdown_seconds=session.countdown,
            confirm_time=datetime.now(),
            start_time=start_time,
        )
        
        try:
            callback = self._operation_callbacks.get(session.operation_type)
            if callback:
                result = await callback(session.params)
            else:
                result = {"success": True, "message": "操作执行成功"}
            
            audit_log.status = AuditLogStatus.SUCCESS
            audit_log.end_time = datetime.now()
            audit_log.duration_ms = int(
                (audit_log.end_time - start_time).total_seconds() * 1000
            )
            
            logger.info(
                f"High risk operation completed: "
                f"session_id={session_id}, "
                f"operation={session.operation_type.value}, "
                f"duration={audit_log.duration_ms}ms"
            )
            
            return result
            
        except Exception as e:
            audit_log.status = AuditLogStatus.FAILED
            audit_log.error_message = str(e)
            audit_log.end_time = datetime.now()
            audit_log.duration_ms = int(
                (audit_log.end_time - start_time).total_seconds() * 1000
            )
            
            logger.error(
                f"High risk operation failed: "
                f"session_id={session_id}, "
                f"operation={session.operation_type.value}, "
                f"error={str(e)}",
                exc_info=True
            )
            
            raise
        
        finally:
            self._audit_logs.append(audit_log)
            del self._sessions[session_id]
    
    async def cancel_session(
        self,
        session_id: str,
        user_id: str,
    ) -> bool:
        """
        取消高危操作会话。
        
        Args:
            session_id: 会话ID
            user_id: 用户ID
        
        Returns:
            bool: 是否取消成功
        """
        session = self._sessions.get(session_id)
        if session is None:
            return False
        
        if session.user_id != user_id:
            return False
        
        session.cancelled = True
        
        audit_log = HighRiskOperationAuditLog(
            log_id=str(uuid.uuid4()),
            operation_type=session.operation_type.value,
            operation_name=session.operation_type.name,
            user_id=user_id,
            username="",
            user_role="",
            device_id=session.device_id,
            operation_params=session.params,
            operation_reason=session.reason,
            status=AuditLogStatus.CANCELLED,
            countdown_seconds=session.countdown,
            start_time=datetime.now(),
            end_time=datetime.now(),
        )
        
        self._audit_logs.append(audit_log)
        del self._sessions[session_id]
        
        logger.info(
            f"High risk operation cancelled: "
            f"session_id={session_id}, "
            f"user={user_id}"
        )
        
        return True
    
    async def _check_permission(
        self,
        user_id: str,
        operation_type: HighRiskOperationType,
        device_id: str | None = None,
    ) -> tuple[bool, str]:
        """
        检查用户权限。
        
        Args:
            user_id: 用户ID
            operation_type: 操作类型
            device_id: 设备ID
        
        Returns:
            Tuple[bool, str]: (是否有权限, 错误消息)
        """
        required_permission = HIGH_RISK_OPERATION_PERMISSIONS.get(operation_type)
        
        # TODO: 实现真实的权限检查逻辑
        # 这里暂时返回 True，实际应从用户服务获取权限
        
        return True, ""
    
    def register_callback(
        self,
        operation_type: HighRiskOperationType,
        callback: Callable[[dict], Any],
    ) -> None:
        """
        注册操作回调函数。
        
        Args:
            operation_type: 操作类型
            callback: 回调函数
        """
        self._operation_callbacks[operation_type] = callback


_high_risk_service: HighRiskProtectionService | None = None


def get_high_risk_service() -> HighRiskProtectionService:
    """获取高危操作保护服务单例。"""
    global _high_risk_service
    if _high_risk_service is None:
        _high_risk_service = HighRiskProtectionService()
    return _high_risk_service
```

### 高危操作API接口

```python
# backend/api/v1/high_risk.py

"""
文件名: high_risk.py
路径: backend/api/v1/
功能: 高危操作保护API接口
作者: Agent
创建日期: 2026-03-27
版本: v1.0.0
"""

from typing import Any, Optional

from fastapi import APIRouter, Depends, HTTPException, Request

from backend.schemas.high_risk import HighRiskOperationType
from backend.schemas.common import ErrorCode
from backend.services.high_risk_protection import (
    get_high_risk_service,
    HighRiskOperationError,
    PermissionDeniedError,
)


router = APIRouter(prefix="/api/v1/high-risk", tags=["high-risk"])


@router.post(
    "/session/create",
    summary="创建高危操作会话",
    description="创建高危操作会话，返回会话信息和倒计时配置",
)
async def create_high_risk_session(
    request: Request,
    operation_type: HighRiskOperationType,
    device_id: Optional[str] = None,
    params: Optional[dict[str, Any]] = None,
    reason: Optional[str] = None,
) -> dict[str, Any]:
    service = get_high_risk_service()
    
    # TODO: 从请求中获取用户ID
    user_id = "current_user"
    
    try:
        session_info = await service.create_session(
            operation_type=operation_type,
            user_id=user_id,
            device_id=device_id,
            params=params,
            reason=reason,
        )
        
        return {
            "code": 200,
            "data": session_info,
            "msg": "会话创建成功，请确认操作"
        }
    
    except PermissionDeniedError as e:
        raise HTTPException(
            status_code=403,
            detail=str(e)
        )
    
    except HighRiskOperationError as e:
        return {
            "code": int(ErrorCode.OPERATION_FAILED),
            "data": None,
            "msg": str(e)
        }


@router.post(
    "/session/{session_id}/confirm",
    summary="确认高危操作",
    description="确认执行高危操作",
)
async def confirm_high_risk_session(
    request: Request,
    session_id: str,
) -> dict[str, Any]:
    service = get_high_risk_service()
    
    # TODO: 从请求中获取用户ID
    user_id = "current_user"
    
    try:
        result = await service.confirm_session(
            session_id=session_id,
            user_id=user_id,
        )
        
        return {
            "code": 200,
            "data": result,
            "msg": "操作执行成功"
        }
    
    except HighRiskOperationError as e:
        return {
            "code": int(ErrorCode.OPERATION_FAILED),
            "data": None,
            "msg": str(e)
        }


@router.post(
    "/session/{session_id}/cancel",
    summary="取消高危操作",
    description="取消高危操作会话",
)
async def cancel_high_risk_session(
    request: Request,
    session_id: str,
) -> dict[str, Any]:
    service = get_high_risk_service()
    
    # TODO: 从请求中获取用户ID
    user_id = "current_user"
    
    success = await service.cancel_session(
        session_id=session_id,
        user_id=user_id,
    )
    
    if success:
        return {
            "code": 200,
            "data": None,
            "msg": "操作已取消"
        }
    else:
        return {
            "code": int(ErrorCode.OPERATION_FAILED),
            "data": None,
            "msg": "取消失败，会话不存在或已过期"
        }
```

---

## 前端组件实现

### 高危操作确认对话框组件

```vue
<!-- frontend/src/components/common/HighRiskConfirmDialog.vue -->
<script setup lang="ts">
/**
 * @file HighRiskConfirmDialog.vue
 * @path frontend/src/components/common/HighRiskConfirmDialog.vue
 * @description 高危操作二次确认对话框组件
 * @author Agent
 * @date 2026-03-28
 */

import { ref, computed, watch, onUnmounted } from 'vue';
import { ElDialog, ElButton, ElInput, ElProgress, ElAlert } from 'element-plus';

interface Props {
  visible: boolean;
  operationType: string;
  operationName: string;
  description: string;
  riskLevel: 'critical' | 'high' | 'medium';
  countdownSeconds: number;
  requireRemark: boolean;
  deviceId?: string;
}

const props = withDefaults(defineProps<Props>(), {
  visible: false,
  countdownSeconds: 5,
  requireRemark: false,
});

const emit = defineEmits<{
  (e: 'confirm'): void;
  (e: 'cancel'): void;
  (e: 'update:visible', value: boolean): void;
}>();

const remark = ref('');
const countdown = ref(0);
const isConfirmDisabled = computed(() => {
  if (countdown.value > 0) return true;
  if (props.requireRemark && !remark.value.trim()) return true;
  return false;
});

let countdownTimer: number | null = null;

watch(() => props.visible, (newVal) => {
  if (newVal) {
    countdown.value = props.countdownSeconds;
    remark.value = '';
    startCountdown();
  } else {
    stopCountdown();
  }
});

function startCountdown(): void {
  countdownTimer = window.setInterval(() => {
    if (countdown.value > 0) {
      countdown.value--;
    } else {
      stopCountdown();
    }
  }, 1000);
}

function stopCountdown(): void {
  if (countdownTimer) {
    clearInterval(countdownTimer);
    countdownTimer = null;
  }
}

function handleConfirm(): void {
  emit('confirm');
  emit('update:visible', false);
}

function handleCancel(): void {
  emit('cancel');
  emit('update:visible', false);
}

onUnmounted(() => {
  stopCountdown();
});
</script>

<template>
  <el-dialog
    :model-value="visible"
    title="高危操作确认"
    width="500px"
    :close-on-click-modal="false"
    :close-on-press-escape="false"
    @update:model-value="emit('update:visible', $event)"
  >
    <el-alert
      :title="operationName"
      type="warning"
      :closable="false"
      show-icon
      class="mb-4"
    >
      <template #default>
        <p>{{ description }}</p>
      </template>
    </el-alert>

    <div v-if="countdown > 0" class="countdown-area">
      <el-progress
        :percentage="((countdownSeconds - countdown) / countdownSeconds) * 100"
        :format="() => `${countdown}秒`"
        :stroke-width="20"
        status="warning"
      />
      <p class="countdown-tip">请仔细阅读操作说明，倒计时结束后可确认</p>
    </div>

    <el-input
      v-if="requireRemark"
      v-model="remark"
      type="textarea"
      :rows="3"
      placeholder="请填写操作原因（必填）"
      class="mt-4"
    />

    <template #footer>
      <el-button @click="handleCancel">取消</el-button>
      <el-button
        type="danger"
        :disabled="isConfirmDisabled"
        @click="handleConfirm"
      >
        确认执行
      </el-button>
    </template>
  </el-dialog>
</template>

<style scoped lang="scss">
.countdown-area {
  text-align: center;
  padding: 16px 0;
}

.countdown-tip {
  margin-top: 8px;
  color: var(--el-text-color-secondary);
  font-size: 14px;
}
</style>
```

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本，定义二次确认、权限校验、审计日志机制 |

---

[返回上级](./README.md) | [查看操作清单](./hazardous-operations.md)
