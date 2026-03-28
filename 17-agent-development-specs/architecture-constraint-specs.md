<!--
@file architecture-constraint-specs.md
@path docs/technical-docs/17-agent-development-specs/architecture-constraint-specs.md
@description CAUC-SEP项目分层架构约束规范，定义各层职责边界、禁止跨层调用规范、依赖注入规范
@author Agent
@date 2026-03-27
@version 1.0.0
@related_docs code-template-library.md, quality-gate-specs.md
-->

# 架构约束规范

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#架构约束 #分层架构 #跨层调用 #依赖注入 #架构反模式
- 关联模块：代码模板库、质量门禁规范、API接口规范、数据库设计规范
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 概述

本文档定义CAUC-SEP项目的分层架构约束规范，确保Agent生成的代码符合项目架构设计，避免跨层耦合、循环依赖等架构反模式。所有Agent必须严格遵循本规范。

### 版本信息

- **版本**：1.0.0
- **更新日期**：2026-03-27
- **适用范围**：CAUC-SEP项目全栈代码（Python后端 + Vue/TypeScript前端）

### 目录

- [概述](#概述)
- [分层架构职责边界](#分层架构职责边界)
- [禁止跨层调用规范](#禁止跨层调用规范)
- [依赖注入规范](#依赖注入规范)
- [架构反模式示例](#架构反模式示例)

---

## 分层架构职责边界

### 后端分层架构（Python/FastAPI）

```
┌─────────────────────────────────────────────────────────────┐
│                        API Layer                             │
│  职责：请求参数校验、响应封装、路由定义、权限验证            │
│  文件：backend/api/v1/*.py                                   │
├─────────────────────────────────────────────────────────────┤
│                      Service Layer                           │
│  职责：业务逻辑处理、数据组装、事务管理、异常转换            │
│  文件：backend/services/*.py                                 │
├─────────────────────────────────────────────────────────────┤
│                      Driver Layer                            │
│  职责：硬件通信、协议解析、设备状态管理、安全兜底            │
│  文件：backend/drivers/*.py                                  │
├─────────────────────────────────────────────────────────────┤
│                       Model Layer                            │
│  职责：数据模型定义、数据库操作、数据持久化                  │
│  文件：backend/models/*.py, backend/schemas/*.py             │
└─────────────────────────────────────────────────────────────┘
```

#### API层职责边界

| 职责 | 允许 | 禁止 |
|-----|------|------|
| 请求参数校验 | ✅ 使用 **Pydantic模型** 校验 | ❌ 直接操作数据库 |
| 响应封装 | ✅ 使用 **统一响应结构** | ❌ 包含业务逻辑 |
| 路由定义 | ✅ 定义HTTP方法、路径 | ❌ 调用 **Driver层** |
| 权限验证 | ✅ 依赖注入验证用户 | ❌ 处理设备通信 |

#### Service层职责边界

| 职责 | 允许 | 禁止 |
|-----|------|------|
| 业务逻辑处理 | ✅ 实现核心业务逻辑 | ❌ 直接操作硬件寄存器 |
| 数据组装 | ✅ 调用多个Driver组装数据 | ❌ 定义HTTP路由 |
| 事务管理 | ✅ 管理数据库事务 | ❌ 直接执行SQL语句 |
| 异常转换 | ✅ 将底层异常转为业务异常 | ❌ 静默捕获异常无日志 |

#### Driver层职责边界

| 职责 | 允许 | 禁止 |
|-----|------|------|
| 硬件通信 | ✅ **Modbus串口通信**、指令下发 | ❌ 包含业务逻辑判断 |
| 协议解析 | ✅ 寄存器地址解析、数据转换 | ❌ 调用 **Service层** |
| 设备状态管理 | ✅ 维护设备连接状态缓存 | ❌ 直接操作数据库 |
| 安全兜底 | ✅ 通信异常时触发安全停机 | ❌ 绕过安全校验 |

#### Model层职责边界

| 职责 | 允许 | 禁止 |
|-----|------|------|
| 数据模型定义 | ✅ **SQLAlchemy模型**、**Pydantic Schema** | ❌ 包含业务逻辑 |
| 数据库操作 | ✅ CRUD操作、事务管理 | ❌ 调用 **Service层** |
| 数据持久化 | ✅ HDF5文件存储、SQLite操作 | ❌ 直接暴露给 **API层** |

### 前端分层架构（Vue3/TypeScript）

```
┌─────────────────────────────────────────────────────────────┐
│                        View Layer                            │
│  职责：页面布局、组件组合、用户交互                          │
│  文件：frontend/src/views/*.vue                              │
├─────────────────────────────────────────────────────────────┤
│                     Component Layer                          │
│  职责：UI组件封装、状态管理、事件处理                        │
│  文件：frontend/src/components/**/*.vue                      │
├─────────────────────────────────────────────────────────────┤
│                      Service Layer                           │
│  职责：API请求封装、数据转换、异常处理                       │
│  文件：frontend/src/api/*.ts                                 │
├─────────────────────────────────────────────────────────────┤
│                       Store Layer                            │
│  职责：全局状态管理、数据缓存、状态持久化                    │
│  文件：frontend/src/stores/*.ts                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 禁止跨层调用规范

### 后端禁止跨层调用规则

#### 规则1：API层禁止直接调用Driver层

```python
# ❌ 错误示例：API层直接调用Driver
@router.post("/motor/move")
async def move_motor(request: MotorMoveRequest):
    # 禁止：API层直接操作硬件驱动
    driver = MotorDriver()
    return driver.write_position(request.target_position)

# ✅ 正确示例：API层调用Service层
@router.post("/motor/move")
async def move_motor(
    request: MotorMoveRequest,
    service: MotorControlService = Depends(get_motor_service)
):
    return service.absolute_move(request)
```

#### 规则2：Driver层禁止调用Service层

```python
# ❌ 错误示例：Driver层调用Service层
class MotorDriver(BaseDevice):
    def write_position(self, position: int):
        # 禁止：Driver层调用Service层记录日志
        log_service = OperationLogService()
        log_service.record_operation("motor_move", position)
        return self._modbus_client.write_register(...)

# ✅ 正确示例：Driver层仅返回执行结果，由Service层记录日志
class MotorDriver(BaseDevice):
    def write_position(self, position: int) -> bool:
        """仅负责硬件通信，不包含业务逻辑"""
        return self._modbus_client.write_register(...)
```

#### 规则3：Model层禁止调用Service层

```python
# ❌ 错误示例：Model层调用Service层
class ExperimentModel(Base):
    def save_experiment(self, data: dict):
        # 禁止：Model层调用Service层验证数据
        validation_service = DataValidationService()
        if not validation_service.validate(data):
            raise ValueError("数据验证失败")
        self.session.add(Experiment(**data))

# ✅ 正确示例：Model层仅负责数据持久化
class ExperimentModel(Base):
    def save_experiment(self, data: dict):
        """仅负责数据持久化，验证逻辑在Service层"""
        self.session.add(Experiment(**data))
        self.session.commit()
```

### 前端禁止跨层调用规则

#### 规则1：View层禁止直接调用API

```typescript
// ❌ 错误示例：View层直接调用axios
async function handleMove() {
  const response = await axios.post('/api/v1/motor/move', { position: 1000 });
}

// ✅ 正确示例：View层调用Service层
import { MotorApiService } from '@/api/motor-api';

const motorApi = new MotorApiService();
async function handleMove() {
  await motorApi.absoluteMove({ targetPosition: 1000, speed: 500 });
}
```

#### 规则2：Component层禁止直接操作Store

```typescript
// ❌ 错误示例：Component直接修改Store状态
const deviceStore = useDeviceStore();
deviceStore.motorStatus.position = 1000; // 禁止直接修改

// ✅ 正确示例：通过Store的Action修改状态
const deviceStore = useDeviceStore();
deviceStore.updateMotorPosition(1000);
```

---

## 依赖注入规范

### 后端依赖注入（FastAPI Depends）

#### Service层依赖注入

```python
from fastapi import Depends
from backend.services.motor_control_service import MotorControlService
from backend.drivers.motor_driver import MotorDriver
from backend.models.experiment_model import ExperimentModel

def get_motor_driver() -> MotorDriver:
    """获取电机驱动实例（单例）"""
    return MotorDriver.get_instance()

def get_experiment_model() -> ExperimentModel:
    """获取实验数据模型实例"""
    return ExperimentModel()

def get_motor_service(
    driver: MotorDriver = Depends(get_motor_driver),
    model: ExperimentModel = Depends(get_experiment_model)
) -> MotorControlService:
    """获取电机控制服务实例（依赖注入）"""
    return MotorControlService(driver=driver, model=model)

# API层使用依赖注入
@router.post("/motor/move")
async def move_motor(
    request: MotorMoveRequest,
    service: MotorControlService = Depends(get_motor_service)
):
    return service.absolute_move(request)
```

#### Driver层依赖注入

```python
from backend.drivers.modbus_comm_manager import ModbusCommManager

class MotorDriver(BaseDevice):
    """电机驱动类，依赖Modbus通信管理器"""
    
    def __init__(self, modbus_manager: ModbusCommManager):
        """
        初始化电机驱动
        
        Args:
            modbus_manager: **Modbus通信管理器**实例（依赖注入）
        """
        self._modbus_manager = modbus_manager
        self._logger = logging.getLogger(__name__)
```

### 前端依赖注入（Vue3 provide/inject）

#### Service层注入

```typescript
// main.ts - 全局注入API服务
import { MotorApiService } from '@/api/motor-api';

const app = createApp(App);
app.provide('motorApi', new MotorApiService());

// Component层使用注入
import { inject } from 'vue';
import type { MotorApiService } from '@/api/motor-api';

const motorApi = inject<MotorApiService>('motorApi')!;
```

---

## 架构反模式示例

### 反模式1：循环依赖

```python
# ❌ 错误示例：Service层和Driver层循环依赖
# motor_service.py
from backend.drivers.motor_driver import MotorDriver

class MotorControlService:
    def __init__(self):
        self._driver = MotorDriver()  # Service依赖Driver

# motor_driver.py
from backend.services.motor_control_service import MotorControlService

class MotorDriver:
    def __init__(self):
        self._service = MotorControlService()  # Driver依赖Service → 循环依赖！
```

### 反模式2：上帝类（God Class）

```python
# ❌ 错误示例：一个类承担所有职责
class ExperimentManager:
    """包含API路由、业务逻辑、硬件通信、数据库操作所有功能"""
    
    def handle_http_request(self): ...  # API层职责
    def validate_business_logic(self): ...  # Service层职责
    def write_hardware_register(self): ...  # Driver层职责
    def save_to_database(self): ...  # Model层职责
```

### 反模式3：分层泄露

```python
# ❌ 错误示例：API层返回Driver层的原始异常
@router.get("/motor/status")
async def get_motor_status():
    try:
        driver = MotorDriver()
        return driver.read_status()
    except ModbusCommunicationError as e:
        # 禁止：直接返回底层通信异常给前端
        raise HTTPException(status_code=500, detail=str(e))

# ✅ 正确示例：转换为业务异常
@router.get("/motor/status")
async def get_motor_status(service: MotorControlService = Depends(...)):
    try:
        return service.get_motor_status()
    except DeviceCommunicationError as e:
        # 正确：返回业务异常，隐藏底层实现细节
        raise HTTPException(status_code=503, detail="设备通信异常，请检查连接")
```

---

## 相关文档链接

- [代码模板库.md](./code-template-library.md) - 各层代码模板示例
- [质量门禁规范.md](./quality-gate-specs.md) - 架构约束检查规则
- [API接口规范](../05-API接口规范/) - API层详细规范
- [数据库设计规范](../07-数据库设计/) - Model层详细规范

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|-----|------|-----|---------|
| 1.0.0 | 2026-03-27 | Agent | 初始版本，定义分层架构约束规范 |

## 关联上下文

→ 关联：[代码模板库-API层代码模板](./code-template-library.md#api层代码模板)
→ 关联：[代码模板库-Service层代码模板](./code-template-library.md#service层代码模板)
→ 关联：[代码模板库-Driver层代码模板](./code-template-library.md#driver层代码模板)
→ 关联：[质量门禁规范-代码检查规范](./quality-gate-specs.md#代码检查规范)
