# 依赖注入容器设计

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#FastAPI-Depends #DeviceRegistry #ServiceRegistry #单例管理 #依赖注入
- 关联模块：[依赖注入概述](./README.md)、[模块解耦](./module-decoupling.md)、[后端架构](../backend-arch/README.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

> **文件名**: di-container.md  
> **路径**: docs/technical-docs/03-system-architecture/dependency-injection/di-container.md  
> **功能**: 依赖注入容器设计与实现详解  
> **关键词**: FastAPI Depends、DeviceRegistry、ServiceRegistry、单例管理、依赖注入  
> **作者**: CAUC-SEP技术团队  
> **创建日期**: 2026-03-28  
> **更新日期**: 2026-03-28  
> **版本**: v1.0.0  

---

## 目录

- [1. FastAPI Depends机制](#1-fastapi-depends机制)
- [2. 设备注册表设计](#2-设备注册表设计)
- [3. 服务注册表设计](#3-服务注册表设计)
- [4. 单例管理模式](#4-单例管理模式)
- [5. 相关文档](#5-相关文档)

---

## 1. FastAPI Depends机制

FastAPI的依赖注入系统是本项目的核心DI容器,通过`Depends`函数实现自动依赖解析和注入。

### 1.1 依赖注入流程

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant FastAPI as FastAPI框架
    participant Depends as Depends机制
    participant Factory as 工厂函数
    participant Service as Service实例

    Client->>FastAPI: HTTP请求
    FastAPI->>Depends: 解析依赖参数
    Depends->>Factory: 调用工厂函数
    Factory->>Service: 获取/创建实例
    Service-->>Factory: 返回实例
    Factory-->>Depends: 返回实例
    Depends-->>FastAPI: 注入到路由函数
    FastAPI->>Service: 调用业务方法
    Service-->>FastAPI: 返回结果
    FastAPI-->>Client: HTTP响应
```

### 1.2 依赖注入函数规范

所有依赖注入函数必须遵循以下规范:

```python
"""
依赖注入函数规范

文件名: dependencies.py
路径: backend/api/dependencies.py
功能: 定义所有依赖注入工厂函数
"""

from typing import Annotated
from fastapi import Depends, HTTPException

from core.device_management.device_registry import DeviceRegistry
from core.dm2c_driver import DM2CDriver
from services.motor_advanced_service import MotorAdvancedService, get_motor_service


# ==================== 常量定义 ====================

MOTOR_DEVICE_ID = "stepper_01"
ELECTROMAGNET_DEVICE_ID = "electromagnet_01"


# ==================== Driver层依赖注入 ====================

def get_motor_driver() -> DM2CDriver:
    """
    获取电机驱动器实例(依赖注入)。

    从设备注册表中获取驱动器单例实例,实现API层与Driver层解耦。

    Returns:
        DM2CDriver: 电机驱动器实例

    Raises:
        HTTPException: 当驱动器未初始化时抛出503错误

    Example:
        >>> @router.post("/move")
        >>> async def move(
        >>>     driver: Annotated[DM2CDriver, Depends(get_motor_driver)]
        >>> ):
        >>>     await driver.move_absolute(1000, 500)
    """
    if not DeviceRegistry.has_device(MOTOR_DEVICE_ID):
        raise HTTPException(
            status_code=503,
            detail={
                "code": "DEVICE_NOT_INITIALIZED",
                "message": "电机驱动器未初始化,请先连接设备",
                "device_id": MOTOR_DEVICE_ID
            }
        )

    driver = DeviceRegistry.get_device(MOTOR_DEVICE_ID)
    if not isinstance(driver, DM2CDriver):
        raise HTTPException(
            status_code=500,
            detail={
                "code": "DEVICE_TYPE_MISMATCH",
                "message": "设备类型不匹配",
                "expected": "DM2CDriver",
                "actual": type(driver).__name__
            }
        )

    return driver


# ==================== Service层依赖注入 ====================

def get_motor_service() -> MotorAdvancedService:
    """
    获取电机控制服务实例(依赖注入)。

    返回全局单例服务实例,确保整个应用共享同一服务状态。

    Returns:
        MotorAdvancedService: 电机控制服务实例

    Note:
        Service实例为全局单例,内部维护设备状态缓存,
        多个API路由共享同一实例,确保状态一致性。
    """
    from services.motor_advanced_service import _motor_service_instance

    if _motor_service_instance is None:
        # 延迟初始化:首次调用时创建实例
        from services.motor_advanced_service import MotorAdvancedService
        _motor_service_instance = MotorAdvancedService()

    return _motor_service_instance


# ==================== 类型别名定义 ====================

# 使用Annotated类型别名简化注入声明
MotorDriverDep = Annotated[DM2CDriver, Depends(get_motor_driver)]
MotorServiceDep = Annotated[MotorAdvancedService, Depends(get_motor_service)]
```

### 1.3 依赖注入使用示例

```python
"""
电机控制API路由

文件名: motor.py
路径: backend/api/motor.py
功能: 电机控制API路由定义
"""

from fastapi import APIRouter
from api.dependencies import MotorDriverDep, MotorServiceDep
from api.schemas import MoveRequest, MoveResponse
from api.response_wrapper import success_response

router = APIRouter(prefix="/api/v1/motor", tags=["Motor Control"])


@router.post("/move", response_model=MoveResponse)
async def move_motor(
    request: MoveRequest,
    service: MotorServiceDep,  # 依赖注入Service
):
    """
    执行电机绝对定位运动。

    通过依赖注入获取Service实例,API层不直接实例化Service。
    """
    result = await service.execute_absolute_move(request)
    return success_response(data=result)


@router.get("/status")
async def get_motor_status(
    driver: MotorDriverDep,  # 依赖注入Driver(急停接口例外)
):
    """
    获取电机实时状态。

    通过依赖注入获取Driver实例,直接读取硬件状态。
    """
    status = await driver.read_status()
    return success_response(data=status)
```

---

## 2. 设备注册表设计

设备注册表(DeviceRegistry)是管理所有硬件驱动实例的核心容器,提供统一的设备注册、获取、生命周期管理能力。

### 2.1 注册表架构

```mermaid
graph TB
    subgraph "设备注册表"
        REG[DeviceRegistry]
        DEVICES[设备字典 _devices]
        STATUS[设备状态 _device_status]
    end

    subgraph "注册流程"
        INIT[应用启动]
        CREATE[创建Driver实例]
        CONNECT[建立硬件连接]
        REGISTER[注册到Registry]
    end

    subgraph "获取流程"
        API[API层请求]
        GET[Registry.get_device]
        RETURN[返回实例]
    end

    INIT --> CREATE
    CREATE --> CONNECT
    CONNECT --> REGISTER
    REGISTER --> REG
    REG --> DEVICES

    API --> GET
    GET --> DEVICES
    DEVICES --> RETURN
```

### 2.2 注册表实现

```python
"""
设备注册表

文件名: device_registry.py
路径: backend/core/device_management/device_registry.py
功能: 管理所有硬件设备驱动实例的全局注册表
"""

import logging
from typing import Any, Dict, Optional
from threading import Lock
from enum import Enum

logger = logging.getLogger(__name__)


class DeviceStatus(Enum):
    """设备状态枚举。"""
    DISCONNECTED = "disconnected"
    CONNECTING = "connecting"
    CONNECTED = "connected"
    ERROR = "error"
    EMERGENCY_STOP = "emergency_stop"


class DeviceRegistry:
    """
    设备注册表(单例模式)。

    提供全局统一的设备管理能力,包括:
    - 设备注册与注销
    - 设备实例获取
    - 设备状态查询
    - 设备生命周期管理

    线程安全:使用互斥锁保护设备字典操作。

    Attributes:
        _devices: 设备实例字典 {device_id: device_instance}
        _device_status: 设备状态字典 {device_id: DeviceStatus}
        _lock: 线程安全锁

    Example:
        >>> # 注册设备
        >>> driver = DM2CDriver(port="COM3", slave_id=1)
        >>> DeviceRegistry.register("stepper_01", driver)
        >>>
        >>> # 获取设备
        >>> driver = DeviceRegistry.get_device("stepper_01")
        >>> await driver.move_absolute(1000, 500)
    """

    _instance: Optional['DeviceRegistry'] = None
    _lock: Lock = Lock()

    def __new__(cls) -> 'DeviceRegistry':
        """单例模式:确保全局只有一个注册表实例。"""
        if cls._instance is None:
            with cls._lock:
                if cls._instance is None:
                    cls._instance = super().__new__(cls)
                    cls._instance._devices: Dict[str, Any] = {}
                    cls._instance._device_status: Dict[str, DeviceStatus] = {}
                    cls._instance._device_locks: Dict[str, Lock] = {}
        return cls._instance

    @classmethod
    def register(
        cls,
        device_id: str,
        device: Any,
        auto_connect: bool = True
    ) -> bool:
        """
        注册设备到注册表。

        Args:
            device_id: 设备唯一标识符
            device: 设备驱动实例
            auto_connect: 是否自动建立连接,默认True

        Returns:
            bool: 注册成功返回True

        Raises:
            ValueError: 设备ID已存在或设备实例无效

        Example:
            >>> driver = DM2CDriver(port="COM3", slave_id=1)
            >>> DeviceRegistry.register("stepper_01", driver)
            True
        """
        instance = cls()

        with instance._lock:
            if device_id in instance._devices:
                logger.warning(f"设备ID已存在,将覆盖: {device_id}")

            # 验证设备实例
            if not hasattr(device, 'connect') or not hasattr(device, 'disconnect'):
                raise ValueError(
                    f"设备实例无效,必须实现 connect 和 disconnect 方法: {type(device)}"
                )

            instance._devices[device_id] = device
            instance._device_status[device_id] = DeviceStatus.DISCONNECTED
            instance._device_locks[device_id] = Lock()

            logger.info(f"设备已注册: device_id={device_id}, type={type(device).__name__}")

            # 自动连接
            if auto_connect:
                try:
                    import asyncio
                    asyncio.create_task(cls._auto_connect(device_id, device))
                except Exception as e:
                    logger.error(f"自动连接失败: {e}", exc_info=True)

            return True

    @classmethod
    async def _auto_connect(cls, device_id: str, device: Any) -> None:
        """自动连接设备(内部方法)。"""
        instance = cls()
        instance._device_status[device_id] = DeviceStatus.CONNECTING

        try:
            success = await device.connect()
            if success:
                instance._device_status[device_id] = DeviceStatus.CONNECTED
                logger.info(f"设备自动连接成功: {device_id}")
            else:
                instance._device_status[device_id] = DeviceStatus.ERROR
                logger.error(f"设备自动连接失败: {device_id}")
        except Exception as e:
            instance._device_status[device_id] = DeviceStatus.ERROR
            logger.error(f"设备自动连接异常: {device_id}, error={e}", exc_info=True)

    @classmethod
    def get_device(cls, device_id: str) -> Optional[Any]:
        """
        获取设备实例。

        Args:
            device_id: 设备唯一标识符

        Returns:
            设备实例,不存在则返回None

        Example:
            >>> driver = DeviceRegistry.get_device("stepper_01")
            >>> if driver:
            >>>     await driver.move_absolute(1000, 500)
        """
        instance = cls()
        return instance._devices.get(device_id)

    @classmethod
    def has_device(cls, device_id: str) -> bool:
        """
        检查设备是否已注册。

        Args:
            device_id: 设备唯一标识符

        Returns:
            bool: 已注册返回True
        """
        instance = cls()
        return device_id in instance._devices

    @classmethod
    def get_device_status(cls, device_id: str) -> DeviceStatus:
        """
        获取设备状态。

        Args:
            device_id: 设备唯一标识符

        Returns:
            DeviceStatus: 设备状态枚举
        """
        instance = cls()
        return instance._device_status.get(device_id, DeviceStatus.DISCONNECTED)

    @classmethod
    def set_device_status(cls, device_id: str, status: DeviceStatus) -> None:
        """
        设置设备状态。

        Args:
            device_id: 设备唯一标识符
            status: 设备状态
        """
        instance = cls()
        instance._device_status[device_id] = status
        logger.info(f"设备状态更新: device_id={device_id}, status={status.value}")

    @classmethod
    async def unregister(cls, device_id: str) -> bool:
        """
        注销设备。

        先断开设备连接,再从注册表中移除。

        Args:
            device_id: 设备唯一标识符

        Returns:
            bool: 注销成功返回True
        """
        instance = cls()

        with instance._lock:
            if device_id not in instance._devices:
                logger.warning(f"设备不存在,无法注销: {device_id}")
                return False

            device = instance._devices[device_id]

            # 断开连接
            try:
                await device.disconnect()
                logger.info(f"设备已断开连接: {device_id}")
            except Exception as e:
                logger.error(f"设备断开连接失败: {device_id}, error={e}", exc_info=True)

            # 从注册表移除
            del instance._devices[device_id]
            del instance._device_status[device_id]
            del instance._device_locks[device_id]

            logger.info(f"设备已注销: {device_id}")
            return True

    @classmethod
    def list_devices(cls) -> Dict[str, Dict[str, Any]]:
        """
        列出所有已注册设备。

        Returns:
            Dict: 设备信息字典 {device_id: {type, status}}
        """
        instance = cls()
        return {
            device_id: {
                "type": type(device).__name__,
                "status": instance._device_status.get(device_id, DeviceStatus.DISCONNECTED).value
            }
            for device_id, device in instance._devices.items()
        }

    @classmethod
    async def emergency_stop_all(cls) -> Dict[str, bool]:
        """
        执行所有设备紧急停止。

        Returns:
            Dict: 各设备急停结果 {device_id: success}
        """
        instance = cls()
        results = {}

        for device_id, device in instance._devices.items():
            try:
                success = await device.emergency_stop()
                results[device_id] = success
                instance._device_status[device_id] = DeviceStatus.EMERGENCY_STOP
                logger.critical(f"[EMERGENCY_STOP] 设备急停: device_id={device_id}, success={success}")
            except Exception as e:
                results[device_id] = False
                logger.critical(f"[EMERGENCY_STOP] 设备急停失败: device_id={device_id}, error={e}", exc_info=True)

        return results


# 全局注册表实例
_device_registry: Optional[DeviceRegistry] = None


def get_device_registry() -> DeviceRegistry:
    """
    获取全局设备注册表实例。

    Returns:
        DeviceRegistry: 设备注册表单例
    """
    global _device_registry
    if _device_registry is None:
        _device_registry = DeviceRegistry()
    return _device_registry
```

---

## 3. 服务注册表设计

服务注册表(ServiceRegistry)管理所有业务服务实例,提供统一的服务生命周期管理。

```python
"""
服务注册表

文件名: service_registry.py
路径: backend/services/service_registry.py
功能: 管理所有业务服务实例的全局注册表
"""

import logging
from typing import Any, Dict, Optional, Type, TypeVar
from threading import Lock

logger = logging.getLogger(__name__)

T = TypeVar('T')


class ServiceRegistry:
    """
    服务注册表(单例模式)。

    提供全局统一的服务管理能力,包括:
    - 服务注册与获取
    - 服务生命周期管理
    - 服务依赖解析

    Attributes:
        _services: 服务实例字典 {service_name: service_instance}
        _service_types: 服务类型字典 {service_name: service_class}

    Example:
        >>> # 注册服务
        >>> ServiceRegistry.register("motor_service", MotorAdvancedService())
        >>>
        >>> # 获取服务
        >>> service = ServiceRegistry.get_service("motor_service")
    """

    _instance: Optional['ServiceRegistry'] = None
    _lock: Lock = Lock()

    def __new__(cls) -> 'ServiceRegistry':
        """单例模式:确保全局只有一个注册表实例。"""
        if cls._instance is None:
            with cls._lock:
                if cls._instance is None:
                    cls._instance = super().__new__(cls)
                    cls._instance._services: Dict[str, Any] = {}
                    cls._instance._service_types: Dict[str, Type] = {}
        return cls._instance

    @classmethod
    def register(
        cls,
        service_name: str,
        service: Any,
        override: bool = False
    ) -> bool:
        """
        注册服务到注册表。

        Args:
            service_name: 服务名称
            service: 服务实例
            override: 是否覆盖已存在的服务,默认False

        Returns:
            bool: 注册成功返回True

        Raises:
            ValueError: 服务名称已存在且不允许覆盖
        """
        instance = cls()

        with instance._lock:
            if service_name in instance._services and not override:
                raise ValueError(f"服务名称已存在: {service_name}")

            instance._services[service_name] = service
            instance._service_types[service_name] = type(service)

            logger.info(
                f"服务已注册: name={service_name}, type={type(service).__name__}"
            )
            return True

    @classmethod
    def get_service(cls, service_name: str) -> Optional[Any]:
        """
        获取服务实例。

        Args:
            service_name: 服务名称

        Returns:
            服务实例,不存在则返回None
        """
        instance = cls()
        return instance._services.get(service_name)

    @classmethod
    def get_service_typed(cls, service_name: str, service_type: Type[T]) -> Optional[T]:
        """
        获取服务实例(带类型检查)。

        Args:
            service_name: 服务名称
            service_type: 期望的服务类型

        Returns:
            服务实例,不存在或类型不匹配则返回None
        """
        instance = cls()
        service = instance._services.get(service_name)

        if service is not None and isinstance(service, service_type):
            return service

        return None

    @classmethod
    def has_service(cls, service_name: str) -> bool:
        """检查服务是否已注册。"""
        instance = cls()
        return service_name in instance._services

    @classmethod
    def list_services(cls) -> Dict[str, str]:
        """列出所有已注册服务。"""
        instance = cls()
        return {
            name: type(service).__name__
            for name, service in instance._services.items()
        }
```

---

## 4. 单例管理模式

### 4.1 单例模式设计原则

CAUC-SEP项目中,以下组件采用单例模式管理:

| 组件类型 | 单例管理方式 | 生命周期 | 线程安全 |
|----------|--------------|----------|----------|
| 设备驱动 | DeviceRegistry | 应用启动至关闭 | 是(互斥锁) |
| 业务服务 | 全局变量 + 工厂函数 | 应用启动至关闭 | 是(延迟初始化) |
| 数据库连接 | DataStorage单例 | 应用启动至关闭 | 是(连接池) |
| 配置管理 | ConfigManager单例 | 应用启动至关闭 | 是(只读) |

### 4.2 Service单例管理

#### 4.2.1 全局变量 + 工厂函数模式

```python
"""
电机控制服务单例管理

文件名: motor_advanced_service.py
路径: backend/services/motor_advanced_service.py
功能: 步进电机控制业务逻辑服务,全局单例管理
"""

import logging
from typing import Optional

logger = logging.getLogger(__name__)


class MotorAdvancedService:
    """
    步进电机高级控制服务。

    全局单例模式,确保整个应用共享同一服务实例。
    """

    def __init__(self) -> None:
        """初始化服务。"""
        self._logger = logging.getLogger(__name__)
        self._drivers: dict[str, Any] = {}
        # ... 其他初始化逻辑

    # ... 业务方法实现


# ==================== 单例管理 ====================

# 全局服务实例(模块级变量)
_motor_service_instance: Optional[MotorAdvancedService] = None


def get_motor_service() -> MotorAdvancedService:
    """
    获取电机控制服务实例(依赖注入工厂函数)。

    延迟初始化:首次调用时创建实例,后续调用返回同一实例。

    Returns:
        MotorAdvancedService: 服务单例实例

    Example:
        >>> # 在API路由中使用
        >>> @router.post("/move")
        >>> async def move(
        >>>     service: Annotated[MotorAdvancedService, Depends(get_motor_service)]
        >>> ):
        >>>     result = await service.execute_absolute_move(request)
    """
    global _motor_service_instance

    if _motor_service_instance is None:
        _motor_service_instance = MotorAdvancedService()
        logger.info("MotorAdvancedService实例已创建")

    return _motor_service_instance


def reset_motor_service() -> None:
    """
    重置服务实例(仅用于测试)。

    警告:生产环境禁止调用此方法!
    """
    global _motor_service_instance
    _motor_service_instance = None
    logger.warning("MotorAdvancedService实例已重置")
```

#### 4.2.2 线程安全的单例实现

```python
"""
线程安全的单例模式实现

使用装饰器模式实现线程安全的单例管理。
"""

import threading
from typing import TypeVar, Callable, Optional
from functools import wraps

T = TypeVar('T')


def singleton(cls: Type[T]) -> Callable[[], T]:
    """
    单例装饰器(线程安全)。

    使用双重检查锁定确保线程安全的单例创建。

    Args:
        cls: 要转换为单例的类

    Returns:
        工厂函数,返回单例实例

    Example:
        >>> @singleton
        >>> class DatabaseManager:
        >>>     def __init__(self):
        >>>         self.connection = None
        >>>
        >>> # 获取单例
        >>> db1 = DatabaseManager()
        >>> db2 = DatabaseManager()
        >>> assert db1 is db2  # True
    """
    _instance: Optional[T] = None
    _lock = threading.Lock()

    @wraps(cls)
    def get_instance() -> T:
        nonlocal _instance

        if _instance is None:
            with _lock:
                if _instance is None:
                    _instance = cls()

        return _instance

    return get_instance


# 使用示例
@singleton
class ConfigManager:
    """配置管理器(单例)。"""

    def __init__(self) -> None:
        self._config: dict[str, Any] = {}
        self._load_config()

    def _load_config(self) -> None:
        """加载配置文件。"""
        # 实现配置加载逻辑
        pass

    def get(self, key: str, default: Any = None) -> Any:
        """获取配置项。"""
        return self._config.get(key, default)
```

### 4.3 Driver单例管理

设备驱动通过DeviceRegistry实现单例管理,确保同一设备只有一个驱动实例。

```python
"""
应用启动时初始化设备驱动

文件名: startup.py
路径: backend/startup.py
功能: 应用启动时初始化所有设备驱动
"""

import asyncio
import logging

from core.device_management.device_registry import DeviceRegistry
from core.dm2c_driver import DM2CDriver
from core.electromagnet_driver import ElectromagnetDriver

logger = logging.getLogger(__name__)


async def initialize_devices() -> None:
    """
    初始化所有设备驱动。

    在应用启动时调用,创建并注册所有设备驱动实例。
    """
    logger.info("开始初始化设备驱动...")

    # ==================== 电机驱动 ====================
    try:
        motor_driver = DM2CDriver(
            device_id="stepper_01",
            port="COM3",
            slave_id=1
        )

        # 注册到设备注册表(自动连接)
        DeviceRegistry.register("stepper_01", motor_driver, auto_connect=True)

        logger.info("电机驱动初始化成功: stepper_01")

    except Exception as e:
        logger.error(f"电机驱动初始化失败: {e}", exc_info=True)

    # ==================== 电磁铁驱动 ====================
    try:
        electromagnet_driver = ElectromagnetDriver(
            device_id="electromagnet_01",
            port="COM4",
            slave_id=1
        )

        DeviceRegistry.register("electromagnet_01", electromagnet_driver, auto_connect=True)

        logger.info("电磁铁驱动初始化成功: electromagnet_01")

    except Exception as e:
        logger.error(f"电磁铁驱动初始化失败: {e}", exc_info=True)

    logger.info("设备驱动初始化完成")


async def shutdown_devices() -> None:
    """
    关闭所有设备驱动。

    在应用关闭时调用,断开所有设备连接。
    """
    logger.info("开始关闭设备驱动...")

    devices = DeviceRegistry.list_devices()
    for device_id in devices.keys():
        try:
            await DeviceRegistry.unregister(device_id)
            logger.info(f"设备已关闭: {device_id}")
        except Exception as e:
            logger.error(f"设备关闭失败: {device_id}, error={e}", exc_info=True)

    logger.info("设备驱动关闭完成")


# FastAPI应用生命周期管理
from contextlib import asynccontextmanager
from fastapi import FastAPI


@asynccontextmanager
async def lifespan(app: FastAPI):
    """FastAPI应用生命周期管理。"""
    # 启动时初始化
    await initialize_devices()

    yield

    # 关闭时清理
    await shutdown_devices()


# 创建FastAPI应用
app = FastAPI(lifespan=lifespan)
```

---

## 5. 相关文档

- [模块解耦最佳实践](./module-decoupling.md)
- [README](./README.md)
- [后端架构设计](../后端架构.md)
- [整体架构设计](../整体架构设计.md)
- [API接口文档](../../07-api-reference/)
- [开发指南](../../12-developer-guide/)

---

## 关联上下文

→ 关联：[依赖注入概述-核心概念](./README.md#核心概念)
→ 关联：[模块解耦-Driver层接口规范](./module-decoupling.md#driver层接口规范)
→ 关联：[后端架构-Service层职责](../backend-architecture.md#service层职责)

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 初始版本 |

---

**文档结束**

*本文档遵循CAUC-SEP项目文档规范,所有代码示例均来自项目实际实现。*
