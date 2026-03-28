<!--
文件名: driver-layer.md
路径: docs/technical-docs/03-system-architecture/backend-arch/driver-layer.md
功能: Driver驱动层详细设计文档
作者: CAUC-SEP技术团队
创建日期: 2026-03-28
-->

# Driver驱动层

## 📌 元数据
- **文档版本**：v2.1.0
- **最后更新**：2026-03-28
- **检索标签**：#Driver层 #驱动层 #硬件通信 #Modbus #协议转换
- **关联模块**：[后端架构](./README.md)、[Service层](./service-layer.md)、[硬件通信](../../04-核心模块/hardware-communication.md)
- **适用范围**：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

- [1. 职责定义](#1-职责定义)
- [2. 目录结构](#2-目录结构)
- [3. 硬件抽象基类](#3-硬件抽象基类)
- [4. 正确实践示例](#4-正确实践示例)
- [5. 状态机设计](#5-状态机设计)

---

## 1. 职责定义

Driver驱动层负责与硬件设备通信，**仅负责以下职责**：

| 职责 | 说明 | 示例 |
|------|------|------|
| 硬件通信 | 通过串口/网络与设备建立连接 | Modbus RTU串口通信 |
| 协议转换 | 将业务指令转换为硬件协议格式 | 位置值转换为寄存器值 |
| 寄存器操作 | 读写硬件寄存器、解析响应数据 | 读取状态字、写入位置寄存器 |
| 数据解析 | 解析硬件返回的原始数据 | 解析报警代码、状态字 |
| 状态维护 | 维护设备连接状态、通信状态 | 更新DeviceStatus枚举 |

**禁止事项**：
- 禁止包含业务逻辑（如限位判断、流程编排）
- 禁止直接操作数据库
- 禁止调用Service层

---

## 2. 目录结构

```
backend/core/
├── __init__.py
├── abstract.py              # 硬件抽象基类
├── hardware.py              # 硬件状态枚举和基类定义
├── dm2c_driver.py           # DM2C电机驱动
├── electromagnet_driver.py  # 电磁铁驱动
├── temperature_controller.py # 温度控制器
├── piezo_controller.py      # 压电陶瓷控制器
├── picoammeter.py           # 皮安表驱动
├── error_recovery.py        # 错误恢复机制
├── device_management/       # 设备管理
│   ├── device_registry.py
│   ├── device_utils.py
│   └── driver_manager.py
└── storage/                 # 存储模块
    ├── data_storage.py
    └── database.py
```

---

## 3. 硬件抽象基类

所有驱动必须继承统一抽象基类，强制实现通用方法：

```python
"""
硬件设备抽象基类

文件名: abstract.py / hardware.py
路径: backend/core/
功能: 定义所有硬件设备的统一抽象接口
"""

from abc import ABC, abstractmethod
from enum import Enum
from typing import Any


class DeviceStatus(Enum):
    """设备状态枚举。"""
    DISCONNECTED = "disconnected"
    CONNECTING = "connecting"
    READY = "ready"
    BUSY = "busy"
    ERROR = "error"
    EMERGENCY_STOP = "emergency_stop"


class AbstractDevice(ABC):
    """
    硬件设备抽象基类。

    所有设备驱动必须继承此类，并实现所有抽象方法。
    """

    @abstractmethod
    async def connect(self) -> bool:
        """
        建立设备连接。

        Returns:
            bool: 连接成功返回True，失败返回False
        """
        pass

    @abstractmethod
    async def disconnect(self) -> bool:
        """
        断开设备连接。

        Returns:
            bool: 断开成功返回True
        """
        pass

    @abstractmethod
    async def read_status(self) -> dict[str, Any]:
        """
        读取设备状态。

        Returns:
            dict: 设备状态字典
        """
        pass

    @abstractmethod
    async def emergency_stop(self) -> bool:
        """
        执行紧急停止。

        Returns:
            bool: 急停执行成功返回True
        """
        pass


class StepperDeviceBase(AbstractDevice):
    """
    步进电机设备基类。

    继承AbstractDevice，添加电机特有方法。
    """

    @abstractmethod
    async def move_absolute(
        self,
        position: int,
        speed: int,
        acceleration: int = 100,
        deceleration: int = 100,
    ) -> bool:
        """
        执行绝对定位运动。

        Args:
            position: 目标位置（脉冲）
            speed: 运动速度（脉冲/秒）
            acceleration: 加速度（脉冲/秒²）
            deceleration: 减速度（脉冲/秒²）

        Returns:
            bool: 指令执行成功返回True
        """
        pass

    @abstractmethod
    async def stop(self) -> bool:
        """
        停止运动。

        Returns:
            bool: 停止成功返回True
        """
        pass

    @abstractmethod
    async def home(self) -> bool:
        """
        执行回零操作。

        Returns:
            bool: 回零成功返回True
        """
        pass
```

---

## 4. 正确实践示例

```python
"""
DM2C步进驱动器驱动

文件名: dm2c_driver.py
路径: backend/core/dm2c_driver.py
功能: 雷赛DM2C系列步进驱动器Modbus RTU通信驱动
版本: v1.0.0

核心职责:
    - 硬件通信: 通过Modbus RTU协议与驱动器通信
    - 协议转换: 将位置、速度等参数转换为寄存器值
    - 寄存器操作: 读写驱动器寄存器
    - 数据解析: 解析状态字、报警代码等

禁止事项:
    - 禁止包含业务逻辑（限位判断、流程编排）
    - 禁止调用Service层
    - 禁止直接操作数据库

参考文档: DM2C-RS556用户手册 V1.8
"""

import logging
from typing import Any

from pymodbus.client import ModbusSerialClient
from pymodbus.exceptions import ModbusException

from core.hardware import StepperDeviceBase, DeviceStatus

logger = logging.getLogger(__name__)


# ==================== 寄存器地址常量定义 ====================

# 目标位置寄存器（32位，占用两个16位寄存器）
REG_TARGET_POSITION_HIGH = 0x0001
REG_TARGET_POSITION_LOW = 0x0002

# 运动速度寄存器
REG_SPEED = 0x0003

# 加速度寄存器
REG_ACCELERATION = 0x0005

# 控制命令寄存器
REG_CONTROL_COMMAND = 0x0010

# 状态字寄存器
REG_STATUS_WORD = 0x0020

# 报警代码寄存器
REG_ALARM_CODE = 0x0021

# 当前位置寄存器（32位）
REG_CURRENT_POSITION_HIGH = 0x0030
REG_CURRENT_POSITION_LOW = 0x0031

# 急停命令值
CMD_EMERGENCY_STOP = 0x0001
CMD_ABSOLUTE_MOVE = 0x0002
CMD_STOP = 0x0003


class DM2CDriver(StepperDeviceBase):
    """
    DM2C步进驱动器驱动类。

    负责通过Modbus RTU协议与DM2C驱动器通信，实现电机控制功能。
    仅负责硬件通信和协议转换，不包含任何业务逻辑。

    Attributes:
        port: 串口路径
        slave_id: Modbus从站ID
        status: 设备状态

    Example:
        >>> driver = DM2CDriver(port="COM3", slave_id=1)
        >>> await driver.connect()
        >>> await driver.move_absolute(position=10000, speed=500)
    """

    def __init__(self, port: str, slave_id: int = 1, baudrate: int = 9600) -> None:
        """
        初始化DM2C驱动器。

        Args:
            port: 串口路径，如 "COM3" 或 "/dev/ttyUSB0"
            slave_id: Modbus从站ID，默认1
            baudrate: 波特率，默认9600
        """
        self._port = port
        self._slave_id = slave_id
        self._baudrate = baudrate
        self._client: ModbusSerialClient | None = None
        self.status = DeviceStatus.DISCONNECTED
        self._logger = logging.getLogger(f"{__name__}.{self.__class__.__name__}")

    async def connect(self) -> bool:
        """
        建立Modbus RTU连接。

        Returns:
            bool: 连接成功返回True
        """
        try:
            self.status = DeviceStatus.CONNECTING
            self._client = ModbusSerialClient(
                port=self._port,
                baudrate=self._baudrate,
                parity="N",
                stopbits=1,
                bytesize=8,
                timeout=1.0,
            )
            connected = self._client.connect()

            if connected:
                self.status = DeviceStatus.READY
                self._logger.info(f"DM2C驱动器连接成功: {self._port}")
                return True
            else:
                self.status = DeviceStatus.ERROR
                self._logger.error(f"DM2C驱动器连接失败: {self._port}")
                return False

        except Exception as e:
            self.status = DeviceStatus.ERROR
            self._logger.error(f"DM2C驱动器连接异常: {e}", exc_info=True)
            return False

    async def disconnect(self) -> bool:
        """
        断开Modbus连接。

        Returns:
            bool: 断开成功返回True
        """
        if self._client:
            self._client.close()
            self._client = None
        self.status = DeviceStatus.DISCONNECTED
        self._logger.info("DM2C驱动器已断开连接")
        return True

    async def move_absolute(
        self,
        position: int,
        speed: int,
        acceleration: int = 100,
        deceleration: int = 100,
    ) -> bool:
        """
        执行绝对定位运动。

        职责说明:
            1. 将位置、速度参数转换为寄存器值
            2. 写入目标位置寄存器（32位，高低位分两次写入）
            3. 写入速度、加速度寄存器
            4. 写入运动命令触发运动

        Args:
            position: 目标位置（脉冲）
            speed: 运动速度（脉冲/秒）
            acceleration: 加速度，默认100
            deceleration: 减速度，默认100

        Returns:
            bool: 指令执行成功返回True
        """
        if not self._client or self.status != DeviceStatus.READY:
            self._logger.error("设备未连接，无法执行运动指令")
            return False

        try:
            # 32位位置值拆分为高低16位
            position_high = (position >> 16) & 0xFFFF
            position_low = position & 0xFFFF

            # 写入目标位置（高低位）
            self._client.write_register(
                address=REG_TARGET_POSITION_HIGH,
                value=position_high,
                slave=self._slave_id,
            )
            self._client.write_register(
                address=REG_TARGET_POSITION_LOW,
                value=position_low,
                slave=self._slave_id,
            )

            # 写入速度
            self._client.write_register(
                address=REG_SPEED,
                value=speed,
                slave=self._slave_id,
            )

            # 写入加速度
            self._client.write_register(
                address=REG_ACCELERATION,
                value=acceleration,
                slave=self._slave_id,
            )

            # 触发绝对定位运动
            self._client.write_register(
                address=REG_CONTROL_COMMAND,
                value=CMD_ABSOLUTE_MOVE,
                slave=self._slave_id,
            )

            self._logger.info(f"绝对定位指令下发成功: position={position}, speed={speed}")
            return True

        except ModbusException as e:
            self._logger.error(f"Modbus通信异常: {e}", exc_info=True)
            self.status = DeviceStatus.ERROR
            return False

    async def stop(self) -> bool:
        """
        停止运动。

        Returns:
            bool: 停止成功返回True
        """
        if not self._client:
            return False

        try:
            self._client.write_register(
                address=REG_CONTROL_COMMAND,
                value=CMD_STOP,
                slave=self._slave_id,
            )
            self._logger.info("停止运动指令下发成功")
            return True
        except ModbusException as e:
            self._logger.error(f"停止运动指令下发失败: {e}", exc_info=True)
            return False

    async def emergency_stop(self) -> bool:
        """
        执行紧急停止。

        急停指令具有最高优先级，直接写入急停命令寄存器。

        Returns:
            bool: 急停执行成功返回True
        """
        if not self._client:
            return False

        try:
            # 急停指令直接写入，不经过队列
            self._client.write_register(
                address=REG_CONTROL_COMMAND,
                value=CMD_EMERGENCY_STOP,
                slave=self._slave_id,
            )
            self.status = DeviceStatus.EMERGENCY_STOP
            self._logger.warning("急停指令已执行")
            return True
        except ModbusException as e:
            self._logger.error(f"急停指令下发失败: {e}", exc_info=True)
            return False

    async def read_status(self) -> dict[str, Any]:
        """
        读取设备状态。

        Returns:
            dict: 包含状态字、当前位置、报警代码等
        """
        if not self._client:
            return {"status": "disconnected"}

        try:
            # 读取状态字
            status_word = self._client.read_holding_registers(
                address=REG_STATUS_WORD,
                count=1,
                slave=self._slave_id,
            ).registers[0]

            # 读取当前位置（32位）
            pos_high = self._client.read_holding_registers(
                address=REG_CURRENT_POSITION_HIGH,
                count=1,
                slave=self._slave_id,
            ).registers[0]
            pos_low = self._client.read_holding_registers(
                address=REG_CURRENT_POSITION_LOW,
                count=1,
                slave=self._slave_id,
            ).registers[0]
            current_position = (pos_high << 16) | pos_low

            # 读取报警代码
            alarm_code = self._client.read_holding_registers(
                address=REG_ALARM_CODE,
                count=1,
                slave=self._slave_id,
            ).registers[0]

            return {
                "status": self.status.value,
                "status_word": status_word,
                "current_position": current_position,
                "alarm_code": alarm_code,
                "is_moving": bool(status_word & 0x0001),
            }

        except ModbusException as e:
            self._logger.error(f"读取状态失败: {e}", exc_info=True)
            return {"status": "error", "error": str(e)}

    async def read_alarm_code(self) -> int:
        """
        读取报警代码。

        Returns:
            int: 报警代码，0表示无报警
        """
        if not self._client:
            return -1

        try:
            result = self._client.read_holding_registers(
                address=REG_ALARM_CODE,
                count=1,
                slave=self._slave_id,
            )
            return result.registers[0]
        except ModbusException:
            return -1
```

---

## 5. 状态机设计

```mermaid
stateDiagram-v2
    [*] --> DISCONNECTED
    DISCONNECTED --> CONNECTING: connect()
    CONNECTING --> READY: 连接成功
    CONNECTING --> ERROR: 连接失败
    CONNECTING --> DISCONNECTED: 取消连接
    READY --> BUSY: 开始操作
    BUSY --> READY: 操作完成
    READY --> ERROR: 操作失败
    BUSY --> ERROR: 操作失败
    READY --> EMERGENCY_STOP: 急停
    BUSY --> EMERGENCY_STOP: 急停
    ERROR --> DISCONNECTED: disconnect()
    ERROR --> READY: reset()
    EMERGENCY_STOP --> DISCONNECTED: disconnect()
    EMERGENCY_STOP --> READY: reset()
```

---

## 相关文档

- [Service业务层](./service-layer.md) - 调用Driver层的上层
- [Model数据层](./model-layer.md) - 数据持久化
- [分层反模式警示](./anti-pattern-warning.md) - Driver层常见错误示例
- [依赖注入容器](../dependency-injection/di-container.md) - Driver层依赖注入实现

---

## 关联上下文

→ 上级文档：[后端架构索引](./README.md)
→ 上级调用：[Service业务层](./service-layer.md)
→ 关联：[数据流设计-后端数据流](../data-flow/backend-data-flow.md)

---

**文档修订历史**

| 版本 | 日期 | 作者 | 修订内容 |
|------|------|------|----------|
| v2.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 从backend-architecture.md拆分 |
| v2.1.0 | 2026-03-28 | CAUC-SEP技术团队 | 独立文档，补充关联上下文 |
