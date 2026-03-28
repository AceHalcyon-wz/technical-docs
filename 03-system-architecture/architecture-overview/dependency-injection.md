<!--
文件名: dependency-injection.md
路径: docs/technical-docs/03-system-architecture/architecture-overview/dependency-injection.md
功能: CAUC-SEP依赖注入规范
作者: Agent
创建日期: 2026-03-28
依赖: README.md, six-layer-architecture.md
-->

# 依赖注入规范

## 📌 元数据
- **文档版本**：v1.0.0
- **最后更新**：2026-03-28
- **检索标签**：#依赖注入 #DI容器 #FastAPI-Depends #DeviceRegistry #ServiceRegistry
- **关联模块**：[整体架构](./README.md)、[后端架构](../backend-arch/README.md)、[前端架构](../frontend-arch/README.md)、[依赖注入容器](../dependency-injection/README.md)
- **适用范围**：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

1. [依赖注入架构](#1-依赖注入架构)
2. [FastAPI依赖注入实现](#2-fastapi依赖注入实现)
3. [Service层依赖注入](#3-service层依赖注入)
4. [前端API服务依赖注入](#4-前端api服务依赖注入)

---

## 1. 依赖注入架构

```mermaid
graph TB
    subgraph 容器层
        DI[依赖注入容器]
        REG[设备注册表]
    end

    subgraph 注入点
        API[API路由层]
        SVC[Service业务层]
    end

    subgraph 被注入对象
        DRV1[MotorDriver]
        DRV2[ElectromagnetDriver]
        SVC1[MotorControlService]
    end

    DI -->|注入| API
    DI -->|注入| SVC
    REG -->|注册| DRV1
    REG -->|注册| DRV2
    REG -->|注册| SVC1

    API -->|获取| DRV1
    SVC -->|获取| DRV1
```

---

## 2. FastAPI依赖注入实现

### 2.1 驱动器依赖注入

```python
# backend/api/motor.py

from fastapi import Depends
from core.device_management.device_registry import DeviceRegistry
from core.dm2c_driver import LeadshineDM2C

# 设备ID常量
DM2C_DEVICE_ID = "stepper_01"


def get_dm2c() -> LeadshineDM2C:
    """
    获取电机驱动器实例（依赖注入）。

    从设备注册表中获取驱动器实例，实现解耦。

    Raises:
        HTTPException: 当驱动器未初始化时抛出503错误

    Returns:
        LeadshineDM2C: 驱动器实例
    """
    if not DeviceRegistry.has_device(DM2C_DEVICE_ID):
        raise MotorAPIException(
            status_code=503,
            error_code=ErrorCode.DEVICE_NOT_INITIALIZED,
            message="电机驱动器未初始化",
        )
    return DeviceRegistry.get_device(DM2C_DEVICE_ID)


@router.post("/move")
async def motor_move(
    request: MoveRequest,
    driver: LeadshineDM2C = Depends(get_dm2c),  # 依赖注入
):
    """电机绝对定位API。"""
    # 驱动器通过依赖注入获取，不直接实例化
    result = await driver.move_abs(request.position_mm, request.velocity_mm_s)
    return success_response(data=result)
```

### 2.2 多设备依赖注入

```python
# backend/api/electromagnet.py

from fastapi import Depends
from typing import Annotated


def get_electromagnet_driver(device_id: str = "em_01") -> ElectromagnetDriver:
    """
    获取电磁铁驱动器实例（依赖注入）。

    Args:
        device_id: 设备ID，默认为"em_01"

    Returns:
        ElectromagnetDriver: 驱动器实例
    """
    if not DeviceRegistry.has_device(device_id):
        raise DeviceNotInitializedError(device_id)
    return DeviceRegistry.get_device(device_id)


# 类型别名，简化注入声明
ElectromagnetDriverDep = Annotated[
    ElectromagnetDriver,
    Depends(get_electromagnet_driver)
]


@router.post("/set_current")
async def set_current(
    request: CurrentRequest,
    driver: ElectromagnetDriverDep,  # 使用类型别名
):
    """设置电磁铁电流。"""
    result = await driver.set_current(request.current_a)
    return success_response(data=result)
```

---

## 3. Service层依赖注入

### 3.1 服务类依赖注入模式

```python
# backend/services/device_services/motor_service.py

from typing import Any
from core.hardware.software_limit import (
    SoftwareLimitConfig,
    SoftwareLimitDoubleCheckService,
    get_limit_double_check_service,
)
from services.device_services.base_service import BaseDeviceService


class MotorControlService(BaseDeviceService[Any]):
    """
    步进电机控制业务逻辑服务。

    通过依赖注入获取驱动实例，实现业务逻辑与硬件通信解耦。
    """

    def __init__(self) -> None:
        super().__init__("MotorControlService")

        # 驱动映射（通过register_driver注入）
        self._motor_drivers: dict[str, Any] = {}

        # 软件限位服务（依赖注入）
        self._limit_check_service: SoftwareLimitDoubleCheckService[Any] = (
            get_limit_double_check_service()
        )

    def register_driver(
        self,
        device_id: str,
        driver: Any,
        limit_config: LimitConfig | None = None,
    ) -> None:
        """
        注册电机驱动（依赖注入入口）。

        Args:
            device_id: 设备ID
            driver: 驱动实例（通过外部注入）
            limit_config: 软件限位配置
        """
        self._motor_drivers[device_id] = driver
        self._motor_states[device_id] = MotorState()
        self._limit_configs[device_id] = limit_config or LimitConfig()

    def get_driver(self, device_id: str) -> Any | None:
        """获取电机驱动（依赖注入出口）。"""
        return self._motor_drivers.get(device_id)
```

### 3.2 全局服务实例模式

```python
# backend/services/device_services/motor_service.py

# 全局服务实例（单例模式）
_motor_control_service: MotorControlService | None = None


def get_motor_control_service() -> MotorControlService:
    """
    获取全局电机控制服务实例（依赖注入）。

    使用单例模式确保全局只有一个服务实例。

    Returns:
        MotorControlService: 电机控制服务实例
    """
    global _motor_control_service
    if _motor_control_service is None:
        _motor_control_service = MotorControlService()
    return _motor_control_service
```

### 3.3 服务初始化与驱动注册

```python
# backend/main.py

from services.device_services.motor_service import get_motor_control_service
from core.device_management.device_registry import DeviceRegistry


async def initialize_services() -> None:
    """
    初始化所有服务并注册驱动。

    在应用启动时调用，完成依赖注入的初始化。
    """
    # 初始化电机控制服务
    motor_service = get_motor_control_service()

    # 从设备注册表获取驱动并注入到服务
    for device_id in ["stepper_01", "stepper_02"]:
        if DeviceRegistry.has_device(device_id):
            driver = DeviceRegistry.get_device(device_id)
            limit_config = load_limit_config(device_id)

            # 依赖注入：将驱动注册到服务
            motor_service.register_driver(
                device_id=device_id,
                driver=driver,
                limit_config=limit_config,
            )

    logger.info("服务初始化完成")


@app.on_event("startup")
async def startup_event():
    """应用启动事件。"""
    await initialize_services()
```

---

## 4. 前端API服务依赖注入

### 4.1 API服务基类

```typescript
// frontend/src/api/services/base-api-service.ts

import { axios } from '@/utils/request'
import { unwrapResponse } from '@/utils/unwrapResponse'
import type { AxiosResponse, AxiosRequestConfig } from 'axios'

/**
 * API服务配置接口
 */
interface ApiServiceConfig {
  basePath: string
  timeout?: number
  retries?: number
  useCache?: boolean
}

/**
 * API服务基类
 *
 * 提供统一的请求封装、响应解包、异常重试机制。
 */
export abstract class BaseApiService {
  protected readonly basePath: string
  protected readonly timeout: number
  protected readonly retries: number
  protected readonly useCache: boolean

  constructor(config: ApiServiceConfig) {
    this.basePath = config.basePath
    this.timeout = config.timeout ?? 30000
    this.retries = config.retries ?? 3
    this.useCache = config.useCache ?? false
  }

  /**
   * 发送GET请求
   */
  protected async get<T>(
    path: string,
    config?: AxiosRequestConfig
  ): Promise<T> {
    const response = await axios.get(`${this.basePath}${path}`, {
      timeout: this.timeout,
      ...config,
    })
    return unwrapResponse(response)
  }

  /**
   * 发送POST请求
   */
  protected async post<T>(
    path: string,
    data: unknown,
    config?: AxiosRequestConfig
  ): Promise<T> {
    const response = await axios.post(`${this.basePath}${path}`, data, {
      timeout: this.timeout,
      ...config,
    })
    return unwrapResponse(response)
  }
}
```

### 4.2 电机API服务实现

```typescript
// frontend/src/api/services/motor-api-service.ts

/**
 * 步进电机API服务类
 *
 * 通过继承BaseApiService实现依赖注入，
 * 所有接口统一使用unwrapResponse解包。
 */
export class MotorApiService extends BaseApiService {
  private readonly deviceId: string

  constructor(deviceId = 'default') {
    super({
      basePath: '/motor',
      timeout: 30000,
      retries: 3,
      useCache: false,
    })
    this.deviceId = deviceId
  }

  /**
   * 执行电机绝对定位运动
   *
   * @param request - 运动请求参数
   * @returns Promise<boolean> 指令执行结果
   */
  async absoluteMove(request: MotorMoveRequest): Promise<boolean> {
    const result = await this.post<{ success: boolean }>(
      `/${this.deviceId}/move`,
      request
    )
    return result.success
  }

  /**
   * 执行电机紧急停止
   * @internal 急停指令跳过请求队列，优先执行
   * @safety 急停接口必须最高优先级执行
   */
  async emergencyStop(): Promise<boolean> {
    const result = await this.post<{ success: boolean }>(
      `/${this.deviceId}/emergency-stop`,
      null,
      {
        timeout: 5000,  // 急停使用更短超时
        retries: 3,     // 急停必须重试
      }
    )
    return result.success
  }

  /**
   * 获取电机实时状态
   */
  async getStatus(): Promise<MotorStatus> {
    return this.get<MotorStatus>(`/${this.deviceId}/status`)
  }
}
```

### 4.3 服务注入到组件

```typescript
// frontend/src/stores/device.ts

import { defineStore } from 'pinia'
import { MotorApiService } from '@/api/services/motor-api-service'

export const useDeviceStore = defineStore('device', () => {
  // API服务实例（依赖注入）
  const motorApi = new MotorApiService('stepper_01')

  // 状态
  const motorStatus = ref<MotorStatus>({})
  const isConnected = ref(false)

  /**
   * 执行电机绝对定位
   */
  async function moveMotor(request: MotorMoveRequest): Promise<boolean> {
    try {
      const success = await motorApi.absoluteMove(request)
      if (success) {
        await refreshMotorStatus()
      }
      return success
    } catch (error) {
      console.error('[DeviceStore] 运动指令下发失败:', error)
      return false
    }
  }

  return {
    motorApi,
    motorStatus,
    isConnected,
    moveMotor,
  }
})
```

---

## 关联上下文

→ 返回：[架构概述](./README.md)
→ 关联：[六层架构设计](./six-layer-architecture.md) - 各层职责定义
→ 关联：[分层通信规范](./layer-communication.md) - 通信协议与数据流
→ 关联：[架构反模式警示](./anti-patterns.md) - 错误示例与修正

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 初始版本 |

---

**文档结束**

*本文档遵循CAUC-SEP项目文档规范，所有代码示例均来自项目实际实现。*
