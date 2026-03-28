<!--

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#无人值守 #自动监控 #异常告警 #监控系统 #远程监控
- 关联模块：无人值守实验、断点恢复、安全防护体系
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---
文档版本: v2.1.0
更新时间: 2026-03-28
检索标签: 异常分级, 预警处理, 报警处理, 致命处理, 异常处理器, 自动重试, 降额运行, 紧急停机
关联模块: backend.handlers.exception, backend.services.monitoring, backend.core.auto_save
适用范围: CAUC-SEP平台异常自动分级处理机制开发与维护
---
-->

# 自动监控与异常处理

**版本**: v2.1.0  
**更新日期**: 2026-03-28  
**所属模块**: [长时程无人值守实验](./README.md)  
**核心模块**: `backend.handlers.exception`, `backend.services.monitoring`  
**技术栈**: Python 3.11+, Pydantic 2.5+, asyncio

---

## 目录

- [异常等级定义](#异常等级定义)
  - [三级异常分类体系](#三级异常分类体系)
  - [异常信息模型](#异常信息模型)
- [预警级告警处理](#预警级告警处理)
  - [预警级异常定义](#预警级异常定义)
  - [预警级处理流程](#预警级处理流程)
- [报警级降额处理](#报警级降额处理)
  - [报警级异常定义](#报警级异常定义)
  - [报警级处理流程](#报警级处理流程)
- [致命级停机处理](#致命级停机处理)
  - [致命级异常定义](#致命级异常定义)
  - [致命级处理流程](#致命级处理流程)
- [统一异常处理器](#统一异常处理器)
- [相关文档](#相关文档)
- [关联上下文](#关联上下文)

---

## 异常等级定义

### 1. 三级异常分类体系

**CAUC-SEP平台** 采用三级异常分类体系，根据异常严重程度自动选择处理策略：

```python
from enum import IntEnum
from typing import Literal


class ExceptionLevel(IntEnum):
    """
    异常等级枚举（三级分类体系）
    
    等级划分依据：
    - **预警级**：不影响实验继续运行，仅需要告警通知
    - **报警级**：影响实验质量，需要降额运行或暂停
    - **致命级**：威胁设备安全，必须立即停机
    """
    
    # === 预警级：告警通知 ===
    INFO = 0        # 信息级：正常状态变化，无需处理
    WARNING = 1     # 警告级：轻微异常，可自动恢复
    
    # === 报警级：降额处理 ===
    ERROR = 2       # 错误级：需要干预，降额运行或暂停
    
    # === 致命级：安全停机 ===
    CRITICAL = 3    # 严重级：需要立即处理，安全停机
    FATAL = 4       # 致命级：威胁设备安全，紧急停机


class ExceptionCategory(str, Enum):
    """
    异常类别枚举
    
    分类依据：异常来源和影响范围
    """
    
    # === 设备异常 ===
    DEVICE_COMMUNICATION = "device_communication"      # 设备通信异常
    DEVICE_TIMEOUT = "device_timeout"                  # 设备超时
    DEVICE_ALARM = "device_alarm"                      # 设备报警
    DEVICE_DISCONNECT = "device_disconnect"            # 设备断连
    DEVICE_OVERLOAD = "device_overload"                # 设备过载
    
    # === 数据异常 ===
    DATA_OVERFLOW = "data_overflow"                    # 数据溢出
    DATA_ANOMALY = "data_anomaly"                      # 数据异常
    DATA_CORRUPTION = "data_corruption"                # 数据损坏
    DATA_LOSS = "data_loss"                            # 数据丢失
    
    # === 系统异常 ===
    SYSTEM_RESOURCE = "system_resource"                # 系统资源不足
    SYSTEM_ERROR = "system_error"                      # 系统错误
    SYSTEM_CRASH = "system_crash"                      # 系统崩溃
    
    # === 环境异常 ===
    ENVIRONMENT_TEMPERATURE = "environment_temperature"  # 环境温度异常
    ENVIRONMENT_POWER = "environment_power"              # 电源异常
    ENVIRONMENT_HUMIDITY = "environment_humidity"        # 环境湿度异常
    
    # === 安全异常 ===
    SAFETY_LIMIT = "safety_limit"                      # **安全限位** 触发
    SAFETY_INTERLOCK = "safety_interlock"              # **安全联锁** 触发
    SAFETY_EMERGENCY = "safety_emergency"              # 紧急情况
```

### 2. 异常信息模型

```python
from pydantic import BaseModel, Field
from datetime import datetime
from typing import Optional, Dict, Any, List


class ExperimentException(BaseModel):
    """
    实验异常信息模型
    
    记录完整的异常上下文信息，支持异常追溯和分析。
    """
    
    # === 基本信息 ===
    exception_id: str = Field(..., description="异常唯一标识，格式: EXC_YYYYMMDD_NNN")
    experiment_id: str = Field(..., description="所属实验ID")
    
    # === 异常分类 ===
    level: ExceptionLevel = Field(..., description="异常等级")
    category: ExceptionCategory = Field(..., description="异常类别")
    
    # === 异常信息 ===
    message: str = Field(..., description="异常消息，简明扼要")
    detail: Optional[str] = Field(None, description="详细信息，包含技术细节")
    stack_trace: Optional[str] = Field(None, description="堆栈跟踪，用于调试")
    
    # === 上下文信息 ===
    context: Dict[str, Any] = Field(default_factory=dict, description="异常上下文数据")
    device_id: Optional[str] = Field(None, description="相关设备ID")
    step_id: Optional[int] = Field(None, description="相关步骤ID")
    step_name: Optional[str] = Field(None, description="相关步骤名称")
    
    # === 时间信息 ===
    timestamp: datetime = Field(default_factory=datetime.now, description="发生时间")
    resolved: bool = Field(default=False, description="是否已解决")
    resolve_time: Optional[datetime] = Field(None, description="解决时间")
    resolve_method: Optional[str] = Field(None, description="解决方法")
    
    # === 处理信息 ===
    retry_count: int = Field(default=0, description="重试次数")
    auto_handled: bool = Field(default=False, description="是否自动处理")
    handling_duration: Optional[float] = Field(None, description="处理耗时 (s)")
    
    # === 影响评估 ===
    data_affected: bool = Field(default=False, description="是否影响数据")
    experiment_paused: bool = Field(default=False, description="是否导致实验暂停")
    device_damaged: bool = Field(default=False, description="是否导致设备损坏")
    
    class Config:
        json_schema_extra = {
            "example": {
                "exception_id": "EXC_20260328_001",
                "experiment_id": "EXP_20260328_001",
                "level": 2,
                "category": "device_communication",
                "message": "电磁铁通信超时",
                "detail": "Modbus通信超时，设备ID: EM_001，超时时间: 5000ms",
                "device_id": "EM_001",
                "step_id": 5,
                "step_name": "磁场扫描",
                "context": {
                    "timeout": 5000,
                    "retry_count": 3,
                    "last_command": "READ_HOLDING_REGISTERS"
                }
            }
        }
```

---

## 预警级告警处理

### 1. 预警级异常定义

```python
class WarningLevelException(BaseModel):
    """
    预警级异常配置
    
    适用场景：
    - 设备通信短暂中断（可自动重连）
    - 数据轻微异常（可自动修正）
    - 系统资源使用率升高（可自动清理）
    """
    
    # === 异常等级 ===
    level: Literal[ExceptionLevel.INFO, ExceptionLevel.WARNING] = Field(
        default=ExceptionLevel.WARNING,
        description="预警级异常等级"
    )
    
    # === 处理策略 ===
    auto_handle: bool = Field(default=True, description="是否自动处理")
    max_retries: int = Field(default=3, ge=0, le=10, description="最大重试次数")
    retry_interval: float = Field(default=5.0, ge=1.0, le=60.0, description="重试间隔 (s)")
    retry_backoff: float = Field(default=2.0, ge=1.0, le=5.0, description="重试退避系数")
    
    # === 告警配置 ===
    alert_methods: List[str] = Field(
        default=["popup", "log"],
        description="告警方式：popup(弹窗)、log(日志)、email(邮件)"
    )
    alert_recipients: List[str] = Field(default_factory=list, description="告警接收者")
    alert_cooldown: int = Field(default=300, description="告警冷却时间 (s)")
    
    # === 处理动作 ===
    actions: List[str] = Field(
        default=["log", "retry", "notify"],
        description="处理动作列表"
    )
    
    # === 实验影响 ===
    pause_experiment: bool = Field(default=False, description="是否暂停实验")
    reduce_speed: bool = Field(default=False, description="是否降低实验速度")
    speed_reduction_factor: float = Field(default=0.8, description="速度降低系数")


# 预警级默认配置
WARNING_LEVEL_CONFIG = WarningLevelException(
    level=ExceptionLevel.WARNING,
    auto_handle=True,
    max_retries=3,
    retry_interval=5.0,
    retry_backoff=2.0,
    alert_methods=["popup", "log"],
    actions=["log", "retry", "notify"],
    pause_experiment=False
)
```

### 2. 预警级处理流程

**预警级处理策略**：
1. 记录异常日志
2. 尝试 **自动重试**（指数退避）
3. 发送告警通知
4. 不影响实验继续运行

详细实现代码见 [auto-monitoring.md](./auto-monitoring.md#预警级处理流程)。

---

## 报警级降额处理

### 1. 报警级异常定义

```python
class ErrorLevelException(BaseModel):
    """
    报警级异常配置
    
    适用场景：
    - 设备通信持续失败（需要降额运行）
    - 数据质量严重下降（需要暂停采集）
    - 系统资源严重不足（需要降低性能）
    """
    
    # === 异常等级 ===
    level: Literal[ExceptionLevel.ERROR] = Field(
        default=ExceptionLevel.ERROR,
        description="报警级异常等级"
    )
    
    # === 处理策略 ===
    auto_handle: bool = Field(default=True, description="是否自动处理")
    max_retries: int = Field(default=3, ge=0, le=10, description="最大重试次数")
    retry_interval: float = Field(default=10.0, ge=1.0, le=120.0, description="重试间隔 (s)")
    retry_backoff: float = Field(default=2.0, ge=1.0, le=5.0, description="重试退避系数")
    
    # === 降额策略 ===
    enable_derating: bool = Field(default=True, description="是否启用降额运行")
    derating_modes: List[str] = Field(
        default=["reduce_speed", "reduce_precision", "reduce_frequency"],
        description="降额模式列表"
    )
    speed_reduction_factor: float = Field(default=0.5, description="速度降低系数")
    precision_reduction_factor: float = Field(default=0.8, description="精度降低系数")
    frequency_reduction_factor: float = Field(default=0.5, description="频率降低系数")
    
    # === 暂停策略 ===
    pause_experiment: bool = Field(default=True, description="是否暂停实验")
    pause_duration: Optional[int] = Field(default=300, description="暂停时长 (s)，None表示无限期暂停")
    auto_resume: bool = Field(default=True, description="是否自动恢复")
    
    # === 告警配置 ===
    alert_methods: List[str] = Field(
        default=["popup", "email", "sms"],
        description="告警方式"
    )
    alert_recipients: List[str] = Field(default_factory=list, description="告警接收者")
    
    # === 处理动作 ===
    actions: List[str] = Field(
        default=["log", "retry", "derating", "pause", "notify", "save"],
        description="处理动作列表"
    )


# 报警级默认配置
ERROR_LEVEL_CONFIG = ErrorLevelException(
    level=ExceptionLevel.ERROR,
    auto_handle=True,
    max_retries=3,
    retry_interval=10.0,
    retry_backoff=2.0,
    enable_derating=True,
    pause_experiment=True,
    pause_duration=300,
    auto_resume=True,
    alert_methods=["popup", "email", "sms"],
    actions=["log", "retry", "derating", "pause", "notify", "save"]
)
```

### 2. 报警级处理流程

**报警级处理策略**：
1. 记录异常日志
2. 尝试 **自动重试**（指数退避）
3. 启用 **降额运行** 模式
4. 暂停实验（可配置自动恢复）
5. 发送告警通知
6. **自动保存** 数据

---

## 致命级停机处理

### 1. 致命级异常定义

```python
class FatalLevelException(BaseModel):
    """
    致命级异常配置
    
    适用场景：
    - 设备严重故障（威胁设备安全）
    - **安全限位** 触发（机械撞机风险）
    - 电源异常（设备断电风险）
    - 系统崩溃（无法继续运行）
    """
    
    # === 异常等级 ===
    level: Literal[ExceptionLevel.CRITICAL, ExceptionLevel.FATAL] = Field(
        default=ExceptionLevel.FATAL,
        description="致命级异常等级"
    )
    
    # === 处理策略 ===
    auto_handle: bool = Field(default=False, description="是否自动处理（致命级通常需要人工干预）")
    
    # === 停机策略 ===
    emergency_stop: bool = Field(default=True, description="是否触发 **紧急停机**")
    stop_all_devices: bool = Field(default=True, description="是否停止所有设备")
    power_off_devices: bool = Field(default=False, description="是否断电设备（慎用）")
    
    # === 保存策略 ===
    save_data: bool = Field(default=True, description="是否保存数据")
    save_device_state: bool = Field(default=True, description="是否保存设备状态")
    create_snapshot: bool = Field(default=True, description="是否创建快照")
    
    # === 告警配置 ===
    alert_methods: List[str] = Field(
        default=["popup", "email", "sms", "phone"],
        description="告警方式（致命级使用电话告警）"
    )
    alert_recipients: List[str] = Field(default_factory=list, description="告警接收者")
    alert_escalation: bool = Field(default=True, description="是否升级告警（逐级通知）")
    
    # === 处理动作 ===
    actions: List[str] = Field(
        default=["log", "emergency_stop", "save", "notify", "lock"],
        description="处理动作列表"
    )
    
    # === 锁定策略 ===
    lock_experiment: bool = Field(default=True, description="是否锁定实验（防止误操作）")
    require_manual_unlock: bool = Field(default=True, description="是否需要人工解锁")


# 致命级默认配置
FATAL_LEVEL_CONFIG = FatalLevelException(
    level=ExceptionLevel.FATAL,
    auto_handle=False,
    emergency_stop=True,
    stop_all_devices=True,
    save_data=True,
    save_device_state=True,
    create_snapshot=True,
    alert_methods=["popup", "email", "sms", "phone"],
    alert_escalation=True,
    lock_experiment=True,
    require_manual_unlock=True
)
```

### 2. 致命级处理流程

**致命级处理策略**：
1. 立即记录异常日志（最高优先级）
2. 触发 **紧急停机**（跳过所有队列）
3. 停止所有设备
4. 保存实验数据和设备状态
5. 创建快照
6. 发送最高级别告警（电话+短信+邮件）
7. 锁定实验（防止误操作）

**安全约束**：
- **急停** 指令最高优先级，跳过所有通信队列
- 保存操作不阻塞急停执行
- 锁定实验防止误操作

---

## 统一异常处理器

```python
from typing import Dict, Type


class UnifiedExceptionHandler:
    """
    统一异常处理器
    
    根据异常等级自动选择对应的处理器，实现分级处理。
    """
    
    def __init__(
        self,
        warning_config: WarningLevelException = None,
        error_config: ErrorLevelException = None,
        fatal_config: FatalLevelException = None
    ):
        """
        初始化统一异常处理器
        
        Args:
            warning_config: 预警级配置
            error_config: 报警级配置
            fatal_config: 致命级配置
        """
        self._handlers: Dict[ExceptionLevel, Type] = {
            ExceptionLevel.INFO: WarningLevelHandler(warning_config),
            ExceptionLevel.WARNING: WarningLevelHandler(warning_config),
            ExceptionLevel.ERROR: ErrorLevelHandler(error_config),
            ExceptionLevel.CRITICAL: FatalLevelHandler(fatal_config),
            ExceptionLevel.FATAL: FatalLevelHandler(fatal_config),
        }
        
        self._monitor = ExceptionMonitor()
    
    async def handle(self, exception: ExperimentException) -> bool:
        """
        处理异常
        
        Args:
            exception: 异常对象
        
        Returns:
            bool: 是否成功处理
        """
        # 记录异常
        self._monitor.record(exception)
        
        # 获取对应等级的处理器
        handler = self._handlers.get(exception.level)
        
        if handler is None:
            logger.error(f"未找到异常等级 {exception.level} 的处理器")
            return False
        
        # 执行处理
        return await handler.handle(exception)
    
    def get_statistics(self, experiment_id: str = None) -> dict:
        """
        获取异常统计
        
        Args:
            experiment_id: 实验ID（可选）
        
        Returns:
            dict: 统计信息
        """
        return self._monitor.get_statistics(experiment_id)
```

---

## 相关文档

- [返回模块概述](./README.md)
- [远程监控与控制](./remote-control.md)
- [数据缓存机制](./data-cache.md)
- [断点恢复机制](./snapshot-recovery.md)
- [异常处理机制](file:///d:/cauc-sep/docs/technical-docs/13-security-protection/exception-handling/)

---

## 关联上下文

### 上游依赖
- **设备控制层**：提供设备状态与异常信息，详见 [设备控制API](file:///d:/cauc-sep/docs/technical-docs/07-API参考/设备控制API.md)
- **数据采集层**：提供数据异常检测能力，详见 [数据采集流程](file:///d:/cauc-sep/docs/technical-docs/04-核心模块/数据采集流程.md)
- **安全保护层**：提供 **急停** 与安全机制，详见 [安全保护机制](file:///d:/cauc-sep/docs/technical-docs/13-security-protection/README.md)

### 下游应用
- **远程监控模块**：消费异常告警进行通知，详见 [远程监控与控制](./remote-control.md)
- **断点恢复模块**：异常时保存实验状态，详见 [断点恢复机制](./snapshot-recovery.md)
- **数据缓存模块**：异常时保存实验数据，详见 [数据缓存机制](./data-cache.md)

### 相关技能
- `cauc-sep-safety-guard`：安全防护与异常处理技能
- `cauc-sep-ci-cd`：CI/CD自动化测试技能

---

## 版本信息

| 项目 | 版本 |
|------|------|
| 文档版本 | v2.1.0 |
| 最后更新 | 2026-03-28 |
| 维护团队 | CAUC-SEP 开发团队 |
