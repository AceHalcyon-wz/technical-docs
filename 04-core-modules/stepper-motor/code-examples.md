<!--
文件名: code-examples.md
路径: docs/technical-docs/04-core-modules/stepper-motor/code-examples.md
功能: 完整控制流程示例与最佳实践
作者: Tech Writer
创建日期: 2026-03-28
依赖: DM2C-RS556驱动器, MotorAdvancedService
安全约束: 所有示例包含完整的安全约束和异常处理
-->

# 代码示例

## 📌 元数据
- 文档版本：v2.2.0
- 最后更新：2026-03-28
- 检索标签：#代码示例 #最佳实践 #完整流程 #DM2C
- 关联文档：[运动控制基础](./motor-control-basics.md)、[PR路径编程](./pr-path-programming.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [概述](#概述)
- [示例1：安全运动控制流程](#示例1安全运动控制流程)
- [示例2：PR路径循环执行流程](#示例2pr路径循环执行流程)
- [示例3：回零操作完整流程](#示例3回零操作完整流程)
- [示例4：DI端口联动完整流程](#示例4di端口联动完整流程)
- [最佳实践](#最佳实践)
- [常见问题](#常见问题)

---

## 概述

本文档提供完整的控制流程示例，涵盖安全运动控制、PR路径执行、回零操作、DI联动等核心功能。所有示例包含完整的安全约束和异常处理逻辑。

### 示例列表

| 示例 | 功能 | 主要内容 |
|------|------|---------|
| 示例1 | 安全运动控制 | 连接建立、限位配置、运动执行、状态监控 |
| 示例2 | PR路径执行 | 路径配置、循环执行、进度监控 |
| 示例3 | 回零操作 | 参数配置、回零执行、状态校验 |
| 示例4 | DI端口联动 | DI配置、监控启动、信号处理 |

---

## 示例1：安全运动控制流程

```python
"""
完整运动控制流程示例
包含：连接建立、限位配置、运动执行、状态监控、异常处理
"""
import asyncio
import logging
from backend.core.dm2c_driver import LeadshineDM2C
from backend.core.hardware import DeviceStatus

logger = logging.getLogger(__name__)


async def safe_motion_control():
    """
    安全运动控制完整流程

    安全约束:
        1. 运动前必须执行限位预校验
        2. 运动过程实时监控状态字
        3. 异常时触发安全停机
        4. 所有操作包含完整日志记录
    """
    # 初始化驱动器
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

    try:
        # 1. 建立连接
        if not await dm2c.connect():
            logger.error("Failed to connect to DM2C driver")
            return False

        logger.info("DM2C driver connected successfully")

        # 2. 配置软件限位（双层保护）
        dm2c.set_soft_limits(positive_mm=100.0, negative_mm=-100.0)

        # 同步限位到驱动器
        if not await dm2c.sync_soft_limits_to_driver():
            logger.error("Failed to sync soft limits to driver")
            return False

        logger.info("Soft limits configured: [-100.0mm, 100.0mm]")

        # 3. 检查设备状态
        status_word = await dm2c.read_status_word()
        if status_word["fault"]:
            alarm_info = await dm2c.get_alarm_details(language="zh")
            logger.error(f"Device in alarm state: {alarm_info['name']}")
            # 尝试清除报警
            if not await dm2c.clear_alarm():
                logger.error("Failed to clear alarm")
                return False

        if not status_word["enabled"]:
            logger.warning("Device not enabled, please enable manually")

        # 4. 执行运动（带限位预校验）
        target_position = 50.0  # mm
        speed = 100.0  # mm/s

        # 前置限位校验
        if not dm2c.check_position_limit(target_position):
            logger.error(
                f"Target position {target_position}mm exceeds soft limits "
                f"[{dm2c.limit_config.negative_limit}mm, "
                f"{dm2c.limit_config.positive_limit}mm]"
            )
            return False

        logger.info(f"Moving to position: {target_position}mm at {speed}mm/s")

        # 执行绝对定位
        success = await dm2c.move_abs(
            position=target_position,
            speed=speed,
            accel=500.0,
            decel=500.0
        )

        if not success:
            logger.error("Failed to start motion")
            return False

        # 5. 运动过程监控
        motion_timeout = 30.0  # 秒
        start_time = asyncio.get_event_loop().time()

        while asyncio.get_event_loop().time() - start_time < motion_timeout:
            # 读取状态
            status_word = await dm2c.read_status_word()
            position_data = await dm2c.read_position()

            # 检查是否完成
            if status_word["cmd_complete"]:
                logger.info(
                    f"Motion completed, current position: "
                    f"{position_data['position_mm']}mm"
                )
                break

            # 检查是否故障
            if status_word["fault"]:
                alarm_code = await dm2c.read_alarm_code()
                logger.error(f"Motion failed with alarm: 0x{alarm_code:04X}")
                await dm2c.stop(emergency=True)
                return False

            # 输出当前位置
            logger.debug(
                f"Current position: {position_data['position_mm']}mm, "
                f"running: {status_word['running']}"
            )

            await asyncio.sleep(0.1)

        else:
            logger.error("Motion timeout")
            await dm2c.stop(emergency=True)
            return False

        # 6. 位置闭环校验
        final_position = await dm2c.read_position()
        position_error = abs(final_position["position_mm"] - target_position)

        if position_error > 0.1:  # 容差0.1mm
            logger.warning(
                f"Position deviation detected: {position_error}mm, "
                f"target: {target_position}mm, actual: {final_position['position_mm']}mm"
            )
        else:
            logger.info(f"Position verified: {final_position['position_mm']}mm")

        return True

    except Exception as e:
        logger.error(f"Motion control error: {e}", exc_info=True)
        # 异常兜底：触发急停
        await dm2c.stop(emergency=True)
        return False

    finally:
        # 断开连接
        await dm2c.disconnect()
        logger.info("DM2C driver disconnected")


# 执行示例
if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    asyncio.run(safe_motion_control())
```

---

## 示例2：PR路径循环执行流程

```python
"""
PR路径循环执行完整流程示例
包含：路径配置、循环执行、进度监控、异常处理
"""
import asyncio
import logging
from backend.core.dm2c_driver import LeadshineDM2C
from backend.services.motor_advanced_service import (
    MotorAdvancedService,
    PRPathConfig,
    PRPathSequence,
    PRPathExecutionMode
)

logger = logging.getLogger(__name__)


async def pr_path_loop_example():
    """
    PR路径循环执行示例

    安全约束:
        1. 路径参数必须通过合法性校验
        2. 循环次数限制（防止无限循环）
        3. 执行过程可随时停止
        4. 异常时触发安全停机
    """
    # 初始化
    dm2c = LeadshineDM2C(
        device_id="stepper_x",
        config={"port": "COM3", "slave_id": 1, "baudrate": 38400}
    )
    advanced_service = MotorAdvancedService(dm2c)

    try:
        # 建立连接
        if not await dm2c.connect():
            logger.error("Failed to connect")
            return False

        # 配置软件限位
        dm2c.set_soft_limits(positive_mm=100.0, negative_mm=-100.0)

        # 配置PR路径序列
        path_configs = [
            PRPathConfig(
                path_number=0,
                position=10000,  # 10000步
                velocity=500,
                accel_time=100,
                decel_time=100,
                dwell_time=100,  # 停顿100ms
                is_relative=False
            ),
            PRPathConfig(
                path_number=1,
                position=0,  # 返回原点
                velocity=500,
                accel_time=100,
                decel_time=100,
                dwell_time=100,
                is_relative=False
            ),
        ]

        # 验证路径参数
        for config in path_configs:
            if not config.validate():
                logger.error(f"Invalid path config: {config}")
                return False

        # 配置路径到驱动器
        for config in path_configs:
            success = await advanced_service.configure_pr_path(config)
            if not success:
                logger.error(f"Failed to configure path {config.path_number}")
                return False

        # 创建执行序列
        sequence = PRPathSequence(
            execution_mode=PRPathExecutionMode.LOOP,
            paths=path_configs,
            loop_count=5,  # 循环5次
            stop_on_error=True
        )

        # 定义进度回调
        def progress_callback(progress: float, path_number: int):
            logger.info(f"Progress: {progress*100:.1f}%, Path: {path_number}")

        # 执行序列
        logger.info("Starting PR path sequence execution...")
        success = await advanced_service.execute_pr_sequence(
            sequence=sequence,
            progress_callback=progress_callback
        )

        if success:
            logger.info("PR path sequence completed successfully")
        else:
            logger.error("PR path sequence failed")

        return success

    except Exception as e:
        logger.error(f"PR path execution error: {e}", exc_info=True)
        await advanced_service.stop_pr_sequence()
        return False

    finally:
        await dm2c.disconnect()


# 执行示例
if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    asyncio.run(pr_path_loop_example())
```

---

## 示例3：回零操作完整流程

```python
"""
回零操作完整流程示例
包含：参数配置、回零执行、状态校验、异常处理
"""
import asyncio
import logging
from backend.core.dm2c_driver import LeadshineDM2C
from backend.services.motor_advanced_service import (
    MotorAdvancedService,
    HomeMode
)

logger = logging.getLogger(__name__)


async def home_operation_example():
    """
    回零操作完整流程

    安全约束:
        1. 回零前检查设备状态
        2. 配置合理的回零速度
        3. 回零过程包含超时兜底
        4. 回零完成后校验状态字
    """
    # 初始化
    dm2c = LeadshineDM2C(
        device_id="stepper_x",
        config={"port": "COM3", "slave_id": 1, "baudrate": 38400}
    )
    advanced_service = MotorAdvancedService(dm2c)

    try:
        # 建立连接
        if not await dm2c.connect():
            logger.error("Failed to connect")
            return False

        # 检查设备状态
        status_word = await dm2c.read_status_word()
        if status_word["fault"]:
            logger.error("Device in alarm state, cannot home")
            return False

        # 定义回零完成回调
        def home_complete_callback(success: bool):
            if success:
                logger.info("Homing completed successfully")
            else:
                logger.error("Homing failed")

        # 执行回零
        logger.info("Starting homing operation...")
        success = await advanced_service.execute_home(
            mode=HomeMode.SINGLE_LIMIT_POSITIVE,
            speed_high=2000,  # 高速2000步/秒
            speed_low=200,    # 低速200步/秒
            direction=0,      # 正向回零
            timeout=60.0,     # 超时60秒
            complete_callback=home_complete_callback
        )

        if success:
            # 验证回零结果
            home_status = advanced_service.get_home_status()
            if home_status["completed"]:
                position = await dm2c.read_position()
                logger.info(f"Home position: {position['position_mm']}mm")
                return True
            else:
                logger.error("Homing not completed")
                return False
        else:
            logger.error("Homing operation failed")
            return False

    except Exception as e:
        logger.error(f"Home operation error: {e}", exc_info=True)
        await dm2c.stop(emergency=True)
        return False

    finally:
        await dm2c.disconnect()


# 执行示例
if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    asyncio.run(home_operation_example())
```

---

## 示例4：DI端口联动完整流程

```python
"""
DI端口联动完整流程示例
包含：DI配置、监控启动、信号处理、异常处理
"""
import asyncio
import logging
from backend.core.dm2c_driver import LeadshineDM2C
from backend.services.motor_advanced_service import (
    MotorAdvancedService,
    DITriggerConfig,
    DITriggerAction
)

logger = logging.getLogger(__name__)


async def di_trigger_example():
    """
    DI端口联动完整流程

    安全约束:
        1. 限位信号具有最高优先级
        2. 急停信号立即执行
        3. DI监控循环异常时自动重试
        4. 所有触发事件记录日志
    """
    # 初始化
    dm2c = LeadshineDM2C(
        device_id="stepper_x",
        config={"port": "COM3", "slave_id": 1, "baudrate": 38400}
    )
    advanced_service = MotorAdvancedService(dm2c)

    try:
        # 建立连接
        if not await dm2c.connect():
            logger.error("Failed to connect")
            return False

        # 配置硬件DI端口（驱动器层）
        await dm2c.configure_di(1, 0x22)  # DI1: 急停
        await dm2c.configure_di(4, 0x25)  # DI4: 正限位
        await dm2c.configure_di(5, 0x26)  # DI5: 负限位

        # 配置软件DI触发联动
        di_configs = [
            # DI2触发路径0执行
            DITriggerConfig(
                di_port=2,
                action=DITriggerAction.START_PATH,
                enabled=True,
                active_level=True,
                action_params={"path_number": 0}
            ),
            # DI3触发回零
            DITriggerConfig(
                di_port=3,
                action=DITriggerAction.HOME,
                enabled=True,
                active_level=True
            ),
            # DI6触发正向JOG
            DITriggerConfig(
                di_port=6,
                action=DITriggerAction.JOG_POSITIVE,
                enabled=True,
                active_level=True,
                action_params={"speed": 100}
            ),
        ]

        for config in di_configs:
            await advanced_service.configure_di_trigger(config)
            logger.info(f"DI{config.di_port} trigger configured: {config.action.value}")

        # 启动DI监控
        await advanced_service.start_di_monitor()
        logger.info("DI monitor started, waiting for triggers...")

        # 模拟运行一段时间
        await asyncio.sleep(60.0)

        # 停止DI监控
        await advanced_service.stop_di_monitor()
        logger.info("DI monitor stopped")

        return True

    except Exception as e:
        logger.error(f"DI trigger example error: {e}", exc_info=True)
        return False

    finally:
        await dm2c.disconnect()


# 执行示例
if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    asyncio.run(di_trigger_example())
```

---

## 最佳实践

### 1. 连接管理

```python
async def control_motor():
    dm2c = LeadshineDM2C("motor_x", {"port": "COM3"})

    try:
        if await dm2c.connect():
            # 执行操作...
            pass
    finally:
        await dm2c.disconnect()
```

### 2. 错误处理

```python
try:
    success = await dm2c.move_abs(50.0, 100.0, 500.0, 500.0)
    if not success:
        # 检查报警
        alarm_info = await dm2c.get_alarm_details()
        print(f"运动失败: {alarm_info['name']}")
except Exception as e:
    print(f"异常: {e}")
```

### 3. 状态监控

```python
# 轮询状态
while True:
    status = await dm2c.read_status()
    if status["status_word"]["fault"]:
        print(f"故障: {status['alarm_text']}")
        break
    await asyncio.sleep(0.1)
```

### 4. 安全限位

```python
# 初始化时设置限位
dm2c.set_soft_limits(positive_mm=100.0, negative_mm=-100.0)

# 运动前检查
if not dm2c.check_position_limit(target_position):
    raise ValueError(f"位置 {target_position}mm 超出限位范围")
```

---

## 常见问题

### Q1: 通信超时怎么办？

**A**: 检查通信参数是否正确，确认波特率、从站地址与驱动器设置一致：

```python
# 检查通信配置
config = await dm2c.read_communication_config()
print(config)
```

### Q2: 运动不执行？

**A**: 检查驱动器使能状态和报警状态：

```python
status = await dm2c.read_status_word()
if not status["enabled"]:
    print("驱动器未使能")
if status["fault"]:
    alarm = await dm2c.get_alarm_details()
    print(f"存在报警: {alarm['name']}")
```

### Q3: PR路径不触发？

**A**: 确认触发寄存器状态：

```python
trigger_status = await dm2c.read_trigger_status()
if not trigger_status["is_idle"]:
    print("驱动器忙碌，等待完成")
```

### Q4: 位置读取不准确？

**A**: 检查 `steps_per_mm` 参数是否正确：

```python
# 确认步数转换
print(f"每毫米步数: {dm2c.steps_per_mm}")
# 根据丝杠导程和细分设置调整
```

### Q5: 回零失败怎么办？

**A**: 检查回零参数和限位信号：

```python
# 检查回零状态
home_status = advanced_service.get_home_status()
if not home_status["completed"]:
    # 检查限位信号
    di_status = await dm2c.read_di_status()
    print(f"限位信号: DI4={di_status['di4']}, DI5={di_status['di5']}")
    # 检查报警
    alarm_code = await dm2c.read_alarm_code()
    if alarm_code != 0:
        print(f"报警代码: 0x{alarm_code:04X}")
```

---

## 相关文档

- [运动控制基础](./motor-control-basics.md) - 基础运动控制操作
- [PR路径编程](./pr-path-programming.md) - 高级路径编程
- [回零操作](./homing-operations.md) - 回零操作详解
- [DI端口联动](./di-port-logic.md) - DI信号触发逻辑

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|---------|
| v2.2.0 | 2026-03-28 | Tech Writer | 从主文档拆分，独立成文 |
