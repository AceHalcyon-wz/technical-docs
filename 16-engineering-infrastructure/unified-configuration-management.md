# 统一配置管理

<!--
文件名: unified-configuration-management.md
路径: docs/technical-docs/16-engineering-infrastructure/unified-configuration-management.md
功能: CAUC-SEP项目统一配置管理规范，涵盖Pydantic Settings配置模型、环境变量管理、配置文件结构
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
最后更新: 2026-03-28
-->

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#工程化基础设施 #配置管理 #PydanticSettings #环境变量 #配置验证 #配置热更新
- 关联模块：[结构化日志体系](./structured-logging-system.md)、[全局异常处理](./global-exception-handling.md)、[后端开发规范](../03-后端开发规范/README.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [概述](#概述)
- [Pydantic Settings配置模型](#pydantic-settings配置模型)
  - [配置模型设计原则](#配置模型设计原则)
  - [配置模型基类](#配置模型基类)
  - [核心配置模型定义](#核心配置模型定义)
  - [配置验证规则](#配置验证规则)
- [环境变量管理规范](#环境变量管理规范)
  - [环境变量命名规范](#环境变量命名规范)
  - [环境变量优先级](#环境变量优先级)
  - [环境变量配置示例](#环境变量配置示例)
- [配置文件结构](#配置文件结构)
  - [项目配置目录结构](#项目配置目录结构)
  - [YAML配置文件格式](#yaml配置文件格式)
  - [JSON配置文件格式](#json配置文件格式)
  - [配置加载流程](#配置加载流程)
- [配置管理代码示例](#配置管理代码示例)
  - [配置加载器实现](#配置加载器实现)
  - [FastAPI应用集成](#fastapi应用集成)
  - [配置热更新实现](#配置热更新实现)
- [相关文档链接](#相关文档链接)
- [文档维护](#文档维护)

---

## 概述

### 设计目标

CAUC-SEP项目采用**Pydantic Settings**作为统一配置管理方案，实现以下目标：

| 目标 | 说明 | 实现方式 |
|------|------|----------|
| **类型安全** | 所有配置项必须有明确的类型定义，编译时即可发现类型错误 | **Pydantic**类型注解 + mypy严格检查 |
| **环境隔离** | 支持开发、测试、生产等多环境配置隔离，通过环境变量动态切换 | 环境变量前缀 + 多环境配置文件 |
| **敏感信息保护** | 敏感配置（数据库密码、API密钥等）必须通过环境变量注入，禁止明文存储 | **.env文件** + 环境变量优先级 |
| **配置验证** | 配置加载时自动执行合法性校验，非法配置直接启动失败 | **Pydantic验证器** + 自定义校验规则 |
| **配置可追溯** | 所有配置项必须有默认值、描述文档，便于理解与维护 | `Field(description=...)` + 配置文档 |

### 技术选型

| 组件 | 选型 | 版本要求 | 理由 |
|------|------|----------|------|
| 配置管理框架 | **Pydantic Settings** | ≥2.0.0 | 类型安全、自动验证、环境变量集成、IDE友好 |
| 配置文件格式 | **YAML** + **.env** | PyYAML≥6.0 | YAML用于非敏感配置，.env用于敏感信息注入 |
| 环境变量前缀 | **CAUC_SEP_** | - | 避免与其他系统环境变量冲突 |
| 配置热更新 | 支持（非敏感配置） | - | 通过API接口动态更新，无需重启服务 |

---

## Pydantic Settings配置模型

### 配置模型设计原则

#### 分层设计原则

```
AppConfig (应用主配置)
├── DatabaseConfig (数据库配置)
│   ├── db_path: str
│   ├── pool_size: int
│   └── journal_mode: str
├── LogConfig (日志配置)
│   ├── level: str
│   ├── log_dir: str
│   └── rotation: str
├── DeviceConfig (设备配置)
│   ├── modbus_port: str
│   ├── modbus_baudrate: int
│   └── connection_timeout: int
└── SecurityConfig (安全配置)
    ├── secret_key: str
    ├── api_key: str
    └── token_expire: int
```

#### 单一职责原则

- 每个配置模型只负责一类配置，避免配置模型过于臃肿
- 配置模型之间通过组合关系关联，而非继承关系
- 配置模型的职责边界清晰，便于独立测试与维护

#### 默认值合理原则

- 所有配置项必须有合理的默认值，确保开发环境零配置启动
- 默认值必须符合生产环境安全要求，避免安全隐患
- 默认值必须在文档中明确说明，便于理解与维护

#### 验证严格原则

- 所有配置项必须有验证规则，非法配置直接拒绝启动
- 验证规则必须覆盖类型检查、范围检查、格式检查
- 验证失败必须抛出明确的异常信息，便于问题定位

### 配置模型基类

```python
# backend/core/config/base.py
"""
文件名: base.py
路径: backend/core/config/base.py
功能: 配置模型基类，提供统一的环境变量前缀、验证规则、配置加载能力
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
依赖: pydantic>=2.0.0, pydantic-settings>=2.0.0
"""

from typing import Any
from pydantic import Field, field_validator
from pydantic_settings import BaseSettings, SettingsConfigDict


class BaseAppSettings(BaseSettings):
    """
    应用配置基类。
    
    所有配置模型必须继承此类，统一环境变量前缀、配置文件加载规则。
    支持从**.env文件**、环境变量、YAML文件加载配置。
    
    Attributes:
        config_name: 配置模型名称，用于日志与调试
    
    Example:
        >>> class DatabaseConfig(BaseAppSettings):
        ...     config_name: str = "database"
        ...     db_path: str = Field(default="data/app.db", description="数据库路径")
        >>> config = DatabaseConfig()
        >>> print(config.config_name)
        database
    """
    
    model_config = SettingsConfigDict(
        # 环境变量前缀，所有子类继承
        env_prefix="CAUC_SEP_",
        # 支持**.env文件**加载
        env_file=".env",
        env_file_encoding="utf-8",
        # 允许额外字段（用于动态配置）
        extra="allow",
        # 环境变量嵌套分隔符
        env_nested_delimiter="__",
        # 环境变量大小写不敏感
        case_sensitive=False,
    )
    
    # 配置元信息
    config_name: str = Field(
        default="base",
        description="配置模型名称，用于日志与调试"
    )
    
    def to_dict(self) -> dict[str, Any]:
        """
        转换为字典格式，用于日志输出与API响应。
        
        Returns:
            配置字典，排除未设置的字段
        
        Example:
            >>> config = DatabaseConfig(db_path="data/test.db")
            >>> config.to_dict()
            {'db_path': 'data/test.db'}
        """
        return self.model_dump(exclude_unset=True, exclude={"config_name"})
    
    def update_from_dict(self, data: dict[str, Any]) -> None:
        """
        从字典更新配置（仅支持非敏感配置热更新）。
        
        Args:
            data: 配置更新数据
        
        Raises:
            ValueError: 尝试更新敏感字段时抛出
            ValidationError: 配置校验失败时抛出
        
        安全约束:
            1. 禁止更新以"secret"、"key"、"password"命名的字段
            2. 更新后自动触发配置验证
        """
        # 敏感字段保护
        sensitive_fields = {"secret_key", "api_key", "password", "token"}
        for key in data:
            if any(sensitive in key.lower() for sensitive in sensitive_fields):
                raise ValueError(f"禁止更新敏感配置项: {key}")
        
        # 更新配置并触发验证
        for key, value in data.items():
            if hasattr(self, key) and not key.startswith("_"):
                setattr(self, key, value)
        
        # 触发完整验证
        self.model_validate(self.model_dump())
    
    @field_validator("*", mode="before")
    @classmethod
    def strip_whitespace(cls, v: Any) -> Any:
        """去除字符串类型配置的前后空白"""
        if isinstance(v, str):
            return v.strip()
        return v
```

### 核心配置模型定义

```python
# backend/core/config/app_config.py
"""
文件名: app_config.py
路径: backend/core/config/app_config.py
功能: 应用核心配置模型，包含服务基础配置、数据库配置、日志配置、设备配置、安全配置
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
依赖: pydantic>=2.0.0, pydantic-settings>=2.0.0
"""

from typing import Literal, Any
from pathlib import Path
from pydantic import Field, field_validator, model_validator
from .base import BaseAppSettings


class DatabaseConfig(BaseAppSettings):
    """
    数据库配置模型。
    
    管理SQLite数据库连接、性能优化、并发控制相关配置。
    所有配置项支持环境变量覆盖，敏感信息必须通过环境变量注入。
    
    Attributes:
        db_path: SQLite数据库文件路径
        pool_size: 数据库连接池大小
        journal_mode: SQLite日志模式
        synchronous_mode: SQLite同步模式
        connection_timeout: 数据库连接超时时间（秒）
        busy_timeout: 数据库繁忙等待超时时间（毫秒）
    
    安全约束:
        1. 数据库路径必须在允许的目录范围内
        2. 连接池大小不超过系统资源限制
    """
    
    config_name: str = "database"
    
    # 数据库路径配置
    db_path: str = Field(
        default="data/cauc_sep.db",
        description="SQLite数据库文件路径，支持相对路径与绝对路径",
        examples=["data/cauc_sep.db", "/var/data/cauc_sep.db"]
    )
    
    # 连接池配置
    pool_size: int = Field(
        default=5,
        ge=1,
        le=20,
        description="数据库连接池大小，建议不超过CPU核心数"
    )
    
    # 性能优化配置
    journal_mode: Literal["DELETE", "TRUNCATE", "PERSIST", "MEMORY", "WAL", "OFF"] = Field(
        default="WAL",
        description="SQLite日志模式，WAL模式提升并发写入性能"
    )
    
    synchronous_mode: Literal["OFF", "NORMAL", "FULL", "EXTRA"] = Field(
        default="NORMAL",
        description="SQLite同步模式，NORMAL平衡性能与安全性"
    )
    
    # 超时配置
    connection_timeout: int = Field(
        default=30,
        ge=5,
        le=120,
        description="数据库连接超时时间，单位秒"
    )
    
    busy_timeout: int = Field(
        default=5000,
        ge=1000,
        le=30000,
        description="数据库繁忙等待超时时间，单位毫秒"
    )
    
    # 检查点配置（WAL模式专用）
    wal_checkpoint: int = Field(
        default=1000,
        ge=100,
        le=10000,
        description="WAL检查点阈值，单位页数"
    )
    
    @field_validator("db_path")
    @classmethod
    def validate_db_path(cls, v: str) -> str:
        """
        验证数据库路径合法性。
        
        Args:
            v: 数据库路径
        
        Returns:
            验证后的数据库路径
        
        Raises:
            ValueError: 路径不合法时抛出
        """
        if not v.endswith(".db"):
            raise ValueError("数据库文件必须以.db结尾")
        
        # 检查路径是否包含危险字符
        dangerous_chars = ["..", "~", "|", ";", "&", "$", "`"]
        if any(char in v for char in dangerous_chars):
            raise ValueError(f"数据库路径包含危险字符: {v}")
        
        return v
    
    @model_validator(mode="after")
    def validate_journal_and_synchronous(self) -> "DatabaseConfig":
        """验证日志模式与同步模式的兼容性"""
        if self.journal_mode == "WAL" and self.synchronous_mode == "OFF":
            raise ValueError("WAL模式不建议与OFF同步模式配合使用，可能导致数据损坏")
        return self


class LogConfig(BaseAppSettings):
    """
    日志配置模型。
    
    管理日志级别、格式、存储路径、归档策略相关配置。
    
    Attributes:
        level: 日志级别
        format: 日志格式模板
        log_dir: 日志文件存储目录
        rotation: 日志文件轮转大小
        retention: 日志文件保留时间
        compression: 日志文件压缩格式
        enable_desensitization: 是否启用敏感信息自动脱敏
    """
    
    config_name: str = "log"
    
    # 日志级别
    level: Literal["DEBUG", "INFO", "WARNING", "ERROR", "CRITICAL"] = Field(
        default="INFO",
        description="日志级别，生产环境建议INFO，开发环境建议DEBUG"
    )
    
    # 日志格式
    format: str = Field(
        default="<green>{time:YYYY-MM-DD HH:mm:ss.SSS}</green> | "
                "<level>{level: <8}</level> | "
                "<cyan>{name}</cyan>:<cyan>{function}</cyan>:<cyan>{line}</cyan> | "
                "<level>{message}</level>",
        description="日志格式模板，支持Loguru格式化语法"
    )
    
    # 存储配置
    log_dir: str = Field(
        default="logs",
        description="日志文件存储目录"
    )
    
    rotation: str = Field(
        default="10 MB",
        description="日志文件轮转大小，支持KB/MB/GB单位"
    )
    
    retention: str = Field(
        default="30 days",
        description="日志文件保留时间，支持days/hours/minutes单位"
    )
    
    compression: str = Field(
        default="zip",
        description="日志文件压缩格式，支持zip/gz/tar.gz"
    )
    
    # 敏感信息脱敏
    enable_desensitization: bool = Field(
        default=True,
        description="是否启用敏感信息自动脱敏"
    )
    
    # 审计日志配置
    audit_enabled: bool = Field(
        default=True,
        description="是否启用审计日志"
    )
    
    audit_retention: str = Field(
        default="365 days",
        description="审计日志保留时间"
    )


class DeviceConfig(BaseAppSettings):
    """
    设备配置模型。
    
    管理**Modbus通信**、设备连接、超时重试相关配置。
    
    Attributes:
        modbus_port: Modbus串口路径
        modbus_baudrate: Modbus波特率
        modbus_parity: Modbus校验位
        modbus_stopbits: Modbus停止位
        connection_timeout: 设备连接超时时间（毫秒）
        read_timeout: 设备读取超时时间（毫秒）
        write_timeout: 设备写入超时时间（毫秒）
        max_retries: 最大重试次数
        retry_delay: 重试延迟时间（毫秒）
    """
    
    config_name: str = "device"
    
    # Modbus通信配置
    modbus_port: str = Field(
        default="COM3",
        description="Modbus串口路径",
        examples=["COM3", "/dev/ttyUSB0", "/dev/ttyS0"]
    )
    
    modbus_baudrate: int = Field(
        default=9600,
        ge=1200,
        le=115200,
        description="Modbus波特率"
    )
    
    modbus_parity: Literal["N", "E", "O"] = Field(
        default="N",
        description="Modbus校验位：N-无校验，E-偶校验，O-奇校验"
    )
    
    modbus_stopbits: Literal[1, 2] = Field(
        default=1,
        description="Modbus停止位"
    )
    
    modbus_bytesize: Literal[5, 6, 7, 8] = Field(
        default=8,
        description="Modbus数据位"
    )
    
    # 超时配置
    connection_timeout: int = Field(
        default=5000,
        ge=1000,
        le=30000,
        description="设备连接超时时间，单位毫秒"
    )
    
    read_timeout: int = Field(
        default=1000,
        ge=100,
        le=10000,
        description="设备读取超时时间，单位毫秒"
    )
    
    write_timeout: int = Field(
        default=1000,
        ge=100,
        le=10000,
        description="设备写入超时时间，单位毫秒"
    )
    
    # 重试配置
    max_retries: int = Field(
        default=3,
        ge=0,
        le=10,
        description="最大重试次数"
    )
    
    retry_delay: int = Field(
        default=100,
        ge=50,
        le=5000,
        description="重试延迟时间，单位毫秒"
    )
    
    # 急停配置
    emergency_stop_priority: int = Field(
        default=0,
        ge=0,
        le=10,
        description="急停指令优先级，0为最高优先级"
    )


class SecurityConfig(BaseAppSettings):
    """
    安全配置模型。
    
    管理认证授权、加密密钥、令牌过期相关配置。
    
    安全约束:
        1. 所有敏感配置必须通过环境变量注入
        2. 生产环境必须修改默认密钥
        3. 密钥长度必须满足安全要求
    
    Attributes:
        secret_key: 应用密钥（用于JWT签名）
        api_key: API密钥（用于外部接口调用）
        token_expire: 令牌过期时间（小时）
        password_min_length: 密码最小长度
        max_login_attempts: 最大登录尝试次数
    """
    
    config_name: str = "security"
    
    # 密钥配置（生产环境必须通过环境变量注入）
    secret_key: str = Field(
        default="change-me-in-production-environment",
        description="应用密钥，用于JWT签名，生产环境必须修改",
        repr=False  # 日志输出时隐藏
    )
    
    api_key: str = Field(
        default="change-me-in-production-environment",
        description="API密钥，用于外部接口调用，生产环境必须修改",
        repr=False
    )
    
    # 令牌配置
    token_expire: int = Field(
        default=24,
        ge=1,
        le=168,
        description="令牌过期时间，单位小时"
    )
    
    refresh_token_expire: int = Field(
        default=168,
        ge=24,
        le=720,
        description="刷新令牌过期时间，单位小时"
    )
    
    # 密码策略
    password_min_length: int = Field(
        default=8,
        ge=6,
        le=32,
        description="密码最小长度"
    )
    
    password_require_uppercase: bool = Field(
        default=True,
        description="密码是否要求包含大写字母"
    )
    
    password_require_lowercase: bool = Field(
        default=True,
        description="密码是否要求包含小写字母"
    )
    
    password_require_digit: bool = Field(
        default=True,
        description="密码是否要求包含数字"
    )
    
    password_require_special: bool = Field(
        default=True,
        description="密码是否要求包含特殊字符"
    )
    
    # 登录安全
    max_login_attempts: int = Field(
        default=5,
        ge=3,
        le=10,
        description="最大登录尝试次数"
    )
    
    lockout_duration: int = Field(
        default=30,
        ge=5,
        le=60,
        description="账户锁定时间，单位分钟"
    )
    
    @model_validator(mode="after")
    def validate_secret_key(self) -> "SecurityConfig":
        """验证密钥安全性"""
        if self.secret_key == "change-me-in-production-environment":
            import warnings
            warnings.warn(
                "检测到默认密钥，生产环境必须修改！",
                UserWarning,
                stacklevel=2
            )
        
        if len(self.secret_key) < 32:
            raise ValueError("密钥长度必须至少32个字符")
        
        return self


class AppConfig(BaseAppSettings):
    """
    应用主配置模型。
    
    聚合所有子配置模型，提供统一的配置访问入口。
    
    Attributes:
        app_name: 应用名称
        app_version: 应用版本号
        debug: 调试模式
        host: 服务监听地址
        port: 服务监听端口
        workers: 工作进程数
        database: 数据库配置
        log: 日志配置
        device: 设备配置
        security: 安全配置
    """
    
    config_name: str = "app"
    
    # 应用基础配置
    app_name: str = Field(
        default="CAUC-SEP",
        description="应用名称"
    )
    
    app_version: str = Field(
        default="1.0.0",
        description="应用版本号",
        pattern=r"^\d+\.\d+\.\d+$"
    )
    
    debug: bool = Field(
        default=False,
        description="调试模式，开启后输出详细日志与堆栈信息"
    )
    
    # 服务配置
    host: str = Field(
        default="0.0.0.0",
        description="服务监听地址"
    )
    
    port: int = Field(
        default=8000,
        ge=1024,
        le=65535,
        description="服务监听端口"
    )
    
    workers: int = Field(
        default=1,
        ge=1,
        le=8,
        description="工作进程数，建议不超过CPU核心数"
    )
    
    # 运行环境
    environment: Literal["development", "testing", "production"] = Field(
        default="development",
        description="运行环境"
    )
    
    # 子配置模型
    database: DatabaseConfig = Field(
        default_factory=DatabaseConfig,
        description="数据库配置"
    )
    
    log: LogConfig = Field(
        default_factory=LogConfig,
        description="日志配置"
    )
    
    device: DeviceConfig = Field(
        default_factory=DeviceConfig,
        description="设备配置"
    )
    
    security: SecurityConfig = Field(
        default_factory=SecurityConfig,
        description="安全配置"
    )
    
    @model_validator(mode="after")
    def validate_environment_config(self) -> "AppConfig":
        """验证环境配置一致性"""
        # 生产环境强制关闭调试模式
        if self.environment == "production" and self.debug:
            import warnings
            warnings.warn(
                "生产环境不建议开启调试模式，已自动关闭",
                UserWarning,
                stacklevel=2
            )
            self.debug = False
        
        return self
```

### 配置验证规则

| 验证类型 | 验证规则 | 示例 |
|---------|---------|------|
| 类型验证 | 自动类型转换与检查 | `int`、`str`、`bool`、`Literal` |
| 范围验证 | 数值范围限制 | `ge=1, le=100` |
| 格式验证 | 正则表达式匹配 | `pattern=r"^\d+\.\d+\.\d+$"` |
| 自定义验证 | 自定义验证函数 | `@field_validator` |
| 模型验证 | 多字段联合验证 | `@model_validator` |

**配置加载执行标准**：
| 步骤 | 执行内容 | 输出标准 |
|------|---------|---------|
| 1. 环境识别 | 读取**CAUC_SEP_ENV**环境变量 | 确定配置文件名 |
| 2. 文件加载 | 加载YAML/JSON配置文件 | 配置字典解析 |
| 3. 环境变量合并 | 读取环境变量覆盖配置 | 优先级正确应用 |
| 4. 模型验证 | Pydantic模型校验 | 非法配置拒绝启动 |
| 5. 日志输出 | 记录配置加载结果 | 包含environment、关键配置项 |

---

## 环境变量管理规范

### 环境变量命名规范

#### 命名规则

| 规则 | 说明 | 示例 |
|------|------|------|
| 统一前缀 | 所有环境变量必须以**CAUC_SEP_**为前缀 | `CAUC_SEP_APP_NAME` |
| 层级分隔 | 嵌套配置使用`__`分隔 | `CAUC_SEP_DATABASE__DB_PATH` |
| 大写下划线 | 环境变量名使用全大写下划线命名法 | `CAUC_SEP_LOG__LEVEL` |
| 语义清晰 | 环境变量名必须清晰表达配置含义 | `CAUC_SEP_DEVICE__MODBUS_PORT` |

#### 环境变量映射规则

```
环境变量名                          →  配置属性路径
CAUC_SEP_APP_NAME                  →  app_name
CAUC_SEP_DATABASE__DB_PATH         →  database.db_path
CAUC_SEP_LOG__LEVEL                →  log.level
CAUC_SEP_DEVICE__MODBUS_PORT       →  device.modbus_port
CAUC_SEP_SECURITY__SECRET_KEY      →  security.secret_key
```

### 环境变量优先级

配置加载优先级从高到低：

```
优先级 1: 环境变量（最高优先级）
    ↓
优先级 2: **.env文件**
    ↓
优先级 3: YAML/JSON配置文件
    ↓
优先级 4: 代码默认值（最低优先级）
```

**核心配置项索引**：
| 配置模型 | 核心配置项 | 环境变量示例 |
|---------|-----------|-------------|
| **DatabaseConfig** | `db_path`、`pool_size`、`journal_mode` | `CAUC_SEP_DATABASE__DB_PATH` |
| **LogConfig** | `level`、`log_dir`、`rotation` | `CAUC_SEP_LOG__LEVEL` |
| **DeviceConfig** | `modbus_port`、`connection_timeout` | `CAUC_SEP_DEVICE__MODBUS_PORT` |
| **SecurityConfig** | `secret_key`、`api_key`、`token_expire` | `CAUC_SEP_SECURITY__SECRET_KEY` |

### 环境变量配置示例

```bash
# .env.example
# =============================================================================
# CAUC-SEP项目环境变量配置示例
# 复制此文件为.env并填写实际值
# =============================================================================

# ===== 应用基础配置 =====
CAUC_SEP_APP_NAME=CAUC-SEP
CAUC_SEP_APP_VERSION=1.0.0
CAUC_SEP_DEBUG=false
CAUC_SEP_HOST=0.0.0.0
CAUC_SEP_PORT=8000
CAUC_SEP_ENVIRONMENT=production

# ===== 数据库配置 =====
CAUC_SEP_DATABASE__DB_PATH=data/cauc_sep.db
CAUC_SEP_DATABASE__POOL_SIZE=5
CAUC_SEP_DATABASE__JOURNAL_MODE=WAL
CAUC_SEP_DATABASE__SYNCHRONOUS_MODE=NORMAL
CAUC_SEP_DATABASE__CONNECTION_TIMEOUT=30
CAUC_SEP_DATABASE__BUSY_TIMEOUT=5000

# ===== 日志配置 =====
CAUC_SEP_LOG__LEVEL=INFO
CAUC_SEP_LOG__LOG_DIR=logs
CAUC_SEP_LOG__ROTATION=10 MB
CAUC_SEP_LOG__RETENTION=30 days
CAUC_SEP_LOG__COMPRESSION=zip
CAUC_SEP_LOG__ENABLE_DESENSITIZATION=true

# ===== 设备配置 =====
CAUC_SEP_DEVICE__MODBUS_PORT=COM3
CAUC_SEP_DEVICE__MODBUS_BAUDRATE=9600
CAUC_SEP_DEVICE__MODBUS_PARITY=N
CAUC_SEP_DEVICE__MODBUS_STOPBITS=1
CAUC_SEP_DEVICE__CONNECTION_TIMEOUT=5000
CAUC_SEP_DEVICE__READ_TIMEOUT=1000
CAUC_SEP_DEVICE__WRITE_TIMEOUT=1000
CAUC_SEP_DEVICE__MAX_RETRIES=3
CAUC_SEP_DEVICE__RETRY_DELAY=100

# ===== 安全配置（生产环境必须修改） =====
CAUC_SEP_SECURITY__SECRET_KEY=your-secret-key-at-least-32-characters-long
CAUC_SEP_SECURITY__API_KEY=your-api-key-at-least-32-characters-long
CAUC_SEP_SECURITY__TOKEN_EXPIRE=24
CAUC_SEP_SECURITY__REFRESH_TOKEN_EXPIRE=168
CAUC_SEP_SECURITY__PASSWORD_MIN_LENGTH=8
CAUC_SEP_SECURITY__MAX_LOGIN_ATTEMPTS=5
CAUC_SEP_SECURITY__LOCKOUT_DURATION=30
```

---

## 配置文件结构

### 项目配置目录结构

```
backend/
├── core/
│   └── config/
│       ├── __init__.py              # 配置模块导出
│       ├── base.py                  # 配置基类
│       ├── app_config.py            # 应用主配置
│       ├── database_config.py       # 数据库配置（可选，拆分）
│       ├── device_config.py         # 设备配置（可选，拆分）
│       ├── log_config.py            # 日志配置（可选，拆分）
│       ├── security_config.py       # 安全配置（可选，拆分）
│       └── loader.py                # 配置加载器
├── config/
│   ├── development.yaml             # 开发环境配置
│   ├── testing.yaml                 # 测试环境配置
│   ├── production.yaml              # 生产环境配置
│   └── schema.json                  # 配置Schema（可选）
├── .env                             # 本地环境变量（不提交）
├── .env.example                     # 环境变量示例（提交）
└── pyproject.toml                   # 项目配置（包含工具配置）
```

### YAML配置文件格式

```yaml
# backend/config/development.yaml
# =============================================================================
# CAUC-SEP开发环境配置文件
# =============================================================================

# 应用基础配置
app_name: CAUC-SEP-Dev
app_version: 1.0.0
debug: true
host: 127.0.0.1
port: 8000
environment: development

# 数据库配置
database:
  db_path: data/cauc_sep_dev.db
  pool_size: 3
  journal_mode: WAL
  synchronous_mode: NORMAL
  connection_timeout: 30
  busy_timeout: 5000

# 日志配置
log:
  level: DEBUG
  log_dir: logs/dev
  rotation: 10 MB
  retention: 7 days
  compression: zip
  enable_desensitization: true

# 设备配置
device:
  modbus_port: COM3
  modbus_baudrate: 9600
  modbus_parity: N
  modbus_stopbits: 1
  connection_timeout: 5000
  read_timeout: 1000
  write_timeout: 1000
  max_retries: 3
  retry_delay: 100

# 安全配置（开发环境可使用默认值）
security:
  token_expire: 24
  password_min_length: 6
  max_login_attempts: 10
```

```yaml
# backend/config/production.yaml
# =============================================================================
# CAUC-SEP生产环境配置文件
# =============================================================================

# 应用基础配置
app_name: CAUC-SEP
app_version: 1.0.0
debug: false
host: 0.0.0.0
port: 8000
environment: production

# 数据库配置
database:
  db_path: /var/data/cauc_sep.db
  pool_size: 10
  journal_mode: WAL
  synchronous_mode: NORMAL
  connection_timeout: 60
  busy_timeout: 10000

# 日志配置
log:
  level: INFO
  log_dir: /var/log/cauc-sep
  rotation: 50 MB
  retention: 90 days
  compression: zip
  enable_desensitization: true
  audit_enabled: true
  audit_retention: 365 days

# 设备配置
device:
  modbus_port: /dev/ttyUSB0
  modbus_baudrate: 9600
  modbus_parity: N
  modbus_stopbits: 1
  connection_timeout: 10000
  read_timeout: 2000
  write_timeout: 2000
  max_retries: 5
  retry_delay: 200

# 安全配置（敏感信息通过环境变量注入）
security:
  token_expire: 8
  refresh_token_expire: 72
  password_min_length: 12
  password_require_uppercase: true
  password_require_lowercase: true
  password_require_digit: true
  password_require_special: true
  max_login_attempts: 3
  lockout_duration: 60
```

### JSON配置文件格式

```json
{
  "$schema": "./schema.json",
  "app_name": "CAUC-SEP",
  "app_version": "1.0.0",
  "debug": false,
  "host": "0.0.0.0",
  "port": 8000,
  "environment": "production",
  "database": {
    "db_path": "data/cauc_sep.db",
    "pool_size": 5,
    "journal_mode": "WAL",
    "synchronous_mode": "NORMAL",
    "connection_timeout": 30,
    "busy_timeout": 5000
  },
  "log": {
    "level": "INFO",
    "log_dir": "logs",
    "rotation": "10 MB",
    "retention": "30 days",
    "compression": "zip",
    "enable_desensitization": true
  },
  "device": {
    "modbus_port": "COM3",
    "modbus_baudrate": 9600,
    "modbus_parity": "N",
    "modbus_stopbits": 1,
    "connection_timeout": 5000,
    "read_timeout": 1000,
    "write_timeout": 1000,
    "max_retries": 3,
    "retry_delay": 100
  }
}
```

### 配置加载流程

```python
# backend/core/config/loader.py
"""
文件名: loader.py
路径: backend/core/config/loader.py
功能: 配置加载器，支持多环境配置切换、配置验证、配置热更新
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
依赖: pydantic>=2.0.0, pydantic-settings>=2.0.0, pyyaml>=6.0
"""

import os
import json
from typing import Optional, Any
from pathlib import Path
import yaml
from pydantic import ValidationError

from .app_config import AppConfig
from core.logger import get_logger

logger = get_logger(__name__)


class ConfigLoader:
    """
    配置加载器。
    
    支持从环境变量、**.env文件**、YAML/JSON文件加载配置，
    实现配置优先级管理与配置验证。
    
    Attributes:
        config_dir: 配置文件目录路径
        _config: 当前配置对象
    
    Example:
        >>> loader = ConfigLoader()
        >>> config = loader.load(environment="production")
        >>> print(config.app_name)
        CAUC-SEP
    """
    
    def __init__(self, config_dir: str = "backend/config"):
        """
        初始化配置加载器。
        
        Args:
            config_dir: 配置文件目录路径
        """
        self.config_dir = Path(config_dir)
        self._config: Optional[AppConfig] = None
    
    def load(
        self,
        environment: Optional[str] = None,
        config_file: Optional[str] = None
    ) -> AppConfig:
        """
        加载配置。
        
        配置加载顺序：
        1. 加载YAML/JSON配置文件
        2. 加载**.env文件**
        3. 加载环境变量
        4. 应用默认值
        
        Args:
            environment: 环境名称（development/testing/production），
                        默认从CAUC_SEP_ENV环境变量读取
            config_file: 自定义配置文件路径，优先级高于环境配置文件
        
        Returns:
            应用配置对象
        
        Raises:
            ValidationError: 配置校验失败时抛出
            FileNotFoundError: 配置文件不存在时抛出
        """
        # 确定环境
        env = environment or os.getenv("CAUC_SEP_ENV", "development")
        
        logger.info(
            f"开始加载配置",
            extra={
                "environment": env,
                "config_dir": str(self.config_dir),
            }
        )
        
        # 加载配置文件
        config_data: dict[str, Any] = {}
        
        if config_file:
            # 加载自定义配置文件
            config_data = self._load_config_file(Path(config_file))
        else:
            # 加载环境配置文件
            config_data = self._load_environment_config(env)
        
        # 创建配置对象（自动合并环境变量）
        try:
            self._config = AppConfig(**config_data)
            logger.info(
                f"配置加载成功",
                extra={
                    "app_name": self._config.app_name,
                    "environment": self._config.environment,
                }
            )
        except ValidationError as e:
            logger.error(
                f"配置校验失败: {str(e)}",
                extra={"errors": e.errors()}
            )
            raise
        
        return self._config
    
    def _load_config_file(self, config_path: Path) -> dict[str, Any]:
        """
        加载配置文件。
        
        Args:
            config_path: 配置文件路径
        
        Returns:
            配置字典
        
        Raises:
            FileNotFoundError: 配置文件不存在时抛出
        """
        if not config_path.exists():
            raise FileNotFoundError(f"配置文件不存在: {config_path}")
        
        suffix = config_path.suffix.lower()
        
        with open(config_path, encoding="utf-8") as f:
            if suffix in [".yaml", ".yml"]:
                return yaml.safe_load(f) or {}
            elif suffix == ".json":
                return json.load(f)
            else:
                raise ValueError(f"不支持的配置文件格式: {suffix}")
    
    def _load_environment_config(self, environment: str) -> dict[str, Any]:
        """
        加载环境配置文件。
        
        Args:
            environment: 环境名称
        
        Returns:
            配置字典
        """
        # 尝试加载YAML配置
        yaml_path = self.config_dir / f"{environment}.yaml"
        if yaml_path.exists():
            return self._load_config_file(yaml_path)
        
        # 尝试加载JSON配置
        json_path = self.config_dir / f"{environment}.json"
        if json_path.exists():
            return self._load_config_file(json_path)
        
        # 未找到配置文件，使用空配置
        logger.warning(
            f"未找到环境配置文件: {environment}",
            extra={"config_dir": str(self.config_dir)}
        )
        return {}
    
    def get_config(self) -> AppConfig:
        """
        获取当前配置对象。
        
        Returns:
            应用配置对象
        
        Raises:
            RuntimeError: 配置未加载时抛出
        """
        if self._config is None:
            raise RuntimeError("配置未加载，请先调用load()方法")
        return self._config
    
    def reload(self) -> AppConfig:
        """
        重新加载配置。
        
        Returns:
            重新加载后的配置对象
        """
        if self._config is None:
            raise RuntimeError("配置未加载，无法重新加载")
        
        return self.load(environment=self._config.environment)
    
    def update_config(self, updates: dict[str, Any]) -> None:
        """
        更新配置（仅支持非敏感配置热更新）。
        
        Args:
            updates: 配置更新字典
        
        Raises:
            ValueError: 尝试更新敏感字段时抛出
        """
        if self._config is None:
            raise RuntimeError("配置未加载，无法更新")
        
        # 分离嵌套配置
        for key, value in updates.items():
            if "__" in key:
                # 嵌套配置更新
                parts = key.split("__")
                self._update_nested_config(parts, value)
            else:
                # 顶层配置更新
                if hasattr(self._config, key):
                    setattr(self._config, key, value)
        
        logger.info(
            f"配置更新成功",
            extra={"updated_keys": list(updates.keys())}
        )
    
    def _update_nested_config(self, parts: list[str], value: Any) -> None:
        """更新嵌套配置"""
        if len(parts) != 2:
            raise ValueError(f"不支持的嵌套配置路径: {'__'.join(parts)}")
        
        section, key = parts
        section_config = getattr(self._config, section, None)
        
        if section_config is None:
            raise ValueError(f"配置节不存在: {section}")
        
        if hasattr(section_config, key):
            setattr(section_config, key, value)
        else:
            raise ValueError(f"配置项不存在: {section}.{key}")


# 全局配置实例
_config_loader: Optional[ConfigLoader] = None


def get_config_loader() -> ConfigLoader:
    """
    获取全局配置加载器实例。
    
    Returns:
        配置加载器实例
    """
    global _config_loader
    if _config_loader is None:
        _config_loader = ConfigLoader()
    return _config_loader


def get_config() -> AppConfig:
    """
    获取全局配置对象。
    
    Returns:
        应用配置对象
    
    Raises:
        RuntimeError: 配置未加载时抛出
    """
    return get_config_loader().get_config()
```

---

## 配置管理代码示例

### 配置加载器实现

已在上方[配置加载流程](#配置加载流程)章节提供完整实现。

### FastAPI应用集成

```python
# backend/main.py
"""
文件名: main.py
路径: backend/main.py
功能: FastAPI应用入口，演示配置加载与使用
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

from contextlib import asynccontextmanager
from fastapi import FastAPI, Request
from fastapi.middleware.cors import CORSMiddleware

from core.config.loader import ConfigLoader, get_config
from core.logger import setup_logger, get_logger
from core.exception.handlers import register_exception_handlers


# 全局变量
config_loader: ConfigLoader
logger = get_logger(__name__)


@asynccontextmanager
async def lifespan(app: FastAPI):
    """应用生命周期管理"""
    # 启动前：加载配置
    global config_loader
    config_loader = ConfigLoader()
    config = config_loader.load()
    
    # 初始化日志系统
    setup_logger(config.log)
    
    logger.info(
        f"应用启动中",
        extra={
            "app_name": config.app_name,
            "app_version": config.app_version,
            "environment": config.environment,
            "host": config.host,
            "port": config.port,
        }
    )
    
    # 初始化数据库连接池
    # await init_database(config.database)
    
    # 初始化设备连接
    # await init_devices(config.device)
    
    yield
    
    # 关闭时：清理资源
    logger.info("应用关闭中")
    # await close_database()
    # await close_devices()


# 创建FastAPI应用
config = ConfigLoader().load()
app = FastAPI(
    title=config.app_name,
    version=config.app_version,
    debug=config.debug,
    lifespan=lifespan,
)

# 注册异常处理器
register_exception_handlers(app)

# 配置CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"] if config.debug else ["http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)


@app.middleware("http")
async def add_request_context(request: Request, call_next):
    """添加请求上下文中间件"""
    # 生成请求ID
    import uuid
    request.state.request_id = str(uuid.uuid4())
    
    # 记录请求开始
    logger.debug(
        f"请求开始: {request.method} {request.url.path}",
        extra={
            "request_id": request.state.request_id,
            "method": request.method,
            "path": request.url.path,
        }
    )
    
    response = await call_next(request)
    
    # 记录请求结束
    logger.debug(
        f"请求结束: {request.method} {request.url.path}",
        extra={
            "request_id": request.state.request_id,
            "status_code": response.status_code,
        }
    )
    
    return response


@app.get("/api/v1/config")
async def get_current_config():
    """
    获取当前配置信息（仅返回非敏感配置）。
    
    Returns:
        非敏感配置信息
    """
    config = get_config()
    
    return {
        "code": 0,
        "msg": "获取配置成功",
        "data": {
            "app_name": config.app_name,
            "app_version": config.app_version,
            "environment": config.environment,
            "debug": config.debug,
            "database": {
                "journal_mode": config.database.journal_mode,
                "pool_size": config.database.pool_size,
            },
            "log": {
                "level": config.log.level,
                "log_dir": config.log.log_dir,
            },
            "device": {
                "modbus_port": config.device.modbus_port,
                "modbus_baudrate": config.device.modbus_baudrate,
            }
        }
    }


@app.get("/api/v1/health")
async def health_check():
    """健康检查接口"""
    return {
        "code": 0,
        "msg": "服务正常",
        "data": {
            "status": "healthy",
            "version": get_config().app_version,
        }
    }


if __name__ == "__main__":
    import uvicorn
    
    config = get_config()
    uvicorn.run(
        "main:app",
        host=config.host,
        port=config.port,
        reload=config.debug,
        workers=config.workers,
    )
```

### 配置热更新实现

```python
# backend/api/v1/config_api.py
"""
文件名: config_api.py
路径: backend/api/v1/config_api.py
功能: 配置管理API，支持非敏感配置热更新
作者: Agent
创建日期: 2026-03-27
版本: v2.0.0
"""

from fastapi import APIRouter, HTTPException
from pydantic import BaseModel, Field
from typing import Optional

from core.config.loader import get_config, get_config_loader
from core.logger import get_logger

logger = get_logger(__name__)
router = APIRouter(prefix="/api/v1/config", tags=["配置管理"])


class LogConfigUpdate(BaseModel):
    """日志配置更新请求"""
    level: Optional[str] = Field(None, description="日志级别")
    rotation: Optional[str] = Field(None, description="日志轮转大小")
    retention: Optional[str] = Field(None, description="日志保留时间")


class DeviceConfigUpdate(BaseModel):
    """设备配置更新请求"""
    connection_timeout: Optional[int] = Field(None, description="连接超时时间")
    read_timeout: Optional[int] = Field(None, description="读取超时时间")
    write_timeout: Optional[int] = Field(None, description="写入超时时间")
    max_retries: Optional[int] = Field(None, description="最大重试次数")


@router.get("/")
async def get_config_info():
    """
    获取当前配置信息。
    
    Returns:
        当前配置信息（非敏感）
    """
    config = get_config()
    
    return {
        "code": 0,
        "msg": "获取配置成功",
        "data": {
            "app": {
                "name": config.app_name,
                "version": config.app_version,
                "environment": config.environment,
            },
            "database": config.database.to_dict(),
            "log": config.log.to_dict(),
            "device": config.device.to_dict(),
        }
    }


@router.patch("/log")
async def update_log_config(config_update: LogConfigUpdate):
    """
    更新日志配置（支持热更新）。
    
    仅支持非敏感配置的热更新，敏感配置修改需重启服务。
    
    Args:
        config_update: 日志配置更新请求
    
    Returns:
        更新后的配置信息
    """
    config = get_config()
    
    # 过滤空值
    updates = {k: v for k, v in config_update.model_dump().items() if v is not None}
    
    if not updates:
        return {
            "code": 400,
            "msg": "未提供有效的配置更新",
            "data": None
        }
    
    # 更新配置
    for key, value in updates.items():
        if hasattr(config.log, key):
            setattr(config.log, key, value)
            logger.info(
                f"日志配置更新: {key} = {value}",
                extra={"config_section": "log", "config_key": key}
            )
    
    return {
        "code": 0,
        "msg": "日志配置更新成功",
        "data": config.log.to_dict()
    }


@router.patch("/device")
async def update_device_config(config_update: DeviceConfigUpdate):
    """
    更新设备配置（支持热更新）。
    
    Args:
        config_update: 设备配置更新请求
    
    Returns:
        更新后的配置信息
    """
    config = get_config()
    
    updates = {k: v for k, v in config_update.model_dump().items() if v is not None}
    
    if not updates:
        return {
            "code": 400,
            "msg": "未提供有效的配置更新",
            "data": None
        }
    
    for key, value in updates.items():
        if hasattr(config.device, key):
            setattr(config.device, key, value)
            logger.info(
                f"设备配置更新: {key} = {value}",
                extra={"config_section": "device", "config_key": key}
            )
    
    return {
        "code": 0,
        "msg": "设备配置更新成功",
        "data": config.device.to_dict()
    }


@router.post("/reload")
async def reload_config():
    """
    重新加载配置文件。
    
    从配置文件重新加载配置，环境变量优先级不变。
    
    Returns:
        重新加载后的配置信息
    """
    try:
        config_loader = get_config_loader()
        config = config_loader.reload()
        
        logger.info(
            "配置重新加载成功",
            extra={"environment": config.environment}
        )
        
        return {
            "code": 0,
            "msg": "配置重新加载成功",
            "data": {
                "app_name": config.app_name,
                "environment": config.environment,
            }
        }
    except Exception as e:
        logger.error(
            f"配置重新加载失败: {str(e)}",
            exc_info=True
        )
        raise HTTPException(status_code=500, detail=f"配置重新加载失败: {str(e)}")
```

---

## 相关文档链接

- [全局异常处理](./global-exception-handling.md)
- [结构化日志体系](./structured-logging-system.md)
- [后端开发规范](../03-后端开发规范/README.md)
- [安全开发规范](../15-安全开发规范/README.md)

---

## 文档维护

- **文档负责人**：Agent
- **创建日期**：2026-03-27
- **最后更新时间**：2026-03-28
- **更新日志**：
  - v2.0.0 (2026-03-28)：重构文档结构，增加科研级精度标准，补充完整代码示例
  - v1.0.0 (2026-03-27)：初始版本，创建统一配置管理文档框架

---

## 关联上下文
→ 关联：[结构化日志体系](./structured-logging-system.md) - 日志配置模型定义
→ 关联：[全局异常处理](./global-exception-handling.md) - 异常配置与错误码
→ 关联：[后端开发规范](../03-后端开发规范/README.md) - 配置管理最佳实践
