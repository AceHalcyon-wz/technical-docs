<!--
文件名: anti-patterns.md
路径: docs/technical-docs/03-system-architecture/architecture-overview/anti-patterns.md
功能: CAUC-SEP架构反模式警示
作者: Agent
创建日期: 2026-03-28
依赖: README.md, six-layer-architecture.md
-->

# 架构反模式警示

## 📌 元数据
- **文档版本**：v1.0.0
- **最后更新**：2026-03-28
- **检索标签**：#架构反模式 #分层违规 #紧耦合 #循环依赖 #职责混乱
- **关联模块**：[整体架构](./README.md)、[后端架构](../backend-arch/README.md)、[前端架构](../frontend-arch/README.md)
- **适用范围**：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

1. [反模式清单](#1-反模式清单)
2. [反模式示例与修正](#2-反模式示例与修正)
3. [架构违规检测](#3-架构违规检测)

---

## 1. 反模式清单

| 反模式ID | 名称 | 描述 | 风险等级 |
|----------|------|------|----------|
| AP-001 | 前端直接操作硬件 | 前端绕过API层直接调用驱动 | 致命 |
| AP-002 | API包含业务逻辑 | 路由层包含复杂业务判断 | 高 |
| AP-003 | Service直接操作硬件 | 业务层直接读写寄存器 | 致命 |
| AP-004 | Driver包含业务逻辑 | 驱动层包含限位校验等业务规则 | 高 |
| AP-005 | 跨层直接访问数据库 | 绕过Model层直接操作存储 | 中 |
| AP-006 | 循环依赖 | 层与层之间形成循环调用 | 高 |
| AP-007 | 硬编码依赖 | 直接实例化依赖对象而非注入 | 中 |
| AP-008 | 绕过安全机制 | 跳过限位校验、急停优先级 | 致命 |

---

## 2. 反模式示例与修正

### 2.1 反模式 AP-001：前端直接操作硬件

#### 错误示例

```typescript
// 错误示例：前端直接调用驱动
// frontend/src/views/MotorControl.vue

// 错误：直接导入驱动模块
import { DM2CDriver } from '@/drivers/dm2c'  // 禁止！

async function handleMove() {
  const driver = new DM2CDriver()  // 禁止：前端实例化驱动
  await driver.move_abs(1000, 500) // 禁止：前端直接操作硬件
}
```

#### 正确示例

```typescript
// 正确示例：通过API层调用
// frontend/src/views/MotorControl.vue

import { MotorApiService } from '@/api/services/motor-api-service'

const motorApi = new MotorApiService('stepper_01')

async function handleMove() {
  // 正确：通过API层发起请求
  const result = await motorApi.absoluteMove({
    targetPosition: 1000,
    speed: 500
  })
}
```

---

### 2.2 反模式 AP-002：API包含业务逻辑

#### 错误示例

```python
# 错误示例：API路由包含业务逻辑
# backend/api/motor.py

@router.post("/move")
async def motor_move(request: MoveRequest):
    driver = get_dm2c()

    # 错误：API层包含限位校验业务逻辑
    if request.position_mm > 100:
        raise HTTPException(400, "超出限位")

    # 错误：API层包含报警检查业务逻辑
    status = await driver.read_status()
    if status.get("alarm"):
        raise HTTPException(400, "设备报警")

    # 错误：API层直接操作驱动
    result = await driver.move_abs(request.position_mm)
    return {"success": result}
```

#### 正确示例

```python
# 正确示例：API层仅做参数校验和路由分发
# backend/api/motor.py

from services.device_services.motor_service import get_motor_control_service

@router.post("/move")
async def motor_move(
    request: MoveRequest,
    driver: LeadshineDM2C = Depends(get_dm2c),
):
    """
    电机绝对定位API。

    API层职责：
    1. 参数格式校验（Pydantic自动完成）
    2. 调用Service层执行业务逻辑
    3. 包装响应格式
    """
    # 正确：调用Service层处理业务逻辑
    service = get_motor_control_service()
    result = await service.absolute_move(
        device_id=DM2C_DEVICE_ID,
        position_mm=request.position_mm,
        speed_mm_s=request.velocity_mm_s,
    )

    # 正确：统一响应格式
    return success_response(
        data=result.data,
        message=result.message,
    )
```

---

### 2.3 反模式 AP-003：Service直接操作硬件

#### 错误示例

```python
# 错误示例：Service层直接操作寄存器
# backend/services/device_services/motor_service.py

class MotorControlService:
    async def absolute_move(self, position_mm: float):
        # 错误：Service层直接操作Modbus寄存器
        modbus_client = ModbusSerialClient(port='COM3')
        position_steps = int(position_mm * 1000)

        # 错误：直接写入寄存器
        modbus_client.write_register(0x0001, position_steps & 0xFFFF)
        modbus_client.write_register(0x0002, position_steps >> 16)
```

#### 正确示例

```python
# 正确示例：Service层通过Driver接口操作
# backend/services/device_services/motor_service.py

class MotorControlService(BaseDeviceService[Any]):
    """
    步进电机控制业务逻辑服务。

    Service层职责：
    1. 业务规则校验（软件限位、报警状态）
    2. 调用Driver层接口
    3. 异常处理与兜底逻辑
    """

    async def absolute_move(
        self,
        device_id: str,
        position_mm: float,
        speed_mm_s: float,
    ) -> ServiceResult:
        # 正确：获取注入的驱动实例
        driver = self.get_driver(device_id)
        if driver is None:
            return ServiceResult(success=False, message="设备未注册")

        # 正确：业务层执行限位校验
        passed, message, _ = self._limit_check_service.pre_check_motion(
            device_id=device_id,
            target_position=position_mm,
            current_position=self._get_current_position(device_id),
        )
        if not passed:
            return ServiceResult(success=False, message=message)

        # 正确：通过Driver接口操作硬件
        try:
            success = await driver.move_abs(position_mm, speed_mm_s)
            return ServiceResult(success=success, message="运动指令已下发")
        except Exception as e:
            # 正确：异常兜底处理
            logger.error(f"运动指令下发失败: {e}", exc_info=True)
            return self.handle_exception(e, device_id, "absolute_move")
```

---

### 2.4 反模式 AP-004：Driver包含业务逻辑

#### 错误示例

```python
# 错误示例：Driver层包含业务逻辑
# backend/core/hardware/stepper_device.py

class StepperDevice(BaseDevice[MotorState]):
    async def move_abs(self, position_mm: float, speed_mm_s: float):
        # 错误：Driver层包含限位校验业务逻辑
        if position_mm > self._limit_config.positive_limit:
            raise ValueError("超出正向限位")

        # 错误：Driver层包含报警检查业务逻辑
        if self._state.is_alarm:
            raise DeviceAlarmError("设备报警")

        # 硬件操作...
```

#### 正确示例

```python
# 正确示例：Driver层专注硬件通信
# backend/core/hardware/stepper_device.py

class StepperDevice(BaseDevice[DeviceStateType]):
    """
    步进电机驱动基类。

    Driver层职责：
    1. 硬件通信协议实现
    2. 寄存器读写操作
    3. 设备状态管理
    4. 通信异常处理

    安全约束：
    - 急停指令必须最高优先级执行
    - 通信失败必须触发本地兜底
    - 不包含业务逻辑（限位校验等）
    """

    async def move_abs(self, position_mm: float, speed_mm_s: float) -> bool:
        """
        执行绝对定位运动。

        注意：此方法仅负责硬件通信，不包含业务逻辑。
        业务层校验（限位、报警）由Service层负责。
        """
        try:
            # 正确：仅执行硬件操作
            position_steps = self._convert_to_steps(position_mm)
            velocity_steps = self._convert_to_steps(speed_mm_s)

            # 正确：写入驱动器寄存器
            success = await self._write_position_registers(
                position=position_steps,
                velocity=velocity_steps,
            )

            # 正确：更新本地状态
            if success:
                self._state.target_position_mm = position_mm
                self._state.is_moving = True

            return success

        except ModbusCommunicationError as e:
            # 正确：通信异常处理
            logger.error(f"Modbus通信失败: {e}", exc_info=True)
            self._set_error(f"通信失败: {e}")
            return False

    async def emergency_stop(self) -> bool:
        """
        执行紧急停止。

        安全约束：
        - 急停指令必须最高优先级执行
        - 跳过通信队列，立即发送
        - 失败时触发本地兜底
        """
        try:
            # 正确：急停优先级最高
            self._status = DeviceStatus.EMERGENCY_STOP

            # 正确：直接写入急停寄存器（跳过队列）
            success = await self._modbus_client.write_register(
                address=GLOBAL_EMERGENCY_STOP_REG_ADDR,
                value=1,
                priority=0,  # 最高优先级
            )

            logger.critical(f"[EMERGENCY_STOP] 急停执行: device_id={self.device_id}")
            return success

        except Exception as e:
            # 正确：急停失败触发本地兜底
            logger.critical(f"[EMERGENCY_STOP] 急停失败，触发本地兜底: {e}")
            return self._local_emergency_fallback(reason=str(e))
```

---

### 2.5 反模式 AP-008：绕过安全机制

#### 错误示例

```python
# 错误示例：绕过限位校验
# backend/services/device_services/motor_service.py

async def absolute_move(self, device_id: str, position_mm: float):
    driver = self.get_driver(device_id)

    # 错误：绕过限位校验直接运动
    return await driver.move_abs(position_mm, 500)
```

#### 正确示例

```python
# 正确示例：强制执行安全校验
# backend/services/device_services/motor_service.py

async def absolute_move(
    self,
    device_id: str,
    position_mm: float,
    speed_mm_s: float,
    *,
    ignore_limits: bool = False,  # 仅急停复位后可用
) -> ServiceResult:
    """
    执行绝对定位运动。

    安全约束：
    - 运动指令下发前必须执行目标位置预校验
    - 超出限位直接拦截，禁止下发
    - ignore_limits仅限急停复位后使用
    """
    driver = self.get_driver(device_id)

    # 正确：强制执行限位校验（除非明确忽略）
    if not ignore_limits:
        passed, message, _ = self._limit_check_service.pre_check_motion(
            device_id=device_id,
            target_position=position_mm,
            current_position=self._get_current_position(device_id),
        )
        if not passed:
            # 正确：超限位直接拦截
            return ServiceResult(
                success=False,
                message=message,
                error_code=1003,
            )

    # 正确：检查设备报警状态
    if driver.is_alarm:
        return ServiceResult(
            success=False,
            message="驱动器处于报警状态，禁止运动",
            error_code=1004,
        )

    # 安全校验通过后下发指令
    return await driver.move_abs(position_mm, speed_mm_s)
```

---

## 3. 架构违规检测

### 3.1 静态代码检查规则

```yaml
# .arch-lint.yml
rules:
  - id: no-frontend-driver-import
    pattern: "from.*drivers.*import"
    paths: ["frontend/src/**"]
    severity: error
    message: "前端禁止直接导入驱动模块"

  - id: no-api-business-logic
    pattern: "if.*position.*>|if.*alarm"
    paths: ["backend/api/**"]
    severity: warning
    message: "API层不应包含业务逻辑"

  - id: no-service-modbus-direct
    pattern: "ModbusSerialClient|write_register"
    paths: ["backend/services/**"]
    severity: error
    message: "Service层禁止直接操作Modbus"

  - id: no-hardcoded-instantiation
    pattern: "=.*Driver\\(\\)|=.*Service\\(\\)"
    paths: ["backend/api/**"]
    severity: warning
    message: "应使用依赖注入而非直接实例化"
```

### 3.2 代码审查检查清单

```markdown
## 架构违规检查清单

### 分层架构检查
□ 前端代码未直接导入驱动模块
□ API路由未包含复杂业务逻辑
□ Service层未直接操作Modbus寄存器
□ Driver层未包含限位校验等业务逻辑
□ 所有层遵循单向依赖原则

### 依赖注入检查
□ 驱动实例通过依赖注入获取
□ Service实例通过全局函数获取
□ 未在代码中直接实例化依赖对象

### 安全机制检查
□ 运动指令包含软件限位校验
□ 急停指令设置最高优先级
□ 高危操作包含二次确认
□ 所有异常包含完整日志
```

---

## 关联上下文

→ 返回：[架构概述](./README.md)
→ 关联：[六层架构设计](./six-layer-architecture.md) - 各层职责定义
→ 关联：[安全约束与职责边界](./security-constraints.md) - 安全机制设计
→ 关联：[依赖注入规范](./dependency-injection.md) - 依赖注入实现

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 初始版本 |

---

**文档结束**

*本文档遵循CAUC-SEP项目文档规范，所有代码示例均来自项目实际实现。*
