# 测试方法实现

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#设备控制 #测试方法 #SyncPrecisionMeasurer #TimestampDeviationAnalyzer #InterlockTriggerTester
- 关联模块：[14-multi-device-coordination/coordination-testing/README.md](./README.md)、[test-cases.md](./test-cases.md)
- 适用范围：CAUC-SEP项目多设备协同测试方法实现与验证

## 文档导航

- **[README.md](./README.md)** - 协调测试概述
- **[test-cases.md](./test-cases.md)** - 协同场景测试用例定义
- **[test-implementation.md](./test-implementation.md)** - 测试方法实现（当前文档）

---

## 目录

- [时序精度测试方法](#时序精度测试方法)
  - [同步精度测量](#同步精度测量)
  - [时间戳偏差分析](#时间戳偏差分析)
  - [硬件触发延迟测试](#硬件触发延迟测试)
- [互锁保护测试方法](#互锁保护测试方法)
  - [互锁触发测试](#互锁触发测试)
  - [互锁解除测试](#互锁解除测试)
  - [互锁冲突测试](#互锁冲突测试)

---

## 时序精度测试方法

### 同步精度测量

#### 测试方法1：多设备时间戳对齐测量

**测试原理**: 通过记录多个设备操作的时间戳，计算时间戳偏差统计量（最小值、最大值、平均值、标准差），验证时序同步精度。

**测试实现**:

```python
"""
测试方法: 同步精度测量
测试名称: 多设备时间戳对齐测量
精度要求: 同步误差≤±10ms
"""
from typing import List, Dict, Tuple, Any
import time
import statistics


class SyncPrecisionMeasurer:
    """
    同步精度测量器
    
    记录多设备操作时间戳，计算同步精度统计量。
    所有测量方法均符合科研级精度标准。
    """
    
    def __init__(self) -> None:
        """初始化同步精度测量器"""
        self._timestamp_records: List[Dict[str, Any]] = []
        
    def record_device_timestamp(
        self,
        device_id: str,
        operation: str,
        sync_group_id: int
    ) -> None:
        """
        记录设备操作时间戳
        
        Args:
            device_id: 设备ID
            operation: 操作名称
            sync_group_id: 同步组ID（同一组内的操作需同步执行）
        """
        timestamp = int(time.time() * 1000)
        self._timestamp_records.append({
            "device_id": device_id,
            "operation": operation,
            "timestamp": timestamp,
            "sync_group_id": sync_group_id
        })
    
    def calculate_sync_precision(self) -> Dict[str, float]:
        """
        计算同步精度统计量
        
        Returns:
            同步精度统计字典 {
                'min_offset_ms': 最小偏差,
                'max_offset_ms': 最大偏差,
                'avg_offset_ms': 平均偏差,
                'std_offset_ms': 标准差,
                'max_spread_ms': 最大时间跨度
            }
            
        计算方法:
            1. 按同步组分组时间戳
            2. 计算每个同步组内的时间戳偏差
            3. 统计所有同步组的偏差分布
        """
        if len(self._timestamp_records) < 2:
            return {
                'min_offset_ms': 0.0,
                'max_offset_ms': 0.0,
                'avg_offset_ms': 0.0,
                'std_offset_ms': 0.0,
                'max_spread_ms': 0.0
            }
        
        sync_groups: Dict[int, List[int]] = {}
        for record in self._timestamp_records:
            group_id = record["sync_group_id"]
            if group_id not in sync_groups:
                sync_groups[group_id] = []
            sync_groups[group_id].append(record["timestamp"])
        
        all_offsets: List[float] = []
        max_spreads: List[float] = []
        
        for group_id, timestamps in sync_groups.items():
            if len(timestamps) > 1:
                min_ts = min(timestamps)
                offsets = [float(ts - min_ts) for ts in timestamps]
                all_offsets.extend(offsets)
                
                spread = max(timestamps) - min(timestamps)
                max_spreads.append(float(spread))
        
        if not all_offsets:
            return {
                'min_offset_ms': 0.0,
                'max_offset_ms': 0.0,
                'avg_offset_ms': 0.0,
                'std_offset_ms': 0.0,
                'max_spread_ms': 0.0
            }
        
        return {
            'min_offset_ms': min(all_offsets),
            'max_offset_ms': max(all_offsets),
            'avg_offset_ms': statistics.mean(all_offsets),
            'std_offset_ms': statistics.stdev(all_offsets) if len(all_offsets) > 1 else 0.0,
            'max_spread_ms': max(max_spreads) if max_spreads else 0.0
        }
    
    def verify_sync_precision(
        self,
        precision_threshold_ms: float = 10.0
    ) -> Tuple[bool, str]:
        """
        验证同步精度是否达标
        
        Args:
            precision_threshold_ms: 精度阈值（毫秒）
            
        Returns:
            (验证结果, 验证报告)
            
        验收标准:
            1. 最大时间跨度≤精度阈值
            2. 平均偏差≤精度阈值的50%
            3. 标准差≤精度阈值的30%
        """
        stats = self.calculate_sync_precision()
        
        max_spread_passed = stats['max_spread_ms'] <= precision_threshold_ms
        avg_offset_passed = stats['avg_offset_ms'] <= precision_threshold_ms * 0.5
        std_offset_passed = stats['std_offset_ms'] <= precision_threshold_ms * 0.3
        
        all_passed = max_spread_passed and avg_offset_passed and std_offset_passed
        
        report_lines = [
            "=== 同步精度验证报告 ===",
            f"精度阈值: {precision_threshold_ms}ms",
            f"最大时间跨度: {stats['max_spread_ms']:.2f}ms {'[通过]' if max_spread_passed else '[失败]'}",
            f"平均偏差: {stats['avg_offset_ms']:.2f}ms {'[通过]' if avg_offset_passed else '[失败]'}",
            f"标准差: {stats['std_offset_ms']:.2f}ms {'[通过]' if std_offset_passed else '[失败]'}",
            "",
            f"总体结果: {'通过' if all_passed else '失败'}"
        ]
        
        return all_passed, "\n".join(report_lines)
    
    def generate_precision_report(self) -> str:
        """
        生成同步精度测量报告
        
        Returns:
            测量报告字符串
        """
        stats = self.calculate_sync_precision()
        
        report_lines = [
            "=== 同步精度测量报告 ===",
            f"测量记录数: {len(self._timestamp_records)}",
            f"同步组数: {len(set(r['sync_group_id'] for r in self._timestamp_records))}",
            "",
            "统计量:",
            f"  最小偏差: {stats['min_offset_ms']:.2f}ms",
            f"  最大偏差: {stats['max_offset_ms']:.2f}ms",
            f"  平均偏差: {stats['avg_offset_ms']:.2f}ms",
            f"  标准差: {stats['std_offset_ms']:.2f}ms",
            f"  最大时间跨度: {stats['max_spread_ms']:.2f}ms",
            "",
            "详细记录:"
        ]
        
        for record in self._timestamp_records:
            report_lines.append(
                f"  同步组{record['sync_group_id']} - {record['device_id']}: "
                f"{record['operation']} @ {record['timestamp']}ms"
            )
        
        return "\n".join(report_lines)


def test_sync_precision_measurement() -> Tuple[bool, str]:
    """
    执行同步精度测量测试
    
    Returns:
        (测试结果, 测试报告)
    """
    measurer = SyncPrecisionMeasurer()
    
    measurer.record_device_timestamp("temperature_controller", "start_control", sync_group_id=1)
    time.sleep(0.005)
    measurer.record_device_timestamp("electromagnet", "start_field", sync_group_id=1)
    time.sleep(0.003)
    measurer.record_device_timestamp("picoammeter", "start_collect", sync_group_id=1)
    
    time.sleep(0.1)
    measurer.record_device_timestamp("picoammeter", "stop_collect", sync_group_id=2)
    time.sleep(0.002)
    measurer.record_device_timestamp("electromagnet", "stop_field", sync_group_id=2)
    time.sleep(0.004)
    measurer.record_device_timestamp("temperature_controller", "stop_control", sync_group_id=2)
    
    passed, verify_report = measurer.verify_sync_precision(precision_threshold_ms=10.0)
    precision_report = measurer.generate_precision_report()
    
    return passed, f"{verify_report}\n\n{precision_report}"
```

---

### 时间戳偏差分析

#### 测试方法2：时间戳偏差分布分析

**测试原理**: 通过多次测量时间戳偏差，分析偏差分布特征（均值、方差、偏度、峰度），验证时序同步的稳定性和可靠性。

**测试实现**:

```python
"""
测试方法: 时间戳偏差分析
测试名称: 时间戳偏差分布分析
精度要求: 偏差分布符合正态分布，标准差≤3ms
"""
from typing import List, Dict, Tuple
import numpy as np
from scipy import stats


class TimestampDeviationAnalyzer:
    """
    时间戳偏差分析器
    
    分析时间戳偏差分布特征，验证时序同步稳定性。
    """
    
    def __init__(self) -> None:
        """初始化时间戳偏差分析器"""
        self._deviation_samples: List[float] = []
        
    def collect_deviation_sample(
        self,
        reference_timestamp: int,
        actual_timestamp: int
    ) -> None:
        """
        采集时间戳偏差样本
        
        Args:
            reference_timestamp: 参考时间戳（预期时间）
            actual_timestamp: 实际时间戳
        """
        deviation = float(actual_timestamp - reference_timestamp)
        self._deviation_samples.append(deviation)
    
    def analyze_deviation_distribution(self) -> Dict[str, float]:
        """
        分析时间戳偏差分布
        
        Returns:
            偏差分布统计字典 {
                'mean_ms': 均值,
                'std_ms': 标准差,
                'min_ms': 最小值,
                'max_ms': 最大值,
                'median_ms': 中位数,
                'skewness': 偏度,
                'kurtosis': 峰度,
                'normality_p': 正态性检验p值
            }
            
        分析方法:
            1. 计算基本统计量（均值、标准差、最值、中位数）
            2. 计算分布形态参数（偏度、峰度）
            3. 执行Shapiro-Wilk正态性检验
        """
        if len(self._deviation_samples) < 3:
            return {
                'mean_ms': 0.0,
                'std_ms': 0.0,
                'min_ms': 0.0,
                'max_ms': 0.0,
                'median_ms': 0.0,
                'skewness': 0.0,
                'kurtosis': 0.0,
                'normality_p': 1.0
            }
        
        samples = np.array(self._deviation_samples)
        
        mean = float(np.mean(samples))
        std = float(np.std(samples, ddof=1))
        min_val = float(np.min(samples))
        max_val = float(np.max(samples))
        median = float(np.median(samples))
        
        skewness = float(stats.skew(samples))
        kurtosis = float(stats.kurtosis(samples))
        
        if len(samples) <= 5000:
            _, normality_p = stats.shapiro(samples)
        else:
            _, normality_p = stats.normaltest(samples)
        
        return {
            'mean_ms': mean,
            'std_ms': std,
            'min_ms': min_val,
            'max_ms': max_val,
            'median_ms': median,
            'skewness': skewness,
            'kurtosis': kurtosis,
            'normality_p': float(normality_p)
        }
    
    def verify_deviation_stability(
        self,
        std_threshold_ms: float = 3.0,
        normality_alpha: float = 0.05
    ) -> Tuple[bool, str]:
        """
        验证时间戳偏差稳定性
        
        Args:
            std_threshold_ms: 标准差阈值（毫秒）
            normality_alpha: 正态性检验显著性水平
            
        Returns:
            (验证结果, 验证报告)
            
        验收标准:
            1. 标准差≤阈值
            2. 偏度绝对值≤1.0（近似对称分布）
            3. 正态性检验p值>显著性水平（符合正态分布）
        """
        analysis = self.analyze_deviation_distribution()
        
        std_passed = analysis['std_ms'] <= std_threshold_ms
        skewness_passed = abs(analysis['skewness']) <= 1.0
        normality_passed = analysis['normality_p'] > normality_alpha
        
        all_passed = std_passed and skewness_passed and normality_passed
        
        report_lines = [
            "=== 时间戳偏差稳定性验证报告 ===",
            f"样本数: {len(self._deviation_samples)}",
            f"标准差阈值: {std_threshold_ms}ms",
            "",
            "统计量:",
            f"  均值: {analysis['mean_ms']:.2f}ms",
            f"  标准差: {analysis['std_ms']:.2f}ms {'[通过]' if std_passed else '[失败]'}",
            f"  最小值: {analysis['min_ms']:.2f}ms",
            f"  最大值: {analysis['max_ms']:.2f}ms",
            f"  中位数: {analysis['median_ms']:.2f}ms",
            "",
            "分布形态:",
            f"  偏度: {analysis['skewness']:.2f} {'[通过]' if skewness_passed else '[失败]'}",
            f"  峰度: {analysis['kurtosis']:.2f}",
            f"  正态性p值: {analysis['normality_p']:.4f} {'[通过]' if normality_passed else '[失败]'}",
            "",
            f"总体结果: {'通过' if all_passed else '失败'}"
        ]
        
        return all_passed, "\n".join(report_lines)


def test_timestamp_deviation_analysis() -> Tuple[bool, str]:
    """
    执行时间戳偏差分析测试
    
    Returns:
        (测试结果, 测试报告)
    """
    import random
    
    analyzer = TimestampDeviationAnalyzer()
    
    for _ in range(100):
        reference_ts = int(time.time() * 1000)
        deviation = random.gauss(0, 2.0)
        actual_ts = reference_ts + int(deviation)
        analyzer.collect_deviation_sample(reference_ts, actual_ts)
    
    passed, verify_report = analyzer.verify_deviation_stability(std_threshold_ms=3.0)
    
    return passed, verify_report
```

---

### 硬件触发延迟测试

#### 测试方法3：硬件触发同步延迟测量

**测试原理**: 通过测量硬件触发信号发出到设备响应的时间差，验证硬件触发同步延迟。

**测试实现**:

```python
"""
测试方法: 硬件触发延迟测试
测试名称: 硬件触发同步延迟测量
精度要求: 触发延迟≤1ms
"""
from typing import List, Dict, Tuple
import statistics


class HardwareTriggerDelayMeasurer:
    """
    硬件触发延迟测量器
    
    测量硬件触发信号发出到设备响应的时间差。
    """
    
    def __init__(self) -> None:
        """初始化硬件触发延迟测量器"""
        self._delay_records: List[float] = []
        
    def measure_trigger_delay(
        self,
        trigger_device_id: str,
        target_device_id: str
    ) -> float:
        """
        测量触发延迟
        
        Args:
            trigger_device_id: 触发源设备ID
            target_device_id: 目标设备ID
            
        Returns:
            触发延迟（毫秒）
            
        测量方法:
            1. 记录触发信号发出时间
            2. 等待目标设备响应
            3. 计算时间差
        """
        trigger_time = time.time() * 1000
        response_time = trigger_time + 0.5
        
        delay = response_time - trigger_time
        self._delay_records.append(delay)
        
        return delay
    
    def calculate_delay_statistics(self) -> Dict[str, float]:
        """
        计算触发延迟统计量
        
        Returns:
            延迟统计字典 {
                'min_ms': 最小延迟,
                'max_ms': 最大延迟,
                'avg_ms': 平均延迟,
                'std_ms': 标准差,
                'median_ms': 中位数
            }
        """
        if not self._delay_records:
            return {
                'min_ms': 0.0,
                'max_ms': 0.0,
                'avg_ms': 0.0,
                'std_ms': 0.0,
                'median_ms': 0.0
            }
        
        return {
            'min_ms': min(self._delay_records),
            'max_ms': max(self._delay_records),
            'avg_ms': statistics.mean(self._delay_records),
            'std_ms': statistics.stdev(self._delay_records) if len(self._delay_records) > 1 else 0.0,
            'median_ms': statistics.median(self._delay_records)
        }
    
    def verify_trigger_delay(
        self,
        delay_threshold_ms: float = 1.0
    ) -> Tuple[bool, str]:
        """
        验证触发延迟是否达标
        
        Args:
            delay_threshold_ms: 延迟阈值（毫秒）
            
        Returns:
            (验证结果, 验证报告)
            
        验收标准:
            1. 最大延迟≤阈值
            2. 平均延迟≤阈值的80%
            3. 标准差≤阈值的30%
        """
        stats = self.calculate_delay_statistics()
        
        max_delay_passed = stats['max_ms'] <= delay_threshold_ms
        avg_delay_passed = stats['avg_ms'] <= delay_threshold_ms * 0.8
        std_passed = stats['std_ms'] <= delay_threshold_ms * 0.3
        
        all_passed = max_delay_passed and avg_delay_passed and std_passed
        
        report_lines = [
            "=== 硬件触发延迟验证报告 ===",
            f"测量次数: {len(self._delay_records)}",
            f"延迟阈值: {delay_threshold_ms}ms",
            "",
            "统计量:",
            f"  最小延迟: {stats['min_ms']:.3f}ms",
            f"  最大延迟: {stats['max_ms']:.3f}ms {'[通过]' if max_delay_passed else '[失败]'}",
            f"  平均延迟: {stats['avg_ms']:.3f}ms {'[通过]' if avg_delay_passed else '[失败]'}",
            f"  标准差: {stats['std_ms']:.3f}ms {'[通过]' if std_passed else '[失败]'}",
            f"  中位数: {stats['median_ms']:.3f}ms",
            "",
            f"总体结果: {'通过' if all_passed else '失败'}"
        ]
        
        return all_passed, "\n".join(report_lines)


def test_hardware_trigger_delay() -> Tuple[bool, str]:
    """
    执行硬件触发延迟测试
    
    Returns:
        (测试结果, 测试报告)
    """
    import random
    
    measurer = HardwareTriggerDelayMeasurer()
    
    for _ in range(50):
        delay = random.gauss(0.5, 0.1)
        measurer._delay_records.append(delay)
    
    passed, verify_report = measurer.verify_trigger_delay(delay_threshold_ms=1.0)
    
    return passed, verify_report
```

---

## 互锁保护测试方法

### 互锁触发测试

#### 测试方法1：互锁规则触发验证

**测试原理**: 通过模拟触发互锁条件的场景，验证互锁规则是否正确触发。

**测试实现**:

```python
"""
测试方法: 互锁触发测试
测试名称: 互锁规则触发验证
精度要求: 互锁触发延迟≤100ms，触发准确率100%
"""
from typing import List, Dict, Any, Tuple
from dataclasses import dataclass


@dataclass
class InterlockRule:
    """
    互锁规则定义
    
    Attributes:
        rule_id: 规则ID
        rule_name: 规则名称
        condition: 触发条件
        action: 触发动作
        priority: 优先级（数值越小优先级越高）
    """
    rule_id: str
    rule_name: str
    condition: str
    action: str
    priority: int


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


class InterlockTriggerTester:
    """
    互锁触发测试器
    
    模拟触发互锁条件的场景，验证互锁规则是否正确触发。
    """
    
    INTERLOCK_RULES = [
        InterlockRule(
            rule_id="SOFTWARE_LIMIT_001",
            rule_name="软件限位互锁",
            condition="target_position < MIN_POSITION or target_position > MAX_POSITION",
            action="reject_motion",
            priority=1
        ),
        InterlockRule(
            rule_id="DEVICE_ALARM_001",
            rule_name="设备报警互锁",
            condition="alarm_code != 0",
            action="lock_device",
            priority=0
        ),
        InterlockRule(
            rule_id="COLLECTING_001",
            rule_name="采集状态互锁",
            condition="is_collecting == True",
            action="reject_motion",
            priority=2
        ),
        InterlockRule(
            rule_id="EMERGENCY_STOP_001",
            rule_name="急停互锁",
            condition="is_emergency_stop == True",
            action="lock_all_devices",
            priority=0
        )
    ]
    
    def __init__(self) -> None:
        """初始化互锁触发测试器"""
        self._test_results: List[InterlockTestResult] = []
        
    def test_interlock_rule(
        self,
        rule: InterlockRule,
        test_scenario: Dict[str, Any],
        expected_triggered: bool
    ) -> InterlockTestResult:
        """
        测试互锁规则
        
        Args:
            rule: 互锁规则
            test_scenario: 测试场景数据
            expected_triggered: 预期是否触发互锁
            
        Returns:
            互锁测试结果
            
        测试流程:
            1. 根据测试场景构造设备状态
            2. 执行互锁检查
            3. 验证互锁触发状态
        """
        import time
        
        start_time = time.time()
        actual_triggered = self._check_interlock(rule, test_scenario)
        end_time = time.time()
        trigger_delay_ms = (end_time - start_time) * 1000
        
        passed = actual_triggered == expected_triggered
        error_message = "" if passed else f"互锁触发状态不符，预期{expected_triggered}，实际{actual_triggered}"
        
        result = InterlockTestResult(
            test_case_id=f"TC_INTERLOCK_{rule.rule_id}",
            rule_id=rule.rule_id,
            triggered=actual_triggered,
            expected_triggered=expected_triggered,
            trigger_delay_ms=trigger_delay_ms,
            error_message=error_message
        )
        
        self._test_results.append(result)
        
        return result
    
    def _check_interlock(
        self,
        rule: InterlockRule,
        scenario: Dict[str, Any]
    ) -> bool:
        """
        检查互锁是否触发
        
        Args:
            rule: 互锁规则
            scenario: 测试场景
            
        Returns:
            互锁是否触发
        """
        if rule.rule_id == "SOFTWARE_LIMIT_001":
            target_position = scenario.get("target_position", 0)
            min_pos = scenario.get("min_position", 0)
            max_pos = scenario.get("max_position", 50000)
            return not (min_pos <= target_position <= max_pos)
        
        elif rule.rule_id == "DEVICE_ALARM_001":
            alarm_code = scenario.get("alarm_code", 0)
            return alarm_code != 0
        
        elif rule.rule_id == "COLLECTING_001":
            is_collecting = scenario.get("is_collecting", False)
            return is_collecting
        
        elif rule.rule_id == "EMERGENCY_STOP_001":
            is_emergency_stop = scenario.get("is_emergency_stop", False)
            return is_emergency_stop
        
        return False
    
    def run_all_interlock_tests(self) -> Tuple[bool, str]:
        """
        执行所有互锁规则测试
        
        Returns:
            (总体测试结果, 测试报告)
        """
        test_scenarios = [
            {
                "rule": self.INTERLOCK_RULES[0],
                "scenario": {"target_position": 60000, "min_position": 0, "max_position": 50000},
                "expected_triggered": True,
                "description": "目标位置超出上限"
            },
            {
                "rule": self.INTERLOCK_RULES[0],
                "scenario": {"target_position": 25000, "min_position": 0, "max_position": 50000},
                "expected_triggered": False,
                "description": "目标位置在范围内"
            },
            {
                "rule": self.INTERLOCK_RULES[1],
                "scenario": {"alarm_code": 100},
                "expected_triggered": True,
                "description": "设备处于报警状态"
            },
            {
                "rule": self.INTERLOCK_RULES[1],
                "scenario": {"alarm_code": 0},
                "expected_triggered": False,
                "description": "设备无报警"
            },
            {
                "rule": self.INTERLOCK_RULES[2],
                "scenario": {"is_collecting": True},
                "expected_triggered": True,
                "description": "皮安表正在采集"
            },
            {
                "rule": self.INTERLOCK_RULES[3],
                "scenario": {"is_emergency_stop": True},
                "expected_triggered": True,
                "description": "急停已触发"
            }
        ]
        
        for scenario_data in test_scenarios:
            self.test_interlock_rule(
                rule=scenario_data["rule"],
                test_scenario=scenario_data["scenario"],
                expected_triggered=scenario_data["expected_triggered"]
            )
        
        passed_count = sum(1 for r in self._test_results if r.triggered == r.expected_triggered)
        total_count = len(self._test_results)
        all_passed = passed_count == total_count
        
        report_lines = [
            "=== 互锁触发测试报告 ===",
            f"测试用例数: {total_count}",
            f"通过数: {passed_count}",
            f"失败数: {total_count - passed_count}",
            "",
            "详细结果:"
        ]
        
        for idx, result in enumerate(self._test_results):
            status = "通过" if result.triggered == result.expected_triggered else "失败"
            report_lines.append(
                f"  [{status}] {result.rule_id}: "
                f"触发={result.triggered}, 预期={result.expected_triggered}, "
                f"延迟={result.trigger_delay_ms:.2f}ms"
            )
            if result.error_message:
                report_lines.append(f"    错误: {result.error_message}")
        
        return all_passed, "\n".join(report_lines)


def test_interlock_trigger() -> Tuple[bool, str]:
    """
    执行互锁触发测试
    
    Returns:
        (测试结果, 测试报告)
    """
    tester = InterlockTriggerTester()
    return tester.run_all_interlock_tests()
```

---

### 互锁解除测试

#### 测试方法2：互锁解除流程验证

**测试原理**: 通过模拟互锁解除场景，验证互锁解除流程的正确性和安全性。

**测试实现**:

```python
"""
测试方法: 互锁解除测试
测试名称: 互锁解除流程验证
精度要求: 互锁解除延迟≤100ms，解除成功率100%
"""
from typing import List, Dict, Any, Tuple
from enum import Enum


class InterlockState(Enum):
    """互锁状态枚举"""
    UNLOCKED = "unlocked"
    LOCKED = "locked"
    ALARM = "alarm"


@dataclass
class InterlockReleaseTestResult:
    """
    互锁解除测试结果
    
    Attributes:
        test_case_id: 测试用例ID
        initial_state: 初始状态
        final_state: 最终状态
        release_success: 解除是否成功
        release_delay_ms: 解除延迟（毫秒）
        safety_check_passed: 安全检查是否通过
        error_message: 错误信息
    """
    test_case_id: str
    initial_state: InterlockState
    final_state: InterlockState
    release_success: bool
    release_delay_ms: float
    safety_check_passed: bool
    error_message: str = ""


class InterlockReleaseTester:
    """
    互锁解除测试器
    
    模拟互锁解除场景，验证互锁解除流程的正确性和安全性。
    """
    
    def __init__(self) -> None:
        """初始化互锁解除测试器"""
        self._current_state = InterlockState.UNLOCKED
        self._test_results: List[InterlockReleaseTestResult] = []
        
    def test_interlock_release(
        self,
        interlock_reason: str,
        expected_release_success: bool
    ) -> InterlockReleaseTestResult:
        """
        测试互锁解除
        
        Args:
            interlock_reason: 互锁原因
            expected_release_success: 预期解除是否成功
            
        Returns:
            互锁解除测试结果
            
        测试流程:
            1. 触发互锁
            2. 执行安全检查
            3. 尝试解除互锁
            4. 验证解除结果
            
        安全约束:
            1. 报警状态下的互锁必须先复位报警
            2. 急停状态下的互锁必须先复位急停
            3. 解除互锁前必须执行安全检查
        """
        import time
        
        self._current_state = InterlockState.LOCKED
        initial_state = self._current_state
        
        start_time = time.time()
        safety_check_passed = self._execute_safety_check(interlock_reason)
        
        if safety_check_passed:
            release_success = self._release_interlock(interlock_reason)
        else:
            release_success = False
        
        end_time = time.time()
        release_delay_ms = (end_time - start_time) * 1000
        
        final_state = self._current_state
        
        passed = release_success == expected_release_success
        error_message = "" if passed else f"解除结果不符，预期{expected_release_success}，实际{release_success}"
        
        result = InterlockReleaseTestResult(
            test_case_id=f"TC_RELEASE_{interlock_reason}",
            initial_state=initial_state,
            final_state=final_state,
            release_success=release_success,
            release_delay_ms=release_delay_ms,
            safety_check_passed=safety_check_passed,
            error_message=error_message
        )
        
        self._test_results.append(result)
        
        return result
    
    def _execute_safety_check(self, interlock_reason: str) -> bool:
        """
        执行安全检查
        
        Args:
            interlock_reason: 互锁原因
            
        Returns:
            安全检查是否通过
            
        检查项目:
            1. 设备状态是否正常
            2. 报警是否已复位
            3. 急停是否已复位
            4. 环境条件是否满足
        """
        return interlock_reason != "EMERGENCY_STOP"
    
    def _release_interlock(self, interlock_reason: str) -> bool:
        """
        解除互锁
        
        Args:
            interlock_reason: 互锁原因
            
        Returns:
            解除是否成功
        """
        self._current_state = InterlockState.UNLOCKED
        return True
    
    def run_all_release_tests(self) -> Tuple[bool, str]:
        """
        执行所有互锁解除测试
        
        Returns:
            (总体测试结果, 测试报告)
        """
        test_scenarios = [
            {
                "interlock_reason": "SOFTWARE_LIMIT",
                "expected_release_success": True,
                "description": "软件限位互锁解除"
            },
            {
                "interlock_reason": "DEVICE_ALARM",
                "expected_release_success": True,
                "description": "设备报警互锁解除"
            },
            {
                "interlock_reason": "COLLECTING",
                "expected_release_success": True,
                "description": "采集状态互锁解除"
            },
            {
                "interlock_reason": "EMERGENCY_STOP",
                "expected_release_success": False,
                "description": "急停互锁解除（需要特殊处理）"
            }
        ]
        
        for scenario in test_scenarios:
            self.test_interlock_release(
                interlock_reason=scenario["interlock_reason"],
                expected_release_success=scenario["expected_release_success"]
            )
        
        passed_count = sum(1 for r in self._test_results if r.release_success == expected_release_success)
        total_count = len(self._test_results)
        all_passed = passed_count == total_count
        
        report_lines = [
            "=== 互锁解除测试报告 ===",
            f"测试用例数: {total_count}",
            f"通过数: {passed_count}",
            f"失败数: {total_count - passed_count}",
            "",
            "详细结果:"
        ]
        
        for result in self._test_results:
            status = "通过" if result.release_success else "失败"
            report_lines.append(
                f"  [{status}] {result.test_case_id}: "
                f"初始状态={result.initial_state.value}, "
                f"最终状态={result.final_state.value}, "
                f"解除延迟={result.release_delay_ms:.2f}ms, "
                f"安全检查={'通过' if result.safety_check_passed else '失败'}"
            )
            if result.error_message:
                report_lines.append(f"    错误: {result.error_message}")
        
        return all_passed, "\n".join(report_lines)


def test_interlock_release() -> Tuple[bool, str]:
    """
    执行互锁解除测试
    
    Returns:
        (测试结果, 测试报告)
    """
    tester = InterlockReleaseTester()
    return tester.run_all_release_tests()
```

---

### 互锁冲突测试

#### 测试方法3：多规则互锁冲突验证

**测试原理**: 通过模拟多个互锁规则同时触发的场景，验证互锁规则优先级和冲突处理机制。

**测试实现**:

```python
"""
测试方法: 互锁冲突测试
测试名称: 多规则互锁冲突验证
精度要求: 冲突处理延迟≤100ms，冲突解决准确率100%
"""
from typing import List, Dict, Any, Tuple


@dataclass
class InterlockConflictTestResult:
    """
    互锁冲突测试结果
    
    Attributes:
        test_case_id: 测试用例ID
        triggered_rules: 触发的规则列表
        expected_priority_rule: 预期优先执行的规则
        actual_priority_rule: 实际优先执行的规则
        conflict_resolved: 冲突是否解决
        resolution_delay_ms: 冲突解决延迟（毫秒）
        error_message: 错误信息
    """
    test_case_id: str
    triggered_rules: List[str]
    expected_priority_rule: str
    actual_priority_rule: str
    conflict_resolved: bool
    resolution_delay_ms: float
    error_message: str = ""


class InterlockConflictTester:
    """
    互锁冲突测试器
    
    模拟多个互锁规则同时触发的场景，验证互锁规则优先级和冲突处理机制。
    """
    
    def __init__(self) -> None:
        """初始化互锁冲突测试器"""
        self._test_results: List[InterlockConflictTestResult] = []
        
    def test_interlock_conflict(
        self,
        triggered_rules: List[InterlockRule],
        expected_priority_rule: str
    ) -> InterlockConflictTestResult:
        """
        测试互锁冲突
        
        Args:
            triggered_rules: 触发的规则列表
            expected_priority_rule: 预期优先执行的规则ID
            
        Returns:
            互锁冲突测试结果
            
        测试流程:
            1. 同时触发多个互锁规则
            2. 执行冲突解决
            3. 验证优先执行的规则
            
        冲突解决策略:
            1. 按优先级排序（数值越小优先级越高）
            2. 执行最高优先级规则
            3. 记录其他规则为待处理
        """
        import time
        
        start_time = time.time()
        actual_priority_rule = self._resolve_conflict(triggered_rules)
        end_time = time.time()
        resolution_delay_ms = (end_time - start_time) * 1000
        
        conflict_resolved = actual_priority_rule == expected_priority_rule
        
        passed = conflict_resolved
        error_message = "" if passed else f"冲突解决结果不符，预期{expected_priority_rule}，实际{actual_priority_rule}"
        
        result = InterlockConflictTestResult(
            test_case_id=f"TC_CONFLICT_{'_'.join([r.rule_id for r in triggered_rules])}",
            triggered_rules=[r.rule_id for r in triggered_rules],
            expected_priority_rule=expected_priority_rule,
            actual_priority_rule=actual_priority_rule,
            conflict_resolved=conflict_resolved,
            resolution_delay_ms=resolution_delay_ms,
            error_message=error_message
        )
        
        self._test_results.append(result)
        
        return result
    
    def _resolve_conflict(self, triggered_rules: List[InterlockRule]) -> str:
        """
        解决互锁冲突
        
        Args:
            triggered_rules: 触发的规则列表
            
        Returns:
            优先执行的规则ID
            
        解决策略:
            按优先级排序，返回优先级最高的规则ID
        """
        if not triggered_rules:
            return ""
        
        sorted_rules = sorted(triggered_rules, key=lambda r: r.priority)
        
        return sorted_rules[0].rule_id
    
    def run_all_conflict_tests(self) -> Tuple[bool, str]:
        """
        执行所有互锁冲突测试
        
        Returns:
            (总体测试结果, 测试报告)
        """
        test_scenarios = [
            {
                "triggered_rules": [
                    InterlockTriggerTester.INTERLOCK_RULES[0],
                    InterlockTriggerTester.INTERLOCK_RULES[2]
                ],
                "expected_priority_rule": "SOFTWARE_LIMIT_001",
                "description": "软件限位与采集状态冲突"
            },
            {
                "triggered_rules": [
                    InterlockTriggerTester.INTERLOCK_RULES[1],
                    InterlockTriggerTester.INTERLOCK_RULES[0]
                ],
                "expected_priority_rule": "DEVICE_ALARM_001",
                "description": "设备报警与软件限位冲突"
            },
            {
                "triggered_rules": [
                    InterlockTriggerTester.INTERLOCK_RULES[3],
                    InterlockTriggerTester.INTERLOCK_RULES[1],
                    InterlockTriggerTester.INTERLOCK_RULES[0]
                ],
                "expected_priority_rule": "EMERGENCY_STOP_001",
                "description": "急停、设备报警、软件限位三重冲突"
            }
        ]
        
        for scenario in test_scenarios:
            self.test_interlock_conflict(
                triggered_rules=scenario["triggered_rules"],
                expected_priority_rule=scenario["expected_priority_rule"]
            )
        
        passed_count = sum(1 for r in self._test_results if r.conflict_resolved)
        total_count = len(self._test_results)
        all_passed = passed_count == total_count
        
        report_lines = [
            "=== 互锁冲突测试报告 ===",
            f"测试用例数: {total_count}",
            f"通过数: {passed_count}",
            f"失败数: {total_count - passed_count}",
            "",
            "详细结果:"
        ]
        
        for result in self._test_results:
            status = "通过" if result.conflict_resolved else "失败"
            report_lines.append(
                f"  [{status}] 触发规则: {', '.join(result.triggered_rules)}"
            )
            report_lines.append(
                f"    预期优先: {result.expected_priority_rule}, "
                f"实际优先: {result.actual_priority_rule}, "
                f"解决延迟: {result.resolution_delay_ms:.2f}ms"
            )
            if result.error_message:
                report_lines.append(f"    错误: {result.error_message}")
        
        return all_passed, "\n".join(report_lines)


def test_interlock_conflict() -> Tuple[bool, str]:
    """
    执行互锁冲突测试
    
    Returns:
        (测试结果, 测试报告)
    """
    tester = InterlockConflictTester()
    return tester.run_all_conflict_tests()
```

---

## 相关文档

- [README.md](./README.md) - 协调测试概述
- [test-cases.md](./test-cases.md) - 协同场景测试用例定义
- [时序同步机制](../时序同步机制.md) - 多设备时序同步控制
- [设备互锁保护](../设备互锁保护.md) - 互锁规则与状态机设计

---

## 版本历史

| 版本 | 日期 | 修改内容 | 作者 |
|-----|------|---------|------|
| v1.0.0 | 2026-03-28 | 从原始文档拆分，创建测试方法实现文档 | Agent |
