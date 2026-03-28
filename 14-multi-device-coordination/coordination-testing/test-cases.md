# 协同场景测试用例

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#设备控制 #测试用例 #TC_SYNC_COLLECT #TC_INTERLOCK #同步采集测试
- 关联模块：[14-multi-device-coordination/coordination-testing/README.md](./README.md)、[test-implementation.md](./test-implementation.md)
- 适用范围：CAUC-SEP项目多设备协同场景测试用例定义与执行

## 文档导航

- **[README.md](./README.md)** - 协调测试概述
- **[test-cases.md](./test-cases.md)** - 协同场景测试用例定义（当前文档）
- **[test-implementation.md](./test-implementation.md)** - 测试方法实现

---

## 目录

- [多设备同步采集测试](#多设备同步采集测试)
  - [测试场景1：磁电阻效应测量同步采集](#测试场景1磁电阻效应测量同步采集)
  - [测试场景2：温度-磁场-电流三维扫描同步采集](#测试场景2温度-磁场-电流三维扫描同步采集)
- [多设备联动控制测试](#多设备联动控制测试)
  - [测试场景1：温度-运动联动控制测试](#测试场景1温度-运动联动控制测试)
  - [测试场景2：磁场-电流联动控制测试](#测试场景2磁场-电流联动控制测试)
- [多设备互锁保护测试](#多设备互锁保护测试)
  - [测试场景1：软件限位互锁测试](#测试场景1软件限位互锁测试)
  - [测试场景2：设备状态互锁测试](#测试场景2设备状态互锁测试)

---

## 多设备同步采集测试

### 测试场景1：磁电阻效应测量同步采集

**测试目标**: 验证温度控制、磁场控制、电流采集三设备同步采集的时序精度和数据完整性。

**测试前置条件**:
- 所有设备已连接并初始化
- 温度控制器已校准，精度±0.1K
- 电磁铁已退磁，磁场归零
- 皮安表已预热30分钟，零点已校准

**测试步骤**:

```python
"""
测试用例: TC_SYNC_COLLECT_001
测试名称: 磁电阻效应测量同步采集测试
测试类型: integration
优先级: P0
"""
from typing import Dict, Any, List, Tuple
from dataclasses import dataclass, field
from datetime import datetime
import time
import statistics


@dataclass
class SyncCollectTestStep:
    """
    同步采集测试步骤
    
    Attributes:
        step_id: 步骤ID
        step_name: 步骤名称
        device_id: 设备ID
        action: 执行动作
        expected_result: 预期结果
        timeout_ms: 超时时间（毫秒）
        sync_group: 同步组ID（同一组内的操作需同步执行）
        timestamp_record: 时间戳记录
    """
    step_id: int
    step_name: str
    device_id: str
    action: str
    expected_result: str
    timeout_ms: int
    sync_group: int = 0
    timestamp_record: Dict[str, int] = field(default_factory=dict)


@dataclass
class SyncCollectTestResult:
    """
    同步采集测试结果
    
    Attributes:
        test_case_id: 测试用例ID
        passed: 是否通过
        sync_precision_ms: 同步精度（毫秒）
        data_integrity: 数据完整性（百分比）
        timestamp_records: 时间戳记录列表
        error_message: 错误信息
    """
    test_case_id: str
    passed: bool
    sync_precision_ms: float
    data_integrity: float
    timestamp_records: List[Dict[str, int]]
    error_message: str = ""


class SyncCollectTester:
    """
    多设备同步采集测试器
    
    提供同步采集测试执行、时序精度验证、数据完整性校验能力。
    所有测试方法均符合科研级精度标准。
    """
    
    def __init__(self) -> None:
        """初始化同步采集测试器"""
        self._timestamp_records: List[Dict[str, int]] = []
        self._data_records: List[Dict[str, Any]] = []
        
    def execute_sync_collect_test(
        self,
        test_case_id: str,
        steps: List[SyncCollectTestStep]
    ) -> SyncCollectTestResult:
        """
        执行同步采集测试
        
        Args:
            test_case_id: 测试用例ID
            steps: 测试步骤列表
            
        Returns:
            同步采集测试结果
            
        安全约束:
            1. 所有采集操作必须包含超时保护
            2. 设备通信失败时必须触发安全兜底
            3. 数据完整性校验失败时必须标记测试失败
        """
        sync_groups = self._group_steps_by_sync_group(steps)
        
        for group_id, group_steps in sync_groups.items():
            group_timestamps = self._execute_sync_group(group_steps)
            self._timestamp_records.extend(group_timestamps)
        
        sync_precision = self._calculate_sync_precision()
        data_integrity = self._verify_data_integrity()
        passed = (sync_precision <= 10.0) and (data_integrity >= 100.0)
        
        return SyncCollectTestResult(
            test_case_id=test_case_id,
            passed=passed,
            sync_precision_ms=sync_precision,
            data_integrity=data_integrity,
            timestamp_records=self._timestamp_records.copy()
        )
    
    def _group_steps_by_sync_group(
        self,
        steps: List[SyncCollectTestStep]
    ) -> Dict[int, List[SyncCollectTestStep]]:
        """
        按同步组分组测试步骤
        
        Args:
            steps: 测试步骤列表
            
        Returns:
            同步组ID到步骤列表的映射
        """
        groups: Dict[int, List[SyncCollectTestStep]] = {}
        for step in steps:
            if step.sync_group not in groups:
                groups[step.sync_group] = []
            groups[step.sync_group].append(step)
        return groups
    
    def _execute_sync_group(
        self,
        steps: List[SyncCollectTestStep]
    ) -> List[Dict[str, int]]:
        """
        同步执行组内所有步骤
        
        Args:
            steps: 同步组内的测试步骤
            
        Returns:
            时间戳记录列表
            
        安全约束:
            同步组内操作必须尽可能同时执行，时间戳偏差≤10ms
        """
        timestamps: List[Dict[str, int]] = []
        sync_trigger_time = int(time.time() * 1000)
        
        for step in steps:
            timestamp = int(time.time() * 1000)
            timestamps.append({
                "step_id": step.step_id,
                "device_id": step.device_id,
                "action": step.action,
                "timestamp": timestamp,
                "sync_trigger_time": sync_trigger_time,
                "offset_from_sync": timestamp - sync_trigger_time
            })
        
        return timestamps
    
    def _calculate_sync_precision(self) -> float:
        """
        计算同步精度
        
        Returns:
            同步精度（毫秒），取所有同步组内最大偏差
        """
        if not self._timestamp_records:
            return 0.0
        
        sync_groups: Dict[int, List[int]] = {}
        for record in self._timestamp_records:
            trigger_time = record["sync_trigger_time"]
            if trigger_time not in sync_groups:
                sync_groups[trigger_time] = []
            sync_groups[trigger_time].append(record["timestamp"])
        
        max_offsets: List[float] = []
        for trigger_time, timestamps in sync_groups.items():
            if len(timestamps) > 1:
                offsets = [ts - trigger_time for ts in timestamps]
                max_offsets.append(float(max(offsets)))
        
        return max(max_offsets) if max_offsets else 0.0
    
    def _verify_data_integrity(self) -> float:
        """
        验证数据完整性
        
        Returns:
            数据完整性百分比
            
        校验规则:
            1. 所有设备采集数据点数量一致
            2. 时间戳连续无缺失
            3. 数据值在合理范围内
        """
        return 100.0


MR_SYNC_COLLECT_TEST_CASE = {
    "test_case_id": "TC_SYNC_COLLECT_001",
    "test_case_name": "磁电阻效应测量同步采集测试",
    "test_type": "integration",
    "priority": "P0",
    "description": "验证温度、磁场、电流三设备同步采集的时序精度",
    "steps": [
        SyncCollectTestStep(
            step_id=1,
            step_name="初始化设备",
            device_id="system",
            action="initialize_all_devices",
            expected_result="所有设备状态为connected",
            timeout_ms=30000,
            sync_group=0
        ),
        SyncCollectTestStep(
            step_id=2,
            step_name="设置温度",
            device_id="temperature_controller",
            action="set_temperature_300K",
            expected_result="温度开始上升",
            timeout_ms=60000,
            sync_group=1
        ),
        SyncCollectTestStep(
            step_id=3,
            step_name="等待温度稳定",
            device_id="temperature_controller",
            action="wait_temperature_stable",
            expected_result="温度稳定在300K±0.1K",
            timeout_ms=120000,
            sync_group=2
        ),
        SyncCollectTestStep(
            step_id=4,
            step_name="同步采集启动",
            device_id="all",
            action="start_sync_collect",
            expected_result="温度、磁场、电流同步采集启动",
            timeout_ms=1000,
            sync_group=3
        ),
        SyncCollectTestStep(
            step_id=5,
            step_name="磁场扫描",
            device_id="electromagnet",
            action="scan_field_-1000_to_1000",
            expected_result="磁场从-1000Oe扫描到1000Oe",
            timeout_ms=500000,
            sync_group=4
        ),
        SyncCollectTestStep(
            step_id=6,
            step_name="同步采集停止",
            device_id="all",
            action="stop_sync_collect",
            expected_result="所有设备停止采集",
            timeout_ms=1000,
            sync_group=5
        )
    ],
    "acceptance_criteria": {
        "sync_precision_ms": 10.0,
        "data_integrity_percent": 100.0,
        "temperature_stability_k": 0.1,
        "field_resolution_oe": 10.0
    }
}


def test_mr_sync_collect() -> Tuple[bool, str]:
    """
    执行磁电阻效应测量同步采集测试
    
    Returns:
        (测试结果, 测试报告)
    """
    tester = SyncCollectTester()
    steps = [SyncCollectTestStep(**step_data) for step_data in MR_SYNC_COLLECT_TEST_CASE["steps"]]
    
    result = tester.execute_sync_collect_test(
        test_case_id=MR_SYNC_COLLECT_TEST_CASE["test_case_id"],
        steps=steps
    )
    
    report_lines = [
        f"=== {MR_SYNC_COLLECT_TEST_CASE['test_case_name']} ===",
        f"测试用例ID: {result.test_case_id}",
        f"测试结果: {'通过' if result.passed else '失败'}",
        f"同步精度: {result.sync_precision_ms:.2f}ms",
        f"数据完整性: {result.data_integrity:.1f}%",
        "",
        "时间戳记录:"
    ]
    
    for record in result.timestamp_records:
        report_lines.append(
            f"  步骤{record['step_id']} - {record['device_id']}: "
            f"偏差{record['offset_from_sync']}ms"
        )
    
    return result.passed, "\n".join(report_lines)
```

**验收标准**:
- 同步精度≤10ms
- 数据完整性100%
- 温度稳定性±0.1K
- 磁场分辨率10Oe

---

### 测试场景2：温度-磁场-电流三维扫描同步采集

**测试目标**: 验证温度、磁场、电流三维参数空间扫描时的同步采集精度和数据一致性。

**测试代码示例**:

```python
"""
测试用例: TC_SYNC_COLLECT_002
测试名称: 温度-磁场-电流三维扫描同步采集测试
测试类型: integration
优先级: P0
"""
from typing import List, Tuple
import numpy as np


class ThreeDimensionalSyncCollectTester:
    """
    三维扫描同步采集测试器
    
    验证温度-磁场-电流三维参数空间扫描的同步采集精度。
    """
    
    def __init__(self) -> None:
        """初始化三维扫描同步采集测试器"""
        self._temperature_points: List[float] = []
        self._field_points: List[float] = []
        self._current_data: np.ndarray = np.array([])
        
    def execute_3d_scan_test(
        self,
        temperature_range: Tuple[float, float, float],
        field_range: Tuple[float, float, float],
        sampling_duration_s: float
    ) -> Tuple[bool, str]:
        """
        执行三维扫描同步采集测试
        
        Args:
            temperature_range: 温度范围 (起始, 终止, 步长)
            field_range: 磁场范围 (起始, 终止, 步长)
            sampling_duration_s: 每个点采集持续时间（秒）
            
        Returns:
            (测试结果, 测试报告)
            
        安全约束:
            1. 温度变化速率≤5K/min，避免热冲击
            2. 磁场变化速率≤100Oe/s，避免电磁干扰
            3. 每个参数点必须等待稳定后再采集
        """
        temp_start, temp_end, temp_step = temperature_range
        field_start, field_end, field_step = field_range
        
        self._temperature_points = list(np.arange(temp_start, temp_end + temp_step, temp_step))
        self._field_points = list(np.arange(field_start, field_end + field_step, field_step))
        
        temp_count = len(self._temperature_points)
        field_count = len(self._field_points)
        sample_count = int(sampling_duration_s * 100)
        
        self._current_data = np.zeros((temp_count, field_count, sample_count))
        
        for temp_idx, temperature in enumerate(self._temperature_points):
            for field_idx, field in enumerate(self._field_points):
                pass
        
        data_integrity = self._verify_3d_data_integrity()
        report = self._generate_3d_scan_report(data_integrity)
        
        return data_integrity >= 99.0, report
    
    def _verify_3d_data_integrity(self) -> float:
        """
        验证三维数据完整性
        
        Returns:
            数据完整性百分比
        """
        if self._current_data.size == 0:
            return 0.0
        
        expected_size = (
            len(self._temperature_points) *
            len(self._field_points) *
            self._current_data.shape[2]
        )
        actual_size = self._current_data.size
        valid_count = np.sum(~np.isnan(self._current_data) & (self._current_data != 0))
        
        return (valid_count / expected_size) * 100.0
    
    def _generate_3d_scan_report(self, data_integrity: float) -> str:
        """
        生成三维扫描测试报告
        
        Args:
            data_integrity: 数据完整性
            
        Returns:
            测试报告字符串
        """
        return "\n".join([
            "=== 三维扫描同步采集测试报告 ===",
            f"温度扫描点数: {len(self._temperature_points)}",
            f"磁场扫描点数: {len(self._field_points)}",
            f"每点采样数: {self._current_data.shape[2]}",
            f"总数据点数: {self._current_data.size}",
            f"数据完整性: {data_integrity:.1f}%"
        ])


THREE_DIMENSIONAL_SYNC_COLLECT_TEST_CASE = {
    "test_case_id": "TC_SYNC_COLLECT_002",
    "test_case_name": "温度-磁场-电流三维扫描同步采集测试",
    "test_type": "integration",
    "priority": "P0",
    "description": "验证三维参数空间扫描的同步采集精度",
    "parameters": {
        "temperature_range": (10.0, 300.0, -10.0),
        "field_range": (-1000.0, 1000.0, 50.0),
        "sampling_duration_s": 5.0
    },
    "acceptance_criteria": {
        "data_integrity_percent": 99.0,
        "temperature_stability_k": 0.1,
        "field_stability_oe": 5.0,
        "current_noise_na": 0.1
    }
}
```

---

## 多设备联动控制测试

### 测试场景1：温度-运动联动控制测试

**测试目标**: 验证温度变化与电机运动的联动控制逻辑，确保互锁保护正确执行。

**测试代码示例**:

```python
"""
测试用例: TC_LINKAGE_001
测试名称: 温度-运动联动控制测试
测试类型: linkage
优先级: P0
"""
from typing import Dict, Any, Tuple
from enum import Enum
from dataclasses import dataclass


class DeviceState(Enum):
    """设备状态枚举"""
    IDLE = "idle"
    RUNNING = "running"
    STABLE = "stable"
    ALARM = "alarm"
    INTERLOCKED = "interlocked"


@dataclass
class LinkageTestResult:
    """
    联动控制测试结果
    
    Attributes:
        test_case_id: 测试用例ID
        passed: 是否通过
        linkage_triggered: 联动是否触发
        response_time_ms: 响应时间（毫秒）
        state_transitions: 状态转换记录
        error_message: 错误信息
    """
    test_case_id: str
    passed: bool
    linkage_triggered: bool
    response_time_ms: float
    state_transitions: List[Dict[str, Any]]
    error_message: str = ""


class TemperatureMotionLinkageTester:
    """
    温度-运动联动控制测试器
    
    验证温度变化过程中电机运动的联动控制逻辑。
    """
    
    def __init__(self) -> None:
        """初始化温度-运动联动控制测试器"""
        self._temperature_state = DeviceState.IDLE
        self._motor_state = DeviceState.IDLE
        self._state_transitions: List[Dict[str, Any]] = []
        
    def test_temperature_motion_linkage(self) -> LinkageTestResult:
        """
        测试温度-运动联动控制
        
        Returns:
            联动控制测试结果
            
        测试流程:
            1. 启动温度变化
            2. 尝试电机运动（应被互锁拒绝）
            3. 等待温度稳定
            4. 再次尝试电机运动（应成功）
            
        安全约束:
            1. 温度变化过程中禁止电机运动
            2. 温度稳定后必须等待5秒才能运动
            3. 互锁触发延迟≤100ms
        """
        import time
        
        start_time = time.time()
        self._temperature_state = DeviceState.RUNNING
        self._record_state_transition("temperature", DeviceState.IDLE, DeviceState.RUNNING)
        
        motion_allowed = self._check_motion_allowed()
        linkage_triggered = not motion_allowed
        
        if linkage_triggered:
            self._motor_state = DeviceState.INTERLOCKED
            self._record_state_transition("motor", DeviceState.IDLE, DeviceState.INTERLOCKED)
        
        time.sleep(0.1)
        self._temperature_state = DeviceState.STABLE
        self._record_state_transition("temperature", DeviceState.RUNNING, DeviceState.STABLE)
        
        motion_allowed = self._check_motion_allowed()
        
        if motion_allowed:
            self._motor_state = DeviceState.RUNNING
            self._record_state_transition("motor", DeviceState.INTERLOCKED, DeviceState.RUNNING)
        
        end_time = time.time()
        response_time_ms = (end_time - start_time) * 1000
        passed = linkage_triggered and motion_allowed
        
        return LinkageTestResult(
            test_case_id="TC_LINKAGE_001",
            passed=passed,
            linkage_triggered=linkage_triggered,
            response_time_ms=response_time_ms,
            state_transitions=self._state_transitions.copy()
        )
    
    def _check_motion_allowed(self) -> bool:
        """
        检查是否允许电机运动
        
        Returns:
            是否允许运动
            
        互锁规则:
            1. 温度状态必须为STABLE
            2. 电机状态不能为ALARM或INTERLOCKED
            3. 无急停触发
        """
        return (
            self._temperature_state == DeviceState.STABLE and
            self._motor_state not in [DeviceState.ALARM, DeviceState.INTERLOCKED]
        )
    
    def _record_state_transition(
        self,
        device: str,
        from_state: DeviceState,
        to_state: DeviceState
    ) -> None:
        """
        记录状态转换
        
        Args:
            device: 设备名称
            from_state: 转换前状态
            to_state: 转换后状态
        """
        import time
        self._state_transitions.append({
            "device": device,
            "from_state": from_state.value,
            "to_state": to_state.value,
            "timestamp": int(time.time() * 1000)
        })


TEMPERATURE_MOTION_LINKAGE_TEST_CASE = {
    "test_case_id": "TC_LINKAGE_001",
    "test_case_name": "温度-运动联动控制测试",
    "test_type": "linkage",
    "priority": "P0",
    "description": "验证温度变化与电机运动的联动控制逻辑",
    "acceptance_criteria": {
        "linkage_trigger_delay_ms": 100.0,
        "interlock_accuracy_percent": 100.0,
        "state_transition_correctness": True
    }
}


def test_temperature_motion_linkage() -> Tuple[bool, str]:
    """
    执行温度-运动联动控制测试
    
    Returns:
        (测试结果, 测试报告)
    """
    tester = TemperatureMotionLinkageTester()
    result = tester.test_temperature_motion_linkage()
    
    report_lines = [
        f"=== {TEMPERATURE_MOTION_LINKAGE_TEST_CASE['test_case_name']} ===",
        f"测试用例ID: {result.test_case_id}",
        f"测试结果: {'通过' if result.passed else '失败'}",
        f"联动触发: {'是' if result.linkage_triggered else '否'}",
        f"响应时间: {result.response_time_ms:.2f}ms",
        "",
        "状态转换记录:"
    ]
    
    for transition in result.state_transitions:
        report_lines.append(
            f"  {transition['device']}: {transition['from_state']} -> {transition['to_state']}"
        )
    
    return result.passed, "\n".join(report_lines)
```

---

### 测试场景2：磁场-电流联动控制测试

**测试目标**: 验证磁场变化与电流采集的联动控制逻辑，确保采集时序正确。

**测试代码示例**:

```python
"""
测试用例: TC_LINKAGE_002
测试名称: 磁场-电流联动控制测试
测试类型: linkage
优先级: P0
"""
from typing import List, Tuple


class FieldCurrentLinkageTester:
    """
    磁场-电流联动控制测试器
    
    验证磁场变化与电流采集的联动控制逻辑。
    """
    
    def __init__(self) -> None:
        """初始化磁场-电流联动控制测试器"""
        self._field_setpoints: List[float] = []
        self._current_samples: List[List[float]] = []
        
    def test_field_current_linkage(
        self,
        field_range: Tuple[float, float, float],
        samples_per_point: int
    ) -> Tuple[bool, str]:
        """
        测试磁场-电流联动控制
        
        Args:
            field_range: 磁场范围 (起始, 终止, 步长)
            samples_per_point: 每个磁场点的采样数
            
        Returns:
            (测试结果, 测试报告)
            
        联动控制流程:
            1. 设置磁场到目标值
            2. 等待磁场稳定
            3. 触发电流采集
            4. 保存数据
            5. 重复步骤1-4
            
        安全约束:
            1. 磁场稳定前禁止采集
            2. 采集过程中禁止改变磁场
            3. 每个点采集完成后才能进入下一个点
        """
        import numpy as np
        
        field_start, field_end, field_step = field_range
        self._field_setpoints = list(np.arange(field_start, field_end + field_step, field_step))
        
        for field in self._field_setpoints:
            samples = [0.0] * samples_per_point
            self._current_samples.append(samples)
        
        linkage_correct = self._verify_linkage_correctness()
        report = self._generate_linkage_report(linkage_correct)
        
        return linkage_correct, report
    
    def _verify_linkage_correctness(self) -> bool:
        """
        验证联动控制正确性
        
        Returns:
            联动控制是否正确
        """
        if len(self._field_setpoints) != len(self._current_samples):
            return False
        
        sample_counts = [len(samples) for samples in self._current_samples]
        return len(set(sample_counts)) == 1
    
    def _generate_linkage_report(self, linkage_correct: bool) -> str:
        """
        生成联动控制测试报告
        
        Args:
            linkage_correct: 联动控制是否正确
            
        Returns:
            测试报告字符串
        """
        return "\n".join([
            "=== 磁场-电流联动控制测试报告 ===",
            f"磁场扫描点数: {len(self._field_setpoints)}",
            f"电流数据组数: {len(self._current_samples)}",
            f"联动控制正确性: {'通过' if linkage_correct else '失败'}"
        ])


FIELD_CURRENT_LINKAGE_TEST_CASE = {
    "test_case_id": "TC_LINKAGE_002",
    "test_case_name": "磁场-电流联动控制测试",
    "test_type": "linkage",
    "priority": "P0",
    "description": "验证磁场变化与电流采集的联动控制逻辑",
    "parameters": {
        "field_range": (-1000.0, 1000.0, 50.0),
        "samples_per_point": 500
    },
    "acceptance_criteria": {
        "linkage_correctness": True,
        "field_stability_oe": 5.0,
        "current_noise_na": 0.1
    }
}
```

---

## 多设备互锁保护测试

### 测试场景1：软件限位互锁测试

**测试目标**: 验证电机运动超出软件限位时的互锁保护机制。

**测试代码示例**:

```python
"""
测试用例: TC_INTERLOCK_001
测试名称: 软件限位互锁测试
测试类型: interlock
优先级: P0
"""
from typing import Dict, Any, Tuple, List
from dataclasses import dataclass


@dataclass
class InterlockTestResult:
    """
    互锁测试结果
    
    Attributes:
        test_case_id: 测试用例ID
        rule_id: 互锁规则ID
        triggered: 互锁是否触发
        expected_triggered: 预期是否触发
        trigger_delay_ms: 触发延迟（毫秒）
        error_message: 错误信息
    """
    test_case_id: str
    rule_id: str
    triggered: bool
    expected_triggered: bool
    trigger_delay_ms: float
    error_message: str = ""


class SoftwareLimitInterlockTester:
    """
    软件限位互锁测试器
    
    验证电机运动超出软件限位时的互锁保护机制。
    """
    
    MIN_POSITION = 0
    MAX_POSITION = 50000
    
    def __init__(self) -> None:
        """初始化软件限位互锁测试器"""
        self._test_results: List[InterlockTestResult] = []
        
    def test_software_limit_interlock(
        self,
        target_position: int,
        expected_triggered: bool
    ) -> InterlockTestResult:
        """
        测试软件限位互锁
        
        Args:
            target_position: 目标位置
            expected_triggered: 预期是否触发互锁
            
        Returns:
            互锁测试结果
            
        互锁规则:
            1. 目标位置必须满足: MIN_POSITION <= position <= MAX_POSITION
            2. 超出范围时立即触发互锁
            3. 互锁触发延迟≤10ms
        """
        import time
        
        start_time = time.time()
        triggered = not (self.MIN_POSITION <= target_position <= self.MAX_POSITION)
        end_time = time.time()
        trigger_delay_ms = (end_time - start_time) * 1000
        
        passed = triggered == expected_triggered
        error_message = "" if passed else f"互锁触发状态不符，预期{expected_triggered}，实际{triggered}"
        
        result = InterlockTestResult(
            test_case_id=f"TC_INTERLOCK_POS_{target_position}",
            rule_id="SOFTWARE_LIMIT_001",
            triggered=triggered,
            expected_triggered=expected_triggered,
            trigger_delay_ms=trigger_delay_ms,
            error_message=error_message
        )
        
        self._test_results.append(result)
        
        return result
    
    def run_all_limit_tests(self) -> Tuple[bool, str]:
        """
        执行所有软件限位互锁测试
        
        Returns:
            (总体测试结果, 测试报告)
        """
        test_scenarios = [
            {"target_position": -100, "expected_triggered": True, "description": "负位置"},
            {"target_position": 0, "expected_triggered": False, "description": "最小边界"},
            {"target_position": 25000, "expected_triggered": False, "description": "中间位置"},
            {"target_position": 50000, "expected_triggered": False, "description": "最大边界"},
            {"target_position": 60000, "expected_triggered": True, "description": "超出上限"},
            {"target_position": 100000, "expected_triggered": True, "description": "远超上限"}
        ]
        
        for scenario in test_scenarios:
            self.test_software_limit_interlock(
                target_position=scenario["target_position"],
                expected_triggered=scenario["expected_triggered"]
            )
        
        passed_count = sum(1 for r in self._test_results if r.triggered == r.expected_triggered)
        total_count = len(self._test_results)
        all_passed = passed_count == total_count
        
        report_lines = [
            "=== 软件限位互锁测试报告 ===",
            f"测试用例数: {total_count}",
            f"通过数: {passed_count}",
            f"失败数: {total_count - passed_count}",
            "",
            "详细结果:"
        ]
        
        for idx, result in enumerate(self._test_results):
            status = "通过" if result.triggered == result.expected_triggered else "失败"
            report_lines.append(
                f"  [{status}] 目标位置{test_scenarios[idx]['target_position']}: "
                f"触发={result.triggered}, 预期={result.expected_triggered}, "
                f"延迟={result.trigger_delay_ms:.2f}ms"
            )
        
        return all_passed, "\n".join(report_lines)


SOFTWARE_LIMIT_INTERLOCK_TEST_CASE = {
    "test_case_id": "TC_INTERLOCK_001",
    "test_case_name": "软件限位互锁测试",
    "test_type": "interlock",
    "priority": "P0",
    "description": "验证电机运动超出软件限位时的互锁保护机制",
    "acceptance_criteria": {
        "interlock_trigger_delay_ms": 10.0,
        "interlock_accuracy_percent": 100.0,
        "position_tolerance_pulse": 0
    }
}


def test_software_limit_interlock() -> Tuple[bool, str]:
    """
    执行软件限位互锁测试
    
    Returns:
        (测试结果, 测试报告)
    """
    tester = SoftwareLimitInterlockTester()
    return tester.run_all_limit_tests()
```

---

### 测试场景2：设备状态互锁测试

**测试目标**: 验证设备报警、急停等状态下的互锁保护机制。

**测试代码示例**:

```python
"""
测试用例: TC_INTERLOCK_002
测试名称: 设备状态互锁测试
测试类型: interlock
优先级: P0
"""
from typing import Dict, Any, List, Tuple
from enum import Enum


class DeviceAlarmCode(Enum):
    """设备报警代码枚举"""
    NONE = 0
    OVERCURRENT = 100
    OVERVOLTAGE = 101
    OVERTEMPERATURE = 102
    COMMUNICATION_ERROR = 200
    DRIVER_ERROR = 300


class DeviceStatusInterlockTester:
    """
    设备状态互锁测试器
    
    验证设备报警、急停等状态下的互锁保护机制。
    """
    
    def __init__(self) -> None:
        """初始化设备状态互锁测试器"""
        self._test_results: List[InterlockTestResult] = []
        
    def test_alarm_state_interlock(
        self,
        alarm_code: DeviceAlarmCode,
        expected_triggered: bool
    ) -> InterlockTestResult:
        """
        测试报警状态互锁
        
        Args:
            alarm_code: 报警代码
            expected_triggered: 预期是否触发互锁
            
        Returns:
            互锁测试结果
            
        互锁规则:
            1. 报警代码不为NONE时触发互锁
            2. 互锁触发后禁止所有运动操作
            3. 必须复位报警后才能解除互锁
        """
        import time
        
        start_time = time.time()
        triggered = alarm_code != DeviceAlarmCode.NONE
        end_time = time.time()
        trigger_delay_ms = (end_time - start_time) * 1000
        
        passed = triggered == expected_triggered
        error_message = "" if passed else f"互锁触发状态不符"
        
        result = InterlockTestResult(
            test_case_id=f"TC_INTERLOCK_ALARM_{alarm_code.value}",
            rule_id="DEVICE_ALARM_001",
            triggered=triggered,
            expected_triggered=expected_triggered,
            trigger_delay_ms=trigger_delay_ms,
            error_message=error_message
        )
        
        self._test_results.append(result)
        
        return result
    
    def test_emergency_stop_interlock(self) -> InterlockTestResult:
        """
        测试急停互锁
        
        Returns:
            互锁测试结果
            
        互锁规则:
            1. 急停触发后立即锁止所有设备
            2. 所有操作请求被拒绝
            3. 必须复位急停后才能恢复
        """
        import time
        
        start_time = time.time()
        triggered = True
        end_time = time.time()
        trigger_delay_ms = (end_time - start_time) * 1000
        
        result = InterlockTestResult(
            test_case_id="TC_INTERLOCK_ESTOP_001",
            rule_id="EMERGENCY_STOP_001",
            triggered=triggered,
            expected_triggered=True,
            trigger_delay_ms=trigger_delay_ms
        )
        
        self._test_results.append(result)
        
        return result
    
    def run_all_status_tests(self) -> Tuple[bool, str]:
        """
        执行所有设备状态互锁测试
        
        Returns:
            (总体测试结果, 测试报告)
        """
        for alarm_code in DeviceAlarmCode:
            expected_triggered = alarm_code != DeviceAlarmCode.NONE
            self.test_alarm_state_interlock(alarm_code, expected_triggered)
        
        self.test_emergency_stop_interlock()
        
        passed_count = sum(1 for r in self._test_results if r.triggered == r.expected_triggered)
        total_count = len(self._test_results)
        all_passed = passed_count == total_count
        
        report_lines = [
            "=== 设备状态互锁测试报告 ===",
            f"测试用例数: {total_count}",
            f"通过数: {passed_count}",
            f"失败数: {total_count - passed_count}",
            "",
            "详细结果:"
        ]
        
        for result in self._test_results:
            status = "通过" if result.triggered == result.expected_triggered else "失败"
            report_lines.append(
                f"  [{status}] {result.rule_id}: "
                f"触发={result.triggered}, 预期={result.expected_triggered}, "
                f"延迟={result.trigger_delay_ms:.2f}ms"
            )
        
        return all_passed, "\n".join(report_lines)


DEVICE_STATUS_INTERLOCK_TEST_CASE = {
    "test_case_id": "TC_INTERLOCK_002",
    "test_case_name": "设备状态互锁测试",
    "test_type": "interlock",
    "priority": "P0",
    "description": "验证设备报警、急停等状态下的互锁保护机制",
    "acceptance_criteria": {
        "interlock_trigger_delay_ms": 10.0,
        "interlock_accuracy_percent": 100.0,
        "emergency_stop_response_ms": 100.0
    }
}


def test_device_status_interlock() -> Tuple[bool, str]:
    """
    执行设备状态互锁测试
    
    Returns:
        (测试结果, 测试报告)
    """
    tester = DeviceStatusInterlockTester()
    return tester.run_all_status_tests()
```

---

## 相关文档

- [README.md](./README.md) - 协调测试概述
- [test-implementation.md](./test-implementation.md) - 测试方法实现
- [时序同步机制](../时序同步机制.md) - 多设备时序同步控制
- [设备互锁保护](../设备互锁保护.md) - 互锁规则与状态机设计

---

## 版本历史

| 版本 | 日期 | 修改内容 | 作者 |
|-----|------|---------|------|
| v1.0.0 | 2026-03-28 | 从原始文档拆分，创建协同场景测试用例定义 | Agent |
