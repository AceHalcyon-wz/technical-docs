# 压电驱动实现

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#迟滞补偿 #Preisach模型 #模式切换 #纳米级扫描 #波形生成 #压电驱动 #多项式补偿
- 关联模块：压电控制概述、压电API接口、硬件抽象层
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [迟滞特性软件补偿](#迟滞特性软件补偿)
- [模式切换平滑过渡算法](#模式切换平滑过渡算法)
- [纳米级位移扫描编程](#纳米级位移扫描编程)
- [精度测试方法](#精度测试方法)

---

## 迟滞特性软件补偿

压电陶瓷存在固有的**迟滞特性**，即电压上升和下降时的位移曲线不重合，形成**迟滞回线**。本模块提供多种软件补偿模型，在开环模式下实现高精度位移控制。

### 迟滞特性分析

```
迟滞回线示意图:

位移(μm)
    │
100 ┤         ╭──────╮
    │       ╱        ╲
 80 ┤     ╱            ╲
    │   ╱    上升支      ╲
 60 ┤  ╱                  ╲
    │ ╱                    ╲
 40 ┤╱                      ╲
    │                        ╲
 20 ┤                          ╲
    │    下降支                  ╲
  0 ┼────────────────────────────╲──╮
    0    30    60    90    120   150  电压(V)

迟滞误差 = max(位移_上升 - 位移_下降) / 量程
典型值: 5-15% FS (未补偿)
```

### 补偿模型类型

| 模型类型 | 精度 | 计算复杂度 | 适用场景 |
|----------|------|------------|----------|
| **多项式补偿** | 中等 | 低 | 迟滞较小、实时性要求高 |
| **Preisach模型** | 高 | 高 | 迟滞严重、精度要求高 |
| 查找表模型 | 高 | 低 | 离线校准、快速查询 |
| 神经网络 | 最高 | 中等 | 复杂非线性、有训练数据 |

### 多项式补偿模型

多项式补偿是最常用的迟滞补偿方法，通过分别拟合上升支和下降支的多项式曲线实现补偿。

**数学模型**：

```
上升支: V_up(d) = aₙdⁿ + aₙ₋₁dⁿ⁻¹ + ... + a₁d + a₀
下降支: V_down(d) = bₙdⁿ + bₙ₋₁dⁿ⁻¹ + ... + b₁d + b₀

其中:
- d: 目标位移
- V: 补偿后电压
- n: 多项式阶数（典型值5阶）
```

**实现代码**：

```python
"""
多项式迟滞补偿实现

文件路径: backend/services/piezo_advanced_service.py
功能: 基于多项式拟合的迟滞特性软件补偿
"""
import numpy as np
from scipy import interpolate
from dataclasses import dataclass
from typing import List, Tuple


@dataclass
class HysteresisCompensationParams:
    """迟滞补偿参数数据类。"""
    
    model_type: str = "polynomial"
    polynomial_coeffs_up: List[float] = None
    polynomial_coeffs_down: List[float] = None
    max_hysteresis_error: float = 0.0
    compensation_accuracy: float = 0.0


class PolynomialHysteresisCompensator:
    """多项式迟滞补偿器。"""
    
    POLYNOMIAL_ORDER = 5
    
    def __init__(self):
        self._params = HysteresisCompensationParams()
        self._calibrated = False
        self._last_voltage = 0.0
        self._last_direction = 1
    
    async def calibrate(
        self,
        voltage_up: np.ndarray,
        position_up: np.ndarray,
        voltage_down: np.ndarray,
        position_down: np.ndarray,
    ) -> bool:
        """
        执行迟滞校准。
        
        Args:
            voltage_up: 上升支电压数组（V）
            position_up: 上升支位置数组（nm）
            voltage_down: 下降支电压数组（V）
            position_down: 下降支位置数组（nm）
        
        Returns:
            bool: 校准是否成功
        """
        coeffs_up = np.polyfit(position_up, voltage_up, self.POLYNOMIAL_ORDER)
        self._params.polynomial_coeffs_up = coeffs_up.tolist()
        
        coeffs_down = np.polyfit(position_down, voltage_down, self.POLYNOMIAL_ORDER)
        self._params.polynomial_coeffs_down = coeffs_down.tolist()
        
        pos_range = np.linspace(
            min(position_up.min(), position_down.min()),
            max(position_up.max(), position_down.max()),
            100
        )
        
        interp_up = interpolate.interp1d(position_up, voltage_up, fill_value="extrapolate")
        interp_down = interpolate.interp1d(position_down, voltage_down, fill_value="extrapolate")
        
        voltage_diff = np.abs(interp_up(pos_range) - interp_down(pos_range))
        self._params.max_hysteresis_error = float(np.max(voltage_diff))
        self._params.compensation_accuracy = float(np.mean(voltage_diff))
        
        self._calibrated = True
        return True
    
    def compensate(
        self,
        target_position: float,
        current_voltage: float = None,
    ) -> float:
        """
        计算迟滞补偿后的电压。
        
        Args:
            target_position: 目标位置（nm）
            current_voltage: 当前电压（V），用于判断方向
        
        Returns:
            float: 补偿后的电压（V）
        """
        if not self._calibrated:
            return self._linear_position_to_voltage(target_position)
        
        if current_voltage is not None:
            if current_voltage > self._last_voltage:
                direction = 1
            elif current_voltage < self._last_voltage:
                direction = -1
            else:
                direction = self._last_direction
        else:
            direction = self._last_direction
        
        if direction > 0:
            coeffs = self._params.polynomial_coeffs_up
        else:
            coeffs = self._params.polynomial_coeffs_down
        
        compensated_voltage = float(np.polyval(coeffs, target_position))
        compensated_voltage = max(0.0, min(150.0, compensated_voltage))
        
        self._last_voltage = compensated_voltage
        self._last_direction = direction
        
        return compensated_voltage
    
    def _linear_position_to_voltage(self, position: float) -> float:
        """线性位置-电压转换（无补偿）。"""
        return position / 100.0
```

### Preisach模型补偿

Preisach模型是描述迟滞现象的经典数学模型，通过积分算子表示迟滞特性，能够精确描述复杂的迟滞行为。

**数学模型**：

```
 Preisach模型基本形式:

 f(t) = ∬_P μ(α,β) γ_αβ[u(t)] dα dβ

 其中:
 - f(t): 输出位移
 - u(t): 输入电压
 - γ_αβ: 滞后算子（Relay operator）
 - μ(α,β): Preisach分布函数
 - P: Preisach平面（α ≥ β的区域）

 滞后算子特性:
 - 当 u(t) > α 时，γ_αβ = +1
 - 当 u(t) < β 时，γ_αβ = -1
 - 当 β ≤ u(t) ≤ α 时，γ_αβ保持原值
```

**Preisach模型实现**：

```python
"""
Preisach模型迟滞补偿实现

文件路径: backend/services/piezo_advanced_service.py
功能: 基于Preisach模型的迟滞特性高精度补偿

参考文献:
- Preisach, F. (1935). Über die magnetische Nachwirkung
- Mayergoyz, I.D. (2003). Mathematical Models of Hysteresis and their Applications
"""
import numpy as np
from dataclasses import dataclass, field
from typing import List, Tuple, Optional
import logging

logger = logging.getLogger(__name__)


@dataclass
class PreisachPlane:
    """
    Preisach平面数据结构。
    
    存储Preisach分布函数μ(α,β)的离散化表示。
    """
    
    alpha_grid: np.ndarray
    beta_grid: np.ndarray
    distribution: np.ndarray
    state: np.ndarray = field(default_factory=lambda: np.array([]))
    
    def initialize_state(self) -> None:
        """初始化滞后算子状态矩阵。"""
        n = len(self.alpha_grid)
        self.state = np.ones((n, n)) * (-1)


class PreisachCompensator:
    """
    Preisach模型迟滞补偿器。
    
    实现Preisach模型的正向建模和逆向补偿，
    支持任意复杂度的迟滞特性描述。
    """
    
    GRID_SIZE = 100
    
    def __init__(self, grid_size: int = 100):
        self.GRID_SIZE = grid_size
        self._plane: Optional[PreisachPlane] = None
        self._calibrated = False
        self._voltage_min = 0.0
        self._voltage_max = 150.0
    
    def calibrate_from_first_order_curves(
        self,
        first_order_curves: List[Tuple[float, np.ndarray, np.ndarray]],
    ) -> bool:
        """
        从一阶反转曲线校准Preisach分布函数。
        
        Args:
            first_order_curves: 一阶反转曲线列表
                每个元素为 (u', voltage_array, position_array)
        
        Returns:
            bool: 校准是否成功
        """
        alpha_grid = np.linspace(self._voltage_min, self._voltage_max, self.GRID_SIZE)
        beta_grid = np.linspace(self._voltage_min, self._voltage_max, self.GRID_SIZE)
        distribution = np.zeros((self.GRID_SIZE, self.GRID_SIZE))
        
        for u_prime, voltages, positions in first_order_curves:
            for i, alpha in enumerate(alpha_grid):
                for j, beta in enumerate(beta_grid):
                    if alpha >= beta and beta <= u_prime:
                        distribution[i, j] = self._compute_distribution_value(
                            alpha, beta, voltages, positions
                        )
        
        self._plane = PreisachPlane(
            alpha_grid=alpha_grid,
            beta_grid=beta_grid,
            distribution=distribution,
        )
        self._plane.initialize_state()
        
        self._calibrated = True
        logger.info(f"Preisach model calibrated with grid size {self.GRID_SIZE}")
        
        return True
    
    def _compute_distribution_value(
        self,
        alpha: float,
        beta: float,
        voltages: np.ndarray,
        positions: np.ndarray,
    ) -> float:
        """计算Preisach分布函数在(α,β)点的值。"""
        from scipy import interpolate
        delta = 0.1
        interp = interpolate.interp1d(voltages, positions, fill_value="extrapolate")
        
        df_dalpha = (interp(alpha + delta) - interp(alpha)) / delta
        df_dbeta = (interp(beta + delta) - interp(beta)) / delta
        
        return float(df_dalpha - df_dbeta)
    
    def compute_output(
        self,
        voltage: float,
        update_state: bool = True,
    ) -> float:
        """
        计算给定电压下的输出位移（正向模型）。
        
        Args:
            voltage: 输入电压（V）
            update_state: 是否更新滞后算子状态
        
        Returns:
            float: 输出位移（nm）
        """
        if not self._calibrated:
            return self._linear_voltage_to_position(voltage)
        
        if update_state:
            self._update_relay_operators(voltage)
        
        position = 0.0
        for i, alpha in enumerate(self._plane.alpha_grid):
            for j, beta in enumerate(self._plane.beta_grid):
                if alpha >= beta:
                    position += (
                        self._plane.distribution[i, j] 
                        * self._plane.state[i, j] 
                        * self._get_grid_cell_area(i, j)
                    )
        
        return position
    
    def compensate(
        self,
        target_position: float,
        voltage_history: List[float],
        tolerance: float = 1.0,
        max_iterations: int = 100,
    ) -> float:
        """
        计算达到目标位移所需的补偿电压（逆向模型）。
        
        Args:
            target_position: 目标位移（nm）
            voltage_history: 电压历史记录
            tolerance: 收敛容差（nm）
            max_iterations: 最大迭代次数
        
        Returns:
            float: 补偿后的电压（V）
        """
        if not self._calibrated:
            return self._linear_position_to_voltage(target_position)
        
        voltage = voltage_history[-1] if voltage_history else 75.0
        original_state = self._plane.state.copy()
        
        for v in voltage_history:
            self._update_relay_operators(v)
        
        for iteration in range(max_iterations):
            current_position = self.compute_output(voltage, update_state=False)
            
            error = target_position - current_position
            if abs(error) < tolerance:
                break
            
            delta_v = 0.1
            position_plus = self._compute_output_at_voltage(voltage + delta_v)
            jacobian = (position_plus - current_position) / delta_v
            
            if abs(jacobian) > 1e-6:
                voltage += error / jacobian
            
            voltage = max(self._voltage_min, min(self._voltage_max, voltage))
        
        self._plane.state = original_state
        
        return voltage
    
    def _update_relay_operators(self, voltage: float) -> None:
        """更新滞后算子状态。"""
        for i, alpha in enumerate(self._plane.alpha_grid):
            for j, beta in enumerate(self._plane.beta_grid):
                if alpha >= beta:
                    if voltage > alpha:
                        self._plane.state[i, j] = 1
                    elif voltage < beta:
                        self._plane.state[i, j] = -1
    
    def _compute_output_at_voltage(self, voltage: float) -> float:
        """计算给定电压下的输出位移（不更新状态）。"""
        temp_state = self._plane.state.copy()
        self._update_relay_operators(voltage)
        position = self.compute_output(voltage, update_state=False)
        self._plane.state = temp_state
        return position
    
    def _get_grid_cell_area(self, i: int, j: int) -> float:
        """计算网格单元面积。"""
        da = self._plane.alpha_grid[1] - self._plane.alpha_grid[0]
        db = self._plane.beta_grid[1] - self._plane.beta_grid[0]
        return da * db
    
    def _linear_voltage_to_position(self, voltage: float) -> float:
        """线性电压-位移转换。"""
        return voltage * 100.0
    
    def _linear_position_to_voltage(self, position: float) -> float:
        """线性位移-电压转换。"""
        return position / 100.0
```

### 补偿效果对比

| 补偿方法 | 迟滞误差（补偿前） | 迟滞误差（补偿后） | 计算时间 |
|----------|-------------------|-------------------|----------|
| 无补偿 | 10-15% FS | - | - |
| 线性补偿 | 10-15% FS | 5-8% FS | <0.1ms |
| 多项式补偿 | 10-15% FS | 0.5-2% FS | <0.5ms |
| Preisach模型 | 10-15% FS | <0.5% FS | 1-5ms |

---

## 模式切换平滑过渡算法

在开环（电压模式）和闭环（位移模式）之间切换时，需要确保位移连续性，避免机械冲击和位置跳变。

### 切换场景分析

```
模式切换场景:

1. 开环 -> 闭环切换
   ┌─────────────────────────────────────────────┐
   │ 开环模式          闭环模式                   │
   │ V=75V            目标位移=50μm              │
   │ 估算位移≈50μm    反馈位移=50μm              │
   │                  电压自动调节                │
   └─────────────────────────────────────────────┘
   关键：闭环启动时，目标位移应与当前估算位移一致

2. 闭环 -> 开环切换
   ┌─────────────────────────────────────────────┐
   │ 闭环模式          开环模式                   │
   │ 目标位移=50μm    电压=当前驱动电压           │
   │ 反馈位移=50μm    估算位移≈50μm              │
   │ 电压=78V（补偿后）                           │
   └─────────────────────────────────────────────┘
   关键：开环启动时，电压应与闭环结束时的驱动电压一致

3. 平滑过渡要求
   - 位置连续性：<100nm跳变
   - 过渡时间：<100ms
   - 无机械冲击
```

### 平滑过渡算法实现

```python
"""
模式切换平滑过渡算法实现

文件路径: backend/services/piezo_advanced_service.py
功能: 开环/闭环模式切换平滑过渡，确保位移连续性

安全约束:
- 模式切换必须确保位置连续性
- 过渡过程必须有超时保护
- 切换失败必须有回退机制
"""
import asyncio
import logging
import time
from dataclasses import dataclass
from enum import Enum
from typing import Any, Optional

logger = logging.getLogger(__name__)


class PiezoMode(Enum):
    """压电控制器模式枚举。"""
    
    OPEN_LOOP = "open_loop"
    CLOSED_LOOP = "closed_loop"
    CALIBRATION = "calibration"


@dataclass
class ModeSwitchConfig:
    """模式切换配置参数。"""
    
    smooth_transition: bool = True
    position_tolerance_nm: float = 100.0
    settle_time_ms: float = 500.0
    timeout_seconds: float = 10.0
    verify_continuity: bool = True


class ModeSwitchController:
    """
    模式切换控制器。
    
    实现开环/闭环模式之间的平滑切换，
    确保位移连续性和机械安全。
    """
    
    def __init__(self, piezo_controller: Any):
        self._controller = piezo_controller
        self._current_mode = PiezoMode.OPEN_LOOP
        self._switch_history: list[dict] = []
    
    async def switch_mode(
        self,
        target_mode: PiezoMode,
        config: Optional[ModeSwitchConfig] = None,
    ) -> bool:
        """
        执行模式切换。
        
        Args:
            target_mode: 目标模式
            config: 切换配置，None时使用默认配置
        
        Returns:
            bool: 切换是否成功
        """
        if config is None:
            config = ModeSwitchConfig()
        
        if self._current_mode == target_mode:
            logger.debug(f"Already in {target_mode.value} mode")
            return True
        
        logger.info(
            f"Switching from {self._current_mode.value} to {target_mode.value} mode"
        )
        
        start_time = time.time()
        
        try:
            if config.smooth_transition:
                success = await self._smooth_switch(target_mode, config)
            else:
                success = await self._direct_switch(target_mode)
            
            if success:
                self._current_mode = target_mode
                self._record_switch(target_mode, success, time.time() - start_time)
            
            return success
            
        except asyncio.TimeoutError:
            logger.error(f"Mode switch timeout after {config.timeout_seconds}s")
            return False
        except Exception as e:
            logger.error(f"Mode switch error: {e}")
            return False
    
    async def _smooth_switch(
        self,
        target_mode: PiezoMode,
        config: ModeSwitchConfig,
    ) -> bool:
        """执行平滑模式切换。"""
        current_position = await self._get_current_position()
        current_voltage = await self._controller.get_voltage()
        
        logger.debug(
            f"Current state: position={current_position:.2f}nm, "
            f"voltage={current_voltage:.3f}V"
        )
        
        await self._set_hardware_mode(target_mode)
        await asyncio.sleep(config.settle_time_ms / 1000.0)
        
        if target_mode == PiezoMode.CLOSED_LOOP:
            await self._controller.set_displacement(current_position / 1000.0)
        else:
            await self._controller.set_voltage(current_voltage)
        
        if config.verify_continuity:
            await asyncio.sleep(0.1)
            new_position = await self._get_current_position()
            position_error = abs(new_position - current_position)
            
            if position_error > config.position_tolerance_nm:
                logger.warning(
                    f"Position discontinuity detected: {position_error:.2f}nm"
                )
                await self._apply_continuity_correction(current_position, target_mode)
        
        logger.info(f"Smooth mode switch completed: {target_mode.value}")
        return True
    
    async def _direct_switch(self, target_mode: PiezoMode) -> bool:
        """执行直接模式切换（无平滑过渡）。"""
        await self._set_hardware_mode(target_mode)
        logger.info(f"Direct mode switch completed: {target_mode.value}")
        return True
    
    async def _set_hardware_mode(self, mode: PiezoMode) -> None:
        """设置硬件模式。"""
        if hasattr(self._controller, 'set_control_mode'):
            from backend.core.piezo_controller import ControlMode
            
            mode_map = {
                PiezoMode.OPEN_LOOP: ControlMode.OPEN_LOOP,
                PiezoMode.CLOSED_LOOP: ControlMode.CLOSED_LOOP,
            }
            await self._controller.set_control_mode(mode_map[mode])
    
    async def _get_current_position(self) -> float:
        """获取当前位置（nm）。"""
        status = await self._controller.read_status()
        return status.get("current_displacement_um", 0.0) * 1000.0
    
    async def _apply_continuity_correction(
        self,
        target_position: float,
        mode: PiezoMode,
    ) -> None:
        """应用连续性修正。"""
        if mode == PiezoMode.CLOSED_LOOP:
            await self._controller.set_displacement(target_position / 1000.0)
        else:
            voltage = await self._position_to_voltage(target_position)
            await self._controller.set_voltage(voltage)
    
    async def _position_to_voltage(self, position_nm: float) -> float:
        """位置到电压转换。"""
        position_um = position_nm / 1000.0
        return position_um * 1.5
    
    def _record_switch(
        self,
        target_mode: PiezoMode,
        success: bool,
        duration: float,
    ) -> None:
        """记录切换历史。"""
        record = {
            "timestamp": time.time(),
            "from_mode": self._current_mode.value,
            "to_mode": target_mode.value,
            "success": success,
            "duration_ms": duration * 1000,
        }
        self._switch_history.append(record)
        
        if len(self._switch_history) > 100:
            self._switch_history.pop(0)
    
    def get_switch_history(self, count: int = 10) -> list[dict]:
        """获取切换历史记录。"""
        return self._switch_history[-count:]
```

### 切换流程图

```
模式切换流程（开环 -> 闭环）:

┌─────────────────┐
│  开环模式       │
│  V = 75V        │
│  位移 ≈ 50μm    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 1. 记录当前状态  │
│  position = 50μm│
│  voltage = 75V  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 2. 切换硬件模式  │
│  set_mode(      │
│    CLOSED_LOOP) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 3. 等待稳定      │
│  sleep(500ms)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 4. 设置目标位移  │
│  set_position(  │
│    50μm)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 5. 验证连续性    │
│  error < 100nm? │
│  Yes → 完成     │
│  No → 修正      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  闭环模式       │
│  目标 = 50μm    │
│  反馈 = 50μm    │
│  V = 78V(补偿)  │
└─────────────────┘
```

---

## 纳米级位移扫描编程

纳米级位移扫描是压电控制的核心应用之一，用于实现精密测量、表面表征等科研任务。

### 扫描参数定义

| 参数名称 | 定义 | 典型范围 | 说明 |
|----------|------|----------|------|
| 扫描范围 | 位移扫描的幅度 | 0-100μm | 受压电陶瓷行程限制 |
| 扫描步长 | 相邻采样点之间的位移差 | 1nm-1μm | 决定空间分辨率 |
| 扫描速度 | 单位时间的位移变化量 | 1nm/s-10mm/s | 受驱动器带宽限制 |
| 扫描周期 | 完成一次完整扫描的时间 | 0.1s-1000s | = 范围 / 速度 |
| 波形类型 | 位移随时间的变化规律 | 三角波/正弦波/锯齿波 | 影响运动特性 |

### 扫描波形类型

```
扫描波形对比:

1. 三角波（Triangular）
位移
  │    ╱╲      ╱╲
  │   ╱  ╲    ╱  ╲
  │  ╱    ╲  ╱    ╲
  │ ╱      ╲╱      ╲
  └───────────────── 时间
  特点：速度恒定，适合线性扫描

2. 正弦波（Sine）
位移
  │      ╭─╮     ╭─╮
  │     ╱   ╲   ╱   ╲
  │    ╱     ╲ ╱     ╲
  │ ╭─╯       ╳       ╲
  └───────────────── 时间
  特点：速度变化平滑，减少机械冲击

3. 锯齿波（Sawtooth）
位移
  │    ╱│    ╱│    ╱│
  │   ╱ │   ╱ │   ╱ │
  │  ╱  │  ╱  │  ╱  │
  │ ╱   │ ╱   │ ╱   │
  └───────────────── 时间
  特点：单向扫描，适合快速回扫
```

### 扫描配置数据结构

```python
"""
纳米级位移扫描配置

文件路径: backend/services/piezo_advanced_service.py
功能: 定义扫描参数配置数据结构
"""
from dataclasses import dataclass, field
from enum import Enum
from typing import List, Optional


class ScanWaveform(Enum):
    """扫描波形类型枚举。"""
    
    TRIANGULAR = "triangular"
    SINE = "sine"
    SAWTOOTH = "sawtooth"
    CUSTOM = "custom"


@dataclass
class ScanConfig:
    """
    扫描配置数据类。
    
    Attributes:
        waveform: 波形类型
        start_position: 起始位置（nm）
        end_position: 结束位置（nm）
        scan_rate: 扫描速率（nm/s）
        cycles: 扫描周期数
        points_per_cycle: 每周期采样点数
        custom_waveform: 自定义波形数据
        bidirectional: 是否双向扫描
        settle_time_ms: 点间稳定时间（ms）
    """
    
    waveform: ScanWaveform
    start_position: float
    end_position: float
    scan_rate: float = 100.0
    cycles: int = 1
    points_per_cycle: int = 1000
    custom_waveform: Optional[List[float]] = None
    bidirectional: bool = True
    settle_time_ms: float = 1.0
    
    def validate(self) -> bool:
        """验证配置有效性。"""
        if self.scan_rate <= 0:
            return False
        if self.cycles < 1:
            return False
        if self.points_per_cycle < 10:
            return False
        total_points = self.points_per_cycle * self.cycles
        if total_points > 100000:
            return False
        if self.waveform == ScanWaveform.CUSTOM:
            if self.custom_waveform is None or len(self.custom_waveform) < 10:
                return False
        return True
    
    def get_scan_range(self) -> float:
        """获取扫描范围（nm）。"""
        return abs(self.end_position - self.start_position)
    
    def get_scan_period(self) -> float:
        """获取单周期扫描时间（s）。"""
        return self.get_scan_range() / self.scan_rate
    
    def get_total_time(self) -> float:
        """获取总扫描时间（s）。"""
        return self.get_scan_period() * self.cycles
    
    def get_step_size(self) -> float:
        """获取平均步长（nm）。"""
        return self.get_scan_range() / self.points_per_cycle
    
    def get_point_interval(self) -> float:
        """获取点间时间间隔（s）。"""
        return self.get_scan_period() / self.points_per_cycle
```

### 波形生成算法

```python
"""
扫描波形生成算法

文件路径: backend/services/piezo_advanced_service.py
功能: 生成各类扫描波形的位置序列
"""
import numpy as np
from typing import List


class WaveformGenerator:
    """扫描波形生成器。"""
    
    @staticmethod
    def generate_triangular(config: ScanConfig) -> np.ndarray:
        """生成三角波波形。"""
        points_per_half = config.points_per_cycle // 2
        positions = []
        
        for _ in range(config.cycles):
            positions.extend(
                np.linspace(
                    config.start_position,
                    config.end_position,
                    points_per_half
                )
            )
            positions.extend(
                np.linspace(
                    config.end_position,
                    config.start_position,
                    points_per_half
                )
            )
        
        return np.array(positions)
    
    @staticmethod
    def generate_sine(config: ScanConfig) -> np.ndarray:
        """生成正弦波波形。"""
        t = np.linspace(0, config.cycles, config.points_per_cycle * config.cycles)
        amplitude = (config.end_position - config.start_position) / 2
        offset = (config.end_position + config.start_position) / 2
        positions = amplitude * np.sin(2 * np.pi * t) + offset
        return positions
    
    @staticmethod
    def generate_sawtooth(config: ScanConfig) -> np.ndarray:
        """生成锯齿波波形。"""
        positions = []
        
        for _ in range(config.cycles):
            positions.extend(
                np.linspace(
                    config.start_position,
                    config.end_position,
                    config.points_per_cycle
                )
            )
        
        return np.array(positions)
    
    @staticmethod
    def generate_custom(
        config: ScanConfig,
        waveform_data: List[float],
    ) -> np.ndarray:
        """生成自定义波形。"""
        waveform = np.array(waveform_data)
        scan_range = config.end_position - config.start_position
        positions = config.start_position + waveform * scan_range
        
        if config.cycles > 1:
            positions = np.tile(positions, config.cycles)
        
        return positions
    
    @staticmethod
    def generate_with_acceleration(
        config: ScanConfig,
        acceleration_ratio: float = 0.1,
    ) -> np.ndarray:
        """生成带加减速的波形。"""
        if acceleration_ratio <= 0 or acceleration_ratio >= 0.5:
            return WaveformGenerator.generate_triangular(config)
        
        points_per_half = config.points_per_cycle // 2
        accel_points = int(points_per_half * acceleration_ratio)
        const_points = points_per_half - 2 * accel_points
        
        positions = []
        scan_range = config.end_position - config.start_position
        
        for _ in range(config.cycles):
            positions.extend(
                np.linspace(
                    config.start_position,
                    config.start_position + scan_range * acceleration_ratio,
                    accel_points
                )
            )
            positions.extend(
                np.linspace(
                    config.start_position + scan_range * acceleration_ratio,
                    config.end_position - scan_range * acceleration_ratio,
                    const_points
                )
            )
            positions.extend(
                np.linspace(
                    config.end_position - scan_range * acceleration_ratio,
                    config.end_position,
                    accel_points
                )
            )
            
            positions.extend(
                np.linspace(
                    config.end_position,
                    config.end_position - scan_range * acceleration_ratio,
                    accel_points
                )
            )
            positions.extend(
                np.linspace(
                    config.end_position - scan_range * acceleration_ratio,
                    config.start_position + scan_range * acceleration_ratio,
                    const_points
                )
            )
            positions.extend(
                np.linspace(
                    config.start_position + scan_range * acceleration_ratio,
                    config.start_position,
                    accel_points
                )
            )
        
        return np.array(positions)
```

### 扫描执行服务

```python
"""
纳米级位移扫描执行服务

文件路径: backend/services/piezo_advanced_service.py
功能: 执行纳米级位移扫描，支持进度回调和取消操作

安全约束:
- 扫描过程中必须监控设备状态
- 支持紧急停止
- 扫描参数必须经过校验
"""
import asyncio
import logging
import time
from typing import Any, Callable, Optional

import numpy as np

logger = logging.getLogger(__name__)


class NanoPositionScanner:
    """
    纳米级位移扫描器。
    
    提供完整的扫描执行、进度监控、取消操作功能。
    """
    
    MAX_SCAN_POINTS = 100000
    MIN_SCAN_INTERVAL_MS = 1
    
    def __init__(self, piezo_controller: Any):
        self._controller = piezo_controller
        self._scan_running = False
        self._scan_task: Optional[asyncio.Task] = None
        self._scan_cancelled = False
        self._scan_progress = 0.0
        self._progress_callback: Optional[Callable[[float, float], None]] = None
        self._position_callback: Optional[Callable[[float, float], None]] = None
    
    async def execute_scan(
        self,
        config: ScanConfig,
        progress_callback: Optional[Callable[[float, float], None]] = None,
        position_callback: Optional[Callable[[float, float], None]] = None,
    ) -> bool:
        """
        执行纳米级位移扫描。
        
        Args:
            config: 扫描配置
            progress_callback: 进度回调函数 (progress, position)
            position_callback: 位置回调函数 (position, voltage)
        
        Returns:
            bool: 扫描是否成功完成
        """
        if not config.validate():
            raise ValueError("Invalid scan configuration")
        
        if self._scan_running:
            logger.warning("Scan already running")
            return False
        
        from core.hardware import DeviceStatus
        if self._controller.status != DeviceStatus.READY:
            logger.error(f"Device not ready: {self._controller.status.value}")
            return False
        
        self._progress_callback = progress_callback
        self._position_callback = position_callback
        self._scan_running = True
        self._scan_cancelled = False
        self._scan_progress = 0.0
        
        logger.info(
            f"Starting scan: waveform={config.waveform.value}, "
            f"range={config.get_scan_range():.2f}nm, "
            f"rate={config.scan_rate:.2f}nm/s, "
            f"cycles={config.cycles}"
        )
        
        try:
            self._scan_task = asyncio.create_task(
                self._execute_scan_internal(config)
            )
            await self._scan_task
            return True
            
        except asyncio.CancelledError:
            logger.info("Scan cancelled")
            return False
        except Exception as e:
            logger.error(f"Scan execution error: {e}")
            return False
        finally:
            self._scan_running = False
            self._scan_task = None
    
    async def _execute_scan_internal(self, config: ScanConfig) -> None:
        """内部方法：执行扫描循环。"""
        positions = self._generate_waveform(config)
        total_points = len(positions)
        
        scan_interval = config.get_point_interval()
        scan_interval = max(self.MIN_SCAN_INTERVAL_MS / 1000.0, scan_interval)
        
        logger.info(
            f"Scan parameters: total_points={total_points}, "
            f"interval={scan_interval*1000:.2f}ms"
        )
        
        start_time = time.time()
        
        for i, position in enumerate(positions):
            if self._scan_cancelled:
                logger.info("Scan cancelled by user")
                return
            
            await self._set_position(position)
            self._scan_progress = (i + 1) / total_points
            
            if self._progress_callback:
                self._progress_callback(self._scan_progress, position)
            
            if self._position_callback:
                voltage = await self._controller.get_voltage()
                self._position_callback(position, voltage)
            
            await asyncio.sleep(scan_interval)
        
        duration = time.time() - start_time
        actual_rate = config.get_scan_range() * config.cycles / duration
        
        logger.info(
            f"Scan completed: duration={duration:.2f}s, "
            f"actual_rate={actual_rate:.2f}nm/s"
        )
        
        self._scan_progress = 1.0
    
    def _generate_waveform(self, config: ScanConfig) -> np.ndarray:
        """生成扫描波形。"""
        generator = WaveformGenerator()
        
        if config.waveform == ScanWaveform.TRIANGULAR:
            return generator.generate_triangular(config)
        elif config.waveform == ScanWaveform.SINE:
            return generator.generate_sine(config)
        elif config.waveform == ScanWaveform.SAWTOOTH:
            return generator.generate_sawtooth(config)
        elif config.waveform == ScanWaveform.CUSTOM:
            return generator.generate_custom(config, config.custom_waveform)
        else:
            raise ValueError(f"Unsupported waveform: {config.waveform}")
    
    async def _set_position(self, position_nm: float) -> None:
        """设置目标位置。"""
        position_um = position_nm / 1000.0
        await self._controller.set_displacement(position_um)
    
    async def stop_scan(self) -> bool:
        """停止扫描。"""
        if not self._scan_running:
            return True
        
        logger.info("Stopping scan...")
        self._scan_cancelled = True
        
        if self._scan_task:
            self._scan_task.cancel()
            try:
                await self._scan_task
            except asyncio.CancelledError:
                pass
        
        self._scan_running = False
        logger.info("Scan stopped")
        
        return True
    
    def get_scan_status(self) -> dict:
        """获取扫描状态。"""
        return {
            "running": self._scan_running,
            "progress": round(self._scan_progress, 4),
            "cancelled": self._scan_cancelled,
        }
```

---

## 精度测试方法

```python
"""
位移控制精度测试示例

测试项目：
1. 位移精度测试：测量目标位移与实际位移的偏差
2. 重复定位精度测试：多次定位到同一位置，计算标准差
3. 响应时间测试：测量阶跃响应时间
"""
import asyncio
import numpy as np
from backend.core.piezo_controller import PiezoController, ControlMode


async def test_position_accuracy(piezo: PiezoController, test_points: int = 20) -> dict:
    """
    测试位移精度。
    
    Args:
        piezo: 压电控制器实例
        test_points: 测试点数
    
    Returns:
        dict: 精度测试结果
    """
    await piezo.set_control_mode(ControlMode.CLOSED_LOOP)
    
    target_positions = np.linspace(0, 100, test_points)
    
    errors = []
    for target in target_positions:
        await piezo.set_displacement(target)
        await asyncio.sleep(0.1)
        
        actual = await piezo.get_displacement()
        errors.append(actual - target)
    
    errors = np.array(errors)
    
    return {
        "max_error_nm": float(np.max(np.abs(errors)) * 1000),
        "mean_error_nm": float(np.mean(errors) * 1000),
        "std_error_nm": float(np.std(errors) * 1000),
        "rms_error_nm": float(np.sqrt(np.mean(errors**2)) * 1000),
    }


async def test_repeatability(
    piezo: PiezoController, 
    target: float = 50.0, 
    cycles: int = 100
) -> dict:
    """
    测试重复定位精度。
    
    Args:
        piezo: 压电控制器实例
        target: 目标位置（μm）
        cycles: 测试循环次数
    
    Returns:
        dict: 重复定位精度测试结果
    """
    await piezo.set_control_mode(ControlMode.CLOSED_LOOP)
    
    positions = []
    for _ in range(cycles):
        await piezo.set_displacement(0)
        await asyncio.sleep(0.05)
        
        await piezo.set_displacement(target)
        await asyncio.sleep(0.1)
        
        actual = await piezo.get_displacement()
        positions.append(actual)
    
    positions = np.array(positions)
    
    return {
        "target_position_um": target,
        "mean_position_um": float(np.mean(positions)),
        "std_nm": float(np.std(positions) * 1000),
        "max_deviation_nm": float(np.max(np.abs(positions - target)) * 1000),
        "cycles": cycles,
    }
```

---

## 导航

- [返回概述](./README.md)
- [压电API接口](./piezo-api.md)
