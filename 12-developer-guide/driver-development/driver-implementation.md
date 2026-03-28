# 驱动实现指南

<!--
文件名: driver-implementation.md
路径: docs/technical-docs/12-developer-guide/driver-development/driver-implementation.md
功能: 驱动实现细节，包含代码示例、最佳实践、测试方法
作者: Tech Writer Agent
创建日期: 2026-03-28
版本: v1.0.0
-->

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#驱动实现 #电机驱动 #电磁铁驱动 #Modbus通信 #安全机制
- 关联模块：电机驱动、电磁铁驱动、采集卡驱动、仪器驱动
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

**版本**: v1.0.0
**更新日期**: 2026-03-28
**所属模块**: [驱动开发指南](./README.md)

---

## 目录

- [实现规范](#实现规范)
- [电机驱动实现](#电机驱动实现)
- [电磁铁驱动实现](#电磁铁驱动实现)
- [采集卡驱动实现](#采集卡驱动实现)
- [测试与调试](#测试与调试)

---

## 实现规范

### 代码规范

| 规范项 | 要求 |
|--------|------|
| 命名规范 | 类名使用 **PascalCase**，方法名使用 **snake_case** |
| 类型注解 | 所有公共方法必须添加类型注解 |
| 文档字符串 | 使用三引号文档字符串，包含功能说明、参数、返回值 |
| 异常处理 | 所有硬件通信必须包含异常捕获和兜底逻辑 |
| 日志记录 | 关键操作、异常、状态变更必须记录日志 |

### 文件头注释模板

```python
"""
文件名: motor_driver.py
路径: backend/drivers/motor_driver.py
功能: 步进电机驱动实现，支持雷赛DM2C系列驱动器
作者: Agent
创建日期: 2026-03-28
依赖: pymodbus 3.5+, backend.core.modbus_client
安全约束: 所有运动指令必须先执行软件限位预校验
"""
```

---

## 电机驱动实现

### 雷赛DM2C驱动器

#### 寄存器映射

| 寄存器地址 | 名称 | 数据类型 | 读/写 | 说明 |
|------------|------|----------|-------|------|
| **0x0000** | 控制字 | UINT16 | R/W | 启动/停止/急停控制 |
| **0x0001** | 运动模式 | UINT16 | R/W | 0:相对 1:绝对 2:JOG |
| **0x0002** | 目标位置低位 | UINT16 | R/W | 目标位置低16位 |
| **0x0003** | 目标位置高位 | UINT16 | R/W | 目标位置高16位 |
| **0x0004** | 运动速度 | UINT16 | R/W | 速度值（脉冲/秒） |
| **0x0005** | 状态字 | UINT16 | R | 运行状态 |
| **0x0006** | 实际位置低位 | UINT16 | R | 实际位置低16位 |
| **0x0007** | 实际位置高位 | UINT16 | R | 实际位置高16位 |
| **0x0008** | 报警代码 | UINT16 | R | 报警代码 |

#### 驱动实现

```python
"""
文件名: backend/drivers/motor_driver.py
功能: 步进电机驱动实现
"""

from typing import Dict, Any, Optional
from enum import IntEnum
import threading

from backend.drivers.base_driver import BaseDevice, DeviceStatus
from backend.core.modbus_client import ModbusClient
from backend.core.safety_guard import SafetyGuard, safety_check
import logging


class MotorControlWord(IntEnum):
    """**电机控制字枚举**。"""
    STOP = 0x0000
    START = 0x0001
    EMERGENCY_STOP = 0x0002
    RESET_ALARM = 0x0003
    JOG_POSITIVE = 0x0004
    JOG_NEGATIVE = 0x0005


class MotorMode(IntEnum):
    """电机运动模式枚举。"""
    RELATIVE = 0
    ABSOLUTE = 1
    JOG = 2


class MotorStatusBit(IntEnum):
    """电机状态位枚举。"""
    READY = 0x0001
    RUNNING = 0x0002
    ALARM = 0x0004
    LIMIT_POSITIVE = 0x0008
    LIMIT_NEGATIVE = 0x0010


class MotorDriver(BaseDevice):
    """
    **步进电机驱动类**。

    支持雷赛DM2C系列驱动器，提供位置控制、速度控制、JOG控制功能。
    所有运动指令包含软件限位校验和异常兜底机制。
    """

    # ============== 设备常量 ==============
    DEVICE_TYPE = "motor"

    # 寄存器地址
    REG_CONTROL_WORD = 0x0000
    REG_MOTION_MODE = 0x0001
    REG_TARGET_POS_L = 0x0002
    REG_TARGET_POS_H = 0x0003
    REG_VELOCITY = 0x0004
    REG_STATUS_WORD = 0x0005
    REG_ACTUAL_POS_L = 0x0006
    REG_ACTUAL_POS_H = 0x0007
    REG_ALARM_CODE = 0x0008

    # 软件限位默认值
    DEFAULT_MIN_POSITION = -50000
    DEFAULT_MAX_POSITION = 50000
    DEFAULT_MAX_SPEED = 5000

    def __init__(self, device_id: str, config: Dict[str, Any]):
        """
        初始化电机驱动。

        Args:
            device_id: 设备唯一标识
            config: 设备配置参数
                - port: 串口路径
                - baudrate: 波特率
                - unit_id: Modbus从站地址
                - min_position: 软件限位最小值
                - max_position: 软件限位最大值
                - max_speed: 最大速度
        """
        super().__init__(device_id, config)

        # Modbus客户端
        self._modbus_client: Optional[ModbusClient] = None

        # 软件限位
        self._min_position = config.get("min_position", self.DEFAULT_MIN_POSITION)
        self._max_position = config.get("max_position", self.DEFAULT_MAX_POSITION)
        self._max_speed = config.get("max_speed", self.DEFAULT_MAX_SPEED)

        # 安全检查器
        self._safety_guard = SafetyGuard(device_id)
        self._safety_guard.register_check("connected", self.is_connected)
        self._safety_guard.register_check("no_alarm", self._check_no_alarm)
        self._safety_guard.register_check("position_limit", self._check_position_limit)

        # 状态缓存
        self._cached_position = 0
        self._cached_status = 0
        self._lock = threading.Lock()

    def connect(self) -> bool:
        """
        连接电机驱动器。

        Returns:
            连接是否成功
        """
        try:
            self._modbus_client = ModbusClient(
                port=self.config.get("port", "/dev/ttyUSB0"),
                baudrate=self.config.get("baudrate", 9600),
                unit_id=self.config.get("unit_id", 1),
            )

            success = self._modbus_client.connect()
            if success:
                self._status = DeviceStatus.CONNECTED
                self._logger.info(f"电机 {self.device_id} 连接成功")

                # 读取初始状态
                self._refresh_status()

            return success

        except Exception as e:
            self._logger.error(f"电机 {self.device_id} 连接失败: {e}")
            self._status = DeviceStatus.ERROR
            return False

    def disconnect(self) -> bool:
        """断开电机连接。"""
        if self._modbus_client:
            self._modbus_client.close()
            self._modbus_client = None

        self._status = DeviceStatus.DISCONNECTED
        self._logger.info(f"电机 {self.device_id} 已断开")
        return True

    def get_status(self) -> Dict[str, Any]:
        """
        获取电机状态。

        Returns:
            状态字典，包含位置、速度、报警等信息
        """
        if not self.is_connected():
            return {"status": DeviceStatus.DISCONNECTED}

        self._refresh_status()

        return {
            "status": self._status.value,
            "position": self._cached_position,
            "is_running": bool(self._cached_status & MotorStatusBit.RUNNING),
            "is_alarm": bool(self._cached_status & MotorStatusBit.ALARM),
            "limit_positive": bool(self._cached_status & MotorStatusBit.LIMIT_POSITIVE),
            "limit_negative": bool(self._cached_status & MotorStatusBit.LIMIT_NEGATIVE),
        }

    def emergency_stop(self) -> bool:
        """
        执行紧急停止。

        此方法具有最高优先级，立即执行。

        Returns:
            急停是否成功
        """
        if not self._modbus_client:
            return False

        try:
            # 写入急停控制字，跳过安全检查
            success = self._modbus_client.write_single_register(
                self.REG_CONTROL_WORD,
                MotorControlWord.EMERGENCY_STOP,
            )

            if success:
                self._logger.warning(f"电机 {self.device_id} 执行急停")
            return success

        except Exception as e:
            self._logger.error(f"电机 {self.device_id} 急停失败: {e}")
            return False

    @safety_check()
    def move_absolute(self, position: int, speed: int) -> bool:
        """
        执行绝对定位运动。

        Args:
            position: 目标位置（脉冲）
            speed: 运动速度（脉冲/秒）

        Returns:
            指令是否成功下发
        """
        # 参数校验
        if not self._validate_position(position):
            raise ValueError(f"目标位置 {position} 超出软件限位范围")

        if not self._validate_speed(speed):
            raise ValueError(f"速度 {speed} 超出允许范围")

        try:
            with self._lock:
                # 设置运动模式为绝对定位
                self._modbus_client.write_single_register(
                    self.REG_MOTION_MODE,
                    MotorMode.ABSOLUTE,
                )

                # 写入目标位置（32位，分高低16位）
                pos_low = position & 0xFFFF
                pos_high = (position >> 16) & 0xFFFF

                self._modbus_client.write_multiple_registers(
                    self.REG_TARGET_POS_L,
                    [pos_low, pos_high],
                )

                # 写入速度
                self._modbus_client.write_single_register(
                    self.REG_VELOCITY,
                    speed,
                )

                # 启动运动
                success = self._modbus_client.write_single_register(
                    self.REG_CONTROL_WORD,
                    MotorControlWord.START,
                )

                if success:
                    self._logger.info(
                        f"电机 {self.device_id} 开始绝对定位: "
                        f"目标位置={position}, 速度={speed}"
                    )

                return success

        except Exception as e:
            self._logger.error(f"电机 {self.device_id} 运动指令下发失败: {e}")
            return False

    @safety_check()
    def move_relative(self, distance: int, speed: int) -> bool:
        """
        执行相对定位运动。

        Args:
            distance: 相对移动距离（脉冲）
            speed: 运动速度（脉冲/秒）

        Returns:
            指令是否成功下发
        """
        # 计算目标位置并校验
        target_position = self._cached_position + distance
        if not self._validate_position(target_position):
            raise ValueError(f"目标位置 {target_position} 超出软件限位范围")

        if not self._validate_speed(speed):
            raise ValueError(f"速度 {speed} 超出允许范围")

        try:
            with self._lock:
                # 设置运动模式为相对定位
                self._modbus_client.write_single_register(
                    self.REG_MOTION_MODE,
                    MotorMode.RELATIVE,
                )

                # 写入相对距离
                dist_low = distance & 0xFFFF
                dist_high = (distance >> 16) & 0xFFFF

                self._modbus_client.write_multiple_registers(
                    self.REG_TARGET_POS_L,
                    [dist_low, dist_high],
                )

                # 写入速度
                self._modbus_client.write_single_register(
                    self.REG_VELOCITY,
                    speed,
                )

                # 启动运动
                success = self._modbus_client.write_single_register(
                    self.REG_CONTROL_WORD,
                    MotorControlWord.START,
                )

                if success:
                    self._logger.info(
                        f"电机 {self.device_id} 开始相对运动: "
                        f"距离={distance}, 速度={speed}"
                    )

                return success

        except Exception as e:
            self._logger.error(f"电机 {self.device_id} 运动指令下发失败: {e}")
            return False

    def stop(self) -> bool:
        """
        停止运动。

        Returns:
            停止指令是否成功下发
        """
        if not self._modbus_client:
            return False

        try:
            success = self._modbus_client.write_single_register(
                self.REG_CONTROL_WORD,
                MotorControlWord.STOP,
            )

            if success:
                self._logger.info(f"电机 {self.device_id} 停止运动")

            return success

        except Exception as e:
            self._logger.error(f"电机 {self.device_id} 停止失败: {e}")
            return False

    def get_position(self) -> int:
        """
        获取当前位置。

        Returns:
            当前位置（脉冲）
        """
        self._refresh_status()
        return self._cached_position

    def set_software_limit(
        self,
        min_position: int,
        max_position: int,
    ) -> None:
        """
        设置软件限位。

        Args:
            min_position: 最小位置
            max_position: 最大位置
        """
        self._min_position = min_position
        self._max_position = max_position
        self._logger.info(
            f"电机 {self.device_id} 软件限位设置: "
            f"[{min_position}, {max_position}]"
        )

    # ============== 私有方法 ==============

    def _refresh_status(self) -> None:
        """刷新状态缓存。"""
        if not self._modbus_client:
            return

        try:
            # 读取状态字和位置
            registers = self._modbus_client.read_holding_registers(
                self.REG_STATUS_WORD, 4
            )

            if registers:
                self._cached_status = registers[0]

                # 解析32位位置值
                pos_low = registers[1]
                pos_high = registers[2]
                self._cached_position = (pos_high << 16) | pos_low

                # 处理有符号数
                if self._cached_position & 0x80000000:
                    self._cached_position -= 0x100000000

                # 检查报警状态
                if self._cached_status & MotorStatusBit.ALARM:
                    self._status = DeviceStatus.ALARM
                elif self._cached_status & MotorStatusBit.RUNNING:
                    self._status = DeviceStatus.BUSY

        except Exception as e:
            self._logger.error(f"读取电机状态失败: {e}")

    def _validate_position(self, position: int) -> bool:
        """验证位置是否在软件限位范围内。"""
        return self._min_position <= position <= self._max_position

    def _validate_speed(self, speed: int) -> bool:
        """验证速度是否在允许范围内。"""
        return 0 < speed <= self._max_speed

    def _check_no_alarm(self) -> bool:
        """检查是否无报警。"""
        return not (self._cached_status & MotorStatusBit.ALARM)

    def _check_position_limit(self) -> bool:
        """检查位置是否在限位范围内。"""
        return self._validate_position(self._cached_position)
```

---

## 电磁铁驱动实现

### 东方电机电磁铁电源

#### 驱动实现

```python
"""
文件名: backend/drivers/magnet_driver.py
功能: 电磁铁驱动实现
"""

from typing import Dict, Any, Optional
from enum import IntEnum
import time

from backend.drivers.base_driver import BaseDevice, DeviceStatus
from backend.core.modbus_client import ModbusClient
from backend.core.safety_guard import SafetyGuard, safety_check
import logging


class MagnetControlWord(IntEnum):
    """**电磁铁控制字枚举**。"""
    OUTPUT_OFF = 0x0000
    OUTPUT_ON = 0x0001
    RAMP_START = 0x0002
    DEGAUSS = 0x0003


class MagnetDriver(BaseDevice):
    """
    **电磁铁驱动类**。

    支持东方电机电磁铁电源，提供电流控制、退磁功能。
    包含电流斜坡控制和过流保护机制。
    """

    # ============== 设备常量 ==============
    DEVICE_TYPE = "magnet"

    # 寄存器地址
    REG_CONTROL_WORD = 0x0000
    REG_CURRENT_SETPOINT = 0x0001
    REG_CURRENT_ACTUAL = 0x0002
    REG_RAMP_RATE = 0x0003
    REG_STATUS_WORD = 0x0004
    REG_ALARM_CODE = 0x0005

    # 默认参数
    DEFAULT_MAX_CURRENT = 10.0  # A
    DEFAULT_RAMP_RATE = 0.5  # A/s

    def __init__(self, device_id: str, config: Dict[str, Any]):
        """
        初始化电磁铁驱动。

        Args:
            device_id: 设备唯一标识
            config: 设备配置参数
                - port: 串口路径
                - baudrate: 波特率
                - unit_id: Modbus从站地址
                - max_current: 最大电流
                - ramp_rate: 默认斜坡速率
        """
        super().__init__(device_id, config)

        self._modbus_client: Optional[ModbusClient] = None
        self._max_current = config.get("max_current", self.DEFAULT_MAX_CURRENT)
        self._default_ramp_rate = config.get("ramp_rate", self.DEFAULT_RAMP_RATE)

        # 安全检查器
        self._safety_guard = SafetyGuard(device_id)
        self._safety_guard.register_check("connected", self.is_connected)
        self._safety_guard.register_check("current_limit", self._check_current_limit)

        # 状态缓存
        self._cached_current = 0.0

    def connect(self) -> bool:
        """连接电磁铁电源。"""
        try:
            self._modbus_client = ModbusClient(
                port=self.config.get("port", "/dev/ttyUSB0"),
                baudrate=self.config.get("baudrate", 9600),
                unit_id=self.config.get("unit_id", 1),
            )

            success = self._modbus_client.connect()
            if success:
                self._status = DeviceStatus.CONNECTED
                self._logger.info(f"电磁铁 {self.device_id} 连接成功")

            return success

        except Exception as e:
            self._logger.error(f"电磁铁 {self.device_id} 连接失败: {e}")
            self._status = DeviceStatus.ERROR
            return False

    def disconnect(self) -> bool:
        """断开电磁铁连接。"""
        # 先关闭输出
        self.output_off()

        if self._modbus_client:
            self._modbus_client.close()
            self._modbus_client = None

        self._status = DeviceStatus.DISCONNECTED
        self._logger.info(f"电磁铁 {self.device_id} 已断开")
        return True

    def get_status(self) -> Dict[str, Any]:
        """获取电磁铁状态。"""
        if not self.is_connected():
            return {"status": DeviceStatus.DISCONNECTED}

        self._refresh_status()

        return {
            "status": self._status.value,
            "current": self._cached_current,
            "max_current": self._max_current,
        }

    def emergency_stop(self) -> bool:
        """执行紧急停止（关闭输出）。"""
        if not self._modbus_client:
            return False

        try:
            success = self._modbus_client.write_single_register(
                self.REG_CONTROL_WORD,
                MagnetControlWord.OUTPUT_OFF,
            )

            if success:
                self._logger.warning(f"电磁铁 {self.device_id} 执行急停")

            return success

        except Exception as e:
            self._logger.error(f"电磁铁 {self.device_id} 急停失败: {e}")
            return False

    @safety_check()
    def set_current(self, current: float) -> bool:
        """
        设置输出电流。

        Args:
            current: 目标电流（A）

        Returns:
            设置是否成功
        """
        if abs(current) > self._max_current:
            raise ValueError(f"电流 {current} 超出最大值 {self._max_current}")

        try:
            # 转换为整数（mA）
            current_ma = int(current * 1000)

            success = self._modbus_client.write_single_register(
                self.REG_CURRENT_SETPOINT,
                current_ma,
            )

            if success:
                self._logger.info(f"电磁铁 {self.device_id} 设置电流: {current}A")

            return success

        except Exception as e:
            self._logger.error(f"设置电流失败: {e}")
            return False

    @safety_check()
    def ramp_current(
        self,
        target: float,
        rate: Optional[float] = None,
    ) -> bool:
        """
        斜坡方式改变电流。

        Args:
            target: 目标电流（A）
            rate: 斜坡速率（A/s），默认使用配置值

        Returns:
            启动斜坡是否成功
        """
        if abs(target) > self._max_current:
            raise ValueError(f"目标电流 {target} 超出最大值")

        rate = rate or self._default_ramp_rate

        try:
            # 设置目标电流
            target_ma = int(target * 1000)
            self._modbus_client.write_single_register(
                self.REG_CURRENT_SETPOINT,
                target_ma,
            )

            # 设置斜坡速率（mA/s）
            rate_ma = int(rate * 1000)
            self._modbus_client.write_single_register(
                self.REG_RAMP_RATE,
                rate_ma,
            )

            # 启动斜坡
            success = self._modbus_client.write_single_register(
                self.REG_CONTROL_WORD,
                MagnetControlWord.RAMP_START,
            )

            if success:
                self._logger.info(
                    f"电磁铁 {self.device_id} 开始斜坡: "
                    f"目标={target}A, 速率={rate}A/s"
                )

            return success

        except Exception as e:
            self._logger.error(f"斜坡控制失败: {e}")
            return False

    def output_off(self) -> bool:
        """关闭输出。"""
        if not self._modbus_client:
            return False

        try:
            success = self._modbus_client.write_single_register(
                self.REG_CONTROL_WORD,
                MagnetControlWord.OUTPUT_OFF,
            )

            if success:
                self._logger.info(f"电磁铁 {self.device_id} 输出已关闭")

            return success

        except Exception as e:
            self._logger.error(f"关闭输出失败: {e}")
            return False

    def degauss(self) -> bool:
        """
        执行退磁操作。

        Returns:
            退磁是否成功启动
        """
        if not self._modbus_client:
            return False

        try:
            success = self._modbus_client.write_single_register(
                self.REG_CONTROL_WORD,
                MagnetControlWord.DEGAUSS,
            )

            if success:
                self._logger.info(f"电磁铁 {self.device_id} 开始退磁")

            return success

        except Exception as e:
            self._logger.error(f"退磁失败: {e}")
            return False

    def get_current(self) -> float:
        """获取当前电流。"""
        self._refresh_status()
        return self._cached_current

    # ============== 私有方法 ==============

    def _refresh_status(self) -> None:
        """刷新状态缓存。"""
        if not self._modbus_client:
            return

        try:
            registers = self._modbus_client.read_holding_registers(
                self.REG_CURRENT_ACTUAL, 2
            )

            if registers:
                # 电流值（mA转A）
                self._cached_current = registers[0] / 1000.0

        except Exception as e:
            self._logger.error(f"读取电磁铁状态失败: {e}")

    def _check_current_limit(self) -> bool:
        """检查电流是否在限制范围内。"""
        return abs(self._cached_current) <= self._max_current
```

---

## 采集卡驱动实现

### NI DAQ驱动

```python
"""
文件名: backend/drivers/daq_driver.py
功能: 数据采集卡驱动实现
"""

from typing import Dict, Any, Optional, List
import numpy as np
import threading

from backend.drivers.base_driver import BaseDevice, DeviceStatus
import logging


class DAQDriver(BaseDevice):
    """
    **数据采集卡驱动类**。

    支持NI DAQ设备，提供多通道数据采集功能。
    """

    DEVICE_TYPE = "daq"

    def __init__(self, device_id: str, config: Dict[str, Any]):
        """
        初始化采集卡驱动。

        Args:
            device_id: 设备唯一标识
            config: 设备配置参数
                - device_name: 设备名称（如 "Dev1"）
                - channels: 通道列表
                - sample_rate: 采样率
        """
        super().__init__(device_id, config)

        self._device_name = config.get("device_name", "Dev1")
        self._channels = config.get("channels", ["ai0"])
        self._sample_rate = config.get("sample_rate", 1000)

        self._is_acquiring = False
        self._lock = threading.Lock()

    def connect(self) -> bool:
        """连接采集卡。"""
        try:
            # 检查设备是否可用
            # 实际实现需要调用NI-DAQmx API
            self._status = DeviceStatus.CONNECTED
            self._logger.info(f"采集卡 {self.device_id} 连接成功")
            return True

        except Exception as e:
            self._logger.error(f"采集卡 {self.device_id} 连接失败: {e}")
            self._status = DeviceStatus.ERROR
            return False

    def disconnect(self) -> bool:
        """断开采集卡连接。"""
        self.stop_acquisition()
        self._status = DeviceStatus.DISCONNECTED
        self._logger.info(f"采集卡 {self.device_id} 已断开")
        return True

    def get_status(self) -> Dict[str, Any]:
        """获取采集卡状态。"""
        return {
            "status": self._status.value,
            "is_acquiring": self._is_acquiring,
            "channels": self._channels,
            "sample_rate": self._sample_rate,
        }

    def emergency_stop(self) -> bool:
        """执行紧急停止。"""
        return self.stop_acquisition()

    def start_acquisition(self) -> bool:
        """
        启动数据采集。

        Returns:
            启动是否成功
        """
        with self._lock:
            if self._is_acquiring:
                return True

            try:
                # 实际实现需要调用NI-DAQmx API
                self._is_acquiring = True
                self._status = DeviceStatus.BUSY
                self._logger.info(f"采集卡 {self.device_id} 开始采集")
                return True

            except Exception as e:
                self._logger.error(f"启动采集失败: {e}")
                return False

    def stop_acquisition(self) -> bool:
        """停止数据采集。"""
        with self._lock:
            if not self._is_acquiring:
                return True

            try:
                self._is_acquiring = False
                self._status = DeviceStatus.CONNECTED
                self._logger.info(f"采集卡 {self.device_id} 停止采集")
                return True

            except Exception as e:
                self._logger.error(f"停止采集失败: {e}")
                return False

    def read_data(self, samples: int = 1000) -> Optional[np.ndarray]:
        """
        读取采集数据。

        Args:
            samples: 读取样本数

        Returns:
            数据数组，形状为 (通道数, 样本数)
        """
        if not self._is_acquiring:
            return None

        try:
            # 实际实现需要调用NI-DAQmx API
            # 返回模拟数据
            data = np.random.randn(len(self._channels), samples)
            return data

        except Exception as e:
            self._logger.error(f"读取数据失败: {e}")
            return None

    def configure_channel(
        self,
        channel: str,
        config: Dict[str, Any],
    ) -> bool:
        """
        配置采集通道。

        Args:
            channel: 通道名称
            config: 通道配置
                - min_val: 最小值
                - max_val: 最大值
                - terminal_config: 端子配置

        Returns:
            配置是否成功
        """
        try:
            self._logger.info(f"配置通道 {channel}: {config}")
            return True

        except Exception as e:
            self._logger.error(f"配置通道失败: {e}")
            return False
```

---

## 测试与调试

### 单元测试示例

```python
"""
文件名: tests/drivers/test_motor_driver.py
功能: 电机驱动单元测试
"""

import pytest
from unittest.mock import Mock, patch

from backend.drivers.motor_driver import MotorDriver, MotorControlWord


class TestMotorDriver:
    """电机驱动测试类。"""

    @pytest.fixture
    def mock_modbus(self):
        """创建模拟Modbus客户端。"""
        return Mock()

    @pytest.fixture
    def driver(self, mock_modbus):
        """创建驱动实例。"""
        config = {
            "port": "/dev/ttyUSB0",
            "baudrate": 9600,
            "unit_id": 1,
        }
        driver = MotorDriver("motor_01", config)
        driver._modbus_client = mock_modbus
        return driver

    def test_emergency_stop(self, driver, mock_modbus):
        """测试急停功能。"""
        mock_modbus.write_single_register.return_value = True

        result = driver.emergency_stop()

        assert result is True
        mock_modbus.write_single_register.assert_called_once_with(
            0x0000, MotorControlWord.EMERGENCY_STOP
        )

    def test_move_absolute_success(self, driver, mock_modbus):
        """测试绝对定位运动。"""
        driver._status = Mock()
        driver._status.value = "connected"
        driver._cached_status = 0

        mock_modbus.write_single_register.return_value = True
        mock_modbus.write_multiple_registers.return_value = True

        result = driver.move_absolute(10000, 500)

        assert result is True

    def test_move_absolute_out_of_limit(self, driver):
        """测试超出限位的运动请求。"""
        driver._status = Mock()
        driver._status.value = "connected"
        driver._cached_status = 0

        with pytest.raises(ValueError, match="超出软件限位"):
            driver.move_absolute(100000, 500)
```

### 调试工具

```python
"""
文件名: tools/driver_debug.py
功能: 驱动调试工具
"""

import argparse
import time
from backend.drivers.motor_driver import MotorDriver


def debug_motor(port: str, unit_id: int):
    """调试电机驱动。"""
    config = {
        "port": port,
        "baudrate": 9600,
        "unit_id": unit_id,
    }

    driver = MotorDriver("debug_motor", config)

    # 连接
    print(f"连接电机... 端口: {port}, 地址: {unit_id}")
    if not driver.connect():
        print("连接失败")
        return

    print("连接成功")

    try:
        # 读取状态
        status = driver.get_status()
        print(f"当前状态: {status}")

        # 获取位置
        position = driver.get_position()
        print(f"当前位置: {position}")

        # 测试运动
        print("执行相对运动: +1000 脉冲")
        driver.move_relative(1000, 500)

        time.sleep(2)

        # 停止
        print("停止运动")
        driver.stop()

    finally:
        driver.disconnect()
        print("已断开连接")


if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="电机驱动调试工具")
    parser.add_argument("--port", default="/dev/ttyUSB0", help="串口路径")
    parser.add_argument("--unit-id", type=int, default=1, help="Modbus地址")

    args = parser.parse_args()
    debug_motor(args.port, args.unit_id)
```

---

## 相关文档

- [返回驱动开发指南](./README.md)
- [驱动架构设计](./driver-architecture.md)
- [模块开发指南](../module-development.md)
- [API扩展指南](../api-extension.md)

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本，从原大文件拆分创建 | Agent |

---

## 关联上下文
→ 关联：[驱动架构设计-BaseDevice基类](./driver-architecture.md#basedevice基类设计)
→ 关联：[驱动开发指南-快速开始](./README.md#快速开始)
→ 关联：[模块开发指南-设备驱动开发](../module-development.md#设备驱动开发)

---

*CAUC-SEP 自旋电子器件实验平台 | 开发者指南*
*版本 0.3.0 | (c) 2025-2026 版权所有*
