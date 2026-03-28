# 模块解耦最佳实践

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#模块解耦 #接口规范 #反模式 #测试策略 #依赖注入 #BaseDevice
- 关联模块：[依赖注入容器](./di-container.md)、[后端架构](../backend-arch/README.md)、[开发指南](../../12-developer-guide/README.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

> **文件名**: module-decoupling.md  
> **路径**: docs/technical-docs/03-system-architecture/dependency-injection/module-decoupling.md  
> **功能**: 模块接口规范、解耦原则、反模式警示与测试策略  
> **关键词**: 模块解耦、接口规范、反模式、测试策略、依赖注入  
> **作者**: CAUC-SEP技术团队  
> **创建日期**: 2026-03-28  
> **更新日期**: 2026-03-28  
> **版本**: v1.0.0  

---

## 目录

- [1. 模块接口规范](#1-模块接口规范)
- [2. 模块解耦最佳实践](#2-模块解耦最佳实践)
- [3. 反模式警示](#3-反模式警示)
- [4. 测试策略](#4-测试策略)
- [5. 相关文档](#5-相关文档)

---

## 1. 模块接口规范

### 1.1 Driver层接口规范

所有设备驱动必须继承统一的抽象基类,强制实现通用接口。

#### 1.1.1 抽象基类定义

```python
"""
硬件设备抽象基类

文件名: base_device.py
路径: backend/core/hardware/base_device.py
功能: 定义所有硬件设备的统一抽象接口
"""

from abc import ABC, abstractmethod
from typing import Any, Dict, Generic, TypeVar
from enum import Enum


class DeviceStatus(Enum):
    """设备状态枚举。"""
    DISCONNECTED = "disconnected"
    CONNECTING = "connecting"
    READY = "ready"
    BUSY = "busy"
    ERROR = "error"
    EMERGENCY_STOP = "emergency_stop"


DeviceStateType = TypeVar('DeviceStateType')


class BaseDevice(ABC, Generic[DeviceStateType]):
    """
    硬件设备抽象基类。

    所有设备驱动必须继承此类,并实现所有抽象方法。
    通过泛型参数支持不同设备的状态类型。

    接口规范:
    - connect(): 建立设备连接
    - disconnect(): 断开设备连接
    - read_status(): 读取设备状态
    - emergency_stop(): 执行紧急停止
    - reset_alarm(): 复位报警状态

    Attributes:
        device_id: 设备唯一标识符
        status: 设备当前状态

    Example:
        >>> class MotorDriver(BaseDevice[MotorState]):
        >>>     async def connect(self) -> bool:
        >>>         # 实现连接逻辑
        >>>         pass
    """

    def __init__(self, device_id: str) -> None:
        """
        初始化设备基类。

        Args:
            device_id: 设备唯一标识符
        """
        self.device_id = device_id
        self._status = DeviceStatus.DISCONNECTED
        self._state: DeviceStateType | None = None

    @property
    def status(self) -> DeviceStatus:
        """获取设备状态。"""
        return self._status

    @status.setter
    def status(self, value: DeviceStatus) -> None:
        """设置设备状态。"""
        self._status = value

    @property
    def state(self) -> DeviceStateType | None:
        """获取设备内部状态。"""
        return self._state

    @abstractmethod
    async def connect(self) -> bool:
        """
        建立设备连接。

        Returns:
            bool: 连接成功返回True,失败返回False

        Raises:
            ConnectionError: 连接失败时抛出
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
    async def read_status(self) -> Dict[str, Any]:
        """
        读取设备状态。

        Returns:
            Dict: 设备状态字典,至少包含:
                - status: 设备状态字符串
                - is_connected: 是否已连接
                - is_alarm: 是否处于报警状态
        """
        pass

    @abstractmethod
    async def emergency_stop(self) -> bool:
        """
        执行紧急停止。

        安全约束:
            - 急停指令必须具有最高执行优先级
            - 必须跳过通信队列立即执行
            - 失败时必须触发本地兜底逻辑

        Returns:
            bool: 急停执行成功返回True
        """
        pass

    @abstractmethod
    async def reset_alarm(self) -> bool:
        """
        复位报警状态。

        Returns:
            bool: 复位成功返回True
        """
        pass

    def is_connected(self) -> bool:
        """检查设备是否已连接。"""
        return self._status in (
            DeviceStatus.READY,
            DeviceStatus.BUSY
        )

    def is_alarm(self) -> bool:
        """检查设备是否处于报警状态。"""
        return self._status == DeviceStatus.ERROR
```

#### 1.1.2 接口实现示例

```python
"""
DM2C步进驱动器驱动

文件名: dm2c_driver.py
路径: backend/core/dm2c_driver.py
功能: 雷赛DM2C系列步进驱动器Modbus RTU通信驱动
"""

from typing import Any, Dict
from pymodbus.client import ModbusSerialClient

from core.hardware.base_device import BaseDevice, DeviceStatus


class DM2CDriver(BaseDevice['MotorState']):
    """
    DM2C步进驱动器驱动类。

    继承BaseDevice抽象基类,实现所有必需接口。
    """

    def __init__(self, device_id: str, port: str, slave_id: int = 1) -> None:
        """
        初始化DM2C驱动器。

        Args:
            device_id: 设备唯一标识符
            port: 串口路径
            slave_id: Modbus从站ID
        """
        super().__init__(device_id)
        self._port = port
        self._slave_id = slave_id
        self._client: ModbusSerialClient | None = None
        self._state = MotorState()

    async def connect(self) -> bool:
        """建立Modbus RTU连接。"""
        try:
            self._status = DeviceStatus.CONNECTING

            self._client = ModbusSerialClient(
                port=self._port,
                baudrate=9600,
                parity='N',
                stopbits=1,
                bytesize=8,
                timeout=1.0
            )

            connected = self._client.connect()

            if connected:
                self._status = DeviceStatus.READY
                return True
            else:
                self._status = DeviceStatus.ERROR
                return False

        except Exception as e:
            self._status = DeviceStatus.ERROR
            raise ConnectionError(f"连接失败: {e}") from e

    async def disconnect(self) -> bool:
        """断开Modbus连接。"""
        if self._client:
            self._client.close()
            self._client = None

        self._status = DeviceStatus.DISCONNECTED
        return True

    async def read_status(self) -> Dict[str, Any]:
        """读取设备状态。"""
        if not self._client:
            return {"status": "disconnected"}

        # 实现状态读取逻辑
        return {
            "status": self._status.value,
            "is_connected": self.is_connected(),
            "is_alarm": self.is_alarm()
        }

    async def emergency_stop(self) -> bool:
        """执行紧急停止。"""
        if not self._client:
            return False

        try:
            # 写入急停寄存器
            self._client.write_register(
                address=0x0200,
                value=1,
                slave=self._slave_id
            )
            self._status = DeviceStatus.EMERGENCY_STOP
            return True
        except Exception:
            return False

    async def reset_alarm(self) -> bool:
        """复位报警状态。"""
        if not self._client:
            return False

        try:
            # 写入复位寄存器
            self._client.write_register(
                address=0x0201,
                value=1,
                slave=self._slave_id
            )
            self._status = DeviceStatus.READY
            return True
        except Exception:
            return False


@dataclass
class MotorState:
    """电机状态数据类。"""
    position_mm: float = 0.0
    speed_mm_s: float = 0.0
    is_moving: bool = False
    alarm_code: int = 0
```

### 1.2 Service层接口规范

Service层通过抽象接口与Driver层交互,实现业务逻辑与硬件通信解耦。

#### 1.2.1 Service基类定义

```python
"""
服务基类

文件名: base_service.py
路径: backend/services/base_service.py
功能: 定义所有业务服务的统一基类
"""

import logging
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Any, Dict, Generic, TypeVar
from datetime import datetime

DriverType = TypeVar('DriverType')


@dataclass
class ServiceResult:
    """
    服务操作结果模型。

    统一的服务返回格式,包含操作状态、消息、数据等。

    Attributes:
        success: 操作是否成功
        message: 操作结果消息
        data: 返回数据
        error_code: 错误代码(失败时)
        execution_time_ms: 执行时间(毫秒)
        timestamp: 时间戳
    """
    success: bool
    message: str = ""
    data: Any = None
    error_code: int | None = None
    execution_time_ms: float | None = None
    timestamp: datetime = None

    def __post_init__(self):
        if self.timestamp is None:
            self.timestamp = datetime.now()


class BaseService(ABC, Generic[DriverType]):
    """
    业务服务抽象基类。

    所有业务服务必须继承此类,提供统一的服务接口规范。

    接口规范:
    - register_driver(): 注册驱动实例(依赖注入入口)
    - get_driver(): 获取驱动实例
    - handle_exception(): 异常处理

    Attributes:
        _logger: 日志记录器
        _drivers: 驱动实例字典

    Example:
        >>> class MotorService(BaseService[DM2CDriver]):
        >>>     def __init__(self):
        >>>         super().__init__("MotorService")
    """

    def __init__(self, service_name: str) -> None:
        """
        初始化服务基类。

        Args:
            service_name: 服务名称
        """
        self._service_name = service_name
        self._logger = logging.getLogger(f"services.{service_name}")
        self._drivers: Dict[str, DriverType] = {}

    def register_driver(
        self,
        device_id: str,
        driver: DriverType
    ) -> None:
        """
        注册驱动实例(依赖注入入口)。

        Args:
            device_id: 设备ID
            driver: 驱动实例
        """
        self._drivers[device_id] = driver
        self._logger.info(f"驱动已注册: device_id={device_id}")

    def get_driver(self, device_id: str) -> DriverType | None:
        """
        获取驱动实例。

        Args:
            device_id: 设备ID

        Returns:
            驱动实例,不存在则返回None
        """
        return self._drivers.get(device_id)

    def has_driver(self, device_id: str) -> bool:
        """检查驱动是否已注册。"""
        return device_id in self._drivers

    @abstractmethod
    async def handle_exception(
        self,
        exception: Exception,
        device_id: str,
        operation: str
    ) -> ServiceResult:
        """
        异常处理方法。

        子类必须实现此方法,提供统一的异常处理逻辑。

        Args:
            exception: 异常实例
            device_id: 设备ID
            operation: 操作名称

        Returns:
            ServiceResult: 异常处理结果
        """
        pass

    def log_operation(
        self,
        operation: str,
        device_id: str,
        parameters: Dict[str, Any] | None = None,
        result: str = "unknown",
        execution_time_ms: float | None = None
    ) -> None:
        """
        记录操作日志。

        Args:
            operation: 操作名称
            device_id: 设备ID
            parameters: 操作参数
            result: 操作结果
            execution_time_ms: 执行时间
        """
        log_data = {
            "service": self._service_name,
            "operation": operation,
            "device_id": device_id,
            "result": result,
            "execution_time_ms": execution_time_ms
        }

        if parameters:
            log_data["parameters"] = parameters

        self._logger.info(f"操作日志: {log_data}")
```

### 1.3 前端API服务接口规范

前端API服务类通过继承基类实现统一的请求处理、异常处理、响应解包。

#### 1.3.1 API服务基类定义

```typescript
/**
 * API服务基类
 *
 * @file base-api-service.ts
 * @path frontend/src/api/services/base-api-service.ts
 * @description 所有API服务类的基类,提供统一的请求处理能力
 */

import { axios } from '@/utils/request'
import { unwrapResponse } from '@/utils/unwrapResponse'
import type { AxiosInstance, AxiosRequestConfig, AxiosResponse } from 'axios'

/**
 * API服务配置接口
 */
export interface ApiServiceConfig {
  /** API基础路径 */
  basePath: string
  /** 请求超时时间(毫秒) */
  timeout?: number
  /** 重试次数 */
  retries?: number
  /** 是否启用缓存 */
  useCache?: boolean
}

/**
 * API服务基类
 *
 * 所有API服务类必须继承此类,提供统一的:
 * - 请求拦截
 * - 响应解包
 * - 异常重试
 * - 错误处理
 *
 * @example
 * ```typescript
 * class MotorApiService extends BaseApiService {
 *   constructor() {
 *     super({ basePath: '/motor', timeout: 30000 })
 *   }
 *
 *   async absoluteMove(request: MotorMoveRequest): Promise<boolean> {
 *     return this.post('/move', request)
 *   }
 * }
 * ```
 */
export abstract class BaseApiService {
  protected readonly axiosInstance: AxiosInstance
  protected readonly config: ApiServiceConfig

  /**
   * 创建API服务实例
   * @param config - API服务配置
   */
  constructor(config: ApiServiceConfig) {
    this.config = {
      timeout: 30000,
      retries: 3,
      useCache: false,
      ...config,
    }
    this.axiosInstance = axios
  }

  /**
   * 发送GET请求
   *
   * @param path - 请求路径(相对于basePath)
   * @param params - 查询参数
   * @param config - 额外配置
   * @returns Promise<T> 响应数据
   */
  protected async get<T>(
    path: string,
    params?: Record<string, unknown>,
    config?: AxiosRequestConfig
  ): Promise<T> {
    const url = `${this.config.basePath}${path}`

    const response: AxiosResponse = await this.axiosInstance.get(url, {
      params,
      timeout: this.config.timeout,
      ...config,
    })

    return unwrapResponse(response)
  }

  /**
   * 发送POST请求
   *
   * @param path - 请求路径(相对于basePath)
   * @param data - 请求体数据
   * @param config - 额外配置
   * @returns Promise<T> 响应数据
   */
  protected async post<T>(
    path: string,
    data?: unknown,
    config?: AxiosRequestConfig
  ): Promise<T> {
    const url = `${this.config.basePath}${path}`

    const response: AxiosResponse = await this.axiosInstance.post(url, data, {
      timeout: this.config.timeout,
      ...config,
    })

    return unwrapResponse(response)
  }

  /**
   * 发送PUT请求
   *
   * @param path - 请求路径(相对于basePath)
   * @param data - 请求体数据
   * @param config - 额外配置
   * @returns Promise<T> 响应数据
   */
  protected async put<T>(
    path: string,
    data?: unknown,
    config?: AxiosRequestConfig
  ): Promise<T> {
    const url = `${this.config.basePath}${path}`

    const response: AxiosResponse = await this.axiosInstance.put(url, data, {
      timeout: this.config.timeout,
      ...config,
    })

    return unwrapResponse(response)
  }

  /**
   * 发送DELETE请求
   *
   * @param path - 请求路径(相对于basePath)
   * @param config - 额外配置
   * @returns Promise<T> 响应数据
   */
  protected async delete<T>(
    path: string,
    config?: AxiosRequestConfig
  ): Promise<T> {
    const url = `${this.config.basePath}${path}`

    const response: AxiosResponse = await this.axiosInstance.delete(url, {
      timeout: this.config.timeout,
      ...config,
    })

    return unwrapResponse(response)
  }
}
```

---

## 2. 模块解耦最佳实践

### 2.1 解耦原则

| 原则 | 说明 | 实现方式 |
|------|------|----------|
| **依赖倒置** | 高层模块不依赖低层模块,都依赖抽象 | 抽象基类、接口定义 |
| **接口隔离** | 使用多个专用接口,而非单一总接口 | 细粒度接口定义 |
| **依赖注入** | 通过外部注入依赖,而非内部创建 | FastAPI Depends、工厂函数 |
| **控制反转** | 将依赖创建控制权交给容器 | DeviceRegistry、ServiceRegistry |

### 2.2 解耦架构图

```mermaid
graph TB
    subgraph "解耦前(紧耦合)"
        A1[API层] -->|直接实例化| B1[Service层]
        B1 -->|直接实例化| C1[Driver层]
        C1 -->|直接实例化| D1[硬件]
    end

    subgraph "解耦后(松耦合)"
        A2[API层] -->|依赖注入| DI[DI容器]
        B2[Service层] -->|依赖注入| DI
        C2[Driver层] -->|注册| DI
        D2[硬件] -->|注册| DI

        DI -->|注入| A2
        DI -->|注入| B2
    end

    style A1 fill:#ffcdd2
    style B1 fill:#ffcdd2
    style C1 fill:#ffcdd2
    style A2 fill:#c8e6c9
    style B2 fill:#c8e6c9
    style C2 fill:#c8e6c9
    style DI fill:#e1f5fe
```

### 2.3 解耦实践清单

#### 2.3.1 API层解耦

```python
# ❌ 错误:API层直接实例化Service
@router.post("/move")
async def move_motor(request: MoveRequest):
    service = MotorAdvancedService()  # 紧耦合!
    result = await service.execute_absolute_move(request)
    return success_response(data=result)


# ✅ 正确:API层通过依赖注入获取Service
@router.post("/move")
async def move_motor(
    request: MoveRequest,
    service: MotorServiceDep,  # 依赖注入
):
    result = await service.execute_absolute_move(request)
    return success_response(data=result)
```

#### 2.3.2 Service层解耦

```python
# ❌ 错误:Service层直接实例化Driver
class MotorAdvancedService:
    def __init__(self):
        self._driver = DM2CDriver(port="COM3", slave_id=1)  # 紧耦合!


# ✅ 正确:Service层通过依赖注入获取Driver
class MotorAdvancedService:
    def __init__(self):
        self._drivers: dict[str, DM2CDriver] = {}

    def register_driver(self, device_id: str, driver: DM2CDriver):
        """依赖注入入口。"""
        self._drivers[device_id] = driver
```

#### 2.3.3 Driver层解耦

```python
# ❌ 错误:Driver层包含业务逻辑
class DM2CDriver:
    async def move_absolute(self, position: int, speed: int):
        if position > 50000:  # 业务逻辑!
            raise ValueError("超出限位")
        # ... 硬件操作


# ✅ 正确:Driver层仅负责硬件通信
class DM2CDriver(BaseDevice[MotorState]):
    async def move_absolute(self, position: int, speed: int):
        """仅负责硬件通信,不包含业务逻辑。"""
        # 直接写入寄存器,不进行业务判断
        await self._write_position_registers(position, speed)
```

### 2.4 依赖关系可视化

```mermaid
graph LR
    subgraph "解耦后的依赖关系"
        API[API层] -->|依赖| I1[IService接口]
        SVC[Service层] -->|实现| I1
        SVC -->|依赖| I2[IDriver接口]
        DRV[Driver层] -->|实现| I2
    end

    style API fill:#e1f5fe
    style SVC fill:#e8f5e9
    style DRV fill:#fff3e0
    style I1 fill:#f3e5f5
    style I2 fill:#f3e5f5
```

---

## 3. 反模式警示

### 3.1 反模式清单

| 反模式ID | 名称 | 描述 | 风险等级 | 修正方案 |
|----------|------|------|----------|----------|
| DI-001 | 直接实例化依赖 | 在类内部直接实例化依赖对象 | 高 | 使用依赖注入 |
| DI-002 | 服务定位器模式 | 在类内部主动查找依赖 | 中 | 使用构造函数注入 |
| DI-003 | 循环依赖 | A依赖B,B依赖A | 致命 | 重构设计,消除循环 |
| DI-004 | 过度注入 | 一个类注入过多依赖(>5个) | 中 | 拆分职责 |
| DI-005 | 注入具体实现 | 注入具体类而非接口 | 高 | 注入抽象接口 |
| DI-006 | 全局状态滥用 | 过度使用全局变量 | 中 | 使用依赖注入容器 |

### 3.2 反模式示例与修正

#### 反模式 DI-001:直接实例化依赖

```python
# ❌ 错误示例:直接实例化依赖
class MotorAdvancedService:
    def __init__(self):
        # 紧耦合:直接实例化Driver
        self._driver = DM2CDriver(port="COM3", slave_id=1)

    async def move(self, position: int):
        return await self._driver.move_absolute(position, 500)


# ✅ 正确示例:通过依赖注入
class MotorAdvancedService:
    def __init__(self):
        # 松耦合:通过依赖注入获取Driver
        self._drivers: dict[str, DM2CDriver] = {}

    def register_driver(self, device_id: str, driver: DM2CDriver):
        """依赖注入入口。"""
        self._drivers[device_id] = driver

    async def move(self, device_id: str, position: int):
        driver = self._drivers.get(device_id)
        if driver is None:
            raise RuntimeError(f"设备未注册: {device_id}")
        return await driver.move_absolute(position, 500)
```

#### 反模式 DI-003:循环依赖

```python
# ❌ 错误示例:循环依赖
class ServiceA:
    def __init__(self):
        self._service_b = ServiceB()  # A依赖B

class ServiceB:
    def __init__(self):
        self._service_a = ServiceA()  # B依赖A,循环依赖!


# ✅ 正确示例:消除循环依赖
class ServiceA:
    def __init__(self, service_b: 'ServiceB'):
        self._service_b = service_b  # 通过构造函数注入

class ServiceB:
    # B不再依赖A,通过事件或回调通信
    pass

# 或者使用中介者模式
class Mediator:
    def __init__(self):
        self._service_a: ServiceA | None = None
        self._service_b: ServiceB | None = None
```

---

## 4. 测试策略

### 4.1 依赖注入测试优势

依赖注入模式显著提升代码可测试性:

| 测试类型 | 无依赖注入 | 有依赖注入 |
|----------|------------|------------|
| 单元测试 | 难以Mock依赖 | 轻松注入Mock对象 |
| 集成测试 | 需要真实依赖 | 可注入测试替身 |
| 端到端测试 | 无法隔离测试 | 可注入Stub实现 |

### 4.2 单元测试示例

```python
"""
电机服务单元测试

文件名: test_motor_service.py
路径: backend/tests/services/test_motor_service.py
"""

import pytest
from unittest.mock import AsyncMock, MagicMock

from services.motor_advanced_service import MotorAdvancedService
from core.dm2c_driver import DM2CDriver
from schemas.motor import MoveRequest


@pytest.fixture
def mock_driver():
    """创建Mock驱动实例。"""
    driver = MagicMock(spec=DM2CDriver)
    driver.is_connected = MagicMock(return_value=True)
    driver.is_alarm = MagicMock(return_value=False)
    driver.move_absolute = AsyncMock(return_value=True)
    return driver


@pytest.fixture
def motor_service(mock_driver):
    """创建服务实例并注入Mock驱动。"""
    service = MotorAdvancedService()
    service.register_driver("stepper_01", mock_driver)
    return service


@pytest.mark.asyncio
async def test_execute_absolute_move_success(motor_service, mock_driver):
    """测试绝对定位运动成功场景。"""
    # 准备测试数据
    request = MoveRequest(
        device_id="stepper_01",
        target_position=10000,
        speed=500
    )

    # 执行测试
    result = await motor_service.execute_absolute_move(request)

    # 验证结果
    assert result["success"] is True
    assert result["target_position"] == 10000

    # 验证Driver方法被调用
    mock_driver.move_absolute.assert_called_once_with(
        position=10000,
        speed=500
    )


@pytest.mark.asyncio
async def test_execute_absolute_move_device_not_registered(motor_service):
    """测试设备未注册场景。"""
    request = MoveRequest(
        device_id="unknown_device",
        target_position=10000,
        speed=500
    )

    # 验证抛出异常
    with pytest.raises(RuntimeError, match="设备未注册"):
        await motor_service.execute_absolute_move(request)


@pytest.mark.asyncio
async def test_execute_absolute_move_device_disconnected(motor_service, mock_driver):
    """测试设备未连接场景。"""
    mock_driver.is_connected.return_value = False

    request = MoveRequest(
        device_id="stepper_01",
        target_position=10000,
        speed=500
    )

    with pytest.raises(RuntimeError, match="设备未连接"):
        await motor_service.execute_absolute_move(request)
```

### 4.3 集成测试示例

```python
"""
电机API集成测试

文件名: test_motor_api.py
路径: backend/tests/api/test_motor_api.py
"""

import pytest
from fastapi.testclient import TestClient
from unittest.mock import AsyncMock, MagicMock

from main import app
from services.motor_advanced_service import get_motor_service


@pytest.fixture
def client():
    """创建测试客户端。"""
    return TestClient(app)


@pytest.fixture
def mock_motor_service():
    """创建Mock服务实例。"""
    service = MagicMock()
    service.execute_absolute_move = AsyncMock(return_value={
        "success": True,
        "target_position": 10000
    })
    return service


def test_move_motor_success(client, mock_motor_service, monkeypatch):
    """测试电机运动API成功场景。"""
    # 替换依赖注入工厂函数
    def mock_get_motor_service():
        return mock_motor_service

    monkeypatch.setattr(
        "api.motor.get_motor_service",
        mock_get_motor_service
    )

    # 发送请求
    response = client.post(
        "/api/v1/motor/move",
        json={
            "device_id": "stepper_01",
            "target_position": 10000,
            "speed": 500
        }
    )

    # 验证响应
    assert response.status_code == 200
    data = response.json()
    assert data["success"] is True
    assert data["data"]["target_position"] == 10000
```

---

## 5. 相关文档

- [依赖注入容器设计](./di-container.md)
- [README](./README.md)
- [后端架构设计](../后端架构.md)
- [整体架构设计](../整体架构设计.md)
- [API接口文档](../../07-api-reference/)
- [开发指南](../../12-developer-guide/)

---

## 关联上下文

→ 关联：[依赖注入容器-设备注册表设计](./di-container.md#设备注册表设计)
→ 关联：[依赖注入容器-服务注册表设计](./di-container.md#服务注册表设计)
→ 关联：[后端架构-Driver层职责](../backend-architecture.md#driver层职责)

---

## 附录:依赖注入检查清单

### 代码提交前依赖注入检查

```markdown
## 依赖注入合规性检查清单

### 依赖注入检查
□ API层未直接实例化Service
□ Service层未直接实例化Driver
□ 所有依赖通过Depends或工厂函数注入
□ 使用抽象接口而非具体实现
□ 未出现循环依赖

### 单例管理检查
□ 设备驱动通过DeviceRegistry管理
□ 业务服务通过全局变量+工厂函数管理
□ 单例实例线程安全
□ 单例初始化在应用启动时完成

### 接口规范检查
□ Driver层继承BaseDevice抽象基类
□ Service层继承BaseService基类
□ 前端API服务继承BaseApiService
□ 所有接口包含完整类型注解

### 测试覆盖检查
□ 单元测试可注入Mock对象
□ 集成测试可替换依赖实现
□ 测试覆盖率≥80%
```

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 初始版本 |

---

**文档结束**

*本文档遵循CAUC-SEP项目文档规范,所有代码示例均来自项目实际实现。*
