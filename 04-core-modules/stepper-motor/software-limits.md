<!--
文件名: software-limits.md
路径: docs/technical-docs/04-core-modules/stepper-motor/software-limits.md
功能: 软件限位保护机制文档
作者: Tech Writer
创建日期: 2026-03-28
依赖: DM2C-RS556驱动器
安全约束: 双层限位保护，写入校验+读取校验
-->

# 软件限位

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#软件限位 #限位保护 #双层保护 #DM2C
- 关联文档：[运动控制基础](./motor-control-basics.md)、[DI端口联动](./di-port-logic.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [概述](#概述)
- [设置软件限位](#设置软件限位)
- [写入校验逻辑](#写入校验逻辑)
- [读取校验逻辑](#读取校验逻辑)
- [限位保护机制](#限位保护机制)
- [限位触发处理](#限位触发处理)
- [安全约束](#安全约束)

---

## 概述

软件限位采用双层保护机制：软件层预校验 + 驱动器层限位保护。所有运动指令在执行前必须通过软件限位预校验，确保设备安全运行。

### 双层保护架构

```
┌─────────────────────────────────────────────────────────┐
│                    运动指令下发                          │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│           第一层：软件限位预校验（软件层）               │
│  - 检查目标位置是否在限位范围内                         │
│  - 超限直接拦截，返回错误                               │
│  - 日志记录限位触发事件                                 │
└─────────────────────┬───────────────────────────────────┘
                      │ 通过
                      ▼
┌─────────────────────────────────────────────────────────┐
│           第二层：驱动器限位保护（硬件层）               │
│  - DI端口配置为限位信号（POT/NOT）                      │
│  - 触发限位时驱动器自动停止                             │
│  - 状态字中标记限位触发                                 │
└─────────────────────────────────────────────────────────┘
```

---

## 设置软件限位

### 方法1：使用便捷方法

```python
# 设置软件限位
dm2c.set_soft_limits(positive_mm=100.0, negative_mm=-100.0)
```

### 方法2：使用limit_config属性

```python
# 使用limit_config属性
dm2c.limit_config.positive_limit = 100.0
dm2c.limit_config.negative_limit = -100.0
dm2c.limit_config.enable = True
```

### 方法3：写入驱动器内部限位

```python
# 写入驱动器内部限位
await dm2c.write_driver_soft_limits(
    positive_limit_mm=100.0,
    negative_limit_mm=-100.0
)
```

### 限位配置数据类

```python
@dataclass
class LimitConfig:
    """限位配置数据类。

    Attributes:
        positive_limit: 正向限位（毫米）
        negative_limit: 负向限位（毫米）
        enable: 是否启用限位保护
    """

    positive_limit: float = 100.0
    negative_limit: float = -100.0
    enable: bool = True
```

---

## 写入校验逻辑

写入校验确保限位参数正确写入驱动器寄存器。

### 写入校验流程

```python
async def write_driver_soft_limits(
    self,
    positive_limit_mm: float,
    negative_limit_mm: float
) -> bool:
    """
    写入驱动器软件限位（带校验）。

    Args:
        positive_limit_mm: 正向限位（毫米）
        negative_limit_mm: 负向限位（毫米）

    Returns:
        bool: 写入是否成功

    安全约束:
        1. 写入后立即读取校验，确保参数生效
        2. 校验失败时触发安全告警，拒绝运动指令
        3. 限位参数保存到EEPROM，断电不丢失
    """
    # 转换为步数
    positive_steps = mm_to_steps(positive_limit_mm, self.steps_per_mm)
    negative_steps = mm_to_steps(negative_limit_mm, self.steps_per_mm)

    # 写入正向限位寄存器
    success1 = await self._write_register(REG_SOFT_LIMIT_POSITIVE, positive_steps)
    # 写入负向限位寄存器
    success2 = await self._write_register(REG_SOFT_LIMIT_NEGATIVE, negative_steps)

    if not (success1 and success2):
        logger.error("Failed to write soft limits")
        return False

    # 写入校验：读取并比对
    read_positive = await self._read_register(REG_SOFT_LIMIT_POSITIVE)
    read_negative = await self._read_register(REG_SOFT_LIMIT_NEGATIVE)

    if read_positive != positive_steps or read_negative != negative_steps:
        logger.error(
            f"Soft limit verification failed: "
            f"expected ({positive_steps}, {negative_steps}), "
            f"got ({read_positive}, {read_negative})"
        )
        return False

    logger.info(f"Soft limits verified: [{negative_limit_mm}mm, {positive_limit_mm}mm]")
    return True
```

### 写入校验步骤

1. **参数转换**：将毫米单位转换为步数
2. **写入寄存器**：写入正向和负向限位寄存器
3. **读取校验**：读取寄存器值并比对
4. **结果返回**：校验通过返回成功，否则返回失败

---

## 读取校验逻辑

读取校验确保运动前限位参数已正确配置。

### 运动前预校验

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

### 公开检查方法

```python
def check_position_limit(self, position_mm: float) -> bool:
    """
    公开方法：检查位置是否在限位范围内。

    Args:
        position_mm: 目标位置（毫米）

    Returns:
        bool: 是否在限位范围内
    """
    return self._check_position_in_limits(position_mm)
```

---

## 限位保护机制

### 双层保护架构

| 保护层 | 实现方式 | 触发条件 | 响应动作 |
|--------|---------|---------|---------|
| 软件层 | 代码预校验 | 目标位置超限 | 拦截运动指令，返回错误 |
| 硬件层 | 驱动器DI配置 | 限位信号触发 | 驱动器自动停止 |

### 软件层保护

```python
# 运动前检查
if not dm2c.check_position_limit(target_position):
    raise ValueError(f"位置 {target_position}mm 超出限位范围")
```

### 硬件层保护

```python
# 配置DI端口为限位信号
await dm2c.configure_di(4, 0x25)  # DI4: 正向限位（POT）
await dm2c.configure_di(5, 0x26)  # DI5: 负向限位（NOT）
```

---

## 限位触发处理

### 限位触发流程

```
┌─────────────────────────────────────────────────────────┐
│           限位信号触发（DI4/DI5）                        │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│           驱动器硬件层处理                               │
│  - 立即停止电机运动                                     │
│  - 状态字中标记限位触发                                 │
│  - DO端口输出限位信号（可选）                           │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│           软件层处理                                     │
│  - DI监控循环检测到限位信号                             │
│  - 触发急停动作                                         │
│  - 锁止设备状态                                         │
│  - 记录限位触发日志                                     │
└─────────────────────────────────────────────────────────┘
```

### 限位触发处理方法

```python
async def handle_limit_triggered(self, limit_type: str) -> None:
    """
    处理限位触发事件。

    Args:
        limit_type: 限位类型 ("positive" 或 "negative")

    安全约束:
        1. 限位触发后立即停止当前运动
        2. 锁止设备状态，禁止继续向触发方向运动
        3. 记录限位触发日志，包含位置、时间、触发原因
    """
    logger.warning(
        f"Soft limit triggered: {limit_type}, "
        f"position={await self.read_position()}"
    )

    # 立即停止运动
    await self.stop(emergency=True)

    # 锁止设备状态
    self.status = DeviceStatus.ERROR
    self._limit_triggered = limit_type
```

---

## 安全约束

### 限位预校验

1. **运动前校验**：所有运动指令必须先检查目标位置是否在软件限位范围内
2. **参数校验**：限位参数必须在合理范围内（负限位 < 正限位）
3. **状态校验**：限位触发后禁止继续向触发方向运动

### 写入校验

1. **写入后校验**：限位参数写入后立即读取校验
2. **校验失败处理**：校验失败时触发安全告警，拒绝运动指令
3. **持久化保存**：限位参数保存到EEPROM，断电不丢失

### 限位触发处理

1. **立即停止**：限位触发后立即停止当前运动
2. **状态锁止**：设备进入ERROR状态，需手动复位
3. **日志记录**：记录限位触发事件，包含位置、时间、触发原因

---

## 相关文档

- [运动控制基础](./motor-control-basics.md) - 基础运动控制操作
- [DI端口联动](./di-port-logic.md) - 限位信号处理
- [代码示例](./code-examples.md) - 安全运动控制示例

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|---------|
| v2.2.0 | 2026-03-28 | Tech Writer | 从主文档拆分，独立成文 |
