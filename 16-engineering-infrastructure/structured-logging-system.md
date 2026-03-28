# 结构化日志体系

<!--
文件名: structured-logging-system.md
路径: docs/technical-docs/16-engineering-infrastructure/structured-logging-system.md
功能: CAUC-SEP项目结构化日志体系规范，涵盖日志分级、格式规范、脱敏规则、存储归档
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
最后更新: 2026-03-28
-->

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#工程化基础设施 #日志管理 #Loguru #日志分级 #敏感信息脱敏 #审计日志
- 关联模块：[统一配置管理](./unified-configuration-management.md)、[全局异常处理](./global-exception-handling.md)、[安全开发规范](../15-安全开发规范/README.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [概述](#概述)
- [日志分级规范](#日志分级规范)
  - [日志级别定义](#日志级别定义)
  - [日志级别使用规范](#日志级别使用规范)
  - [日志级别配置](#日志级别配置)
- [日志格式规范](#日志格式规范)
  - [JSON结构化格式](#json结构化格式)
  - [标准字段定义](#标准字段定义)
  - [格式化器实现](#格式化器实现)
- [敏感信息脱敏规则](#敏感信息脱敏规则)
  - [脱敏字段定义](#脱敏字段定义)
  - [脱敏器实现](#脱敏器实现)
  - [脱敏过滤器集成](#脱敏过滤器集成)
- [日志存储与归档](#日志存储与归档)
  - [存储目录结构](#存储目录结构)
  - [日志轮转配置](#日志轮转配置)
  - [日志归档策略](#日志归档策略)
- [日志代码示例](#日志代码示例)
  - [业务代码日志记录](#业务代码日志记录)
  - [审计日志记录](#审计日志记录)
  - [设备日志记录](#设备日志记录)
- [相关文档链接](#相关文档链接)
- [文档维护](#文档维护)

---

## 概述

### 设计目标

CAUC-SEP项目采用**Loguru**构建结构化日志体系，实现以下目标：

| 目标 | 说明 | 实现方式 |
|------|------|----------|
| **结构化输出** | 所有日志采用**JSON格式**输出，便于日志收集、分析、检索 | **Loguru** + JSON格式化器 |
| **分级管理** | 日志按严重程度分级（**DEBUG**/**INFO**/**WARNING**/**ERROR**/**CRITICAL**），便于过滤与告警 | 日志级别配置 + 过滤器 |
| **上下文完整** | 日志包含完整的请求上下文（用户、设备、操作、参数等） | **extra字段**扩展 |
| **敏感信息脱敏** | 日志输出时自动脱敏敏感信息，保障数据安全 | **脱敏过滤器** |
| **性能优化** | 异步日志写入、批量刷新、压缩归档，降低性能影响 | **Loguru异步配置** |

### 技术选型

| 组件 | 选型 | 版本要求 | 理由 |
|------|------|----------|------|
| 日志框架 | **Loguru** | ≥0.7.0 | 开箱即用、异步支持、自动轮转、格式灵活 |
| 日志格式 | **JSON结构化** | - | 便于**ELK**/**Loki**等日志系统解析与检索 |
| 脱敏方案 | 正则替换 + 自定义过滤器 | - | 灵活配置脱敏规则，支持扩展 |
| 存储方案 | 本地文件 + 日志系统 | - | 本地文件保障可靠性，日志系统支持集中分析 |

---

## 日志分级规范

### 日志级别定义

| 级别 | 数值 | 使用场景 | 示例 |
|------|------|---------|------|
| **DEBUG** | 10 | 调试信息，详细的程序运行状态 | 变量值、函数调用、循环迭代 |
| **INFO** | 20 | 正常业务流程日志 | 请求处理、设备连接、实验开始/结束 |
| **WARNING** | 30 | 潜在问题，不影响业务运行 | 配置缺失使用默认值、重试成功、资源接近上限 |
| **ERROR** | 40 | 业务错误，影响单个请求/操作 | 参数校验失败、设备通信失败、数据库操作失败 |
| **CRITICAL** | 50 | 严重错误，影响系统稳定性 | 未捕获异常、数据库连接失败、磁盘空间不足 |

**日志级别配置标准**：
| 环境 | 默认级别 | 说明 |
|------|---------|------|
| **development** | DEBUG | 开发环境输出详细调试信息 |
| **testing** | INFO | 测试环境输出标准日志 |
| **production** | INFO | 生产环境关闭DEBUG日志 |

### 日志级别使用规范

#### DEBUG级别

```python
# 仅在开发环境或调试模式下使用
# 生产环境默认关闭DEBUG日志

# ✅ 正确：详细的调试信息
logger.debug(
    f"电机运动参数计算",
    extra={
        "device_name": "motor_x",
        "target_position": target_position,
        "speed": speed,
        "acceleration": acceleration,
        "calculated_steps": steps,
    }
)

# ✅ 正确：函数调用追踪
logger.debug(
    f"调用函数: {func.__name__}",
    extra={
        "args": str(args)[:200],  # 限制长度
        "kwargs": str(kwargs)[:200],
    }
)

# ✅ 正确：性能分析
logger.debug(
    f"函数执行耗时",
    extra={
        "function": func.__name__,
        "duration_ms": duration,
    }
)

# ❌ 错误：生产环境不应记录的敏感信息
logger.debug(f"用户密码: {password}")  # 禁止记录敏感信息
logger.debug(f"API密钥: {api_key}")   # 禁止记录敏感信息
```

#### INFO级别

```python
# 记录正常业务流程的关键节点

# ✅ 正确：请求处理开始/结束
logger.info(
    f"API请求处理完成",
    extra={
        "request_id": request_id,
        "path": request.url.path,
        "method": request.method,
        "duration_ms": duration,
        "status_code": response.status_code,
    }
)

# ✅ 正确：设备状态变更
logger.info(
    f"设备连接成功",
    extra={
        "device_name": "motor_x",
        "connection_type": "modbus",
        "port": "COM3",
        "baudrate": 9600,
    }
)

# ✅ 正确：实验关键节点
logger.info(
    f"实验开始执行",
    extra={
        "experiment_id": experiment_id,
        "experiment_name": experiment_name,
        "user_id": user_id,
        "device_count": len(devices),
    }
)

# ✅ 正确：配置加载
logger.info(
    f"配置加载完成",
    extra={
        "environment": environment,
        "config_file": config_file,
    }
)
```

#### WARNING级别

```python
# 记录潜在问题，不影响当前业务

# ✅ 正确：配置缺失使用默认值
logger.warning(
    f"配置项缺失，使用默认值",
    extra={
        "config_key": "motor.max_speed",
        "default_value": 5000,
        "config_file": config_file,
    }
)

# ✅ 正确：重试成功
logger.warning(
    f"设备通信重试成功",
    extra={
        "device_name": "motor_x",
        "retry_count": 2,
        "max_retries": 3,
        "operation": "read_position",
    }
)

# ✅ 正确：资源接近上限
logger.warning(
    f"磁盘空间不足",
    extra={
        "disk_usage_percent": 85,
        "available_gb": 15.2,
        "total_gb": 100,
    }
)

# ✅ 正确：性能降级
logger.warning(
    f"数据量过大，启用降采样",
    extra={
        "original_count": 100000,
        "sampled_count": 10000,
        "sample_rate": 0.1,
    }
)
```

#### ERROR级别

```python
# 记录业务错误，影响单个请求/操作

# ✅ 正确：设备通信失败
logger.error(
    f"设备通信失败",
    extra={
        "device_name": "motor_x",
        "error_type": "ModbusCommunicationError",
        "error_message": str(e),
        "operation": "move_absolute",
    },
    exc_info=True  # 记录堆栈信息
)

# ✅ 正确：数据库操作失败
logger.error(
    f"数据库操作失败",
    extra={
        "operation": "insert",
        "table": "experiment_records",
        "error_message": str(e),
        "affected_rows": 0,
    },
    exc_info=True
)

# ✅ 正确：参数校验失败
logger.error(
    f"参数校验失败",
    extra={
        "request_id": request_id,
        "errors": validation_errors,
        "request_data": str(request_data)[:500],  # 限制长度
    }
)

# ✅ 正确：业务逻辑错误
logger.error(
    f"业务逻辑执行失败",
    extra={
        "operation": "start_experiment",
        "experiment_id": experiment_id,
        "error_reason": "device_not_ready",
    }
)
```

#### CRITICAL级别

```python
# 记录严重错误，影响系统稳定性

# ✅ 正确：未捕获异常
logger.critical(
    f"未捕获异常导致服务异常",
    extra={
        "exception_type": exc.__class__.__name__,
        "exception_message": str(exc),
        "request_id": request_id,
        "path": request.url.path if hasattr(request, 'url') else None,
    },
    exc_info=True
)

# ✅ 正确：数据库连接失败
logger.critical(
    f"数据库连接失败，服务不可用",
    extra={
        "database_path": db_path,
        "error_message": str(e),
        "retry_count": 3,
    }
)

# ✅ 正确：磁盘空间耗尽
logger.critical(
    f"磁盘空间耗尽，无法写入日志",
    extra={
        "disk_usage_percent": 99,
        "available_mb": 50,
        "log_dir": log_dir,
    }
)

# ✅ 正确：急停执行失败
logger.critical(
    f"急停指令执行失败",
    extra={
        "device_name": device_name,
        "error_message": str(e),
    },
    exc_info=True
)
```

### 日志级别配置

```python
# 日志级别配置表
LOG_LEVEL_CONFIG = {
    "development": "DEBUG",
    "testing": "INFO",
    "production": "INFO",
}

# 模块级别配置（可选）
MODULE_LOG_LEVELS = {
    "backend.drivers": "DEBUG",      # 设备驱动详细日志
    "backend.services": "INFO",      # 服务层标准日志
    "backend.api": "INFO",           # API层标准日志
    "backend.core": "WARNING",       # 核心模块仅警告以上
}
```

---

## 日志格式规范

### JSON结构化格式

所有日志必须采用**JSON格式**输出，包含以下标准字段：

```json
{
  "timestamp": "2026-03-28T10:30:00.123456+08:00",
  "level": "INFO",
  "level_no": 20,
  "message": "设备连接成功",
  "logger": "backend.services.device_service",
  "module": "device_service",
  "function": "connect_device",
  "line": 127,
  "thread_id": 12345,
  "thread_name": "MainThread",
  "process_id": 67890,
  "process_name": "MainProcess",
  "request_id": "abc123def456",
  "user_id": "user_001",
  "device_name": "motor_x",
  "extra": {
    "connection_type": "modbus",
    "port": "COM3"
  }
}
```

### 标准字段定义

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| **timestamp** | string | 是 | ISO 8601格式时间戳，包含时区 |
| **level** | string | 是 | 日志级别（**DEBUG**/**INFO**/**WARNING**/**ERROR**/**CRITICAL**） |
| **level_no** | int | 是 | 日志级别数值 |
| **message** | string | 是 | 日志消息，简洁明了 |
| **logger** | string | 是 | 日志记录器名称，通常为模块路径 |
| **module** | string | 是 | 模块名称 |
| **function** | string | 是 | 函数名称 |
| **line** | int | 是 | 代码行号 |
| **thread_id** | int | 是 | 线程ID |
| **thread_name** | string | 否 | 线程名称 |
| **process_id** | int | 是 | 进程ID |
| **process_name** | string | 否 | 进程名称 |
| **request_id** | string | 否 | 请求追踪ID，贯穿请求全生命周期 |
| **user_id** | string | 否 | 用户ID，用于审计 |
| **device_name** | string | 否 | 设备名称，设备相关日志必填 |
| **extra** | object | 否 | 扩展字段，包含业务上下文 |
| **exception** | object | 否 | 异常信息（仅异常日志） |

### 格式化器实现

```python
# backend/core/logger/formatters.py
"""
文件名: formatters.py
路径: backend/core/logger/formatters.py
功能: 日志格式化器，定义JSON结构化格式、控制台格式
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
依赖: loguru>=0.7.0
"""

import json
from datetime import datetime
from typing import Any
from loguru import logger


def json_formatter(record: dict) -> str:
    """
    JSON结构化日志格式化器。
    
    将日志记录转换为JSON格式，包含标准字段与扩展字段。
    
    Args:
        record: Loguru日志记录对象
    
    Returns:
        JSON格式的日志字符串
    
    输出格式:
        {
            "timestamp": "2026-03-28T10:30:00.123456+08:00",
            "level": "INFO",
            "message": "...",
            ...
        }
    """
    # 基础字段
    log_data: dict[str, Any] = {
        "timestamp": record["time"].isoformat(),
        "level": record["level"].name,
        "level_no": record["level"].no,
        "message": record["message"],
        "logger": record["name"],
        "module": record["module"],
        "function": record["function"],
        "line": record["line"],
        "thread_id": record["thread"].id,
        "thread_name": record["thread"].name,
        "process_id": record["process"].id,
        "process_name": record["process"].name,
    }
    
    # 合并extra字段
    extra = record.get("extra", {})
    if extra:
        # 提取标准字段
        if "request_id" in extra:
            log_data["request_id"] = extra.pop("request_id")
        if "user_id" in extra:
            log_data["user_id"] = extra.pop("user_id")
        if "device_name" in extra:
            log_data["device_name"] = extra.pop("device_name")
        
        # 剩余字段作为extra
        if extra:
            log_data["extra"] = extra
    
    # 异常信息
    if record["exception"]:
        log_data["exception"] = {
            "type": record["exception"].type.__name__,
            "message": str(record["exception"].value),
            "traceback": record["exception"].traceback,
        }
    
    return json.dumps(log_data, ensure_ascii=False, default=str) + "\n"


def console_formatter(record: dict) -> str:
    """
    控制台日志格式化器。
    
    用于开发环境，输出彩色、易读的控制台日志。
    
    Args:
        record: Loguru日志记录对象
    
    Returns:
        格式化的日志字符串
    """
    # 颜色映射
    level_colors = {
        "DEBUG": "<dim>",
        "INFO": "<green>",
        "WARNING": "<yellow>",
        "ERROR": "<red>",
        "CRITICAL": "<red><bold>",
    }
    
    color = level_colors.get(record["level"].name, "")
    end_color = "</>" if color else ""
    
    # 格式化时间
    time_str = record["time"].strftime("%Y-%m-%d %H:%M:%S.%f")[:-3]
    
    # 格式化位置
    location = f"{record['module']}:{record['function']}:{record['line']}"
    
    # 格式化消息
    message = f"{color}{record['level'].name: <8}{end_color} | {time_str} | {location} | {record['message']}"
    
    # 添加extra字段（如果有）
    extra = record.get("extra", {})
    if extra:
        extra_str = " | ".join(f"{k}={v}" for k, v in extra.items() if v is not None)
        if extra_str:
            message += f" | {extra_str}"
    
    # 异常信息
    if record["exception"]:
        message += f"\n{record['exception']}"
    
    return message + "\n"
```

---

## 敏感信息脱敏规则

### 脱敏字段定义

| 字段类型 | 脱敏规则 | 示例 |
|---------|---------|------|
| **密码** | 完全隐藏 | `password: "***"` |
| **API密钥** | 保留前4位 | `api_key: "sk-a****"` |
| **手机号** | 保留前3后4位 | `phone: "138****1234"` |
| **邮箱** | 保留前3字符和域名 | `email: "abc***@example.com"` |
| **身份证** | 保留前3后4位 | `id_card: "110***********1234"` |
| **银行卡** | 保留前4后4位 | `bank_card: "6222****1234"` |
| **Token** | 保留前8位 | `token: "eyJhbGci****"` |

### 脱敏器实现

```python
# backend/core/logger/desensitizer.py
"""
文件名: desensitizer.py
路径: backend/core/logger/desensitizer.py
功能: 日志敏感信息脱敏过滤器，自动脱敏敏感字段
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

import re
from typing import Any


class LogDesensitizer:
    """
    日志敏感信息脱敏器。
    
    自动识别并脱敏日志中的敏感信息，支持自定义脱敏规则。
    
    Attributes:
        SENSITIVE_FIELDS: 敏感字段名称集合
        DESENSITIZE_PATTERNS: 正则脱敏规则列表
    """
    
    # 敏感字段名称（完全匹配）
    SENSITIVE_FIELDS = {
        "password",
        "passwd",
        "pwd",
        "secret",
        "token",
        "access_token",
        "refresh_token",
        "api_key",
        "apikey",
        "private_key",
        "secret_key",
        "authorization",
        "credential",
    }
    
    # 正则脱敏规则
    DESENSITIZE_PATTERNS = [
        # 手机号：保留前3后4位
        (r"(1[3-9]\d)\d{4}(\d{4})", r"\1****\2"),
        # 邮箱：保留前3字符和域名
        (r"([a-zA-Z0-9]{3})[a-zA-Z0-9._%+-]+@([a-zA-Z0-9.-]+\.[a-zA-Z]{2,})", r"\1***@\2"),
        # 身份证：保留前3后4位
        (r"(\d{3})\d{11}(\d{4})", r"\1***********\2"),
        # 银行卡：保留前4后4位
        (r"(\d{4})\d{8,11}(\d{4})", r"\1****\2"),
        # JWT Token：保留前8位
        (r"(eyJ[a-zA-Z0-9_-]{5})[a-zA-Z0-9_-]+\.(eyJ[a-zA-Z0-9_-]{5})[a-zA-Z0-9_-]+\.[a-zA-Z0-9_-]+", r"\1****.\2****.****"),
    ]
    
    @classmethod
    def desensitize(cls, data: Any) -> Any:
        """
        脱敏数据。
        
        Args:
            data: 待脱敏的数据（字典、列表、字符串）
        
        Returns:
            脱敏后的数据
        
        Example:
            >>> LogDesensitizer.desensitize({"password": "123456"})
            {'password': '***'}
        """
        if isinstance(data, dict):
            return cls._desensitize_dict(data)
        elif isinstance(data, list):
            return [cls.desensitize(item) for item in data]
        elif isinstance(data, str):
            return cls._desensitize_string(data)
        else:
            return data
    
    @classmethod
    def _desensitize_dict(cls, data: dict) -> dict:
        """
        脱敏字典数据。
        
        Args:
            data: 字典数据
        
        Returns:
            脱敏后的字典
        """
        result = {}
        for key, value in data.items():
            # 检查字段名是否敏感
            if key.lower() in cls.SENSITIVE_FIELDS:
                result[key] = "***"
            else:
                result[key] = cls.desensitize(value)
        return result
    
    @classmethod
    def _desensitize_string(cls, text: str) -> str:
        """
        脱敏字符串中的敏感信息。
        
        Args:
            text: 待脱敏的字符串
        
        Returns:
            脱敏后的字符串
        """
        result = text
        for pattern, replacement in cls.DESENSITIZE_PATTERNS:
            result = re.sub(pattern, replacement, result)
        return result
    
    @classmethod
    def add_sensitive_field(cls, field_name: str) -> None:
        """
        添加敏感字段名称。
        
        Args:
            field_name: 敏感字段名称
        """
        cls.SENSITIVE_FIELDS.add(field_name.lower())
    
    @classmethod
    def add_pattern(cls, pattern: str, replacement: str) -> None:
        """
        添加脱敏规则。
        
        Args:
            pattern: 正则表达式模式
            replacement: 替换字符串
        """
        cls.DESENSITIZE_PATTERNS.append((pattern, replacement))
```

### 脱敏过滤器集成

```python
# backend/core/logger/filters.py
"""
文件名: filters.py
路径: backend/core/logger/filters.py
功能: 日志过滤器，集成脱敏、采样、级别过滤
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
依赖: loguru>=0.7.0
"""

from loguru import logger
from .desensitizer import LogDesensitizer


def desensitize_filter(record: dict) -> bool:
    """
    脱敏过滤器。
    
    在日志输出前自动脱敏敏感信息。
    
    Args:
        record: Loguru日志记录对象
    
    Returns:
        始终返回True，允许日志输出
    """
    # 脱敏extra字段
    if "extra" in record:
        record["extra"] = LogDesensitizer.desensitize(record["extra"])
    
    # 脱敏消息
    record["message"] = LogDesensitizer.desensitize(record["message"])
    
    return True


def device_log_filter(record: dict) -> bool:
    """
    设备日志过滤器。
    
    仅输出设备相关的日志，用于设备日志单独存储。
    
    Args:
        record: Loguru日志记录对象
    
    Returns:
        是否为设备相关日志
    """
    extra = record.get("extra", {})
    return "device_name" in extra


def audit_log_filter(record: dict) -> bool:
    """
    审计日志过滤器。
    
    仅输出审计相关的日志，用于安全审计。
    
    Args:
        record: Loguru日志记录对象
    
    Returns:
        是否为审计日志
    """
    extra = record.get("extra", {})
    return extra.get("is_audit", False)


def error_log_filter(record: dict) -> bool:
    """
    错误日志过滤器。
    
    仅输出ERROR及以上级别的日志。
    
    Args:
        record: Loguru日志记录对象
    
    Returns:
        是否为错误日志
    """
    return record["level"].no >= 40  # ERROR = 40


def sampling_filter(sample_rate: float = 0.1):
    """
    采样过滤器（用于DEBUG日志）。
    
    按比例采样DEBUG日志，降低日志量。
    
    Args:
        sample_rate: 采样率，0.0-1.0
    
    Returns:
        过滤器函数
    """
    import random
    
    def _filter(record: dict) -> bool:
        if record["level"].name == "DEBUG":
            return random.random() < sample_rate
        return True
    
    return _filter
```

---

## 日志存储与归档

### 存储目录结构

```
logs/
├── app/                      # 应用日志
│   ├── app-2026-03-28.log    # 按日期轮转
│   ├── app-2026-03-27.log
│   └── archive/              # 归档日志
│       ├── app-2026-03.zip
│       └── app-2026-02.zip
├── device/                   # 设备日志
│   ├── motor_x-2026-03-28.log
│   ├── motor_y-2026-03-28.log
│   └── archive/
├── audit/                    # 审计日志
│   ├── audit-2026-03-28.log
│   └── archive/
└── error/                    # 错误日志
    ├── error-2026-03-28.log
    └── archive/
```

### 日志轮转配置

```python
# backend/core/logger/setup.py
"""
文件名: setup.py
路径: backend/core/logger/setup.py
功能: 日志系统初始化，配置日志输出、轮转、归档
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
依赖: loguru>=0.7.0
"""

from pathlib import Path
from loguru import logger
from .formatters import json_formatter, console_formatter
from .filters import desensitize_filter, device_log_filter, audit_log_filter, error_log_filter


def setup_logger(config) -> None:
    """
    初始化日志系统。
    
    根据配置初始化日志输出、格式、轮转、归档策略。
    
    Args:
        config: 日志配置对象
    
    配置项:
        - log.level: 日志级别
        - log.log_dir: 日志目录
        - log.rotation: 轮转大小
        - log.retention: 保留时间
        - log.compression: 压缩格式
        - log.enable_desensitization: 是否启用脱敏
        - debug: 是否为调试模式
    """
    # 移除默认处理器
    logger.remove()
    
    # 创建日志目录
    log_dir = Path(config.log.log_dir)
    log_dir.mkdir(parents=True, exist_ok=True)
    
    # 控制台输出（开发环境）
    if config.debug:
        logger.add(
            sink=lambda msg: print(console_formatter(msg.record), end=""),
            level=config.log.level,
            filter=desensitize_filter if config.log.enable_desensitization else None,
            colorize=True,
        )
    
    # 应用日志文件（JSON格式）
    logger.add(
        sink=str(log_dir / "app" / "app-{time:YYYY-MM-DD}.log"),
        format=json_formatter,
        level=config.log.level,
        rotation=config.log.rotation,  # 10 MB
        retention=config.log.retention,  # 30 days
        compression=config.log.compression,  # zip
        filter=desensitize_filter if config.log.enable_desensitization else None,
        serialize=True,
        enqueue=True,  # 异步写入
    )
    
    # 设备日志文件（单独存储）
    logger.add(
        sink=str(log_dir / "device" / "{extra[device_name]}-{time:YYYY-MM-DD}.log"),
        format=json_formatter,
        level="DEBUG",
        rotation="10 MB",
        retention="90 days",
        compression="zip",
        filter=device_log_filter,
        serialize=True,
        enqueue=True,
    )
    
    # 审计日志文件（单独存储，长期保留）
    logger.add(
        sink=str(log_dir / "audit" / "audit-{time:YYYY-MM-DD}.log"),
        format=json_formatter,
        level="INFO",
        rotation="10 MB",
        retention="365 days",  # 审计日志保留1年
        compression="zip",
        filter=audit_log_filter,
        serialize=True,
        enqueue=True,
    )
    
    # 错误日志文件（单独存储，便于排查）
    logger.add(
        sink=str(log_dir / "error" / "error-{time:YYYY-MM-DD}.log"),
        format=json_formatter,
        level="ERROR",
        rotation="10 MB",
        retention="90 days",
        compression="zip",
        filter=desensitize_filter if config.log.enable_desensitization else None,
        serialize=True,
        enqueue=True,
    )
    
    logger.info(
        "日志系统初始化完成",
        extra={
            "log_level": config.log.level,
            "log_dir": str(log_dir),
            "desensitization_enabled": config.log.enable_desensitization,
        }
    )


def get_logger(name: str = __name__):
    """
    获取日志记录器。
    
    Args:
        name: 模块名称
    
    Returns:
        日志记录器实例
    """
    return logger.bind(name=name)
```

### 日志归档策略

| 日志类型 | 轮转大小 | 保留时间 | 压缩格式 | 存储位置 |
|---------|---------|---------|---------|---------|
| **应用日志** | 10 MB | 30 days | zip | logs/app/ |
| **设备日志** | 10 MB | 90 days | zip | logs/device/ |
| **审计日志** | 10 MB | 365 days | zip | logs/audit/ |
| **错误日志** | 10 MB | 90 days | zip | logs/error/ |

**日志记录执行标准**：
| 触发条件 | 执行步骤 | 输出标准 |
|---------|---------|---------|
| 业务操作开始 | 记录INFO日志 | 包含operation、request_id、参数 |
| 业务操作成功 | 记录INFO日志 | 包含operation、duration、结果摘要 |
| 业务操作失败 | 记录ERROR日志 | 包含exc_info=True、错误详情 |
| 设备状态变更 | 记录INFO日志 | 包含device_name、状态字段 |
| 安全敏感操作 | 记录审计日志 | is_audit=True、用户信息、IP地址 |

---

## 日志代码示例

### 业务代码日志记录

```python
# backend/services/experiment_service.py
"""
文件名: experiment_service.py
路径: backend/services/experiment_service.py
功能: 实验管理服务，演示日志最佳实践
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

from typing import Optional
from core.logger import get_logger

logger = get_logger(__name__)


class ExperimentService:
    """实验管理服务"""
    
    def start_experiment(
        self,
        experiment_id: str,
        user_id: str,
        config: dict
    ) -> bool:
        """
        启动实验。
        
        Args:
            experiment_id: 实验ID
            user_id: 用户ID
            config: 实验配置
        
        Returns:
            启动结果
        """
        # 记录实验开始（INFO级别）
        logger.info(
            "实验开始执行",
            extra={
                "experiment_id": experiment_id,
                "user_id": user_id,
                "config": config,
            }
        )
        
        try:
            # 执行实验逻辑
            self._validate_config(config)
            self._initialize_devices(config.get("devices", []))
            self._start_data_collection(experiment_id)
            
            # 记录实验启动成功
            logger.info(
                "实验启动成功",
                extra={
                    "experiment_id": experiment_id,
                    "user_id": user_id,
                    "device_count": len(config.get("devices", [])),
                }
            )
            
            return True
            
        except Exception as e:
            # 记录实验启动失败（ERROR级别）
            logger.error(
                f"实验启动失败: {str(e)}",
                extra={
                    "experiment_id": experiment_id,
                    "user_id": user_id,
                    "error_type": e.__class__.__name__,
                },
                exc_info=True  # 记录堆栈
            )
            raise
    
    def _validate_config(self, config: dict) -> None:
        """验证实验配置"""
        # 记录调试信息（DEBUG级别）
        logger.debug(
            "验证实验配置",
            extra={"config": config}
        )
        
        # 验证逻辑...
        if not config.get("devices"):
            logger.warning(
                "实验配置缺少设备列表，使用默认设备",
                extra={"config": config}
            )
```

### 审计日志记录

```python
# backend/services/auth_service.py
"""
文件名: auth_service.py
路径: backend/services/auth_service.py
功能: 认证服务，演示审计日志记录
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

from core.logger import get_logger

logger = get_logger(__name__)


class AuthService:
    """认证服务"""
    
    def login(self, username: str, password: str, ip_address: str) -> dict:
        """
        用户登录。
        
        Args:
            username: 用户名
            password: 密码（已脱敏）
            ip_address: 客户端IP地址
        
        Returns:
            登录结果
        """
        # 验证用户
        user = self._authenticate(username, password)
        
        if user:
            # 记录审计日志：登录成功
            logger.info(
                "用户登录成功",
                extra={
                    "is_audit": True,  # 标记为审计日志
                    "user_id": user["id"],
                    "username": username,
                    "ip_address": ip_address,
                    "action": "login",
                    "result": "success",
                }
            )
            return {"token": self._generate_token(user)}
        else:
            # 记录审计日志：登录失败
            logger.warning(
                "用户登录失败",
                extra={
                    "is_audit": True,
                    "username": username,
                    "ip_address": ip_address,
                    "action": "login",
                    "result": "failed",
                }
            )
            raise AuthenticationError("用户名或密码错误")
    
    def logout(self, user_id: str, ip_address: str) -> None:
        """用户登出"""
        logger.info(
            "用户登出",
            extra={
                "is_audit": True,
                "user_id": user_id,
                "ip_address": ip_address,
                "action": "logout",
                "result": "success",
            }
        )
```

### 设备日志记录

```python
# backend/services/device_service.py
"""
文件名: device_service.py
路径: backend/services/device_service.py
功能: 设备管理服务，演示设备日志记录
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

from core.logger import get_logger

logger = get_logger(__name__)


class DeviceService:
    """设备管理服务"""
    
    def connect_device(self, device_name: str, port: str) -> bool:
        """
        连接设备。
        
        Args:
            device_name: 设备名称
            port: 串口路径
        
        Returns:
            连接结果
        """
        logger.info(
            "开始连接设备",
            extra={
                "device_name": device_name,
                "port": port,
            }
        )
        
        try:
            # 执行连接逻辑
            result = self._do_connect(device_name, port)
            
            logger.info(
                "设备连接成功",
                extra={
                    "device_name": device_name,
                    "port": port,
                    "connection_type": "modbus",
                }
            )
            
            return result
            
        except Exception as e:
            logger.error(
                f"设备连接失败: {str(e)}",
                extra={
                    "device_name": device_name,
                    "port": port,
                    "error_type": e.__class__.__name__,
                },
                exc_info=True
            )
            raise
```

---

## 相关文档链接

- [统一配置管理](./unified-configuration-management.md)
- [全局异常处理](./global-exception-handling.md)
- [安全开发规范](../15-安全开发规范/README.md)

---

## 文档维护

- **文档负责人**：Agent
- **创建日期**：2026-03-27
- **最后更新时间**：2026-03-28
- **更新日志**：
  - v2.0.0 (2026-03-28)：重构文档结构，增加科研级精度标准，补充完整代码示例
  - v1.0.0 (2026-03-27)：初始版本，创建结构化日志体系文档框架

---

## 关联上下文
→ 关联：[统一配置管理](./unified-configuration-management.md) - 日志配置模型定义
→ 关联：[全局异常处理](./global-exception-handling.md) - 异常日志记录规范
→ 关联：[安全开发规范](../15-安全开发规范/README.md) - 审计日志安全要求
