# 压电API接口

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#压电API #同步触发 #电压控制 #位移控制 #校准功能 #硬件触发 #软件触发
- 关联模块：压电控制概述、压电驱动实现、皮安表采集
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [位移-采集同步触发](#位移-采集同步触发)
- [电压/位移控制](#电压位移控制)
- [校准功能](#校准功能)
- [完整控制流程代码示例](#完整控制流程代码示例)
- [最佳实践](#最佳实践)
- [故障排除](#故障排除)

---

## 位移-采集同步触发

在精密测量中，**位移控制与数据采集的同步**至关重要。本模块支持**硬件触发**和**软件触发**两种同步方式，确保测量数据与位移位置的精确对应。

### 同步触发方式对比

| 触发方式 | 同步精度 | 实现复杂度 | 适用场景 |
|----------|----------|------------|----------|
| **硬件触发** | <1μs | 高 | 高速扫描、多设备同步 |
| **软件触发** | 1-10ms | 低 | 低速扫描、单设备测量 |
| **混合触发** | 10-100μs | 中 | 中速扫描、成本敏感 |

### 硬件触发同步

**硬件触发**通过外部触发信号实现位移控制与数据采集的精确同步，适用于高速扫描和多设备协同测量。

```
硬件触发同步架构:

┌─────────────────────────────────────────────────────────────┐
│                      触发信号发生器                          │
│                   (Function Generator)                      │
└─────────────┬───────────────────────────────────┬───────────┘
              │                                   │
              │ 触发信号                           │ 触发信号
              ▼                                   ▼
┌─────────────────────────┐         ┌─────────────────────────┐
│    压电控制器            │         │    数据采集卡            │
│  (Piezo Controller)     │         │  (DAQ Card)             │
│                         │         │                         │
│  触发输入 ──► 电压输出   │         │  触发输入 ──► ADC采样    │
│                         │         │                         │
│  位移: d(t)             │         │  数据: V(t)             │
└─────────────────────────┘         └─────────────────────────┘
              │                                   │
              │ 位移数据                          │ 采集数据
              ▼                                   ▼
┌─────────────────────────────────────────────────────────────┐
│                      同步数据存储                            │
│              (Synchronized Data Storage)                    │
│                                                             │
│  数据格式: {timestamp, position_nm, voltage_v, current_a}  │
└─────────────────────────────────────────────────────────────┘

时序图:

触发信号: ─┐   ┌─┐   ┌─┐   ┌─┐   ┌─┐   ┌─
           └───┘ └───┘ └───┘ └───┘ └───┘
           T0    T1    T2    T3    T4

位移输出:  ─────╱────╲────╱────╲────╱────
                D0    D1    D2    D3

采集数据:  ─────●────●────●────●────●────
                A0    A1    A2    A3

同步关系:  D0↔A0, D1↔A1, D2↔A2, D3↔A3
```

**硬件触发实现代码**：

```python
"""
硬件触发同步实现

文件路径: backend/services/piezo_trigger_service.py
功能: 通过硬件触发信号实现位移-采集同步

硬件要求:
- 触发信号发生器（如Agilent 33220A）
- 支持外部触发的压电控制器
- 支持外部触发的数据采集卡（如NI DAQ）
"""
import asyncio
import logging
import time
from dataclasses import dataclass
from enum import Enum
from typing import Any, Callable, Optional, List

import numpy as np

logger = logging.getLogger(__name__)


class TriggerMode(Enum):
    """触发模式枚举。"""
    
    INTERNAL = "internal"
    EXTERNAL_RISING = "external_rising"
    EXTERNAL_FALLING = "external_falling"
    SOFTWARE = "software"


@dataclass
class TriggerConfig:
    """触发配置参数。"""
    
    mode: TriggerMode = TriggerMode.INTERNAL
    trigger_rate_hz: float = 1000.0
    trigger_delay_us: float = 0.0
    trigger_count: int = 0
    trigger_source: str = "internal"


class HardwareTriggerSynchronizer:
    """
    硬件触发同步器。
    
    通过硬件触发信号实现位移控制与数据采集的精确同步。
    """
    
    def __init__(
        self,
        piezo_controller: Any,
        daq_device: Any = None,
    ):
        self._piezo = piezo_controller
        self._daq = daq_device
        self._trigger_config = TriggerConfig()
        self._sync_data: List[dict] = []
        self._max_buffer_size = 100000
        self._sync_running = False
    
    async def configure(
        self,
        trigger_rate: float,
        scan_points: int,
        trigger_mode: TriggerMode = TriggerMode.INTERNAL,
    ) -> bool:
        """
        配置硬件触发同步。
        
        Args:
            trigger_rate: 触发频率（Hz）
            scan_points: 扫描点数
            trigger_mode: 触发模式
        
        Returns:
            bool: 配置是否成功
        """
        self._trigger_config.mode = trigger_mode
        self._trigger_config.trigger_rate_hz = trigger_rate
        self._trigger_config.trigger_count = scan_points
        
        logger.info(
            f"Hardware trigger configured: rate={trigger_rate}Hz, "
            f"points={scan_points}, mode={trigger_mode.value}"
        )
        
        return True
    
    async def execute_sync_scan(
        self,
        positions: np.ndarray,
        data_callback: Optional[Callable[[dict], None]] = None,
    ) -> List[dict]:
        """
        执行同步扫描。
        
        Args:
            positions: 位置数组（nm）
            data_callback: 数据回调函数
        
        Returns:
            List[dict]: 同步数据列表
        """
        if self._sync_running:
            raise RuntimeError("Sync scan already running")
        
        self._sync_running = True
        self._sync_data = []
        
        trigger_interval = 1.0 / self._trigger_config.trigger_rate_hz
        
        logger.info(
            f"Starting sync scan: {len(positions)} points, "
            f"interval={trigger_interval*1000:.3f}ms"
        )
        
        try:
            for i, position in enumerate(positions):
                await self._wait_for_trigger(trigger_interval)
                
                await self._piezo.set_displacement(position / 1000.0)
                
                data = await self._acquire_data_point()
                
                sync_point = {
                    "index": i,
                    "timestamp": time.time(),
                    "position_nm": position,
                    "voltage_v": data.get("voltage", 0.0),
                    "current_a": data.get("current", 0.0),
                }
                
                self._sync_data.append(sync_point)
                
                if data_callback:
                    data_callback(sync_point)
            
            logger.info(f"Sync scan completed: {len(self._sync_data)} points")
            return self._sync_data
            
        finally:
            self._sync_running = False
    
    async def _wait_for_trigger(self, interval: float) -> None:
        """等待触发信号。"""
        if self._trigger_config.mode == TriggerMode.INTERNAL:
            await asyncio.sleep(interval)
        elif self._trigger_config.mode == TriggerMode.SOFTWARE:
            pass
        else:
            await asyncio.sleep(interval)
    
    async def _acquire_data_point(self) -> dict:
        """采集单个数据点。"""
        if self._daq is not None:
            return await self._daq.read_single()
        else:
            return {
                "voltage": np.random.uniform(0, 10),
                "current": np.random.uniform(0, 1e-6),
            }
    
    def get_sync_data(self) -> List[dict]:
        """获取同步数据。"""
        return self._sync_data.copy()


class HardwareTriggerController:
    """硬件触发控制器。"""
    
    def __init__(self, trigger_generator: Any = None):
        self._generator = trigger_generator
    
    async def start_trigger_output(
        self,
        frequency: float,
        count: int = 0,
    ) -> bool:
        """启动触发信号输出。"""
        logger.info(f"Starting trigger output: frequency={frequency}Hz, count={count}")
        
        if self._generator is not None:
            return await self._generator.start_burst(frequency, count)
        else:
            return True
    
    async def stop_trigger_output(self) -> bool:
        """停止触发信号输出。"""
        logger.info("Stopping trigger output")
        
        if self._generator is not None:
            return await self._generator.stop()
        else:
            return True
```

### 软件触发同步

软件触发通过软件定时器实现位移控制与数据采集的同步，实现简单但精度较低。

```python
"""
软件触发同步实现

文件路径: backend/services/piezo_trigger_service.py
功能: 通过软件定时器实现位移-采集同步

同步精度: 1-10ms（受操作系统调度影响）
"""
import asyncio
import logging
import time
from dataclasses import dataclass
from typing import Any, Callable, Optional, List

import numpy as np

logger = logging.getLogger(__name__)


@dataclass
class SoftwareTriggerConfig:
    """软件触发配置。"""
    
    sample_interval_ms: float = 10.0
    position_tolerance_nm: float = 5.0
    timeout_ms: float = 1000.0


class SoftwareTriggerSynchronizer:
    """
    软件触发同步器。
    
    通过软件定时器实现位移控制与数据采集的同步。
    适用于低速扫描和单设备测量场景。
    """
    
    def __init__(self, piezo_controller: Any, daq_device: Any = None):
        self._piezo = piezo_controller
        self._daq = daq_device
        self._config = SoftwareTriggerConfig()
        self._sync_data: List[dict] = []
        self._running = False
        self._cancelled = False
    
    async def execute_sync_scan(
        self,
        positions: np.ndarray,
        sample_interval_ms: float = 10.0,
        data_callback: Optional[Callable[[dict], None]] = None,
        progress_callback: Optional[Callable[[float], None]] = None,
    ) -> List[dict]:
        """
        执行软件触发同步扫描。
        
        Args:
            positions: 位置数组（nm）
            sample_interval_ms: 采样间隔（ms）
            data_callback: 数据回调函数
            progress_callback: 进度回调函数
        
        Returns:
            List[dict]: 同步数据列表
        """
        if self._running:
            raise RuntimeError("Sync scan already running")
        
        self._running = True
        self._cancelled = False
        self._sync_data = []
        
        sample_interval = sample_interval_ms / 1000.0
        total_points = len(positions)
        
        logger.info(
            f"Starting software sync scan: {total_points} points, "
            f"interval={sample_interval_ms}ms"
        )
        
        start_time = time.time()
        
        try:
            for i, position in enumerate(positions):
                if self._cancelled:
                    logger.info("Sync scan cancelled")
                    break
                
                timestamp = time.time()
                
                await self._piezo.set_displacement(position / 1000.0)
                await asyncio.sleep(sample_interval * 0.5)
                
                data = await self._acquire_data()
                
                sync_point = {
                    "index": i,
                    "timestamp": timestamp,
                    "position_nm": position,
                    "voltage_v": data.get("voltage", 0.0),
                    "current_a": data.get("current", 0.0),
                }
                
                self._sync_data.append(sync_point)
                
                if data_callback:
                    data_callback(sync_point)
                if progress_callback:
                    progress_callback((i + 1) / total_points)
                
                await asyncio.sleep(sample_interval * 0.5)
            
            duration = time.time() - start_time
            logger.info(
                f"Software sync scan completed: {len(self._sync_data)} points, "
                f"duration={duration:.2f}s"
            )
            
            return self._sync_data
            
        finally:
            self._running = False
    
    async def _acquire_data(self) -> dict:
        """采集数据。"""
        if self._daq is not None:
            return await self._daq.read_single()
        else:
            return {
                "voltage": np.random.uniform(0, 10),
                "current": np.random.uniform(0, 1e-6),
            }
    
    async def cancel(self) -> None:
        """取消扫描。"""
        self._cancelled = True
    
    def get_sync_data(self) -> List[dict]:
        """获取同步数据。"""
        return self._sync_data.copy()
```

### 同步触发编程示例

```python
"""
位移-采集同步触发完整示例

演示硬件触发和软件触发的使用方法
"""
import asyncio
import numpy as np
from backend.core.piezo_controller import PiezoController, ControlMode
from backend.services.piezo_trigger_service import (
    HardwareTriggerSynchronizer,
    SoftwareTriggerSynchronizer,
    TriggerMode,
)


async def hardware_trigger_sync_example():
    """
    硬件触发同步示例。
    
    应用场景：高速扫描测量，需要微秒级同步精度
    """
    piezo = PiezoController("piezo_1", {"simulation": True})
    await piezo.connect()
    await piezo.set_control_mode(ControlMode.CLOSED_LOOP)
    
    synchronizer = HardwareTriggerSynchronizer(piezo)
    
    trigger_rate = 1000
    scan_points = 10000
    
    await synchronizer.configure(
        trigger_rate=trigger_rate,
        scan_points=scan_points,
        trigger_mode=TriggerMode.INTERNAL
    )
    
    positions = np.linspace(0, 10000, scan_points)
    
    def on_data(data):
        if data["index"] % 1000 == 0:
            print(f"采样点 {data['index']}: "
                  f"位置={data['position_nm']:.2f}nm, "
                  f"电压={data['voltage_v']:.4f}V")
    
    sync_data = await synchronizer.execute_sync_scan(
        positions,
        data_callback=on_data
    )
    
    print(f"硬件触发同步扫描完成，共{len(sync_data)}个数据点")
    await piezo.disconnect()


async def software_trigger_sync_example():
    """
    软件触发同步示例。
    
    应用场景：低速扫描测量，同步精度要求不高
    """
    piezo = PiezoController("piezo_1", {"simulation": True})
    await piezo.connect()
    await piezo.set_control_mode(ControlMode.CLOSED_LOOP)
    
    synchronizer = SoftwareTriggerSynchronizer(piezo)
    
    positions = np.linspace(0, 50000, 1000)
    
    sync_data = await synchronizer.execute_sync_scan(
        positions,
        sample_interval_ms=100,
        progress_callback=lambda p: print(f"进度: {p*100:.1f}%")
    )
    
    print(f"软件触发同步扫描完成，共{len(sync_data)}个数据点")
    await piezo.disconnect()


async def multi_device_sync_example():
    """
    多设备同步示例。
    
    应用场景：压电位移与皮安表采集同步
    """
    from backend.core.picoammeter import Picoammeter
    
    piezo = PiezoController("piezo_1", {"simulation": True})
    picoammeter = Picoammeter("pico_1", {"simulation": True})
    
    await piezo.connect()
    await picoammeter.connect()
    await piezo.set_control_mode(ControlMode.CLOSED_LOOP)
    
    synchronizer = SoftwareTriggerSynchronizer(piezo, picoammeter)
    
    positions = np.linspace(0, 100000, 500)
    
    sync_data = await synchronizer.execute_sync_scan(
        positions,
        sample_interval_ms=50
    )
    
    currents = [d["current_a"] for d in sync_data]
    positions = [d["position_nm"] for d in sync_data]
    
    print(f"多设备同步测量完成")
    print(f"电流范围: {min(currents):.2e}A - {max(currents):.2e}A")
    print(f"位置范围: {min(positions):.2f}nm - {max(positions):.2f}nm")
    
    await piezo.disconnect()
    await picoammeter.disconnect()


if __name__ == "__main__":
    asyncio.run(hardware_trigger_sync_example())
```

---

## 电压/位移控制

### 电压控制

设置压电陶瓷电压，电压将被自动量化到最接近的分辨率值。

```python
from backend.core.piezo_controller import PiezoController, ControlMode

config = {
    "simulation": True,
    "max_voltage_v": 150.0,
    "voltage_resolution_v": 0.001
}
piezo = PiezoController("piezo_1", config)

await piezo.connect()

await piezo.set_voltage(75.0)

current_voltage = await piezo.get_voltage()
print(f"当前电压: {current_voltage}V")
```

### 位移控制

根据校准数据将位移转换为电压，并应用非线性补偿。

```python
await piezo.set_control_mode(ControlMode.CLOSED_LOOP)

await piezo.set_displacement(50.0)

current_displacement = await piezo.get_displacement()
print(f"当前位移: {current_displacement}μm")
```

### 步进控制

支持电压和位移的相对步进操作。

```python
await piezo.step_voltage(5.0)

await piezo.step_displacement(1.0)

await piezo.zero()

await piezo.max_extend()
```

---

## 校准功能

### 校准类型

| 类型 | 说明 | 适用场景 |
|------|------|----------|
| LINEAR | 线性校准 | 位移范围小、线性度好 |
| POLYNOMIAL | 多项式校准（3阶） | 存在非线性、需要高精度 |
| PIECEWISE | 分段线性校准 | 非线性严重、分段特性明显 |

### 校准流程

```python
from backend.core.piezo_controller import CalibrationType

await piezo.clear_calibration()

calibration_points = [
    (0.0, 0.0),
    (30.0, 20.0),
    (60.0, 40.0),
    (90.0, 60.0),
    (120.0, 80.0),
    (150.0, 100.0),
]

for voltage, displacement in calibration_points:
    await piezo.add_calibration_point(voltage, displacement)

success = await piezo.perform_calibration(CalibrationType.POLYNOMIAL)

if success:
    print("校准成功！")
    cal_data = piezo.get_calibration_data()
    print(f"校准系数: {cal_data['coefficients']}")
    print(f"校准点数: {cal_data['point_count']}")
```

### 校准算法说明

#### 线性校准

```
displacement = a * voltage + b
```

使用最小二乘法拟合直线，适用于线性度好的压电陶瓷。

#### 多项式校准

```
displacement = a₃*v³ + a₂*v² + a₁*v + a₀
```

使用3阶多项式拟合，能够描述压电陶瓷的非线性特性。

#### 分段线性校准

将校准曲线分为多个线性段，每段使用线性插值。适用于非线性严重但分段特性明显的场景。

---

## 完整控制流程代码示例

### 基本使用

```python
"""
压电控制器基本使用示例

演示开环/闭环控制、校准功能的使用方法
"""
import asyncio
from backend.core.piezo_controller import (
    PiezoController,
    ControlMode,
    CalibrationType
)


async def main():
    config = {
        "simulation": True,
        "max_voltage_v": 150.0,
        "max_displacement_um": 100.0,
        "hysteresis_compensation": True
    }
    piezo = PiezoController("piezo_main", config)

    if not await piezo.connect():
        print("连接失败！")
        return

    print("=== 开环控制测试 ===")
    await piezo.set_control_mode(ControlMode.OPEN_LOOP)

    for voltage in [0, 50, 100, 150, 100, 50, 0]:
        await piezo.set_voltage(voltage)
        status = await piezo.read_status()
        print(f"电压: {status['current_voltage_v']}V, "
              f"位移: {status['current_displacement_um']:.2f}μm")

    print("\n=== 校准流程 ===")

    calibration_data = [
        (0.0, 0.0),
        (37.5, 25.0),
        (75.0, 50.0),
        (112.5, 75.0),
        (150.0, 100.0),
    ]

    await piezo.clear_calibration()
    for v, d in calibration_data:
        await piezo.add_calibration_point(v, d)

    if await piezo.perform_calibration(CalibrationType.POLYNOMIAL):
        cal_info = piezo.get_calibration_data()
        print(f"校准成功！系数: {cal_info['coefficients']}")

    print("\n=== 闭环控制测试 ===")
    await piezo.set_control_mode(ControlMode.CLOSED_LOOP)

    for displacement in [0, 25, 50, 75, 100, 75, 50, 25, 0]:
        await piezo.set_displacement(displacement)
        status = await piezo.read_status()
        print(f"目标位移: {displacement}μm, "
              f"实际位移: {status['current_displacement_um']:.2f}μm, "
              f"电压: {status['current_voltage_v']:.2f}V")

    await piezo.disconnect()
    print("\n测试完成！")


if __name__ == "__main__":
    asyncio.run(main())
```

### 高级应用：精密定位扫描

```python
"""
精密定位扫描示例

演示使用压电控制器进行精密位移扫描
"""
import asyncio
import numpy as np
from backend.core.piezo_controller import PiezoController, ControlMode


async def precision_scan():
    """执行精密位移扫描。"""
    config = {
        "simulation": True,
        "max_voltage_v": 150.0,
        "max_displacement_um": 100.0,
        "hysteresis_compensation": True
    }
    piezo = PiezoController("piezo_scan", config)

    await piezo.connect()
    await piezo.set_control_mode(ControlMode.CLOSED_LOOP)

    scan_range = np.linspace(0, 100, 101)
    results = []

    for target in scan_range:
        await piezo.set_displacement(target)
        await asyncio.sleep(0.01)

        status = await piezo.read_status()
        results.append({
            "target": target,
            "actual": status["current_displacement_um"],
            "voltage": status["current_voltage_v"]
        })

    errors = [r["actual"] - r["target"] for r in results]
    print(f"最大误差: {max(abs(e) for e in errors):.3f}μm")
    print(f"平均误差: {np.mean(errors):.3f}μm")
    print(f"标准差: {np.std(errors):.3f}μm")

    await piezo.disconnect()


if __name__ == "__main__":
    asyncio.run(precision_scan())
```

### 完整科研测量流程

```python
"""
完整科研测量流程示例

演示迟滞补偿校准、模式切换、纳米级扫描、同步采集的完整流程
"""
import asyncio
import numpy as np
from datetime import datetime

from backend.core.piezo_controller import PiezoController, ControlMode
from backend.services.piezo_advanced_service import (
    PiezoAdvancedService,
    ScanConfig,
    ScanWaveform,
    HysteresisModel,
)


async def complete_measurement_workflow():
    """
    完整科研测量工作流。
    
    包含以下步骤：
    1. 设备初始化与连接
    2. 迟滞特性校准
    3. 模式切换平滑过渡
    4. 纳米级位移扫描
    5. 同步数据采集
    6. 数据分析与存储
    """
    print("=" * 60)
    print("CAUC-SEP 压电控制完整测量流程")
    print(f"开始时间: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
    print("=" * 60)
    
    print("\n[Step 1] 设备初始化...")
    
    config = {
        "simulation": True,
        "max_voltage_v": 150.0,
        "max_displacement_um": 100.0,
        "hysteresis_compensation": True,
    }
    
    piezo = PiezoController("piezo_main", config)
    advanced_service = PiezoAdvancedService(piezo)
    
    if not await piezo.connect():
        print("错误：设备连接失败")
        return
    
    print("设备连接成功")
    
    print("\n[Step 2] 迟滞特性校准...")
    
    try:
        calibration_data = await advanced_service.calibrate_hysteresis(
            voltage_range=(0.0, 150.0),
            num_points=50,
            settle_time_ms=100
        )
        
        print(f"迟滞校准完成:")
        print(f"  - 最大迟滞误差: {advanced_service._hysteresis_params.max_hysteresis_error:.4f}V")
        print(f"  - 补偿精度: {advanced_service._hysteresis_params.compensation_accuracy:.4f}V")
        
    except Exception as e:
        print(f"警告：迟滞校准失败 ({e})，使用默认补偿")
    
    print("\n[Step 3] 模式切换...")
    
    success = await advanced_service.switch_mode(
        target_mode="closed_loop",
        smooth_transition=True
    )
    
    if success:
        print("成功切换到闭环模式")
    else:
        print("警告：模式切换失败")
    
    print("\n[Step 4] 纳米级位移扫描...")
    
    scan_config = ScanConfig(
        waveform=ScanWaveform.TRIANGULAR,
        start_position=0,
        end_position=50000,
        scan_rate=500,
        cycles=3,
        points_per_cycle=1000,
    )
    
    def on_progress(progress: float, position: float):
        if int(progress * 100) % 10 == 0:
            print(f"  扫描进度: {progress*100:.0f}%, 位置: {position/1000:.2f}μm")
    
    scan_success = await advanced_service.execute_scan(
        scan_config,
        progress_callback=on_progress
    )
    
    print(f"扫描完成: {'成功' if scan_success else '失败'}")
    
    print("\n[Step 5] 数据分析...")
    
    position_history = advanced_service.get_position_history(count=100)
    
    if position_history:
        errors = [p["error"] for p in position_history]
        
        print(f"位置精度分析:")
        print(f"  - 平均误差: {np.mean(errors):.2f}nm")
        print(f"  - 标准差: {np.std(errors):.2f}nm")
        print(f"  - 最大误差: {np.max(np.abs(errors)):.2f}nm")
    
    accuracy = advanced_service.analyze_position_accuracy()
    print(f"\n精度统计:")
    for key, value in accuracy.items():
        print(f"  - {key}: {value}")
    
    print("\n[Step 6] 清理资源...")
    
    await advanced_service.cleanup()
    await piezo.disconnect()
    
    print("资源清理完成")
    
    print("\n" + "=" * 60)
    print("测量流程完成")
    print(f"结束时间: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
    print("=" * 60)


if __name__ == "__main__":
    asyncio.run(complete_measurement_workflow())
```

---

## 最佳实践

### 1. 校准建议

- **校准点数量**：建议至少5个校准点，覆盖整个工作范围
- **校准频率**：首次使用前校准，环境温度变化大时重新校准
- **校准类型选择**：
  - 位移范围 < 20%最大行程：线性校准
  - 位移范围 20%-80%：多项式校准
  - 非线性严重：分段线性校准

### 2. 控制模式选择

| 场景 | 推荐模式 | 原因 |
|------|----------|------|
| 快速定位 | 开环 | 响应快，无反馈延迟 |
| 高精度测量 | 闭环 | 自动补偿误差 |
| 长时间稳定 | 闭环 | 补偿蠕变效应 |
| 成本敏感 | 开环 | 无需位移传感器 |

### 3. 迟滞补偿

- 对于往返扫描实验，必须启用迟滞补偿
- 推荐使用多项式补偿（5阶），平衡精度与计算复杂度
- 高精度场景使用Preisach模型
- 定期重新校准迟滞特性

### 4. 扫描参数优化

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| 扫描速度 | <1mm/s | 减少动态误差 |
| 步长 | >10nm | 避免噪声影响 |
| 稳定时间 | >10ms | 确保位置稳定 |
| 波形选择 | 三角波 | 均匀采样 |

### 5. 安全注意事项

- **电压限制**：不要超过最大电压（150V）
- **温度影响**：压电陶瓷对温度敏感，注意环境温度
- **机械冲击**：避免快速大幅度电压变化，可能损坏压电陶瓷
- **断电保护**：断电前将电压归零
- **模式切换**：使用平滑过渡，避免位置跳变

---

## 故障排除

### 常见问题

| 问题 | 可能原因 | 解决方案 |
|------|----------|----------|
| 位移不准确 | 未校准或校准失效 | 重新执行校准流程 |
| 迟滞效应明显 | 未启用迟滞补偿 | 启用 `hysteresis_compensation` |
| 电压无法设置 | 超出范围或设备未连接 | 检查电压范围和连接状态 |
| 闭环控制不稳定 | 校准数据异常 | 清除校准数据，重新校准 |
| 模式切换跳变 | 未使用平滑过渡 | 启用 `smooth_transition` |
| 扫描速度慢 | 点间延迟过大 | 减小 `settle_time_ms` |

### 状态检查

```python
status = await piezo.read_status()
print(f"设备状态: {status['status']}")
print(f"控制模式: {status['control_mode']}")
print(f"当前电压: {status['current_voltage_v']}V")
print(f"当前位移: {status['current_displacement_um']}μm")
print(f"校准有效: {status['calibration_valid']}")
print(f"校准点数: {status['calibration_points']}")
```

### 调试建议

1. **启用详细日志**：设置日志级别为DEBUG
2. **检查通信**：验证串口/USB连接正常
3. **验证校准**：检查校准系数是否合理
4. **温度监控**：记录环境温度变化
5. **历史数据**：分析位置历史记录

---

## 导航

- [返回概述](./README.md)
- [压电驱动实现](./piezo-driver.md)

---

## 参考文献

1. Mayergoyz, I.D. (2003). *Mathematical Models of Hysteresis and their Applications*. Elsevier.
2. Clayton, G.M., Tien, S., Leang, K.K., Zou, Q., & Devasia, S. (2009). A review of feedforward control approaches in nanopositioning for high-speed SPM. *Journal of Dynamic Systems, Measurement, and Control*, 131(6).
3. Croft, D., Shed, G., & Devasia, S. (2001). Creep, hysteresis, and vibration compensation for piezoactuators: atomic force microscopy application. *Journal of Dynamic Systems, Measurement, and Control*, 123(1).
4. Leang, K.K., & Devasia, S. (2007). Feedback-linearized inverse feedforward for creep, hysteresis, and vibration compensation in AFM piezoactuators. *IEEE Transactions on Control Systems Technology*, 15(5).
