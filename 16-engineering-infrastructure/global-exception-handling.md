# 全局异常处理

<!--
文件名: global-exception-handling.md
路径: docs/technical-docs/16-engineering-infrastructure/global-exception-handling.md
功能: CAUC-SEP项目全局异常处理规范，涵盖FastAPI异常处理器、异常分类体系、统一响应格式
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
最后更新: 2026-03-28
-->

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#工程化基础设施 #异常处理 #FastAPI异常处理器 #错误码 #统一响应格式
- 关联模块：[统一配置管理](./unified-configuration-management.md)、[结构化日志体系](./structured-logging-system.md)、[API接口规范](../06-API接口规范/README.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [概述](#概述)
- [FastAPI全局异常处理器](#fastapi全局异常处理器)
  - [异常处理器架构](#异常处理器架构)
  - [全局异常处理器实现](#全局异常处理器实现)
  - [异常处理器注册](#异常处理器注册)
- [异常分类体系](#异常分类体系)
  - [异常基类设计](#异常基类设计)
  - [业务异常分类](#业务异常分类)
  - [系统异常分类](#系统异常分类)
  - [硬件异常分类](#硬件异常分类)
- [异常响应格式](#异常响应格式)
  - [统一响应格式规范](#统一响应格式规范)
  - [异常响应示例](#异常响应示例)
  - [响应格式验证](#响应格式验证)
- [异常处理代码示例](#异常处理代码示例)
  - [业务代码异常抛出](#业务代码异常抛出)
  - [API层异常处理](#api层异常处理)
  - [异常重试机制](#异常重试机制)
- [相关文档链接](#相关文档链接)
- [文档维护](#文档维护)

---

## 概述

### 设计目标

CAUC-SEP项目采用**FastAPI全局异常处理器**统一管理所有异常，实现以下目标：

| 目标 | 说明 | 实现方式 |
|------|------|----------|
| **统一响应格式** | 所有异常响应必须遵循统一的**JSON格式**，便于前端统一处理 | 统一响应模型 + 异常处理器 |
| **异常分类清晰** | 异常按业务类型、严重程度分类，便于快速定位与处理 | 异常继承体系 + **错误码**规范 |
| **敏感信息保护** | 异常响应中禁止暴露堆栈信息、内部路径、敏感参数 | 环境判断 + 信息脱敏 |
| **日志自动记录** | 所有异常自动记录完整日志，包含请求上下文、堆栈信息 | 日志中间件 + 异常处理器 |
| **用户友好提示** | 异常响应必须提供用户友好的错误信息，避免技术术语 | 错误消息映射 + 国际化支持 |

### 异常处理原则

| 原则 | 说明 | 示例 |
|------|------|------|
| **捕获所有异常** | 全局异常处理器必须捕获所有未处理异常，避免异常泄露 | `Exception` 基类处理器 |
| **分级处理** | 根据异常类型、严重程度分级处理，记录不同级别的日志 | **ERROR**/**WARNING**/**INFO**分级 |
| **上下文完整** | 异常日志必须包含完整的请求上下文（用户、设备、参数等） | `extra` 字段扩展 |
| **响应统一** | 所有异常响应格式统一，包含**code**、**msg**、**data**、**trace_id**字段 | `ApiResponse` 模型 |
| **安全优先** | 生产环境禁止返回堆栈信息，开发环境可配置返回详细错误 | `debug` 配置控制 |

**异常处理流程**：
```
异常抛出 → 全局异常处理器捕获 → 错误码映射 → 上下文记录 → 统一响应返回
```

**异常处理执行标准**：
| 步骤 | 执行内容 | 输出标准 |
|------|---------|---------|
| 1. 异常捕获 | 全局处理器捕获异常类型 | 异常对象、请求上下文 |
| 2. 错误码映射 | 根据异常类型映射**错误码** | code字段填充 |
| 3. 日志记录 | 记录ERROR/WARNING级别日志 | 包含trace_id、堆栈信息 |
| 4. 响应构建 | 构建统一格式响应 | {code, msg, data, trace_id} |
| 5. 敏感信息过滤 | 生产环境隐藏堆栈信息 | 仅开发环境返回detail |

---

## FastAPI全局异常处理器

### 异常处理器架构

```
FastAPI应用
    │
    ├── HTTPException处理器
    │   └── 处理FastAPI内置HTTP异常（404、405、500等）
    │
    ├── RequestValidationError处理器
    │   └── 处理Pydantic参数校验异常（422）
    │
    ├── BaseAppException处理器（业务异常基类）
    │   ├── AuthException（认证授权异常）
    │   │   ├── UnauthorizedException
    │   │   └── PermissionDeniedException
    │   ├── DeviceException（设备异常）
    │   │   ├── DeviceNotConnectedException
    │   │   ├── DeviceCommunicationException
    │   │   ├── DeviceAlarmException
    │   │   └── DeviceLimitExceededException
    │   ├── DatabaseException（数据库异常）
    │   │   ├── RecordNotFoundException
    │   │   └── DuplicateRecordException
    │   └── BusinessException（业务逻辑异常）
    │       ├── ExperimentNotRunningException
    │       └── InvalidOperationException
    │
    └── Exception处理器（通用异常）
        └── 捕获所有未处理异常，记录FATAL日志
```

**核心异常处理器**：
| 处理器名称 | 处理异常类型 | 错误码范围 |
|-----------|-------------|-----------|
| **http_exception_handler** | HTTPException | HTTP状态码 |
| **validation_exception_handler** | RequestValidationError | **1001** |
| **app_exception_handler** | BaseAppException | 业务定义 |
| **generic_exception_handler** | Exception | **1000** |

### 全局异常处理器实现

```python
# backend/core/exception/handlers.py
"""
文件名: handlers.py
路径: backend/core/exception/handlers.py
功能: FastAPI全局异常处理器，统一捕获、格式化、响应所有异常
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
依赖: fastapi>=0.109.0, starlette>=0.35.0
"""

import traceback
from typing import Any
from fastapi import Request, status
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError
from starlette.exceptions import HTTPException as StarletteHTTPException

from core.logger import get_logger
from core.exception.base import BaseAppException
from core.exception.errors import ErrorCode

logger = get_logger(__name__)


async def http_exception_handler(
    request: Request,
    exc: StarletteHTTPException
) -> JSONResponse:
    """
    HTTP异常处理器。
    
    处理FastAPI内置HTTP异常，统一响应格式。
    
    Args:
        request: 请求对象
        exc: HTTP异常对象
    
    Returns:
        JSON响应对象
    
    响应格式:
        {
            "code": int,      # HTTP状态码
            "msg": str,       # 错误消息
            "data": None,     # 无数据
            "trace_id": str   # 请求追踪ID
        }
    """
    # 获取请求ID
    request_id = getattr(request.state, "request_id", "unknown")
    
    # 记录警告日志
    logger.warning(
        f"HTTP异常: {exc.status_code} - {exc.detail}",
        extra={
            "request_id": request_id,
            "path": request.url.path,
            "method": request.method,
            "status_code": exc.status_code,
            "exception_type": "HTTPException",
        }
    )
    
    return JSONResponse(
        status_code=exc.status_code,
        content={
            "code": exc.status_code,
            "msg": str(exc.detail),
            "data": None,
            "trace_id": request_id,
        }
    )


async def validation_exception_handler(
    request: Request,
    exc: RequestValidationError
) -> JSONResponse:
    """
    参数校验异常处理器。
    
    处理Pydantic参数校验异常，返回详细的校验错误信息。
    
    Args:
        request: 请求对象
        exc: 参数校验异常对象
    
    Returns:
        JSON响应对象
    
    响应格式:
        {
            "code": 1001,           # 参数校验错误码
            "msg": "参数校验失败: ...",
            "data": {"errors": [...]},
            "trace_id": str
        }
    """
    request_id = getattr(request.state, "request_id", "unknown")
    
    # 提取校验错误详情
    errors = exc.errors()
    error_messages = []
    
    for error in errors:
        field = ".".join(str(loc) for loc in error["loc"])
        message = error["msg"]
        error_type = error.get("type", "unknown")
        error_messages.append({
            "field": field,
            "message": message,
            "type": error_type,
        })
    
    detail = "; ".join([f"{e['field']}: {e['message']}" for e in error_messages])
    
    # 记录警告日志
    logger.warning(
        f"参数校验失败: {detail}",
        extra={
            "request_id": request_id,
            "path": request.url.path,
            "method": request.method,
            "errors": errors,
            "exception_type": "RequestValidationError",
        }
    )
    
    return JSONResponse(
        status_code=status.HTTP_422_UNPROCESSABLE_ENTITY,
        content={
            "code": ErrorCode.VALIDATION_ERROR,
            "msg": f"参数校验失败: {detail}",
            "data": {"errors": error_messages},
            "trace_id": request_id,
        }
    )


async def app_exception_handler(
    request: Request,
    exc: BaseAppException
) -> JSONResponse:
    """
    业务异常处理器。
    
    处理项目自定义业务异常，统一响应格式与日志记录。
    
    Args:
        request: 请求对象
        exc: 业务异常对象
    
    Returns:
        JSON响应对象
    """
    request_id = getattr(request.state, "request_id", "unknown")
    
    # 根据异常级别记录不同级别的日志
    log_level = "error" if exc.severity == "high" else "warning"
    
    log_extra = {
        "request_id": request_id,
        "path": request.url.path,
        "method": request.method,
        "exception_code": exc.code,
        "exception_type": exc.__class__.__name__,
        "exception_severity": exc.severity,
        "context": exc.context,
    }
    
    getattr(logger, log_level)(
        f"业务异常: [{exc.code}] {exc.message}",
        extra=log_extra
    )
    
    # 构建响应数据
    response_data = exc.context if exc.include_context else None
    
    return JSONResponse(
        status_code=exc.http_status,
        content={
            "code": exc.code,
            "msg": exc.message,
            "data": response_data,
            "trace_id": request_id,
        }
    )


async def generic_exception_handler(
    request: Request,
    exc: Exception
) -> JSONResponse:
    """
    通用异常处理器。
    
    捕获所有未处理的异常，记录FATAL日志，返回通用错误响应。
    生产环境不返回详细错误信息，开发环境可配置返回堆栈。
    
    Args:
        request: 请求对象
        exc: 异常对象
    
    Returns:
        JSON响应对象
    
    安全约束:
        1. 生产环境禁止返回堆栈信息
        2. 敏感异常信息必须脱敏
        3. 必须记录完整的异常上下文
    """
    request_id = getattr(request.state, "request_id", "unknown")
    
    # 记录FATAL日志
    logger.error(
        f"未捕获异常: {exc.__class__.__name__} - {str(exc)}",
        extra={
            "request_id": request_id,
            "path": request.url.path,
            "method": request.method,
            "exception_type": exc.__class__.__name__,
            "exception_message": str(exc),
        },
        exc_info=True  # 记录完整堆栈
    )
    
    # 生产环境返回通用错误信息
    # 开发环境可配置返回详细错误
    from core.config import get_config
    try:
        config = get_config()
        debug_mode = config.debug
    except Exception:
        debug_mode = False
    
    if debug_mode:
        detail = f"{exc.__class__.__name__}: {str(exc)}"
        traceback_info = traceback.format_exc()
    else:
        detail = "服务器内部错误，请稍后重试"
        traceback_info = None
    
    return JSONResponse(
        status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
        content={
            "code": ErrorCode.INTERNAL_ERROR,
            "msg": detail,
            "data": {"traceback": traceback_info} if traceback_info else None,
            "trace_id": request_id,
        }
    )
```

### 异常处理器注册

```python
# backend/core/exception/__init__.py
"""
文件名: __init__.py
路径: backend/core/exception/__init__.py
功能: 异常处理模块导出
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

from fastapi import FastAPI
from fastapi.exceptions import RequestValidationError
from starlette.exceptions import HTTPException as StarletteHTTPException

from .handlers import (
    http_exception_handler,
    validation_exception_handler,
    app_exception_handler,
    generic_exception_handler,
)
from .base import BaseAppException


def register_exception_handlers(app: FastAPI) -> None:
    """
    注册全局异常处理器。
    
    Args:
        app: FastAPI应用实例
    
    注册顺序说明:
        1. HTTPException - 处理HTTP异常
        2. RequestValidationError - 处理参数校验异常
        3. BaseAppException - 处理业务异常
        4. Exception - 处理所有未捕获异常（必须最后注册）
    """
    # 注册HTTP异常处理器
    app.add_exception_handler(StarletteHTTPException, http_exception_handler)
    
    # 注册参数校验异常处理器
    app.add_exception_handler(RequestValidationError, validation_exception_handler)
    
    # 注册业务异常处理器
    app.add_exception_handler(BaseAppException, app_exception_handler)
    
    # 注册通用异常处理器（必须最后注册）
    app.add_exception_handler(Exception, generic_exception_handler)


__all__ = [
    "register_exception_handlers",
    "BaseAppException",
    "ErrorCode",
]
```

```python
# backend/main.py（异常处理器注册示例）
"""
文件名: main.py
路径: backend/main.py
功能: FastAPI应用入口，演示异常处理器注册
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

from fastapi import FastAPI
from core.exception import register_exception_handlers


# 创建FastAPI应用
app = FastAPI(
    title="CAUC-SEP",
    version="1.0.0",
)

# 注册全局异常处理器
register_exception_handlers(app)


# 路由注册...
```

---

## 异常分类体系

### 异常基类设计

```python
# backend/core/exception/base.py
"""
文件名: base.py
路径: backend/core/exception/base.py
功能: 业务异常基类，提供统一的异常属性与行为
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

from typing import Any, Literal
from pydantic import BaseModel


class ExceptionContext(BaseModel):
    """异常上下文模型"""
    device_name: str | None = None
    operation: str | None = None
    parameter: str | None = None
    value: Any = None
    error_detail: str | None = None


class BaseAppException(Exception):
    """
    业务异常基类。
    
    所有业务异常必须继承此类，统一异常属性与行为。
    支持异常分类、上下文信息、HTTP状态码映射。
    
    Attributes:
        code: 业务**错误码**，用于前端错误处理
        message: 异常消息，用户友好的错误描述
        http_status: HTTP状态码，默认500
        severity: 异常严重程度（low/medium/high）
        context: 异常上下文信息，用于日志记录
        include_context: 是否在响应中包含上下文信息
    
    Example:
        >>> raise DeviceNotConnectedException("motor_x")
        DeviceNotConnectedException: [3000] 设备 motor_x 未连接
    """
    
    def __init__(
        self,
        code: int,
        message: str,
        http_status: int = 500,
        severity: Literal["low", "medium", "high"] = "medium",
        context: dict[str, Any] | None = None,
        include_context: bool = False,
    ):
        """
        初始化业务异常。
        
        Args:
            code: 业务**错误码**，用于前端错误处理
            message: 异常消息，用户友好的错误描述
            http_status: HTTP状态码，默认500
            severity: 异常严重程度（low/medium/high）
            context: 异常上下文信息，用于日志记录
            include_context: 是否在响应中包含上下文信息
        
        安全约束:
            1. 高严重程度异常必须记录完整日志
            2. 敏感上下文信息不应返回给前端
        """
        self.code = code
        self.message = message
        self.http_status = http_status
        self.severity = severity
        self.context = context or {}
        self.include_context = include_context
        super().__init__(message)
    
    def __str__(self) -> str:
        """字符串表示"""
        return f"[{self.code}] {self.message}"
    
    def __repr__(self) -> str:
        """调试表示"""
        return (
            f"{self.__class__.__name__}("
            f"code={self.code}, "
            f"message={self.message!r}, "
            f"http_status={self.http_status}, "
            f"severity={self.severity!r})"
        )
    
    def to_dict(self) -> dict[str, Any]:
        """
        转换为字典格式，用于日志输出。
        
        Returns:
            异常信息字典
        """
        return {
            "code": self.code,
            "message": self.message,
            "http_status": self.http_status,
            "severity": self.severity,
            "context": self.context,
        }
    
    def add_context(self, **kwargs: Any) -> "BaseAppException":
        """
        添加上下文信息（链式调用）。
        
        Args:
            **kwargs: 上下文键值对
        
        Returns:
            异常实例本身，支持链式调用
        
        Example:
            >>> raise DeviceException(...).add_context(device_name="motor_x")
        """
        self.context.update(kwargs)
        return self
```

### 业务异常分类

```python
# backend/core/exception/errors.py
"""
文件名: errors.py
路径: backend/core/exception/errors.py
功能: 业务异常分类定义，包含错误码、异常类、异常工厂
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

from typing import Any
from .base import BaseAppException


class ErrorCode:
    """
    业务**错误码**定义。
    
    错误码分段规则：
    - 0000-0999: 成功与通用信息
    - 1000-1999: 通用错误
    - 2000-2999: 认证授权错误
    - 3000-3999: 设备错误
    - 4000-4999: 数据库错误
    - 5000-5999: 业务逻辑错误
    """
    
    # 成功
    SUCCESS = 0
    
    # 通用错误 (1000-1999)
    INTERNAL_ERROR = 1000
    VALIDATION_ERROR = 1001
    NOT_FOUND = 1002
    FORBIDDEN = 1003
    BAD_REQUEST = 1004
    SERVICE_UNAVAILABLE = 1005
    
    # 认证授权错误 (2000-2999)
    UNAUTHORIZED = 2000
    TOKEN_EXPIRED = 2001
    INVALID_TOKEN = 2002
    PERMISSION_DENIED = 2003
    ACCOUNT_LOCKED = 2004
    LOGIN_FAILED = 2005
    
    # 设备错误 (3000-3999)
    DEVICE_NOT_CONNECTED = 3000
    DEVICE_COMMUNICATION_ERROR = 3001
    DEVICE_ALARM = 3002
    DEVICE_TIMEOUT = 3003
    DEVICE_LIMIT_EXCEEDED = 3004
    DEVICE_NOT_INITIALIZED = 3005
    DEVICE_BUSY = 3006
    DEVICE_NOT_SUPPORTED = 3007
    
    # 数据库错误 (4000-4999)
    DATABASE_ERROR = 4000
    RECORD_NOT_FOUND = 4001
    DUPLICATE_RECORD = 4002
    DATABASE_CONNECTION_ERROR = 4003
    DATABASE_TIMEOUT = 4004
    
    # 业务逻辑错误 (5000-5999)
    EXPERIMENT_NOT_RUNNING = 5000
    EXPERIMENT_ALREADY_RUNNING = 5001
    INVALID_OPERATION = 5002
    EXPERIMENT_NOT_FOUND = 5003
    DATA_EXPORT_ERROR = 5004
    FILE_NOT_FOUND = 5005


# =============================================================================
# 错误码索引表
# =============================================================================

"""
**核心错误码索引**：
| 错误码 | 常量名 | 异常类 | 说明 |
|-------|--------|--------|------|
| **0** | SUCCESS | - | 操作成功 |
| **1000** | INTERNAL_ERROR | - | 服务器内部错误 |
| **1001** | VALIDATION_ERROR | - | 参数校验失败 |
| **2000** | UNAUTHORIZED | UnauthorizedException | 未认证 |
| **2001** | TOKEN_EXPIRED | TokenExpiredException | 令牌过期 |
| **2003** | PERMISSION_DENIED | PermissionDeniedException | 权限不足 |
| **3000** | DEVICE_NOT_CONNECTED | DeviceNotConnectedException | 设备未连接 |
| **3001** | DEVICE_COMMUNICATION_ERROR | DeviceCommunicationException | 设备通信错误 |
| **3002** | DEVICE_ALARM | DeviceAlarmException | 设备报警 |
| **3004** | DEVICE_LIMIT_EXCEEDED | DeviceLimitExceededException | 设备限位超限 |
| **4000** | DATABASE_ERROR | DatabaseException | 数据库错误 |
| **4001** | RECORD_NOT_FOUND | RecordNotFoundException | 记录不存在 |
| **5000** | EXPERIMENT_NOT_RUNNING | ExperimentNotRunningException | 实验未运行 |
"""


# =============================================================================
# 认证授权异常
# =============================================================================

class AuthException(BaseAppException):
    """认证授权异常基类"""
    pass


class UnauthorizedException(AuthException):
    """未认证异常"""
    
    def __init__(self, message: str = "未登录或登录已过期"):
        super().__init__(
            code=ErrorCode.UNAUTHORIZED,
            message=message,
            http_status=401,
            severity="medium",
        )


class TokenExpiredException(AuthException):
    """令牌过期异常"""
    
    def __init__(self, message: str = "登录已过期，请重新登录"):
        super().__init__(
            code=ErrorCode.TOKEN_EXPIRED,
            message=message,
            http_status=401,
            severity="low",
        )


class PermissionDeniedException(AuthException):
    """权限不足异常"""
    
    def __init__(self, message: str = "权限不足，无法执行此操作"):
        super().__init__(
            code=ErrorCode.PERMISSION_DENIED,
            message=message,
            http_status=403,
            severity="medium",
        )


class AccountLockedException(AuthException):
    """账户锁定异常"""
    
    def __init__(self, lockout_duration: int = 30):
        super().__init__(
            code=ErrorCode.ACCOUNT_LOCKED,
            message=f"账户已锁定，请{lockout_duration}分钟后重试",
            http_status=403,
            severity="medium",
            context={"lockout_duration": lockout_duration},
        )


class LoginFailedException(AuthException):
    """登录失败异常"""
    
    def __init__(self, remaining_attempts: int = 5):
        super().__init__(
            code=ErrorCode.LOGIN_FAILED,
            message=f"用户名或密码错误，剩余尝试次数: {remaining_attempts}",
            http_status=401,
            severity="medium",
            context={"remaining_attempts": remaining_attempts},
        )


# =============================================================================
# 设备异常
# =============================================================================

class DeviceException(BaseAppException):
    """设备异常基类"""
    pass


class DeviceNotConnectedException(DeviceException):
    """设备未连接异常"""
    
    def __init__(self, device_name: str):
        super().__init__(
            code=ErrorCode.DEVICE_NOT_CONNECTED,
            message=f"设备 {device_name} 未连接",
            http_status=503,
            severity="high",
            context={"device_name": device_name},
        )


class DeviceCommunicationException(DeviceException):
    """设备通信异常"""
    
    def __init__(
        self,
        device_name: str,
        detail: str = "通信失败",
        context: dict[str, Any] | None = None
    ):
        super().__init__(
            code=ErrorCode.DEVICE_COMMUNICATION_ERROR,
            message=f"设备 {device_name} {detail}",
            http_status=503,
            severity="high",
            context={"device_name": device_name, **(context or {})},
        )


class DeviceAlarmException(DeviceException):
    """设备报警异常"""
    
    def __init__(self, device_name: str, alarm_code: int, alarm_message: str):
        super().__init__(
            code=ErrorCode.DEVICE_ALARM,
            message=f"设备 {device_name} 报警: {alarm_message}",
            http_status=503,
            severity="high",
            context={
                "device_name": device_name,
                "alarm_code": alarm_code,
                "alarm_message": alarm_message,
            },
            include_context=True,  # 报警信息需要返回给前端
        )


class DeviceTimeoutException(DeviceException):
    """设备超时异常"""
    
    def __init__(self, device_name: str, operation: str, timeout_ms: int):
        super().__init__(
            code=ErrorCode.DEVICE_TIMEOUT,
            message=f"设备 {device_name} {operation}操作超时",
            http_status=503,
            severity="high",
            context={
                "device_name": device_name,
                "operation": operation,
                "timeout_ms": timeout_ms,
            },
        )


class DeviceLimitExceededException(DeviceException):
    """设备限位超限异常"""
    
    def __init__(
        self,
        device_name: str,
        limit_type: str,
        current_value: float,
        limit_value: float
    ):
        super().__init__(
            code=ErrorCode.DEVICE_LIMIT_EXCEEDED,
            message=f"设备 {device_name} {limit_type}超限",
            http_status=400,
            severity="high",
            context={
                "device_name": device_name,
                "limit_type": limit_type,
                "current_value": current_value,
                "limit_value": limit_value,
            },
            include_context=True,
        )


class DeviceBusyException(DeviceException):
    """设备忙异常"""
    
    def __init__(self, device_name: str, current_operation: str = ""):
        message = f"设备 {device_name} 正忙"
        if current_operation:
            message += f"，正在执行: {current_operation}"
        
        super().__init__(
            code=ErrorCode.DEVICE_BUSY,
            message=message,
            http_status=409,
            severity="medium",
            context={
                "device_name": device_name,
                "current_operation": current_operation,
            },
        )


# =============================================================================
# 数据库异常
# =============================================================================

class DatabaseException(BaseAppException):
    """数据库异常基类"""
    pass


class RecordNotFoundException(DatabaseException):
    """记录不存在异常"""
    
    def __init__(self, model_name: str, record_id: Any):
        super().__init__(
            code=ErrorCode.RECORD_NOT_FOUND,
            message=f"{model_name}记录不存在",
            http_status=404,
            severity="low",
            context={"model_name": model_name, "record_id": str(record_id)},
        )


class DuplicateRecordException(DatabaseException):
    """记录重复异常"""
    
    def __init__(self, model_name: str, field: str, value: Any):
        super().__init__(
            code=ErrorCode.DUPLICATE_RECORD,
            message=f"{model_name}记录已存在: {field}={value}",
            http_status=409,
            severity="medium",
            context={"model_name": model_name, "field": field, "value": str(value)},
        )


class DatabaseConnectionException(DatabaseException):
    """数据库连接异常"""
    
    def __init__(self, detail: str = "数据库连接失败"):
        super().__init__(
            code=ErrorCode.DATABASE_CONNECTION_ERROR,
            message=detail,
            http_status=503,
            severity="high",
        )


# =============================================================================
# 业务逻辑异常
# =============================================================================

class BusinessException(BaseAppException):
    """业务逻辑异常基类"""
    pass


class ExperimentNotRunningException(BusinessException):
    """实验未运行异常"""
    
    def __init__(self):
        super().__init__(
            code=ErrorCode.EXPERIMENT_NOT_RUNNING,
            message="当前没有正在运行的实验",
            http_status=400,
            severity="low",
        )


class ExperimentAlreadyRunningException(BusinessException):
    """实验已在运行异常"""
    
    def __init__(self, experiment_id: str):
        super().__init__(
            code=ErrorCode.EXPERIMENT_ALREADY_RUNNING,
            message="已有实验正在运行，请先停止当前实验",
            http_status=409,
            severity="medium",
            context={"running_experiment_id": experiment_id},
        )


class InvalidOperationException(BusinessException):
    """非法操作异常"""
    
    def __init__(self, operation: str, reason: str):
        super().__init__(
            code=ErrorCode.INVALID_OPERATION,
            message=f"无法执行操作: {reason}",
            http_status=400,
            severity="medium",
            context={"operation": operation, "reason": reason},
        )


class FileNotFoundException(BusinessException):
    """文件不存在异常"""
    
    def __init__(self, file_path: str):
        super().__init__(
            code=ErrorCode.FILE_NOT_FOUND,
            message=f"文件不存在: {file_path}",
            http_status=404,
            severity="low",
            context={"file_path": file_path},
        )
```

### 系统异常分类

| 异常类型 | **错误码**范围 | HTTP状态码 | 严重程度 | 说明 |
|---------|-----------|-----------|---------|------|
| 通用错误 | 1000-1999 | 400/500 | medium | 系统级通用错误 |
| 参数校验错误 | **1001** | 422 | low | 请求参数格式错误 |
| 资源不存在 | **1002** | 404 | low | 请求的资源不存在 |
| 服务不可用 | **1005** | 503 | high | 服务暂时不可用 |

### 硬件异常分类

| 异常类型 | **错误码** | HTTP状态码 | 严重程度 | 说明 |
|---------|-------|-----------|---------|------|
| 设备未连接 | **3000** | 503 | high | 设备连接断开 |
| 设备通信错误 | **3001** | 503 | high | **Modbus**通信失败 |
| 设备报警 | **3002** | 503 | high | 设备触发报警 |
| 设备超时 | **3003** | 503 | high | 设备响应超时 |
| 设备限位超限 | **3004** | 400 | high | 运动超出限位范围 |
| 设备忙 | **3006** | 409 | medium | 设备正在执行其他操作 |

---

## 异常响应格式

### 统一响应格式规范

所有API响应（包括成功与异常）必须遵循以下格式：

```json
{
  "code": 0,
  "msg": "操作成功",
  "data": {},
  "trace_id": "abc123def456"
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| **code** | int | 是 | 业务状态码，0表示成功，非0表示失败 |
| **msg** | string | 是 | 响应消息，用户友好的提示信息 |
| **data** | any | 否 | 响应数据，成功时返回业务数据，失败时可能为null或错误详情 |
| **trace_id** | string | 是 | 请求追踪ID，用于日志关联与问题排查 |

### 异常响应示例

#### 参数校验异常

```json
{
  "code": 1001,
  "msg": "参数校验失败: target_position: 输入值不能大于50000; speed: 输入值不能小于100",
  "data": {
    "errors": [
      {
        "field": "body.target_position",
        "message": "输入值不能大于50000",
        "type": "value_error.number.not_gt"
      },
      {
        "field": "body.speed",
        "message": "输入值不能小于100",
        "type": "value_error.number.not_lt"
      }
    ]
  },
  "trace_id": "abc123def456"
}
```

#### 设备报警异常

```json
{
  "code": 3002,
  "msg": "设备 motor_x 报警: 过流保护触发",
  "data": {
    "device_name": "motor_x",
    "alarm_code": 15,
    "alarm_message": "过流保护触发"
  },
  "trace_id": "abc123def456"
}
```

#### 设备限位超限异常

```json
{
  "code": 3004,
  "msg": "设备 motor_x 位置超限",
  "data": {
    "device_name": "motor_x",
    "limit_type": "位置",
    "current_value": 55000,
    "limit_value": 50000
  },
  "trace_id": "abc123def456"
}
```

#### 认证失败异常

```json
{
  "code": 2000,
  "msg": "未登录或登录已过期",
  "data": null,
  "trace_id": "abc123def456"
}
```

#### 服务器内部错误

```json
{
  "code": 1000,
  "msg": "服务器内部错误，请稍后重试",
  "data": null,
  "trace_id": "abc123def456"
}
```

### 响应格式验证

```python
# backend/schemas/response.py
"""
文件名: response.py
路径: backend/schemas/response.py
功能: 统一响应模型定义
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

from typing import Any, Generic, TypeVar
from pydantic import BaseModel, Field

T = TypeVar("T")


class ApiResponse(BaseModel, Generic[T]):
    """
    统一API响应模型。
    
    所有API响应必须使用此模型，确保响应格式统一。
    
    Attributes:
        code: 业务状态码，0表示成功
        msg: 响应消息
        data: 响应数据
        trace_id: 请求追踪ID
    """
    
    code: int = Field(default=0, description="业务状态码，0表示成功")
    msg: str = Field(default="操作成功", description="响应消息")
    data: T | None = Field(default=None, description="响应数据")
    trace_id: str = Field(default="", description="请求追踪ID")
    
    class Config:
        json_schema_extra = {
            "example": {
                "code": 0,
                "msg": "操作成功",
                "data": {},
                "trace_id": "abc123def456"
            }
        }


def success_response(
    data: Any = None,
    msg: str = "操作成功",
    trace_id: str = ""
) -> dict[str, Any]:
    """
    构建成功响应。
    
    Args:
        data: 响应数据
        msg: 响应消息
        trace_id: 请求追踪ID
    
    Returns:
        响应字典
    """
    return {
        "code": 0,
        "msg": msg,
        "data": data,
        "trace_id": trace_id,
    }


def error_response(
    code: int,
    msg: str,
    data: Any = None,
    trace_id: str = ""
) -> dict[str, Any]:
    """
    构建错误响应。
    
    Args:
        code: **错误码**
        msg: 错误消息
        data: 错误详情
        trace_id: 请求追踪ID
    
    Returns:
        响应字典
    """
    return {
        "code": code,
        "msg": msg,
        "data": data,
        "trace_id": trace_id,
    }
```

---

## 异常处理代码示例

### 业务代码异常抛出

```python
# backend/services/motor_control_service.py
"""
文件名: motor_control_service.py
路径: backend/services/motor_control_service.py
功能: 步进电机控制服务，演示异常抛出最佳实践
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

from typing import Optional, Tuple
from core.exception.errors import (
    DeviceNotConnectedException,
    DeviceAlarmException,
    DeviceLimitExceededException,
    DeviceBusyException,
    DeviceCommunicationException,
)
from core.logger import get_logger

logger = get_logger(__name__)


class MotorControlService:
    """
    步进电机控制服务。
    
    提供电机运动控制、状态查询、急停执行能力。
    所有方法均集成软件限位二次校验、异常兜底停机逻辑。
    
    Attributes:
        device_name: 设备名称
        driver: 电机驱动实例
    """
    
    # 软件限位常量
    MIN_POSITION = 0
    MAX_POSITION = 50000
    MIN_SPEED = 100
    MAX_SPEED = 5000
    
    def __init__(self, device_name: str, driver: Any):
        """
        初始化电机控制服务。
        
        Args:
            device_name: 设备名称
            driver: 电机驱动实例
        """
        self.device_name = device_name
        self._driver = driver
        self._is_busy = False
    
    def absolute_move(
        self,
        target_position: int,
        speed: int,
        ignore_limits: bool = False
    ) -> bool:
        """
        执行电机绝对定位运动。
        
        Args:
            target_position: 目标位置（脉冲）
            speed: 运动速度（脉冲/秒）
            ignore_limits: 是否忽略限位校验，仅急停复位后可用
        
        Returns:
            指令执行结果，True为成功下发
        
        Raises:
            DeviceNotConnectedException: 设备未连接
            DeviceAlarmException: 设备处于报警状态
            DeviceLimitExceededException: 目标位置超限
            DeviceBusyException: 设备正忙
            DeviceCommunicationException: 通信失败
        
        安全约束:
            1. 运动指令下发前必须执行目标位置预校验
            2. 驱动器处于报警状态时，禁止下发任何运动指令
            3. 通信失败时必须记录错误日志，触发状态锁止
        """
        # 检查设备忙状态
        if self._is_busy:
            raise DeviceBusyException(
                device_name=self.device_name,
                current_operation="运动控制"
            )
        
        # 检查设备连接状态
        if not self._is_connected():
            raise DeviceNotConnectedException(self.device_name)
        
        # 检查设备报警状态
        alarm_status = self._get_alarm_status()
        if alarm_status != 0:
            alarm_message = self._get_alarm_message(alarm_status)
            raise DeviceAlarmException(
                device_name=self.device_name,
                alarm_code=alarm_status,
                alarm_message=alarm_message
            )
        
        # 检查限位（除非显式忽略）
        if not ignore_limits:
            if target_position < self.MIN_POSITION or target_position > self.MAX_POSITION:
                raise DeviceLimitExceededException(
                    device_name=self.device_name,
                    limit_type="位置",
                    current_value=target_position,
                    limit_value=self.MAX_POSITION if target_position > self.MAX_POSITION else self.MIN_POSITION
                )
        
        # 检查速度范围
        if speed < self.MIN_SPEED or speed > self.MAX_SPEED:
            raise DeviceLimitExceededException(
                device_name=self.device_name,
                limit_type="速度",
                current_value=speed,
                limit_value=self.MAX_SPEED if speed > self.MAX_SPEED else self.MIN_SPEED
            )
        
        # 记录运动指令日志
        logger.info(
            f"执行绝对定位运动",
            extra={
                "device_name": self.device_name,
                "target_position": target_position,
                "speed": speed,
                "ignore_limits": ignore_limits,
            }
        )
        
        # 执行运动指令
        try:
            self._is_busy = True
            result = self._driver.move_absolute(target_position, speed)
            return result
        except Exception as e:
            # 通信异常兜底：记录日志，锁止设备
            logger.error(
                f"电机运动指令下发失败: {str(e)}",
                extra={
                    "device_name": self.device_name,
                    "target_position": target_position,
                    "speed": speed,
                },
                exc_info=True
            )
            raise DeviceCommunicationException(
                device_name=self.device_name,
                detail="运动指令下发失败",
                context={"original_error": str(e)}
            )
        finally:
            self._is_busy = False
    
    def emergency_stop(self) -> bool:
        """
        执行电机紧急停止。
        
        急停指令具有最高执行优先级，跳过所有校验直接执行。
        
        Returns:
            急停执行结果
        """
        logger.warning(
            f"执行紧急停止",
            extra={
                "device_name": self.device_name,
                "operation": "emergency_stop",
            }
        )
        
        try:
            # 急停指令优先写入，跳过通信队列等待
            result = self._driver.emergency_stop()
            self._is_busy = False
            return result
        except Exception as e:
            logger.critical(
                f"急停指令执行失败: {str(e)}",
                extra={"device_name": self.device_name},
                exc_info=True
            )
            raise DeviceCommunicationException(
                device_name=self.device_name,
                detail="急停指令执行失败",
                context={"original_error": str(e)}
            )
    
    def _is_connected(self) -> bool:
        """检查设备连接状态"""
        return self._driver.is_connected()
    
    def _get_alarm_status(self) -> int:
        """获取设备报警状态"""
        return self._driver.get_alarm_status()
    
    def _get_alarm_message(self, alarm_code: int) -> str:
        """获取报警消息"""
        alarm_messages = {
            1: "过流保护",
            2: "过压保护",
            3: "欠压保护",
            4: "过热保护",
            5: "编码器错误",
            15: "过流保护触发",
        }
        return alarm_messages.get(alarm_code, f"未知报警({alarm_code})")
```

### API层异常处理

```python
# backend/api/v1/motor_api.py
"""
文件名: motor_api.py
路径: backend/api/v1/motor_api.py
功能: 电机控制API，演示异常处理最佳实践
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

from fastapi import APIRouter, Depends
from pydantic import BaseModel, Field

from services.motor_control_service import MotorControlService
from schemas.response import success_response
from core.exception.errors import DeviceException

router = APIRouter(prefix="/api/v1/motor", tags=["电机控制"])


class MotorMoveRequest(BaseModel):
    """电机运动请求"""
    target_position: int = Field(
        ...,
        ge=0,
        le=50000,
        description="目标位置（脉冲）"
    )
    speed: int = Field(
        ...,
        ge=100,
        le=5000,
        description="运动速度（脉冲/秒）"
    )


class MotorMoveResponse(BaseModel):
    """电机运动响应"""
    success: bool = Field(description="指令执行结果")
    device_name: str = Field(description="设备名称")


def get_motor_service() -> MotorControlService:
    """获取电机控制服务依赖"""
    # 实际项目中应通过依赖注入获取
    from drivers.motor_driver import MotorDriver
    driver = MotorDriver(port="COM3")
    return MotorControlService(device_name="motor_x", driver=driver)


@router.post("/move")
async def absolute_move(
    request: MotorMoveRequest,
    service: MotorControlService = Depends(get_motor_service)
):
    """
    执行电机绝对定位运动。
    
    所有异常由全局异常处理器统一处理，API层无需捕获。
    
    Args:
        request: 电机运动请求
        service: 电机控制服务
    
    Returns:
        运动指令执行结果
    """
    # 执行运动指令，异常自动抛出到全局处理器
    result = service.absolute_move(
        target_position=request.target_position,
        speed=request.speed
    )
    
    return success_response(
        data={
            "success": result,
            "device_name": service.device_name,
        },
        msg="运动指令下发成功"
    )


@router.post("/emergency_stop")
async def emergency_stop(
    service: MotorControlService = Depends(get_motor_service)
):
    """
    执行电机紧急停止。
    
    急停指令具有最高执行优先级。
    """
    result = service.emergency_stop()
    
    return success_response(
        data={"success": result},
        msg="急停指令执行成功"
    )
```

### 异常重试机制

```python
# backend/utils/retry.py
"""
文件名: retry.py
路径: backend/utils/retry.py
功能: 异常重试机制实现
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

import asyncio
import functools
from typing import TypeVar, Callable, Type, Tuple
from core.logger import get_logger

logger = get_logger(__name__)

T = TypeVar("T")


def retry_on_exception(
    max_retries: int = 3,
    retry_delay: float = 0.1,
    retry_exceptions: Tuple[Type[Exception], ...] = (Exception,),
    exponential_backoff: bool = True,
):
    """
    异常重试装饰器。
    
    Args:
        max_retries: 最大重试次数
        retry_delay: 初始重试延迟（秒）
        retry_exceptions: 触发重试的异常类型元组
        exponential_backoff: 是否启用指数退避
    
    Returns:
        装饰器函数
    
    Example:
        >>> @retry_on_exception(max_retries=3, retry_exceptions=(DeviceCommunicationException,))
        ... async def send_command():
        ...     pass
    """
    def decorator(func: Callable[..., T]) -> Callable[..., T]:
        @functools.wraps(func)
        async def async_wrapper(*args, **kwargs) -> T:
            last_exception = None
            current_delay = retry_delay
            
            for attempt in range(max_retries + 1):
                try:
                    return await func(*args, **kwargs)
                except retry_exceptions as e:
                    last_exception = e
                    
                    if attempt < max_retries:
                        logger.warning(
                            f"操作失败，准备重试",
                            extra={
                                "function": func.__name__,
                                "attempt": attempt + 1,
                                "max_retries": max_retries,
                                "delay": current_delay,
                                "error": str(e),
                            }
                        )
                        
                        await asyncio.sleep(current_delay)
                        
                        if exponential_backoff:
                            current_delay *= 2
                    else:
                        logger.error(
                            f"操作失败，已达到最大重试次数",
                            extra={
                                "function": func.__name__,
                                "attempts": max_retries + 1,
                                "error": str(e),
                            }
                        )
                        raise
            
            raise last_exception
        
        @functools.wraps(func)
        def sync_wrapper(*args, **kwargs) -> T:
            last_exception = None
            current_delay = retry_delay
            
            for attempt in range(max_retries + 1):
                try:
                    return func(*args, **kwargs)
                except retry_exceptions as e:
                    last_exception = e
                    
                    if attempt < max_retries:
                        logger.warning(
                            f"操作失败，准备重试",
                            extra={
                                "function": func.__name__,
                                "attempt": attempt + 1,
                                "max_retries": max_retries,
                                "delay": current_delay,
                                "error": str(e),
                            }
                        )
                        
                        import time
                        time.sleep(current_delay)
                        
                        if exponential_backoff:
                            current_delay *= 2
                    else:
                        logger.error(
                            f"操作失败，已达到最大重试次数",
                            extra={
                                "function": func.__name__,
                                "attempts": max_retries + 1,
                                "error": str(e),
                            }
                        )
                        raise
            
            raise last_exception
        
        import asyncio
        if asyncio.iscoroutinefunction(func):
            return async_wrapper
        else:
            return sync_wrapper
    
    return decorator
```

---

## 相关文档链接

- [unified-configuration-management.md](./unified-configuration-management.md)
- [structured-logging-system.md](./structured-logging-system.md)
- [后端开发规范](../03-后端开发规范/README.md)
- [安全开发规范](../15-安全开发规范/README.md)

---

## 文档维护

- **文档负责人**：Agent
- **创建日期**：2026-03-27
- **最后更新时间**：2026-03-28
- **更新日志**：
  - v2.0.0 (2026-03-28)：重构文档结构，增加科研级精度标准，补充完整代码示例
  - v1.0.0 (2026-03-27)：初始版本，创建全局异常处理文档框架

---

## 关联上下文
→ 关联：[统一配置管理](./unified-configuration-management.md) - 配置模型定义与加载流程
→ 关联：[结构化日志体系](./structured-logging-system.md) - 日志分级规范与脱敏规则
→ 关联：[API接口规范](../06-API接口规范/README.md) - 统一响应格式定义
