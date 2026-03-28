# 驱动开发指南

<!--
文件名: README.md
路径: docs/technical-docs/12-developer-guide/driver-development/README.md
功能: 驱动开发指南概述，介绍驱动架构、开发流程、测试规范
作者: Tech Writer Agent
创建日期: 2026-03-28
版本: v1.0.0
-->

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#驱动开发 #设备驱动 #Modbus #串口通信 #硬件抽象层
- 关联模块：电机驱动、电磁铁驱动、采集卡驱动、仪器驱动
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

**版本**: v1.0.0
**更新日期**: 2026-03-28
**所属模块**: [开发者指南](../README.md)

---

## 目录

- [概述](#概述)
- [驱动架构](#驱动架构)
- [开发流程](#开发流程)
- [快速开始](#快速开始)
- [文档导航](#文档导航)

---

## 概述

CAUC-SEP自旋电子器件实验平台采用分层驱动架构，将硬件设备抽象为统一的软件接口，实现设备控制与业务逻辑的解耦。本文档介绍驱动开发的核心概念、架构设计和开发流程。

### 核心设计原则

| 原则 | 说明 |
|------|------|
| **硬件抽象** | 通过抽象层隔离硬件细节，提供统一接口 |
| **安全优先** | 所有驱动必须实现安全检查和异常处理机制 |
| **可扩展性** | 支持新设备的快速集成，遵循开闭原则 |
| **可测试性** | 驱动逻辑与硬件通信分离，支持模拟测试 |

### 支持的设备类型

```
CAUC-SEP 设备驱动分类
├── 运动控制设备
│   ├── 步进电机驱动器 (雷赛DM2C系列)
│   ├── 伺服电机驱动器
│   └── 运动控制卡
├── 磁场控制设备
│   ├── 电磁铁电源 (东方电机)
│   ├── 高斯计
│   └── 磁场传感器
├── 数据采集设备
│   ├── 多功能采集卡 (NI DAQ)
│   ├── 数字万用表
│   └── 示波器
└── 辅助设备
    ├── 温度控制器
    ├── 真空计
    └── 继电器模块
```

---

## 驱动架构

### 分层架构

```mermaid
graph TB
    subgraph "应用层"
        A1[实验控制服务]
        A2[设备管理服务]
        A3[数据采集服务]
    end

    subgraph "驱动抽象层"
        B1[BaseDevice<br/>设备基类]
        B2[DeviceManager<br/>设备管理器]
        B3[CommunicationManager<br/>通信管理器]
    end

    subgraph "驱动实现层"
        C1[MotorDriver<br/>电机驱动]
        C2[MagnetDriver<br/>电磁铁驱动]
        C3[DAQDriver<br/>采集卡驱动]
    end

    subgraph "通信层"
        D1[ModbusRTU<br/>串口通信]
        D2[TCP/IP<br/>网络通信]
        D3[USB<br/>USB通信]
        D4[GPIB<br/>仪器通信]
    end

    subgraph "硬件层"
        E1[步进电机]
        E2[电磁铁]
        E3[采集卡]
        E4[仪器设备]
    end

    A1 --> B1
    A2 --> B2
    A3 --> B1

    B1 --> C1
    B1 --> C2
    B1 --> C3
    B2 --> C1
    B2 --> C2
    B2 --> C3
    B3 --> D1
    B3 --> D2
    B3 --> D3
    B3 --> D4

    C1 --> D1
    C2 --> D1
    C2 --> D2
    C3 --> D3
    C3 --> D4

    D1 --> E1
    D1 --> E2
    D2 --> E2
    D3 --> E3
    D4 --> E4
```

### 核心组件

| 组件 | 职责 | 文件路径 |
|------|------|----------|
| **BaseDevice** | 设备抽象基类，定义通用接口 | `backend/drivers/base_driver.py` |
| **DeviceManager** | 设备生命周期管理、状态监控 | `backend/core/device_manager.py` |
| **CommunicationManager** | 通信资源管理、连接池 | `backend/core/comm_manager.py` |
| **ModbusClient** | Modbus RTU/TCP通信封装 | `backend/core/modbus_client.py` |

---

## 开发流程

### 驱动开发流程图

```mermaid
flowchart TD
    A[需求分析] --> B[设备协议分析]
    B --> C[驱动设计]
    C --> D[驱动实现]
    D --> E[单元测试]
    E --> F{测试通过?}
    F -->|否| D
    F -->|是| G[集成测试]
    G --> H[文档编写]
    H --> I[代码审查]
    I --> J{审查通过?}
    J -->|否| D
    J -->|是| K[合并发布]
```

### 开发阶段详解

#### 1. 需求分析阶段

**触发条件**：收到新设备集成需求

**执行步骤**：
1. 确认设备型号、通信协议、控制需求
2. 分析设备寄存器映射、功能码定义
3. 评估安全风险和性能要求
4. 编写设备集成需求文档

**输出标准**：
- 设备集成需求文档
- 寄存器映射表
- 安全风险评估报告

#### 2. 驱动设计阶段

**触发条件**：需求分析完成并通过评审

**执行步骤**：
1. 设计驱动类结构，继承 **BaseDevice** 基类
2. 定义设备配置参数和状态模型
3. 设计通信协议封装层
4. 规划安全检查和异常处理机制

**输出标准**：
- 驱动类设计文档
- 配置参数定义
- 状态机设计图

#### 3. 驱动实现阶段

**触发条件**：设计文档通过评审

**执行步骤**：
1. 实现驱动核心类，继承 **BaseDevice**
2. 实现设备连接、断开、状态查询方法
3. 实现设备控制方法（运动控制、参数设置等）
4. 实现安全检查和异常处理逻辑
5. 编写单元测试用例

**输出标准**：
- 可运行的驱动代码
- 单元测试用例
- 代码检查报告

---

## 快速开始

### 创建新驱动

#### 步骤1：创建驱动文件

```python
"""
文件名: backend/drivers/new_device_driver.py
功能: 新设备驱动实现
"""

from typing import Optional, Dict, Any
from enum import Enum

from backend.drivers.base_driver import BaseDevice, DeviceStatus
from backend.core.modbus_client import ModbusClient
from backend.core.exceptions import DeviceCommunicationError


class NewDeviceStatus(Enum):
    """新设备状态枚举。"""
    IDLE = "idle"
    RUNNING = "running"
    ERROR = "error"
    UNKNOWN = "unknown"


class NewDeviceDriver(BaseDevice):
    """
    **新设备驱动类**。

    继承BaseDevice基类，实现设备连接、控制、状态查询功能。
    """

    # ============== 设备常量 ==============
    DEVICE_TYPE = "new_device"
    DEFAULT_BAUDRATE = 9600
    DEFAULT_TIMEOUT = 1.0

    # 寄存器地址定义
    REG_STATUS = 0x0000
    REG_CONTROL = 0x0001
    REG_VALUE = 0x0002

    def __init__(self, device_id: str, config: Dict[str, Any]):
        """
        初始化驱动实例。

        Args:
            device_id: 设备唯一标识
            config: 设备配置参数
        """
        super().__init__(device_id, config)

        self._modbus_client: Optional[ModbusClient] = None
        self._status = NewDeviceStatus.UNKNOWN

    def connect(self) -> bool:
        """
        连接设备。

        Returns:
            连接是否成功
        """
        try:
            self._modbus_client = ModbusClient(
                port=self.config.get("port", "/dev/ttyUSB0"),
                baudrate=self.config.get("baudrate", self.DEFAULT_BAUDRATE),
                timeout=self.config.get("timeout", self.DEFAULT_TIMEOUT),
            )

            success = self._modbus_client.connect()
            if success:
                self._status = DeviceStatus.CONNECTED
                self._logger.info(f"设备 {self.device_id} 连接成功")
            return success

        except Exception as e:
            self._logger.error(f"设备 {self.device_id} 连接失败: {e}")
            self._status = DeviceStatus.ERROR
            return False

    def disconnect(self) -> bool:
        """断开设备连接。"""
        if self._modbus_client:
            self._modbus_client.close()
            self._modbus_client = None

        self._status = DeviceStatus.DISCONNECTED
        self._logger.info(f"设备 {self.device_id} 已断开")
        return True

    def get_status(self) -> Dict[str, Any]:
        """
        获取设备状态。

        Returns:
            设备状态字典
        """
        if not self._modbus_client:
            return {"status": DeviceStatus.DISCONNECTED}

        try:
            status_value = self._modbus_client.read_holding_registers(
                self.REG_STATUS, 1
            )
            return {"status": DeviceStatus.CONNECTED, "raw_status": status_value}

        except Exception as e:
            self._logger.error(f"读取设备状态失败: {e}")
            return {"status": DeviceStatus.ERROR, "error": str(e)}

    def emergency_stop(self) -> bool:
        """
        执行紧急停止。

        Returns:
            急停是否成功
        """
        if not self._modbus_client:
            return False

        try:
            # 写入急停指令
            self._modbus_client.write_register(self.REG_CONTROL, 0x0001)
            self._logger.warning(f"设备 {self.device_id} 执行急停")
            return True

        except Exception as e:
            self._logger.error(f"急停执行失败: {e}")
            return False
```

#### 步骤2：注册驱动

在 `backend/drivers/__init__.py` 中注册新驱动：

```python
from .new_device_driver import NewDeviceDriver

DRIVER_REGISTRY = {
    "new_device": NewDeviceDriver,
    # ... 其他驱动
}
```

#### 步骤3：配置设备

在 `config/devices.yaml` 中添加设备配置：

```yaml
devices:
  - id: "new_device_01"
    type: "new_device"
    port: "/dev/ttyUSB0"
    baudrate: 9600
    timeout: 1.0
```

---

## 文档导航

| 文档 | 说明 |
|------|------|
| [驱动架构设计](./driver-architecture.md) | 驱动架构详细设计、类图、通信协议 |
| [驱动实现指南](./driver-implementation.md) | 驱动实现细节、代码示例、最佳实践 |

---

## 相关文档

- [返回开发者指南](../README.md)
- [API扩展指南](../api-extension.md)
- [模块开发指南](../module-development.md)
- [性能优化指南](../perf-optimization/README.md)

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本，从原大文件拆分创建 | Agent |

---

## 关联上下文
→ 关联：[驱动架构设计-BaseDevice基类](./driver-architecture.md#basedevice基类设计)
→ 关联：[驱动实现指南-Modbus通信封装](./driver-implementation.md#modbus通信封装)
→ 关联：[模块开发指南-设备驱动开发](../module-development.md#设备驱动开发)

---

*CAUC-SEP 自旋电子器件实验平台 | 开发者指南*
*版本 0.3.0 | (c) 2025-2026 版权所有*
