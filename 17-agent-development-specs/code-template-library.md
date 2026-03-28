<!--
@file code-template-library.md
@path docs/technical-docs/17-agent-development-specs/code-template-library.md
@description CAUC-SEP项目代码模板库，提供Python后端、TypeScript/Vue前端、API接口、测试代码的标准模板
@author Agent
@date 2026-03-27
@version 1.0.0
@related_docs architecture-constraint-specs.md, quality-gate-specs.md
-->

# 代码模板库

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#代码模板 #Python模板 #TypeScript模板 #Vue模板 #API模板 #测试模板
- 关联模块：架构约束规范、质量门禁规范、API接口规范、测试规范
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 概述

本文档提供CAUC-SEP项目各层代码的标准模板，Agent生成代码时必须基于本模板库。所有模板均符合项目红线规则、架构约束规范、代码质量要求。

### 版本信息

- **版本**：1.0.0
- **更新日期**：2026-03-27
- **适用范围**：CAUC-SEP项目全栈代码

### 目录

- [概述](#概述)
- [Python后端代码模板](#python后端代码模板)
- [TypeScript/Vue前端代码模板](#typescriptvue前端代码模板)
- [API接口代码模板](#api接口代码模板)
- [测试代码模板](#测试代码模板)

---

## Python后端代码模板

### 文件头模板

```python
"""
文件名: {module_name}.py
路径: backend/{layer}/{module_name}.py
功能: {功能描述，说明模块职责、核心能力}
作者: Agent
创建日期: {YYYY-MM-DD}
依赖: {依赖的第三方库、项目内部模块}
安全约束: {设备控制代码必须标注安全约束、兜底逻辑}

变更历史:
    - {YYYY-MM-DD} Agent: 初始创建
    - {YYYY-MM-DD} Agent: {变更说明}
"""
```

### API层代码模板

```python
"""
文件名: motor.py
路径: backend/api/v1/motor.py
功能: 步进电机控制API路由，提供运动控制、状态查询、PR路径配置接口
作者: Agent
创建日期: 2026-03-27
依赖: FastAPI 0.109+, Pydantic 2.5+
安全约束: 所有运动指令必须通过Service层校验，禁止直接操作硬件
"""

from fastapi import APIRouter, Depends, HTTPException, status
from typing import Annotated

from backend.schemas.motor import (
    MotorMoveRequest,
    MotorMoveResponse,
    MotorStatusResponse,
    MotorPRConfigRequest,
)
from backend.services.motor_control_service import MotorControlService
from backend.api.deps import get_motor_service
from backend.core.exceptions import DeviceCommunicationError, DeviceAlarmError


router = APIRouter(prefix="/motor", tags=["步进电机控制"])


@router.post(
    "/move",
    response_model=MotorMoveResponse,
    summary="执行电机绝对定位运动",
    description="下发电机绝对定位指令，自动执行软件限位校验"
)
async def move_motor(
    request: MotorMoveRequest,
    service: Annotated[MotorControlService, Depends(get_motor_service)]
) -> MotorMoveResponse:
    """
    执行电机绝对定位运动
    
    Args:
        request: 电机运动请求参数
        service: 电机控制服务实例（依赖注入）
    
    Returns:
        MotorMoveResponse: 运动指令执行结果
    
    Raises:
        HTTPException: 参数校验失败、设备通信异常、设备报警
    """
    try:
        result = service.absolute_move(request)
        return MotorMoveResponse(
            code=200,
            data={"success": result, "target_position": request.target_position},
            msg="运动指令下发成功"
        )
    except ValueError as e:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail=f"参数校验失败: {str(e)}"
        )
    except DeviceAlarmError as e:
        raise HTTPException(
            status_code=status.HTTP_423_LOCKED,
            detail=f"设备处于报警状态: {str(e)}"
        )
    except DeviceCommunicationError as e:
        raise HTTPException(
            status_code=status.HTTP_503_SERVICE_UNAVAILABLE,
            detail=f"设备通信异常: {str(e)}"
        )


@router.get(
    "/status",
    response_model=MotorStatusResponse,
    summary="查询电机实时状态"
)
async def get_motor_status(
    service: Annotated[MotorControlService, Depends(get_motor_service)]
) -> MotorStatusResponse:
    """查询电机实时状态，包含位置、速度、报警状态"""
    status_data = service.get_motor_status()
    return MotorStatusResponse(
        code=200,
        data=status_data,
        msg="状态查询成功"
    )
```

### Service层代码模板

```python
"""
文件名: motor_control_service.py
路径: backend/services/motor_control_service.py
功能: 步进电机控制业务逻辑层，处理运动控制、限位校验、PR路径管理
作者: Agent
创建日期: 2026-03-27
依赖: Pydantic 2.5+
安全约束: 所有运动指令必须先执行软件限位预校验，异常时必须触发安全停机
"""

import logging
from typing import Optional, Dict, Any

from backend.drivers.motor_driver import MotorDriver
from backend.models.experiment_model import ExperimentModel
from backend.schemas.motor import MotorMoveRequest, MotorPRConfig
from backend.core.exceptions import DeviceCommunicationError, DeviceAlarmError
from backend.core.constants import (
    MOTOR_MAX_POSITION_LIMIT,
    MOTOR_MIN_POSITION_LIMIT,
    MOTOR_DEFAULT_SPEED,
)


class MotorControlService:
    """
    步进电机控制核心服务类。
    
    提供电机运动控制、PR路径编程、限位校验、急停执行能力，
    所有方法均集成软件限位二次校验、异常兜底停机逻辑，
    驱动层通信异常时自动触发安全状态锁止。
    
    Attributes:
        _driver: 电机驱动实例
        _model: 实验数据模型实例
        _logger: 日志记录器
        _limit_config: 软件限位配置
    """
    
    def __init__(
        self,
        driver: MotorDriver,
        model: ExperimentModel,
        limit_config: Optional[Dict[str, int]] = None
    ):
        """
        初始化电机控制服务
        
        Args:
            driver: 电机驱动实例（依赖注入）
            model: 实验数据模型实例（依赖注入）
            limit_config: 软件限位配置，默认使用全局配置
        """
        self._driver = driver
        self._model = model
        self._logger = logging.getLogger(__name__)
        self._limit_config = limit_config or {
            "min_position": MOTOR_MIN_POSITION_LIMIT,
            "max_position": MOTOR_MAX_POSITION_LIMIT,
        }
    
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
            DeviceCommunicationError: 与驱动器通信失败
        
        Example:
            >>> service = MotorControlService(driver, model)
            >>> req = MotorMoveRequest(target_position=10000, speed=500)
            >>> result = service.absolute_move(req)
            >>> print("运动执行成功" if result else "执行失败")
        
        安全约束:
            1. 运动指令下发前必须执行目标位置预校验，超出限位直接拦截
            2. 驱动器处于报警状态时，禁止下发任何运动指令
            3. 通信失败时必须记录错误日志，触发状态锁止
        """
        # 前置安全校验：拦截超限位请求，避免机械撞机
        if not ignore_limits and not self._check_position_in_limits(request.target_position):
            self._logger.warning(
                f"目标位置{request.target_position}超出软件限位范围"
                f"[{self._limit_config['min_position']}, {self._limit_config['max_position']}]"
            )
            raise ValueError(
                f"目标位置{request.target_position}超出软件限位范围"
            )
        
        # 前置状态校验：报警状态下禁止运动
        alarm_status = self._driver.get_alarm_status()
        if alarm_status != 0:
            self._logger.error(f"驱动器处于报警状态，报警代码: {alarm_status}")
            raise DeviceAlarmError(f"驱动器处于报警状态，报警代码: {alarm_status}")
        
        # 驱动层指令下发，带超时重试机制
        try:
            result = self._driver.write_position(
                position=request.target_position,
                speed=request.speed,
                acceleration=request.acceleration or 100
            )
            
            # 记录操作日志
            self._log_operation("absolute_move", request.model_dump())
            
            return result
        except Exception as e:
            # 通信异常兜底：记录日志，锁止设备
            self._logger.error(f"电机运动指令下发失败: {str(e)}", exc_info=True)
            self._lock_device_status()
            raise DeviceCommunicationError(f"电机运动指令下发失败: {str(e)}")
    
    def _check_position_in_limits(self, position: int) -> bool:
        """检查目标位置是否在软件限位范围内"""
        return (
            self._limit_config["min_position"] <= position
            <= self._limit_config["max_position"]
        )
    
    def _lock_device_status(self) -> None:
        """锁止设备状态，禁止后续运动指令"""
        self._logger.warning("设备状态已锁止，请检查设备连接后复位")
        # 实现状态锁止逻辑...
    
    def _log_operation(self, operation: str, params: Dict[str, Any]) -> None:
        """记录操作日志到数据库"""
        self._model.save_operation_log(operation=operation, params=params)
```

### Driver层代码模板

```python
"""
文件名: motor_driver.py
路径: backend/drivers/motor_driver.py
功能: 步进电机驱动层，负责Modbus通信、寄存器读写、设备状态管理
作者: Agent
创建日期: 2026-03-27
依赖: PyModbus 3.5+
安全约束: 通信异常时必须返回明确错误，禁止静默失败
"""

import logging
from typing import Optional
from enum import IntEnum

from backend.drivers.base_device import BaseDevice
from backend.drivers.modbus_comm_manager import ModbusCommManager
from backend.core.constants import (
    MOTOR_POSITION_REG_ADDR,
    MOTOR_SPEED_REG_ADDR,
    MOTOR_ALARM_STATUS_REG_ADDR,
    MODBUS_DEFAULT_TIMEOUT,
    MODBUS_MAX_RETRIES,
)


class MotorAlarmCode(IntEnum):
    """电机报警代码枚举"""
    NORMAL = 0
    OVER_CURRENT = 1
    OVER_VOLTAGE = 2
    OVER_TEMPERATURE = 3
    POSITION_ERROR = 4


class MotorDriver(BaseDevice):
    """
    步进电机驱动类。
    
    负责与雷赛DM2C驱动器的Modbus通信，提供位置写入、状态读取能力，
    所有通信操作均包含超时重试、错误帧过滤机制。
    
    Attributes:
        _modbus_manager: **Modbus通信管理器**实例
        _device_address: 设备 **Modbus地址**
        _logger: 日志记录器
    """
    
    def __init__(
        self,
        modbus_manager: ModbusCommManager,
        device_address: int = 1
    ):
        """
        初始化电机驱动
        
        Args:
            modbus_manager: **Modbus通信管理器**实例（依赖注入）
            device_address: 设备 **Modbus地址**，默认1
        """
        self._modbus_manager = modbus_manager
        self._device_address = device_address
        self._logger = logging.getLogger(__name__)
    
    def write_position(
        self,
        position: int,
        speed: int,
        acceleration: int = 100
    ) -> bool:
        """
        写入目标位置到驱动器
        
        Args:
            position: 目标脉冲位置，有符号32位整数
            speed: 运动速度，单位脉冲/秒
            acceleration: 加减速时间，单位ms
        
        Returns:
            布尔值，写入结果
        
        Raises:
            ModbusCommunicationError: **Modbus通信**失败
        
        安全约束:
            1. 写入前必须检查设备连接状态
            2. 通信失败必须抛出异常，禁止返回False静默失败
        """
        # 参数合法性校验
        if not self._validate_position_params(position, speed):
            raise ValueError("运动参数不合法")
        
        # 检查设备连接状态
        if not self._modbus_manager.is_connected():
            raise ConnectionError("Modbus连接未建立")
        
        try:
            # 写入速度寄存器
            self._modbus_manager.write_register(
                address=MOTOR_SPEED_REG_ADDR,
                value=speed,
                unit=self._device_address,
                timeout=MODBUS_DEFAULT_TIMEOUT,
                retries=MODBUS_MAX_RETRIES
            )
            
            # 写入位置寄存器（触发运动）
            # 有符号32位整数需要拆分为高低16位
            position_high = (position >> 16) & 0xFFFF
            position_low = position & 0xFFFF
            
            self._modbus_manager.write_registers(
                address=MOTOR_POSITION_REG_ADDR,
                values=[position_low, position_high],
                unit=self._device_address,
                timeout=MODBUS_DEFAULT_TIMEOUT,
                retries=MODBUS_MAX_RETRIES
            )
            
            self._logger.info(
                f"电机运动指令下发成功: position={position}, speed={speed}"
            )
            return True
            
        except Exception as e:
            self._logger.error(f"电机位置写入失败: {str(e)}", exc_info=True)
            raise
    
    def get_alarm_status(self) -> int:
        """
        读取驱动器报警状态
        
        Returns:
            报警代码，0表示正常，非0表示报警
        """
        try:
            result = self._modbus_manager.read_holding_registers(
                address=MOTOR_ALARM_STATUS_REG_ADDR,
                count=1,
                unit=self._device_address,
                timeout=MODBUS_DEFAULT_TIMEOUT,
                retries=MODBUS_MAX_RETRIES
            )
            return result.registers[0]
        except Exception as e:
            self._logger.error(f"读取报警状态失败: {str(e)}")
            return -1  # 通信失败返回-1
    
    def _validate_position_params(self, position: int, speed: int) -> bool:
        """校验运动参数合法性"""
        # 位置范围：-2147483648 ~ 2147483647（有符号32位）
        # 速度范围：100 ~ 5000 脉冲/秒
        return -2147483648 <= position <= 2147483647 and 100 <= speed <= 5000
    
    def emergency_stop(self) -> bool:
        """执行紧急停止（最高优先级）"""
        # 急停指令优先写入，跳过通信队列等待
        try:
            self._modbus_manager.write_register(
                address=0x0200,  # **急停寄存器地址**
                value=1,
                unit=self._device_address,
                priority=0,  # 最高优先级
                timeout=1000
            )
            self._logger.warning("急停指令已下发")
            return True
        except Exception as e:
            self._logger.critical(f"急停指令下发失败: {str(e)}")
            return False
```

### 异常处理模板

```python
"""
文件名: exceptions.py
路径: backend/core/exceptions.py
功能: 项目自定义异常类，统一异常处理机制
作者: Agent
创建日期: 2026-03-27
"""

from typing import Optional, Any


class CAUCSEPBaseException(Exception):
    """CAUC-SEP项目基础异常类"""
    
    def __init__(
        self,
        message: str,
        error_code: Optional[int] = None,
        details: Optional[Any] = None
    ):
        self.message = message
        self.error_code = error_code
        self.details = details
        super().__init__(self.message)


class DeviceCommunicationError(CAUCSEPBaseException):
    """设备通信异常"""
    pass


class DeviceAlarmError(CAUCSEPBaseException):
    """设备报警异常"""
    pass


class ValidationError(CAUCSEPBaseException):
    """参数校验异常"""
    pass
```

### 日志记录模板

```python
"""
文件名: logging_config.py
路径: backend/core/logging_config.py
功能: 日志配置，统一日志格式、分级、输出
作者: Agent
创建日期: 2026-03-27
"""

import logging
import sys
from pathlib import Path
from datetime import datetime


def setup_logging(log_level: str = "INFO", log_dir: str = "logs") -> None:
    """
    配置项目日志系统
    
    Args:
        log_level: 日志级别，默认INFO
        log_dir: 日志文件目录，默认logs
    """
    # 创建日志目录
    log_path = Path(log_dir)
    log_path.mkdir(parents=True, exist_ok=True)
    
    # 日志格式
    log_format = (
        "%(asctime)s | %(levelname)-8s | %(name)s | "
        "%(filename)s:%(lineno)d | %(message)s"
    )
    date_format = "%Y-%m-%d %H:%M:%S"
    
    # 配置根日志器
    logging.basicConfig(
        level=getattr(logging, log_level.upper()),
        format=log_format,
        datefmt=date_format,
        handlers=[
            # 控制台输出
            logging.StreamHandler(sys.stdout),
            # 文件输出
            logging.FileHandler(
                log_path / f"cauc_sep_{datetime.now().strftime('%Y%m%d')}.log",
                encoding="utf-8"
            )
        ]
    )
    
    # 第三方库日志级别控制
    logging.getLogger("pymodbus").setLevel(logging.WARNING)
    logging.getLogger("uvicorn").setLevel(logging.INFO)
```

---

## TypeScript/Vue前端代码模板

### 文件头模板

```typescript
/**
 * @file {module_name}.ts
 * @path frontend/src/{layer}/{module_name}.ts
 * @description {功能描述}
 * @author Agent
 * @date {YYYY-MM-DD}
 * @dependencies {依赖的第三方库、项目内部模块}
 * @safety {安全约束说明}
 */
```

### API Service代码模板

```typescript
/**
 * @file motor-api.ts
 * @path frontend/src/api/motor-api.ts
 * @description 步进电机控制API封装，统一请求拦截、响应处理、异常重试
 * @author Agent
 * @date 2026-03-27
 * @dependencies axios 1.8.3, @/utils/unwrapResponse
 * @safety 急停相关接口必须跳过请求队列，优先执行，超时重试3次
 */

import { axios } from '@/utils/request';
import { unwrapResponse } from '@/utils/unwrapResponse';
import type { AxiosResponse } from 'axios';
import { z } from 'zod';

/** API基础路径 */
const API_BASE_URL = '/api/v1';

/** 电机运动请求参数校验Schema */
const MotorMoveRequestSchema = z.object({
  targetPosition: z.number().int().min(0).max(50000),
  speed: z.number().int().min(100).max(5000),
  acceleration: z.number().int().optional().default(100),
});

/** 电机运动请求类型 */
export type MotorMoveRequest = z.infer<typeof MotorMoveRequestSchema>;

/** 电机状态响应类型 */
export interface MotorStatus {
  position: number;
  speed: number;
  alarmCode: number;
  isConnected: boolean;
}

/**
 * 步进电机API服务类
 * 
 * @remarks
 * 所有接口统一使用 **unwrapResponse** 解包，内置3次超时重试机制
 * 急停接口优先执行，跳过请求队列，保障最高优先级
 */
export class MotorApiService {
  readonly #basePath = `${API_BASE_URL}/motor`;
  readonly #maxRetries = 3;

  /**
   * 执行电机绝对定位运动
   * 
   * @param request - 电机运动请求参数
   * @param request.targetPosition - 目标脉冲位置，范围0-50000
   * @param request.speed - 运动速度，单位脉冲/秒
   * @param request.acceleration - 加减速时间，单位ms，默认100
   * @returns Promise<boolean> 指令执行结果
   * @throws {ValidationError} 参数校验失败
   * @throws {ApiRequestError} 接口请求失败
   * 
   * @example
   * ```typescript
   * const motorApi = new MotorApiService();
   * const result = await motorApi.absoluteMove({
   *   targetPosition: 10000,
   *   speed: 500
   * });
   * ```
   */
  async absoluteMove(request: MotorMoveRequest): Promise<boolean> {
    // 前置参数校验，避免无效请求
    const validateResult = MotorMoveRequestSchema.safeParse(request);
    if (!validateResult.success) {
      throw new Error(`运动参数校验失败: ${validateResult.error.message}`);
    }

    try {
      const response: AxiosResponse = await axios.post(
        `${this.#basePath}/move`,
        validateResult.data
      );
      return unwrapResponse(response);
    } catch (error) {
      console.error('[MotorApi] 运动指令下发失败:', error);
      throw error;
    }
  }

  /**
   * 查询电机实时状态
   * @returns Promise<MotorStatus> 电机状态数据
   */
  async getStatus(): Promise<MotorStatus> {
    const response = await axios.get(`${this.#basePath}/status`);
    return unwrapResponse(response);
  }

  /**
   * 执行电机紧急停止
   * @internal 仅内部紧急场景调用，UI层使用全局急停接口
   */
  async #emergencyStop(): Promise<boolean> {
    // 急停指令跳过请求队列，优先执行
    const response = await axios.post(
      `${this.#basePath}/emergency_stop`,
      {},
      { priority: 0, timeout: 1000 }
    );
    return unwrapResponse(response);
  }
}
```

### Vue组件代码模板

```vue
<!--
@file MotorControlPanel.vue
@path frontend/src/views/MotorControlPanel.vue
@description 步进电机控制主页面，包含基础运动控制、PR路径配置、IO端口管理
@author Agent
@date 2026-03-27
@safety 所有运动操作必须二次确认，急停按钮全局置顶，限位异常实时告警
-->

<script setup lang="ts">
import { ref, computed, watch, onMounted, onUnmounted } from 'vue';
import { ElMessage, ElMessageBox } from 'element-plus';
import { debounce } from 'lodash-es';

import { useDeviceStore } from '@/stores/device';
import { useMotorStatus } from '@/composables/use-motor-status';
import type { MotorMoveRequest, MotorPRConfig } from '@/types/motor';

import MotorStatusCard from '@/components/motor/MotorStatusCard.vue';
import EmergencyStopButton from '@/components/common/EmergencyStopButton.vue';

// === 组合式函数调用 ===
const deviceStore = useDeviceStore();
const {
  motorStatus,
  isConnected,
  isAlarm,
  refreshMotorStatus
} = useMotorStatus();

// === 响应式状态 ===
const isMoveLoading = ref(false);
const targetPosition = ref(0);
const moveSpeed = ref(500);

// === 计算属性 ===
/** 目标位置是否在软件限位范围内 */
const isPositionInLimit = computed(() => {
  const { minPosition, maxPosition } = deviceStore.motorLimitConfig;
  return targetPosition.value >= minPosition && targetPosition.value <= maxPosition;
});

/** 运动按钮是否禁用 */
const moveButtonDisabled = computed(() => {
  return !isConnected.value || isAlarm.value || !isPositionInLimit.value || isMoveLoading.value;
});

// === 方法 ===
/**
 * 执行绝对定位运动
 */
async function handleAbsoluteMove(): Promise<void> {
  if (!isPositionInLimit.value) {
    ElMessage.error('目标位置超出软件限位范围');
    return;
  }

  isMoveLoading.value = true;
  try {
    const request: MotorMoveRequest = {
      targetPosition: targetPosition.value,
      speed: moveSpeed.value
    };
    await deviceStore.motorApi.absoluteMove(request);
    ElMessage.success('运动指令下发成功');
  } catch (error) {
    ElMessage.error(`运动指令下发失败: ${error.message || '未知错误'}`);
  } finally {
    isMoveLoading.value = false;
  }
}

// === 生命周期 ===
onMounted(() => {
  refreshMotorStatus();
  deviceStore.startMotorStatusPolling();
});

onUnmounted(() => {
  deviceStore.stopMotorStatusPolling();
});
</script>

<template>
  <div class="motor-control-panel">
    <header class="panel-header">
      <h2>步进电机控制</h2>
      <EmergencyStopButton class="emergency-stop-btn" />
    </header>

    <MotorStatusCard
      :status="motorStatus"
      :is-connected="isConnected"
      :is-alarm="isAlarm"
    />

    <div class="control-area">
      <el-form label-width="120px">
        <el-form-item label="目标位置">
          <el-input-number
            v-model="targetPosition"
            :min="deviceStore.motorLimitConfig.minPosition"
            :max="deviceStore.motorLimitConfig.maxPosition"
            :disabled="moveButtonDisabled"
          />
        </el-form-item>
        <el-form-item label="运动速度">
          <el-input-number
            v-model="moveSpeed"
            :min="100"
            :max="5000"
            :disabled="moveButtonDisabled"
          />
        </el-form-item>
      </el-form>

      <el-button
        type="primary"
        :loading="isMoveLoading"
        :disabled="moveButtonDisabled"
        @click="handleAbsoluteMove"
      >
        绝对定位
      </el-button>
    </div>
  </div>
</template>

<style scoped lang="scss">
.motor-control-panel {
  padding: 16px 24px;
  background: var(--color-bg-page);
  min-height: 100vh;
}
</style>
```

---

## API接口代码模板

### RESTful API设计模板

```python
# 标准CRUD接口模板

# 创建资源 - POST
@router.post(
    "/experiments",
    response_model=ExperimentResponse,
    status_code=status.HTTP_201_CREATED,
    summary="创建新实验"
)
async def create_experiment(
    request: ExperimentCreateRequest,
    service: ExperimentService = Depends(get_experiment_service)
) -> ExperimentResponse:
    """创建新实验记录"""
    result = service.create_experiment(request)
    return ExperimentResponse(code=201, data=result, msg="创建成功")


# 查询资源列表 - GET
@router.get(
    "/experiments",
    response_model=ExperimentListResponse,
    summary="查询实验列表"
)
async def list_experiments(
    skip: int = Query(0, ge=0, description="跳过记录数"),
    limit: int = Query(100, ge=1, le=1000, description="返回记录数"),
    service: ExperimentService = Depends(get_experiment_service)
) -> ExperimentListResponse:
    """分页查询实验列表"""
    result = service.list_experiments(skip=skip, limit=limit)
    return ExperimentListResponse(code=200, data=result, msg="查询成功")


# 查询单个资源 - GET
@router.get(
    "/experiments/{experiment_id}",
    response_model=ExperimentResponse,
    summary="查询实验详情"
)
async def get_experiment(
    experiment_id: int = Path(..., ge=1, description="实验ID"),
    service: ExperimentService = Depends(get_experiment_service)
) -> ExperimentResponse:
    """查询单个实验详情"""
    result = service.get_experiment(experiment_id)
    if not result:
        raise HTTPException(status_code=404, detail="实验不存在")
    return ExperimentResponse(code=200, data=result, msg="查询成功")


# 更新资源 - PUT
@router.put(
    "/experiments/{experiment_id}",
    response_model=ExperimentResponse,
    summary="更新实验信息"
)
async def update_experiment(
    experiment_id: int,
    request: ExperimentUpdateRequest,
    service: ExperimentService = Depends(get_experiment_service)
) -> ExperimentResponse:
    """更新实验信息"""
    result = service.update_experiment(experiment_id, request)
    return ExperimentResponse(code=200, data=result, msg="更新成功")


# 删除资源 - DELETE
@router.delete(
    "/experiments/{experiment_id}",
    status_code=status.HTTP_204_NO_CONTENT,
    summary="删除实验"
)
async def delete_experiment(
    experiment_id: int,
    service: ExperimentService = Depends(get_experiment_service)
) -> None:
    """删除实验记录"""
    service.delete_experiment(experiment_id)
```

---

## 测试代码模板

### Python单元测试模板

```python
"""
文件名: test_motor_control_service.py
路径: backend/tests/services/test_motor_control_service.py
功能: 电机控制服务单元测试
作者: Agent
创建日期: 2026-03-27
"""

import pytest
from unittest.mock import Mock, patch, MagicMock

from backend.services.motor_control_service import MotorControlService
from backend.schemas.motor import MotorMoveRequest
from backend.core.exceptions import DeviceAlarmError, DeviceCommunicationError


class TestMotorControlService:
    """电机控制服务测试类"""
    
    @pytest.fixture
    def mock_driver(self) -> Mock:
        """创建模拟驱动实例"""
        driver = Mock()
        driver.get_alarm_status.return_value = 0
        driver.write_position.return_value = True
        return driver
    
    @pytest.fixture
    def mock_model(self) -> Mock:
        """创建模拟数据模型实例"""
        return Mock()
    
    @pytest.fixture
    def service(
        self,
        mock_driver: Mock,
        mock_model: Mock
    ) -> MotorControlService:
        """创建服务实例"""
        return MotorControlService(driver=mock_driver, model=mock_model)
    
    def test_absolute_move_success(
        self,
        service: MotorControlService,
        mock_driver: Mock
    ) -> None:
        """测试绝对定位运动成功场景"""
        # Arrange
        request = MotorMoveRequest(target_position=10000, speed=500)
        
        # Act
        result = service.absolute_move(request)
        
        # Assert
        assert result is True
        mock_driver.write_position.assert_called_once_with(
            position=10000,
            speed=500,
            acceleration=100
        )
    
    def test_absolute_move_position_out_of_limit(
        self,
        service: MotorControlService
    ) -> None:
        """测试目标位置超出限位范围"""
        # Arrange
        request = MotorMoveRequest(target_position=100000, speed=500)
        
        # Act & Assert
        with pytest.raises(ValueError, match="超出软件限位范围"):
            service.absolute_move(request)
    
    def test_absolute_move_device_alarm(
        self,
        service: MotorControlService,
        mock_driver: Mock
    ) -> None:
        """测试设备报警状态下禁止运动"""
        # Arrange
        mock_driver.get_alarm_status.return_value = 1  # 模拟报警状态
        request = MotorMoveRequest(target_position=10000, speed=500)
        
        # Act & Assert
        with pytest.raises(DeviceAlarmError):
            service.absolute_move(request)
    
    def test_absolute_move_communication_error(
        self,
        service: MotorControlService,
        mock_driver: Mock
    ) -> None:
        """测试通信异常处理"""
        # Arrange
        mock_driver.write_position.side_effect = Exception("通信失败")
        request = MotorMoveRequest(target_position=10000, speed=500)
        
        # Act & Assert
        with pytest.raises(DeviceCommunicationError):
            service.absolute_move(request)
```

### Vue组件测试模板

```typescript
/**
 * @file MotorControlPanel.spec.ts
 * @path frontend/src/views/__tests__/MotorControlPanel.spec.ts
 * @description 电机控制面板组件测试
 * @author Agent
 * @date 2026-03-27
 */

import { describe, it, expect, vi, beforeEach } from 'vitest';
import { mount } from '@vue/test-utils';
import { createPinia, setActivePinia } from 'pinia';
import MotorControlPanel from '../MotorControlPanel.vue';

describe('MotorControlPanel', () => {
  beforeEach(() => {
    setActivePinia(createPinia());
  });

  it('应该正确渲染组件', () => {
    const wrapper = mount(MotorControlPanel);
    expect(wrapper.find('.motor-control-panel').exists()).toBe(true);
  });

  it('设备未连接时运动按钮应该禁用', async () => {
    const wrapper = mount(MotorControlPanel);
    const deviceStore = useDeviceStore();
    
    deviceStore.isConnected = false;
    await wrapper.vm.$nextTick();
    
    const moveButton = wrapper.find('.el-button[type="primary"]');
    expect(moveButton.attributes('disabled')).toBeDefined();
  });

  it('点击绝对定位按钮应该调用API', async () => {
    const wrapper = mount(MotorControlPanel);
    const deviceStore = useDeviceStore();
    
    deviceStore.isConnected = true;
    deviceStore.motorApi.absoluteMove = vi.fn().mockResolvedValue(true);
    
    await wrapper.find('.el-button[type="primary"]').trigger('click');
    
    expect(deviceStore.motorApi.absoluteMove).toHaveBeenCalled();
  });
});
```

---

## 相关文档链接

- [架构约束规范.md](./architecture-constraint-specs.md) - 分层架构职责边界
- [质量门禁规范.md](./quality-gate-specs.md) - 代码质量检查规则
- [API接口规范](../05-API接口规范/) - API设计详细规范
- [测试规范](../13-测试规范/) - 测试编写详细规范

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|-----|------|-----|---------|
| 1.0.0 | 2026-03-27 | Agent | 初始版本，创建各层代码模板 |

## 关联上下文

→ 关联：[架构约束规范-分层架构职责边界](./architecture-constraint-specs.md#分层架构职责边界)
→ 关联：[架构约束规范-依赖注入规范](./architecture-constraint-specs.md#依赖注入规范)
→ 关联：[质量门禁规范-类型检查规范](./quality-gate-specs.md#类型检查规范)
→ 关联：[质量门禁规范-测试覆盖率要求](./quality-gate-specs.md#测试覆盖率要求)
