<!--
文件名: pr-path-programming.md
路径: docs/technical-docs/04-core-modules/stepper-motor/pr-path-programming.md
功能: PR路径编程完整文档
作者: Tech Writer
创建日期: 2026-03-28
依赖: DM2C-RS556驱动器, MotorAdvancedService
安全约束: 路径参数必须通过合法性校验，循环次数限制
-->

# PR路径编程

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#PR路径编程 #路径配置 #循环执行 #条件跳转 #DM2C
- 关联文档：[运动控制基础](./motor-control-basics.md)、[DI端口联动](./di-port-logic.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [概述](#概述)
- [运动模式定义](#运动模式定义)
- [配置PR路径](#配置pr路径)
- [触发PR路径](#触发pr路径)
- [PR路径联动软件编排逻辑](#pr路径联动软件编排逻辑)
- [循环执行模式](#循环执行模式)
- [条件跳转模式](#条件跳转模式)
- [安全约束](#安全约束)

---

## 概述

DM2C 驱动器支持 16 段可编程路径（PR0-PR15），每段路径可配置独立的运动参数。PR路径编程通过 `MotorAdvancedService` 服务类实现软件层面的高级编排逻辑，支持顺序执行、循环执行、条件跳转等多种执行模式。

### 功能特性

| 功能 | 说明 |
|------|------|
| 路径配置 | 16段独立路径，每段可配置位置、速度、加减速 |
| 执行模式 | 顺序执行、循环执行、条件跳转、自定义序列 |
| 跳转控制 | 支持路径间跳转，实现复杂运动逻辑 |
| 停顿控制 | 路径间可配置停顿时间 |

---

## 运动模式定义

### 运动类型

```python
# 运动类型
PR_TYPE_NO_ACTION = 0   # 无动作
PR_TYPE_POSITION = 1    # 位置定位
PR_TYPE_VELOCITY = 2    # 速度运行
PR_TYPE_HOME = 3        # 回零
```

### 位置模式

```python
# 位置模式
PR_POS_ABSOLUTE = 0     # 绝对位置
PR_POS_RELATIVE = 1     # 相对位置
```

### 模式字位定义

```python
# 模式字位定义
# Bit0-3: TYPE - 运动类型
# Bit4: INS - 插断控制 (0=可插断, 1=屏蔽插断)
# Bit5: OVLP - 重叠功能 (0=不重叠, 1=重叠)
# Bit6: POS - 位置模式 (0=绝对位置, 1=相对位置)
# Bit8-13: JUMP_ADDR - 跳转目标路径号(0-15)
# Bit14: JUMP - 跳转使能 (0=不跳转, 1=跳转)
```

---

## 配置PR路径

### 基本配置方法

```python
# 配置路径0：绝对位置定位
await dm2c.configure_pr_path(
    path_number=0,
    mode=0x0001,          # 位置定位，绝对位置
    position=10000,        # 目标位置（步数）
    velocity=500,          # 速度（rpm）
    accel_time=100,        # 加速时间（ms）
    decel_time=100,        # 减速时间（ms）
    dwell_time=0,          # 停顿时间（ms）
)

# 配置路径1：相对位置定位
await dm2c.configure_pr_path(
    path_number=1,
    mode=0x0041,          # 位置定位，相对位置 (0x01 | 0x40)
    position=-5000,        # 相对位移（步数）
    velocity=300,
    accel_time=100,
    decel_time=100,
)

# 配置路径2：速度运行
await dm2c.configure_pr_path(
    path_number=2,
    mode=0x0002,          # 速度运行
    position=0,            # 无效
    velocity=800,          # 运行速度（rpm）
    accel_time=100,
    decel_time=100,
)
```

### 参数说明

| 参数 | 类型 | 说明 | 范围 |
|------|------|------|------|
| path_number | int | 路径编号 | 0-15 |
| mode | int | 模式字 | 见模式字定义 |
| position | int | 目标位置（步数） | -2147483648~2147483647 |
| velocity | int | 运行速度（rpm） | 1-3000 |
| accel_time | int | 加速时间（ms） | 1-65535 |
| decel_time | int | 减速时间（ms） | 1-65535 |
| dwell_time | int | 停顿时间（ms） | 0-65535 |

---

## 触发PR路径

### 基本触发方法

```python
# 触发路径0运行
await dm2c.trigger_pr_path(0)

# 读取触发状态
status = await dm2c.read_trigger_status()
print(f"状态: {status['status']}")
print(f"是否空闲: {status['is_idle']}")
```

### 触发寄存器

触发寄存器地址为 `0x6002`，写入值含义：

| 写入值 | 说明 |
|--------|------|
| 0x01P | 触发PR路径P（P=0-15） |
| 0x020 | 触发回零 |

---

## PR路径联动软件编排逻辑

PR路径联动软件编排通过 `MotorAdvancedService` 服务类实现，支持多种执行模式。

### 执行模式枚举

```python
class PRPathExecutionMode(Enum):
    """PR路径执行模式枚举。

    Attributes:
        SEQUENTIAL: 顺序执行（按路径号依次执行）
        CONDITIONAL: 条件执行（根据DI状态决定执行路径）
        LOOP: 循环执行（循环执行指定路径段）
        CUSTOM: 自定义执行（按预设的执行序列执行）
    """

    SEQUENTIAL = "sequential"
    CONDITIONAL = "conditional"
    LOOP = "loop"
    CUSTOM = "custom"
```

### 路径配置数据类

```python
@dataclass
class PRPathConfig:
    """PR路径配置数据类。

    Attributes:
        path_number: 路径编号（0-15）
        position: 目标位置（步数）
        velocity: 运行速度（rpm）
        accel_time: 加速时间（ms）
        decel_time: 减速时间（ms）
        dwell_time: 停顿时间（ms）
        is_relative: 是否为相对位置模式
        next_path: 下一条路径编号（用于跳转，-1表示顺序执行）
        jump_condition: 跳转条件（DI端口号，None表示无条件跳转）
    """

    path_number: int
    position: int
    velocity: int
    accel_time: int = 100
    decel_time: int = 100
    dwell_time: int = 0
    is_relative: bool = False
    next_path: int = -1
    jump_condition: int | None = None

    def validate(self) -> bool:
        """验证路径参数有效性。

        Returns:
            bool: 参数是否有效
        """
        if not 0 <= self.path_number < MAX_PR_PATHS:
            logger.error(f"Invalid path_number: {self.path_number}")
            return False
        if self.velocity <= 0:
            logger.error(f"Invalid velocity: {self.velocity}")
            return False
        if self.accel_time < 0 or self.decel_time < 0:
            logger.error(f"Invalid accel/decel time: {self.accel_time}/{self.decel_time}")
            return False
        if self.dwell_time < 0:
            logger.error(f"Invalid dwell_time: {self.dwell_time}")
            return False
        if self.next_path != -1 and not 0 <= self.next_path < MAX_PR_PATHS:
            logger.error(f"Invalid next_path: {self.next_path}")
            return False
        return True
```

### 执行序列配置

```python
@dataclass
class PRPathSequence:
    """PR路径执行序列数据类。

    Attributes:
        execution_mode: 执行模式
        paths: 路径配置列表
        loop_count: 循环次数（仅LOOP模式有效）
        sequence: 自定义执行序列（仅CUSTOM模式有效）
        stop_on_error: 遇错是否停止
    """

    execution_mode: PRPathExecutionMode
    paths: list[PRPathConfig] = field(default_factory=list)
    loop_count: int = 1
    sequence: list[int] = field(default_factory=list)
    stop_on_error: bool = True
```

---

## 循环执行模式

循环执行模式支持指定路径段的重复执行，适用于周期性运动场景。

### 循环执行示例

```python
from backend.services.motor_advanced_service import (
    MotorAdvancedService,
    PRPathConfig,
    PRPathSequence,
    PRPathExecutionMode
)

# 创建高级服务实例
advanced_service = MotorAdvancedService(dm2c)

# 配置循环路径序列
loop_sequence = PRPathSequence(
    execution_mode=PRPathExecutionMode.LOOP,
    paths=[
        PRPathConfig(path_number=0, position=10000, velocity=500),
        PRPathConfig(path_number=1, position=0, velocity=500),
    ],
    loop_count=10,  # 循环10次
    stop_on_error=True
)

# 先配置路径到驱动器
for path_config in loop_sequence.paths:
    await advanced_service.configure_pr_path(path_config)

# 执行循环序列
success = await advanced_service.execute_pr_sequence(
    sequence=loop_sequence,
    progress_callback=lambda progress, path_num: print(f"进度: {progress*100:.1f}%, 路径: {path_num}")
)

# 获取执行状态
status = advanced_service.get_pr_sequence_status()
print(f"运行中: {status['running']}, 进度: {status['progress']}")
```

### 循环执行内部逻辑

```python
async def _execute_pr_sequence_internal(self, sequence: PRPathSequence) -> None:
    """内部方法：执行PR路径序列。

    Args:
        sequence: 路径执行序列配置
    """
    total_paths = len(sequence.paths)
    executed_count = 0

    # 循环执行指定路径
    if sequence.execution_mode == PRPathExecutionMode.LOOP:
        loop_paths = sequence.paths
        for loop in range(sequence.loop_count):
            for path_config in loop_paths:
                if self._pr_sequence_cancelled:
                    return

                success = await self._execute_single_path(path_config)
                if not success and sequence.stop_on_error:
                    return

                executed_count += 1

    self._pr_sequence_progress = 1.0
    logger.info(f"PR sequence completed: {executed_count} paths executed")
```

### 停止循环执行

```python
# 停止正在执行的PR序列
await advanced_service.stop_pr_sequence()

# 获取执行状态
status = advanced_service.get_pr_sequence_status()
print(f"已取消: {status['cancelled']}")
```

---

## 条件跳转模式

条件跳转模式根据DI端口状态决定执行路径，实现硬件信号控制的运动逻辑。

### 条件跳转示例

```python
# 配置条件执行序列
conditional_sequence = PRPathSequence(
    execution_mode=PRPathExecutionMode.CONDITIONAL,
    paths=[
        # 路径0：无条件执行
        PRPathConfig(
            path_number=0,
            position=5000,
            velocity=300,
            jump_condition=None  # 无条件执行
        ),
        # 路径1：仅当DI2激活时执行
        PRPathConfig(
            path_number=1,
            position=10000,
            velocity=400,
            jump_condition=2  # DI2激活时执行
        ),
        # 路径2：仅当DI3激活时执行
        PRPathConfig(
            path_number=2,
            position=15000,
            velocity=400,
            jump_condition=3  # DI3激活时执行
        ),
    ],
    loop_count=1,
    stop_on_error=False
)

# 执行条件序列
success = await advanced_service.execute_pr_sequence(conditional_sequence)
```

### 条件跳转内部逻辑

```python
async def _execute_pr_sequence_internal(self, sequence: PRPathSequence) -> None:
    """内部方法：执行PR路径序列。"""
    # 条件执行（根据DI状态）
    if sequence.execution_mode == PRPathExecutionMode.CONDITIONAL:
        for loop in range(sequence.loop_count):
            for path_config in sequence.paths:
                if self._pr_sequence_cancelled:
                    return

                # 检查跳转条件
                if path_config.jump_condition is not None:
                    di_status = await self._driver.read_di_status()
                    di_key = f"di{path_config.jump_condition}"
                    if not di_status.get(di_key, False):
                        logger.debug(
                            f"DI{path_config.jump_condition} not active, "
                            f"skipping path {path_config.path_number}"
                        )
                        continue

                success = await self._execute_single_path(path_config)
                if not success and sequence.stop_on_error:
                    return
```

### 跳转目标路径配置

PR路径模式字支持配置跳转目标路径号：

```python
# 配置路径0：执行后跳转到路径5
jump_mode = 0x0001 | (5 << 8) | (1 << 14)  # 位置定位 + 跳转目标5 + 跳转使能
await dm2c.configure_pr_path(
    path_number=0,
    mode=jump_mode,
    position=10000,
    velocity=500
)
```

---

## 安全约束

### 路径参数校验

```python
# 验证路径参数
for config in path_configs:
    if not config.validate():
        logger.error(f"Invalid path config: {config}")
        return False
```

### 循环次数限制

```python
# 循环次数限制（防止无限循环）
MAX_LOOP_COUNT = 10000

if sequence.loop_count > MAX_LOOP_COUNT:
    logger.error(f"Loop count exceeds limit: {sequence.loop_count}")
    return False
```

### 执行过程监控

```python
# 执行过程可随时停止
if self._pr_sequence_cancelled:
    logger.info("PR sequence cancelled by user")
    return
```

### 异常处理

```python
try:
    success = await advanced_service.execute_pr_sequence(sequence)
    if not success:
        logger.error("PR path sequence failed")
except Exception as e:
    logger.error(f"PR path execution error: {e}", exc_info=True)
    await advanced_service.stop_pr_sequence()
```

---

## 相关文档

- [运动控制基础](./motor-control-basics.md) - 基础运动控制操作
- [DI端口联动](./di-port-logic.md) - DI信号触发逻辑
- [代码示例](./code-examples.md) - PR路径执行完整示例

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|---------|
| v2.2.0 | 2026-03-28 | Tech Writer | 从主文档拆分，独立成文 |
