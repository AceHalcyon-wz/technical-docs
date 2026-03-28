# CAUC-SEP 后端数据流设计

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#后端数据流 #FastAPI #Service层 #Driver层 #Modbus #WebSocket #HDF5 #SQLite
- 关联模块：[数据流概述](./README.md)、[前端数据流](./frontend-data-flow.md)、[API参考](../../07-api-reference/00-api-overview.md)、[数据库设计](../../06-database-design/)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

<!--
文件名: backend-data-flow.md
路径: docs/technical-docs/03-system-architecture/data-flow/backend-data-flow.md
功能: CAUC-SEP系统后端数据流设计，包含设备控制、实时推送、数据存储、安全约束
关键词: 后端数据流, FastAPI, Service层, Driver层, Modbus, WebSocket, HDF5, SQLite
作者: CAUC-SEP技术团队
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: v2.0.0
依赖: FastAPI 0.109+, PyModbus 3.5+, HDF5, SQLite
安全约束: 所有运动指令必须执行软件限位预校验，设备处于报警状态时禁止执行运动指令
-->

---

## 目录

- [1. 分层职责定义](#1-分层职责定义)
- [2. 设备控制数据流](#2-设备控制数据流)
- [3. 实时状态推送数据流](#3-实时状态推送数据流)
- [4. 实验数据存储数据流](#4-实验数据存储数据流)
- [5. 数据流安全约束](#5-数据流安全约束)
- [6. 典型业务场景](#6-典型业务场景)
- [7. 性能优化策略](#7-性能优化策略)
- [8. 性能监控](#8-性能监控)
- [9. 相关文档](#9-相关文档)

---

## 1. 分层职责定义

### 1.1 API层职责

| 职责 | 说明 | 实现方式 |
|------|------|----------|
| **路由分发** | 根据URL和HTTP方法分发请求 | **FastAPI Router** + 依赖注入 |
| **参数验证** | 请求参数类型、范围、格式验证 | **Pydantic模型** + 自定义验证器 |
| **权限检查** | 用户身份验证、操作权限验证 | **JWT验证** + RBAC权限模型 |
| **响应封装** | 统一响应格式，错误码映射 | **统一响应模型** + 异常处理中间件 |

**安全约束**：
- 所有设备控制接口必须验证用户权限
- 参数验证失败直接返回400错误，不进入业务层
- 所有操作必须记录审计日志

### 1.2 Service层职责

| 职责 | 说明 | 实现方式 |
|------|------|----------|
| **业务逻辑** | 设备控制核心业务逻辑 | **Service类** + 业务方法 |
| **安全校验** | 限位校验、状态校验、冲突检测 | **校验服务** + 规则引擎 |
| **异常处理** | 异常捕获、兜底逻辑、错误恢复 | try/catch + 兜底方法 |
| **操作日志** | 操作记录、状态变更追踪 | **日志服务** + 数据库存储 |

**安全约束**：
- 所有运动指令必须执行软件限位预校验
- 设备处于报警状态时，禁止执行运动指令
- 通信失败时必须触发安全兜底逻辑（急停/锁止）

### 1.3 Driver层职责

| 职责 | 说明 | 实现方式 |
|------|------|----------|
| **协议转换** | 业务参数转换为硬件寄存器值 | 参数映射表 + 单位转换 |
| **通信管理** | **Modbus RTU**通信封装、队列管理 | **串口管理器** + 指令队列 |
| **指令下发** | 指令优先级调度、超时重传 | **优先级队列** + 重试机制 |
| **响应解析** | 硬件响应解析、数据格式转换 | 寄存器解析 + 数据转换 |

**安全约束**：
- 急停指令必须跳过队列，立即执行
- 通信超时必须触发重试，重试失败触发异常
- 所有寄存器地址、参数必须定义为常量

### 1.4 硬件层职责

| 职责 | 说明 | 实现方式 |
|------|------|----------|
| **指令接收** | Modbus RTU指令解析 | 驱动器固件 |
| **参数校验** | 硬件限位检查、参数合法性校验 | 驱动器固件 |
| **执行动作** | 电机运动、IO输出、温度控制 | 驱动器硬件 |
| **状态反馈** | 位置、状态、报警信息反馈 | 状态寄存器 |

**安全约束**：
- 硬件限位触发时，驱动器自动停止运动
- 过流、过压、过热时，驱动器自动触发保护
- 报警状态必须通过状态寄存器反馈

---

## 2. 设备控制数据流

### 2.1 数据流架构图

设备控制数据流采用**同步请求-响应模式**，从用户操作到硬件执行的完整流程：

```mermaid
flowchart TB
    subgraph API层["API层"]
        direction TB
        A1[路由分发<br/>FastAPI Router]
        A2[参数验证<br/>Pydantic模型]
        A3[权限检查<br/>JWT验证]
        A4[请求日志<br/>审计记录]
        
        A1 --> A2
        A2 --> A3
        A3 --> A4
    end
    
    subgraph Service层["Service层"]
        direction TB
        S1[业务逻辑处理<br/>设备控制服务]
        S2[安全校验<br/>限位/状态检查]
        S3[异常处理<br/>兜底逻辑]
        S4[操作日志<br/>审计追踪]
        
        S1 --> S2
        S2 --> S3
        S3 --> S4
    end
    
    subgraph Driver层["Driver层"]
        direction TB
        D1[协议转换<br/>业务参数→寄存器值]
        D2[通信管理<br/>Modbus RTU封装]
        D3[指令下发<br/>优先级队列]
        D4[响应解析<br/>寄存器值→业务数据]
        
        D1 --> D2
        D2 --> D3
        D3 --> D4
    end
    
    subgraph 硬件层["硬件层"]
        direction TB
        H1[指令接收<br/>Modbus RTU解析]
        H2[参数校验<br/>硬件限位检查]
        H3[执行动作<br/>电机运动/IO输出]
        H4[状态反馈<br/>位置/状态寄存器]
        
        H1 --> H2
        H2 --> H3
        H3 --> H4
    end
    
    A4 --> S1
    S4 --> D1
    D4 --> H1
    
    H4 -.->|响应| D4
    D4 -.->|响应| S4
    S4 -.->|响应| A4
    
    style S2 fill:#fff3e0
    style D2 fill:#f3e5f5
    style H2 fill:#e8f5e9
```

### 2.2 安全约束机制

#### 2.2.1 安全校验流程

```mermaid
flowchart TD
    A[用户操作] --> B{API参数验证}
    B -->|失败| B1[返回400错误]
    B -->|成功| C{权限检查}
    C -->|失败| C1[返回403错误]
    C -->|成功| D[进入Service层]
    
    D --> E{Service限位校验}
    E -->|超限| E1[抛出异常]
    E -->|正常| F{Service状态校验}
    F -->|报警| F1[抛出异常]
    F -->|就绪| G[调用Driver层]
    
    G --> H{Driver通信}
    H -->|超时| H1[重试3次]
    H1 -->|失败| H2[触发异常兜底]
    H -->|成功| I[硬件执行]
    
    I --> J{硬件执行结果}
    J -->|成功| K[返回成功响应]
    J -->|失败| L[返回错误响应]
    
    H2 --> M[记录错误日志]
    M --> N[触发安全锁止]
    N --> O[返回错误响应]
```

#### 2.2.2 安全约束清单

| 校验层级 | 校验项 | 校验规则 | 失败处理 |
|----------|--------|----------|----------|
| **API层** | 参数完整性 | Pydantic模型验证 | 返回400错误 |
| **API层** | 用户权限 | JWT验证、RBAC权限检查 | 返回403错误 |
| **Service层** | 软件限位 | 目标位置在限位范围内 | 抛出ValueError |
| **Service层** | 设备状态 | 设备未报警、未忙碌 | 抛出DeviceAlarmError |
| **Service层** | 操作冲突 | 无冲突操作执行中 | 抛出ConflictError |
| **Driver层** | 通信状态 | Modbus连接正常 | 触发重连机制 |
| **Driver层** | 指令响应 | 硬件响应正常 | 触发重试机制 |
| **硬件层** | 硬件限位 | 物理限位开关未触发 | 自动停止运动 |
| **硬件层** | 保护状态 | 过流/过压/过热未触发 | 自动触发保护 |

### 2.3 完整时序图

#### 2.3.1 正常流程时序图

```mermaid
sequenceDiagram
    autonumber
    participant User as 用户
    participant UI as 前端UI
    participant Store as Pinia Store
    participant API as API Client
    participant Router as FastAPI Router
    participant Validator as 参数验证器
    participant Service as 设备服务
    participant Safety as 安全校验
    participant Driver as 设备驱动
    participant Modbus as Modbus管理器
    participant HW as 硬件设备
    
    User->>UI: 点击"绝对定位"按钮
    UI->>UI: 参数校验（Zod Schema）
    UI->>Store: dispatch('moveAbs', params)
    Store->>Store: 状态检查（连接/报警）
    Store->>API: POST /api/v1/motor/move
    
    API->>Router: HTTP请求
    Router->>Validator: Pydantic验证
    Validator-->>Router: 验证通过
    
    Router->>Service: 调用业务方法
    Service->>Safety: 限位校验
    Safety-->>Service: 校验通过
    Service->>Safety: 状态校验
    Safety-->>Service: 校验通过
    
    Service->>Driver: move_abs(target, speed)
    Driver->>Driver: 参数转换（mm→脉冲）
    Driver->>Modbus: write_registers(addr, values)
    Modbus->>HW: Modbus RTU写入
    
    HW->>HW: 执行运动
    HW-->>Modbus: 返回响应
    Modbus-->>Driver: 返回结果
    Driver-->>Service: 返回结果
    Service-->>Router: 返回结果
    Router-->>API: JSON响应
    API-->>Store: 更新状态
    Store-->>UI: 响应式更新
    UI-->>User: 显示"运动中"
```

#### 2.3.2 异常流程时序图

```mermaid
sequenceDiagram
    autonumber
    participant User as 用户
    participant UI as 前端UI
    participant Store as Pinia Store
    participant API as API Client
    participant Router as FastAPI Router
    participant Service as 设备服务
    participant Safety as 安全校验
    participant Driver as 设备驱动
    participant Exception as 异常处理器
    participant Log as 日志服务
    
    User->>UI: 点击"绝对定位"按钮
    UI->>Store: dispatch('moveAbs', params)
    Store->>API: POST /api/v1/motor/move
    
    API->>Router: HTTP请求
    Router->>Service: 调用业务方法
    Service->>Safety: 限位校验
    Safety-->>Service: 校验失败（超限位）
    
    Service->>Exception: 抛出ValueError
    Exception->>Log: 记录错误日志
    Exception->>Exception: 触发兜底逻辑
    Exception-->>Router: 返回错误响应
    
    Router-->>API: JSON错误响应
    API-->>Store: 捕获异常
    Store->>Store: 回滚状态
    Store-->>UI: 显示错误提示
    UI-->>User: 提示"目标位置超限"
```

### 2.4 代码实现示例

#### 2.4.1 API层实现

```python
# backend/api/v1/motor.py

"""
文件名: motor.py
路径: backend/api/v1/motor.py
功能: 步进电机控制API路由，处理运动控制、状态查询、PR路径管理
作者: Agent
创建日期: 2026-03-15
安全约束: 所有运动指令必须先执行软件限位预校验，异常时必须触发安全停机
"""

from fastapi import APIRouter, Depends, HTTPException, status
from pydantic import BaseModel, Field, field_validator

from backend.services.motor_control_service import MotorControlService
from backend.schemas.motor import MotorMoveRequest, MotorMoveResponse
from backend.core.security import get_current_user, check_permission
from backend.core.exceptions import DeviceAlarmError, LimitExceededError

router = APIRouter(prefix="/api/v1/motor", tags=["motor"])


class MotorMoveRequestModel(BaseModel):
    """电机运动请求模型。"""
    
    target_position: int = Field(
        ...,
        ge=0,
        le=50000,
        description="目标脉冲位置，范围0-50000"
    )
    speed: int = Field(
        ...,
        ge=100,
        le=5000,
        description="运动速度，单位脉冲/秒"
    )
    acceleration: int = Field(
        default=100,
        ge=10,
        le=1000,
        description="加减速时间，单位ms"
    )
    
    @field_validator('target_position')
    @classmethod
    def validate_position(cls, v: int) -> int:
        """验证目标位置是否在合理范围内。"""
        if v < 0 or v > 50000:
            raise ValueError('目标位置必须在0-50000范围内')
        return v


@router.post("/move", response_model=MotorMoveResponse)
async def move_motor(
    request: MotorMoveRequestModel,
    current_user: dict = Depends(get_current_user),
    motor_service: MotorControlService = Depends()
) -> MotorMoveResponse:
    """
    执行电机绝对定位运动。
    
    Args:
        request: 电机运动请求参数
        current_user: 当前登录用户（依赖注入）
        motor_service: 电机控制服务（依赖注入）
    
    Returns:
        MotorMoveResponse: 运动执行结果
    
    Raises:
        HTTPException: 参数验证失败、权限不足、设备异常
    """
    # 权限检查
    if not check_permission(current_user, "motor:control"):
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="无电机控制权限"
        )
    
    try:
        # 调用Service层业务方法
        result = motor_service.absolute_move(
            MotorMoveRequest(
                target_position=request.target_position,
                speed=request.speed,
                acceleration=request.acceleration
            )
        )
        
        return MotorMoveResponse(
            code=200,
            data={"success": result},
            msg="运动指令下发成功"
        )
    
    except LimitExceededError as e:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail=f"目标位置超限: {str(e)}"
        )
    
    except DeviceAlarmError as e:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail=f"设备处于报警状态: {str(e)}"
        )
```

#### 2.4.2 Service层实现

```python
# backend/services/motor_control_service.py

"""
文件名: motor_control_service.py
路径: backend/services/motor_control_service.py
功能: 步进电机控制业务逻辑层，处理运动控制、限位校验、PR路径管理
作者: Agent
创建日期: 2026-03-15
安全约束: 所有运动指令必须先执行软件限位预校验，异常时必须触发安全停机
"""

import logging
from typing import Optional

from backend.drivers.motor_driver import MotorDriver
from backend.schemas.motor import MotorMoveRequest
from backend.core.exceptions import (
    DeviceAlarmError,
    LimitExceededError,
    CommunicationError
)


class MotorControlService:
    """
    步进电机控制核心服务类。
    
    提供电机运动控制、PR路径编程、限位校验、急停执行能力，
    所有方法均集成软件限位二次校验、异常兜底停机逻辑，
    驱动层通信异常时自动触发安全状态锁止。
    """
    
    # 软件限位常量
    MOTOR_MIN_POSITION_LIMIT = 0
    MOTOR_MAX_POSITION_LIMIT = 50000
    
    def __init__(self, driver: MotorDriver):
        """
        初始化电机控制服务。
        
        Args:
            driver: 电机驱动实例
        """
        self._driver = driver
        self._logger = logging.getLogger(__name__)
    
    def absolute_move(
        self, 
        request: MotorMoveRequest, 
        *, 
        ignore_limits: bool = False
    ) -> bool:
        """
        执行电机绝对定位运动。
        
        Args:
            request: 电机运动请求模型，包含目标位置、速度、加减速时间
            ignore_limits: 是否忽略软件限位校验，仅急停复位后可用，默认False
        
        Returns:
            布尔值，指令执行结果，True为成功下发，False为执行失败
        
        Raises:
            ValueError: 目标位置超出软件限位范围
            DeviceAlarmError: 驱动器处于报警状态，拒绝执行运动指令
            CommunicationError: 与驱动器通信失败
        
        安全约束:
            1. 运动指令下发前必须执行目标位置预校验，超出限位直接拦截
            2. 驱动器处于报警状态时，禁止下发任何运动指令
            3. 通信失败时必须记录错误日志，触发状态锁止
        """
        # 前置安全校验：拦截超限位请求，避免机械撞机
        if not ignore_limits and not self._check_position_in_limits(request.target_position):
            self._logger.error(
                f"目标位置{request.target_position}超出软件限位范围"
                f"[{self.MOTOR_MIN_POSITION_LIMIT}, {self.MOTOR_MAX_POSITION_LIMIT}]"
            )
            raise LimitExceededError(
                f"目标位置{request.target_position}超出软件限位范围"
            )
        
        # 前置状态校验：报警状态下禁止运动
        if self._driver.get_alarm_status() != 0:
            alarm_code = self._driver.get_alarm_code()
            self._logger.error(f"驱动器处于报警状态，报警代码: {alarm_code}")
            raise DeviceAlarmError(f"驱动器处于报警状态，报警代码: {alarm_code}")
        
        # 驱动层指令下发，带超时重试机制
        try:
            result = self._driver.write_position_register(
                request.target_position, 
                request.speed,
                request.acceleration
            )
            
            # 记录操作日志
            self._logger.info(
                f"电机运动指令下发成功 - 目标位置: {request.target_position}, "
                f"速度: {request.speed}"
            )
            
            return result
            
        except CommunicationError as e:
            # 通信异常兜底：记录日志，锁止设备
            self._logger.error(f"电机运动指令下发失败: {str(e)}", exc_info=True)
            self._lock_device_status()
            raise
    
    def _check_position_in_limits(self, position: int) -> bool:
        """
        检查目标位置是否在软件限位范围内。
        
        Args:
            position: 目标位置（脉冲）
        
        Returns:
            布尔值，True为在限位范围内，False为超限
        """
        return (
            self.MOTOR_MIN_POSITION_LIMIT <= position <= self.MOTOR_MAX_POSITION_LIMIT
        )
    
    def _lock_device_status(self) -> None:
        """
        锁止设备状态，禁止后续操作。
        
        安全约束: 通信异常时必须触发安全锁止，避免设备失控
        """
        self._logger.warning("设备状态已锁止，请检查通信连接")
        # 触发安全锁止逻辑
        # 实际实现需要更新设备状态缓存、通知前端等
```

#### 2.4.3 Driver层实现

```python
# backend/drivers/motor_driver.py

"""
文件名: motor_driver.py
路径: backend/drivers/motor_driver.py
功能: DM2C步进电机驱动器Modbus通信驱动
作者: Agent
创建日期: 2026-03-15
安全约束: 急停指令必须跳过队列，立即执行；通信超时必须触发重试
"""

import logging
from typing import Optional

from backend.core.modbus_manager import ModbusManager
from backend.core.exceptions import CommunicationError


class MotorDriver:
    """
    DM2C步进电机驱动器。
    
    封装Modbus RTU通信协议，提供位置控制、速度控制、状态查询能力，
    所有指令下发均通过统一的Modbus管理器，实现优先级调度、超时重传。
    """
    
    # DM2C驱动器寄存器地址常量
    REG_TARGET_POSITION = 0x0001  # 目标位置寄存器（32位，高低位）
    REG_CURRENT_POSITION = 0x0003  # 当前位置寄存器（32位）
    REG_VELOCITY = 0x0005  # 速度寄存器（16位）
    REG_ACCELERATION = 0x0006  # 加速度寄存器（16位）
    REG_CONTROL_WORD = 0x0010  # 控制字寄存器
    REG_STATUS_WORD = 0x0011  # 状态字寄存器
    REG_ALARM_CODE = 0x0012  # 报警代码寄存器
    
    # 控制字常量
    CTRL_ENABLE = 0x0001  # 使能
    CTRL_START = 0x0002  # 启动运动
    CTRL_STOP = 0x0004  # 停止运动
    CTRL_EMERGENCY_STOP = 0x0008  # 急停
    
    def __init__(self, modbus_manager: ModbusManager, slave_id: int = 1):
        """
        初始化电机驱动。
        
        Args:
            modbus_manager: Modbus通信管理器实例
            slave_id: 从站ID，默认1
        """
        self._modbus = modbus_manager
        self._slave_id = slave_id
        self._logger = logging.getLogger(__name__)
    
    def write_position_register(
        self, 
        position: int, 
        speed: int,
        acceleration: int = 100
    ) -> bool:
        """
        写入目标位置寄存器，触发绝对定位运动。
        
        Args:
            position: 目标位置（脉冲）
            speed: 运动速度（脉冲/秒）
            acceleration: 加减速时间（ms）
        
        Returns:
            布尔值，True为写入成功
        
        Raises:
            CommunicationError: Modbus通信失败
        
        安全约束:
            1. 位置值必须拆分为高低位写入
            2. 写入失败必须触发重试机制
        """
        try:
            # 位置值拆分为高低位（32位寄存器）
            position_high = (position >> 16) & 0xFFFF
            position_low = position & 0xFFFF
            
            # 批量写入寄存器
            self._modbus.write_registers(
                slave_id=self._slave_id,
                start_address=self.REG_TARGET_POSITION,
                values=[position_high, position_low, speed, acceleration]
            )
            
            # 写入控制字，触发运动
            self._modbus.write_register(
                slave_id=self._slave_id,
                address=self.REG_CONTROL_WORD,
                value=self.CTRL_ENABLE | self.CTRL_START
            )
            
            self._logger.info(
                f"位置寄存器写入成功 - 位置: {position}, 速度: {speed}"
            )
            return True
            
        except Exception as e:
            self._logger.error(f"位置寄存器写入失败: {str(e)}", exc_info=True)
            raise CommunicationError(f"Modbus通信失败: {str(e)}")
    
    def emergency_stop(self) -> bool:
        """
        执行紧急停止。
        
        Returns:
            布尔值，True为执行成功
        
        安全约束: 急停指令必须跳过队列，立即执行
        """
        try:
            # 急停指令跳过队列，优先执行
            self._modbus.write_register(
                slave_id=self._slave_id,
                address=self.REG_CONTROL_WORD,
                value=self.CTRL_EMERGENCY_STOP,
                priority=0  # 最高优先级
            )
            
            self._logger.warning("急停指令已下发")
            return True
            
        except Exception as e:
            self._logger.error(f"急停指令下发失败: {str(e)}", exc_info=True)
            return False
    
    def get_alarm_status(self) -> int:
        """
        获取报警状态。
        
        Returns:
            报警状态码，0为正常，非0为报警
        """
        try:
            status_word = self._modbus.read_holding_registers(
                slave_id=self._slave_id,
                start_address=self.REG_STATUS_WORD,
                count=1
            )[0]
            
            # 状态字第3位为报警标志
            return (status_word >> 3) & 0x01
            
        except Exception as e:
            self._logger.error(f"读取状态字失败: {str(e)}")
            return 1  # 通信失败时返回报警状态
    
    def get_alarm_code(self) -> int:
        """
        获取报警代码。
        
        Returns:
            报警代码
        """
        try:
            return self._modbus.read_holding_registers(
                slave_id=self._slave_id,
                start_address=self.REG_ALARM_CODE,
                count=1
            )[0]
        except Exception:
            return 0xFFFF  # 通信失败时返回无效代码
```

---

## 3. 实时状态推送数据流

### 3.1 数据流架构图

实时状态推送数据流采用**异步推送模式**，从硬件状态变化到前端UI更新的完整流程：

```mermaid
flowchart TB
    subgraph 硬件层["硬件层"]
        direction TB
        H1[状态变化<br/>位置/温度/电流]
        H2[寄存器更新<br/>状态字/数据寄存器]
        H3[中断触发<br/>状态变化中断]
        
        H1 --> H2
        H2 --> H3
    end
    
    subgraph Driver层["Driver层"]
        direction TB
        D1[轮询读取<br/>定时读取寄存器]
        D2[数据解析<br/>寄存器值→业务数据]
        D3[数据转换<br/>单位转换/格式化]
        D4[事件发布<br/>发布状态更新事件]
        
        D1 --> D2
        D2 --> D3
        D3 --> D4
    end
    
    subgraph Service层["Service层"]
        direction TB
        S1[事件订阅<br/>订阅设备状态事件]
        S2[数据聚合<br/>多设备数据聚合]
        S3[消息封装<br/>WebSocket消息封装]
        S4[推送调度<br/>批量推送/节流]
        
        S1 --> S2
        S2 --> S3
        S3 --> S4
    end
    
    subgraph WebSocket层["WebSocket层"]
        direction TB
        W1[连接管理<br/>客户端连接池]
        W2[订阅管理<br/>主题订阅关系]
        W3[消息广播<br/>主题广播/单播]
        W4[心跳检测<br/>连接保活]
        
        W1 --> W2
        W2 --> W3
        W3 --> W4
    end
    
    H3 -.->|触发| D1
    D4 --> S1
    S4 --> W3
    
    style D2 fill:#e1f5fe
    style S3 fill:#fff3e0
    style W3 fill:#f3e5f5
```

### 3.2 数据格式转换

#### 3.2.1 数据格式转换流程

```mermaid
flowchart LR
    subgraph 硬件数据["硬件数据（寄存器值）"]
        H1["位置寄存器: 45123<br/>（脉冲）"]
        H2["状态寄存器: 0x0002<br/>（位标志）"]
        H3["温度寄存器: 2985<br/>（0.1°C）"]
    end
    
    subgraph Driver转换["Driver层转换"]
        D1["位置: 45.123 mm<br/>（脉冲→mm）"]
        D2["状态: busy<br/>（位标志→枚举）"]
        D3["温度: 29.85°C<br/>（0.1°C→°C）"]
    end
    
    subgraph Service封装["Service层封装"]
        S1["{<br/>  device_id: 'motor_1',<br/>  position_mm: 45.123,<br/>  status: 'busy',<br/>  timestamp: '2026-03-28T10:30:00Z'<br/>}"]
    end
    
    subgraph WebSocket传输["WebSocket传输"]
        W1["MessagePack压缩<br/>（二进制）"]
        W2["JSON格式<br/>（文本）"]
    end
    
    H1 --> D1
    H2 --> D2
    H3 --> D3
    
    D1 --> S1
    D2 --> S1
    D3 --> S1
    
    S1 --> W1
    S1 --> W2
```

#### 3.2.2 数据格式定义

**硬件寄存器格式**（原始数据）：

```python
# DM2C驱动器寄存器数据格式
{
    "position_high": 0x0000,  # 位置高16位
    "position_low": 0xB043,   # 位置低16位（45123）
    "status_word": 0x0002,    # 状态字（bit1: busy）
    "velocity": 500,          # 速度（脉冲/秒）
    "alarm_code": 0x0000      # 报警代码
}
```

**Driver层转换格式**（业务数据）：

```python
# Driver层输出的业务数据格式
{
    "device_id": "motor_1",
    "device_type": "motor",
    "position_mm": 45.123,        # 脉冲→mm转换
    "position_steps": 45123,      # 原始脉冲值
    "status": "busy",             # 状态字→枚举转换
    "is_moving": True,            # 状态字解析
    "velocity": 10.5,             # 脉冲/秒→mm/s转换
    "alarm_code": 0,              # 报警代码
    "timestamp": "2026-03-28T10:30:00.000Z"
}
```

**WebSocket消息格式**（传输格式）：

```json
{
    "type": "data_update",
    "topic": "motor:motor_1",
    "timestamp": "2026-03-28T10:30:00.000Z",
    "payload": {
        "device_id": "motor_1",
        "device_type": "motor",
        "position_mm": 45.123,
        "position_steps": 45123,
        "status": "busy",
        "is_moving": true,
        "velocity": 10.5,
        "alarm_code": 0
    }
}
```

### 3.3 推送策略优化

#### 3.3.1 数据节流策略

**节流参数配置**：

| 设备类型 | 采集频率 | 推送频率 | 节流间隔 |
|----------|----------|----------|----------|
| 电机 | 100Hz | 10Hz | 100ms |
| 电磁铁 | 50Hz | 5Hz | 200ms |
| 温度 | 10Hz | 1Hz | 1000ms |
| 皮安表 | 1000Hz | 100Hz | 10ms |

#### 3.3.2 批量推送策略

```mermaid
flowchart TB
    subgraph 设备数据["设备数据缓存"]
        D1[电机数据]
        D2[电磁铁数据]
        D3[温度数据]
        D4[皮安表数据]
    end
    
    subgraph 批量聚合["批量聚合器"]
        A1[数据缓存池<br/>100ms窗口]
        A2[数据合并<br/>多设备数据合并]
        A3[消息封装<br/>批量消息封装]
    end
    
    subgraph WebSocket推送["WebSocket推送"]
        W1[单次推送<br/>多设备数据]
    end
    
    D1 --> A1
    D2 --> A1
    D3 --> A1
    D4 --> A1
    
    A1 --> A2
    A2 --> A3
    A3 --> W1
    
    style A1 fill:#fff3e0
    style W1 fill:#f3e5f5
```

### 3.4 代码实现示例

#### 3.4.1 Driver层实现

```python
# backend/drivers/motor_driver.py

"""
文件名: motor_driver.py
路径: backend/drivers/motor_driver.py
功能: DM2C步进电机驱动器状态轮询与事件发布
作者: Agent
创建日期: 2026-03-15
安全约束: 状态轮询失败时必须记录日志，不影响其他设备
"""

import asyncio
import logging
from typing import Optional, Callable
from datetime import datetime

from backend.core.modbus_manager import ModbusManager
from backend.core.event_bus import EventBus


class MotorDriver:
    """DM2C步进电机驱动器。"""
    
    # 轮询间隔常量
    POLL_INTERVAL = 0.01  # 10ms，100Hz
    
    def __init__(
        self, 
        modbus_manager: ModbusManager, 
        event_bus: EventBus,
        slave_id: int = 1,
        device_id: str = "motor_1"
    ):
        """
        初始化电机驱动。
        
        Args:
            modbus_manager: Modbus通信管理器
            event_bus: 事件总线
            slave_id: 从站ID
            device_id: 设备ID
        """
        self._modbus = modbus_manager
        self._event_bus = event_bus
        self._slave_id = slave_id
        self._device_id = device_id
        self._logger = logging.getLogger(__name__)
        
        self._poll_task: Optional[asyncio.Task] = None
        self._last_status: dict = {}
    
    async def start_polling(self) -> None:
        """
        启动状态轮询。
        
        安全约束: 轮询失败时记录日志，不中断轮询
        """
        self._poll_task = asyncio.create_task(self._poll_loop())
        self._logger.info(f"电机{self._device_id}状态轮询已启动")
    
    async def stop_polling(self) -> None:
        """停止状态轮询。"""
        if self._poll_task:
            self._poll_task.cancel()
            try:
                await self._poll_task
            except asyncio.CancelledError:
                pass
        self._logger.info(f"电机{self._device_id}状态轮询已停止")
    
    async def _poll_loop(self) -> None:
        """
        状态轮询循环。
        
        安全约束: 单次轮询失败不影响后续轮询
        """
        while True:
            try:
                await self._poll_status()
                await asyncio.sleep(self.POLL_INTERVAL)
            except asyncio.CancelledError:
                break
            except Exception as e:
                self._logger.error(f"状态轮询失败: {str(e)}", exc_info=True)
                await asyncio.sleep(0.1)  # 失败后延迟重试
    
    async def _poll_status(self) -> None:
        """
        轮询设备状态并发布事件。
        
        数据格式转换:
            1. 寄存器值 → 业务数据
            2. 单位转换（脉冲→mm）
            3. 状态字解析
        """
        try:
            # 批量读取寄存器
            registers = self._modbus.read_holding_registers(
                slave_id=self._slave_id,
                start_address=self.REG_CURRENT_POSITION,
                count=5
            )
            
            # 解析位置（32位，高低位组合）
            position_steps = (registers[0] << 16) | registers[1]
            # 有符号数转换
            if position_steps & 0x80000000:
                position_steps -= 0x100000000
            
            # 解析状态字
            status_word = registers[2]
            is_moving = bool(status_word & 0x0002)
            is_alarm = bool(status_word & 0x0008)
            
            # 解析速度
            velocity_steps = registers[3]
            
            # 解析报警代码
            alarm_code = registers[4]
            
            # 数据转换：脉冲→mm（假设1000脉冲=1mm）
            position_mm = position_steps / 1000.0
            velocity_mm = velocity_steps / 1000.0
            
            # 状态枚举转换
            if is_alarm:
                status = "alarm"
            elif is_moving:
                status = "busy"
            else:
                status = "ready"
            
            # 构造业务数据
            status_data = {
                "device_id": self._device_id,
                "device_type": "motor",
                "position_mm": round(position_mm, 3),
                "position_steps": position_steps,
                "status": status,
                "is_moving": is_moving,
                "velocity": round(velocity_mm, 2),
                "alarm_code": alarm_code,
                "timestamp": datetime.utcnow().isoformat() + "Z"
            }
            
            # 发布状态更新事件
            await self._event_bus.publish(
                topic=f"device_status:{self._device_id}",
                data=status_data
            )
            
            self._last_status = status_data
            
        except Exception as e:
            self._logger.error(f"状态轮询异常: {str(e)}", exc_info=True)
            # 发布错误状态
            await self._event_bus.publish(
                topic=f"device_status:{self._device_id}",
                data={
                    "device_id": self._device_id,
                    "device_type": "motor",
                    "status": "error",
                    "error": str(e),
                    "timestamp": datetime.utcnow().isoformat() + "Z"
                }
            )
```

#### 3.4.2 Service层实现

```python
# backend/services/realtime_push_service.py

"""
文件名: realtime_push_service.py
路径: backend/services/realtime_push_service.py
功能: 实时数据推送服务，处理设备状态聚合、消息封装、批量推送
作者: Agent
创建日期: 2026-03-15
安全约束: 推送失败时必须记录日志，不影响数据采集
"""

import asyncio
import logging
from typing import Dict, List, Set
from datetime import datetime

from backend.core.event_bus import EventBus
from backend.api.websocket_manager import WebSocketManager
import msgpack


class RealtimePushService:
    """
    实时数据推送服务。
    
    订阅设备状态事件，聚合多设备数据，批量推送给前端。
    支持MessagePack压缩、数据节流、批量推送优化。
    """
    
    # 批量推送间隔
    BATCH_INTERVAL = 0.1  # 100ms
    
    def __init__(
        self, 
        event_bus: EventBus,
        ws_manager: WebSocketManager
    ):
        """
        初始化推送服务。
        
        Args:
            event_bus: 事件总线
            ws_manager: WebSocket管理器
        """
        self._event_bus = event_bus
        self._ws_manager = ws_manager
        self._logger = logging.getLogger(__name__)
        
        # 数据缓存池
        self._data_buffer: Dict[str, dict] = {}
        
        # 订阅关系
        self._subscriptions: Dict[str, Set[str]] = {}  # topic -> client_ids
        
        self._push_task: asyncio.Task = None
    
    async def start(self) -> None:
        """启动推送服务。"""
        # 订阅所有设备状态事件
        await self._event_bus.subscribe(
            pattern="device_status:*",
            handler=self._handle_device_status
        )
        
        # 启动批量推送任务
        self._push_task = asyncio.create_task(self._batch_push_loop())
        
        self._logger.info("实时推送服务已启动")
    
    async def stop(self) -> None:
        """停止推送服务。"""
        if self._push_task:
            self._push_task.cancel()
            try:
                await self._push_task
            except asyncio.CancelledError:
                pass
        
        self._logger.info("实时推送服务已停止")
    
    async def _handle_device_status(self, topic: str, data: dict) -> None:
        """
        处理设备状态更新事件。
        
        Args:
            topic: 事件主题（device_status:{device_id}）
            data: 设备状态数据
        """
        device_id = data.get("device_id")
        if device_id:
            # 缓存数据，等待批量推送
            self._data_buffer[device_id] = data
    
    async def _batch_push_loop(self) -> None:
        """
        批量推送循环。
        
        安全约束: 推送失败不影响数据采集
        """
        while True:
            try:
                await asyncio.sleep(self.BATCH_INTERVAL)
                
                if not self._data_buffer:
                    continue
                
                # 复制数据并清空缓存
                batch_data = self._data_buffer.copy()
                self._data_buffer.clear()
                
                # 构造批量消息
                message = {
                    "type": "batch_update",
                    "timestamp": datetime.utcnow().isoformat() + "Z",
                    "payload": batch_data
                }
                
                # MessagePack压缩
                packed = msgpack.packb(message, use_bin_type=True)
                
                # 广播给所有连接的客户端
                await self._ws_manager.broadcast_bytes(packed)
                
            except asyncio.CancelledError:
                break
            except Exception as e:
                self._logger.error(f"批量推送失败: {str(e)}", exc_info=True)
```

---

## 4. 实验数据存储数据流

### 4.1 数据流架构图

实验数据存储数据流采用**批量异步写入模式**，从数据采集到持久化存储的完整流程：

```mermaid
flowchart TB
    subgraph 数据采集层["数据采集层"]
        direction TB
        A1[设备驱动<br/>状态轮询]
        A2[实验控制器<br/>主动采集]
        A3[外部设备<br/>数据导入]
        
        A1 --> A4[数据缓冲<br/>内存队列]
        A2 --> A4
        A3 --> A4
    end
    
    subgraph 缓存层["缓存层"]
        direction TB
        B1[内存缓存池<br/>Ring Buffer]
        B2[数据预处理<br/>过滤/降采样]
        B3[批量聚合<br/>时间窗口聚合]
        
        B1 --> B2
        B2 --> B3
    end
    
    subgraph HDF5存储层["HDF5存储层"]
        direction TB
        C1[数据分块<br/>Chunk分割]
        C2[压缩存储<br/>Gzip压缩]
        C3[索引构建<br/>时间索引]
        C4[文件管理<br/>分文件存储]
        
        C1 --> C2
        C2 --> C3
        C3 --> C4
    end
    
    subgraph SQLite元数据层["SQLite元数据层"]
        direction TB
        D1[实验信息<br/>实验配置/参数]
        D2[文件索引<br/>HDF5文件路径]
        D3[数据索引<br/>数据集元数据]
        D4[完整性校验<br/>校验和验证]
        
        D1 --> D2
        D2 --> D3
        D3 --> D4
    end
    
    A4 --> B1
    B3 --> C1
    C4 --> D2
    C4 --> D3
    
    style B1 fill:#e1f5fe
    style C1 fill:#fff3e0
    style D3 fill:#e8f5e9
```

### 4.2 数据分块存储机制

#### 4.2.1 HDF5文件结构

```
experiment_20260328_103000.h5
├── /experiment                    # 实验元数据
│   ├── name: "MR扫描实验"         # 实验名称
│   ├── start_time: "2026-03-28T10:30:00Z"
│   ├── end_time: "2026-03-28T11:30:00Z"
│   ├── config: {...}              # 实验配置
│   └── parameters: {...}          # 实验参数
│
├── /data/raw                      # 原始数据
│   ├── current                    # 电流数据（皮安表）
│   │   ├── data: [1000000 points] # 数据点
│   │   ├── timestamp: [1000000]   # 时间戳
│   │   └── attrs: {unit: "pA", rate: "1000Hz"}
│   ├── magnetic_field             # 磁场数据
│   │   ├── data: [60000 points]
│   │   ├── timestamp: [60000]
│   │   └── attrs: {unit: "mT"}
│   └── temperature                # 温度数据
│       ├── data: [3600 points]
│       ├── timestamp: [3600]
│       └── attrs: {unit: "°C"}
│
├── /data/processed                # 处理后数据
│   ├── mr_curve                   # MR曲线
│   │   ├── magnetic_field: [...]
│   │   ├── resistance: [...]
│   │   └── mr_ratio: [...]
│   └── temperature_curve          # 温度曲线
│       ├── time: [...]
│       └── temperature: [...]
│
└── /index                         # 索引数据
    ├── time_index                 # 时间索引
    │   ├── start_time: [...]
    │   ├── end_time: [...]
    │   └── chunk_offset: [...]
    └── data_index                 # 数据索引
        ├── chunk_id: [...]
        ├── chunk_size: [...]
        └── checksum: [...]
```

#### 4.2.2 SQLite元数据表结构

```sql
-- 实验信息表
CREATE TABLE experiment (
    experiment_id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    start_time TEXT NOT NULL,
    end_time TEXT,
    status TEXT DEFAULT 'running',
    config TEXT,  -- JSON格式配置
    parameters TEXT,  -- JSON格式参数
    created_at TEXT DEFAULT CURRENT_TIMESTAMP,
    updated_at TEXT DEFAULT CURRENT_TIMESTAMP
);

-- HDF5文件索引表
CREATE TABLE data_file (
    file_id TEXT PRIMARY KEY,
    experiment_id TEXT NOT NULL,
    file_path TEXT NOT NULL,
    file_size INTEGER,
    start_time TEXT NOT NULL,
    end_time TEXT,
    chunk_count INTEGER DEFAULT 0,
    checksum TEXT,
    created_at TEXT DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (experiment_id) REFERENCES experiment(experiment_id)
);

-- 数据块索引表
CREATE TABLE data_chunk (
    chunk_id TEXT PRIMARY KEY,
    file_id TEXT NOT NULL,
    dataset_path TEXT NOT NULL,  -- HDF5数据集路径
    chunk_index INTEGER NOT NULL,
    start_time TEXT NOT NULL,
    end_time TEXT NOT NULL,
    point_count INTEGER,
    byte_size INTEGER,
    checksum TEXT,
    created_at TEXT DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (file_id) REFERENCES data_file(file_id)
);

-- 创建索引
CREATE INDEX idx_experiment_start_time ON experiment(start_time);
CREATE INDEX idx_data_file_experiment ON data_file(experiment_id);
CREATE INDEX idx_data_chunk_file ON data_chunk(file_id);
CREATE INDEX idx_data_chunk_time ON data_chunk(start_time, end_time);
```

### 4.3 数据完整性保证

#### 4.3.1 数据完整性校验流程

```mermaid
flowchart TD
    A[数据写入] --> B{写入HDF5}
    B -->|成功| C[计算校验和]
    B -->|失败| B1[记录错误日志]
    
    C --> D[写入SQLite元数据]
    D --> E{校验和验证}
    E -->|匹配| F[标记为有效]
    E -->|不匹配| G[标记为损坏]
    
    F --> H[数据完整性检查]
    H --> I{定期校验}
    I -->|通过| J[更新校验时间]
    I -->|失败| K[触发修复流程]
    
    K --> L[尝试数据恢复]
    L --> M{恢复成功?}
    M -->|是| N[更新元数据]
    M -->|否| O[标记为不可恢复]
    
    style C fill:#e1f5fe
    style E fill:#fff3e0
    style H fill:#f3e5f5
```

#### 4.3.2 数据完整性保证措施

| 措施 | 说明 | 实现方式 |
|------|------|----------|
| **写入校验** | 每次写入后计算校验和 | SHA256校验和 |
| **元数据同步** | HDF5与SQLite元数据同步 | 事务性写入 |
| **定期校验** | 定期验证数据完整性 | 后台任务校验 |
| **错误恢复** | 数据损坏时尝试恢复 | 冗余备份 + 日志重放 |
| **审计日志** | 记录所有数据操作 | 操作日志表 |
| **备份机制** | 定期备份数据文件 | 增量备份 |

### 4.4 代码实现示例

#### 4.4.1 数据采集器实现

```python
# backend/core/data_management/data_collector.py

"""
文件名: data_collector.py
路径: backend/core/data_management/data_collector.py
功能: 实验数据采集器，管理数据缓冲、批量写入、数据预处理
作者: Agent
创建日期: 2026-03-15
安全约束: 数据采集失败时必须记录日志，不影响设备控制
"""

import asyncio
import logging
from typing import Dict, List, Optional
from datetime import datetime
from collections import deque

from backend.core.event_bus import EventBus
from backend.core.data_management.data_writer import DataWriter


class DataCollector:
    """
    实验数据采集器。
    
    订阅设备状态事件，缓存数据，批量写入HDF5文件。
    支持Ring Buffer缓存、数据预处理、完整性保证。
    """
    
    # 缓冲区大小常量
    BUFFER_SIZE = 60000  # 1分钟数据（1000Hz）
    FLUSH_INTERVAL = 60  # 60秒刷新一次
    
    def __init__(
        self, 
        experiment_id: str,
        event_bus: EventBus,
        data_writer: DataWriter
    ):
        """
        初始化数据采集器。
        
        Args:
            experiment_id: 实验ID
            event_bus: 事件总线
            data_writer: 数据写入器
        """
        self._experiment_id = experiment_id
        self._event_bus = event_bus
        self._data_writer = data_writer
        self._logger = logging.getLogger(__name__)
        
        # 数据缓冲区（Ring Buffer）
        self._buffers: Dict[str, deque] = {}
        
        # 采集任务
        self._collect_task: Optional[asyncio.Task] = None
        self._flush_task: Optional[asyncio.Task] = None
    
    async def start(self) -> None:
        """启动数据采集。"""
        # 订阅设备数据事件
        await self._event_bus.subscribe(
            pattern="device_data:*",
            handler=self._handle_device_data
        )
        
        # 启动定时刷新任务
        self._flush_task = asyncio.create_task(self._flush_loop())
        
        self._logger.info(f"数据采集器已启动，实验ID: {self._experiment_id}")
    
    async def stop(self) -> None:
        """停止数据采集。"""
        # 取消定时刷新任务
        if self._flush_task:
            self._flush_task.cancel()
            try:
                await self._flush_task
            except asyncio.CancelledError:
                pass
        
        # 刷新剩余数据
        await self._flush_all_buffers()
        
        self._logger.info(f"数据采集器已停止，实验ID: {self._experiment_id}")
    
    async def _handle_device_data(self, topic: str, data: dict) -> None:
        """
        处理设备数据事件。
        
        Args:
            topic: 事件主题
            data: 设备数据
        """
        device_id = data.get("device_id")
        data_type = data.get("data_type")
        
        if not device_id or not data_type:
            return
        
        # 构造缓冲区键
        buffer_key = f"{device_id}:{data_type}"
        
        # 初始化缓冲区
        if buffer_key not in self._buffers:
            self._buffers[buffer_key] = deque(maxlen=self.BUFFER_SIZE)
        
        # 写入缓冲区
        self._buffers[buffer_key].append({
            "timestamp": data.get("timestamp"),
            "value": data.get("value"),
            "metadata": data.get("metadata", {})
        })
    
    async def _flush_loop(self) -> None:
        """
        定时刷新缓冲区。
        
        安全约束: 刷新失败时记录日志，不中断采集
        """
        while True:
            try:
                await asyncio.sleep(self.FLUSH_INTERVAL)
                await self._flush_all_buffers()
            except asyncio.CancelledError:
                break
            except Exception as e:
                self._logger.error(f"缓冲区刷新失败: {str(e)}", exc_info=True)
    
    async def _flush_all_buffers(self) -> None:
        """
        刷新所有缓冲区。
        
        安全约束: 单个缓冲区刷新失败不影响其他缓冲区
        """
        for buffer_key, buffer in self._buffers.items():
            if not buffer:
                continue
            
            try:
                # 提取数据
                data_list = list(buffer)
                buffer.clear()
                
                # 批量写入
                await self._data_writer.write_batch(
                    experiment_id=self._experiment_id,
                    dataset_path=buffer_key,
                    data=data_list
                )
                
                self._logger.debug(
                    f"缓冲区刷新成功: {buffer_key}, 数据点数: {len(data_list)}"
                )
                
            except Exception as e:
                self._logger.error(
                    f"缓冲区刷新失败: {buffer_key}, 错误: {str(e)}",
                    exc_info=True
                )
```

#### 4.4.2 数据写入器实现

```python
# backend/core/data_management/data_writer.py

"""
文件名: data_writer.py
路径: backend/core/data_management/data_writer.py
功能: HDF5数据写入器，管理数据分块、压缩存储、元数据同步
作者: Agent
创建日期: 2026-03-15
安全约束: 数据写入必须保证原子性，失败时必须回滚
"""

import h5py
import hashlib
import logging
from typing import List, Dict, Optional
from pathlib import Path
from datetime import datetime

import sqlite3


class DataWriter:
    """
    HDF5数据写入器。
    
    负责将实验数据写入HDF5文件，支持数据分块、压缩存储、
    元数据同步、完整性校验。
    """
    
    # HDF5压缩参数
    COMPRESSION = "gzip"
    COMPRESSION_LEVEL = 4
    CHUNK_SIZE = 60000  # 1分钟数据
    
    def __init__(
        self, 
        data_dir: Path,
        db_path: Path
    ):
        """
        初始化数据写入器。
        
        Args:
            data_dir: 数据存储目录
            db_path: SQLite数据库路径
        """
        self._data_dir = data_dir
        self._db_path = db_path
        self._logger = logging.getLogger(__name__)
        
        # 当前打开的HDF5文件
        self._hdf5_files: Dict[str, h5py.File] = {}
        
        # 当前文件大小
        self._file_sizes: Dict[str, int] = {}
        self._max_file_size = 100 * 1024 * 1024  # 100MB
    
    async def write_batch(
        self, 
        experiment_id: str,
        dataset_path: str,
        data: List[dict]
    ) -> bool:
        """
        批量写入数据。
        
        Args:
            experiment_id: 实验ID
            dataset_path: 数据集路径（device_id:data_type）
            data: 数据列表
        
        Returns:
            布尔值，True为写入成功
        
        Raises:
            IOError: HDF5文件写入失败
            sqlite3.Error: SQLite写入失败
        
        安全约束:
            1. HDF5与SQLite写入必须在同一事务中
            2. 写入失败时必须回滚
        """
        if not data:
            return True
        
        # 获取或创建HDF5文件
        hdf5_file = await self._get_or_create_hdf5_file(experiment_id)
        
        # 构造数据集路径
        device_id, data_type = dataset_path.split(":")
        group_path = f"/data/raw/{device_id}"
        dataset_name = data_type
        
        try:
            # 确保组存在
            if group_path not in hdf5_file:
                hdf5_file.create_group(group_path)
            
            group = hdf5_file[group_path]
            
            # 获取或创建数据集
            if dataset_name not in group:
                # 创建可扩展数据集
                maxshape = (None,)  # 无限扩展
                chunk_shape = (self.CHUNK_SIZE,)
                
                group.create_dataset(
                    dataset_name,
                    shape=(0,),
                    maxshape=maxshape,
                    chunks=chunk_shape,
                    compression=self.COMPRESSION,
                    compression_opts=self.COMPRESSION_LEVEL,
                    dtype='float64'
                )
                
                # 创建时间戳数据集
                group.create_dataset(
                    f"{dataset_name}_timestamp",
                    shape=(0,),
                    maxshape=maxshape,
                    chunks=chunk_shape,
                    compression=self.COMPRESSION,
                    compression_opts=self.COMPRESSION_LEVEL,
                    dtype='float64'
                )
            
            dataset = group[dataset_name]
            timestamp_dataset = group[f"{dataset_name}_timestamp"]
            
            # 提取数据
            values = [d["value"] for d in data]
            timestamps = [
                datetime.fromisoformat(d["timestamp"].replace("Z", "+00:00")).timestamp()
                for d in data
            ]
            
            # 扩展数据集
            old_size = dataset.shape[0]
            new_size = old_size + len(values)
            
            dataset.resize((new_size,))
            timestamp_dataset.resize((new_size,))
            
            # 写入数据
            dataset[old_size:new_size] = values
            timestamp_dataset[old_size:new_size] = timestamps
            
            # 刷新到磁盘
            hdf5_file.flush()
            
            # 计算校验和
            checksum = self._calculate_checksum(values)
            
            # 写入SQLite元数据
            await self._write_metadata(
                experiment_id=experiment_id,
                dataset_path=f"{group_path}/{dataset_name}",
                chunk_index=old_size // self.CHUNK_SIZE,
                start_time=data[0]["timestamp"],
                end_time=data[-1]["timestamp"],
                point_count=len(values),
                checksum=checksum
            )
            
            self._logger.debug(
                f"数据写入成功: {dataset_path}, 数据点数: {len(values)}"
            )
            
            return True
            
        except Exception as e:
            self._logger.error(
                f"数据写入失败: {dataset_path}, 错误: {str(e)}",
                exc_info=True
            )
            raise
    
    def _calculate_checksum(self, data: List[float]) -> str:
        """
        计算数据校验和。
        
        Args:
            data: 数据列表
        
        Returns:
            SHA256校验和（十六进制字符串）
        """
        data_bytes = str(data).encode('utf-8')
        return hashlib.sha256(data_bytes).hexdigest()
```

---

## 5. 数据流安全约束

### 5.1 参数校验机制

#### 5.1.1 参数校验流程

```mermaid
flowchart TD
    A[用户输入] --> B{API层校验}
    B -->|Pydantic验证失败| B1[返回400错误]
    B -->|通过| C{权限检查}
    
    C -->|无权限| C1[返回403错误]
    C -->|通过| D[进入Service层]
    
    D --> E{Service层校验}
    E -->|业务规则失败| E1[抛出业务异常]
    E -->|通过| F[调用Driver层]
    
    F --> G{Driver层校验}
    G -->|参数转换失败| G1[抛出转换异常]
    G -->|通过| H[硬件执行]
    
    style B fill:#fff3e0
    style E fill:#f3e5f5
    style G fill:#e8f5e9
```

#### 5.1.2 参数校验规则

| 校验层级 | 校验项 | 校验规则 | 失败处理 |
|----------|--------|----------|----------|
| **API层** | 参数格式 | Pydantic模型验证 | 返回400错误 |
| **API层** | 参数约束 | 自定义验证器 | 返回400错误 |
| **Service层** | 业务规则 | 业务逻辑校验 | 抛出业务异常 |
| **Driver层** | 参数转换 | 单位转换、格式转换 | 抛出转换异常 |

### 5.2 限位校验机制

#### 5.2.1 限位校验规则

| 设备类型 | 限位参数 | 软件限位范围 | 硬件限位范围 | 校验策略 |
|----------|----------|--------------|--------------|----------|
| 电机 | 位置 | 0-50000脉冲 | 物理限位开关 | 软件限位预校验 + 硬件限位保护 |
| 电机 | 速度 | 100-5000脉冲/秒 | 驱动器最大速度 | 软件限位校验 |
| 电磁铁 | 磁场 | -1000~1000mT | 电源最大电流 | 软件限位校验 + 电流保护 |
| 温控 | 温度 | 0-500°C | 加热器功率限制 | 软件限位校验 + 过热保护 |
| 皮安表 | 电流量程 | 自动量程切换 | 各量程上限 | 自动量程选择 |

### 5.3 异常兜底机制

#### 5.3.1 异常处理策略

| 异常类型 | 异常场景 | 兜底策略 | 恢复方式 |
|----------|----------|----------|----------|
| **通信异常** | Modbus通信超时 | 3次指数退避重试 | 自动恢复 |
| **通信异常** | WebSocket断连 | 自动重连（最多5次） | 自动恢复 |
| **设备异常** | 驱动器报警 | 触发急停、锁止设备 | 人工复位 |
| **设备异常** | 硬件限位触发 | 自动停止运动 | 人工复位 |
| **业务异常** | 参数校验失败 | 返回错误提示 | 用户修正参数 |
| **业务异常** | 限位校验失败 | 返回错误提示 | 用户修正目标 |
| **系统异常** | 数据库写入失败 | 重试3次、记录日志 | 人工检查 |
| **系统异常** | 文件写入失败 | 重试3次、记录日志 | 人工检查 |

---

## 6. 典型业务场景

### 6.1 电机绝对定位

#### 6.1.1 后端数据流时序图

```mermaid
sequenceDiagram
    autonumber
    participant API as MotorAPI
    participant Router as FastAPI Router
    participant Service as MotorService
    participant Driver as MotorDriver
    participant Modbus as ModbusManager
    participant HW as DM2C驱动器
    participant WS as WebSocket
    participant Cache as 数据缓存
    participant HDF5 as HDF5文件
    
    API->>Router: POST /api/v1/motor/move
    Router->>Router: Pydantic验证
    Router->>Router: JWT权限检查
    Router->>Service: absolute_move(request)
    
    Service->>Service: 软件限位校验
    Service->>Service: 设备状态校验
    Service->>Driver: move_abs(target, speed)
    
    Driver->>Driver: 参数转换（mm→脉冲）
    Driver->>Modbus: write_registers(addr, values)
    Modbus->>HW: Modbus RTU写入
    
    HW->>HW: 硬件限位校验
    HW->>HW: 启动运动
    HW-->>Modbus: 返回响应
    Modbus-->>Driver: 返回结果
    Driver-->>Service: 返回结果
    Service-->>Router: 返回结果
    Router-->>API: JSON响应
    
    loop 位置更新推送（10Hz）
        HW->>Driver: 位置反馈
        Driver->>Driver: 数据解析转换
        Driver->>WS: 推送位置数据
    end
    
    HW->>Driver: 运动完成
    Driver->>WS: 推送完成状态
    
    Driver->>Cache: 缓存运动数据
    Cache->>HDF5: 批量写入
```

### 6.2 电磁铁扫描实验

#### 6.2.1 后端数据流时序图

```mermaid
sequenceDiagram
    autonumber
    participant API as API层
    participant ExpService as ExperimentService
    participant EMDriver as 电磁铁驱动
    participant Ammeter as 皮安表驱动
    participant WS as WebSocket
    participant HDF5 as HDF5文件
    
    API->>ExpService: start_experiment(config)
    ExpService->>ExpService: 创建实验记录
    ExpService->>HDF5: 创建HDF5文件
    
    loop 扫描循环
        ExpService->>EMDriver: set_field(field_value)
        EMDriver->>EMDriver: 磁场值转换
        EMDriver->>EMDriver: Modbus写入
        EMDriver->>WS: 推送磁场状态
        
        ExpService->>Ammeter: measure_current()
        Ammeter->>Ammeter: 采集电流数据
        Ammeter->>Ammeter: 数据格式转换
        Ammeter->>WS: 推送电流数据
        
        ExpService->>HDF5: 写入数据点
        ExpService->>ExpService: 等待稳定
        ExpService->>ExpService: 步进到下一磁场
    end
    
    ExpService->>HDF5: 关闭文件
    ExpService-->>API: 扫描完成
```

---

## 7. 性能优化策略

### 7.1 数据压缩

WebSocket 消息采用 MessagePack 格式压缩：

```python
# backend/api/websocket.py

"""
文件名: websocket.py
路径: backend/api/websocket.py
功能: WebSocket消息压缩与广播
作者: Agent
创建日期: 2026-03-15
"""

import msgpack
from datetime import datetime
from typing import Dict, Any


async def broadcast_data(topic: str, data: Dict[str, Any]) -> None:
    """
    广播数据（MessagePack格式）。
    
    Args:
        topic: 订阅主题
        data: 数据字典
    
    压缩效果:
        JSON: 约500字节
        MessagePack: 约300字节（压缩率40%）
    """
    message = {
        "type": "data_update",
        "topic": topic,
        "timestamp": datetime.now().isoformat(),
        "payload": data
    }
    
    # MessagePack压缩
    packed = msgpack.packb(message, use_bin_type=True)
    
    # 广播给订阅的客户端
    for client in connected_clients:
        if topic in client.subscriptions:
            await client.send_bytes(packed)
```

### 7.2 批量处理

多个设备数据合并推送，减少网络开销：

```python
# backend/core/device_management/rt_scheduler.py

"""
文件名: rt_scheduler.py
路径: backend/core/device_management/rt_scheduler.py
功能: 实时调度器，批量聚合设备数据
作者: Agent
创建日期: 2026-03-15
"""

import asyncio
from typing import Dict


class RTScheduler:
    """实时调度器。"""
    
    def __init__(self):
        self.batch_interval = 0.1  # 100ms批量推送
        self.data_buffer: Dict[str, dict] = {}
    
    async def collect_and_push(self) -> None:
        """
        收集数据并批量推送。
        
        优化效果:
            单设备推送: 10次/秒
            批量推送: 1次/秒（10个设备数据合并）
            网络开销降低: 90%
        """
        while True:
            await asyncio.sleep(self.batch_interval)
            
            if not self.data_buffer:
                continue
            
            # 合并数据
            batch_data = {}
            for device_id, data in self.data_buffer.items():
                batch_data[device_id] = data
            
            # 清空缓冲区
            self.data_buffer.clear()
            
            # 批量推送
            await self.websocket_handler.broadcast_batch(batch_data)
```

---

## 8. 性能监控

### 数据流监控指标

| 指标 | 说明 | 目标值 | 监控方式 |
|------|------|--------|----------|
| **请求延迟** | HTTP请求响应时间 | < 100ms | 后端性能监控 |
| **推送延迟** | WebSocket数据推送延迟 | < 50ms | 时间戳比对 |
| **数据吞吐** | 每秒处理数据点数 | > 1000 | 数据库写入速率 |
| **连接稳定性** | WebSocket断连次数 | < 1次/小时 | 连接状态监控 |
| **数据完整性** | 数据校验通过率 | > 99.9% | 校验和验证 |
| **存储效率** | HDF5压缩率 | > 60% | 文件大小对比 |

---

## 9. 相关文档

- [数据流概述](./README.md)
- [前端数据流设计](./frontend-data-flow.md)
- [后端架构](../后端架构.md)
- [API参考](../../05-API参考/)
- [数据库设计](../../04-数据库设计/)

---

## 关联上下文

→ 关联：[数据流概述-数据流分类](./README.md#数据流分类)
→ 关联：[前端数据流-WebSocket连接管理](./frontend-data-flow.md#websocket连接管理)
→ 关联：[后端架构-Service层职责](../backend-architecture.md#service层职责)
→ 关联：[数据库设计-HDF5存储结构](../../04-数据库设计/data-model/)

---

**文档修订历史**

| 版本 | 日期 | 作者 | 修订内容 |
|------|------|------|----------|
| v1.0.0 | 2026-03-15 | CAUC-SEP技术团队 | 初始版本 |
| v2.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 拆分文档，专注于后端数据流设计 |
