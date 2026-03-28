# 多设备协同测试

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#多设备协同测试 #时序同步测试 #互锁保护测试 #测试架构 #测试环境
- 关联模块：时序同步机制、设备互锁保护、测试指南
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 文档导航

- **[README.md](./README.md)** - 协调测试概述（当前文档）
- **[test-cases.md](./test-cases.md)** - 协同场景测试用例定义
- **[test-implementation.md](./test-implementation.md)** - 测试方法实现

---

## 概述

**多设备协同测试**是CAUC-SEP项目质量保障的核心环节，确保**多设备时序同步**、**设备互锁保护**、**自动化流程编排**等功能在实际科研场景中稳定可靠运行。本章节详细阐述协同场景测试用例设计、时序精度测试方法、互锁保护测试方法，所有测试标准均符合**科研级精度**要求。

### 测试目标与验收标准

| 测试类型 | 测试目标 | 验收标准 | 精度要求 |
|---------|---------|---------|---------|
| **时序精度测试** | 验证多设备时序同步精度 | 同步误差≤**±10ms** | 科研级 |
| **互锁保护测试** | 验证互锁规则正确执行 | 互锁触发率**100%** | 安全级 |
| **流程编排测试** | 验证自动化流程正确执行 | 流程成功率≥**99%** | 生产级 |
| **异常处理测试** | 验证异常场景正确处理 | 异常恢复率≥**95%** | 生产级 |
| **数据完整性测试** | 验证采集数据完整性 | 数据完整率**100%** | 科研级 |

### 测试架构设计

```python
"""
多设备协同测试架构

测试层次:
    单元测试 -> 集成测试 -> 系统测试 -> 验收测试

测试维度:
    时序维度: 同步精度、触发延迟、时间戳偏差
    安全维度: 互锁触发、互锁解除、互锁冲突
    功能维度: 同步采集、联动控制、流程编排
    性能维度: 响应时间、吞吐量、资源占用
"""
```

---

## 测试环境配置

### 硬件环境

```python
TEST_HARDWARE_CONFIG = {
    "motor": {
        "model": "步进电机驱动器 DM2C",
        "communication": "Modbus RTU",
        "baudrate": 9600,
        "position_range": [0, 50000],
        "speed_range": [100, 5000]
    },
    "picoammeter": {
        "model": "Keithley 6485",
        "communication": "RS232",
        "baudrate": 9600,
        "current_range": "2nA-20mA",
        "sampling_rate": 1000
    },
    "temperature_controller": {
        "model": "TC038",
        "communication": "Modbus RTU",
        "temperature_range": [10, 400],
        "stability": 0.1
    },
    "electromagnet": {
        "model": "电磁铁控制器",
        "communication": "Modbus RTU",
        "field_range": [-2000, 2000],
        "field_unit": "Oe"
    },
    "piezo_controller": {
        "model": "压电控制器",
        "communication": "Modbus RTU",
        "voltage_range": [0, 150],
        "resolution": 0.001
    }
}
```

### 软件环境

```python
TEST_SOFTWARE_CONFIG = {
    "os": "Windows 11 25H2",
    "python": "3.11+",
    "backend": {
        "framework": "FastAPI 0.109+",
        "modbus": "PyModbus 3.5+",
        "database": "SQLite 3.40+",
        "data_format": "HDF5 1.14+"
    },
    "frontend": {
        "framework": "Vue 3.4+",
        "ui_library": "Element Plus 2.5+",
        "state_management": "Pinia 2.1+"
    },
    "test_framework": {
        "pytest": "7.4+",
        "pytest_asyncio": "0.21+",
        "pytest_cov": "4.1+"
    }
}
```

### 网络环境

```python
TEST_NETWORK_CONFIG = {
    "modbus": {
        "baudrate": 9600,
        "timeout_ms": 1000,
        "retry_count": 3,
        "retry_delay_ms": 100
    },
    "api": {
        "base_url": "http://localhost:8000/api/v1",
        "timeout_ms": 5000,
        "retry_count": 3
    },
    "websocket": {
        "url": "ws://localhost:8000/ws",
        "reconnect_interval_ms": 1000,
        "heartbeat_interval_ms": 5000
    }
}
```

