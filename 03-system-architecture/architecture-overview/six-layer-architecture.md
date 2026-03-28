<!--
文件名: six-layer-architecture.md
路径: docs/technical-docs/03-system-architecture/architecture-overview/six-layer-architecture.md
功能: CAUC-SEP六层架构设计详解
作者: Agent
创建日期: 2026-03-28
依赖: README.md
-->

# 六层架构设计

## 📌 元数据
- **文档版本**：v1.0.0
- **最后更新**：2026-03-28
- **检索标签**：#六层架构 #分层设计 #前端UI层 #API路由层 #Service层 #Driver层 #Model层 #硬件层
- **关联模块**：[整体架构](./README.md)、[后端架构](../backend-arch/README.md)、[前端架构](../frontend-arch/README.md)
- **适用范围**：Trae Agent 提示词、RAG检索、项目开发

---

## 目录

1. [架构全景图](#1-架构全景图)
2. [各层职责定义](#2-各层职责定义)
3. [扩展性设计](#3-扩展性设计)
4. [架构检查清单](#4-架构检查清单)

---

## 1. 架构全景图

```mermaid
graph TB
    subgraph L1["前端UI层 (Frontend UI Layer)"]
        direction LR
        UI1[Vue组件]
        UI2[Pinia状态管理]
        UI3[Composables]
        UI4[API Service客户端]
    end

    subgraph L2["API路由层 (API Router Layer)"]
        direction LR
        API1[FastAPI Router]
        API2[Pydantic Schema]
        API3[请求验证中间件]
        API4[响应包装器]
    end

    subgraph L3["Service业务层 (Service Layer)"]
        direction LR
        SVC1[MotorControlService]
        SVC2[ElectromagnetService]
        SVC3[TemperatureService]
        SVC4[DataAcquisitionService]
        SVC5[ExperimentService]
    end

    subgraph L4["Driver驱动层 (Driver Layer)"]
        direction LR
        DRV1[BaseDevice抽象基类]
        DRV2[DM2C驱动器]
        DRV3[电磁铁驱动]
        DRV4[温控驱动]
        DRV5[皮安表驱动]
    end

    subgraph L5["Model数据层 (Model Layer)"]
        direction LR
        MOD1[(SQLite元数据)]
        MOD2[(HDF5时序数据)]
        MOD3[设备注册表]
        MOD4[配置管理]
    end

    subgraph L6["硬件设备层 (Hardware Layer)"]
        direction LR
        HW1[DM2C驱动器]
        HW2[电磁铁电源]
        HW3[温控系统]
        HW4[压电陶瓷]
        HW5[皮安表]
    end

    L1 -->|"HTTP/WebSocket"| L2
    L2 -->|"Service调用"| L3
    L3 -->|"Driver接口"| L4
    L4 -->|"数据持久化"| L5
    L4 -->|"Modbus RTU"| L6

    style L1 fill:#e1f5fe
    style L2 fill:#e8f5e9
    style L3 fill:#fff3e0
    style L4 fill:#fce4ec
    style L5 fill:#f3e5f5
    style L6 fill:#efebe9
```

---

## 2. 各层职责定义

### 2.2.1 前端UI层 (Frontend UI Layer)

**职责边界**：
- 用户界面渲染与交互
- 用户输入校验与格式化
- 状态管理与响应式更新
- API请求发起与响应处理
- 实时数据展示与图表渲染

**禁止行为**：
- 直接操作硬件设备
- 包含业务逻辑判断
- 绕过API层直接访问Service层
- 存储敏感配置信息

**目录结构**：
```
frontend/src/
├── views/           # 页面组件
├── components/      # 通用组件
├── composables/     # 组合式函数
├── stores/          # Pinia状态管理
├── api/services/    # API服务类
├── types/           # TypeScript类型定义
└── utils/           # 工具函数
```

---

### 2.2.2 API路由层 (API Router Layer)

**职责边界**：
- HTTP请求路由分发
- 请求参数校验（Pydantic Schema）
- 响应数据格式化与包装
- 认证授权检查
- 操作日志记录入口

**禁止行为**：
- 包含复杂业务逻辑
- 直接操作硬件驱动
- 直接访问数据库
- 绕过Service层调用Driver层

**目录结构**：
```
backend/api/
├── v1/              # 版本化API
│   ├── motor.py
│   ├── electromagnet.py
│   └── temperature.py
├── schemas.py       # Pydantic模型
├── response_wrapper.py
└── exception_handlers.py
```

---

### 2.2.3 Service业务层 (Service Layer)

**职责边界**：
- 业务规则实现与校验
- 软件限位双重校验
- 多设备协调控制
- 事务管理与数据一致性
- 异常处理与兜底逻辑

**禁止行为**：
- 直接操作Modbus寄存器
- 直接执行硬件指令
- 绕过Driver层访问硬件
- 包含HTTP相关逻辑

**目录结构**：
```
backend/services/
├── device_services/
│   ├── base_service.py
│   ├── motor_service.py
│   ├── electromagnet_service.py
│   └── temperature_service.py
├── data_acquisition_service.py
├── experiment_lifecycle_service.py
└── emergency_stop_service.py
```

---

### 2.2.4 Driver驱动层 (Driver Layer)

**职责边界**：
- 硬件通信协议实现
- 寄存器读写操作
- 设备状态管理
- 急停指令执行
- 通信异常处理与重试

**禁止行为**：
- 包含业务逻辑判断
- 直接访问数据库
- 处理HTTP请求/响应
- 绕过安全机制

**目录结构**：
```
backend/core/hardware/
├── base_device.py       # 抽象基类
├── stepper_device.py    # 步进电机驱动
├── modbus_device.py     # Modbus设备基类
├── software_limit.py    # 软件限位
└── device_types.py      # 设备类型定义

backend/drivers/
├── dm2c_process.py      # DM2C驱动进程
├── electromagnet_process.py
└── temperature_process.py
```

---

### 2.2.5 Model数据层 (Model Layer)

**职责边界**：
- 数据持久化存储
- 数据查询与索引优化
- 数据迁移管理
- 缓存策略实现

**禁止行为**：
- 包含业务逻辑
- 直接操作硬件
- 处理HTTP请求

**目录结构**：
```
backend/core/storage/
├── database.py          # SQLite数据库
├── hdf5_resumable_storage.py
├── timeseries_storage.py
└── data_pipeline.py

backend/models/
├── device.py
├── experiment.py
└── operation_history.py
```

---

### 2.2.6 硬件设备层 (Hardware Layer)

**职责边界**：
- 物理设备执行
- 硬件状态反馈
- 硬件安全保护

**禁止行为**：
- 软件层面无任何禁止（纯硬件层）

**设备清单**：

| 设备 | 通信协议 | 控制方式 |
|------|----------|----------|
| DM2C驱动器 | Modbus RTU | 串口通信 |
| 电磁铁电源 | Modbus RTU | 串口通信 |
| 温控系统 | Modbus RTU | 串口通信 |
| 压电陶瓷 | 模拟电压 | DA转换 |
| 皮安表 | RS232 | 串口通信 |

---

## 3. 扩展性设计

### 3.1 设备驱动扩展

新增设备驱动只需：

1. 继承 `BaseDevice` 抽象基类
2. 实现所有抽象方法
3. 在设备注册表中注册
4. 创建对应的Service和API

```python
# 新设备驱动示例
from core.hardware.base_device import BaseDevice, DeviceStatus

class NewDeviceDriver(BaseDevice[NewDeviceState]):
    """新设备驱动实现。"""

    async def connect(self) -> bool:
        """建立连接。"""
        self._status = DeviceStatus.CONNECTING
        # 实现连接逻辑
        self._status = DeviceStatus.READY
        return True

    async def disconnect(self) -> bool:
        """断开连接。"""
        self._status = DeviceStatus.DISCONNECTED
        return True

    async def get_status(self) -> dict[str, Any]:
        """获取状态。"""
        return {"status": self._status.value}

    async def emergency_stop(self) -> bool:
        """执行急停。"""
        self._status = DeviceStatus.EMERGENCY_STOP
        return True

    async def reset_alarm(self) -> bool:
        """复位报警。"""
        return True
```

### 3.2 功能模块扩展

```
新增功能模块目录结构：

backend/
├── api/v1/
│   └── new_feature.py      # API路由
├── services/
│   └── new_feature_service.py  # 业务逻辑
├── schemas/
│   └── new_feature.py      # 数据模型
└── tests/
    └── test_new_feature.py # 测试用例
```

---

## 4. 架构检查清单

### 代码提交前架构检查

```markdown
## 架构合规性检查清单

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

### 响应格式检查
□ API响应使用统一格式
□ 错误响应包含错误码和描述
□ 响应包含时间戳
```

---

## 关联上下文

→ 返回：[架构概述](./README.md)
→ 关联：[分层通信规范](./layer-communication.md) - 通信协议与数据流
→ 关联：[依赖注入规范](./dependency-injection.md) - 依赖注入实现
→ 关联：[安全约束与职责边界](./security-constraints.md) - 安全机制设计

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | CAUC-SEP技术团队 | 初始版本 |

---

**文档结束**

*本文档遵循CAUC-SEP项目文档规范，所有代码示例均来自项目实际实现。*
