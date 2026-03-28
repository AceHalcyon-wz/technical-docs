# 电磁铁控制模块

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#电磁铁控制 #恒流模式 #扫描模式 #磁场闭环控制 #PID控制 #校准管理 #ElectromagnetDriver #过流保护
- 关联模块：数据分析引擎、硬件抽象层、串口通信管理器
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [概述](#概述)
- [技术规范与精度指标](#技术规范与精度指标)
- [核心架构设计](#核心架构设计)
- [恒流模式控制](#恒流模式控制)
- [扫描模式控制](#扫描模式控制)
  - [基础扫描模式](#基础扫描模式)
  - [阶梯波扫描时序控制](#阶梯波扫描时序控制)
  - [自定义波形扫描](#自定义波形扫描)
  - [扫描异常安全回落逻辑](#扫描异常安全回落逻辑)
- [校准管理系统](#校准管理系统)
  - [基础校准](#基础校准)
  - [自动拟合算法](#校准曲线自动拟合算法)
- [磁场闭环控制](#磁场闭环控制)
  - [PID控制原理](#pid控制原理)
  - [反馈调节机制](#反馈调节机制)
  - [误差补偿策略](#误差补偿策略)
- [安全保护机制](#安全保护机制)
- [API接口规范](#api接口规范)
- [完整控制流程示例](#完整控制流程示例)
- [最佳实践与故障排查](#最佳实践与故障排查)

---

## 概述

**电磁铁控制模块**是CAUC-SEP实验平台的核心控制模块之一，提供**恒流模式**和**扫描模式**控制，支持**电流-磁场校准管理**和**磁场闭环控制**。该模块采用分层架构设计，底层驱动负责硬件通信，服务层提供高级控制逻辑，API层对外暴露RESTful接口。

### 模块架构

```
┌─────────────────────────────────────────────────────────────┐
│                      API Layer                               │
│  backend/api/electromagnet.py                                │
│  - RESTful API端点                                           │
│  - 参数校验与响应封装                                         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Service Layer                             │
│  backend/services/electromagnet_advanced_service.py          │
│  - 阶梯波/自定义波形扫描                                       │
│  - 校准自动拟合                                               │
│  - 磁场闭环控制                                               │
│  - 扫描暂停/续跑                                              │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Driver Layer                              │
│  backend/core/electromagnet_driver.py                        │
│  - 恒流模式控制                                               │
│  - 基础扫描模式                                               │
│  - 过流/过温保护                                              │
│  - 硬件通信抽象                                               │
└─────────────────────────────────────────────────────────────┘
```

### 功能特性

| 功能类别 | 功能描述 |
|---------|---------|
| **恒流模式** | 精确设定目标电流，支持电流-磁场自动转换 |
| **扫描模式** | 正向扫描、反向扫描、三角波扫描、阶梯波扫描、自定义波形扫描 |
| **校准管理** | 线性拟合、多项式拟合、样条插值、分段线性插值 |
| **闭环控制** | 基于磁场传感器的PID闭环控制，支持动态目标调整 |
| **安全保护** | 过流保护、过温保护、急停功能、扫描异常安全回落 |
| **实时监控** | 电流、磁场、温度实时监测，状态回调通知 |

---

## 技术规范与精度指标

### 基础技术规范

| 参数 | 规格 | 说明 |
|------|------|------|
| 电流范围 | 0-10A | 可通过设备配置动态调整上限 |
| 电流精度 | ±0.1% | 分辨率0.001A |
| 电流分辨率 | 1mA | 最小可调电流步长 |
| 磁场范围 | 0-2T | 特斯拉，取决于电磁铁规格 |
| 扫描速率 | 0.01-1 A/s | 可配置，支持精细控制 |
| 过流保护阈值 | 10.5A | 触发后自动归零 |
| 过温保护阈值 | 80°C | 触发后自动归零 |

### 磁场控制精度指标

| 指标 | 数值 | 测试条件 |
|------|------|---------|
| **磁场精度** | ±0.5% FS | 满量程精度，需校准后达到 |
| **磁场重复性** | ±0.1% | 同一电流设置下的磁场重复误差 |
| **磁场稳定度** | ±0.05%/h | 恒温条件下1小时漂移 |
| **响应时间** | <100ms | 阶跃响应达到稳态的时间 |
| **闭环控制稳态误差** | <1mT | PID闭环控制下的稳态误差 |
| **闭环调节时间** | <2s | 从阶跃到稳态的调节时间 |
| **闭环超调量** | <5% | 阶跃响应超调量 |

### 精度影响因素分析

```
磁场精度影响因素:
├── 电流源精度 (±0.1%)
│   ├── 电源纹波
│   ├── 负载调整率
│   └── 温度漂移
├── 电磁铁特性
│   ├── 磁滞效应
│   ├── 温度系数 (-0.02%/°C 典型值)
│   └── 饱和效应
├── 校准质量
│   ├── 校准点数量
│   ├── 拟合方法选择
│   └── 测量仪器精度
└── 环境因素
    ├── 环境温度
    ├── 外部磁场干扰
    └── 机械振动
```

---

## 核心架构设计

### 状态机模型

电磁铁控制模块采用状态机模型管理设备状态：

```python
class ElectromagnetStatus(Enum):
    """电磁铁状态枚举。"""
    IDLE = "idle"                      # 空闲状态
    CONSTANT_CURRENT = "constant_current"  # 恒流模式运行中
    SCANNING = "scanning"              # 扫描模式运行中
    OVERCURRENT = "overcurrent"        # 过流保护触发
    OVERTEMPERATURE = "overtemperature"  # 过温保护触发
    CALIBRATING = "calibrating"        # 校准中
```

状态转换图：

```
                    ┌─────────┐
                    │  IDLE   │◄──────────────────────┐
                    └────┬────┘                       │
                         │ set_current()              │
                         ▼                            │
              ┌─────────────────────┐                 │
              │ CONSTANT_CURRENT    │─────────────────┤
              └─────────────────────┘  set_current(0) │
                         │                            │
                         │ start_scan()              │
                         ▼                            │
                    ┌─────────┐                       │
                    │SCANNING │───────────────────────┤
                    └────┬────┘   stop_scan()         │
                         │                            │
                         │ 异常触发                   │
                         ▼                            │
              ┌─────────────────────┐                 │
              │ OVERCURRENT/        │                 │
              │ OVERTEMPERATURE     │─────────────────┘
              └─────────────────────┘  reset_*()
```

### 核心类设计

#### ElectromagnetDriver 类

```python
class ElectromagnetDriver(AbstractDevice):
    """
    电磁铁驱动器实现类。

    提供恒流控制、扫描控制和磁场校准功能。
    支持仿真模式和真实硬件模式。

    Attributes:
        device_id: 设备唯一标识符
        max_current_limit: 最大电流限制（A）
        current_value: 当前电流值（A）
        field_value: 当前磁场值（T）
        current_temperature: 当前温度（°C）
        electromagnet_status: 电磁铁状态
        scan_progress: 扫描进度（0-1）
    """

    def __init__(self, device_id: str, config: dict[str, Any]):
        """
        初始化电磁铁驱动器。

        Args:
            device_id: 设备唯一标识符
            config: 设备配置字典
                - port: 通信端口（默认 "COM3"）
                - baudrate: 波特率（默认 9600）
                - max_current: 最大电流限制（默认 10.0A）
                - calibration_points: 校准点列表（可选）
                - simulation: 是否仿真模式（默认 True）
        """
```

---

## 恒流模式控制

### 基本操作

恒流模式是最基础的控制模式，用于精确设定目标电流值。

```python
from backend.core.electromagnet_driver import ElectromagnetDriver

# 创建驱动器实例
driver = ElectromagnetDriver(
    device_id="electromagnet_1",
    config={
        "port": "COM3",
        "baudrate": 9600,
        "max_current": 10.0,
        "simulation": True
    }
)

# 连接设备
await driver.connect()

# 设置恒流电流
success = await driver.set_current(5.0)  # 设置为5A

# 读取当前电流和磁场
print(f"电流: {driver.current_value}A")
print(f"磁场: {driver.field_value}T")
```

### 磁场设置（自动转换）

```python
# 设置目标磁场（自动转换为电流）
# 使用校准公式反算：I = (B - intercept) / coefficient
success = await driver.set_field(1.0)  # 设置为1T
```

### 电流-磁场转换公式

```
正向转换（电流→磁场）：
B = coefficient × I + intercept

反向转换（磁场→电流）：
I = (B - intercept) / coefficient

其中：
- coefficient: 校准系数（T/A），默认0.2
- intercept: 截距（T），用于修正零点偏移
```

---

## 扫描模式控制

### 基础扫描模式

#### 扫描模式枚举

```python
class ScanMode(Enum):
    """扫描模式枚举。"""
    FORWARD = "forward"      # 正向扫描（从低到高）
    REVERSE = "reverse"      # 反向扫描（从高到低）
    TRIANGULAR = "triangular"  # 三角波扫描（往返）
```

#### 正向扫描

电流从低值增加到高值：

```python
from backend.core.electromagnet_driver import ScanMode

# 正向扫描：从0A扫描到5A
success = await driver.start_scan(
    mode=ScanMode.FORWARD,
    start_current=0.0,
    end_current=5.0,
    scan_rate=0.1,  # 0.1 A/s
)

# 监控扫描进度
while driver.electromagnet_status.value == "scanning":
    print(f"进度: {driver.scan_progress * 100:.1f}%")
    print(f"当前电流: {driver.current_value:.3f}A")
    await asyncio.sleep(0.5)
```

#### 三角波扫描

往返扫描，支持多周期：

```python
# 三角波扫描：0A -> 5A -> 0A，重复3次
success = await driver.start_scan(
    mode=ScanMode.TRIANGULAR,
    start_current=0.0,
    end_current=5.0,
    scan_rate=0.1,
    cycles=3,  # 扫描3个周期
)
```

### 阶梯波扫描时序控制

阶梯波扫描是一种特殊的扫描模式，适用于需要在不同电流值上停留测量的实验场景。

#### 时序控制参数

| 参数 | 说明 | 取值范围 | 默认值 |
|------|------|---------|--------|
| `start_current` | 起始电流 | 0-10A | - |
| `end_current` | 结束电流 | 0-10A | - |
| `step_height` | 阶梯高度（扫描步长） | >0A | - |
| `hold_time_ms` | 每阶梯保持时间 | 10-60000ms | 100ms |
| `ramp_rate` | 阶梯间变化速率（扫描速度） | 0.01-1 A/s | 0.5 A/s |
| `bidirectional` | 是否双向扫描（扫描方向） | True/False | False |

#### 时序控制流程

```
阶梯波扫描时序:

电流(A)
  │
10├───────────────────────────────────────
  │                    ┌──────┐
 8├────────────────────┤      ├──┐
  │               ┌────┘      │  │
 6├───────────────┤           │  ├──┐
  │          ┌────┘           │  │  │
 4├──────────┤                │  │  ├──┐
  │     ┌────┘                │  │  │  │
 2├────┤                     │  │  │  │
  │┌───┘                      │  │  │  │
 0├┴───┴───┴───┴───┴───┴───┴──┴──┴──┴──┴──► 时间
   │←h→│←r│←h→│←r│←h→│←r│←h→│
   
   h: hold_time (保持时间)
   r: ramp_time (斜坡时间 = step_height / ramp_rate)
```

#### 扫描步长计算

```python
def calculate_steps(start_current: float, end_current: float, step_height: float) -> int:
    """
    计算阶梯数量。

    Args:
        start_current: 起始电流（A）
        end_current: 结束电流（A）
        step_height: 阶梯高度（A）

    Returns:
        int: 阶梯数量
    """
    delta = abs(end_current - start_current)
    return max(1, int(delta / step_height))
```

#### 扫描速度控制

扫描速度由`ramp_rate`参数控制，表示阶梯间电流变化的速率：

```python
# 阶梯间斜坡时间计算
ramp_time = step_height / ramp_rate

# 示例：step_height=0.5A, ramp_rate=0.5A/s
# ramp_time = 0.5 / 0.5 = 1秒
```

#### 扫描方向控制

```python
# 正向扫描：从低电流到高电流
config = StepWaveformConfig(
    start_current=0.0,
    end_current=10.0,
    step_height=0.5,
    bidirectional=False  # 单向扫描
)

# 双向扫描：正向扫描后反向返回
config = StepWaveformConfig(
    start_current=0.0,
    end_current=10.0,
    step_height=0.5,
    bidirectional=True  # 往返扫描
)
```

#### 阶梯波扫描示例

```python
from backend.services.electromagnet_advanced_service import (
    ElectromagnetAdvancedService,
    StepWaveformConfig,
)

# 创建高级控制服务
service = ElectromagnetAdvancedService(driver)

# 配置阶梯波扫描
config = StepWaveformConfig(
    start_current=0.0,      # 起始电流
    end_current=10.0,       # 结束电流
    step_height=0.5,        # 阶梯高度：每步0.5A
    hold_time_ms=100,       # 保持时间：每阶梯保持100ms
    ramp_rate=0.5,          # 变化速率：0.5A/s
    bidirectional=True,     # 双向扫描
)

# 执行阶梯波扫描
result = await service.execute_step_waveform(
    config,
    progress_callback=lambda progress, current: print(f"进度: {progress*100:.1f}%, 电流: {current:.2f}A")
)
```

### 自定义波形扫描

支持任意波形定义，通过时间-电流点对描述波形。

```python
from backend.schemas.electromagnet import (
    CustomWaveformRequest,
    WaveformType,
)

# 自定义波形扫描
request = CustomWaveformRequest(
    waveform_type=WaveformType.CUSTOM,
    time_points=[0, 1, 2, 3, 4],      # 时间点（秒）
    current_points=[0, 5, 5, 0, 0],   # 电流点（A）
    loop_count=1,
    interpolation="linear"  # 或 "cubic"
)
```

### 扫描异常安全回落逻辑

扫描过程中可能遇到各种异常情况，系统实现了完善的安全回落机制。

#### 异常类型与处理策略

| 异常类型 | 检测方式 | 处理策略 | 恢复方法 |
|---------|---------|---------|---------|
| **通信中断** | 串口超时、连接断开 | 立即停止扫描，电流归零 | 重新连接后复位 |
| **超时异常** | 操作超时 | 取消当前任务，电流归零 | 检查设备状态后重试 |
| **异常值检测** | 电流/磁场超出范围 | 触发保护机制，停止操作 | 排查原因后复位 |
| **过流保护** | 电流>10.5A | 自动归零，状态锁定 | 手动复位 |
| **过温保护** | 温度>80°C | 自动归零，状态锁定 | 温度恢复后复位 |
| **用户取消** | 调用stop_scan() | 优雅停止，保持当前电流 | 可继续操作 |

#### 通信中断处理

```python
async def _set_current_internal(self, current: float) -> bool:
    """
    内部方法：设置电流值（带异常处理）。
    """
    try:
        # 过流检查（严格检查，超过阈值立即触发）
        if current > OVERCURRENT_THRESHOLD:
            await self._trigger_overcurrent_protection(current)
            return False

        # 过温检查（温度过高时拒绝设置电流）
        if self._current_temperature > MAX_TEMPERATURE:
            await self._trigger_overtemperature_protection()
            return False

        # 硬件通信（带超时重试）
        if not self.simulation:
            # TODO: 实现真实硬件通信协议
            # 包含超时重试、错误帧过滤
            pass

        self._current_value = current
        self._field_value = self._current_to_field(current)
        return True

    except CommunicationError as e:
        # 通信异常：记录日志，触发安全回落
        logger.error(f"通信中断: {e}")
        await self._safe_fallback()
        return False
```

#### 超时处理机制

```python
async def stop_scan(self) -> bool:
    """停止扫描模式（带超时保护）。"""
    if self._electromagnet_status != ElectromagnetStatus.SCANNING:
        return True

    self._scan_cancelled = True

    # 等待扫描任务结束（带超时）
    if self._scan_task and not self._scan_task.done():
        try:
            await asyncio.wait_for(self._scan_task, timeout=5.0)
        except TimeoutError:
            # 超时后强制取消
            self._scan_task.cancel()
            logger.warning("扫描任务超时，已强制取消")

    self._electromagnet_status = ElectromagnetStatus.IDLE
    return True
```

#### 异常值检测与处理

```python
def _validate_current_strict(self, current: float) -> tuple[bool, str]:
    """
    严格验证电流值并返回详细错误信息。
    """
    if current < MIN_CURRENT:
        return False, f"电流 {current}A 低于最小值 {MIN_CURRENT}A"
    if current > self.max_current_limit:
        return False, f"电流 {current}A 超过设备上限 {self.max_current_limit}A"
    if current > OVERCURRENT_THRESHOLD:
        return False, f"电流 {current}A 超过过流阈值 {OVERCURRENT_THRESHOLD}A"
    return True, ""

async def _trigger_overcurrent_protection(self, current: float) -> None:
    """触发过流保护。"""
    logger.error(
        f"过流保护触发: {current}A > {OVERCURRENT_THRESHOLD}A 阈值"
    )

    # 停止所有操作
    self._scan_cancelled = True
    if self._scan_task and not self._scan_task.done():
        self._scan_task.cancel()

    # 将电流归零（安全回落）
    await self._set_current_internal(0.0)

    # 更新状态
    self._electromagnet_status = ElectromagnetStatus.OVERCURRENT
    self.status = DeviceStatus.ERROR
```

#### 安全回落流程

```
异常检测
    │
    ▼
┌─────────────────┐
│ 取消扫描任务    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 电流归零        │
│ (最高优先级)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 更新设备状态    │
│ 记录错误日志    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 通知状态回调    │
└─────────────────┘
```

---

## 校准管理系统

### 基础校准

#### 校准点数据结构

```python
@dataclass
class CalibrationPoint:
    """校准点数据类。"""
    current: float  # 电流值（A）
    field: float    # 磁场值（T）
```

#### 执行校准

```python
# 使用校准点进行校准
calibration_points = [
    {"current": 0.0, "field": 0.0},
    {"current": 2.0, "field": 0.4},
    {"current": 4.0, "field": 0.8},
    {"current": 6.0, "field": 1.2},
    {"current": 8.0, "field": 1.6},
    {"current": 10.0, "field": 2.0},
]

success = await driver.calibrate(calibration_points)
```

### 校准曲线自动拟合算法

系统支持多种校准拟合方法，可根据实际需求选择最适合的算法。

#### 拟合方法对比

| 方法 | 适用场景 | 优点 | 缺点 | 最小点数 |
|------|---------|------|------|---------|
| **线性拟合** | 线性响应区域 | 简单、稳定、外推可靠 | 无法拟合非线性 | 2 |
| **多项式拟合** | 非线性响应 | 精度高、灵活 | 可能过拟合 | 3+ |
| **样条插值** | 复杂非线性 | 完美拟合数据点 | 外推不可靠 | 3+ |
| **分段线性** | 分段线性响应 | 简单、局部精确 | 导数不连续 | 2+ |

#### 线性拟合算法

线性拟合使用最小二乘法，拟合公式为：

```
B = a × I + b

其中：
- a: 斜率（校准系数，T/A）
- b: 截距（零点偏移，T）
```

**算法实现：**

```python
def _calculate_calibration_coefficient(self) -> None:
    """
    计算校准系数（线性拟合）。

    使用最小二乘法拟合电流-磁场关系：
    B = coefficient × I + intercept

    拟合优度R²计算：
    R² = 1 - SS_res / SS_tot
    """
    if len(self._calibration_points) < 2:
        return

    # 提取数据
    currents = [p.current for p in self._calibration_points]
    fields = [p.field for p in self._calibration_points]

    # 最小二乘法线性拟合（带截距）
    n = len(currents)
    sum_x = sum(currents)
    sum_y = sum(fields)
    sum_xy = sum(c * f for c, f in zip(currents, fields))
    sum_x2 = sum(c * c for c in currents)

    # 计算斜率和截距
    denominator = n * sum_x2 - sum_x * sum_x
    if abs(denominator) < 1e-10:
        # 数据退化，使用简单平均值
        self._calibration_coefficient = sum_y / sum_x if sum_x > 0 else 0.2
        self._calibration_intercept = 0.0
        return

    # 斜率（校准系数）
    self._calibration_coefficient = (n * sum_xy - sum_x * sum_y) / denominator
    # 截距
    self._calibration_intercept = (sum_y - self._calibration_coefficient * sum_x) / n
```

**拟合优度计算：**

```python
# 计算R²（拟合优度）
predicted = [self._calibration_coefficient * c + self._calibration_intercept 
             for c in currents]
ss_res = sum((f - p) ** 2 for f, p in zip(fields, predicted))
ss_tot = sum((f - sum_y / n) ** 2 for f in fields)
r_squared = 1 - (ss_res / ss_tot) if ss_tot > 0 else 0
```

#### 多项式拟合算法

多项式拟合适用于非线性响应的电磁铁：

```
B = a_n × I^n + a_{n-1} × I^{n-1} + ... + a_1 × I + a_0

默认阶数：3（可配置1-10阶）
```

**算法实现：**

```python
async def auto_calibrate(
    self,
    method: CalibrationMethod = CalibrationMethod.POLYNOMIAL,
    order: int = 3,
) -> CalibrationResult:
    """
    执行自动校准拟合。

    Args:
        method: 校准方法
        order: 多项式阶数（仅多项式方法有效）

    Returns:
        CalibrationResult: 校准结果，包含拟合系数、R²、残差统计
    """
    currents = np.array([p.current for p in self._calibration_points])
    fields = np.array([p.field for p in self._calibration_points])

    # 排序（按电流值）
    sort_idx = np.argsort(currents)
    currents = currents[sort_idx]
    fields = fields[sort_idx]

    if method == CalibrationMethod.POLYNOMIAL:
        # 多项式拟合
        order = min(order, len(currents) - 1)  # 阶数不超过点数-1
        coeffs = np.polyfit(currents, fields, order)
        
        # 计算R²
        predicted = np.polyval(coeffs, currents)
        ss_res = np.sum((fields - predicted) ** 2)
        ss_tot = np.sum((fields - np.mean(fields)) ** 2)
        r_squared = 1 - (ss_res / ss_tot) if ss_tot > 0 else 0

        # 计算残差统计
        residuals = fields - predicted
        residual_stats = {
            "mean": float(np.mean(residuals)),
            "std": float(np.std(residuals)),
            "max": float(np.max(np.abs(residuals))),
        }

        return CalibrationResult(
            method=method,
            coefficients=coeffs.tolist(),
            r_squared=r_squared,
            residuals=residual_stats,
            valid_range=(float(np.min(currents)), float(np.max(currents))),
        )
```

#### 样条插值算法

样条插值适用于复杂非线性响应，在数据点之间实现平滑过渡：

```python
from scipy import interpolate

# 三次样条插值
calibration_spline = interpolate.CubicSpline(currents, fields)

# 使用样条插值转换
def current_to_field(current: float) -> float:
    return float(calibration_spline(current))
```

#### 校准方法选择指南

```
校准方法选择决策树:

开始
  │
  ▼
┌─────────────────────┐
│ 校准点数量 < 3 ?    │
└─────────┬───────────┘
          │
    ┌─────┴─────┐
    │ Yes       │ No
    ▼           ▼
┌───────┐   ┌─────────────────────┐
│线性   │   │ 检查响应线性度      │
│拟合   │   └─────────┬───────────┘
└───────┘             │
              ┌───────┴───────┐
              │ R² > 0.99 ?   │
              └───────┬───────┘
                      │
                ┌─────┴─────┐
                │ Yes       │ No
                ▼           ▼
          ┌─────────┐  ┌─────────────────┐
          │ 线性    │  │ 多项式拟合      │
          │ 拟合    │  │ (阶数=3~5)      │
          └─────────┘  └─────────────────┘
                              │
                              ▼
                      ┌─────────────────┐
                      │ R² > 0.995 ?    │
                      └────────┬────────┘
                               │
                         ┌─────┴─────┐
                         │ Yes       │ No
                         ▼           ▼
                   ┌─────────┐  ┌─────────┐
                   │ 完成    │  │ 样条    │
                   │         │  │ 插值    │
                   └─────────┘  └─────────┘
```

---

## 磁场闭环控制

磁场闭环控制基于磁场传感器的实时反馈，使用PID算法自动调节电流，实现精确的磁场控制。

### PID控制原理

#### 控制框图

```
                    ┌─────────────────────────────────────────────┐
                    │              磁场闭环控制系统                 │
                    │                                             │
    r(t)            │  e(t)     u(t)          I(t)         B(t)  │
  目标磁场 ─────►(+)──► PID ───► 电流源 ───► 电磁铁 ───► 实际磁场 │
              │     │ 控制器                                      │
              │     │                                             │
              │     │              ┌─────────┐                    │
              └─────┼──────────────┤ 磁场传感器│◄───────────────────┘
              -     │              └─────────┘
                    │                                             │
                    └─────────────────────────────────────────────┘
```

#### PID控制公式

```
u(t) = Kp × e(t) + Ki × ∫e(τ)dτ + Kd × de(t)/dt

其中：
- u(t): 控制输出（电流调节量）
- e(t): 误差 = 目标磁场 - 实际磁场
- Kp: 比例系数
- Ki: 积分系数
- Kd: 微分系数
```

#### 离散化实现

```python
# PID离散化公式
# 比例项
p_term = Kp × error

# 积分项（带限幅，防止积分饱和）
integral += error × sample_interval
integral = max(-MAX_INTEGRAL, min(MAX_INTEGRAL, integral))
i_term = Ki × integral

# 微分项
d_term = Kd × (error - last_error) / sample_interval
last_error = error

# 控制输出
output = p_term + i_term + d_term
```

### 反馈调节机制

#### 控制参数配置

```python
@dataclass
class FieldControlConfig:
    """磁场闭环控制配置。"""
    target_field: float       # 目标磁场（T）
    kp: float = 0.5          # 比例系数
    ki: float = 0.1          # 积分系数
    kd: float = 0.05         # 微分系数
    max_current: float = 10.0  # 最大电流限制（A）
    tolerance: float = 0.001   # 稳态容差（T）
    sample_interval_ms: int = 50  # 采样间隔（毫秒）
```

#### 反馈控制循环

```python
async def _field_control_loop(self) -> None:
    """磁场闭环控制循环。"""
    config = self._field_control_config
    sample_interval = config.sample_interval_ms / 1000.0

    while self._field_control_enabled:
        try:
            # 1. 读取当前磁场（从驱动器状态获取）
            status = await self._driver.read_status()
            actual_field = status.get("field_value", 0.0)

            # 2. 计算误差
            error = config.target_field - actual_field

            # 3. PID计算
            # 比例项
            p_term = config.kp * error

            # 积分项（带限幅）
            self._field_control_integral += error * sample_interval
            self._field_control_integral = max(
                -FIELD_CONTROL_MAX_INTEGRAL,
                min(FIELD_CONTROL_MAX_INTEGRAL, self._field_control_integral)
            )
            i_term = config.ki * self._field_control_integral

            # 微分项
            d_term = config.kd * (error - self._field_control_last_error) / sample_interval
            self._field_control_last_error = error

            # 4. 计算输出电流
            output_current = p_term + i_term + d_term

            # 5. 转换为实际电流设置值
            # 使用校准结果反向计算基准电流
            base_current = self.field_to_current(config.target_field)
            target_current = base_current + output_current

            # 6. 钳位电流值（安全限制）
            target_current = max(0.0, min(target_current, config.max_current))

            # 7. 设置电流
            await self._driver.set_current(target_current)

            # 8. 检查稳态
            if abs(error) < config.tolerance:
                logger.debug(f"稳态达到: 误差={error:.4f}T")

            await asyncio.sleep(sample_interval)

        except asyncio.CancelledError:
            break
        except Exception as e:
            logger.error(f"闭环控制异常: {e}")
            await asyncio.sleep(1.0)
```

### 误差补偿策略

#### 积分饱和防止

积分饱和是PID控制的常见问题，会导致系统响应迟缓或振荡。

```python
# 积分限幅策略
FIELD_CONTROL_MAX_INTEGRAL = 1.0  # 积分限幅值

# 在积分累加时进行限幅
self._field_control_integral += error * sample_interval
self._field_control_integral = max(
    -FIELD_CONTROL_MAX_INTEGRAL,
    min(FIELD_CONTROL_MAX_INTEGRAL, self._field_control_integral)
)
```

#### 抗积分饱和（条件积分）

```python
# 条件积分：仅在误差较小时启用积分
if abs(error) < 0.1:  # 误差小于0.1T时启用积分
    self._field_control_integral += error * sample_interval
else:
    # 误差较大时清零积分，防止过冲
    self._field_control_integral = 0.0
```

#### 微分先行

微分先行可以避免设定值变化引起的微分冲击：

```python
# 微分先行：对测量值微分，而非误差微分
d_term = config.kd * (actual_field - last_actual_field) / sample_interval
last_actual_field = actual_field
```

#### 非线性补偿

对于磁滞效应明显的电磁铁，可添加非线性补偿：

```python
# 磁滞补偿（简化模型）
if error > 0:
    # 增加磁场时，需要额外电流克服磁滞
    hysteresis_compensation = 0.02 * np.sign(error)
else:
    # 减小磁场时，磁滞方向相反
    hysteresis_compensation = -0.02 * np.sign(error)

target_current = base_current + output_current + hysteresis_compensation
```

### 闭环控制示例

```python
from backend.services.electromagnet_advanced_service import (
    ElectromagnetAdvancedService,
    FieldControlConfig,
)

# 创建高级控制服务
service = ElectromagnetAdvancedService(driver)

# 配置闭环控制
config = FieldControlConfig(
    target_field=1.0,        # 目标磁场：1T
    kp=0.5,                  # 比例系数
    ki=0.1,                  # 积分系数
    kd=0.05,                 # 微分系数
    max_current=10.0,        # 最大电流限制
    tolerance=0.001,         # 稳态容差：1mT
    sample_interval_ms=50,   # 采样间隔：50ms
)

# 启动闭环控制
await service.start_field_control(
    config,
    control_callback=lambda target, actual: print(f"目标: {target:.3f}T, 实际: {actual:.3f}T")
)

# 动态调整目标磁场
await service.set_target_field(1.5)

# 停止闭环控制
await service.stop_field_control()
```

---

## 安全保护机制

### 过流保护

当电流超过10.5A时自动触发：

```python
# 过流保护自动触发
# 触发后：
# 1. 电流自动归零
# 2. 状态变为 OVERCURRENT
# 3. 停止所有扫描操作

# 检查过流状态
if driver.electromagnet_status.value == "overcurrent":
    print("过流保护已触发")

# 复位过流保护
success = await driver.reset_overcurrent_protection()
```

### 过温保护

当温度超过80°C时自动触发：

```python
# 检查温度
print(f"当前温度: {driver.current_temperature}°C")

# 过温保护自动触发
# 触发后：
# 1. 电流自动归零
# 2. 状态变为 OVERTEMPERATURE
# 3. 停止所有操作

# 复位过温保护（需温度恢复正常）
if driver.current_temperature < 72:  # 90%阈值
    success = await driver.reset_overtemperature_protection()
```

### 急停功能

```python
# 紧急停止（最高优先级）
await driver.emergency_stop()
# 电流立即归零，状态变为 EMERGENCY_STOP

# 复位急停
await driver.reset_emergency()
```

### 保护监控循环

```python
async def _protection_monitor_loop(self) -> None:
    """保护监控循环。"""
    while True:
        await asyncio.sleep(self._protection_monitor_interval)

        # 跳过空闲状态或已触发保护的状态
        if self._electromagnet_status in (
            ElectromagnetStatus.IDLE,
            ElectromagnetStatus.OVERCURRENT,
            ElectromagnetStatus.OVERTEMPERATURE,
        ):
            continue

        # 检查过流保护
        if self._current_value > OVERCURRENT_THRESHOLD:
            await self._trigger_overcurrent_protection(self._current_value)
            break

        # 检查过温保护
        if self._current_temperature > MAX_TEMPERATURE:
            await self._trigger_overtemperature_protection()
            break
```

---

## API接口规范

### 基础控制接口

| 方法 | 端点 | 说明 |
|------|------|------|
| GET | `/api/v1/electromagnet/status` | 获取电磁铁完整状态 |
| POST | `/api/v1/electromagnet/current` | 设置恒流模式电流值 |
| POST | `/api/v1/electromagnet/field` | 设置目标磁场值 |
| POST | `/api/v1/electromagnet/connect` | 连接电磁铁驱动器 |
| POST | `/api/v1/electromagnet/disconnect` | 断开电磁铁驱动器 |
| POST | `/api/v1/electromagnet/emergency_stop` | 紧急停止 |

### 扫描控制接口

| 方法 | 端点 | 说明 |
|------|------|------|
| POST | `/api/v1/electromagnet/scan` | 启动扫描模式 |
| POST | `/api/v1/electromagnet/scan/validate` | 预验证扫描参数 |
| POST | `/api/v1/electromagnet/scan/stop` | 停止扫描模式 |
| POST | `/api/v1/electromagnet/scan/pause` | 暂停扫描 |
| POST | `/api/v1/electromagnet/scan/resume` | 恢复扫描 |
| GET | `/api/v1/electromagnet/scan/status` | 获取扫描状态 |

### 阶梯波/波形接口

| 方法 | 端点 | 说明 |
|------|------|------|
| POST | `/api/v1/electromagnet/waveform/step` | 执行阶梯波扫描 |
| POST | `/api/v1/electromagnet/waveform/custom` | 执行自定义波形扫描 |
| POST | `/api/v1/electromagnet/waveform/generate` | 生成标准波形 |

### 校准接口

| 方法 | 端点 | 说明 |
|------|------|------|
| POST | `/api/v1/electromagnet/calibrate` | 执行磁场-电流校准 |
| GET | `/api/v1/electromagnet/calibration` | 获取校准数据 |
| DELETE | `/api/v1/electromagnet/calibration` | 清除所有校准数据 |
| POST | `/api/v1/electromagnet/calibration/point` | 添加校准点 |
| POST | `/api/v1/electromagnet/calibration/auto` | 自动校准拟合 |

### 磁场闭环控制接口

| 方法 | 端点 | 说明 |
|------|------|------|
| POST | `/api/v1/electromagnet/field_control/start` | 启动磁场闭环控制 |
| POST | `/api/v1/electromagnet/field_control/stop` | 停止磁场闭环控制 |
| POST | `/api/v1/electromagnet/field_control/target` | 设置目标磁场 |
| GET | `/api/v1/electromagnet/field_control/status` | 获取闭环控制状态 |

---

## 完整控制流程示例

### 示例1：基础恒流控制

```python
"""
电磁铁基础恒流控制示例

功能：演示恒流模式的基本操作流程
"""
import asyncio
from backend.core.electromagnet_driver import ElectromagnetDriver


async def basic_constant_current():
    """基础恒流控制示例。"""
    # 1. 创建驱动器实例
    driver = ElectromagnetDriver(
        device_id="electromagnet_1",
        config={
            "port": "COM3",
            "baudrate": 9600,
            "max_current": 10.0,
            "simulation": True
        }
    )

    try:
        # 2. 连接设备
        if not await driver.connect():
            print("连接失败")
            return

        print("连接成功")

        # 3. 设置恒流电流
        target_current = 5.0  # 5A
        success = await driver.set_current(target_current)
        if success:
            print(f"电流设置为 {target_current}A")
            print(f"当前磁场约 {driver.field_value:.3f}T")

        # 4. 等待稳定
        await asyncio.sleep(2)

        # 5. 读取完整状态
        status = await driver.read_status()
        print(f"设备状态: {status['electromagnet_status']}")
        print(f"当前电流: {status['current_value']}A")
        print(f"当前磁场: {status['field_value']}T")
        print(f"当前温度: {status['current_temperature']}°C")

    finally:
        # 6. 断开连接
        await driver.disconnect()
        print("已断开连接")


asyncio.run(basic_constant_current())
```

### 示例2：三角波扫描实验

```python
"""
三角波扫描实验示例

功能：演示完整的三角波扫描流程，包括参数验证、执行、监控
"""
import asyncio
from backend.core.electromagnet_driver import ElectromagnetDriver, ScanMode


async def triangular_wave_scan():
    """三角波扫描示例。"""
    driver = ElectromagnetDriver(
        device_id="electromagnet_1",
        config={"simulation": True, "max_current": 10.0}
    )

    try:
        # 1. 连接设备
        if not await driver.connect():
            print("连接失败")
            return

        # 2. 参数验证
        valid, errors = driver.validate_scan_params(
            mode=ScanMode.TRIANGULAR,
            start_current=0.0,
            end_current=5.0,
            scan_rate=0.1,
            cycles=3
        )

        if not valid:
            print("参数验证失败:")
            for error in errors:
                print(f"  - {error}")
            return

        # 3. 设置状态回调
        def on_status_change(status):
            print(f"[状态] {status['electromagnet_status']}, "
                  f"电流: {status['current_value']:.3f}A")

        driver.set_status_callback(on_status_change)

        # 4. 设置进度回调
        def on_progress_change(progress):
            print(f"[进度] {progress * 100:.1f}%")

        driver.set_progress_callback(on_progress_change)

        # 5. 启动三角波扫描
        print("启动三角波扫描: 0A -> 5A -> 0A, 3个周期")
        success = await driver.start_scan(
            mode=ScanMode.TRIANGULAR,
            start_current=0.0,
            end_current=5.0,
            scan_rate=0.1,
            cycles=3
        )

        if not success:
            print("扫描启动失败")
            return

        # 6. 监控扫描进度
        while driver.electromagnet_status.value == "scanning":
            await asyncio.sleep(0.5)

        print("扫描完成")

    except Exception as e:
        print(f"异常: {e}")
    finally:
        await driver.disconnect()


asyncio.run(triangular_wave_scan())
```

### 示例3：阶梯波扫描实验

```python
"""
阶梯波扫描实验示例

功能：演示阶梯波扫描的完整流程
"""
import asyncio
from backend.core.electromagnet_driver import ElectromagnetDriver
from backend.services.electromagnet_advanced_service import (
    ElectromagnetAdvancedService,
    StepWaveformConfig,
)


async def step_waveform_scan():
    """阶梯波扫描示例。"""
    # 1. 创建驱动器和服务
    driver = ElectromagnetDriver(
        device_id="electromagnet_1",
        config={"simulation": True, "max_current": 10.0}
    )
    service = ElectromagnetAdvancedService(driver)

    try:
        # 2. 连接设备
        if not await driver.connect():
            print("连接失败")
            return

        # 3. 配置阶梯波参数
        config = StepWaveformConfig(
            start_current=0.0,      # 起始电流：0A
            end_current=10.0,       # 结束电流：10A
            step_height=0.5,        # 阶梯高度：每步0.5A
            hold_time_ms=100,       # 保持时间：每阶梯保持100ms
            ramp_rate=0.5,          # 变化速率：0.5A/s
            bidirectional=True,     # 双向扫描（往返）
        )

        # 4. 计算阶梯数量
        steps = config.calculate_steps()
        print(f"阶梯波扫描配置:")
        print(f"  - 阶梯数量: {steps}")
        print(f"  - 阶梯高度: {config.step_height}A")
        print(f"  - 保持时间: {config.hold_time_ms}ms")
        print(f"  - 变化速率: {config.ramp_rate}A/s")
        print(f"  - 双向扫描: {config.bidirectional}")

        # 5. 执行阶梯波扫描
        def progress_callback(progress: float, current: float):
            print(f"进度: {progress*100:.1f}%, 当前电流: {current:.2f}A")

        result = await service.execute_step_waveform(
            config,
            progress_callback=progress_callback
        )

        if result:
            print("阶梯波扫描完成")
        else:
            print("阶梯波扫描失败")

    finally:
        await service.cleanup()
        await driver.disconnect()


asyncio.run(step_waveform_scan())
```

### 示例4：校准与自动拟合

```python
"""
校准与自动拟合示例

功能：演示校准点添加、自动拟合、数据导出导入
"""
import asyncio
from backend.core.electromagnet_driver import ElectromagnetDriver
from backend.services.electromagnet_advanced_service import (
    ElectromagnetAdvancedService,
    CalibrationMethod,
)


async def calibration_example():
    """校准示例。"""
    driver = ElectromagnetDriver(
        device_id="electromagnet_1",
        config={"simulation": True, "max_current": 10.0}
    )
    service = ElectromagnetAdvancedService(driver)

    try:
        await driver.connect()

        # 1. 添加校准点（模拟高斯计测量）
        calibration_data = [
            (0.0, 0.0),
            (2.0, 0.41),
            (4.0, 0.82),
            (6.0, 1.21),
            (8.0, 1.59),
            (10.0, 1.98),
        ]

        print("添加校准点:")
        for current, field in calibration_data:
            await service.add_calibration_point(current, field)
            print(f"  {current}A -> {field}T")

        # 2. 执行多项式拟合
        print("\n执行多项式拟合...")
        result = await service.auto_calibrate(
            method=CalibrationMethod.POLYNOMIAL,
            order=3
        )

        print(f"拟合结果:")
        print(f"  - 方法: {result.method.value}")
        print(f"  - 系数: {result.coefficients}")
        print(f"  - R²: {result.r_squared:.6f}")
        print(f"  - 残差均值: {result.residuals.get('mean', 0):.6f}T")
        print(f"  - 残差标准差: {result.residuals.get('std', 0):.6f}T")
        print(f"  - 最大残差: {result.residuals.get('max', 0):.6f}T")

        # 3. 验证转换精度
        print("\n验证转换精度:")
        test_currents = [1.0, 3.0, 5.0, 7.0, 9.0]
        for current in test_currents:
            field = service.current_to_field(current)
            back_current = service.field_to_current(field)
            print(f"  {current}A -> {field:.4f}T -> {back_current:.4f}A")

        # 4. 导出校准数据
        json_data = service.export_calibration()
        print(f"\n校准数据已导出 (长度: {len(json_data)} 字符)")

        # 5. 清除并重新导入
        await service.clear_calibration()
        print("校准数据已清除")

        await service.import_calibration(json_data)
        print("校准数据已重新导入")

    finally:
        await service.cleanup()
        await driver.disconnect()


asyncio.run(calibration_example())
```

### 示例5：磁场闭环控制

```python
"""
磁场闭环控制示例

功能：演示PID闭环控制实现精确磁场控制
"""
import asyncio
from backend.core.electromagnet_driver import ElectromagnetDriver
from backend.services.electromagnet_advanced_service import (
    ElectromagnetAdvancedService,
    FieldControlConfig,
)


async def field_closed_loop_control():
    """磁场闭环控制示例。"""
    driver = ElectromagnetDriver(
        device_id="electromagnet_1",
        config={"simulation": True, "max_current": 10.0}
    )
    service = ElectromagnetAdvancedService(driver)

    try:
        await driver.connect()

        # 1. 配置闭环控制参数
        config = FieldControlConfig(
            target_field=1.0,        # 目标磁场：1T
            kp=0.5,                  # 比例系数
            ki=0.1,                  # 积分系数
            kd=0.05,                 # 微分系数
            max_current=10.0,        # 最大电流限制
            tolerance=0.001,         # 稳态容差：1mT
            sample_interval_ms=50,   # 采样间隔：50ms
        )

        print("磁场闭环控制配置:")
        print(f"  - 目标磁场: {config.target_field}T")
        print(f"  - PID参数: Kp={config.kp}, Ki={config.ki}, Kd={config.kd}")
        print(f"  - 稳态容差: {config.tolerance}T")

        # 2. 启动闭环控制
        control_log = []

        def control_callback(target: float, actual: float):
            error = target - actual
            control_log.append({
                "target": target,
                "actual": actual,
                "error": error
            })
            if len(control_log) % 20 == 0:  # 每1秒打印一次
                print(f"  目标: {target:.4f}T, 实际: {actual:.4f}T, 误差: {error:.4f}T")

        print("\n启动闭环控制...")
        await service.start_field_control(config, control_callback)

        # 3. 运行一段时间
        await asyncio.sleep(5)

        # 4. 动态调整目标磁场
        print("\n调整目标磁场为 1.5T...")
        await service.set_target_field(1.5)
        await asyncio.sleep(5)

        # 5. 再次调整
        print("\n调整目标磁场为 0.5T...")
        await service.set_target_field(0.5)
        await asyncio.sleep(5)

        # 6. 停止闭环控制
        await service.stop_field_control()
        print("\n闭环控制已停止")

        # 7. 分析控制结果
        if control_log:
            errors = [log["error"] for log in control_log]
            print(f"\n控制结果分析:")
            print(f"  - 采样次数: {len(control_log)}")
            print(f"  - 平均误差: {sum(errors)/len(errors):.4f}T")
            print(f"  - 最大误差: {max(abs(e) for e in errors):.4f}T")
            print(f"  - 最终误差: {errors[-1]:.4f}T")

    finally:
        await service.cleanup()
        await driver.disconnect()


asyncio.run(field_closed_loop_control())
```

### 示例6：完整实验流程

```python
"""
完整实验流程示例

功能：演示从校准、扫描到闭环控制的完整实验流程
"""
import asyncio
from backend.core.electromagnet_driver import ElectromagnetDriver, ScanMode
from backend.services.electromagnet_advanced_service import (
    ElectromagnetAdvancedService,
    StepWaveformConfig,
    FieldControlConfig,
    CalibrationMethod,
)


async def complete_experiment():
    """完整实验流程示例。"""
    # 1. 初始化
    driver = ElectromagnetDriver(
        device_id="electromagnet_1",
        config={"simulation": True, "max_current": 10.0}
    )
    service = ElectromagnetAdvancedService(driver)

    try:
        # 2. 连接设备
        print("=" * 50)
        print("步骤1: 连接设备")
        print("=" * 50)
        if not await driver.connect():
            print("连接失败")
            return
        print("设备连接成功")

        # 3. 校准
        print("\n" + "=" * 50)
        print("步骤2: 执行校准")
        print("=" * 50)
        calibration_points = [
            (0.0, 0.0), (2.0, 0.41), (4.0, 0.82),
            (6.0, 1.21), (8.0, 1.59), (10.0, 1.98)
        ]
        for current, field in calibration_points:
            await service.add_calibration_point(current, field)

        result = await service.auto_calibrate(CalibrationMethod.POLYNOMIAL, 3)
        print(f"校准完成: R²={result.r_squared:.6f}")

        # 4. 恒流测试
        print("\n" + "=" * 50)
        print("步骤3: 恒流模式测试")
        print("=" * 50)
        await driver.set_current(5.0)
        print(f"电流设置: {driver.current_value}A")
        print(f"磁场计算: {driver.field_value}T")
        await asyncio.sleep(2)

        # 5. 三角波扫描
        print("\n" + "=" * 50)
        print("步骤4: 三角波扫描")
        print("=" * 50)
        await driver.start_scan(
            mode=ScanMode.TRIANGULAR,
            start_current=0.0,
            end_current=5.0,
            scan_rate=0.5,
            cycles=1
        )
        while driver.electromagnet_status.value == "scanning":
            print(f"扫描进度: {driver.scan_progress*100:.1f}%")
            await asyncio.sleep(0.5)
        print("三角波扫描完成")

        # 6. 阶梯波扫描
        print("\n" + "=" * 50)
        print("步骤5: 阶梯波扫描")
        print("=" * 50)
        config = StepWaveformConfig(
            start_current=0.0,
            end_current=5.0,
            step_height=0.5,
            hold_time_ms=200,
            ramp_rate=0.5,
            bidirectional=False
        )
        await service.execute_step_waveform(config)
        print(f"阶梯波扫描完成: {config.calculate_steps()} 个阶梯")

        # 7. 磁场闭环控制
        print("\n" + "=" * 50)
        print("步骤6: 磁场闭环控制")
        print("=" * 50)
        field_config = FieldControlConfig(
            target_field=1.0,
            kp=0.5,
            ki=0.1,
            kd=0.05
        )
        await service.start_field_control(field_config)
        await asyncio.sleep(3)
        print(f"闭环控制运行中，目标磁场: {field_config.target_field}T")

        # 动态调整
        await service.set_target_field(1.5)
        await asyncio.sleep(3)
        print("目标磁场调整为 1.5T")

        await service.stop_field_control()
        print("闭环控制已停止")

        # 8. 清理
        print("\n" + "=" * 50)
        print("步骤7: 清理资源")
        print("=" * 50)
        await driver.set_current(0.0)
        print("电流已归零")

    except Exception as e:
        print(f"实验异常: {e}")
    finally:
        await service.cleanup()
        await driver.disconnect()
        print("设备已断开，实验结束")


asyncio.run(complete_experiment())
```

---

## 最佳实践与故障排查

### 最佳实践

#### 1. 连接管理

```python
async def safe_control():
    """安全的连接管理模式。"""
    driver = ElectromagnetDriver("em_1", config)

    try:
        if await driver.connect():
            # 执行操作
            pass
    except Exception as e:
        logger.error(f"控制异常: {e}")
    finally:
        await driver.disconnect()
```

#### 2. 参数预验证

```python
# 执行前验证参数
valid, errors = driver.validate_scan_params(
    mode=ScanMode.TRIANGULAR,
    start_current=0.0,
    end_current=5.0,
    scan_rate=0.1,
    cycles=3
)

if not valid:
    for error in errors:
        print(f"参数错误: {error}")
    return
```

#### 3. 状态监控

```python
# 使用回调监控状态变化
driver.set_status_callback(
    lambda s: print(f"状态: {s['electromagnet_status']}")
)
driver.set_progress_callback(
    lambda p: print(f"进度: {p*100:.1f}%")
)
```

#### 4. 保护处理

```python
# 检查保护状态后再操作
if driver.electromagnet_status.value in ["overcurrent", "overtemperature"]:
    print("保护已触发，请先复位")
    return

# 执行操作
await driver.set_current(5.0)
```

### 常见问题排查

#### Q1: 扫描无法启动？

**A**: 检查设备状态和保护状态：

```python
if driver.status.value != "ready":
    print(f"设备状态异常: {driver.status.value}")

if driver.electromagnet_status.value in ["overcurrent", "overtemperature"]:
    print("保护已触发，需先复位")
```

#### Q2: 电流设置不生效？

**A**: 检查电流范围和保护状态：

```python
# 检查电流限制
print(f"最大电流限制: {driver.max_current_limit}A")

# 检查过温
if driver.current_temperature > 80:
    print("温度过高，无法设置电流")
```

#### Q3: 校准不准确？

**A**: 确保使用足够的校准点（至少2个），并覆盖工作范围：

```python
# 推荐：使用5个以上校准点
calibration_points = [
    {"current": 0.0, "field": 0.0},
    {"current": 2.0, "field": 0.4},
    {"current": 5.0, "field": 1.0},  # 工作点附近
    {"current": 8.0, "field": 1.6},
    {"current": 10.0, "field": 2.0},
]
```

#### Q4: 磁场闭环控制振荡？

**A**: 调整PID参数，减小比例系数或增大微分系数：

```python
# 振荡时减小Kp，增大Kd
config = FieldControlConfig(
    target_field=1.0,
    kp=0.3,   # 减小
    ki=0.1,
    kd=0.1,   # 增大
)
```

---

## 相关文档

- [硬件抽象层](./硬件抽象层.md)
- [温度控制](./温度控制.md)
- [后端架构](../03-系统架构/后端架构.md)

## 源代码参考

- [backend/core/electromagnet_driver.py](../../backend/core/electromagnet_driver.py)
- [backend/services/electromagnet_advanced_service.py](../../backend/services/electromagnet_advanced_service.py)
- [backend/api/electromagnet.py](../../backend/api/electromagnet.py)
- [backend/schemas/electromagnet.py](../../backend/schemas/electromagnet.py)

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|---------|
| 1.0.0 | 2024-01-01 | CAUC-SEP Team | 初始版本 |
| 1.1.0 | 2024-06-15 | CAUC-SEP Team | 添加阶梯波扫描功能 |
| 1.2.0 | 2024-12-01 | CAUC-SEP Team | 添加磁场闭环控制功能 |
| 2.0.0 | 2026-03-28 | CAUC-SEP Team | 重构文档，补充时序控制、拟合算法、安全回落逻辑、精度指标 |