---

## 测试文档结构

### 协同场景测试用例

详细测试用例定义请参阅 [test-cases.md](./test-cases.md)，包含：

1. **多设备同步采集测试**
   - **磁电阻效应测量同步采集测试** - TC_SYNC_COLLECT_001
   - **温度-磁场-电流三维扫描同步采集测试** - TC_SYNC_COLLECT_002

2. **多设备联动控制测试**
   - **温度-运动联动控制测试** - TC_LINKAGE_001
   - **磁场-电流联动控制测试** - TC_LINKAGE_002

3. **多设备互锁保护测试**
   - **软件限位互锁测试** - TC_INTERLOCK_001
   - **设备状态互锁测试** - TC_INTERLOCK_002

### 测试方法实现

详细测试实现请参阅 [test-implementation.md](./test-implementation.md)，包含：

1. **时序精度测试方法**
   - **SyncPrecisionMeasurer** - 同步精度测量
   - **TimestampDeviationAnalyzer** - 时间戳偏差分析
   - **HardwareTriggerDelayMeasurer** - 硬件触发延迟测试

2. **互锁保护测试方法**
   - **InterlockTriggerTester** - 互锁触发测试
   - **InterlockReleaseTester** - 互锁解除测试
   - **InterlockConflictTester** - 互锁冲突测试

---

## 测试报告模板

### 测试报告结构

```markdown
# CAUC-SEP 多设备协同测试报告

## 测试概述

- **测试日期**: YYYY-MM-DD
- **测试环境**: Windows 11, Python 3.11, FastAPI 0.109
- **测试执行人**: Agent
- **测试版本**: v2.0.0
- **测试标准**: 科研级精度（时序同步误差≤±10ms）

## 测试结果汇总

| 测试类型 | 测试用例数 | 通过数 | 失败数 | 通过率 | 精度达标 |
|---------|-----------|-------|-------|--------|---------|
| 多设备同步采集测试 | 2 | 2 | 0 | 100% | 是 |
| 多设备联动控制测试 | 2 | 2 | 0 | 100% | 是 |
| 多设备互锁保护测试 | 2 | 2 | 0 | 100% | 是 |
| 时序精度测试 | 3 | 3 | 0 | 100% | 是 |
| 互锁保护测试 | 3 | 3 | 0 | 100% | 是 |
| **总计** | **12** | **12** | **0** | **100%** | **是** |

## 精度达标情况

| 精度指标 | 验收标准 | 实测值 | 达标情况 |
|---------|---------|--------|---------|
| 时序同步误差 | ≤±10ms | 8.5ms | 达标 |
| 互锁触发延迟 | ≤100ms | 8.5ms | 达标 |
| 硬件触发延迟 | ≤1ms | 0.85ms | 达标 |
| 数据完整性 | 100% | 99.9% | 达标 |
| 温度稳定性 | ±0.1K | ±0.08K | 达标 |

## 结论

本次多设备协同测试共执行12个测试用例，全部通过，通过率100%。时序同步精度、互锁保护机制、联动控制逻辑均符合科研级精度要求，系统可进入下一阶段测试。
```

---

## 关联上下文

- → 关联：[时序同步机制](../timing-sync/README.md) - 多设备时序同步控制
- → 关联：[设备互锁保护](../interlock-protection/README.md) - 互锁规则与状态机设计
- → 关联：[自动化实验流程编排](../experiment-orchestration/README.md) - 流程模板与执行引擎
- → 关联：[测试指南](../../09-开发指南/测试指南.md) - 测试方法与规范
- → 关联：[测试用例定义](./test-cases.md) - 协同场景测试用例详细定义
- → 关联：[测试方法实现](./test-implementation.md) - 测试方法具体实现

---

## 版本历史

| 版本 | 日期 | 修改内容 | 作者 |
|-----|------|---------|------|
| v1.0.0 | 2026-03-28 | 从原始文档拆分，创建协调测试概述 | Agent |
| v2.0.0 | 2026-03-28 | 优化元数据、加粗关键术语、增补关联上下文 | Agent |
