# 温度控制模块

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#温度控制 #PID控制 #程序控温 #断点续跑 #自适应PID #分级保护 #同步采集 #TemperatureController
- 关联模块：数据分析引擎、硬件抽象层、皮安表采集
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [概述](#概述)
- [技术规范与精度指标](#技术规范与精度指标)
- [核心类设计](#核心类设计)
- [PID闭环控制](#pid闭环控制)
- [多段程序控温与断点续跑](#多段程序控温与断点续跑)
- [自适应PID算法](#自适应pid算法)
- [分级温度保护](#分级温度保护)
- [温度-物理量同步采集](#温度-物理量同步采集)
- [多路传感器支持](#多路传感器支持)
- [温度历史记录](#温度历史记录)
- [完整控制流程示例](#完整控制流程示例)
- [最佳实践与常见问题](#最佳实践与常见问题)

---

## 概述

**温度控制器模块**实现 **PID 闭环控制**和**程序控温**，支持**多路传感器**、**分级温度保护**和**温度曲线记录**。该模块位于 `backend/core/temperature_controller.py` 和 `backend/core/hardware/temperature_device.py`，适用于液氮釜等低温实验环境，满足**科研级精度要求**。

### 功能特性

| 功能模块 | 描述 |
|----------|------|
| **PID控制** | 参数配置、自动调谐、双向控制（加热/冷却）、抗积分饱和、微分先行 |
| **程序控温** | 多段温度程序编排、断点续跑、循环执行、条件跳转 |
| **自适应PID** | 参数自整定、模糊PID、增量式PID、前馈补偿 |
| **分级保护** | 预警温度、报警温度、紧急停机温度、温度变化率保护 |
| **同步采集** | 温度-电阻同步、温度-磁场同步、时间戳对齐 |
| **多路传感器** | 4通道传感器支持、主传感器选择、故障检测 |
| **历史记录** | 温度历史数据管理、曲线对比分析、稳定性评估 |

### 模块架构

```
backend/
├── core/
│   ├── temperature_controller.py      # 温度控制器核心实现
│   └── hardware/
│       └── temperature_device.py      # 温控器设备抽象基类
├── services/
│   ├── temperature_advanced_service.py # 高级服务（断点续跑、自适应PID）
│   ├── device_coordinator_service.py   # 多设备协同（同步采集）
│   └── data_acquisition_service.py     # 数据采集服务
├── devices/
│   └── temperature.py                  # 温控器设备导出
├── schemas/
│   └── temperature.py                  # 数据模型定义
└── api/
    └── temperature.py                  # API路由
```

---

## 技术规范与精度指标

### 温度范围与精度

| 参数 | 规格 | 说明 |
|------|------|------|
| 温度范围 | 77K - 1273K | 液氮温度至高温 |
| 控温精度 | ±0.1K | 稳态控制精度 |
| 升温速率 | 0.1 - 10 K/min | 可编程控制 |
| 降温速率 | 0.1 - 10 K/min | 液氮冷却 |
| 温度稳定性 | ±0.05K/10min | 长期稳定性 |
| 温度均匀性 | ±0.2K | 样品区域 |

### PID参数范围

| 参数 | 范围 | 默认值 | 说明 |
|------|------|--------|------|
| Kp（比例系数） | 0.1 - 100.0 | 1.0 | 响应速度控制 |
| Ki（积分系数） | 0.001 - 10.0 | 0.1 | 稳态误差消除 |
| Kd（微分系数） | 0.001 - 10.0 | 0.01 | 超调抑制 |
| 输出范围 | -100% - 100% | - | 负值表示冷却 |

### 保护阈值配置

| 保护级别 | 高温阈值(K) | 低温阈值(K) | 变化率(K/min) | 动作 |
|----------|-------------|-------------|---------------|------|
| 预警(WARNING) | 400 | 80 | 15 | 通知告警 |
| 报警(ALARM) | 420 | 75 | 20 | 自动停机 |
| 紧急(EMERGENCY) | 450 | 70 | - | 紧急停机 |

### 传感器规格

| 参数 | 规格 |
|------|------|
| 传感器通道 | 4通道 |
| 传感器类型 | PT100/PT1000/硅二极管 |
| 测量精度 | ±0.05K |
| 采样周期 | 100ms - 1000ms |

---

## 核心类设计

### TemperatureControllerMode - 控制模式枚举

```python
class TemperatureControllerMode(Enum):
    """温控模式枚举。"""

    MANUAL = "manual"       # 手动控温模式
    PROGRAM = "program"     # 程序控温模式
    PID = "pid"             # PID闭环控制模式
    AUTO_TUNING = "auto_tuning"  # 自整定模式
```

### TemperatureProtectionLevel - 保护级别枚举

```python
class TemperatureProtectionLevel(str, Enum):
    """
    温度保护级别枚举。

    Attributes:
        NORMAL: 正常状态
        WARNING: 预警（温度接近限值）
        ALARM: 报警（温度超限，需干预）
        EMERGENCY: 紧急停机（严重超限）
    """

    NORMAL = "normal"
    WARNING = "warning"
    ALARM = "alarm"
    EMERGENCY = "emergency"
```

### ProgramSegmentType - 程序段类型枚举

```python
class ProgramSegmentType(str, Enum):
    """
    程序段类型枚举。

    Attributes:
        RAMP: 升降温段
        HOLD: 恒温段
        STEP: 阶梯变化
        CONDITIONAL: 条件跳转段
        LOOP: 循环段
    """

    RAMP = "ramp"
    HOLD = "hold"
    STEP = "step"
    CONDITIONAL = "conditional"
    LOOP = "loop"
```

### PIDParameters - PID参数数据类

```python
@dataclass
class PIDParameters:
    """
    PID参数数据类。

    Attributes:
        kp: 比例系数（0.1-100）
        ki: 积分系数（0.001-10）
        kd: 微分系数（0.001-10）
        setpoint: 目标温度（K）
        output_min: 最小输出（%），支持负值用于冷却
        output_max: 最大输出（%）
        integral_limit: 积分限幅（防止积分饱和）
    """

    kp: float = 1.0
    ki: float = 0.1
    kd: float = 0.01
    setpoint: float = 300.0
    output_min: float = -100.0
    output_max: float = 100.0
    integral_limit: float = 0.0  # 0表示自动计算
```

### TemperatureProtectionConfig - 分级保护配置

```python
@dataclass
class TemperatureProtectionConfig:
    """
    分级温度保护配置数据类。

    Attributes:
        high_temp_warning: 高温预警阈值（K）
        high_temp_alarm: 高温报警阈值（K）
        high_temp_emergency: 高温紧急停机阈值（K）
        low_temp_warning: 低温预警阈值（K）
        low_temp_alarm: 低温报警阈值（K）
        low_temp_emergency: 低温紧急停机阈值（K）
        max_rate_warning: 最大温度变化率预警（K/min）
        max_rate_alarm: 最大温度变化率报警（K/min）
    """

    high_temp_warning: float = 400.0
    high_temp_alarm: float = 420.0
    high_temp_emergency: float = 450.0
    low_temp_warning: float = 80.0
    low_temp_alarm: float = 75.0
    low_temp_emergency: float = 70.0
    max_rate_warning: float = 15.0
    max_rate_alarm: float = 20.0
    enable_warning: bool = True
    enable_alarm: bool = True
    enable_emergency: bool = True
    auto_shutdown_on_alarm: bool = True
```

### ProgramSegment - 程序段数据类

```python
@dataclass
class ProgramSegment:
    """
    温度程序段数据类（支持断点续跑）。

    Attributes:
        segment_id: 程序段ID
        segment_type: 段类型（RAMP/HOLD/STEP/CONDITIONAL/LOOP）
        target_temperature: 目标温度（K）
        ramp_rate: 升降温速率（K/min）
        hold_time: 恒温时间（秒）
        tolerance: 温度跟随容差（K）
        timeout: 段执行超时时间（秒）
        loop_count: 循环次数（仅LOOP类型）
        loop_start_id: 循环起始段ID（仅LOOP类型）
        condition_type: 条件类型（仅CONDITIONAL类型）
        condition_value: 条件值
        jump_to_segment_id: 条件满足时跳转到的段ID
    """

    segment_id: int = 0
    segment_type: ProgramSegmentType = ProgramSegmentType.RAMP
    target_temperature: float = 300.0
    ramp_rate: float = 1.0  # K/min
    hold_time: float = 0.0  # 秒
    tolerance: float = 0.5  # K
    timeout: float = 0.0    # 秒，0表示无限制

    # 循环执行参数
    loop_count: int = 1
    loop_start_id: int = 0

    # 条件跳转参数
    condition_type: str = ""  # "temperature_reached", "time_elapsed", "user_confirm"
    condition_value: float = 0.0
    jump_to_segment_id: int = -1  # -1表示继续下一段
```

### ProgramCheckpoint - 断点数据类

```python
@dataclass
class ProgramCheckpoint:
    """
    程序断点数据类。

    用于断点续跑功能，保存程序执行状态。

    Attributes:
        checkpoint_id: 断点ID
        timestamp: 断点时间戳
        current_segment_id: 当前执行的段ID
        segment_elapsed_time: 当前段已执行时间（秒）
        current_temperature: 断点时的温度（K）
        current_setpoint: 断点时的设定点（K）
        current_output: 断点时的输出功率（%）
        loop_counters: 循环计数器映射
        program_name: 程序名称
        total_segments: 总段数
    """

    checkpoint_id: str = ""
    timestamp: float = 0.0
    current_segment_id: int = 0
    segment_elapsed_time: float = 0.0
    current_temperature: float = 300.0
    current_setpoint: float = 300.0
    current_output: float = 0.0
    loop_counters: dict[int, int] = field(default_factory=dict)
    program_name: str = ""
    total_segments: int = 0
```

### TemperatureController 类

```python
class TemperatureController(AbstractDevice):
    """
    温度控制器实现类。

    实现PID闭环控制、程序控温、温度保护和温度曲线记录功能。

    Attributes:
        device_id: 设备唯一标识符
        config: 设备配置字典
        pid_params: PID控制参数
        protection_config: 温度保护配置
        current_temperature: 当前温度（K）
        current_output: 当前输出功率（%）
        mode: 控制模式
        program: 温度程序段列表
        temperature_history: 温度历史记录
    """

    # 温度范围常量
    MIN_TEMPERATURE = 77.0   # K (液氮温度)
    MAX_TEMPERATURE = 400.0  # K
    TEMPERATURE_TOLERANCE = 0.1  # K

    # PID控制周期（秒）
    PID_CONTROL_INTERVAL = 1.0

    # 温度历史记录最大长度
    MAX_HISTORY_LENGTH = 10000
```

---

## PID闭环控制

### PID控制原理

控制器输出计算公式：

```
output = Kp * e(t) + Ki * ∫e(t)dt + Kd * de(t)/dt
```

其中：
- `e(t) = setpoint - current_temperature`（误差）
- 支持双向输出：正值加热，负值冷却（液氮）

### 抗积分饱和机制

积分饱和是PID控制中常见问题，当系统存在较大误差时，积分项会持续累积，导致超调和响应迟缓。本系统采用以下抗积分饱和策略：

```python
def _calculate_pid_output(self, current_temp: float, dt: float) -> float:
    """
    计算PID输出（含抗积分饱和）。

    Args:
        current_temp: 当前温度（K）
        dt: 时间间隔（秒）

    Returns:
        float: 输出功率（%）
    """
    error = self._pid_params.setpoint - current_temp

    # 比例项
    p_term = self._pid_params.kp * error

    # 积分项（带抗饱和限幅）
    self._pid_integral += error * dt

    # 计算积分限幅（防止积分饱和）
    if self._pid_params.integral_limit > 0:
        integral_limit = self._pid_params.integral_limit
    else:
        # 自动计算积分限幅
        integral_limit = (self._pid_params.output_max - self._pid_params.output_min) / (2 * self._pid_params.ki)

    # 积分限幅
    self._pid_integral = max(-integral_limit, min(integral_limit, self._pid_integral))

    i_term = self._pid_params.ki * self._pid_integral

    # 微分项（带微分先行）
    # 微分先行：仅对测量值微分，避免设定点突变引起的微分冲击
    derivative = -(current_temp - self._pid_last_temperature) / dt if dt > 0 else 0.0
    d_term = self._pid_params.kd * derivative

    # 保存状态
    self._pid_last_error = error
    self._pid_last_temperature = current_temp

    # 计算总输出
    output = p_term + i_term + d_term

    # 输出限幅
    output = max(self._pid_params.output_min, min(self._pid_params.output_max, output))

    return output
```

**抗积分饱和策略说明：**

| 策略 | 描述 | 效果 |
|------|------|------|
| 积分限幅 | 限制积分项累积范围 | 防止积分项过大导致超调 |
| 积分分离 | 误差较大时暂停积分 | 加快响应速度 |
| 积分清零 | 输出饱和时清零积分 | 避免积分累积 |

### 微分先行

微分先行技术避免设定点突变引起的微分冲击：

```python
# 传统微分：对误差微分
derivative = (error - last_error) / dt

# 微分先行：仅对测量值微分
derivative = -(current_temp - last_temp) / dt
```

### 启动PID控制

```python
# 连接设备
await controller.connect()

# 设置目标温度
await controller.set_temperature(300.0)

# 启动PID控制
success = await controller.start_pid_control()

# 监控控制过程
while controller.mode.value == "pid":
    print(f"温度: {controller.current_temperature:.2f}K")
    print(f"输出: {controller.current_output:.1f}%")
    await asyncio.sleep(1)
```

### 设置PID参数

```python
# 设置单个参数
await controller.set_pid_parameters(kp=2.0)

# 设置多个参数
await controller.set_pid_parameters(
    kp=2.0,
    ki=0.2,
    kd=0.02,
    setpoint=350.0,
    integral_limit=50.0  # 设置积分限幅
)
```

### 手动输出控制

```python
# 直接设置输出功率（手动模式）
await controller.set_output(50.0)   # 50%加热功率
await controller.set_output(-30.0)  # 30%冷却功率（液氮）
```

---

## 多段程序控温与断点续跑

### 程序段类型说明

| 段类型 | 说明 | 关键参数 |
|--------|------|----------|
| RAMP | 线性升降温 | target_temperature, ramp_rate |
| HOLD | 恒温保持 | target_temperature, hold_time |
| STEP | 阶梯变化 | target_temperature |
| LOOP | 循环执行 | loop_count, loop_start_id |
| CONDITIONAL | 条件跳转 | condition_type, jump_to_segment_id |

### 程序执行流程

```
┌─────────────────────────────────────────────────────────────┐
│                     程序控温执行流程                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐  │
│  │ 加载程序 │───>│ 启动程序 │───>│ 执行段1 │───>│ 执行段N │  │
│  └─────────┘    └─────────┘    └────┬────┘    └────┬────┘  │
│                                      │              │       │
│                     ┌────────────────┘              │       │
│                     ▼                               │       │
│              ┌─────────────┐                        │       │
│              │ 段类型判断  │                        │       │
│              └──────┬──────┘                        │       │
│                     │                               │       │
│     ┌───────────────┼───────────────┐               │       │
│     ▼               ▼               ▼               │       │
│ ┌───────┐      ┌───────┐      ┌───────┐            │       │
│ │ RAMP  │      │ HOLD  │      │ LOOP  │            │       │
│ │升降温 │      │恒温   │      │循环   │            │       │
│ └───┬───┘      └───┬───┘      └───┬───┘            │       │
│     │              │              │                │       │
│     └──────────────┴──────────────┴────────────────┘       │
│                           │                                 │
│                           ▼                                 │
│                    ┌─────────────┐                          │
│                    │ 保存断点    │                          │
│                    └─────────────┘                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 创建温度程序

```python
from backend.core.hardware.temperature_device import (
    ProgramSegment,
    ProgramSegmentType
)

# 创建温度程序（完整的升降温循环）
program = [
    # 段0: 从室温升温到300K
    ProgramSegment(
        segment_id=0,
        segment_type=ProgramSegmentType.RAMP,
        target_temperature=300.0,
        ramp_rate=2.0,      # 2K/min升温
        hold_time=0.0,
        tolerance=0.5
    ),
    # 段1: 300K恒温60秒
    ProgramSegment(
        segment_id=1,
        segment_type=ProgramSegmentType.HOLD,
        target_temperature=300.0,
        hold_time=60.0,
        tolerance=0.3
    ),
    # 段2: 升温到350K
    ProgramSegment(
        segment_id=2,
        segment_type=ProgramSegmentType.RAMP,
        target_temperature=350.0,
        ramp_rate=1.0,      # 1K/min升温
        hold_time=0.0
    ),
    # 段3: 350K恒温120秒
    ProgramSegment(
        segment_id=3,
        segment_type=ProgramSegmentType.HOLD,
        target_temperature=350.0,
        hold_time=120.0,
        tolerance=0.3
    ),
    # 段4: 降温到300K
    ProgramSegment(
        segment_id=4,
        segment_type=ProgramSegmentType.RAMP,
        target_temperature=300.0,
        ramp_rate=-2.0,     # 2K/min降温
        hold_time=0.0
    ),
]

# 加载程序
await controller.load_program(program, name="标准升降温程序")
```

### 启动程序控温

```python
# 启动程序
success = await controller.start_program()

# 监控程序执行
while controller.mode.value == "program":
    status = await controller.get_program_status()
    print(f"当前段: {status['current_segment']}/{status['total_segments']}")
    print(f"温度: {controller.current_temperature:.2f}K")
    await asyncio.sleep(1)

# 停止程序
await controller.stop_program()
```

### 断点续跑机制

断点续跑功能允许在程序中断后从断点恢复执行，确保长时间实验的可靠性。

#### 断点保存

```python
# 手动保存断点
checkpoint = await controller.save_checkpoint()
print(f"断点已保存: {checkpoint.checkpoint_id}")
print(f"当前段: {checkpoint.current_segment_id}")
print(f"当前温度: {checkpoint.current_temperature}K")

# 自动保存（每段执行后自动触发）
# 断点数据包含：
# - 当前段索引
# - 段内已执行时间
# - 当前温度和设定点
# - 循环计数器状态
# - 输出功率
```

#### 断点恢复

```python
# 获取所有断点
checkpoints = controller.get_checkpoints()

# 从断点恢复
if checkpoints:
    latest_checkpoint = checkpoints[-1]
    success = await controller.resume_from_checkpoint(latest_checkpoint)
    if success:
        print(f"从断点恢复成功: 段{latest_checkpoint.current_segment_id}")
```

#### 断点数据结构

```python
# 断点数据示例
{
    "checkpoint_id": "temp_controller_1_1711612800000",
    "timestamp": 1711612800.0,
    "current_segment_id": 2,
    "segment_elapsed_time": 45.5,
    "current_temperature": 325.0,
    "current_setpoint": 350.0,
    "current_output": 35.0,
    "loop_counters": {0: 1},  # 段ID -> 循环计数
    "program_name": "标准升降温程序",
    "total_segments": 5
}
```

### 循环执行与条件跳转

```python
# 循环执行示例：重复升降温3次
program_with_loop = [
    # 段0: 升温到300K
    ProgramSegment(segment_id=0, segment_type=ProgramSegmentType.RAMP, 
                   target_temperature=300.0, ramp_rate=2.0),
    # 段1: 恒温30秒
    ProgramSegment(segment_id=1, segment_type=ProgramSegmentType.HOLD,
                   target_temperature=300.0, hold_time=30.0),
    # 段2: 降温到200K
    ProgramSegment(segment_id=2, segment_type=ProgramSegmentType.RAMP,
                   target_temperature=200.0, ramp_rate=-2.0),
    # 段3: 恒温30秒
    ProgramSegment(segment_id=3, segment_type=ProgramSegmentType.HOLD,
                   target_temperature=200.0, hold_time=30.0),
    # 段4: 循环控制（跳回段0，共循环3次）
    ProgramSegment(segment_id=4, segment_type=ProgramSegmentType.LOOP,
                   loop_count=3, loop_start_id=0),
]

# 条件跳转示例：温度达到后跳转
program_with_conditional = [
    # 段0: 升温到300K
    ProgramSegment(segment_id=0, segment_type=ProgramSegmentType.RAMP,
                   target_temperature=300.0, ramp_rate=2.0),
    # 段1: 条件跳转（温度稳定后跳到段3）
    ProgramSegment(segment_id=1, segment_type=ProgramSegmentType.CONDITIONAL,
                   condition_type="temperature_reached",
                   condition_value=300.0,
                   tolerance=0.5,
                   jump_to_segment_id=3),
    # 段2: 备用段（温度未稳定时执行）
    ProgramSegment(segment_id=2, segment_type=ProgramSegmentType.HOLD,
                   target_temperature=300.0, hold_time=60.0),
    # 段3: 继续执行
    ProgramSegment(segment_id=3, segment_type=ProgramSegmentType.RAMP,
                   target_temperature=350.0, ramp_rate=1.0),
]
```

---

## 自适应PID算法

### 参数自整定方法

系统支持多种PID参数自整定方法：

| 方法 | 原理 | 适用场景 | 特点 |
|------|------|----------|------|
| 继电器反馈法 | 产生极限环振荡，测量临界参数 | 大多数温控系统 | 自动化程度高 |
| Ziegler-Nichols | 基于临界增益和周期计算 | 已知系统模型 | 经典方法 |
| Cohen-Coon | 基于阶跃响应的一阶加纯滞后模型 | 大时间常数系统 | 抗干扰能力强 |
| 模糊PID | 根据误差和误差变化率动态调整 | 非线性系统 | 响应快速 |

### 继电器反馈自整定

```python
async def start_auto_tuning(self, config: AutoTuningConfig | None = None) -> bool:
    """
    启动PID自整定。

    Args:
        config: 自整定配置，None使用默认配置

    Returns:
        bool: 启动是否成功
    """
    if self._protection_level != TemperatureProtectionLevel.NORMAL:
        logger.error("保护触发时禁止自整定")
        return False

    if config:
        self._auto_tuning_config = config

    self._auto_tuning_result = AutoTuningResult(status=AutoTuningStatus.RUNNING)
    self._auto_tuning_task = asyncio.create_task(self._auto_tuning_loop())

    logger.info(f"PID自整定启动: method={self._auto_tuning_config.method}")
    return True
```

#### 自整定执行流程

```python
async def _auto_tuning_loop(self) -> None:
    """PID自整定循环（继电器反馈法）。"""
    config = self._auto_tuning_config

    try:
        # 停止当前控制
        await self.stop_pid_control()
        await self.stop_program()

        # 设置到测试温度
        await self.set_temperature(config.test_temperature)
        await asyncio.sleep(10.0)  # 等待温度稳定

        # 继电器反馈测试
        test_data: list[dict[str, Any]] = []
        start_time = time.time()
        relay_state = True
        period_times: list[float] = []
        last_crossing_time = start_time

        while time.time() - start_time < config.test_duration:
            # 继电器输出
            output = config.relay_amplitude if relay_state else -config.relay_amplitude
            await self.set_output(output)

            # 记录数据
            current_temp = await self.read_temperature()
            test_data.append({
                "time": time.time() - start_time,
                "temperature": current_temp,
                "output": output,
            })

            # 检测过零点（温度穿越设定点）
            if relay_state and current_temp < config.test_temperature:
                relay_state = False
                crossing_time = time.time()
                if last_crossing_time > start_time:
                    period_times.append(crossing_time - last_crossing_time)
                last_crossing_time = crossing_time
            elif not relay_state and current_temp > config.test_temperature:
                relay_state = True
                crossing_time = time.time()
                if last_crossing_time > start_time:
                    period_times.append(crossing_time - last_crossing_time)
                last_crossing_time = crossing_time

            await asyncio.sleep(0.1)

        # 停止输出
        await self.set_output(0.0)

        # 计算临界增益和周期
        avg_period = sum(period_times[-5:]) / min(5, len(period_times))
        ultimate_gain = (4.0 * config.relay_amplitude) / (math.pi * config.relay_amplitude)

        # Ziegler-Nichols规则计算PID参数
        self._auto_tuning_result.ultimate_gain = ultimate_gain
        self._auto_tuning_result.ultimate_period = avg_period
        self._auto_tuning_result.suggested_kp = 0.6 * ultimate_gain
        self._auto_tuning_result.suggested_ki = 2.0 * self._auto_tuning_result.suggested_kp / avg_period
        self._auto_tuning_result.suggested_kd = self._auto_tuning_result.suggested_kp * avg_period / 8.0
        self._auto_tuning_result.status = AutoTuningStatus.SUCCESS

    except Exception as e:
        self._auto_tuning_result.status = AutoTuningStatus.FAILED
        self._auto_tuning_result.error_message = str(e)
```

### 应用自整定参数

```python
# 启动自整定
config = AutoTuningConfig(
    method="relay",
    test_temperature=300.0,
    relay_amplitude=10.0,  # 继电器幅值（%）
    test_duration=300.0    # 测试持续时间（秒）
)
await controller.start_auto_tuning(config)

# 等待自整定完成
await asyncio.sleep(310)

# 获取自整定结果
result = controller.get_auto_tuning_result()
if result.status == AutoTuningStatus.SUCCESS:
    print(f"建议参数: Kp={result.suggested_kp:.3f}, Ki={result.suggested_ki:.3f}, Kd={result.suggested_kd:.3f}")
    
    # 应用参数
    await controller.apply_tuned_pid()
```

### 模糊PID控制

模糊PID根据误差和误差变化率动态调整PID参数：

```python
async def _auto_tune_fuzzy(self, setpoint: float) -> PIDParameters:
    """
    模糊PID整定。

    根据误差大小动态调整PID参数：
    - 大误差：增大Kp和Kd，快速响应
    - 中等误差：适中参数
    - 小误差：减小Kp，增大Ki，消除稳态误差

    Args:
        setpoint: 设定点

    Returns:
        PIDParameters: PID参数
    """
    current_temp = await self._get_current_temperature()
    error = setpoint - current_temp

    # 简化的模糊规则
    if abs(error) > 50:
        # 大误差：快速响应
        kp = 20.0
        ki = 0.5
        kd = 10.0
    elif abs(error) > 20:
        # 中等误差：平衡响应和稳定性
        kp = 15.0
        ki = 0.3
        kd = 5.0
    else:
        # 小误差：精细调节
        kp = 10.0
        ki = 0.2
        kd = 2.0

    params = PIDParameters(kp=kp, ki=ki, kd=kd, setpoint=setpoint)
    return params
```

### 前馈补偿

前馈补偿用于补偿已知的热负载变化，提高温度响应速度：

```python
@dataclass
class FeedforwardCompensation:
    """
    前馈补偿参数数据类。

    用于补偿已知的热负载变化，提高温度响应速度。

    Attributes:
        enabled: 是否启用前馈补偿
        feedforward_gain: 前馈增益系数
        setpoint_change_rate_limit: 设定点变化速率限制（K/s）
        load_compensation_factor: 负载补偿因子
    """

    enabled: bool = False
    feedforward_gain: float = 0.5
    setpoint_change_rate_limit: float = 1.0  # K/s
    load_compensation_factor: float = 1.0


def calculate_feedforward_output(self, setpoint_change_rate: float) -> float:
    """
    计算前馈补偿输出。

    Args:
        setpoint_change_rate: 设定点变化率（K/s）

    Returns:
        float: 前馈补偿输出（%）
    """
    if not self._feedforward.enabled:
        return 0.0

    # 限制设定点变化率
    rate = max(
        -self._feedforward.setpoint_change_rate_limit,
        min(self._feedforward.setpoint_change_rate_limit, setpoint_change_rate)
    )

    # 前馈输出
    ff_output = rate * self._feedforward.feedforward_gain * self._feedforward.load_compensation_factor

    return ff_output
```

---

## 分级温度保护

### 保护级别定义

系统采用四级温度保护机制，确保实验安全：

```
┌─────────────────────────────────────────────────────────────────┐
│                      分级温度保护机制                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  温度(K)                                                        │
│    │                                                            │
│    │  ┌─────────────────────────────────────────────────────┐   │
│    │  │ 紧急停机区 (EMERGENCY)                               │   │
│    │  │ 触发条件: T > 450K 或 T < 70K                        │   │
│    │  │ 动作: 立即停止所有控制，输出归零，触发全局急停        │   │
│    │  └─────────────────────────────────────────────────────┘   │
│    │  ┌─────────────────────────────────────────────────────┐   │
│    │  │ 报警区 (ALARM)                                      │   │
│    │  │ 触发条件: 420K < T < 450K 或 70K < T < 75K           │   │
│    │  │ 动作: 停止PID/程序控制，输出归零，声音报警            │   │
│    │  └─────────────────────────────────────────────────────┘   │
│    │  ┌─────────────────────────────────────────────────────┐   │
│    │  │ 预警区 (WARNING)                                    │   │
│    │  │ 触发条件: 400K < T < 420K 或 75K < T < 80K           │   │
│    │  │ 动作: 发送预警通知，记录日志                          │   │
│    │  └─────────────────────────────────────────────────────┘   │
│    │  ┌─────────────────────────────────────────────────────┐   │
│    │  │ 正常工作区 (NORMAL)                                 │   │
│    │  │ 范围: 80K < T < 400K                                │   │
│    │  │ 动作: 正常控制                                      │   │
│    │  └─────────────────────────────────────────────────────┘   │
│    │                                                            │
│    └────────────────────────────────────────────────────────────│
│         70K    75K    80K                400K   420K   450K      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 保护检查逻辑

```python
def check_temperature_protection(self, temperature_k: float) -> TemperatureProtectionLevel:
    """
    检查温度保护级别。

    Args:
        temperature_k: 当前温度（K）

    Returns:
        TemperatureProtectionLevel: 保护级别
    """
    # 检查紧急停机阈值
    if temperature_k >= self._protection_config.high_temp_emergency:
        return TemperatureProtectionLevel.EMERGENCY
    if temperature_k <= self._protection_config.low_temp_emergency:
        return TemperatureProtectionLevel.EMERGENCY

    # 检查报警阈值
    if temperature_k >= self._protection_config.high_temp_alarm:
        return TemperatureProtectionLevel.ALARM
    if temperature_k <= self._protection_config.low_temp_alarm:
        return TemperatureProtectionLevel.ALARM

    # 检查预警阈值
    if temperature_k >= self._protection_config.high_temp_warning:
        return TemperatureProtectionLevel.WARNING
    if temperature_k <= self._protection_config.low_temp_warning:
        return TemperatureProtectionLevel.WARNING

    return TemperatureProtectionLevel.NORMAL


def check_rate_protection(self, rate_k_per_min: float) -> TemperatureProtectionLevel:
    """
    检查温度变化率保护级别。

    Args:
        rate_k_per_min: 温度变化率（K/min）

    Returns:
        TemperatureProtectionLevel: 保护级别
    """
    abs_rate = abs(rate_k_per_min)

    if abs_rate >= self._protection_config.max_rate_alarm:
        return TemperatureProtectionLevel.ALARM
    if abs_rate >= self._protection_config.max_rate_warning:
        return TemperatureProtectionLevel.WARNING

    return TemperatureProtectionLevel.NORMAL
```

### 保护动作执行

```python
async def handle_protection(
    self,
    level: TemperatureProtectionLevel,
    temperature_k: float,
    message: str,
) -> None:
    """
    处理温度保护触发。

    Args:
        level: 保护级别
        temperature_k: 当前温度
        message: 保护消息
    """
    self._protection_level = level

    # 记录日志
    if level == TemperatureProtectionLevel.EMERGENCY:
        logger.critical(f"[温度紧急停机] {message}, temperature={temperature_k}K")
        # 紧急停机
        await self.emergency_stop()
    elif level == TemperatureProtectionLevel.ALARM:
        logger.error(f"[温度报警] {message}, temperature={temperature_k}K")
        # 报警时自动停机
        if self._protection_config.auto_shutdown_on_alarm:
            await self.stop_pid_control()
            await self.stop_program()
    elif level == TemperatureProtectionLevel.WARNING:
        logger.warning(f"[温度预警] {message}, temperature={temperature_k}K")

    # 调用回调函数
    for callback in self._protection_callbacks:
        try:
            callback(level, temperature_k, message)
        except Exception as e:
            logger.error(f"保护回调函数异常: {e}")
```

### 温度变化率计算

使用滑动窗口计算平均变化率，避免瞬时波动误触发：

```python
def calculate_temperature_rate(self, current_temp: float) -> float:
    """
    计算温度变化率。

    使用滑动窗口（最近10个数据点）计算平均变化率，
    避免瞬时波动导致误触发。

    Args:
        current_temp: 当前温度（K）

    Returns:
        float: 温度变化率（K/min）
    """
    current_time = time.time()
    self._temperature_window.append((current_time, current_temp))

    if len(self._temperature_window) < 2:
        return 0.0

    times = [t for t, _ in self._temperature_window]
    temps = [temp for _, temp in self._temperature_window]

    time_span = times[-1] - times[0]
    if time_span < 0.1:
        return 0.0

    rate = (temps[-1] - temps[0]) / time_span * 60.0  # K/min
    return rate
```

### 保护配置示例

```python
# 设置分级保护参数
await controller.set_protection_config(
    high_temp_warning=400.0,
    high_temp_alarm=420.0,
    high_temp_emergency=450.0,
    low_temp_warning=80.0,
    low_temp_alarm=75.0,
    low_temp_emergency=70.0,
    max_rate_warning=15.0,
    max_rate_alarm=20.0,
    enable_warning=True,
    enable_alarm=True,
    enable_emergency=True,
    auto_shutdown_on_alarm=True
)
```

### 保护回调

```python
from backend.core.hardware.temperature_device import TemperatureProtectionLevel

# 定义保护回调
def on_protection(
    level: TemperatureProtectionLevel,
    current_temp: float,
    message: str
):
    if level == TemperatureProtectionLevel.EMERGENCY:
        print(f"[紧急] {message}")
        # 触发全局急停
    elif level == TemperatureProtectionLevel.ALARM:
        print(f"[报警] {message}")
        # 发送通知
    elif level == TemperatureProtectionLevel.WARNING:
        print(f"[预警] {message}")

# 添加回调
controller.add_protection_callback(on_protection)
```

---

## 温度-物理量同步采集

### 同步采集架构

```
┌─────────────────────────────────────────────────────────────────┐
│                    温度-物理量同步采集架构                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐       │
│  │ 温度控制器   │    │ 皮安计       │    │ 电磁铁       │       │
│  │ (Temperature)│    │ (Picoammeter)│    │ (Electromagnet)│     │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘       │
│         │                   │                   │               │
│         │ 温度数据          │ 电流数据          │ 磁场数据       │
│         ▼                   ▼                   ▼               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              数据采集服务 (DataAcquisitionService)        │   │
│  │  - 时间戳对齐                                            │   │
│  │  - 数据缓存                                              │   │
│  │  - 断点续存                                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              设备协同服务 (DeviceCoordinatorService)      │   │
│  │  - 同步触发                                              │   │
│  │  - 时间同步容差: ±10ms                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      HDF5数据存储                         │   │
│  │  - 分块存储                                              │   │
│  │  - 压缩算法                                              │   │
│  │  - 元数据关联                                            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 同步采集配置

```python
from backend.services.data_acquisition_service import (
    DataAcquisitionService,
    AcquisitionConfig,
    TriggerType
)

# 创建数据采集服务
acquisition_service = DataAcquisitionService()

# 配置同步采集
config = AcquisitionConfig(
    experiment_id="exp_001",
    devices=[
        {
            "device_id": "temperature_controller",
            "channels": [1],  # 温度通道
            "sample_rate": 10.0  # 10Hz
        },
        {
            "device_id": "picoammeter",
            "channels": [1, 2],  # 电流通道
            "sample_rate": 100.0  # 100Hz
        },
        {
            "device_id": "electromagnet",
            "channels": [1],  # 磁场通道
            "sample_rate": 10.0  # 10Hz
        }
    ],
    sample_rate=100.0,  # 主采样率
    duration=3600.0,    # 采集时长（秒）
    trigger_type=TriggerType.IMMEDIATE,
    auto_save=True,
    checkpoint_enabled=True
)
```

### 设备回调注册

```python
# 注册温度控制器回调
async def temperature_callback() -> dict[str, Any]:
    """温度数据采集回调。"""
    status = await temperature_controller.read_status()
    return {
        "channel_1": status["current_temperature"],
        "metadata": {
            "setpoint": status["target_temperature"],
            "output": status["current_output"],
            "mode": status["control_mode"]
        }
    }

acquisition_service.register_device_callback("temperature_controller", temperature_callback)

# 注册皮安计回调
async def picoammeter_callback() -> dict[str, Any]:
    """电流数据采集回调。"""
    readings = await picoammeter.read_all_channels()
    return {
        "channel_1": readings[0],
        "channel_2": readings[1],
        "metadata": {
            "range": picoammeter.current_range,
            "integration_time": picoammeter.integration_time
        }
    }

acquisition_service.register_device_callback("picoammeter", picoammeter_callback)

# 注册电磁铁回调
async def electromagnet_callback() -> dict[str, Any]:
    """磁场数据采集回调。"""
    status = await electromagnet.read_status()
    return {
        "channel_1": status["magnetic_field"],
        "metadata": {
            "current": status["current"],
            "voltage": status["voltage"]
        }
    }

acquisition_service.register_device_callback("electromagnet", electromagnet_callback)
```

### 启动同步采集

```python
# 启动采集
session = await acquisition_service.start_acquisition(config)
print(f"采集会话ID: {session.session_id}")

# 监控采集状态
while True:
    status = acquisition_service.get_session_status()
    print(f"状态: {status['status']}, 数据点: {status['data_count']}")
    
    if status["status"] in ["stopped", "error"]:
        break
    
    await asyncio.sleep(1.0)

# 停止采集
final_session = await acquisition_service.stop_acquisition(save_data=True)
print(f"采集完成，共 {final_session.data_count} 个数据点")
```

### 时间戳对齐

```python
from backend.services.device_coordinator_service import (
    DeviceCoordinatorService,
    SyncData
)

coordinator = DeviceCoordinatorService()

# 注册设备
coordinator.register_device("temperature", temperature_controller)
coordinator.register_device("picoammeter", picoammeter)
coordinator.register_device("electromagnet", electromagnet)

# 同步采集（时间戳对齐）
async def synchronized_acquisition():
    """执行同步采集。"""
    sync_data_list: list[SyncData] = []
    reference_time = time.time()
    
    # 并行采集所有设备数据
    tasks = []
    for device_id in coordinator._devices:
        tasks.append(acquire_device_data(device_id, reference_time))
    
    results = await asyncio.gather(*tasks)
    
    # 时间戳对齐
    for sync_data in results:
        # 计算同步偏移
        sync_offset_ns = int((sync_data.timestamp - reference_time) * 1e9)
        sync_data.sync_offset_ns = sync_offset_ns
        
        # 检查同步容差（±10ms）
        if abs(sync_offset_ns) > 10_000_000:  # 10ms
            logger.warning(f"设备 {sync_data.device_id} 同步偏移过大: {sync_offset_ns}ns")
        
        sync_data_list.append(sync_data)
    
    return sync_data_list
```

### 温度-电阻同步测量

```python
async def temperature_resistance_measurement():
    """
    温度-电阻同步测量示例。
    
    用于测量材料电阻随温度变化的特性。
    """
    # 配置温度程序
    program = [
        ProgramSegment(segment_id=0, segment_type=ProgramSegmentType.RAMP,
                       target_temperature=100.0, ramp_rate=1.0),
        ProgramSegment(segment_id=1, segment_type=ProgramSegmentType.HOLD,
                       target_temperature=100.0, hold_time=60.0),
        ProgramSegment(segment_id=2, segment_type=ProgramSegmentType.RAMP,
                       target_temperature=300.0, ramp_rate=2.0),
        ProgramSegment(segment_id=3, segment_type=ProgramSegmentType.HOLD,
                       target_temperature=300.0, hold_time=60.0),
    ]
    
    await temperature_controller.load_program(program)
    
    # 启动同步采集
    config = AcquisitionConfig(
        experiment_id="temp_resistance_001",
        devices=[
            {"device_id": "temperature_controller", "channels": [1]},
            {"device_id": "picoammeter", "channels": [1, 2]},
        ],
        sample_rate=10.0,
        duration=0.0,  # 无限时长
    )
    
    await acquisition_service.start_acquisition(config)
    
    # 启动温度程序
    await temperature_controller.start_program()
    
    # 等待程序完成
    while temperature_controller._program_running:
        await asyncio.sleep(1.0)
    
    # 停止采集
    await acquisition_service.stop_acquisition()
```

### 温度-磁场同步测量

```python
async def temperature_magnetic_field_measurement():
    """
    温度-磁场同步测量示例。
    
    用于测量材料磁阻效应。
    """
    # 固定温度，扫描磁场
    await temperature_controller.set_temperature(300.0)
    await temperature_controller.start_pid_control()
    
    # 等待温度稳定
    await asyncio.sleep(60.0)
    
    # 启动同步采集
    config = AcquisitionConfig(
        experiment_id="temp_magnetic_001",
        devices=[
            {"device_id": "temperature_controller", "channels": [1]},
            {"device_id": "electromagnet", "channels": [1]},
            {"device_id": "picoammeter", "channels": [1]},
        ],
        sample_rate=10.0,
    )
    
    await acquisition_service.start_acquisition(config)
    
    # 磁场扫描
    for field in range(0, 10001, 100):  # 0-10000 Oe
        await electromagnet.set_field(field)
        await asyncio.sleep(1.0)  # 等待磁场稳定
    
    await acquisition_service.stop_acquisition()
```

---

## 多路传感器支持

### 传感器通道配置

```python
# 配置传感器通道
controller.configure_sensor_channel(
    channel_id=0,
    enabled=True,
    name="Main Sensor",
    calibration_offset=0.0,
    calibration_scale=1.0,
    is_primary=True  # 设为主传感器
)

# 设置主传感器
controller.set_primary_sensor(0)
```

### 读取所有传感器

```python
# 读取所有传感器数据
sensors = await controller.read_all_sensors()
for sensor in sensors:
    print(f"通道 {sensor['channel_id']}: {sensor['temperature']:.2f}K")
    print(f"  主传感器: {sensor['is_primary']}")
    print(f"  故障: {sensor['fault_detected']}")
```

### 传感器故障检测

```python
# 自动检测传感器故障
sensors = await controller.read_all_sensors()
for sensor in sensors:
    if sensor['fault_detected']:
        print(f"通道 {sensor['channel_id']} 故障: {sensor['fault_message']}")
```

---

## 温度历史记录

### 记录温度数据

```python
# 温度数据在PID控制循环中自动记录
# 每个数据点包含:
# - timestamp: 时间戳
# - temperature: 温度值（K）
# - setpoint: 设定温度（K）
# - output: 输出功率（%）
# - mode: 控制模式
# - protection_level: 保护级别
```

### 获取历史记录

```python
# 获取所有历史记录
history = await controller.get_temperature_history()

# 按时间范围获取
import time
history = await controller.get_temperature_history(
    start_time=time.time() - 3600,  # 最近1小时
    end_time=time.time(),
    limit=1000  # 最多1000条
)

for point in history:
    print(f"{point['datetime']}: {point['temperature']:.2f}K")
```

### 导出历史记录

```python
# 导出为CSV格式
csv_data = await controller.export_temperature_history(format="csv")
with open("temperature_history.csv", "w") as f:
    f.write(csv_data)

# 导出为JSON格式
json_data = await controller.export_temperature_history(format="json")
with open("temperature_history.json", "w") as f:
    f.write(json_data)
```

### 温度稳定性分析

```python
# 分析温度稳定性
stability = controller.analyze_temperature_stability()
print(f"稳定性: {'稳定' if stability['is_stable'] else '不稳定'}")
print(f"平均偏差: {stability['mean_deviation']:.4f}K")
print(f"标准差: {stability['std_deviation']:.4f}K")
print(f"最大偏差: {stability['max_deviation']:.4f}K")
```

---

## 完整控制流程示例

### 示例1：基础PID控制

```python
import asyncio
from backend.core.temperature_controller import TemperatureController


async def pid_control_example():
    """
    基础PID控制示例。
    
    演示温度设定、PID参数配置、控制启停等基本操作。
    """
    # 创建控制器
    controller = TemperatureController(
        device_id="temp_1",
        config={"simulation": True}
    )

    try:
        # 连接设备
        if await controller.connect():
            print("连接成功")

            # 配置保护参数
            await controller.set_protection_config(
                high_temp_warning=400.0,
                high_temp_alarm=420.0,
                high_temp_emergency=450.0,
                low_temp_warning=80.0,
                low_temp_alarm=75.0,
                low_temp_emergency=70.0
            )

            # 设置PID参数
            await controller.set_pid_parameters(
                kp=2.0,
                ki=0.2,
                kd=0.02,
                integral_limit=50.0
            )

            # 设置目标温度
            await controller.set_temperature(300.0)

            # 启动PID控制
            await controller.start_pid_control()

            # 运行30秒
            for i in range(30):
                status = await controller.get_status()
                print(f"[{i+1}s] 温度: {status['current_temperature']:.2f}K, "
                      f"输出: {status['current_output']:.1f}%, "
                      f"保护级别: {status['protection_level']}")
                await asyncio.sleep(1)

            # 停止
            await controller.stop_pid_control()

    finally:
        await controller.disconnect()


asyncio.run(pid_control_example())
```

### 示例2：多段程序控温与断点续跑

```python
from backend.core.hardware.temperature_device import (
    ProgramSegment,
    ProgramSegmentType,
    ProgramCheckpoint
)


async def program_control_with_checkpoint():
    """
    多段程序控温与断点续跑示例。
    
    演示程序创建、执行、断点保存与恢复。
    """
    controller = TemperatureController("temp_1", {"simulation": True})

    try:
        await controller.connect()

        # 创建温度程序
        program = [
            # 升温到300K
            ProgramSegment(
                segment_id=0,
                segment_type=ProgramSegmentType.RAMP,
                target_temperature=300.0,
                ramp_rate=2.0,
                tolerance=0.5
            ),
            # 恒温60秒
            ProgramSegment(
                segment_id=1,
                segment_type=ProgramSegmentType.HOLD,
                target_temperature=300.0,
                hold_time=60.0,
                tolerance=0.3
            ),
            # 升温到350K
            ProgramSegment(
                segment_id=2,
                segment_type=ProgramSegmentType.RAMP,
                target_temperature=350.0,
                ramp_rate=1.0,
                tolerance=0.5
            ),
            # 恒温120秒
            ProgramSegment(
                segment_id=3,
                segment_type=ProgramSegmentType.HOLD,
                target_temperature=350.0,
                hold_time=120.0,
                tolerance=0.3
            ),
            # 降温到300K
            ProgramSegment(
                segment_id=4,
                segment_type=ProgramSegmentType.RAMP,
                target_temperature=300.0,
                ramp_rate=-2.0,
                tolerance=0.5
            ),
        ]

        # 加载并启动程序
        await controller.load_program(program, name="标准升降温程序")
        await controller.start_program()

        # 监控执行（模拟中断）
        for i in range(30):
            status = controller.get_program_status()
            print(f"段 {status['current_segment']+1}/{status['total_segments']}: "
                  f"{controller.current_temperature:.2f}K")
            await asyncio.sleep(1)

        # 模拟中断：保存断点
        checkpoint = await controller.save_checkpoint()
        print(f"\n中断！断点已保存: {checkpoint.checkpoint_id}")
        print(f"当前段: {checkpoint.current_segment_id}")
        print(f"当前温度: {checkpoint.current_temperature}K")

        # 停止程序
        await controller.stop_program()

        # 模拟恢复
        print("\n从断点恢复...")
        await controller.resume_from_checkpoint(checkpoint)

        # 继续监控
        while controller._program_running:
            status = controller.get_program_status()
            print(f"段 {status['current_segment']+1}/{status['total_segments']}: "
                  f"{controller.current_temperature:.2f}K")
            await asyncio.sleep(1)

        print("程序执行完成")

    finally:
        await controller.disconnect()


asyncio.run(program_control_with_checkpoint())
```

### 示例3：自适应PID整定

```python
from backend.core.hardware.temperature_device import (
    AutoTuningConfig,
    AutoTuningStatus
)


async def auto_tuning_example():
    """
    自适应PID整定示例。
    
    演示继电器反馈法自整定PID参数。
    """
    controller = TemperatureController("temp_1", {"simulation": True})

    try:
        await controller.connect()

        # 配置自整定参数
        tuning_config = AutoTuningConfig(
            method="relay",
            test_temperature=300.0,
            relay_amplitude=10.0,  # 继电器幅值（%）
            test_duration=300.0    # 测试持续时间（秒）
        )

        # 启动自整定
        print("开始PID自整定...")
        await controller.start_auto_tuning(tuning_config)

        # 等待自整定完成
        while True:
            result = controller.get_auto_tuning_result()
            if result.status in [AutoTuningStatus.SUCCESS, AutoTuningStatus.FAILED]:
                break
            print(f"自整定进行中...")
            await asyncio.sleep(10)

        # 获取结果
        result = controller.get_auto_tuning_result()
        
        if result.status == AutoTuningStatus.SUCCESS:
            print(f"\n自整定成功！")
            print(f"临界增益 Ku: {result.ultimate_gain:.3f}")
            print(f"临界周期 Tu: {result.ultimate_period:.1f}s")
            print(f"建议参数:")
            print(f"  Kp = {result.suggested_kp:.3f}")
            print(f"  Ki = {result.suggested_ki:.3f}")
            print(f"  Kd = {result.suggested_kd:.3f}")

            # 应用参数
            await controller.apply_tuned_pid()
            print("\n参数已应用")
        else:
            print(f"自整定失败: {result.error_message}")

    finally:
        await controller.disconnect()


asyncio.run(auto_tuning_example())
```

### 示例4：分级保护监控

```python
from backend.core.hardware.temperature_device import TemperatureProtectionLevel


async def protection_monitoring_example():
    """
    分级保护监控示例。
    
    演示保护配置、回调处理、保护触发。
    """
    controller = TemperatureController("temp_1", {"simulation": True})

    # 设置保护回调
    def on_protection(level: TemperatureProtectionLevel, temp: float, message: str):
        if level == TemperatureProtectionLevel.EMERGENCY:
            print(f"[紧急停机] {message}")
            print(f"  当前温度: {temp:.2f}K")
            # 触发全局急停
        elif level == TemperatureProtectionLevel.ALARM:
            print(f"[报警] {message}")
            print(f"  当前温度: {temp:.2f}K")
            # 发送通知
        elif level == TemperatureProtectionLevel.WARNING:
            print(f"[预警] {message}")
            print(f"  当前温度: {temp:.2f}K")

    controller.add_protection_callback(on_protection)

    try:
        await controller.connect()

        # 设置分级保护参数
        await controller.set_protection_config(
            high_temp_warning=400.0,
            high_temp_alarm=420.0,
            high_temp_emergency=450.0,
            low_temp_warning=80.0,
            low_temp_alarm=75.0,
            low_temp_emergency=70.0,
            max_rate_warning=15.0,
            max_rate_alarm=20.0,
            auto_shutdown_on_alarm=True
        )

        # 正常操作
        await controller.set_temperature(300.0)
        await controller.start_pid_control()

        # 监控保护状态
        for _ in range(60):
            status = await controller.get_status()
            rate = controller.calculate_temperature_rate(status['current_temperature'])
            protection_level = controller.check_temperature_protection(status['current_temperature'])
            
            print(f"温度: {status['current_temperature']:.2f}K, "
                  f"变化率: {rate:.2f}K/min, "
                  f"保护级别: {protection_level.value}")
            
            if protection_level != TemperatureProtectionLevel.NORMAL:
                print(f"保护触发！级别: {protection_level.value}")
                break
            
            await asyncio.sleep(1)

    finally:
        await controller.disconnect()


asyncio.run(protection_monitoring_example())
```

### 示例5：温度-电阻同步测量

```python
from backend.services.data_acquisition_service import (
    DataAcquisitionService,
    AcquisitionConfig
)


async def temperature_resistance_sync_measurement():
    """
    温度-电阻同步测量完整示例。
    
    演示多设备同步采集、数据存储。
    """
    # 初始化服务
    acquisition_service = DataAcquisitionService()
    
    # 初始化设备
    temperature_controller = TemperatureController("temp_1", {"simulation": True})
    # picoammeter = Picoammeter("pico_1", {"simulation": True})
    
    try:
        await temperature_controller.connect()
        # await picoammeter.connect()
        
        # 注册设备回调
        async def temp_callback():
            status = await temperature_controller.get_status()
            return {
                "channel_1": status["current_temperature"],
                "metadata": {"setpoint": status["target_temperature"]}
            }
        
        acquisition_service.register_device_callback("temperature_controller", temp_callback)
        
        # 配置同步采集
        config = AcquisitionConfig(
            experiment_id="temp_resistance_001",
            devices=[
                {"device_id": "temperature_controller", "channels": [1]},
                # {"device_id": "picoammeter", "channels": [1, 2]},
            ],
            sample_rate=10.0,
            duration=300.0,
            checkpoint_enabled=True
        )
        
        # 启动采集
        session = await acquisition_service.start_acquisition(config)
        print(f"采集会话: {session.session_id}")
        
        # 执行温度程序
        program = [
            ProgramSegment(0, ProgramSegmentType.RAMP, 200.0, ramp_rate=2.0),
            ProgramSegment(1, ProgramSegmentType.HOLD, 200.0, hold_time=60.0),
            ProgramSegment(2, ProgramSegmentType.RAMP, 300.0, ramp_rate=2.0),
            ProgramSegment(3, ProgramSegmentType.HOLD, 300.0, hold_time=60.0),
        ]
        
        await temperature_controller.load_program(program)
        await temperature_controller.start_program()
        
        # 监控
        while temperature_controller._program_running:
            status = acquisition_service.get_session_status()
            print(f"采集状态: {status['status']}, 数据点: {status['data_count']}")
            await asyncio.sleep(5)
        
        # 停止采集
        final_session = await acquisition_service.stop_acquisition()
        print(f"采集完成，共 {final_session.data_count} 个数据点")
        
    finally:
        await temperature_controller.disconnect()
        # await picoammeter.disconnect()


asyncio.run(temperature_resistance_sync_measurement())
```

---

## 最佳实践与常见问题

### 最佳实践

#### 1. PID参数调优

```python
# 初始参数（保守设置）
kp = 1.0
ki = 0.1
kd = 0.01

# 调优建议：
# - 响应慢：增大Kp
# - 稳态误差：增大Ki
# - 振荡：增大Kd或减小Kp
# - 超调：减小Kp，增大Kd
# - 积分饱和：设置integral_limit
```

#### 2. 程序设计

```python
# 合理设置升降温速率
# 快速升温: 5-10 K/min
# 精确控温: 1-2 K/min
# 降温通常比升温慢

# 设置容差和超时
segment = ProgramSegment(
    target_temperature=300.0,
    ramp_rate=2.0,
    hold_time=60.0,
    tolerance=0.5,    # 允许偏差0.5K
    timeout=600.0     # 最多执行10分钟
)
```

#### 3. 保护配置

```python
# 根据实验需求设置保护参数
# 高温保护应高于最高工作温度20-50K
# 低温保护应低于最低工作温度5-10K
# 变化率保护防止温度剧烈变化

await controller.set_protection_config(
    high_temp_warning=400.0,    # 高于工作温度
    high_temp_alarm=420.0,      # 报警阈值
    high_temp_emergency=450.0,  # 紧急停机
    max_rate_warning=15.0,      # 变化率预警
    max_rate_alarm=20.0         # 变化率报警
)
```

#### 4. 断点续跑

```python
# 长时间实验必须启用断点续跑
# 定期检查断点状态
# 恢复前验证设备状态

# 保存断点
checkpoint = await controller.save_checkpoint()

# 恢复前检查
if controller.protection_level == TemperatureProtectionLevel.NORMAL:
    await controller.resume_from_checkpoint(checkpoint)
```

### 常见问题

#### Q1: PID控制不稳定？

**A**: 调整PID参数，建议从保守值开始：

```python
# 保守参数
await controller.set_pid_parameters(
    kp=0.5,
    ki=0.05,
    kd=0.005,
    integral_limit=20.0
)

# 如果响应太慢，逐步增大Kp
# 如果有稳态误差，适当增大Ki
# 如果有振荡，增大Kd
# 使用自整定功能获取最优参数
```

#### Q2: 程序执行卡住？

**A**: 检查温度跟随情况和超时设置：

```python
status = await controller.get_program_status()
print(f"当前段: {status['current_segment']}")
print(f"温度偏差: {abs(controller.current_temperature - target):.2f}K")

# 增大容差或设置超时
segment.tolerance = 1.0  # 放宽容差
segment.timeout = 300.0  # 设置超时
```

#### Q3: 保护频繁触发？

**A**: 检查保护阈值设置是否合理：

```python
# 读取当前保护配置
status = await controller.read_status()
print(f"高温预警: {status['protection']['high_temp_warning']}K")
print(f"高温报警: {status['protection']['high_temp_alarm']}K")
print(f"变化率预警: {status['protection']['max_rate_warning']}K/min")

# 根据实际需求调整
await controller.set_protection_config(
    high_temp_warning=420.0,    # 放宽预警阈值
    max_rate_warning=20.0       # 放宽变化率限制
)
```

#### Q4: 断点恢复失败？

**A**: 检查设备状态和断点有效性：

```python
# 检查设备状态
if controller.protection_level in [TemperatureProtectionLevel.ALARM, TemperatureProtectionLevel.EMERGENCY]:
    print("设备处于保护状态，无法恢复")
    # 先清除保护状态
    await controller.clear_protection()

# 验证断点数据
checkpoint = controller.get_checkpoints()[-1]
if time.time() - checkpoint.timestamp > 3600:  # 超过1小时
    print("断点数据过期，建议重新开始")
```

#### Q5: 同步采集数据不对齐？

**A**: 检查采样率和时间戳：

```python
# 确保采样率一致或成倍数关系
config = AcquisitionConfig(
    devices=[
        {"device_id": "temperature", "channels": [1], "sample_rate": 10.0},
        {"device_id": "picoammeter", "channels": [1], "sample_rate": 100.0},  # 10倍
    ],
    sample_rate=100.0  # 使用最高采样率
)

# 检查同步偏移
for sync_data in sync_data_list:
    if abs(sync_data.sync_offset_ns) > 10_000_000:  # 10ms
        print(f"设备 {sync_data.device_id} 同步偏移过大")
```

---

## 相关文档

- [硬件抽象层](./硬件抽象层.md)
- [电磁铁控制](./电磁铁控制.md)
- [后端架构](../03-系统架构/后端架构.md)
- [数据采集服务](./数据采集.md)

## 源代码参考

- [backend/core/temperature_controller.py](../../backend/core/temperature_controller.py)
- [backend/core/hardware/temperature_device.py](../../backend/core/hardware/temperature_device.py)
- [backend/services/temperature_advanced_service.py](../../backend/services/temperature_advanced_service.py)
- [backend/services/data_acquisition_service.py](../../backend/services/data_acquisition_service.py)
