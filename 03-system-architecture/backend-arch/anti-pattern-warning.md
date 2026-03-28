<!--
文件名: anti-pattern-warning.md
路径: docs/technical-docs/03-system-architecture/backend-arch/anti-pattern-warning.md
功能: 分层反模式警示文档
作者: CAUC-SEP技术团队
创建日期: 2026-03-28
-->

# 分层反模式警示

## 📌 元数据
- **文档版本**：v2.1.0
- **最后更新**：2026-03-28
- **检索标签**：#反模式 #分层违规 #紧耦合 #职责混乱 #代码审查
- **关联模块**：[后端架构](./README.md)、[整体架构](../architecture-overview/README.md)、[开发指南](../../12-developer-guide/README.md)
- **适用范围**：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

- [1. API层反模式](#1-api层反模式)
- [2. Service层反模式](#2-service层反模式)
- [3. Driver层反模式](#3-driver层反模式)
- [4. Model层反模式](#4-model层反模式)
- [5. 反模式汇总表](#5-反模式汇总表)

---

## 1. API层反模式

### 反模式1：API层包含业务逻辑

```python
# 错误示例：API层包含限位校验业务逻辑
@router.post("/move")
async def move_motor(request: MoveRequest):
    # 错误：限位校验属于业务逻辑，不应在API层实现
    if request.target_position < 0 or request.target_position > 50000:
        return error_response(code="INVALID_POSITION", message="位置超出限位范围")

    # 错误：直接调用Driver层，绕过Service层
    driver = get_motor_driver()
    success = await driver.move_absolute(request.target_position, request.speed)

    return success_response(data={"success": success})
```

```python
# 正确示例：API层仅负责参数校验和调用Service
@router.post("/move")
async def move_motor(
    request: MoveRequest,
    service: Annotated[MotorAdvancedService, Depends(get_motor_service)],
):
    # 参数校验由Pydantic自动完成
    # 业务逻辑委托给Service层
    result = await service.execute_absolute_move(request)
    return success_response(data=result)
```

### 反模式2：API层直接操作数据库

```python
# 错误示例：API层直接操作数据库
@router.post("/experiment")
async def create_experiment(request: ExperimentCreate):
    # 错误：API层不应直接操作数据库
    session = Session()
    exp = Experiment(name=request.name)
    session.add(exp)
    session.commit()
    return success_response(data={"id": exp.id})
```

```python
# 正确示例：通过Service层操作数据库
@router.post("/experiment")
async def create_experiment(
    request: ExperimentCreate,
    service: Annotated[ExperimentService, Depends(get_experiment_service)],
):
    exp_id = await service.create_experiment(request)
    return success_response(data={"id": exp_id})
```

---

## 2. Service层反模式

### 反模式1：Service层包含硬件协议细节

```python
# 错误示例：Service层包含Modbus寄存器地址
class MotorService:
    async def move_absolute(self, position: int, speed: int) -> bool:
        # 错误：寄存器地址属于驱动层细节，不应在Service层出现
        REG_POSITION_HIGH = 0x0001
        REG_POSITION_LOW = 0x0002
        REG_SPEED = 0x0003

        position_high = (position >> 16) & 0xFFFF
        position_low = position & 0xFFFF

        self._client.write_register(REG_POSITION_HIGH, position_high)
        self._client.write_register(REG_POSITION_LOW, position_low)
        self._client.write_register(REG_SPEED, speed)
```

```python
# 正确示例：Service层调用Driver层抽象接口
class MotorAdvancedService:
    async def execute_absolute_move(self, request: MoveRequest) -> dict:
        # 正确：调用Driver层抽象接口，不涉及协议细节
        success = await self._driver.move_absolute(
            position=request.target_position,
            speed=request.speed,
        )
        return {"success": success}
```

### 反模式2：Service层静默捕获异常

```python
# 错误示例：静默捕获异常，无日志、无处理
class MotorService:
    async def move_absolute(self, position: int) -> bool:
        try:
            return await self._driver.move_absolute(position, 500)
        except Exception:
            # 错误：静默捕获异常，无日志、无兜底处理
            return False
```

```python
# 正确示例：完整异常处理和日志记录
class MotorAdvancedService:
    async def execute_absolute_move(self, request: MoveRequest) -> dict:
        try:
            success = await self._driver.move_absolute(
                position=request.target_position,
                speed=request.speed,
            )
            self._logger.info(f"运动指令执行成功: position={request.target_position}")
            return {"success": success}
        except ModbusException as e:
            # 正确：记录完整日志，执行安全兜底
            self._logger.error(f"Modbus通信异常: {e}", exc_info=True)
            await self._lock_device_status()
            raise RuntimeError(f"运动指令下发失败: {e}") from e
```

---

## 3. Driver层反模式

### 反模式1：Driver层包含业务逻辑

```python
# 错误示例：Driver层包含限位校验业务逻辑
class DM2CDriver:
    async def move_absolute(self, position: int, speed: int) -> bool:
        # 错误：限位校验属于业务逻辑，不应在Driver层实现
        if position < 0 or position > 50000:
            self._logger.warning("位置超出限位范围")
            return False

        # 写入寄存器...
```

```python
# 正确示例：Driver层仅负责硬件通信
class DM2CDriver:
    async def move_absolute(self, position: int, speed: int) -> bool:
        # 正确：直接写入寄存器，不进行业务判断
        # 业务逻辑由Service层负责
        try:
            position_high = (position >> 16) & 0xFFFF
            position_low = position & 0xFFFF

            self._client.write_register(REG_POSITION_HIGH, position_high)
            self._client.write_register(REG_POSITION_LOW, position_low)
            self._client.write_register(REG_SPEED, speed)
            self._client.write_register(REG_CONTROL_COMMAND, CMD_ABSOLUTE_MOVE)

            return True
        except ModbusException as e:
            self._logger.error(f"运动指令下发失败: {e}")
            return False
```

### 反模式2：Driver层调用Service层

```python
# 错误示例：Driver层调用Service层（反向依赖）
class DM2CDriver:
    def __init__(self, limit_service: LimitProtectionService):
        # 错误：Driver层不应依赖Service层
        self._limit_service = limit_service

    async def move_absolute(self, position: int) -> bool:
        # 错误：调用Service层方法
        if not self._limit_service.check_position(position):
            return False
```

```python
# 正确示例：Driver层独立，不依赖Service层
class DM2CDriver:
    def __init__(self, port: str, slave_id: int):
        # 正确：Driver层仅依赖通信参数，不依赖Service层
        self._port = port
        self._slave_id = slave_id
```

---

## 4. Model层反模式

### 反模式1：Model层包含业务逻辑

```python
# 错误示例：Model层包含业务逻辑
class Experiment(Base):
    def calculate_duration(self) -> float:
        # 错误：业务计算不应在Model层实现
        return (self.end_time - self.start_time).total_seconds()

    def validate_status_transition(self, new_status: str) -> bool:
        # 错误：状态转换逻辑属于Service层
        valid_transitions = {"created": ["running"], "running": ["completed", "failed"]}
        return new_status in valid_transitions.get(self.status, [])
```

```python
# 正确示例：Model层仅定义数据结构
class Experiment(Base):
    __tablename__ = "experiments"

    id = Column(Integer, primary_key=True)
    name = Column(String(255), nullable=False)
    status = Column(String(50), default="created")
    start_time = Column(DateTime, nullable=True)
    end_time = Column(DateTime, nullable=True)

    # 正确：仅定义数据关系，不包含业务逻辑
```

---

## 5. 反模式汇总表

| 反模式类型 | 错误描述 | 正确做法 |
|------------|----------|----------|
| API层包含业务逻辑 | 在API层实现限位校验、状态判断 | 委托给Service层处理 |
| API层直接调用Driver | 绕过Service层直接操作硬件 | 通过Service层调用 |
| API层直接操作数据库 | 在API层进行CRUD操作 | 通过Service/Model层操作 |
| Service层包含协议细节 | 在Service层定义寄存器地址 | 协议细节封装在Driver层 |
| Service层静默捕获异常 | 捕获异常后无日志无处理 | 记录日志并执行兜底逻辑 |
| Driver层包含业务逻辑 | 在Driver层实现限位校验 | 业务逻辑上移到Service层 |
| Driver层调用Service | Driver层依赖Service层 | 保持单向依赖 |
| Model层包含业务逻辑 | 在Model层实现计算、校验 | 业务逻辑上移到Service层 |

---

## 相关文档

- [API路由层](./api-layer.md) - API层正确实践
- [Service业务层](./service-layer.md) - Service层正确实践
- [Driver驱动层](./driver-layer.md) - Driver层正确实践
- [Model数据层](./model-layer.md) - Model层正确实践

---

## 关联上下文

→ 上级文档：[后端架构索引](./README.md)
→ 关联：[整体架构设计](../overall-architecture.md) - 分层架构设计原则

---

**文档修订历史**

| 版本 | 日期 | 作者 | 修订内容 |
|------|------|------|----------|
| v2.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 从backend-architecture.md拆分 |
| v2.1.0 | 2026-03-28 | CAUC-SEP技术团队 | 独立文档，补充关联上下文 |
