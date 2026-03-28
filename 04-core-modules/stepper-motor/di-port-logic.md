<!--
文件名: di-port-logic.md
路径: docs/technical-docs/04-core-modules/stepper-motor/di-port-logic.md
功能: DI端口联动逻辑文档
作者: Tech Writer
创建日期: 2026-03-28
依赖: DM2C-RS556驱动器, MotorAdvancedService
安全约束: 限位信号具有最高优先级，触发急停
-->

# DI端口联动逻辑

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#DI端口 #DI联动 #限位信号 #DM2C
- 关联文档：[软件限位](./software-limits.md)、[PR路径编程](./pr-path-programming.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [概述](#概述)
- [DI功能代码](#di功能代码)
- [DI信号触发运动](#di信号触发运动)
- [限位信号处理](#限位信号处理)
- [软件模拟DI功能](#软件模拟di功能)
- [安全约束](#安全约束)

---

## 概述

DI端口联动通过 `MotorAdvancedService` 服务类实现软件层面的触发逻辑，支持DI信号触发预设动作，包括急停、路径执行、回零、JOG等。限位信号具有最高优先级，触发时立即执行急停。

### DI端口功能

| 功能 | 说明 | 优先级 |
|------|------|--------|
| 急停 | 立即停止所有运动 | 最高 |
| 限位信号 | 正/负向限位保护 | 最高 |
| 路径触发 | 触发指定PR路径执行 | 普通 |
| 回零触发 | 触发回零操作 | 普通 |
| JOG控制 | 正/负向点动控制 | 普通 |

---

## DI功能代码

### DI功能代码映射

| 代码 | 功能 | 说明 |
|------|------|------|
| 0x00 | 无效输入 | 禁用端口 |
| 0x07 | 报警清除 | 触发时清除报警 |
| 0x08 | 使能 | 触发时使能驱动器 |
| 0x20 | 触发命令(CTRG) | 触发PR路径 |
| 0x21 | 回零触发(HOME) | 触发回零 |
| 0x22 | 强制急停(STP) | 紧急停止 |
| 0x23 | 正向JOG(PJOG) | 正向点动 |
| 0x24 | 反向JOG(NJOG) | 反向点动 |
| 0x25 | 正向限位(POT) | 正向限位信号 |
| 0x26 | 反向限位(NOT) | 负向限位信号 |
| 0x27 | 原点信号(ORG) | 原点信号 |

### 常开/常闭配置

```python
# 常开触点：直接使用功能代码
await dm2c.configure_di(1, 0x08)  # DI1: 使能（常开）

# 常闭触点：功能代码 + 0x80
await dm2c.configure_di(1, 0x88)  # DI1: 使能（常闭）
```

---

## DI信号触发运动

DI端口联动通过 `MotorAdvancedService` 服务类实现软件层面的触发逻辑。

### DI触发配置数据类

```python
@dataclass
class DITriggerConfig:
    """DI触发配置数据类。

    Attributes:
        di_port: DI端口号（1-7）
        action: 触发动作
        enabled: 是否启用
        active_level: 触发电平（True=高电平触发，False=低电平触发）
        action_params: 动作参数（如路径号、速度等）
    """

    di_port: int
    action: DITriggerAction
    enabled: bool = True
    active_level: bool = True
    action_params: dict[str, Any] = field(default_factory=dict)
```

### DI触发动作枚举

```python
class DITriggerAction(Enum):
    """DI触发动作枚举。

    Attributes:
        START_PATH: 触发指定PR路径执行
        EMERGENCY_STOP: 触发急停
        HOME: 触发回零
        JOG_POSITIVE: 触发正向JOG
        JOG_NEGATIVE: 触发负向JOG
        PAUSE_PROGRAM: 暂停程序执行
        RESUME_PROGRAM: 恢复程序执行
    """

    START_PATH = "start_path"
    EMERGENCY_STOP = "emergency_stop"
    HOME = "home"
    JOG_POSITIVE = "jog_positive"
    JOG_NEGATIVE = "jog_negative"
    PAUSE_PROGRAM = "pause_program"
    RESUME_PROGRAM = "resume_program"
```

### 配置DI触发联动

```python
# 配置DI1触发急停
di_config_emergency = DITriggerConfig(
    di_port=1,
    action=DITriggerAction.EMERGENCY_STOP,
    enabled=True,
    active_level=True  # 高电平触发
)
await advanced_service.configure_di_trigger(di_config_emergency)

# 配置DI2触发路径0执行
di_config_path = DITriggerConfig(
    di_port=2,
    action=DITriggerAction.START_PATH,
    enabled=True,
    active_level=True,
    action_params={"path_number": 0}
)
await advanced_service.configure_di_trigger(di_config_path)

# 配置DI3触发回零
di_config_home = DITriggerConfig(
    di_port=3,
    action=DITriggerAction.HOME,
    enabled=True,
    active_level=True
)
await advanced_service.configure_di_trigger(di_config_home)
```

### 启动DI监控

```python
# 启动DI端口监控
await advanced_service.start_di_monitor()

# 停止DI端口监控
await advanced_service.stop_di_monitor()
```

### DI监控循环逻辑

```python
async def _di_monitor_loop(self) -> None:
    """DI端口监控循环。"""
    last_di_states: dict[str, bool] = {}

    while self._di_monitor_enabled:
        try:
            # 读取DI状态
            di_status = await self._driver.read_di_status()

            # 检查每个配置的DI端口
            for di_port, config in self._di_trigger_configs.items():
                if not config.enabled:
                    continue

                di_key = f"di{di_port}"
                current_state = di_status.get(di_key, False)
                last_state = last_di_states.get(di_key, False)

                # 检测触发条件（上升沿或下降沿）
                triggered = False
                if config.active_level and current_state and not last_state:
                    triggered = True  # 高电平触发（上升沿）
                elif not config.active_level and not current_state and last_state:
                    triggered = True  # 低电平触发（下降沿）

                if triggered:
                    logger.info(f"DI{di_port} triggered, executing action: {config.action.value}")
                    await self._execute_di_action(config)

                last_di_states[di_key] = current_state

            await asyncio.sleep(0.05)  # 50ms轮询间隔

        except asyncio.CancelledError:
            break
        except Exception as e:
            logger.error(f"DI monitor loop error: {e}")
            await asyncio.sleep(1.0)
```

---

## 限位信号处理

限位信号具有最高优先级，触发时立即执行急停。

### 限位信号配置

```python
# 配置DI4为正向限位信号
await dm2c.configure_di(4, 0x25)  # POT功能代码

# 配置DI5为负向限位信号
await dm2c.configure_di(5, 0x26)  # NOT功能代码
```

### 限位信号触发流程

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

### 限位信号优先级

限位信号具有最高优先级，优先于其他DI触发动作执行：

1. **硬件层**：驱动器立即停止电机
2. **软件层**：DI监控检测到限位信号，触发急停
3. **状态锁止**：设备进入ERROR状态

---

## 软件模拟DI功能

软件模拟DI功能允许通过API调用触发DI动作，无需物理DI信号。

### 软件触发示例

```python
# 软件触发急停
await advanced_service._execute_di_action(
    DITriggerConfig(
        di_port=0,  # 软件触发时端口号无效
        action=DITriggerAction.EMERGENCY_STOP
    )
)

# 软件触发路径执行
await advanced_service._execute_di_action(
    DITriggerConfig(
        di_port=0,
        action=DITriggerAction.START_PATH,
        action_params={"path_number": 5}
    )
)
```

### DI动作执行逻辑

```python
async def _execute_di_action(self, config: DITriggerConfig) -> bool:
    """
    执行DI触发动作。

    Args:
        config: DI触发配置

    Returns:
        bool: 执行是否成功
    """
    try:
        if config.action == DITriggerAction.EMERGENCY_STOP:
            return await self._driver.stop(emergency=True)

        elif config.action == DITriggerAction.HOME:
            return await self.execute_home()

        elif config.action == DITriggerAction.START_PATH:
            path_number = config.action_params.get("path_number", 0)
            return await self._driver.trigger_pr_path(path_number)

        elif config.action == DITriggerAction.JOG_POSITIVE:
            speed = config.action_params.get("speed", 100)
            return await self._driver.jog(direction=1, speed=speed)

        elif config.action == DITriggerAction.JOG_NEGATIVE:
            speed = config.action_params.get("speed", 100)
            return await self._driver.jog(direction=-1, speed=speed)

        elif config.action == DITriggerAction.PAUSE_PROGRAM:
            return await self.stop_pr_sequence()

        else:
            logger.warning(f"Unknown DI action: {config.action}")
            return False

    except Exception as e:
        logger.error(f"Execute DI action error: {e}")
        return False
```

---

## 安全约束

### 限位信号优先级

1. **最高优先级**：限位信号具有最高优先级，优先于其他DI触发动作
2. **立即执行**：限位信号触发后立即执行急停
3. **状态锁止**：限位触发后设备进入ERROR状态

### DI监控异常处理

1. **自动重试**：DI监控循环异常时自动重试
2. **日志记录**：所有触发事件记录日志
3. **异常兜底**：异常时触发安全停机

### 配置校验

1. **端口校验**：DI端口号必须在有效范围内（1-7）
2. **参数校验**：动作参数必须合法（如路径号0-15）
3. **冲突检测**：检测多个DI端口配置相同功能

---

## 相关文档

- [软件限位](./software-limits.md) - 限位保护机制详解
- [PR路径编程](./pr-path-programming.md) - 路径触发逻辑
- [代码示例](./code-examples.md) - DI联动完整示例

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|---------|
| v2.2.0 | 2026-03-28 | Tech Writer | 从主文档拆分，独立成文 |
