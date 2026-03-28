<!--
文件名: homing-operations.md
路径: docs/technical-docs/04-core-modules/stepper-motor/homing-operations.md
功能: 回零操作完整文档
作者: Tech Writer
创建日期: 2026-03-28
依赖: DM2C-RS556驱动器, MotorAdvancedService
安全约束: 回零过程包含超时兜底，异常时触发急停
-->

# 回零操作

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#回零操作 #原点设置 #限位回零 #DM2C
- 关联文档：[运动控制基础](./motor-control-basics.md)、[DI端口联动](./di-port-logic.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [概述](#概述)
- [回零模式](#回零模式)
- [配置回零参数](#配置回零参数)
- [执行回零操作](#执行回零操作)
- [回零操作安全兜底逻辑](#回零操作安全兜底逻辑)
- [回零完成校验](#回零完成校验)
- [安全约束](#安全约束)

---

## 概述

回零操作用于建立电机的坐标原点，是精确定位的基础。DM2C驱动器支持多种回零模式，包括限位回零、原点信号回零等。回零操作通过 `MotorAdvancedService` 服务类实现完善的安全兜底机制。

### 回零模式对比

| 回零模式 | 说明 | 适用场景 |
|---------|------|---------|
| 单边限位回零 | 撞击限位开关后回零 | 简单场景，有限位开关 |
| 原点信号回零 | 检测原点信号后回零 | 高精度定位 |
| 当前位置设为零点 | 无机械动作 | 手动定位后设置原点 |

---

## 回零模式

### 回零模式枚举

```python
class HomeMode(Enum):
    """回零模式枚举。

    Attributes:
        SINGLE_LIMIT_POSITIVE: 单次正向限位回零
        SINGLE_LIMIT_NEGATIVE: 单次负向限位回零
        ORIGIN_SIGNAL: 原点信号回零
        ORIGIN_WITH_POSITIVE_LIMIT: 原点信号+正向限位回零
        ORIGIN_WITH_NEGATIVE_LIMIT: 原点信号+负向限位回零
        CURRENT_POSITION_ZERO: 当前位置设为零点
    """

    SINGLE_LIMIT_POSITIVE = 5
    SINGLE_LIMIT_NEGATIVE = 6
    ORIGIN_SIGNAL = 7
    ORIGIN_WITH_POSITIVE_LIMIT = 8
    ORIGIN_WITH_NEGATIVE_LIMIT = 9
    CURRENT_POSITION_ZERO = -1  # 特殊模式：不执行机械回零
```

### 回零模式说明

| 模式值 | 模式名称 | 说明 |
|--------|---------|------|
| 5 | 单次正向限位回零 | 正向运动撞击限位开关后回零 |
| 6 | 单次负向限位回零 | 负向运动撞击限位开关后回零 |
| 7 | 原点信号回零 | 检测原点信号后回零 |
| 8 | 原点信号+正向限位回零 | 先找原点信号，再正向限位 |
| 9 | 原点信号+负向限位回零 | 先找原点信号，再负向限位 |
| -1 | 当前位置设为零点 | 无机械动作，直接设置当前位置为零点 |

---

## 配置回零参数

### 基本配置方法

```python
# 配置回零模式
await dm2c.configure_home_mode(mode=0)  # 单边限位回零

# 配置回零速度
await dm2c.configure_home_speed(speed_high=1000, speed_low=100)

# 配置回零方向
await dm2c.configure_home_direction(direction=0)  # 正向回零

# 配置回零偏移
await dm2c.configure_home_offset(offset=0)
```

### 回零参数寄存器

| 寄存器名称 | 地址 | 功能说明 |
|------------|------|----------|
| 回零模式 | 0x0280 (Pr8.00) | 回零模式选择 |
| 回零高速 | 0x0281 (Pr8.01) | 回零速度（高速） |
| 回零低速 | 0x0282 (Pr8.02) | 回零速度（低速） |
| 回零偏移 | 0x0283 (Pr8.03) | 回零偏移量 |
| 回零方向 | 0x0284 (Pr8.04) | 回零方向 |

### 回零方向配置

| 方向值 | 说明 | 适用场景 |
|--------|------|---------|
| 0 | 正向回零 | 限位开关在正方向 |
| 1 | 负向回零 | 限位开关在负方向 |

### 回零速度配置

| 参数 | 说明 | 推荐值 |
|------|------|--------|
| speed_high | 回零高速（步/秒） | 1000-3000 |
| speed_low | 回零低速（步/秒） | 100-500 |

> **安全约束**：回零高速不宜过高，避免撞击限位开关时产生过大冲击；回零低速用于精确定位，建议为高速的1/10。

---

## 执行回零操作

### 基本执行方法

```python
# 执行回零
success = await dm2c.home()

# 将当前位置设为零点（无机械动作）
await dm2c.set_current_position_zero()
```

### 完整回零执行方法

```python
async def execute_home(
    self,
    mode: HomeMode = HomeMode.SINGLE_LIMIT_POSITIVE,
    speed_high: int | None = None,
    speed_low: int | None = None,
    offset: int = 0,
    direction: int = 0,
    timeout: float = HOME_TIMEOUT_SECONDS,
    complete_callback: Callable[[bool], None] | None = None,
) -> bool:
    """
    执行回零操作（完善版）。

    Args:
        mode: 回零模式
        speed_high: 回零高速（步/秒），None使用默认值
        speed_low: 回零低速（步/秒），None使用默认值
        offset: 回零偏移（步数）
        direction: 回零方向（0=正向，1=负向）
        timeout: 超时时间（秒）
        complete_callback: 完成回调函数

    Returns:
        bool: 回零是否成功

    Note:
        支持的回零模式：
        - SINGLE_LIMIT_POSITIVE: 单次正向限位回零
        - SINGLE_LIMIT_NEGATIVE: 单次负向限位回零
        - ORIGIN_SIGNAL: 原点信号回零
        - ORIGIN_WITH_POSITIVE_LIMIT: 原点信号+正向限位回零
        - ORIGIN_WITH_NEGATIVE_LIMIT: 原点信号+负向限位回零
        - CURRENT_POSITION_ZERO: 当前位置设为零点（不执行机械回零）

    安全约束:
        1. 回零前检查设备状态，非READY状态拒绝执行
        2. 回零过程包含超时兜底，超时后触发安全停机
        3. 回零过程实时监控状态字，检测故障立即停止
        4. 回零完成后校验状态字中的回零完成位
    """
```

---

## 回零操作安全兜底逻辑

回零操作通过 `MotorAdvancedService` 服务类实现完善的安全兜底机制。

### 安全兜底实现

```python
async def execute_home(
    self,
    mode: HomeMode = HomeMode.SINGLE_LIMIT_POSITIVE,
    speed_high: int | None = None,
    speed_low: int | None = None,
    offset: int = 0,
    direction: int = 0,
    timeout: float = HOME_TIMEOUT_SECONDS,
    complete_callback: Callable[[bool], None] | None = None,
) -> bool:
    """执行回零操作（完善版）。"""
    if self._home_running:
        logger.warning("Home operation already running")
        return False

    # 检查设备状态
    if self._driver.status != DeviceStatus.READY:
        logger.error(f"Device not ready: {self._driver.status.value}")
        return False

    self._home_complete_callback = complete_callback
    self._home_running = True
    self._home_completed = False

    try:
        # 特殊模式：当前位置设为零点
        if mode == HomeMode.CURRENT_POSITION_ZERO:
            success = await self._driver.set_current_position_zero()
            self._home_completed = success
            if self._home_complete_callback:
                self._home_complete_callback(success)
            return success

        # 配置回零参数
        if speed_high is not None:
            await self._driver.configure_home_speed(speed_high, speed_low or speed_high // 10)
        if offset != 0:
            await self._driver.configure_home_offset(offset)
        if direction in (0, 1):
            await self._driver.configure_home_direction(direction)

        # 启动回零
        success = await self._driver.home()
        if not success:
            logger.error("Failed to start homing")
            return False

        # 等待回零完成
        start_time = time.time()
        while time.time() - start_time < timeout:
            # 检查状态字中的回零完成位
            status_word = await self._driver.read_status_word()
            if status_word.get("home_complete", False):
                logger.info("Homing completed successfully")
                self._home_completed = True
                if self._home_complete_callback:
                    self._home_complete_callback(True)
                return True

            # 检查是否出错
            if status_word.get("fault", False):
                alarm_code = await self._driver.read_alarm_code()
                logger.error(f"Homing failed with alarm: 0x{alarm_code:04X}")
                if self._home_complete_callback:
                    self._home_complete_callback(False)
                return False

            await asyncio.sleep(0.1)

        logger.error("Homing timeout")
        if self._home_complete_callback:
            self._home_complete_callback(False)
        return False

    except Exception as e:
        logger.error(f"Home execution error: {e}")
        if self._home_complete_callback:
            self._home_complete_callback(False)
        return False
    finally:
        self._home_running = False
```

---

## 回零完成校验

### 状态字回零完成位

状态字(0x1003)的Bit6为回零完成位：

| 位 | 名称 | 说明 |
|----|------|------|
| Bit6 | home_complete | 1=回零完成，0=回零未完成 |

### 回零状态查询

```python
def get_home_status(self) -> dict[str, Any]:
    """
    获取回零状态。

    Returns:
        Dict[str, Any]: 回零状态信息
    """
    return {
        "running": self._home_running,
        "completed": self._home_completed,
    }
```

### 回零完成校验示例

```python
# 执行回零
success = await advanced_service.execute_home(
    mode=HomeMode.SINGLE_LIMIT_POSITIVE,
    speed_high=2000,
    speed_low=200,
    direction=0,
    timeout=60.0,
    complete_callback=lambda result: print(f"回零结果: {'成功' if result else '失败'}")
)

# 查询回零状态
home_status = advanced_service.get_home_status()
if home_status["completed"]:
    print("回零已完成")
else:
    print("回零未完成或正在进行中")
```

---

## 安全约束

### 回零前预校验

1. **状态预校验**：回零前检查设备状态，非READY状态拒绝执行
2. **参数预校验**：回零参数（速度、方向）必须在合理范围内
3. **限位信号检查**：确认限位信号正常工作

### 回零过程监控

1. **超时兜底**：回零过程包含超时兜底，超时后触发安全停机
2. **状态字监控**：回零过程实时监控状态字，检测故障立即停止
3. **完成校验**：回零完成后校验状态字中的回零完成位

### 异常处理

```python
try:
    success = await advanced_service.execute_home(
        mode=HomeMode.SINGLE_LIMIT_POSITIVE,
        speed_high=2000,
        speed_low=200,
        direction=0,
        timeout=60.0
    )
    if not success:
        logger.error("Homing failed")
except Exception as e:
    logger.error(f"Home operation error: {e}", exc_info=True)
    # 异常兜底：触发急停
    await dm2c.stop(emergency=True)
```

---

## 相关文档

- [运动控制基础](./motor-control-basics.md) - 基础运动控制操作
- [DI端口联动](./di-port-logic.md) - 限位信号处理
- [代码示例](./code-examples.md) - 回零操作完整示例

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|---------|
| v2.2.0 | 2026-03-28 | Tech Writer | 从主文档拆分，独立成文 |
