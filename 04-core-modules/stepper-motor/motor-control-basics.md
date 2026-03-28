<!--
文件名: motor-control-basics.md
路径: docs/technical-docs/04-core-modules/stepper-motor/motor-control-basics.md
功能: 步进电机运动控制基础操作文档
作者: Tech Writer
创建日期: 2026-03-28
依赖: DM2C-RS556驱动器, Modbus RTU协议
安全约束: 所有运动指令必须先执行软件限位预校验
-->

# 运动控制基础

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#运动控制 #绝对定位 #相对定位 #JOG点动 #DM2C
- 关联文档：[软件限位](./software-limits.md)、[PR路径编程](./pr-path-programming.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [概述](#概述)
- [核心类设计](#核心类设计)
- [绝对位置定位](#绝对位置定位)
- [相对位置定位](#相对位置定位)
- [JOG点动模式](#jog点动模式)
- [停止运动](#停止运动)
- [状态读取](#状态读取)
- [安全约束](#安全约束)

---

## 概述

运动控制是步进电机控制模块的核心功能，提供绝对定位、相对定位、JOG点动等基础运动模式。所有运动指令在执行前必须通过软件限位预校验，确保设备安全运行。

### 运动模式对比

| 运动模式 | 说明 | 适用场景 |
|---------|------|---------|
| 绝对定位 | 移动到指定坐标位置 | 精确定位、点位控制 |
| 相对定位 | 从当前位置移动指定距离 | 增量运动、调整位置 |
| JOG点动 | 持续运动直到手动停止 | 调试、手动定位 |

---

## 核心类设计

### LeadshineDM2C 类

```python
class LeadshineDM2C(AbstractStepper):
    """
    雷赛DM2C步进驱动器实现

    寄存器地址（根据DM2C手册V1.8）：
    - 0x1801: 控制字
    - 0x1003: 状态字
    - 0x6002: 触发寄存器
    - 0x602A/0x602B: 目标位置（高/低字）
    - 0x602C/0x602D: 实际位置（高/低字）
    - 0x2203: 报警代码
    - 0x6200+: PR路径配置
    """

    def __init__(self, device_id: str, config: dict[str, Any]):
        """
        初始化DM2C驱动器

        Args:
            device_id: 设备标识
            config: 配置字典
                - port: 串口号 (默认 "COM1")
                - slave_id: 从站地址 (默认 1)
                - baudrate: 波特率 (默认 38400)
                - steps_per_mm: 每毫米步数 (默认 1600)
                - serial_mode: 串口模式 ("rs485" 或 "rs232")
        """
```

### 初始化示例

```python
from backend.core.dm2c_driver import LeadshineDM2C

# RS485模式配置
dm2c = LeadshineDM2C(
    device_id="stepper_x",
    config={
        "port": "COM3",
        "slave_id": 1,
        "baudrate": 38400,
        "steps_per_mm": 1600,
        "serial_mode": "rs485"
    }
)

# RS232模式配置
dm2c_rs232 = LeadshineDM2C(
    device_id="stepper_y",
    config={
        "port": "COM4",
        "serial_mode": "rs232"
    }
)
```

---

## 绝对位置定位

绝对定位将电机移动到指定的坐标位置，目标位置为相对于零点的绝对坐标。

### 基本用法

```python
# 移动到绝对位置 50mm
success = await dm2c.move_abs(
    position=50.0,    # 目标位置（毫米）
    speed=100.0,      # 速度（毫米/秒）
    accel=500.0,      # 加速度（毫米/秒²）
    decel=500.0       # 减速度（毫米/秒²）
)
```

### 带限位校验的绝对定位

```python
async def move_abs(
    self,
    position: float,
    speed: float,
    accel: float,
    decel: float,
    ignore_limits: bool = False
) -> bool:
    """
    执行绝对定位运动（带限位校验）。

    Args:
        position: 目标位置（毫米）
        speed: 运动速度（毫米/秒）
        accel: 加速度（毫米/秒²）
        decel: 减速度（毫米/秒²）
        ignore_limits: 是否忽略限位校验（仅急停复位后可用）

    Returns:
        bool: 运动是否成功启动

    安全约束:
        1. 运动前必须执行限位预校验
        2. 目标位置超出限位范围直接拦截
        3. ignore_limits参数仅用于急停复位后的安全恢复
    """
    # 前置安全校验：拦截超限位请求，避免机械撞机
    if not ignore_limits and self.limit_config.enable:
        if not self._check_position_in_limits(position):
            logger.error(
                f"Target position {position}mm exceeds soft limits "
                f"[{self.limit_config.negative_limit}mm, "
                f"{self.limit_config.positive_limit}mm]"
            )
            return False

    # 执行运动...
    position_steps = mm_to_steps(position, self.steps_per_mm)
    # ...
```

### 参数说明

| 参数 | 类型 | 说明 | 推荐范围 |
|------|------|------|---------|
| position | float | 目标位置（毫米） | 限位范围内 |
| speed | float | 运动速度（毫米/秒） | 10-500 |
| accel | float | 加速度（毫米/秒²） | 100-2000 |
| decel | float | 减速度（毫米/秒²） | 100-2000 |
| ignore_limits | bool | 是否忽略限位校验 | 仅急停恢复时使用 |

---

## 相对位置定位

相对定位从当前位置移动指定的距离，正值为正向移动，负值为负向移动。

### 基本用法

```python
# 相对移动 10mm
success = await dm2c.move_rel(
    distance=10.0,    # 相对距离（毫米）
    speed=100.0,
    accel=500.0,
    decel=500.0
)

# 负向移动 5mm
success = await dm2c.move_rel(
    distance=-5.0,
    speed=100.0,
    accel=500.0,
    decel=500.0
)
```

### 相对定位安全校验

```python
async def move_rel(
    self,
    distance: float,
    speed: float,
    accel: float,
    decel: float,
    ignore_limits: bool = False
) -> bool:
    """
    执行相对定位运动（带限位校验）。

    Args:
        distance: 相对移动距离（毫米），正值正向，负值负向
        speed: 运动速度（毫米/秒）
        accel: 加速度（毫米/秒²）
        decel: 减速度（毫米/秒²）
        ignore_limits: 是否忽略限位校验

    Returns:
        bool: 运动是否成功启动

    安全约束:
        1. 计算目标位置后执行限位预校验
        2. 目标位置超出限位范围直接拦截
    """
    # 获取当前位置
    current_position = await self.read_position()
    target_position = current_position["position_mm"] + distance

    # 限位预校验
    if not ignore_limits and self.limit_config.enable:
        if not self._check_position_in_limits(target_position):
            logger.error(
                f"Target position {target_position}mm exceeds soft limits"
            )
            return False

    # 执行运动...
```

---

## JOG点动模式

JOG点动模式用于手动调试和定位，电机持续运动直到手动停止。

### 基本用法

```python
# 启动正向JOG
await dm2c.jog(direction=1, speed=50.0)  # 正方向，50mm/s

# 启动负向JOG
await dm2c.jog(direction=-1, speed=50.0)  # 负方向，50mm/s

# 停止JOG
await dm2c.jog_stop()
```

### JOG参数配置

```python
# 设置JOG速度
await dm2c.set_jog_speed(100.0)  # 100mm/s

# 设置JOG加减速
await dm2c.set_jog_acceleration(accel_time=200, decel_time=200)
```

### JOG参数寄存器

| 寄存器名称 | 地址 | 功能说明 |
|------------|------|----------|
| JOG速度 | 0x01E1 (Pr6.00) | JOG速度（步/秒） |
| JOG加速时间 | 0x01E7 (Pr6.03) | JOG加速时间（ms） |
| JOG减速时间 | 0x01E8 (Pr6.04) | JOG减速时间（ms） |

### JOG方向说明

| 方向值 | 说明 |
|--------|------|
| 1 | 正向JOG |
| -1 | 负向JOG |

---

## 停止运动

### 正常停止与紧急停止

```python
# 正常停止（减速停止）
await dm2c.stop(emergency=False)

# 紧急停止（立即停止）
await dm2c.stop(emergency=True)
```

### 停止模式对比

| 停止模式 | 说明 | 适用场景 |
|---------|------|---------|
| 正常停止 | 按设定减速度减速停止 | 正常操作结束 |
| 紧急停止 | 立即停止，最大减速度 | 紧急情况、安全保护 |

### 急停安全约束

```python
async def stop(self, emergency: bool = False) -> bool:
    """
    停止电机运动。

    Args:
        emergency: 是否为紧急停止

    Returns:
        bool: 停止是否成功

    安全约束:
        1. 急停指令跳过通信队列，优先执行
        2. 急停后设备进入EMERGENCY_STOP状态
        3. 急停后需手动复位才能继续运动
    """
    if emergency:
        # 急停指令优先写入，跳过通信队列等待
        return await self._write_register(REG_CONTROL_WORD, 0x0008, priority=0)
    else:
        # 正常停止
        return await self._write_register(REG_CONTROL_WORD, 0x0004)
```

---

## 状态读取

### 读取位置

```python
position = await dm2c.read_position()
print(f"位置: {position['position_mm']}mm")
print(f"步数: {position['position_steps']}")
```

### 读取状态字

```python
status_word = await dm2c.read_status_word()
print(f"故障: {status_word['fault']}")
print(f"使能: {status_word['enabled']}")
print(f"运行中: {status_word['running']}")
print(f"指令完成: {status_word['cmd_complete']}")
print(f"路径完成: {status_word['path_complete']}")
print(f"回零完成: {status_word['home_complete']}")
```

### 状态字位定义

| 位 | 名称 | 说明 |
|----|------|------|
| Bit0 | ready | 准备就绪 |
| Bit1 | enabled | 使能状态 |
| Bit2 | running | 运行中 |
| Bit3 | fault | 故障状态 |
| Bit4 | cmd_complete | 指令完成 |
| Bit5 | path_complete | 路径完成 |
| Bit6 | home_complete | 回零完成 |

### 读取完整状态

```python
status = await dm2c.read_status()
# 返回:
# {
#     "device_id": "stepper_x",
#     "status": "ready",
#     "position_steps": 0,
#     "position_mm": 0.0,
#     "alarm_code": 0,
#     "alarm_text": "无报警",
#     "alarm_info": {...},
#     "status_word": {...},
#     "limit_positive": 100.0,
#     "limit_negative": -100.0,
#     "connected": True
# }
```

---

## 安全约束

### 运动前预校验

1. **限位预校验**：所有运动指令必须先检查目标位置是否在软件限位范围内
2. **状态预校验**：运动前检查设备状态，非READY状态拒绝执行
3. **参数预校验**：运动参数（速度、加速度）必须在合理范围内

### 限位范围检查

```python
def _check_position_in_limits(self, position_mm: float) -> bool:
    """
    检查位置是否在限位范围内。

    Args:
        position_mm: 目标位置（毫米）

    Returns:
        bool: 是否在限位范围内
    """
    if not self.limit_config.enable:
        return True

    return (
        self.limit_config.negative_limit <= position_mm <= self.limit_config.positive_limit
    )
```

### 异常处理

```python
try:
    success = await dm2c.move_abs(50.0, 100.0, 500.0, 500.0)
    if not success:
        # 检查报警
        alarm_info = await dm2c.get_alarm_details()
        print(f"运动失败: {alarm_info['name']}")
except Exception as e:
    print(f"异常: {e}")
    # 异常兜底：触发急停
    await dm2c.stop(emergency=True)
```

---

## 相关文档

- [软件限位](./software-limits.md) - 限位保护机制详解
- [PR路径编程](./pr-path-programming.md) - 高级路径编程
- [代码示例](./code-examples.md) - 完整控制流程示例

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|---------|
| v2.2.0 | 2026-03-28 | Tech Writer | 从主文档拆分，独立成文 |
