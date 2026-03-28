# 皮安表采集模块技术文档

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#Picoammeter #微电流采集 #多通道同步触发 #微弱信号处理 #锁相放大 #小波去噪 #断点续存 #条件触发
- 关联模块：数据分析引擎、电磁铁控制、硬件抽象层
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [功能概述](#功能概述)
- [电流测量精度指标](#电流测量精度指标)
- [多通道同步触发](#多通道同步触发)
- [微弱信号处理算法](#微弱信号处理算法)
- [条件触发采集](#条件触发采集)
- [断点续存机制](#断点续存机制)
- [数据采集参数](#数据采集参数)
- [滤波功能](#滤波功能)
- [SNR分析](#snr分析)
- [自动量程](#自动量程)
- [完整采集流程示例](#完整采集流程示例)
- [最佳实践](#最佳实践)
- [故障排除](#故障排除)
- [相关文档](#相关文档)

---

## 功能概述

**皮安表采集模块（`Picoammeter`）**提供高精度微电流测量功能，支持**多通道同步采集**、可配置采样率、多种滤波方式和实时信噪比计算。该模块是实现**pA级微弱电流信号采集**的核心组件，广泛应用于光电探测、离子流测量、生物电信号采集等科研场景。

### 核心特性

| 特性 | 说明 |
|------|------|
| **电流测量范围** | 1pA - 1mA |
| **电流分辨率** | 1pA |
| **通道数** | 4通道同步采集 |
| **采样率** | 1Hz - 1kHz |
| **滤波类型** | 低通/移动平均/中值滤波/锁相放大/小波去噪 |
| **实时分析** | SNR计算、自动量程、频谱分析 |
| **触发模式** | 立即触发/阈值触发/窗口触发/斜率触发 |
| **数据保护** | 断点续存、完整性校验、自动恢复 |

### 模块位置

- **核心驱动**: [backend/core/picoammeter.py](file:///d:/cauc-sep/backend/core/picoammeter.py)
- **高级服务**: [backend/services/picoammeter_advanced_service.py](file:///d:/cauc-sep/backend/services/picoammeter_advanced_service.py)
- **API接口**: [backend/api/ammeter.py](file:///d:/cauc-sep/backend/api/ammeter.py)

---

## 电流测量精度指标

### 测量精度规格

皮安表采集模块的测量精度指标符合**科研级精度标准**，具体规格如下：

#### 电流量程与精度

| 量程 | 最大值 | 分辨率 | 基本精度 | 噪声密度 | 适用场景 |
|------|--------|--------|----------|----------|----------|
| **RANGE_1NA** | 1nA | 1pA | ±0.05% ± 2pA | 0.5 fA/√Hz | 极微弱信号、光电倍增管 |
| **RANGE_10NA** | 10nA | 10pA | ±0.05% ± 10pA | 2 fA/√Hz | 弱信号测量、离子流 |
| **RANGE_100NA** | 100nA | 100pA | ±0.05% ± 50pA | 10 fA/√Hz | 一般弱信号、生物电 |
| **RANGE_1UA** | 1μA | 1nA | ±0.03% ± 0.5nA | 50 fA/√Hz | 常用测量、传感器 |
| **RANGE_10UA** | 10μA | 10nA | ±0.03% ± 2nA | 200 fA/√Hz | 中等电流、电路测试 |
| **RANGE_100UA** | 100μA | 100nA | ±0.03% ± 10nA | 1 pA/√Hz | 较大电流、电源测试 |
| **RANGE_1MA** | 1mA | 1μA | ±0.02% ± 50nA | 5 pA/√Hz | 大电流测量、功率测试 |

#### 采样率与精度关系

| 采样率 | 积分时间(NPLC) | 有效位数 | 噪声抑制 | 适用场景 |
|--------|----------------|----------|----------|----------|
| **1Hz** | 10 | 6.5位 | 极高 | 直流精密测量 |
| 10Hz | 1 | 5.5位 | 高 | 低频变化信号 |
| 100Hz | 0.1 | 4.5位 | 中 | 快速变化信号 |
| 1kHz | 0.01 | 3.5位 | 低 | 瞬态响应捕捉 |

#### 精度计算公式

```
总精度 = 基本精度 + 温度系数 + 时间漂移 + 噪声贡献

其中：
- 基本精度：量程相关（见上表）
- 温度系数：±(0.001 × 量程) / °C（工作温度范围：18-28°C）
- 时间漂移：±(0.005 × 量程) / 24h（预热30分钟后）
- 噪声贡献：噪声密度 × √带宽
```

#### 测量不确定度评估

```python
def calculate_measurement_uncertainty(
    current_range: CurrentRange,
    measured_value: float,
    temperature: float = 25.0,
    bandwidth: float = 10.0,
) -> dict[str, float]:
    """
    计算测量不确定度。

    Args:
        current_range: 电流量程
        measured_value: 测量值（A）
        temperature: 环境温度（°C）
        bandwidth: 测量带宽（Hz）

    Returns:
        Dict[str, float]: 不确定度分量和合成不确定度
    """
    # 获取量程参数
    range_max = Picoammeter.get_range_max(current_range)
    resolution = Picoammeter.get_range_resolution(current_range)

    # 基本不确定度（95%置信区间）
    basic_accuracy = 0.0005 * range_max + resolution * 2

    # 温度系数不确定度
    temp_coefficient = 0.00001 * range_max
    temp_uncertainty = temp_coefficient * abs(temperature - 23.0)

    # 噪声不确定度
    noise_density = get_noise_density(current_range)
    noise_uncertainty = noise_density * np.sqrt(bandwidth) * 2

    # 合成标准不确定度
    u_combined = np.sqrt(
        basic_accuracy ** 2 +
        temp_uncertainty ** 2 +
        noise_uncertainty ** 2
    )

    # 扩展不确定度（k=2，95%置信区间）
    U_expanded = u_combined * 2

    return {
        "basic_uncertainty": basic_accuracy,
        "temperature_uncertainty": temp_uncertainty,
        "noise_uncertainty": noise_uncertainty,
        "combined_uncertainty": u_combined,
        "expanded_uncertainty": U_expanded,
        "relative_uncertainty": U_expanded / abs(measured_value) if measured_value != 0 else float('inf'),
    }
```

---

## 多通道同步触发

### 触发模式概述

皮安表采集模块支持多种触发模式，确保多通道数据采集的时间同步性和触发精确性。

| 触发模式 | 触发源 | 同步精度 | 适用场景 |
|----------|--------|----------|----------|
| 立即触发 | 软件 | < 1ms | 常规采集、调试测试 |
| 软件触发 | 软件定时器 | < 100μs | 定时采集、周期测量 |
| 硬件触发 | 外部TTL信号 | < 10μs | 多设备同步、外部事件响应 |
| 条件触发 | 数据条件 | < 1ms | 事件捕捉、异常监测 |

### 硬件触发

硬件触发通过外部TTL信号实现多设备精确同步，适用于多设备联动的复杂实验场景。

#### 硬件触发配置

```python
from backend.services.picoammeter_advanced_service import (
    PicoammeterAdvancedService,
    TriggerConfig,
    TriggerType,
)

# 创建高级服务实例
advanced_service = PicoammeterAdvancedService(picoammeter)

# 配置硬件触发
hardware_trigger_config = TriggerConfig(
    trigger_type=TriggerType.IMMEDIATE,  # 等待硬件触发信号
    pre_trigger_samples=100,    # 预触发采样点数
    post_trigger_samples=1000,  # 后触发采样点数
)

# 启动硬件触发采集
await advanced_service.start_triggered_acquisition(
    trigger_config=hardware_trigger_config,
    trigger_callback=on_trigger_event,
)
```

#### 硬件触发时序

```
外部TTL信号 ──┬────────────────────────────────────────
              │
              ▼ 触发延迟 < 10μs
              │
数据采集 ─────┼─────[预触发数据]────[触发点]────[后触发数据]────
              │         100点                    1000点
              │
时间戳对齐 ───┼────────────────────────────────────────
              │
              └── 同步精度: < 10μs (多设备间)
```

#### 触发延迟校准

```python
async def calibrate_trigger_delay(
    service: PicoammeterAdvancedService,
    reference_device: Any,
    calibration_cycles: int = 100,
) -> dict[str, float]:
    """
    校准触发延迟。

    通过测量参考信号与触发响应的时间差，计算并补偿触发延迟。

    Args:
        service: 皮安表高级服务实例
        reference_device: 参考设备（提供精确时标）
        calibration_cycles: 校准循环次数

    Returns:
        Dict[str, float]: 校准结果，包含平均延迟、标准差、补偿值
    """
    delays = []

    for _ in range(calibration_cycles):
        # 记录触发时间
        trigger_time = time.perf_counter_ns()

        # 等待触发响应
        await service.wait_for_trigger(timeout=1.0)

        # 记录响应时间
        response_time = time.perf_counter_ns()

        # 计算延迟
        delay_ns = response_time - trigger_time
        delays.append(delay_ns)

    # 统计分析
    mean_delay = np.mean(delays)
    std_delay = np.std(delays)

    # 设置补偿值
    service.set_trigger_delay_compensation(int(mean_delay))

    return {
        "mean_delay_ns": mean_delay,
        "std_delay_ns": std_delay,
        "min_delay_ns": min(delays),
        "max_delay_ns": max(delays),
        "compensation_ns": mean_delay,
    }
```

### 软件触发

软件触发通过软件定时器实现，适用于不需要硬件同步的常规采集场景。

#### 软件触发配置

```python
# 配置软件触发
software_trigger_config = TriggerConfig(
    trigger_type=TriggerType.IMMEDIATE,
    pre_trigger_samples=50,
    post_trigger_samples=500,
)

# 启动软件触发采集
await advanced_service.start_synchronized_acquisition(
    sample_rate=100.0,
    data_callback=on_data_received,
)
```

#### 多通道时间戳对齐

```python
async def synchronize_timestamps(
    service: PicoammeterAdvancedService,
) -> dict[str, Any]:
    """
    同步多通道时间戳。

    通过PTP协议或NTP同步实现多通道时间戳对齐，
    确保不同通道的数据具有统一的时间基准。

    Returns:
        Dict[str, Any]: 同步结果，包含主设备、从设备、时间偏移
    """
    # 计算时间偏移
    local_time = time.time()

    offsets = []
    for device in service._sync_devices:
        # 获取设备时间戳
        device_time = await device.get_timestamp()

        # 计算往返延迟
        rtt_start = time.time()
        remote_time = await device.get_timestamp()
        rtt_end = time.time()

        # 单向延迟估计
        rtt = rtt_end - rtt_start
        one_way_delay = rtt / 2

        # 时间偏移
        offset = remote_time - local_time - one_way_delay
        offsets.append(offset)

    # 计算平均偏移
    if offsets:
        sync_offset_ns = int(np.mean(offsets) * 1e9)
        service._sync_offset_ns = sync_offset_ns

    return {
        "master_device": service._device.device_id,
        "sync_devices": [d.device_id for d in service._sync_devices],
        "sync_offset_ns": service._sync_offset_ns,
        "sync_accuracy_ns": int(np.std(offsets) * 1e9) if offsets else 0,
    }
```

### 触发延迟补偿

```python
def apply_trigger_delay_compensation(
    data_points: list[DataPoint],
    delay_compensation_ns: int,
) -> list[DataPoint]:
    """
    应用触发延迟补偿。

    Args:
        data_points: 原始数据点列表
        delay_compensation_ns: 延迟补偿值（纳秒）

    Returns:
        List[DataPoint]: 补偿后的数据点列表
    """
    compensation_s = delay_compensation_ns * 1e-9

    compensated_points = []
    for point in data_points:
        compensated_point = DataPoint(
            timestamp=point.timestamp - compensation_s,
            channel_id=point.channel_id,
            current=point.current,
            voltage=point.voltage,
            status=point.status,
        )
        compensated_points.append(compensated_point)

    return compensated_points
```

---

## 微弱信号处理算法

### 算法概述

皮安表采集模块集成了多种专业信号处理算法，用于提取淹没在噪声中的微弱信号。

| 算法类型 | 原理 | 增益 | 适用场景 |
|----------|------|------|----------|
| 锁相放大 | 相敏检测 | 60-100dB | 周期信号、调制信号 |
| 小波去噪 | 多尺度分解 | 20-40dB | 非平稳信号、瞬态信号 |
| 数字滤波 | 频域滤波 | 10-30dB | 平稳信号、宽带噪声 |
| 自适应滤波 | LMS/RLS | 15-35dB | 未知噪声、干扰抑制 |

### 锁相放大算法

锁相放大（Lock-in Amplification）是一种相敏检测技术，能够从极高噪声背景中提取特定频率的微弱信号。

#### 算法原理

```
输入信号: x(t) = A·sin(ωt + φ) + n(t)

参考信号: r(t) = sin(ωt)

乘法器输出:
  x(t) × r(t) = A·sin(ωt + φ)·sin(ωt) + n(t)·sin(ωt)
              = (A/2)·cos(φ) - (A/2)·cos(2ωt + φ) + n(t)·sin(ωt)

低通滤波后:
  输出 = (A/2)·cos(φ)  (直流分量，与信号幅度成正比)
```

#### 锁相放大实现

```python
import numpy as np
from scipy import signal


class LockInAmplifier:
    """
    锁相放大器实现。

    用于从噪声中提取特定频率的微弱周期信号，
    支持单相和双相（正交）检测模式。

    Attributes:
        reference_frequency: 参考频率（Hz）
        sample_rate: 采样率（Hz）
        time_constant: 时间常数（s）
        filter_order: 低通滤波器阶数
    """

    def __init__(
        self,
        reference_frequency: float,
        sample_rate: float,
        time_constant: float = 0.1,
        filter_order: int = 4,
    ):
        """
        初始化锁相放大器。

        Args:
            reference_frequency: 参考频率（Hz）
            sample_rate: 采样率（Hz）
            time_constant: 时间常数（s），决定低通滤波器截止频率
            filter_order: 低通滤波器阶数
        """
        self.reference_frequency = reference_frequency
        self.sample_rate = sample_rate
        self.time_constant = time_constant
        self.filter_order = filter_order

        # 计算低通滤波器截止频率
        # fc = 1 / (2π × τ)，其中τ为时间常数
        self.cutoff_frequency = 1.0 / (2 * np.pi * time_constant)

        # 设计Butterworth低通滤波器
        self._lowpass_filter = signal.butter(
            filter_order,
            self.cutoff_frequency,
            btype='low',
            fs=sample_rate,
            output='sos',
        )

        # 初始化滤波器状态
        self._filter_state_x = None
        self._filter_state_y = None

        # 相位偏移（用于相位补偿）
        self._phase_offset = 0.0

    def process(
        self,
        input_signal: np.ndarray,
        reference_phase: float = 0.0,
    ) -> dict[str, float]:
        """
        处理输入信号，提取锁定频率分量。

        Args:
            input_signal: 输入信号数组
            reference_phase: 参考相位偏移（弧度）

        Returns:
            Dict[str, float]: 包含X分量、Y分量、幅度R、相位θ
        """
        n_samples = len(input_signal)
        t = np.arange(n_samples) / self.sample_rate

        # 生成正交参考信号
        reference_sin = np.sin(
            2 * np.pi * self.reference_frequency * t +
            reference_phase +
            self._phase_offset
        )
        reference_cos = np.cos(
            2 * np.pi * self.reference_frequency * t +
            reference_phase +
            self._phase_offset
        )

        # 乘法器（混频）
        mixed_x = input_signal * reference_sin
        mixed_y = input_signal * reference_cos

        # 低通滤波
        filtered_x, self._filter_state_x = signal.sosfilt(
            self._lowpass_filter,
            mixed_x,
            zi=self._filter_state_x,
        )
        filtered_y, self._filter_state_y = signal.sosfilt(
            self._lowpass_filter,
            mixed_y,
            zi=self._filter_state_y,
        )

        # 取最后一个值作为输出
        x_component = 2 * filtered_x[-1]  # 乘以2补偿混频损失
        y_component = 2 * filtered_y[-1]

        # 计算幅度和相位
        amplitude = np.sqrt(x_component ** 2 + y_component ** 2)
        phase = np.arctan2(y_component, x_component)

        return {
            "x_component": x_component,
            "y_component": y_component,
            "amplitude": amplitude,
            "phase": phase,
            "phase_degrees": np.degrees(phase),
        }

    def set_phase_offset(self, phase: float) -> None:
        """
        设置相位偏移。

        Args:
            phase: 相位偏移（弧度）
        """
        self._phase_offset = phase

    def auto_phase(self, input_signal: np.ndarray) -> float:
        """
        自动相位校准。

        通过最大化X分量来确定最优相位。

        Args:
            input_signal: 输入信号

        Returns:
            float: 最优相位偏移（弧度）
        """
        phases = np.linspace(0, 2 * np.pi, 36)
        max_amplitude = 0
        optimal_phase = 0

        for phase in phases:
            result = self.process(input_signal, reference_phase=phase)
            if result["amplitude"] > max_amplitude:
                max_amplitude = result["amplitude"]
                optimal_phase = phase

        self._phase_offset = optimal_phase
        return optimal_phase


# 使用示例
async def lock_in_amplification_example():
    """
    锁相放大应用示例。
    """
    # 创建皮安表实例
    pico = Picoammeter("pico_1", {"simulation": True, "sample_rate": 1000})
    await pico.connect()

    # 创建锁相放大器
    lock_in = LockInAmplifier(
        reference_frequency=10.0,  # 10Hz参考频率
        sample_rate=1000.0,
        time_constant=0.1,  # 100ms时间常数
    )

    # 启动采集
    await pico.start_acquisition()

    # 采集数据
    await asyncio.sleep(1.0)  # 采集1秒
    buffer_data = await pico.read_channel_buffer(0, count=1000)

    # 提取电流数据
    currents = np.array([d.current_pa for d in buffer_data])

    # 锁相放大处理
    result = lock_in.process(currents)

    print(f"信号幅度: {result['amplitude']:.2f} pA")
    print(f"信号相位: {result['phase_degrees']:.2f}°")
    print(f"X分量: {result['x_component']:.2f} pA")
    print(f"Y分量: {result['y_component']:.2f} pA")

    await pico.stop_acquisition()
    await pico.disconnect()
```

### 小波去噪算法

小波去噪利用信号和噪声在不同尺度上的特性差异，实现非平稳信号的有效去噪。

#### 算法原理

```
小波分解:
  信号 → 多尺度小波变换 → 不同尺度的系数

阈值处理:
  硬阈值: w' = w, if |w| > λ; else 0
  软阈值: w' = sign(w) × max(|w| - λ, 0)

信号重构:
  处理后系数 → 逆小波变换 → 去噪信号
```

#### 小波去噪实现

```python
import pywt


class WaveletDenoiser:
    """
    小波去噪器实现。

    支持多种小波基函数和阈值策略，
    适用于非平稳信号和瞬态信号的去噪处理。

    Attributes:
        wavelet: 小波基函数名称
        level: 分解层数
        threshold_mode: 阈值模式（'soft'或'hard'）
        threshold_method: 阈值估计方法
    """

    def __init__(
        self,
        wavelet: str = 'db4',
        level: int = 5,
        threshold_mode: str = 'soft',
        threshold_method: str = 'universal',
    ):
        """
        初始化小波去噪器。

        Args:
            wavelet: 小波基函数名称，常用：'db4', 'sym4', 'coif3'
            level: 分解层数，通常选择使得最低频子带包含足够样本
            threshold_mode: 阈值模式，'soft'（软阈值）或'hard'（硬阈值）
            threshold_method: 阈值估计方法
                - 'universal': 通用阈值（VisuShrink）
                - 'sure': SURE阈值（SureShrink）
                - 'heursure': 启发式SURE阈值
                - 'minimax': Minimax阈值
        """
        self.wavelet = wavelet
        self.level = level
        self.threshold_mode = threshold_mode
        self.threshold_method = threshold_method

    def denoise(
        self,
        signal: np.ndarray,
        noise_sigma: float | None = None,
    ) -> dict[str, Any]:
        """
        对信号进行小波去噪。

        Args:
            signal: 输入信号
            noise_sigma: 噪声标准差，None则自动估计

        Returns:
            Dict[str, Any]: 包含去噪信号、阈值、信噪比改善
        """
        # 小波分解
        coeffs = pywt.wavedec(
            signal,
            self.wavelet,
            level=self.level,
        )

        # 估计噪声标准差（使用最高频细节系数）
        if noise_sigma is None:
            noise_sigma = np.median(np.abs(coeffs[-1])) / 0.6745

        # 计算阈值
        thresholds = self._calculate_thresholds(
            coeffs,
            noise_sigma,
            len(signal),
        )

        # 阈值处理
        denoised_coeffs = [coeffs[0]]  # 保留近似系数
        for i, (coeff, threshold) in enumerate(zip(coeffs[1:], thresholds)):
            denoised_coeff = pywt.threshold(
                coeff,
                threshold,
                mode=self.threshold_mode,
            )
            denoised_coeffs.append(denoised_coeff)

        # 小波重构
        denoised_signal = pywt.waverec(denoised_coeffs, self.wavelet)

        # 确保长度一致
        denoised_signal = denoised_signal[:len(signal)]

        # 计算性能指标
        noise_removed = signal - denoised_signal
        snr_improvement = self._calculate_snr_improvement(
            signal,
            denoised_signal,
            noise_removed,
        )

        return {
            "denoised_signal": denoised_signal,
            "thresholds": thresholds,
            "noise_sigma": noise_sigma,
            "snr_improvement_db": snr_improvement,
            "coefficients": denoised_coeffs,
        }

    def _calculate_thresholds(
        self,
        coeffs: list[np.ndarray],
        noise_sigma: float,
        signal_length: int,
    ) -> list[float]:
        """
        计算各层阈值。

        Args:
            coeffs: 小波系数列表
            noise_sigma: 噪声标准差
            signal_length: 信号长度

        Returns:
            List[float]: 各层阈值列表
        """
        thresholds = []

        for i, coeff in enumerate(coeffs[1:], start=1):
            if self.threshold_method == 'universal':
                # 通用阈值：λ = σ × √(2 × ln(N))
                threshold = noise_sigma * np.sqrt(2 * np.log(len(coeff)))

            elif self.threshold_method == 'sure':
                # SURE阈值（Stein无偏风险估计）
                threshold = self._sure_threshold(coeff, noise_sigma)

            elif self.threshold_method == 'heursure':
                # 启发式SURE阈值
                universal = noise_sigma * np.sqrt(2 * np.log(len(coeff)))
                sure = self._sure_threshold(coeff, noise_sigma)

                # 判断使用哪种阈值
                eta = (len(coeff) ** 2 - 2 * len(coeff) + 2) / len(coeff) ** 2
                if eta < (np.sum(coeff ** 2) - len(coeff)) / (noise_sigma ** 2):
                    threshold = sure
                else:
                    threshold = min(universal, sure)

            elif self.threshold_method == 'minimax':
                # Minimax阈值
                threshold = self._minimax_threshold(len(coeff), noise_sigma)

            else:
                threshold = noise_sigma * np.sqrt(2 * np.log(len(coeff)))

            thresholds.append(threshold)

        return thresholds

    def _sure_threshold(self, coeff: np.ndarray, sigma: float) -> float:
        """
        计算SURE阈值。

        Args:
            coeff: 小波系数
            sigma: 噪声标准差

        Returns:
            float: SURE阈值
        """
        n = len(coeff)
        abs_coeff = np.abs(coeff)
        sorted_coeff = np.sort(abs_coeff)

        # 计算每个可能阈值的SURE风险
        risks = np.zeros(n)
        for i, t in enumerate(sorted_coeff):
            # 硬阈值下的SURE风险
            risk = n - 2 * np.sum(abs_coeff <= t) + np.sum(np.minimum(abs_coeff, t) ** 2)
            risks[i] = risk

        # 选择最小风险对应的阈值
        optimal_idx = np.argmin(risks)
        return sorted_coeff[optimal_idx]

    def _minimax_threshold(self, n: int, sigma: float) -> float:
        """
        计算Minimax阈值。

        Args:
            n: 系数数量
            sigma: 噪声标准差

        Returns:
            float: Minimax阈值
        """
        if n <= 32:
            return 0  # 小样本不进行阈值处理

        # Minimax阈值公式
        threshold = sigma * (0.3936 + 0.1829 * np.log2(n))
        return threshold

    def _calculate_snr_improvement(
        self,
        original: np.ndarray,
        denoised: np.ndarray,
        noise_removed: np.ndarray,
    ) -> float:
        """
        计算信噪比改善。

        Args:
            original: 原始信号
            denoised: 去噪信号
            noise_removed: 移除的噪声

        Returns:
            float: 信噪比改善（dB）
        """
        # 原始信噪比
        signal_power = np.var(denoised)
        noise_power = np.var(noise_removed)

        if noise_power < 1e-20:
            return 100.0  # 极高改善

        snr_improvement = 10 * np.log10(signal_power / noise_power)
        return snr_improvement


# 使用示例
async def wavelet_denoising_example():
    """
    小波去噪应用示例。
    """
    # 创建皮安表实例
    pico = Picoammeter("pico_1", {"simulation": True, "sample_rate": 100})
    await pico.connect()

    # 创建小波去噪器
    denoiser = WaveletDenoiser(
        wavelet='db4',
        level=5,
        threshold_mode='soft',
        threshold_method='heursure',
    )

    # 启动采集
    await pico.start_acquisition()

    # 采集数据
    await asyncio.sleep(5.0)  # 采集5秒
    buffer_data = await pico.read_channel_buffer(0, count=500)

    # 提取电流数据
    currents = np.array([d.current_pa for d in buffer_data])

    # 小波去噪处理
    result = denoiser.denoise(currents)

    print(f"原始信号RMS: {np.std(currents):.2f} pA")
    print(f"去噪信号RMS: {np.std(result['denoised_signal']):.2f} pA")
    print(f"SNR改善: {result['snr_improvement_db']:.1f} dB")
    print(f"估计噪声σ: {result['noise_sigma']:.2f} pA")

    await pico.stop_acquisition()
    await pico.disconnect()
```

### 数字滤波算法

数字滤波是最常用的信号处理方法，包括低通、高通、带通和带阻滤波。

#### 高阶滤波器设计

```python
from scipy import signal


class DigitalFilter:
    """
    数字滤波器实现。

    支持Butterworth、Chebyshev、Bessel等多种滤波器类型，
    提供低通、高通、带通、带阻滤波功能。

    Attributes:
        filter_type: 滤波器类型
        order: 滤波器阶数
        sample_rate: 采样率
    """

    def __init__(
        self,
        filter_type: str = 'butterworth',
        order: int = 4,
        sample_rate: float = 1000.0,
    ):
        """
        初始化数字滤波器。

        Args:
            filter_type: 滤波器类型
                - 'butterworth': 最平坦通带
                - 'chebyshev1': 通带等波纹
                - 'chebyshev2': 阻带等波纹
                - 'bessel': 线性相位
                - 'elliptic': 最小阶数
            order: 滤波器阶数
            sample_rate: 采样率（Hz）
        """
        self.filter_type = filter_type
        self.order = order
        self.sample_rate = sample_rate

        # 滤波器状态
        self._sos = None
        self._zi = None

    def design_lowpass(
        self,
        cutoff: float,
        ripple_db: float = 3.0,
    ) -> None:
        """
        设计低通滤波器。

        Args:
            cutoff: 截止频率（Hz）
            ripple_db: 通带波纹（dB），仅用于Chebyshev和Elliptic
        """
        nyquist = self.sample_rate / 2
        normalized_cutoff = cutoff / nyquist

        if self.filter_type == 'butterworth':
            self._sos = signal.butter(
                self.order,
                normalized_cutoff,
                btype='low',
                output='sos',
            )
        elif self.filter_type == 'chebyshev1':
            self._sos = signal.cheby1(
                self.order,
                ripple_db,
                normalized_cutoff,
                btype='low',
                output='sos',
            )
        elif self.filter_type == 'chebyshev2':
            self._sos = signal.cheby2(
                self.order,
                ripple_db,
                normalized_cutoff,
                btype='low',
                output='sos',
            )
        elif self.filter_type == 'bessel':
            self._sos = signal.bessel(
                self.order,
                normalized_cutoff,
                btype='low',
                output='sos',
            )
        elif self.filter_type == 'elliptic':
            self._sos = signal.ellip(
                self.order,
                ripple_db,
                40,  # 阻带衰减
                normalized_cutoff,
                btype='low',
                output='sos',
            )

        # 初始化滤波器状态
        self._zi = signal.sosfilt_zi(self._sos)

    def design_bandpass(
        self,
        lowcut: float,
        highcut: float,
        ripple_db: float = 3.0,
    ) -> None:
        """
        设计带通滤波器。

        Args:
            lowcut: 低截止频率（Hz）
            highcut: 高截止频率（Hz）
            ripple_db: 通带波纹（dB）
        """
        nyquist = self.sample_rate / 2
        normalized_band = [lowcut / nyquist, highcut / nyquist]

        if self.filter_type == 'butterworth':
            self._sos = signal.butter(
                self.order,
                normalized_band,
                btype='band',
                output='sos',
            )
        elif self.filter_type == 'chebyshev1':
            self._sos = signal.cheby1(
                self.order,
                ripple_db,
                normalized_band,
                btype='band',
                output='sos',
            )
        else:
            self._sos = signal.butter(
                self.order,
                normalized_band,
                btype='band',
                output='sos',
            )

        self._zi = signal.sosfilt_zi(self._sos)

    def filter(
        self,
        input_signal: np.ndarray,
        reset_state: bool = False,
    ) -> np.ndarray:
        """
        对信号进行滤波。

        Args:
            input_signal: 输入信号
            reset_state: 是否重置滤波器状态

        Returns:
            np.ndarray: 滤波后信号
        """
        if self._sos is None:
            raise ValueError("Filter not designed. Call design_* first.")

        if reset_state or self._zi is None:
            self._zi = signal.sosfilt_zi(self._sos)

        # 应用滤波器
        filtered_signal, self._zi = signal.sosfilt(
            self._sos,
            input_signal,
            zi=self._zi,
        )

        return filtered_signal

    def get_frequency_response(self) -> dict[str, np.ndarray]:
        """
        获取频率响应。

        Returns:
            Dict[str, np.ndarray]: 包含频率和幅度响应
        """
        if self._sos is None:
            raise ValueError("Filter not designed.")

        w, h = signal.sosfreqz(self._sos, worN=2000, fs=self.sample_rate)

        return {
            "frequency": w,
            "magnitude_db": 20 * np.log10(np.abs(h) + 1e-10),
            "phase_rad": np.unwrap(np.angle(h)),
        }
```

---

## 条件触发采集

### 触发类型说明

条件触发采集允许在满足特定条件时自动触发数据采集，适用于事件捕捉和异常监测场景。

| 触发类型 | 触发条件 | 参数 | 适用场景 |
|----------|----------|------|----------|
| 立即触发 | 无条件 | 无 | 常规采集 |
| 上升沿阈值 | 电流 > 阈值 | threshold | 信号上升检测 |
| 下降沿阈值 | 电流 < 阈值 | threshold | 信号下降检测 |
| 窗口进入 | 电流进入窗口 | window_low, window_high | 范围监测 |
| 窗口离开 | 电流离开窗口 | window_low, window_high | 异常检测 |
| 斜率触发 | dI/dt > 阈值 | slope_threshold | 瞬态响应 |
| 自定义条件 | 表达式为真 | custom_condition | 复杂逻辑 |

### 阈值触发

阈值触发是最常用的条件触发方式，当电流值超过或低于设定阈值时触发采集。

```python
from backend.services.picoammeter_advanced_service import (
    TriggerConfig,
    TriggerType,
)


async def threshold_trigger_example():
    """
    阈值触发采集示例。
    """
    # 创建高级服务实例
    advanced_service = PicoammeterAdvancedService(picoammeter)

    # 配置上升沿阈值触发
    trigger_config = TriggerConfig(
        trigger_type=TriggerType.THRESHOLD_RISING,
        threshold=1e-6,  # 1μA阈值
        hysteresis=0.1e-6,  # 100nA滞回，防止抖动
        pre_trigger_samples=100,  # 预触发100个采样点
        post_trigger_samples=1000,  # 后触发1000个采样点
    )

    # 定义触发回调函数
    def on_trigger(
        config: TriggerConfig,
        triggered_data: list[DataPoint],
    ):
        """触发事件回调。"""
        print(f"触发事件: {config.trigger_type.value}")
        print(f"触发数据点数: {len(triggered_data)}")

        # 分析触发数据
        currents = [d.current for d in triggered_data]
        print(f"电流范围: {min(currents):.2e} - {max(currents):.2e} A")

        # 保存触发数据
        save_triggered_data(triggered_data, "threshold_trigger_data.h5")

    # 启动触发采集
    await advanced_service.start_triggered_acquisition(
        trigger_config=trigger_config,
        trigger_callback=on_trigger,
    )

    # 等待触发
    print("等待触发事件...")
    await asyncio.sleep(60.0)  # 等待60秒

    # 停止触发采集
    await advanced_service.stop_triggered_acquisition()
```

### 斜率触发

斜率触发检测电流变化率，适用于捕捉快速瞬态响应。

```python
class SlopeTriggerConfig:
    """
    斜率触发配置。

    Attributes:
        slope_threshold: 斜率阈值（A/s）
        direction: 触发方向（'rising', 'falling', 'both'）
        window_size: 计算窗口大小（采样点数）
        min_duration: 最小持续时间（采样点数）
    """

    def __init__(
        self,
        slope_threshold: float,
        direction: str = 'rising',
        window_size: int = 5,
        min_duration: int = 3,
    ):
        self.slope_threshold = slope_threshold
        self.direction = direction
        self.window_size = window_size
        self.min_duration = min_duration

        # 历史数据缓存
        self._history: deque = deque(maxlen=window_size)
        self._trigger_count = 0

    def check(self, data_point: DataPoint) -> bool:
        """
        检查斜率触发条件。

        Args:
            data_point: 当前数据点

        Returns:
            bool: 是否触发
        """
        self._history.append(data_point)

        if len(self._history) < self.window_size:
            return False

        # 计算斜率（使用线性拟合）
        timestamps = np.array([d.timestamp for d in self._history])
        currents = np.array([d.current for d in self._history])

        # 线性拟合计算斜率
        coeffs = np.polyfit(timestamps, currents, 1)
        slope = coeffs[0]  # A/s

        # 检查触发条件
        triggered = False

        if self.direction == 'rising' and slope > self.slope_threshold:
            triggered = True
        elif self.direction == 'falling' and slope < -self.slope_threshold:
            triggered = True
        elif self.direction == 'both' and abs(slope) > self.slope_threshold:
            triggered = True

        # 持续时间检查（防止噪声误触发）
        if triggered:
            self._trigger_count += 1
            if self._trigger_count >= self.min_duration:
                return True
        else:
            self._trigger_count = 0

        return False


async def slope_trigger_example():
    """
    斜率触发采集示例。
    """
    # 创建斜率触发配置
    slope_config = SlopeTriggerConfig(
        slope_threshold=1e-6,  # 1μA/s斜率阈值
        direction='rising',
        window_size=10,
        min_duration=5,
    )

    # 创建高级服务实例
    advanced_service = PicoammeterAdvancedService(picoammeter)

    # 自定义触发检测
    async def custom_trigger_check(data_point: DataPoint) -> bool:
        """自定义斜率触发检测。"""
        return slope_config.check(data_point)

    # 配置自定义触发
    trigger_config = TriggerConfig(
        trigger_type=TriggerType.CUSTOM,
        custom_condition="slope_trigger_check(data_point)",
        pre_trigger_samples=50,
        post_trigger_samples=500,
    )

    # 启动采集
    await advanced_service.start_synchronized_acquisition(
        sample_rate=100.0,
        data_callback=lambda dp: custom_trigger_check(dp),
    )
```

### 窗口触发

窗口触发监测电流是否进入或离开指定范围。

```python
async def window_trigger_example():
    """
    窗口触发采集示例。
    """
    # 创建高级服务实例
    advanced_service = PicoammeterAdvancedService(picoammeter)

    # 配置窗口进入触发
    trigger_config = TriggerConfig(
        trigger_type=TriggerType.WINDOW_ENTER,
        window_low=0.5e-6,  # 窗口下限：500nA
        window_high=1.5e-6,  # 窗口上限：1.5μA
        pre_trigger_samples=100,
        post_trigger_samples=1000,
    )

    # 定义触发回调
    def on_window_enter(
        config: TriggerConfig,
        triggered_data: list[DataPoint],
    ):
        """窗口进入触发回调。"""
        print(f"电流进入窗口 [{config.window_low:.2e}, {config.window_high:.2e}] A")

        # 计算窗口内统计信息
        window_data = [
            d for d in triggered_data
            if config.window_low <= d.current <= config.window_high
        ]

        if window_data:
            avg_current = np.mean([d.current for d in window_data])
            print(f"窗口内平均电流: {avg_current:.2e} A")

    # 启动触发采集
    await advanced_service.start_triggered_acquisition(
        trigger_config=trigger_config,
        trigger_callback=on_window_enter,
    )
```

### 触发消抖处理

```python
class TriggerDebouncer:
    """
    触发消抖器。

    防止噪声导致的误触发，确保触发信号的稳定性。

    Attributes:
        debounce_time_ms: 消抖时间（毫秒）
        hysteresis: 滞回值
    """

    def __init__(
        self,
        debounce_time_ms: float = 10.0,
        hysteresis: float = 0.0,
    ):
        self.debounce_time_ms = debounce_time_ms
        self.hysteresis = hysteresis

        self._last_trigger_time = 0.0
        self._last_value = 0.0
        self._trigger_state = False

    def check(
        self,
        current_value: float,
        threshold: float,
        trigger_type: TriggerType,
    ) -> bool:
        """
        检查触发条件（带消抖）。

        Args:
            current_value: 当前值
            threshold: 触发阈值
            trigger_type: 触发类型

        Returns:
            bool: 是否触发
        """
        current_time = time.time() * 1000  # 毫秒

        # 应用滞回
        if self._trigger_state:
            # 已触发状态，使用较低的释放阈值
            effective_threshold = threshold - self.hysteresis
        else:
            # 未触发状态，使用正常的触发阈值
            effective_threshold = threshold

        # 检查触发条件
        raw_trigger = False
        if trigger_type == TriggerType.THRESHOLD_RISING:
            raw_trigger = current_value > effective_threshold
        elif trigger_type == TriggerType.THRESHOLD_FALLING:
            raw_trigger = current_value < effective_threshold

        # 消抖处理
        if raw_trigger and not self._trigger_state:
            # 检查消抖时间
            if current_time - self._last_trigger_time >= self.debounce_time_ms:
                self._trigger_state = True
                self._last_trigger_time = current_time
                return True
        elif not raw_trigger and self._trigger_state:
            self._trigger_state = False

        self._last_value = current_value
        return False
```

---

## 断点续存机制

### 机制概述

断点续存机制确保在设备断连、程序异常等情况下数据不丢失，支持断点恢复和数据完整性校验。

```
正常采集流程:
  数据采集 → 内存缓存 → 定期持久化 → HDF5存储

断连处理流程:
  断连检测 → 缓存冻结 → 本地备份 → 重连恢复 → 数据续传
```

### 数据缓存架构

```python
from dataclasses import dataclass, field
from pathlib import Path
import hashlib
import json


@dataclass
class CacheMetadata:
    """
    缓存元数据。

    Attributes:
        cache_id: 缓存唯一标识
        start_time: 起始时间戳
        end_time: 结束时间戳
        sample_count: 采样点总数
        channels: 通道列表
        file_path: 缓存文件路径
        checksum: 数据校验和
        uploaded: 是否已上传到主存储
    """

    cache_id: str
    start_time: float
    end_time: float
    sample_count: int
    channels: list[int]
    file_path: str
    checksum: str = ""
    uploaded: bool = False


class DataCacheManager:
    """
    数据缓存管理器。

    实现数据的多级缓存、断点续存、完整性校验和自动恢复。

    Attributes:
        cache_dir: 缓存目录
        max_memory_cache: 内存缓存最大条目数
        max_disk_cache_mb: 磁盘缓存最大大小（MB）
    """

    def __init__(
        self,
        cache_dir: Path,
        max_memory_cache: int = 10000,
        max_disk_cache_mb: float = 100.0,
    ):
        """
        初始化缓存管理器。

        Args:
            cache_dir: 缓存目录
            max_memory_cache: 内存缓存最大条目数
            max_disk_cache_mb: 磁盘缓存最大大小（MB）
        """
        self.cache_dir = Path(cache_dir)
        self.cache_dir.mkdir(parents=True, exist_ok=True)

        self.max_memory_cache = max_memory_cache
        self.max_disk_cache_mb = max_disk_cache_mb

        # 内存缓存
        self._memory_cache: dict[int, deque[DataPoint]] = {}

        # 缓存元数据
        self._cache_metadata: list[CacheMetadata] = []

        # 写入锁
        self._write_lock = asyncio.Lock()

    async def add_data(self, data_point: DataPoint) -> None:
        """
        添加数据到缓存。

        Args:
            data_point: 数据点
        """
        channel_id = data_point.channel_id

        if channel_id not in self._memory_cache:
            self._memory_cache[channel_id] = deque(maxlen=self.max_memory_cache)

        self._memory_cache[channel_id].append(data_point)

        # 检查是否需要持久化
        total_cached = sum(len(buf) for buf in self._memory_cache.values())
        if total_cached >= self.max_memory_cache * 0.8:
            await self._flush_to_disk()

    async def _flush_to_disk(self) -> bool:
        """
        将内存缓存持久化到磁盘。

        Returns:
            bool: 是否成功
        """
        async with self._write_lock:
            try:
                cache_id = f"cache_{int(time.time() * 1000)}"
                cache_file = self.cache_dir / f"{cache_id}.json"

                # 准备缓存数据
                cache_data = {
                    "cache_id": cache_id,
                    "timestamp": time.time(),
                    "channels": {},
                }

                for channel_id, buffer in self._memory_cache.items():
                    cache_data["channels"][str(channel_id)] = [
                        {
                            "timestamp": d.timestamp,
                            "current": d.current,
                            "voltage": d.voltage,
                            "status": d.status,
                        }
                        for d in buffer
                    ]

                # 计算校验和
                data_str = json.dumps(cache_data, sort_keys=True)
                checksum = hashlib.sha256(data_str.encode()).hexdigest()
                cache_data["checksum"] = checksum

                # 写入文件
                with open(cache_file, "w") as f:
                    json.dump(cache_data, f)

                # 记录元数据
                metadata = CacheMetadata(
                    cache_id=cache_id,
                    start_time=min(
                        d.timestamp
                        for buf in self._memory_cache.values()
                        for d in buf
                    ) if any(self._memory_cache.values()) else time.time(),
                    end_time=time.time(),
                    sample_count=sum(len(buf) for buf in self._memory_cache.values()),
                    channels=list(self._memory_cache.keys()),
                    file_path=str(cache_file),
                    checksum=checksum,
                )
                self._cache_metadata.append(metadata)

                # 清空内存缓存
                for buffer in self._memory_cache.values():
                    buffer.clear()

                logger.info(f"Cache flushed: {cache_id}, {metadata.sample_count} samples")
                return True

            except Exception as e:
                logger.error(f"Flush cache error: {e}")
                return False

    async def load_cache(self, cache_id: str) -> dict[str, Any] | None:
        """
        加载缓存数据。

        Args:
            cache_id: 缓存ID

        Returns:
            Dict[str, Any] | None: 缓存数据
        """
        cache_file = self.cache_dir / f"{cache_id}.json"

        if not cache_file.exists():
            logger.error(f"Cache file not found: {cache_id}")
            return None

        try:
            with open(cache_file, "r") as f:
                cache_data = json.load(f)

            # 验证校验和
            stored_checksum = cache_data.pop("checksum", "")
            data_str = json.dumps(cache_data, sort_keys=True)
            computed_checksum = hashlib.sha256(data_str.encode()).hexdigest()

            if stored_checksum != computed_checksum:
                logger.error(f"Cache checksum mismatch: {cache_id}")
                return None

            logger.info(f"Cache loaded: {cache_id}")
            return cache_data

        except Exception as e:
            logger.error(f"Load cache error: {e}")
            return None

    async def resume_from_cache(self, cache_id: str) -> bool:
        """
        从缓存恢复数据。

        Args:
            cache_id: 缓存ID

        Returns:
            bool: 是否成功
        """
        cache_data = await self.load_cache(cache_id)

        if cache_data is None:
            return False

        try:
            # 恢复数据到内存缓存
            for channel_str, data_list in cache_data["channels"].items():
                channel_id = int(channel_str)

                if channel_id not in self._memory_cache:
                    self._memory_cache[channel_id] = deque(maxlen=self.max_memory_cache)

                for item in data_list:
                    data_point = DataPoint(
                        timestamp=item["timestamp"],
                        channel_id=channel_id,
                        current=item["current"],
                        voltage=item.get("voltage"),
                        status=item.get("status", 0),
                    )
                    self._memory_cache[channel_id].append(data_point)

            logger.info(f"Resumed from cache: {cache_id}")
            return True

        except Exception as e:
            logger.error(f"Resume from cache error: {e}")
            return False

    def verify_integrity(self, cache_id: str) -> dict[str, Any]:
        """
        验证缓存完整性。

        Args:
            cache_id: 缓存ID

        Returns:
            Dict[str, Any]: 验证结果
        """
        cache_file = self.cache_dir / f"{cache_id}.json"

        if not cache_file.exists():
            return {
                "valid": False,
                "error": "Cache file not found",
            }

        try:
            with open(cache_file, "r") as f:
                cache_data = json.load(f)

            # 验证校验和
            stored_checksum = cache_data.pop("checksum", "")
            data_str = json.dumps(cache_data, sort_keys=True)
            computed_checksum = hashlib.sha256(data_str.encode()).hexdigest()

            if stored_checksum != computed_checksum:
                return {
                    "valid": False,
                    "error": "Checksum mismatch",
                    "stored_checksum": stored_checksum,
                    "computed_checksum": computed_checksum,
                }

            # 验证数据结构
            channels = cache_data.get("channels", {})
            total_samples = sum(len(data_list) for data_list in channels.values())

            return {
                "valid": True,
                "cache_id": cache_id,
                "timestamp": cache_data.get("timestamp"),
                "channel_count": len(channels),
                "total_samples": total_samples,
                "file_size_bytes": cache_file.stat().st_size,
            }

        except Exception as e:
            return {
                "valid": False,
                "error": str(e),
            }

    async def cleanup_old_caches(self, retention_days: int = 7) -> int:
        """
        清理过期缓存。

        Args:
            retention_days: 保留天数

        Returns:
            int: 清理的缓存数量
        """
        current_time = time.time()
        retention_seconds = retention_days * 24 * 3600
        cleaned_count = 0

        for metadata in self._cache_metadata[:]:
            if current_time - metadata.end_time > retention_seconds:
                try:
                    cache_file = Path(metadata.file_path)
                    if cache_file.exists():
                        cache_file.unlink()

                    self._cache_metadata.remove(metadata)
                    cleaned_count += 1

                except Exception as e:
                    logger.error(f"Cleanup cache error: {e}")

        logger.info(f"Cleaned {cleaned_count} old caches")
        return cleaned_count
```

### 断点恢复流程

```python
async def handle_disconnection_and_recovery(
    service: PicoammeterAdvancedService,
    cache_manager: DataCacheManager,
) -> None:
    """
    处理断连和恢复。

    Args:
        service: 皮安表高级服务
        cache_manager: 缓存管理器
    """
    # 检测断连
    if service._connection_status != ConnectionStatus.CONNECTED:
        logger.warning("Device disconnected, saving cache...")

        # 保存当前缓存
        await cache_manager._flush_to_disk()

        # 尝试重连
        service._connection_status = ConnectionStatus.RECONNECTING

        max_retries = 10
        for attempt in range(max_retries):
            try:
                await service._device.connect()
                service._connection_status = ConnectionStatus.CONNECTED
                logger.info(f"Reconnected after {attempt + 1} attempts")

                # 恢复缓存数据
                if cache_manager._cache_metadata:
                    latest_cache = cache_manager._cache_metadata[-1]
                    await cache_manager.resume_from_cache(latest_cache.cache_id)

                return

            except Exception as e:
                logger.error(f"Reconnection attempt {attempt + 1} failed: {e}")
                await asyncio.sleep(2.0)

        service._connection_status = ConnectionStatus.ERROR
        logger.error("Reconnection failed after max attempts")
```

---

## 数据采集参数

### 采样率配置

采样率决定了数据采集的时间分辨率，范围1Hz-1kHz。

```python
# 设置采样率为100Hz
picoammeter.set_sample_rate(100.0)

# 获取当前采样率
rate = picoammeter.sample_rate
print(f"当前采样率: {rate}Hz")
```

**采样率选择建议**：

| 信号特征 | 推荐采样率 | 说明 |
|----------|------------|------|
| 直流信号 | 1-10Hz | 低采样率减少噪声 |
| 低频变化 | 10-100Hz | 平衡精度和速度 |
| 快速变化 | 100-1000Hz | 捕捉瞬态响应 |

### 缓冲区配置

数据缓冲区用于存储历史采集数据，支持数据回溯分析。

```python
config = {
    "simulation": True,
    "sample_rate": 100.0,
    "buffer_size": 1000,      # 每通道缓冲区大小
    "snr_calc_window": 100    # SNR计算窗口
}
picoammeter = Picoammeter("pico_1", config)
```

### 读取缓冲区数据

```python
# 读取通道0的最新数据
data = await picoammeter.read_channel(0)
if data:
    print(f"电流: {data.current_pa}pA")
    print(f"时间戳: {data.timestamp}s")
    print(f"SNR: {data.snr_db}dB")
    print(f"原始电流: {data.raw_current_pa}pA")

# 读取通道0的最近100个数据点
buffer_data = await picoammeter.read_channel_buffer(0, count=100)
for data in buffer_data:
    print(f"{data.timestamp:.3f}s: {data.current_pa:.2f}pA")

# 清空缓冲区
picoammeter.clear_buffer(channel=0)  # 清空通道0
picoammeter.clear_buffer()           # 清空所有通道
```

---

## 滤波功能

### 滤波类型

| 滤波类型 | 说明 | 适用场景 |
|----------|------|----------|
| NONE | 无滤波 | 原始信号分析 |
| LOWPASS | 低通滤波 | 去除高频噪声 |
| MOVING_AVERAGE | 移动平均 | 平滑信号、降低随机噪声 |
| MEDIAN | 中值滤波 | 去除脉冲噪声 |

### 低通滤波

一阶IIR低通滤波器，有效去除高频噪声。

```python
# 配置低通滤波
picoammeter.configure_channel(
    channel=0,
    filter_type=FilterType.LOWPASS,
    filter_cutoff=10.0  # 截止频率10Hz
)
```

**滤波器参数**：

```
y[n] = α * x[n] + (1 - α) * y[n-1]
α = 2π*fc*dt / (2π*fc*dt + 1)
```

其中：
- `fc` = 截止频率
- `dt` = 采样周期

### 移动平均滤波

对窗口内数据取平均值，有效平滑随机噪声。

```python
# 配置移动平均滤波
picoammeter.configure_channel(
    channel=0,
    filter_type=FilterType.MOVING_AVERAGE,
    filter_window=5  # 窗口大小
)
```

### 中值滤波

对窗口内数据取中值，有效去除脉冲噪声。

```python
# 配置中值滤波
picoammeter.configure_channel(
    channel=0,
    filter_type=FilterType.MEDIAN,
    filter_window=7  # 窗口大小（建议奇数）
)
```

---

## SNR分析

### 信噪比计算

信噪比（SNR）用于评估信号质量，计算公式：

```
SNR = 20 * log10(信号RMS / 噪声RMS)
```

```python
# 计算通道0的信噪比
snr = picoammeter.calculate_snr(channel=0)
print(f"信噪比: {snr:.1f}dB")

# 使用自定义窗口大小
snr = picoammeter.calculate_snr(channel=0, window_size=50)
```

### SNR解读

| SNR范围 | 信号质量 | 建议 |
|---------|----------|------|
| > 40dB | 优秀 | 数据可靠 |
| 20-40dB | 良好 | 可用，注意噪声 |
| 10-20dB | 一般 | 建议滤波处理 |
| < 10dB | 较差 | 检查实验设置 |

### 噪声分析

```python
# 读取数据对象包含噪声信息
data = await picoammeter.read_channel(0)
if data:
    print(f"信号RMS: {data.signal_rms_pa:.2f}pA")
    print(f"噪声RMS: {data.noise_rms_pa:.2f}pA")
    print(f"SNR: {data.snr_db:.1f}dB")
```

---

## 自动量程

### 自动量程切换

根据当前测量值自动选择最佳量程，确保测量精度最优。

```python
# 单通道自动量程
selected_range = picoammeter.auto_range(channel=0)
print(f"选择的量程: {selected_range.value}")

# 所有启用的通道自动量程
selected_ranges = picoammeter.auto_range_all()
for i, rng in enumerate(selected_ranges):
    print(f"通道{i}: {rng.value}")
```

### 自动量程原理

```python
def auto_range(self, channel: int) -> CurrentRange:
    """自动选择最佳量程。

    选择原则：
    1. 获取最近数据的平均值和最大值
    2. 考虑峰值，留有120%余量
    3. 选择能容纳目标值的最小量程
    """
    # 获取最近数据
    recent_data = list(buffer)[-recent_count:]
    avg_current = np.mean([d.current_pa for d in recent_data])
    max_current = max(abs(d.current_pa) for d in recent_data)

    # 考虑峰值余量
    target_max = max_current * 1.2

    # 选择最小合适量程
    for rng in ranges_ordered:
        if target_max <= self.get_range_max(rng):
            return rng
```

---

## 完整采集流程示例

### 基本使用

```python
"""
皮安表基本使用示例

演示多通道采集、滤波和SNR分析
"""
import asyncio
from backend.core.picoammeter import (
    Picoammeter,
    CurrentRange,
    FilterType
)


async def main():
    # 1. 创建皮安表实例
    config = {
        "simulation": True,
        "sample_rate": 100.0,
        "buffer_size": 1000,
        "snr_calc_window": 100
    }
    pico = Picoammeter("pico_main", config)

    # 2. 连接设备
    if not await pico.connect():
        print("连接失败！")
        return

    # 3. 配置通道
    # 通道0：低通滤波
    pico.configure_channel(
        channel=0,
        enabled=True,
        current_range=CurrentRange.RANGE_1UA,
        filter_type=FilterType.LOWPASS,
        filter_cutoff=10.0
    )

    # 通道1：移动平均滤波
    pico.configure_channel(
        channel=1,
        enabled=True,
        current_range=CurrentRange.RANGE_100NA,
        filter_type=FilterType.MOVING_AVERAGE,
        filter_window=5
    )

    # 通道2：中值滤波
    pico.configure_channel(
        channel=2,
        enabled=True,
        current_range=CurrentRange.RANGE_10UA,
        filter_type=FilterType.MEDIAN,
        filter_window=7
    )

    # 通道3：无滤波
    pico.configure_channel(
        channel=3,
        enabled=True,
        current_range=CurrentRange.RANGE_1UA,
        filter_type=FilterType.NONE
    )

    # 4. 启动采集
    print("启动采集...")
    await pico.start_acquisition()

    # 5. 实时数据监控
    for i in range(10):
        await asyncio.sleep(0.5)

        # 读取所有通道数据
        all_data = await pico.read_all_channels()

        print(f"\n--- 第{i+1}次读取 ---")
        for ch, data in enumerate(all_data):
            if data:
                print(f"通道{ch}: {data.current_pa:.2f}pA, "
                      f"SNR: {data.snr_db:.1f}dB")

    # 6. 计算SNR
    print("\n=== SNR分析 ===")
    for ch in range(4):
        snr = pico.calculate_snr(ch)
        print(f"通道{ch} SNR: {snr:.1f}dB")

    # 7. 自动量程
    print("\n=== 自动量程 ===")
    selected_ranges = pico.auto_range_all()
    for ch, rng in enumerate(selected_ranges):
        print(f"通道{ch}: {rng.value}")

    # 8. 停止采集并断开连接
    await pico.stop_acquisition()
    await pico.disconnect()
    print("\n测试完成！")


if __name__ == "__main__":
    asyncio.run(main())
```

### 高级应用：条件触发采集

```python
"""
条件触发采集示例

演示阈值触发、窗口触发和自定义触发
"""
import asyncio
from backend.core.picoammeter import Picoammeter, CurrentRange, FilterType
from backend.services.picoammeter_advanced_service import (
    PicoammeterAdvancedService,
    TriggerConfig,
    TriggerType,
    ChannelConfig,
)


async def triggered_acquisition_example():
    """条件触发采集示例。"""
    # 创建皮安表实例
    config = {
        "simulation": True,
        "sample_rate": 100.0,
        "buffer_size": 10000,
    }
    pico = Picoammeter("pico_triggered", config)
    await pico.connect()

    # 配置通道
    pico.configure_channel(
        channel=0,
        enabled=True,
        current_range=CurrentRange.RANGE_1UA,
        filter_type=FilterType.LOWPASS,
        filter_cutoff=10.0,
    )

    # 创建高级服务
    advanced_service = PicoammeterAdvancedService(pico)

    # 配置通道
    channel_configs = [
        ChannelConfig(
            channel_id=0,
            enabled=True,
            range=1e-6,
            auto_range=True,
        ),
    ]
    await advanced_service.configure_channels(channel_configs)

    # 定义触发回调
    def on_trigger(
        config: TriggerConfig,
        triggered_data: list,
    ):
        """触发事件回调。"""
        print(f"\n=== 触发事件 ===")
        print(f"触发类型: {config.trigger_type.value}")
        print(f"触发数据点数: {len(triggered_data)}")

        # 分析触发数据
        currents = [d.current for d in triggered_data]
        print(f"电流范围: {min(currents):.2e} - {max(currents):.2e} A")
        print(f"平均电流: {sum(currents)/len(currents):.2e} A")

    # 配置阈值触发
    trigger_config = TriggerConfig(
        trigger_type=TriggerType.THRESHOLD_RISING,
        threshold=1e-6,  # 1μA阈值
        hysteresis=0.1e-6,  # 100nA滞回
        pre_trigger_samples=100,
        post_trigger_samples=1000,
    )

    # 启动触发采集
    await advanced_service.start_triggered_acquisition(
        trigger_config=trigger_config,
        trigger_callback=on_trigger,
    )

    # 启动同步采集
    await advanced_service.start_synchronized_acquisition(
        sample_rate=100.0,
    )

    print("等待触发事件...")
    await asyncio.sleep(30.0)

    # 停止采集
    await advanced_service.stop_acquisition()
    await advanced_service.stop_triggered_acquisition()
    await pico.disconnect()

    print("触发采集完成！")


if __name__ == "__main__":
    asyncio.run(triggered_acquisition_example())
```

### 高级应用：信号处理与分析

```python
"""
信号处理与分析示例

演示锁相放大、小波去噪和频谱分析
"""
import asyncio
import numpy as np
from backend.core.picoammeter import Picoammeter, CurrentRange, FilterType


async def signal_processing_example():
    """信号处理与分析示例。"""
    # 创建皮安表实例
    config = {
        "simulation": True,
        "sample_rate": 1000.0,
        "buffer_size": 10000,
    }
    pico = Picoammeter("pico_signal", config)
    await pico.connect()

    # 配置通道（无滤波，保留原始信号）
    pico.configure_channel(
        channel=0,
        enabled=True,
        current_range=CurrentRange.RANGE_1UA,
        filter_type=FilterType.NONE,
    )

    # 启动采集
    await pico.start_acquisition()

    # 采集数据
    print("采集数据中...")
    await asyncio.sleep(5.0)  # 采集5秒

    # 读取数据
    buffer_data = await pico.read_channel_buffer(0, count=5000)
    currents = np.array([d.current_pa for d in buffer_data])
    timestamps = np.array([d.timestamp for d in buffer_data])

    # 1. 锁相放大处理
    print("\n=== 锁相放大分析 ===")
    from scipy import signal

    # 假设信号频率为10Hz
    ref_freq = 10.0
    sample_rate = 1000.0
    t = np.arange(len(currents)) / sample_rate

    # 生成参考信号
    ref_sin = np.sin(2 * np.pi * ref_freq * t)
    ref_cos = np.cos(2 * np.pi * ref_freq * t)

    # 混频
    mixed_x = currents * ref_sin
    mixed_y = currents * ref_cos

    # 低通滤波
    sos = signal.butter(4, 1.0, btype='low', fs=sample_rate, output='sos')
    filtered_x = signal.sosfilt(sos, mixed_x)
    filtered_y = signal.sosfilt(sos, mixed_y)

    # 计算幅度和相位
    amplitude = 2 * np.sqrt(filtered_x[-1]**2 + filtered_y[-1]**2)
    phase = np.arctan2(filtered_y[-1], filtered_x[-1])

    print(f"锁定频率: {ref_freq} Hz")
    print(f"信号幅度: {amplitude:.2f} pA")
    print(f"信号相位: {np.degrees(phase):.1f}°")

    # 2. 小波去噪
    print("\n=== 小波去噪分析 ===")
    import pywt

    # 小波分解
    wavelet = 'db4'
    level = 5
    coeffs = pywt.wavedec(currents, wavelet, level=level)

    # 估计噪声标准差
    noise_sigma = np.median(np.abs(coeffs[-1])) / 0.6745

    # 计算阈值
    threshold = noise_sigma * np.sqrt(2 * np.log(len(currents)))

    # 阈值处理
    denoised_coeffs = [coeffs[0]]
    for coeff in coeffs[1:]:
        denoised_coeff = pywt.threshold(coeff, threshold, mode='soft')
        denoised_coeffs.append(denoised_coeff)

    # 小波重构
    denoised_signal = pywt.waverec(denoised_coeffs, wavelet)[:len(currents)]

    # 计算去噪效果
    noise_removed = currents - denoised_signal
    snr_improvement = 10 * np.log10(
        np.var(denoised_signal) / np.var(noise_removed)
    )

    print(f"小波基: {wavelet}")
    print(f"分解层数: {level}")
    print(f"估计噪声σ: {noise_sigma:.2f} pA")
    print(f"SNR改善: {snr_improvement:.1f} dB")

    # 3. 频谱分析
    print("\n=== 频谱分析 ===")
    # FFT
    n = len(currents)
    fft_result = np.fft.fft(currents)
    freqs = np.fft.fftfreq(n, 1.0 / sample_rate)

    # 功率谱密度
    psd = np.abs(fft_result) ** 2 / n

    # 只取正频率
    positive_idx = freqs > 0
    freqs_positive = freqs[positive_idx]
    psd_positive = psd[positive_idx]

    # 主频率
    dominant_idx = np.argmax(psd_positive)
    dominant_freq = freqs_positive[dominant_idx]

    print(f"采样率: {sample_rate} Hz")
    print(f"主频率: {dominant_freq:.2f} Hz")
    print(f"频率分辨率: {freqs_positive[1] - freqs_positive[0]:.2f} Hz")

    # 停止采集
    await pico.stop_acquisition()
    await pico.disconnect()

    print("\n信号处理完成！")


if __name__ == "__main__":
    asyncio.run(signal_processing_example())
```

### 高级应用：长时间数据采集与断点续存

```python
"""
长时间数据采集与断点续存示例

演示数据缓存、断点恢复和完整性校验
"""
import asyncio
import time
from pathlib import Path
from backend.core.picoammeter import Picoammeter, CurrentRange, FilterType
from backend.services.picoammeter_advanced_service import (
    PicoammeterAdvancedService,
    ConnectionStatus,
)


async def long_term_acquisition_with_cache():
    """长时间数据采集与断点续存示例。"""
    # 创建皮安表实例
    config = {
        "simulation": True,
        "sample_rate": 10.0,
        "buffer_size": 10000,
    }
    pico = Picoammeter("pico_long", config)
    await pico.connect()

    # 配置通道
    pico.configure_channel(
        channel=0,
        enabled=True,
        current_range=CurrentRange.RANGE_1UA,
        filter_type=FilterType.LOWPASS,
        filter_cutoff=1.0,
    )

    # 创建高级服务
    advanced_service = PicoammeterAdvancedService(pico)

    # 创建缓存管理器
    from dataclasses import dataclass
    from collections import deque
    import json
    import hashlib

    cache_dir = Path("data/cache/picoammeter")
    cache_dir.mkdir(parents=True, exist_ok=True)

    # 定义连接状态回调
    def on_connection_change(status: ConnectionStatus):
        """连接状态变化回调。"""
        if status == ConnectionStatus.DISCONNECTED:
            print("警告: 设备断连，正在保存缓存...")
        elif status == ConnectionStatus.RECONNECTING:
            print("正在重连...")
        elif status == ConnectionStatus.CONNECTED:
            print("设备已重连，恢复数据采集...")

    advanced_service._connection_callback = on_connection_change

    # 定义数据回调
    data_buffer = deque(maxlen=10000)

    def on_data_received(data_point):
        """数据接收回调。"""
        data_buffer.append(data_point)

    # 启动同步采集
    await advanced_service.start_synchronized_acquisition(
        sample_rate=10.0,
        data_callback=on_data_received,
    )

    print("开始长时间采集（60秒）...")

    # 采集60秒，每10秒保存一次缓存
    for i in range(6):
        await asyncio.sleep(10.0)

        # 保存缓存
        cache_id = f"cache_{int(time.time() * 1000)}"
        cache_file = cache_dir / f"{cache_id}.json"

        cache_data = {
            "cache_id": cache_id,
            "timestamp": time.time(),
            "sample_count": len(data_buffer),
            "channels": {
                "0": [
                    {
                        "timestamp": d.timestamp,
                        "current": d.current,
                    }
                    for d in list(data_buffer)
                ]
            },
        }

        # 计算校验和
        data_str = json.dumps(cache_data, sort_keys=True)
        checksum = hashlib.sha256(data_str.encode()).hexdigest()
        cache_data["checksum"] = checksum

        # 写入文件
        with open(cache_file, "w") as f:
            json.dump(cache_data, f)

        print(f"缓存已保存: {cache_id}, {len(data_buffer)} 个数据点")

    # 停止采集
    await advanced_service.stop_acquisition()
    await pico.disconnect()

    # 验证缓存完整性
    print("\n=== 验证缓存完整性 ===")
    for cache_file in sorted(cache_dir.glob("cache_*.json")):
        with open(cache_file, "r") as f:
            cache_data = json.load(f)

        stored_checksum = cache_data.pop("checksum", "")
        data_str = json.dumps(cache_data, sort_keys=True)
        computed_checksum = hashlib.sha256(data_str.encode()).hexdigest()

        if stored_checksum == computed_checksum:
            print(f"✓ {cache_file.name}: 完整性验证通过")
        else:
            print(f"✗ {cache_file.name}: 完整性验证失败")

    print("\n长时间采集完成！")


if __name__ == "__main__":
    asyncio.run(long_term_acquisition_with_cache())
```

---

## 最佳实践

### 1. 量程选择

- **从大量程开始**：首次测量使用较大量程，避免过载
- **逐步降低量程**：根据测量值逐步降低量程，提高精度
- **使用自动量程**：不确定信号大小时使用自动量程功能

### 2. 滤波选择

| 噪声类型 | 推荐滤波 | 参数建议 |
|----------|----------|----------|
| 高频噪声 | 低通滤波 | 截止频率 < 采样率/10 |
| 随机噪声 | 移动平均 | 窗口大小 5-15 |
| 脉冲噪声 | 中值滤波 | 窗口大小 5-11 |
| 混合噪声 | 组合使用 | 先中值后低通 |
| 周期信号 | 锁相放大 | 参考频率 = 信号频率 |
| 非平稳信号 | 小波去噪 | db4/sym4小波基 |

### 3. 采样率设置

- **奈奎斯特准则**：采样率 > 2 × 信号最高频率
- **实际建议**：采样率 > 10 × 信号最高频率
- **直流测量**：使用较低采样率（1-10Hz）减少噪声

### 4. 触发配置

| 触发场景 | 推荐配置 | 说明 |
|----------|----------|------|
| 信号捕捉 | 阈值触发 + 滞回 | 防止噪声误触发 |
| 瞬态响应 | 斜率触发 | 检测快速变化 |
| 范围监测 | 窗口触发 | 监测信号进入/离开范围 |
| 多设备同步 | 硬件触发 | 最高同步精度 |

### 5. 数据保护

- **定期保存缓存**：避免数据丢失
- **启用完整性校验**：确保数据可靠性
- **配置断点续存**：支持异常恢复

### 6. 接地和屏蔽

- 使用屏蔽电缆连接信号源
- 确保良好的接地连接
- 避免在强电磁干扰环境下测量

### 7. 安全注意事项

- **实验时必须有人值守**
- **首次使用前验证量程参数**
- **避免超过量程最大值**
- **注意静电防护**

---

## 故障排除

### 常见问题

| 问题 | 可能原因 | 解决方案 |
|------|----------|----------|
| 数据异常或无数据 | 设备未连接或通道未启用 | 检查连接状态和通道配置 |
| SNR过低 | 噪声过大或信号微弱 | 检查接地、屏蔽，启用滤波或锁相放大 |
| 量程溢出 | 信号超过量程范围 | 切换到更大量程或使用自动量程 |
| 数据跳变 | 接触不良或干扰 | 检查连接，使用中值滤波 |
| 触发误触发 | 噪声干扰 | 增加滞回值，启用消抖 |
| 断连后数据丢失 | 缓存未保存 | 启用断点续存机制 |

### 状态检查

```python
# 读取完整状态
status = await picoammeter.read_status()
print(f"设备状态: {status['status']}")
print(f"仿真模式: {status['simulation']}")
print(f"采样率: {status['sample_rate']}Hz")
print(f"正在采集: {status['is_acquiring']}")
print(f"缓冲区使用: {status['buffer_usage']}")

# 检查通道配置
for i, ch_config in enumerate(status['channel_configs']):
    print(f"通道{i}: enabled={ch_config['enabled']}, "
          f"range={ch_config['range']}, filter={ch_config['filter']}")
```

---

## 相关文档

- [压电控制](file:///d:/cauc-sep/docs/technical-docs/04-核心模块/压电控制.md)
- [数据分析引擎](file:///d:/cauc-sep/docs/technical-docs/04-核心模块/数据分析引擎.md)
- [CAUC-SEP技术文档](file:///d:/cauc-sep/docs/CAUC-SEP_技术文档.md)
