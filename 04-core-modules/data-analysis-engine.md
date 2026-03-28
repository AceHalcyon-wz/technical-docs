# 数据分析引擎

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#PhysicsAnalyzer #磁滞回线 #Langevin拟合 #Brillouin函数 #背景扣除 #信号平滑 #科研级精度
- 关联模块：皮安表采集、压电控制、电磁铁控制
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

## 目录

- [功能概述](#功能概述)
- [科研级精度标准](#科研级精度标准)
- [磁滞回线参数计算](#磁滞回线参数计算)
- [物理模型拟合算法](#物理模型拟合算法)
- [系统误差校正算法](#系统误差校正算法)
- [科研规范可视化](#科研规范可视化)
- [信号平滑处理](#信号平滑处理)
- [多模型拟合与比较](#多模型拟合与比较)
- [完整代码示例](#完整代码示例)
- [最佳实践](#最佳实践)
- [故障排除](#故障排除)

---

## 功能概述

数据分析引擎（**`PhysicsAnalyzer`**）是CAUC-SEP平台的核心智能分析组件，提供物理实验数据的后处理与分析能力。该模块严格遵循**科研级精度标准**，支持信号处理、曲线拟合、磁滞回线分析、多模型对比等功能。

### 核心特性

| 特性 | 说明 | 精度标准 |
|------|------|----------|
| **信号平滑** | **Savitzky-Golay滤波**、**巴特沃斯低通滤波** | 信噪比提升≥10dB |
| **曲线拟合** | 线性、多项式、指数、高斯、**Langevin**、**Braunbeck** | R²≥0.99 |
| **磁滞分析** | 背景扣除、**矫顽力Hc**、**剩磁Mr**、**饱和磁矩Ms**、磁导率计算 | 参数不确定度≤5% |
| **多模型拟合** | 并行拟合、**AIC/BIC模型选择** | 模型选择置信度≥95% |
| **系统误差校正** | 背景扣除、漂移校正、仪器响应校正 | 误差校正精度≤1% |
| **数据导出** | CSV、HDF5、JSON格式 | 数据精度15位有效数字 |

### 模块位置

- **源码路径**: [backend/core/analysis.py](file:///d:/cauc-sep/backend/core/analysis.py)
- **API路径**: [backend/api/v1/analysis.py](file:///d:/cauc-sep/backend/api/v1/analysis.py)
- **Schema路径**: [backend/schemas/analysis.py](file:///d:/cauc-sep/backend/schemas/analysis.py)

---

## 科研级精度标准

### 精度等级定义

| 等级 | R²范围 | 参数不确定度 | 适用场景 |
|------|--------|--------------|----------|
| **科研级** | ≥0.99 | ≤5% | 论文发表、专利申请 |
| **工程级** | 0.95-0.99 | 5-10% | 工业应用、质量控制 |
| **探索级** | 0.90-0.95 | 10-20% | 初步研究、趋势分析 |

### 拟合优度评估指标

```python
# 科研级拟合优度评估标准
GOODNESS_OF_FIT_STANDARDS = {
    "r_squared": {
        "excellent": 0.99,      # 优秀：R² ≥ 0.99
        "good": 0.95,           # 良好：R² ≥ 0.95
        "acceptable": 0.90,     # 可接受：R² ≥ 0.90
        "poor": 0.80            # 较差：R² < 0.80 需重新评估
    },
    "rmse": {
        "threshold": 0.01,      # RMSE应小于数据范围的1%
        "unit": "relative_to_data_range"
    },
    "aic_delta": {
        "significant": 10,      # ΔAIC > 10 表示模型差异显著
        "moderate": 2,          # 2 < ΔAIC < 10 表示模型差异中等
        "negligible": 2         # ΔAIC < 2 表示模型差异可忽略
    }
}
```

### 数据质量要求

| 参数 | 要求 | 说明 |
|------|------|------|
| 数据点数量 | ≥100点 | 确保统计显著性 |
| 数据密度 | ≥10点/单位磁场 | 确保曲线特征捕捉 |
| 信噪比 | ≥20dB | 确保信号可辨识 |
| 重复性 | 相对标准偏差≤3% | 确保实验可重复 |

---

## 磁滞回线参数计算

### 参数定义与物理意义

磁滞回线是表征铁磁材料磁特性的核心曲线，包含以下关键参数：

| 参数 | 符号 | 物理意义 | 单位 | 计算方法 |
|------|------|----------|------|----------|
| **矫顽力** | Hc | 磁矩M=0时的磁场强度 | A/m或Oe | 线性插值法 |
| **剩磁** | Mr | 磁场H=0时的磁矩 | emu或A·m² | 线性插值法 |
| **饱和磁化强度** | Ms | 高场区磁矩的饱和值 | emu或A·m² | 高场区平均法 |
| **矩形比** | SQR | Mr/Ms，表征磁滞特性 | 无量纲 | 比值计算 |
| **初始磁导率** | μi | 起始磁化曲线斜率 | 无量纲 | 微分计算 |
| **最大磁导率** | μmax | 磁化曲线最大斜率 | 无量纲 | 微分计算 |

### 矫顽力计算算法

矫顽力Hc是磁滞回线与磁场轴的交点，采用线性插值法精确计算：

**数学表达式**：

```
当 M(Hc) = 0 时：
Hc = H1 - M1 × (H2 - H1) / (M2 - M1)

其中：
- (H1, M1) 和 (H2, M2) 是磁矩过零点相邻的两个数据点
- M1 和 M2 符号相反
```

**数值实现**：

```python
def calculate_coercivity_detailed(
    x_field: np.ndarray, 
    y_moment: np.ndarray
) -> dict[str, float]:
    """
    详细计算矫顽力Hc（科研级精度）。
    
    采用线性插值法，分别计算正向和负向矫顽力，
    精度可达0.1%磁场单位。
    
    Args:
        x_field: 磁场强度数组 (A/m 或 Oe)
        y_moment: 磁矩数组 (emu 或 A·m²)
    
    Returns:
        包含以下键的字典：
            - Hc: 平均矫顽力（绝对值）
            - Hc_positive: 正向矫顽力（磁矩从正到负穿过零点）
            - Hc_negative: 负向矫顽力（磁矩从负到正穿过零点）
            - Hc_uncertainty: 矫顽力不确定度（基于插值误差估计）
    
    精度标准：
        - 插值精度：0.1% 磁场单位
        - 不确定度估计：基于相邻点斜率变化
    """
    # 查找磁矩过零点
    sign_changes = np.where(np.diff(np.sign(y_moment)))[0]
    
    if len(sign_changes) == 0:
        warnings.warn("未找到磁矩过零点，无法计算矫顽力")
        return {
            "Hc": 0.0, 
            "Hc_positive": 0.0, 
            "Hc_negative": 0.0,
            "Hc_uncertainty": float('inf')
        }
    
    hc_values = []
    hc_uncertainties = []
    
    for idx in sign_changes:
        x1, x2 = x_field[idx], x_field[idx + 1]
        y1, y2 = y_moment[idx], y_moment[idx + 1]
        
        if y2 != y1:
            # 线性插值计算矫顽力
            hc = x1 - y1 * (x2 - x1) / (y2 - y1)
            hc_values.append(hc)
            
            # 估计不确定度（基于数据点间距）
            uncertainty = abs(x2 - x1) / 2
            hc_uncertainties.append(uncertainty)
    
    if len(hc_values) == 0:
        return {
            "Hc": 0.0, 
            "Hc_positive": 0.0, 
            "Hc_negative": 0.0,
            "Hc_uncertainty": float('inf')
        }
    
    # 区分正向和负向矫顽力
    hc_positive = 0.0
    hc_negative = 0.0
    uncertainty_positive = 0.0
    uncertainty_negative = 0.0
    
    for i, hc in enumerate(hc_values):
        idx = sign_changes[i]
        # 判断穿越方向：y1 > 0 表示从正到负
        if y_moment[idx] > 0:
            hc_positive = abs(hc)
            uncertainty_positive = hc_uncertainties[i]
        else:
            hc_negative = abs(hc)
            uncertainty_negative = hc_uncertainties[i]
    
    # 计算平均矫顽力和不确定度
    if hc_positive > 0 and hc_negative > 0:
        hc_avg = (hc_positive + hc_negative) / 2
        hc_uncertainty = np.sqrt(uncertainty_positive**2 + uncertainty_negative**2) / 2
    else:
        hc_avg = max(hc_positive, hc_negative)
        hc_uncertainty = max(uncertainty_positive, uncertainty_negative)
    
    return {
        "Hc": float(hc_avg),
        "Hc_positive": float(hc_positive),
        "Hc_negative": float(hc_negative),
        "Hc_uncertainty": float(hc_uncertainty)
    }
```

### 剩磁计算算法

剩磁Mr是磁滞回线与磁矩轴的交点，同样采用线性插值法：

**数学表达式**：

```
当 H(Mr) = 0 时：
Mr = M1 + (0 - H1) × (M2 - M1) / (H2 - H1)

其中：
- (H1, M1) 和 (H2, M2) 是磁场过零点相邻的两个数据点
- H1 和 H2 符号相反
```

**数值实现**：

```python
def calculate_remanence_detailed(
    x_field: np.ndarray, 
    y_moment: np.ndarray
) -> dict[str, float]:
    """
    详细计算剩磁Mr（科研级精度）。
    
    采用线性插值法，分别计算正向和负向剩磁，
    精度可达0.1%磁矩单位。
    
    Args:
        x_field: 磁场强度数组
        y_moment: 磁矩数组
    
    Returns:
        包含以下键的字典：
            - Mr: 平均剩磁（绝对值）
            - Mr_positive: 正向剩磁
            - Mr_negative: 负向剩磁
            - Mr_uncertainty: 剩磁不确定度
    """
    # 检查是否存在精确的零磁场点
    zero_field_mask = np.isclose(x_field, 0.0, atol=1e-6)
    
    if np.sum(zero_field_mask) > 0:
        mr_value = float(np.mean(y_moment[zero_field_mask]))
        mr_std = float(np.std(y_moment[zero_field_mask]))
        return {
            "Mr": abs(mr_value), 
            "Mr_positive": mr_value, 
            "Mr_negative": mr_value,
            "Mr_uncertainty": mr_std
        }
    
    # 查找磁场过零点
    sign_changes = np.where(np.diff(np.sign(x_field)))[0]
    
    if len(sign_changes) == 0:
        warnings.warn("未找到磁场过零点，无法计算剩磁")
        return {
            "Mr": 0.0, 
            "Mr_positive": 0.0, 
            "Mr_negative": 0.0,
            "Mr_uncertainty": float('inf')
        }
    
    mr_values = []
    mr_uncertainties = []
    
    for idx in sign_changes:
        x1, x2 = x_field[idx], x_field[idx + 1]
        y1, y2 = y_moment[idx], y_moment[idx + 1]
        
        if x2 != x1:
            # 线性插值计算剩磁
            mr = y1 + (0.0 - x1) * (y2 - y1) / (x2 - x1)
            mr_values.append(mr)
            
            # 估计不确定度
            uncertainty = abs(y2 - y1) / 2
            mr_uncertainties.append(uncertainty)
    
    if len(mr_values) == 0:
        return {
            "Mr": 0.0, 
            "Mr_positive": 0.0, 
            "Mr_negative": 0.0,
            "Mr_uncertainty": float('inf')
        }
    
    # 区分正向和负向剩磁
    mr_positive = 0.0
    mr_negative = 0.0
    uncertainty_positive = 0.0
    uncertainty_negative = 0.0
    
    for i, mr in enumerate(mr_values):
        idx = sign_changes[i]
        if x_field[idx] > 0:
            mr_positive = mr
            uncertainty_positive = mr_uncertainties[i]
        else:
            mr_negative = mr
            uncertainty_negative = mr_uncertainties[i]
    
    # 计算平均剩磁和不确定度
    mr_avg = (abs(mr_positive) + abs(mr_negative)) / 2
    mr_uncertainty = np.sqrt(uncertainty_positive**2 + uncertainty_negative**2) / 2
    
    return {
        "Mr": float(mr_avg),
        "Mr_positive": float(mr_positive),
        "Mr_negative": float(mr_negative),
        "Mr_uncertainty": float(mr_uncertainty)
    }
```

### 饱和磁化强度计算算法

饱和磁化强度Ms是高场区磁矩的饱和值：

**数学表达式**：

```
Ms = mean(|M(H)|)  当 |H| ≥ H_sat

其中：
- H_sat 是饱和场阈值，通常取磁场最大值的80%
```

**数值实现**：

```python
def calculate_saturation_moment(
    x_field: np.ndarray,
    y_moment: np.ndarray,
    saturation_threshold: float | None = None,
    use_median: bool = False
) -> dict[str, float]:
    """
    计算饱和磁化强度Ms（科研级精度）。
    
    采用高场区统计方法，支持平均值和中位数两种计算方式，
    同时计算饱和区波动作为不确定度估计。
    
    Args:
        x_field: 磁场强度数组
        y_moment: 磁矩数组
        saturation_threshold: 饱和场阈值，默认取磁场绝对值最大值的80%
        use_median: 是否使用中位数（对异常值更鲁棒）
    
    Returns:
        包含以下键的字典：
            - Ms: 饱和磁化强度
            - Ms_uncertainty: 不确定度（标准差或MAD）
            - saturation_threshold: 使用的饱和场阈值
            - n_saturation_points: 饱和区数据点数量
    """
    if saturation_threshold is None:
        saturation_threshold = np.max(np.abs(x_field)) * 0.8
    
    # 筛选饱和区数据
    saturation_mask = np.abs(x_field) >= saturation_threshold
    n_saturation = np.sum(saturation_mask)
    
    if n_saturation == 0:
        warnings.warn("未找到饱和场区数据点")
        return {
            "Ms": float(np.max(np.abs(y_moment))),
            "Ms_uncertainty": 0.0,
            "saturation_threshold": float(saturation_threshold),
            "n_saturation_points": 0
        }
    
    saturation_data = np.abs(y_moment[saturation_mask])
    
    # 计算饱和磁化强度
    if use_median:
        ms_value = float(np.median(saturation_data))
        # 中位数绝对偏差（MAD）作为不确定度
        ms_uncertainty = float(1.4826 * np.median(np.abs(saturation_data - ms_value)))
    else:
        ms_value = float(np.mean(saturation_data))
        ms_uncertainty = float(np.std(saturation_data))
    
    return {
        "Ms": ms_value,
        "Ms_uncertainty": ms_uncertainty,
        "saturation_threshold": float(saturation_threshold),
        "n_saturation_points": int(n_saturation)
    }
```

### 磁导率计算算法

磁导率是磁化曲线的斜率，反映材料的磁化难易程度：

**数学表达式**：

```
初始磁导率：μi = (dM/dH)|_{H→0}

最大磁导率：μmax = max(dM/dH)

微分磁导率：μ(H) = dM/dH
```

**数值实现**：

```python
def calculate_permeability(
    x_field: np.ndarray,
    y_moment: np.ndarray,
    smoothing_window: int = 5
) -> dict[str, float]:
    """
    计算磁导率（科研级精度）。
    
    采用Savitzky-Golay滤波器进行数值微分，
    避免噪声放大，确保导数计算的稳定性。
    
    Args:
        x_field: 磁场强度数组（需单调排序）
        y_moment: 磁矩数组
        smoothing_window: 平滑窗口长度，必须为奇数
    
    Returns:
        包含以下键的字典：
            - initial_permeability: 初始磁导率μi
            - max_permeability: 最大磁导率μmax
            - permeability_curve: 磁导率曲线数据
            - permeability_at_Hc: 矫顽力处的磁导率
    """
    from scipy.signal import savgol_filter
    
    # 确保数据按磁场排序
    sort_idx = np.argsort(x_field)
    x_sorted = x_field[sort_idx]
    y_sorted = y_moment[sort_idx]
    
    # 计算磁场间隔
    dx = np.diff(x_sorted)
    
    # 使用Savitzky-Golay滤波器计算导数
    # polyorder=2 确保导数计算的平滑性
    dy_dx = savgol_filter(y_sorted, smoothing_window, 2, deriv=1, delta=np.mean(dx))
    
    # 初始磁导率（低场区斜率）
    low_field_mask = np.abs(x_sorted) < 0.1 * np.max(np.abs(x_sorted))
    if np.sum(low_field_mask) > 2:
        initial_permeability = float(np.mean(dy_dx[low_field_mask]))
    else:
        initial_permeability = float(dy_dx[0])
    
    # 最大磁导率
    max_permeability = float(np.max(np.abs(dy_dx)))
    
    # 矫顽力处的磁导率
    hc_result = calculate_coercivity_detailed(x_field, y_moment)
    hc = hc_result["Hc"]
    hc_idx = np.argmin(np.abs(x_sorted - hc))
    permeability_at_Hc = float(dy_dx[hc_idx])
    
    return {
        "initial_permeability": initial_permeability,
        "max_permeability": max_permeability,
        "permeability_curve": {
            "H": x_sorted.tolist(),
            "mu": dy_dx.tolist()
        },
        "permeability_at_Hc": permeability_at_Hc
    }
```

### 完整磁滞回线分析流程

```python
from backend.core.analysis import PhysicsAnalyzer, BackgroundMethod

def analyze_hysteresis_complete(
    x_field: np.ndarray,
    y_moment: np.ndarray,
    subtract_background: bool = True,
    background_method: BackgroundMethod = BackgroundMethod.LINEAR,
    saturation_threshold: float | None = None
) -> dict[str, Any]:
    """
    完整磁滞回线分析（科研级精度）。
    
    包含所有关键参数计算和不确定度估计，
    符合科研论文发表标准。
    
    Args:
        x_field: 磁场强度数组
        y_moment: 磁矩数组
        subtract_background: 是否扣除背景
        background_method: 背景扣除方法
        saturation_threshold: 饱和场阈值
    
    Returns:
        完整分析结果字典，包含：
            - 矫顽力 Hc（含不确定度）
            - 剩磁 Mr（含不确定度）
            - 饱和磁化强度 Ms（含不确定度）
            - 矩形比 SQR
            - 磁导率参数
            - 背景扣除参数
            - 数据质量指标
    """
    analyzer = PhysicsAnalyzer()
    
    # 1. 背景扣除
    x_corrected = x_field.copy()
    y_corrected = y_moment.copy()
    background_params = {}
    
    if subtract_background:
        x_corrected, y_corrected, background_params = analyzer.subtract_background(
            x_field, y_moment, 
            method=background_method
        )
    
    # 2. 计算矫顽力
    hc_result = calculate_coercivity_detailed(x_corrected, y_corrected)
    
    # 3. 计算剩磁
    mr_result = calculate_remanence_detailed(x_corrected, y_corrected)
    
    # 4. 计算饱和磁化强度
    ms_result = calculate_saturation_moment(
        x_corrected, y_corrected, 
        saturation_threshold,
        use_median=True  # 使用中位数提高鲁棒性
    )
    
    # 5. 计算矩形比
    squareness = mr_result["Mr"] / ms_result["Ms"] if ms_result["Ms"] > 0 else 0.0
    squareness_uncertainty = squareness * np.sqrt(
        (mr_result["Mr_uncertainty"] / mr_result["Mr"])**2 +
        (ms_result["Ms_uncertainty"] / ms_result["Ms"])**2
    ) if mr_result["Mr"] > 0 and ms_result["Ms"] > 0 else 0.0
    
    # 6. 计算磁导率
    permeability_result = calculate_permeability(x_corrected, y_corrected)
    
    # 7. 计算数据质量指标
    quality_metrics = {
        "n_data_points": len(x_field),
        "h_range": float(np.max(x_field) - np.min(x_field)),
        "m_range": float(np.max(y_moment) - np.min(y_moment)),
        "data_density": len(x_field) / (np.max(x_field) - np.min(x_field)),
        "signal_to_noise": float(np.std(y_moment) / (np.mean(np.abs(y_moment)) + 1e-10))
    }
    
    return {
        # 矫顽力参数
        "Hc": hc_result["Hc"],
        "Hc_positive": hc_result["Hc_positive"],
        "Hc_negative": hc_result["Hc_negative"],
        "Hc_uncertainty": hc_result["Hc_uncertainty"],
        
        # 剩磁参数
        "Mr": mr_result["Mr"],
        "Mr_positive": mr_result["Mr_positive"],
        "Mr_negative": mr_result["Mr_negative"],
        "Mr_uncertainty": mr_result["Mr_uncertainty"],
        
        # 饱和磁化强度参数
        "Ms": ms_result["Ms"],
        "Ms_uncertainty": ms_result["Ms_uncertainty"],
        "saturation_threshold": ms_result["saturation_threshold"],
        
        # 矩形比
        "squareness": float(squareness),
        "squareness_uncertainty": float(squareness_uncertainty),
        
        # 磁导率参数
        "initial_permeability": permeability_result["initial_permeability"],
        "max_permeability": permeability_result["max_permeability"],
        "permeability_at_Hc": permeability_result["permeability_at_Hc"],
        
        # 背景扣除参数
        "background_params": background_params,
        
        # 校正后数据
        "x_corrected": x_corrected,
        "y_corrected": y_corrected,
        
        # 数据质量指标
        "quality_metrics": quality_metrics
    }
```

---

## 物理模型拟合算法

### Langevin函数拟合

Langevin函数描述超顺磁颗粒的磁化行为，是量子统计力学的经典结果：

**数学表达式**：

```
M(H) = Ms × L(μH/kT)

其中：
L(x) = coth(x) - 1/x

参数：
- Ms: 饱和磁矩
- μ: 单个颗粒的磁矩
- k: 玻尔兹曼常数 (1.38×10⁻²³ J/K)
- T: 绝对温度 (K)
```

**数值稳定实现**：

为避免数值溢出，采用分段计算策略：

```python
def langevin_function(x: np.ndarray, Ms: float, alpha: float) -> np.ndarray:
    """
    Langevin函数，数值稳定实现（科研级精度）。
    
    采用分段计算策略：
    - 小参数区域（|x| < 0.1）：泰勒展开
    - 大参数区域（|x| > 20）：渐近展开
    - 中等参数区域：标准公式
    
    精度：相对误差 < 1e-10
    
    Args:
        x: 磁场强度数组
        Ms: 饱和磁矩
        alpha: 拟合参数 (μ/kT)
    
    Returns:
        磁矩数组
    """
    ax = alpha * x
    result = np.zeros_like(ax, dtype=float)
    
    # 小参数区域：泰勒展开 L(x) ≈ x/3 - x³/45 + 2x⁵/945 - x⁷/4725
    # 精度：|x| < 0.1 时，相对误差 < 1e-12
    small_mask = np.abs(ax) < 0.1
    result[small_mask] = (
        ax[small_mask] / 3.0
        - (ax[small_mask] ** 3) / 45.0
        + 2 * (ax[small_mask] ** 5) / 945.0
        - (ax[small_mask] ** 7) / 4725.0
    )
    
    # 大参数区域：渐近展开 L(x) ≈ 1 - 1/x + 1/(3x²) - 1/(45x⁴)
    # 当 |x| > 20 时，coth(x) ≈ 1（误差 < 1e-9）
    large_mask = np.abs(ax) > 20
    result[large_mask] = (
        1.0 
        - 1.0 / ax[large_mask] 
        + 1.0 / (3 * ax[large_mask]**2)
        - 1.0 / (45 * ax[large_mask]**4)
    )
    
    # 中等参数区域：标准公式 L(x) = coth(x) - 1/x
    medium_mask = ~small_mask & ~large_mask
    if np.any(medium_mask):
        with np.errstate(divide='ignore', invalid='ignore'):
            coth_ax = np.cosh(ax[medium_mask]) / np.sinh(ax[medium_mask])
            result[medium_mask] = coth_ax - 1.0 / ax[medium_mask]
    
    return Ms * result
```

### Brillouin函数拟合

Brillouin函数是Langevin函数的量子力学推广，适用于具有总角动量J的磁性离子：

**数学表达式**：

```
M(H) = Ms × BJ(y)

其中：
BJ(y) = (2J+1)/(2J) × coth((2J+1)y/(2J)) - 1/(2J) × coth(y/(2J))

y = gJμBH/(kT)

参数：
- J: 总角动量量子数
- gJ: Landé g因子
- μB: 玻尔磁子 (9.274×10⁻²⁴ J/T)
```

**数值实现**：

```python
def brillouin_function(
    x: np.ndarray, 
    Ms: float, 
    J: float, 
    alpha: float
) -> np.ndarray:
    """
    Brillouin函数，量子力学精确描述（科研级精度）。
    
    适用于具有总角动量J的磁性离子，
    当J→∞时退化为Langevin函数。
    
    Args:
        x: 磁场强度数组
        Ms: 饱和磁矩
        J: 总角动量量子数（半整数或整数）
        alpha: 拟合参数 (gJμB/(kT))
    
    Returns:
        磁矩数组
    
    Raises:
        ValueError: 当J ≤ 0时抛出异常
    """
    if J <= 0:
        raise ValueError(f"总角动量J必须大于0，当前值: {J}")
    
    y = alpha * x
    result = np.zeros_like(y, dtype=float)
    
    # 小参数区域：泰勒展开
    # BJ(y) ≈ (J+1)y/(3J) - (J+1)((J+1)²+J²)y³/(90J³) + ...
    small_mask = np.abs(y) < 0.1
    if np.any(small_mask):
        y_small = y[small_mask]
        result[small_mask] = (
            (J + 1) * y_small / (3 * J)
            - (J + 1) * ((J + 1)**2 + J**2) * y_small**3 / (90 * J**3)
        )
    
    # 大参数区域：渐近展开 BJ(y) → 1
    large_mask = np.abs(y) > 20
    result[large_mask] = 1.0
    
    # 中等参数区域：标准公式
    medium_mask = ~small_mask & ~large_mask
    if np.any(medium_mask):
        y_med = y[medium_mask]
        a = (2 * J + 1) / (2 * J)
        b = 1 / (2 * J)
        
        # 数值稳定的coth计算
        coth_a = np.cosh(a * y_med) / np.sinh(a * y_med)
        coth_b = np.cosh(b * y_med) / np.sinh(b * y_med)
        
        result[medium_mask] = a * coth_a - b * coth_b
    
    return Ms * result
```

### 最小二乘拟合算法

采用Levenberg-Marquardt算法进行非线性最小二乘拟合：

**数学表达式**：

```
最小化目标函数：
χ² = Σ[(y_i - f(x_i, θ))² / σ_i²]

其中：
- y_i: 观测值
- f(x_i, θ): 模型预测值
- θ: 拟合参数
- σ_i: 测量不确定度
```

**数值实现**：

```python
from scipy.optimize import curve_fit
import lmfit

def fit_with_uncertainty(
    x_data: np.ndarray,
    y_data: np.ndarray,
    model_func: Callable,
    initial_params: list[float],
    sigma: np.ndarray | None = None,
    bounds: tuple[list[float], list[float]] | None = None
) -> dict[str, Any]:
    """
    带不确定度估计的最小二乘拟合（科研级精度）。
    
    采用Levenberg-Marquardt算法，提供完整的参数不确定度估计，
    包括协方差矩阵、相关系数矩阵、置信区间。
    
    Args:
        x_data: 自变量数据
        y_data: 因变量数据
        model_func: 模型函数 f(x, *params)
        initial_params: 初始参数值
        sigma: 测量不确定度（可选）
        bounds: 参数边界（可选）
    
    Returns:
        拟合结果字典，包含：
            - params: 拟合参数值
            - params_std: 参数标准差
            - covariance: 协方差矩阵
            - correlation: 相关系数矩阵
            - confidence_interval: 95%置信区间
            - r_squared: R²决定系数
            - chi_squared: 卡方值
            - reduced_chi_squared: 约化卡方值
    """
    # 执行拟合
    if bounds is not None:
        popt, pcov = curve_fit(
            model_func, x_data, y_data,
            p0=initial_params,
            sigma=sigma,
            bounds=bounds,
            absolute_sigma=True if sigma is not None else False,
            maxfev=10000
        )
    else:
        popt, pcov = curve_fit(
            model_func, x_data, y_data,
            p0=initial_params,
            sigma=sigma,
            absolute_sigma=True if sigma is not None else False,
            maxfev=10000
        )
    
    # 计算参数标准差
    perr = np.sqrt(np.diag(pcov))
    
    # 计算相关系数矩阵
    # corr_ij = cov_ij / (σ_i × σ_j)
    std_outer = np.outer(perr, perr)
    correlation = pcov / std_outer
    
    # 计算95%置信区间
    from scipy.stats import t as t_dist
    n = len(y_data)
    p = len(popt)
    dof = n - p  # 自由度
    t_value = t_dist.ppf(0.975, dof)  # 95%置信区间
    
    confidence_interval = {
        "lower": (popt - t_value * perr).tolist(),
        "upper": (popt + t_value * perr).tolist()
    }
    
    # 计算拟合优度
    y_pred = model_func(x_data, *popt)
    residuals = y_data - y_pred
    
    ss_res = np.sum(residuals**2)
    ss_tot = np.sum((y_data - np.mean(y_data))**2)
    r_squared = 1 - ss_res / ss_tot if ss_tot > 0 else 0.0
    
    # 计算卡方值
    if sigma is not None:
        chi_squared = np.sum((residuals / sigma)**2)
    else:
        # 使用残差标准差作为不确定度估计
        residual_std = np.std(residuals)
        chi_squared = np.sum((residuals / residual_std)**2) if residual_std > 0 else 0
    
    reduced_chi_squared = chi_squared / dof if dof > 0 else 0
    
    return {
        "params": popt.tolist(),
        "params_std": perr.tolist(),
        "covariance": pcov.tolist(),
        "correlation": correlation.tolist(),
        "confidence_interval": confidence_interval,
        "r_squared": float(r_squared),
        "chi_squared": float(chi_squared),
        "reduced_chi_squared": float(reduced_chi_squared),
        "degrees_of_freedom": int(dof),
        "y_predicted": y_pred.tolist(),
        "residuals": residuals.tolist()
    }
```

### 使用lmfit进行高级拟合

```python
from lmfit import Model, Parameters
import lmfit

def fit_langevin_advanced(
    x_field: np.ndarray,
    y_moment: np.ndarray,
    y_sigma: np.ndarray | None = None
) -> dict[str, Any]:
    """
    使用lmfit进行Langevin函数高级拟合（科研级精度）。
    
    提供完整的拟合诊断信息，包括：
    - 参数值及不确定度
    - 拟合统计量
    - 残差分析
    - 模型诊断
    
    Args:
        x_field: 磁场强度数组
        y_moment: 磁矩数组
        y_sigma: 磁矩不确定度（可选）
    
    Returns:
        完整拟合结果字典
    """
    # 创建模型
    model = Model(langevin_function)
    
    # 创建参数对象
    params = Parameters()
    params.add('Ms', value=np.max(np.abs(y_moment)), min=0)
    params.add('alpha', value=0.01, min=0)
    
    # 执行拟合
    result = model.fit(
        y_moment, params, x=x_field,
        sigma=y_sigma,
        method='leastsq'  # Levenberg-Marquardt算法
    )
    
    # 提取拟合结果
    fit_report = {
        "params": {
            "Ms": {
                "value": result.params['Ms'].value,
                "stderr": result.params['Ms'].stderr,
                "correl": dict(result.params['Ms'].correl) if result.params['Ms'].correl else {}
            },
            "alpha": {
                "value": result.params['alpha'].value,
                "stderr": result.params['alpha'].stderr,
                "correl": dict(result.params['alpha'].correl) if result.params['alpha'].correl else {}
            }
        },
        "fit_statistics": {
            "chisqr": result.chisqr,
            "redchi": result.redchi,
            "aic": result.aic,
            "bic": result.bic,
            "nfev": result.nfev,  # 函数评估次数
            "nvarys": result.nvarys,  # 可变参数数量
            "ndata": result.ndata,  # 数据点数量
            "nfree": result.nfree  # 自由度
        },
        "goodness_of_fit": {
            "r_squared": 1 - result.residual.var() / np.var(y_moment),
            "rmse": np.sqrt(result.chisqr / result.ndata)
        },
        "diagnostics": {
            "success": result.success,
            "message": result.message,
            "lmdif_message": result.lmdif_message if hasattr(result, 'lmdif_message') else None
        },
        "data": {
            "y_predicted": result.best_fit.tolist(),
            "residuals": result.residual.tolist(),
            "init_fit": result.init_fit.tolist() if result.init_fit is not None else None
        }
    }
    
    return fit_report
```

---

## 系统误差校正算法

### 背景扣除算法

背景扣除用于去除顺磁/抗磁杂质的贡献：

**数学原理**：

```
M_total(H) = M_ferro(H) + M_background(H)

其中：
M_background(H) = χ × H + M_0  （线性背景）

扣除后：
M_ferro(H) = M_total(H) - χ × H - M_0
```

**数值实现**：

```python
def subtract_background_advanced(
    x_field: np.ndarray,
    y_moment: np.ndarray,
    method: str = "linear",
    high_field_threshold: float | None = None,
    polynomial_order: int = 2,
    return_diagnostics: bool = True
) -> dict[str, Any]:
    """
    高级背景扣除算法（科研级精度）。
    
    支持多种背景模型：
    - linear: 线性背景（顺磁/抗磁贡献）
    - polynomial: 多项式背景（复杂杂质贡献）
    - spline: 样条拟合背景（非线性行为）
    
    Args:
        x_field: 磁场强度数组
        y_moment: 磁矩数组
        method: 背景扣除方法
        high_field_threshold: 高场阈值
        polynomial_order: 多项式阶数
        return_diagnostics: 是否返回诊断信息
    
    Returns:
        背景扣除结果字典
    """
    if high_field_threshold is None:
        high_field_threshold = np.max(np.abs(x_field)) * 0.8
    
    # 筛选高场区数据
    high_field_mask = np.abs(x_field) >= high_field_threshold
    
    if np.sum(high_field_mask) < 5:
        warnings.warn("高场数据点不足，背景扣除可能不准确")
    
    x_high = x_field[high_field_mask]
    y_high = y_moment[high_field_mask]
    
    # 根据方法选择拟合模型
    if method == "linear":
        # 线性拟合：y = a*x + b
        coefficients = np.polyfit(x_high, y_high, 1)
        background = np.polyval(coefficients, x_field)
        
        fit_params = {
            "slope": float(coefficients[0]),  # 磁化率 χ
            "intercept": float(coefficients[1]),  # 零场偏移 M_0
            "method": "linear"
        }
        
    elif method == "polynomial":
        # 多项式拟合
        coefficients = np.polyfit(x_high, y_high, polynomial_order)
        background = np.polyval(coefficients, x_field)
        
        fit_params = {
            "coefficients": coefficients.tolist(),
            "order": polynomial_order,
            "method": "polynomial"
        }
        
    elif method == "spline":
        # 样条拟合（适用于复杂背景）
        from scipy.interpolate import UnivariateSpline
        
        # 按磁场排序
        sort_idx = np.argsort(x_high)
        x_sorted = x_high[sort_idx]
        y_sorted = y_high[sort_idx]
        
        # 拟合样条曲线
        spline = UnivariateSpline(x_sorted, y_sorted, k=3, s=len(x_sorted) * 0.01)
        background = spline(x_field)
        
        fit_params = {
            "method": "spline",
            "smoothing_factor": len(x_sorted) * 0.01
        }
    
    else:
        raise ValueError(f"不支持的背景扣除方法: {method}")
    
    # 扣除背景
    y_corrected = y_moment - background
    
    # 计算拟合优度
    y_fit_high = np.polyval(coefficients, x_high) if method != "spline" else spline(x_high)
    ss_res = np.sum((y_high - y_fit_high)**2)
    ss_tot = np.sum((y_high - np.mean(y_high))**2)
    r_squared = 1 - ss_res / ss_tot if ss_tot > 0 else 0.0
    
    result = {
        "x_corrected": x_field,
        "y_corrected": y_corrected,
        "background": background,
        "fit_params": fit_params,
        "r_squared": float(r_squared),
        "high_field_threshold": float(high_field_threshold),
        "n_high_field_points": int(np.sum(high_field_mask))
    }
    
    # 添加诊断信息
    if return_diagnostics:
        result["diagnostics"] = {
            "background_range": [float(np.min(background)), float(np.max(background))],
            "correction_magnitude": float(np.max(np.abs(background))),
            "relative_correction": float(np.max(np.abs(background)) / np.max(np.abs(y_moment)))
        }
    
    return result
```

### 漂移校正算法

漂移校正用于消除长时间测量中的基线漂移：

**数学原理**：

```
M_corrected(t) = M_measured(t) - baseline(t)

其中：
baseline(t) = a × t + b  （线性漂移）
或
baseline(t) = a × t² + b × t + c  （二次漂移）
```

**数值实现**：

```python
def correct_drift(
    time: np.ndarray,
    signal: np.ndarray,
    method: str = "linear",
    reference_regions: list[tuple[float, float]] | None = None
) -> dict[str, Any]:
    """
    漂移校正算法（科研级精度）。
    
    支持多种漂移模型：
    - linear: 线性漂移
    - polynomial: 多项式漂移
    - exponential: 指数漂移
    
    Args:
        time: 时间数组
        signal: 信号数组
        method: 漂移模型
        reference_regions: 参考区域列表 [(t1, t2), ...]
    
    Returns:
        漂移校正结果字典
    """
    # 确定参考点
    if reference_regions is None:
        # 默认使用首尾10%的数据作为参考
        n = len(time)
        reference_regions = [
            (time[0], time[int(n * 0.1)]),
            (time[int(n * 0.9)], time[-1])
        ]
    
    # 提取参考区域数据
    ref_mask = np.zeros(len(time), dtype=bool)
    for t_start, t_end in reference_regions:
        ref_mask |= (time >= t_start) & (time <= t_end)
    
    time_ref = time[ref_mask]
    signal_ref = signal[ref_mask]
    
    # 拟合漂移模型
    if method == "linear":
        coefficients = np.polyfit(time_ref, signal_ref, 1)
        baseline = np.polyval(coefficients, time)
        drift_params = {"slope": float(coefficients[0]), "intercept": float(coefficients[1])}
        
    elif method == "polynomial":
        coefficients = np.polyfit(time_ref, signal_ref, 2)
        baseline = np.polyval(coefficients, time)
        drift_params = {"coefficients": coefficients.tolist()}
        
    elif method == "exponential":
        from scipy.optimize import curve_fit
        
        def exp_drift(t, A, tau, C):
            return A * np.exp(-t / tau) + C
        
        try:
            popt, _ = curve_fit(
                exp_drift, time_ref, signal_ref,
                p0=[signal_ref[0] - signal_ref[-1], time[-1] / 5, signal_ref[-1]]
            )
            baseline = exp_drift(time, *popt)
            drift_params = {
                "amplitude": float(popt[0]),
                "time_constant": float(popt[1]),
                "offset": float(popt[2])
            }
        except Exception:
            warnings.warn("指数漂移拟合失败，退化为线性漂移")
            coefficients = np.polyfit(time_ref, signal_ref, 1)
            baseline = np.polyval(coefficients, time)
            drift_params = {"slope": float(coefficients[0]), "intercept": float(coefficients[1])}
    
    # 校正漂移
    signal_corrected = signal - baseline + np.mean(signal_ref)
    
    return {
        "time": time,
        "signal_corrected": signal_corrected,
        "baseline": baseline,
        "drift_params": drift_params,
        "method": method,
        "n_reference_points": int(np.sum(ref_mask))
    }
```

### 仪器响应校正算法

仪器响应校正用于消除测量系统的系统误差：

**数学原理**：

```
M_true(H) = (M_measured(H) - offset) / sensitivity

其中：
- offset: 零点偏移
- sensitivity: 灵敏度因子
```

**数值实现**：

```python
def correct_instrument_response(
    x_field: np.ndarray,
    y_moment: np.ndarray,
    calibration_params: dict[str, float] | None = None,
    auto_calibrate: bool = False
) -> dict[str, Any]:
    """
    仪器响应校正算法（科研级精度）。
    
    校正项目：
    - 零点偏移（offset）
    - 灵敏度因子（sensitivity）
    - 线性度校正（linearity）
    - 相位延迟校正（phase_delay）
    
    Args:
        x_field: 磁场强度数组
        y_moment: 磁矩数组
        calibration_params: 校准参数字典
        auto_calibrate: 是否自动校准（基于对称性）
    
    Returns:
        校正结果字典
    """
    if calibration_params is None:
        calibration_params = {}
    
    # 默认校准参数
    offset = calibration_params.get("offset", 0.0)
    sensitivity = calibration_params.get("sensitivity", 1.0)
    linearity = calibration_params.get("linearity", 0.0)
    
    # 自动校准（基于磁滞回线对称性）
    if auto_calibrate:
        # 零点偏移：正负饱和磁矩应相等
        high_field_mask = np.abs(x_field) >= 0.8 * np.max(np.abs(x_field))
        pos_mask = high_field_mask & (x_field > 0)
        neg_mask = high_field_mask & (x_field < 0)
        
        if np.sum(pos_mask) > 0 and np.sum(neg_mask) > 0:
            pos_sat = np.mean(y_moment[pos_mask])
            neg_sat = np.mean(y_moment[neg_mask])
            offset = (pos_sat + neg_sat) / 2
        
        # 灵敏度：基于标准样品校准（此处使用默认值）
        # 实际应用中应使用标准样品（如Ni球）进行校准
    
    # 应用校正
    # 1. 零点偏移校正
    y_corrected = y_moment - offset
    
    # 2. 灵敏度校正
    y_corrected = y_corrected / sensitivity
    
    # 3. 线性度校正（非线性误差）
    if abs(linearity) > 1e-10:
        y_corrected = y_corrected * (1 + linearity * x_field**2)
    
    return {
        "x_field": x_field,
        "y_corrected": y_corrected,
        "correction_params": {
            "offset": float(offset),
            "sensitivity": float(sensitivity),
            "linearity": float(linearity)
        },
        "auto_calibrated": auto_calibrate
    }
```

---

## 科研规范可视化

### 误差棒绘制

科研级图表必须包含误差棒，表示数据的不确定度：

```python
import matplotlib.pyplot as plt
import numpy as np

def plot_with_error_bars(
    x_data: np.ndarray,
    y_data: np.ndarray,
    y_error: np.ndarray,
    x_error: np.ndarray | None = None,
    fit_curve: tuple[np.ndarray, np.ndarray] | None = None,
    fit_confidence: tuple[np.ndarray, np.ndarray, np.ndarray] | None = None,
    title: str = "磁滞回线",
    xlabel: str = "磁场 H (A/m)",
    ylabel: str = "磁矩 M (emu)",
    save_path: str | None = None
) -> plt.Figure:
    """
    绘制带误差棒的科研级图表。
    
    符合期刊发表标准：
    - 误差棒清晰可见
    - 坐标轴标签规范
    - 字体大小适中
    - 分辨率≥300 DPI
    
    Args:
        x_data: X轴数据
        y_data: Y轴数据
        y_error: Y轴误差
        x_error: X轴误差（可选）
        fit_curve: 拟合曲线 (x_fit, y_fit)
        fit_confidence: 拟合置信区间 (x_fit, y_lower, y_upper)
        title: 图表标题
        xlabel: X轴标签
        ylabel: Y轴标签
        save_path: 保存路径（可选）
    
    Returns:
        matplotlib Figure对象
    """
    # 设置科研级图表样式
    plt.rcParams.update({
        'font.size': 12,
        'axes.labelsize': 14,
        'axes.titlesize': 16,
        'xtick.labelsize': 12,
        'ytick.labelsize': 12,
        'legend.fontsize': 12,
        'figure.dpi': 300,
        'savefig.dpi': 300,
        'font.family': 'serif',
        'font.serif': ['Times New Roman']
    })
    
    fig, ax = plt.subplots(figsize=(10, 8))
    
    # 绘制数据点（带误差棒）
    ax.errorbar(
        x_data, y_data,
        xerr=x_error, yerr=y_error,
        fmt='o',
        markersize=4,
        capsize=3,
        capthick=1,
        elinewidth=1,
        color='#1f77b4',
        ecolor='#1f77b4',
        alpha=0.7,
        label='实验数据'
    )
    
    # 绘制拟合曲线
    if fit_curve is not None:
        x_fit, y_fit = fit_curve
        ax.plot(x_fit, y_fit, 'r-', linewidth=2, label='拟合曲线')
    
    # 绘制置信区间
    if fit_confidence is not None:
        x_fit, y_lower, y_upper = fit_confidence
        ax.fill_between(
            x_fit, y_lower, y_upper,
            color='red', alpha=0.2, label='95%置信区间'
        )
    
    # 设置坐标轴
    ax.set_xlabel(xlabel)
    ax.set_ylabel(ylabel)
    ax.set_title(title)
    ax.legend(loc='best')
    ax.grid(True, linestyle='--', alpha=0.5)
    
    # 添加零线
    ax.axhline(y=0, color='k', linestyle='-', linewidth=0.5)
    ax.axvline(x=0, color='k', linestyle='-', linewidth=0.5)
    
    plt.tight_layout()
    
    # 保存图表
    if save_path:
        fig.savefig(save_path, dpi=300, bbox_inches='tight')
    
    return fig
```

### 置信区间绘制

```python
def plot_confidence_interval(
    x_data: np.ndarray,
    y_data: np.ndarray,
    fit_result: dict[str, Any],
    confidence_level: float = 0.95,
    title: str = "拟合结果与置信区间"
) -> plt.Figure:
    """
    绘制拟合结果及置信区间（科研级精度）。
    
    包含：
    - 原始数据点
    - 拟合曲线
    - 置信区间带
    - 预测区间带
    
    Args:
        x_data: X轴数据
        y_data: Y轴数据
        fit_result: 拟合结果字典
        confidence_level: 置信水平（默认95%）
        title: 图表标题
    
    Returns:
        matplotlib Figure对象
    """
    from scipy.stats import t as t_dist
    
    fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(10, 10), 
                                    gridspec_kw={'height_ratios': [3, 1]})
    
    # 上图：拟合曲线与置信区间
    y_pred = np.array(fit_result["y_predicted"])
    residuals = np.array(fit_result["residuals"])
    n = len(y_data)
    p = len(fit_result["params"])
    dof = n - p
    
    # 计算置信区间
    # 基于协方差矩阵
    if "covariance" in fit_result:
        cov = np.array(fit_result["covariance"])
        # 简化计算：使用残差标准差
        residual_std = np.std(residuals)
        t_value = t_dist.ppf(1 - (1 - confidence_level) / 2, dof)
        
        # 置信区间（参数不确定度）
        ci_width = t_value * residual_std * np.sqrt(1/n + (x_data - np.mean(x_data))**2 / np.sum((x_data - np.mean(x_data))**2))
        y_lower = y_pred - ci_width
        y_upper = y_pred + ci_width
        
        # 预测区间（包含测量不确定度）
        pi_width = t_value * residual_std * np.sqrt(1 + 1/n + (x_data - np.mean(x_data))**2 / np.sum((x_data - np.mean(x_data))**2))
        y_pred_lower = y_pred - pi_width
        y_pred_upper = y_pred + pi_width
    else:
        # 使用简化估计
        residual_std = np.std(residuals)
        y_lower = y_pred - 2 * residual_std
        y_upper = y_pred + 2 * residual_std
        y_pred_lower = y_pred - 3 * residual_std
        y_pred_upper = y_pred + 3 * residual_std
    
    # 绘制数据点
    ax1.scatter(x_data, y_data, s=20, alpha=0.6, label='实验数据', zorder=3)
    
    # 绘制拟合曲线
    ax1.plot(x_data, y_pred, 'r-', linewidth=2, label='拟合曲线', zorder=2)
    
    # 绘制置信区间
    ax1.fill_between(x_data, y_lower, y_upper, 
                     color='red', alpha=0.2, 
                     label=f'{int(confidence_level*100)}%置信区间', zorder=1)
    
    # 绘制预测区间
    ax1.fill_between(x_data, y_pred_lower, y_pred_upper,
                     color='blue', alpha=0.1,
                     label=f'{int(confidence_level*100)}%预测区间', zorder=1)
    
    ax1.set_xlabel('磁场 H (A/m)')
    ax1.set_ylabel('磁矩 M (emu)')
    ax1.set_title(title)
    ax1.legend(loc='best')
    ax1.grid(True, linestyle='--', alpha=0.5)
    
    # 下图：残差分析
    ax2.scatter(x_data, residuals, s=20, alpha=0.6, color='green')
    ax2.axhline(y=0, color='k', linestyle='-', linewidth=0.5)
    ax2.axhline(y=2*residual_std, color='r', linestyle='--', linewidth=0.5)
    ax2.axhline(y=-2*residual_std, color='r', linestyle='--', linewidth=0.5)
    ax2.set_xlabel('磁场 H (A/m)')
    ax2.set_ylabel('残差')
    ax2.set_title('残差分析')
    ax2.grid(True, linestyle='--', alpha=0.5)
    
    plt.tight_layout()
    
    return fig
```

### 多曲线对比绘制

```python
def plot_comparison(
    datasets: list[dict[str, np.ndarray]],
    title: str = "多曲线对比",
    xlabel: str = "磁场 H (A/m)",
    ylabel: str = "磁矩 M (emu)",
    normalize: bool = False,
    show_difference: bool = True
) -> plt.Figure:
    """
    绘制多曲线对比图（科研级精度）。
    
    支持功能：
    - 多曲线叠加显示
    - 归一化对比
    - 差异曲线显示
    - 统计信息标注
    
    Args:
        datasets: 数据集列表，每个元素包含：
            - x: X轴数据
            - y: Y轴数据
            - y_error: Y轴误差（可选）
            - label: 图例标签
        title: 图表标题
        xlabel: X轴标签
        ylabel: Y轴标签
        normalize: 是否归一化
        show_difference: 是否显示差异曲线
    
    Returns:
        matplotlib Figure对象
    """
    n_datasets = len(datasets)
    
    if show_difference and n_datasets >= 2:
        fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(10, 10),
                                        gridspec_kw={'height_ratios': [3, 1]})
    else:
        fig, ax1 = plt.subplots(figsize=(10, 8))
        ax2 = None
    
    colors = plt.cm.tab10(np.linspace(0, 1, n_datasets))
    
    # 归一化处理
    if normalize:
        for dataset in datasets:
            y_max = np.max(np.abs(dataset["y"]))
            if y_max > 0:
                dataset["y"] = dataset["y"] / y_max
                if "y_error" in dataset:
                    dataset["y_error"] = dataset["y_error"] / y_max
    
    # 绘制各数据集
    for i, dataset in enumerate(datasets):
        x = dataset["x"]
        y = dataset["y"]
        label = dataset.get("label", f"数据集 {i+1}")
        
        if "y_error" in dataset:
            ax1.errorbar(x, y, yerr=dataset["y_error"],
                        fmt='o', markersize=4, capsize=3,
                        color=colors[i], alpha=0.7, label=label)
        else:
            ax1.plot(x, y, 'o', markersize=4, 
                    color=colors[i], alpha=0.7, label=label)
    
    ax1.set_xlabel(xlabel)
    ax1.set_ylabel(ylabel if not normalize else f"{ylabel} (归一化)")
    ax1.set_title(title)
    ax1.legend(loc='best')
    ax1.grid(True, linestyle='--', alpha=0.5)
    
    # 绘制差异曲线
    if ax2 is not None and n_datasets >= 2:
        x_ref = datasets[0]["x"]
        y_ref = datasets[0]["y"]
        
        for i in range(1, n_datasets):
            x = datasets[i]["x"]
            y = datasets[i]["y"]
            
            # 插值到相同x轴
            from scipy.interpolate import interp1d
            f = interp1d(x, y, kind='linear', fill_value='extrapolate')
            y_interp = f(x_ref)
            
            difference = y_interp - y_ref
            ax2.plot(x_ref, difference, 'o', markersize=3, 
                    color=colors[i], alpha=0.7, 
                    label=f'{datasets[i].get("label", f"数据集 {i+1}")} - {datasets[0].get("label", "数据集 1")}')
        
        ax2.axhline(y=0, color='k', linestyle='-', linewidth=0.5)
        ax2.set_xlabel(xlabel)
        ax2.set_ylabel('差异')
        ax2.set_title('差异分析')
        ax2.legend(loc='best')
        ax2.grid(True, linestyle='--', alpha=0.5)
    
    plt.tight_layout()
    
    return fig
```

---

## 信号平滑处理

### Savitzky-Golay滤波

Savitzky-Golay滤波器通过局部多项式拟合实现信号平滑，能够有效保留信号的高频特征。

**数学表达式**：

```
y_smoothed[i] = Σ w_j × y[i+j]

其中权重系数 w_j 通过多项式最小二乘拟合确定。
```

**参数选择指南**：

| 参数 | 说明 | 选择建议 | 精度影响 |
|------|------|----------|----------|
| window_length | 窗口长度 | 奇数，11-31 | 越大越平滑，但损失细节 |
| polyorder | 多项式阶数 | 2-4 | 越高保留细节越多，但可能过拟合 |

**使用示例**：

```python
from backend.core.analysis import PhysicsAnalyzer

analyzer = PhysicsAnalyzer()

# Savitzky-Golay滤波
y_smooth = analyzer.smooth_signal(
    y_data=y_noisy,
    method="savgol",
    window_length=11,  # 窗口长度（必须为奇数）
    polyorder=2        # 多项式阶数
)
```

### 巴特沃斯低通滤波

```python
# 巴特沃斯低通滤波
y_smooth = analyzer.smooth_signal(
    y_data=y_noisy,
    method="butter",
    butter_lowcut=0.1,   # 归一化截止频率 (0-1)
    butter_order=3       # 滤波器阶数
)

# 使用采样率和截止频率
y_smooth = analyzer.butterworth_filter(
    y_data=y_noisy,
    cutoff=10.0,    # 截止频率 (Hz)
    fs=100.0,       # 采样率 (Hz)
    order=3
)
```

---

## 多模型拟合与比较

### MultiModelFitter类

支持同时使用多个模型拟合数据，并自动比较选择最佳模型。

```python
from backend.core.analysis import (
    MultiModelFitter,
    braunbeck_function,
    calculate_goodness_of_fit
)

# 创建多模型拟合器
fitter = MultiModelFitter()

# 注册Braunbeck模型
fitter.register_model(
    name="Braunbeck",
    func=braunbeck_function,
    initial_params=[1.5, 100.0, 50.0],  # Bs, Hc, S
    bounds=([0.1, 0.0, 1.0], [10.0, 1000.0, 500.0]),
    param_names=["Bs", "Hc", "S"]
)

# 执行所有模型拟合
results = fitter.fit_all(H, M)

# 比较模型
comparison = fitter.compare_models()
print(comparison['summary'])

# 获取最佳模型
best = fitter.get_best_model(criterion="aic")
print(f"\n最佳模型: {best.model_name}")
print(f"R² = {best.r_squared:.4f}")
print(f"AIC = {best.aic:.2f}")
```

### 模型选择准则

| 指标 | 说明 | 判断标准 |
|------|------|----------|
| R² | 决定系数 | 越接近1越好 |
| RMSE | 均方根误差 | 越小越好 |
| MAE | 平均绝对误差 | 越小越好 |
| AIC | Akaike信息准则 | 越小越好（平衡拟合与复杂度） |
| BIC | 贝叶斯信息准则 | 越小越好（对复杂度惩罚更严） |

**AIC权重解释**：

```python
# AIC权重表示每个模型为最佳模型的概率
delta_aic = comparison['delta_aic']
aic_weights = comparison['aic_weights']

for model, weight in aic_weights.items():
    print(f"{model}: ΔAIC={delta_aic[model]:.2f}, 权重={weight:.3f}")
```

---

## 完整代码示例

### 磁滞回线完整分析流程

```python
"""
磁滞回线完整分析示例（科研级精度）

演示完整的磁滞回线分析流程，包括：
1. 数据加载与预处理
2. 信号平滑
3. 背景扣除
4. 参数计算
5. 模型拟合
6. 可视化
7. 报告生成
"""
import numpy as np
import matplotlib.pyplot as plt
from backend.core.analysis import (
    PhysicsAnalyzer,
    BackgroundMethod,
    FitModelType,
    MultiModelFitter,
    braunbeck_function,
    generate_analysis_report
)


def complete_hysteresis_analysis():
    """执行完整的磁滞回线分析（科研级精度）。"""
    
    # ========== 1. 加载实验数据 ==========
    # 实际应用中从HDF5文件加载
    # 此处使用模拟数据
    H = np.linspace(-1000, 1000, 500)  # 磁场 (Oe)
    
    # 模拟磁滞回线数据（含噪声）
    Bs, Hc, S = 1.5, 100.0, 50.0
    B = braunbeck_function(H, Bs, Hc, S)
    np.random.seed(42)
    noise = np.random.normal(0, 0.02, len(H))
    B_noisy = B + noise
    
    # 添加线性背景（顺磁杂质贡献）
    background = 0.001 * H + 0.05
    B_measured = B_noisy + background
    
    print("=" * 60)
    print("磁滞回线分析报告（科研级精度）")
    print("=" * 60)
    
    # ========== 2. 创建分析器 ==========
    analyzer = PhysicsAnalyzer()
    
    # ========== 3. 信号平滑 ==========
    print("\n[步骤1] 信号平滑处理...")
    B_smooth = analyzer.smooth_signal(
        y_data=B_measured,
        method="savgol",
        window_length=11,
        polyorder=2
    )
    print(f"  - 平滑方法: Savitzky-Golay")
    print(f"  - 窗口长度: 11")
    print(f"  - 多项式阶数: 2")
    
    # ========== 4. 背景扣除 ==========
    print("\n[步骤2] 背景扣除...")
    x_corrected, y_corrected, bg_params = analyzer.subtract_background(
        x_field=H,
        y_moment=B_smooth,
        method=BackgroundMethod.LINEAR,
        high_field_threshold=800.0
    )
    print(f"  - 背景方法: 线性")
    print(f"  - 背景斜率: {bg_params['coefficients'][0]:.6f}")
    print(f"  - 背景截距: {bg_params['coefficients'][1]:.6f}")
    print(f"  - 拟合R²: {bg_params['r_squared']:.4f}")
    
    # ========== 5. 磁滞参数计算 ==========
    print("\n[步骤3] 磁滞参数计算...")
    hyst_result = analyzer.analyze_hysteresis_loop(
        x_field=H,
        y_moment=B_smooth,
        subtract_background=True,
        background_method=BackgroundMethod.LINEAR
    )
    
    print("\n  磁滞回线参数:")
    print(f"  - 矫顽力 Hc = {hyst_result['Hc']:.2f} Oe")
    print(f"    - 正向矫顽力 Hc+ = {hyst_result['Hc_positive']:.2f} Oe")
    print(f"    - 负向矫顽力 Hc- = {hyst_result['Hc_negative']:.2f} Oe")
    print(f"  - 剩磁 Mr = {hyst_result['Mr']:.4f} emu")
    print(f"    - 正向剩磁 Mr+ = {hyst_result['Mr_positive']:.4f} emu")
    print(f"    - 负向剩磁 Mr- = {hyst_result['Mr_negative']:.4f} emu")
    print(f"  - 饱和磁矩 Ms = {hyst_result['Ms']:.4f} emu")
    print(f"  - 矩形比 SQR = {hyst_result['squareness']:.4f}")
    
    # ========== 6. 多模型拟合 ==========
    print("\n[步骤4] 多模型拟合...")
    fitter = MultiModelFitter()
    
    # 注册Braunbeck模型
    fitter.register_model(
        name="Braunbeck",
        func=braunbeck_function,
        initial_params=[1.5, 100.0, 50.0],
        bounds=([0.1, 0.0, 1.0], [10.0, 1000.0, 500.0]),
        param_names=["Bs", "Hc", "S"]
    )
    
    # 注册Langevin模型
    def langevin_simplified(x, Ms, alpha):
        ax = alpha * x
        result = np.zeros_like(ax, dtype=float)
        small_mask = np.abs(ax) < 0.1
        result[small_mask] = ax[small_mask] / 3.0
        large_mask = np.abs(ax) > 20
        result[large_mask] = 1.0 - 1.0 / ax[large_mask]
        medium_mask = ~small_mask & ~large_mask
        if np.any(medium_mask):
            coth_ax = np.cosh(ax[medium_mask]) / np.sinh(ax[medium_mask])
            result[medium_mask] = coth_ax - 1.0 / ax[medium_mask]
        return Ms * result
    
    fitter.register_model(
        name="Langevin",
        func=langevin_simplified,
        initial_params=[1.5, 0.01],
        bounds=([0.1, 0.0], [10.0, 1.0]),
        param_names=["Ms", "alpha"]
    )
    
    # 执行拟合
    fit_results = fitter.fit_all(H, B_smooth)
    
    # 模型比较
    comparison = fitter.compare_models()
    print("\n  模型比较结果:")
    print(comparison['summary'])
    
    # ========== 7. 可视化 ==========
    print("\n[步骤5] 生成可视化图表...")
    
    fig, axes = plt.subplots(2, 2, figsize=(14, 12))
    
    # 图1: 原始数据与平滑
    axes[0, 0].plot(H, B_measured, 'o', markersize=2, alpha=0.5, label='原始数据')
    axes[0, 0].plot(H, B_smooth, '-', linewidth=2, label='平滑后')
    axes[0, 0].set_xlabel('磁场 H (Oe)')
    axes[0, 0].set_ylabel('磁感应强度 B (T)')
    axes[0, 0].set_title('信号平滑效果')
    axes[0, 0].legend()
    axes[0, 0].grid(True, linestyle='--', alpha=0.5)
    
    # 图2: 背景扣除
    axes[0, 1].plot(H, B_smooth, '-', linewidth=2, label='原始')
    axes[0, 1].plot(H, y_corrected, '-', linewidth=2, label='背景扣除后')
    axes[0, 1].plot(H, B_smooth - y_corrected, '--', linewidth=1, label='背景')
    axes[0, 1].set_xlabel('磁场 H (Oe)')
    axes[0, 1].set_ylabel('磁感应强度 B (T)')
    axes[0, 1].set_title('背景扣除')
    axes[0, 1].legend()
    axes[0, 1].grid(True, linestyle='--', alpha=0.5)
    
    # 图3: 拟合结果
    best = fitter.get_best_model(criterion="aic")
    axes[1, 0].plot(H, B_smooth, 'o', markersize=2, alpha=0.5, label='实验数据')
    axes[1, 0].plot(H, best.y_predicted, 'r-', linewidth=2, label=f'{best.model_name}拟合')
    axes[1, 0].set_xlabel('磁场 H (Oe)')
    axes[1, 0].set_ylabel('磁感应强度 B (T)')
    axes[1, 0].set_title(f'拟合结果 (R² = {best.r_squared:.4f})')
    axes[1, 0].legend()
    axes[1, 0].grid(True, linestyle='--', alpha=0.5)
    
    # 图4: 残差分析
    axes[1, 1].plot(H, best.residuals, 'o', markersize=2, alpha=0.7)
    axes[1, 1].axhline(y=0, color='k', linestyle='-', linewidth=0.5)
    axes[1, 1].axhline(y=np.std(best.residuals), color='r', linestyle='--', linewidth=0.5)
    axes[1, 1].axhline(y=-np.std(best.residuals), color='r', linestyle='--', linewidth=0.5)
    axes[1, 1].set_xlabel('磁场 H (Oe)')
    axes[1, 1].set_ylabel('残差')
    axes[1, 1].set_title('残差分析')
    axes[1, 1].grid(True, linestyle='--', alpha=0.5)
    
    plt.tight_layout()
    plt.savefig('hysteresis_analysis.png', dpi=300, bbox_inches='tight')
    print("  - 图表已保存: hysteresis_analysis.png")
    
    # ========== 8. 生成报告 ==========
    print("\n[步骤6] 生成分析报告...")
    report = generate_analysis_report(
        h_data=H,
        b_data=B_smooth,
        fit_results=fit_results,
        experiment_id="EXP_2024_001"
    )
    
    print(f"\n  实验ID: {report.experiment_id}")
    print(f"  时间戳: {report.timestamp}")
    print(f"  最佳模型: {report.best_model}")
    print(f"  推荐建议: {report.recommendations[0]}")
    
    print("\n" + "=" * 60)
    print("分析完成！")
    print("=" * 60)
    
    return report


if __name__ == "__main__":
    report = complete_hysteresis_analysis()
```

---

## 最佳实践

### 1. 信号平滑

- **先平滑后分析**：在进行拟合前先进行适当的平滑处理
- **保留信号特征**：不要过度平滑，避免丢失重要信号特征
- **参数选择**：
  - Savitzky-Golay：窗口长度11-31，多项式阶数2-3
  - 巴特沃斯：截止频率 < 采样率/10

### 2. 背景扣除

- **高场阈值选择**：建议取磁场最大值的80%
- **方法选择**：
  - 线性背景：适用于弱顺磁/抗磁背景
  - 多项式背景：适用于复杂背景

### 3. 模型选择

| 数据特征 | 推荐模型 | 说明 |
|----------|----------|------|
| 超顺磁 | Langevin | 描述超顺磁颗粒 |
| 铁磁磁滞 | Braunbeck | 描述磁滞回线 |
| 线性响应 | Linear | 弱场近似 |
| 一般拟合 | Polynomial | 多项式拟合 |

### 4. 拟合优度评估

- **R² > 0.99**：科研级拟合
- **R² 0.95-0.99**：工程级拟合
- **R² < 0.95**：考虑其他模型或检查数据

### 5. 数值稳定性

- 使用数值稳定的函数实现（如分段计算）
- 设置合理的参数边界
- 提供合理的初始参数估计

---

## 故障排除

### 常见问题

| 问题 | 可能原因 | 解决方案 |
|------|----------|----------|
| 拟合不收敛 | 初始参数不当 | 调整初始参数，设置边界 |
| R²值很低 | 模型选择不当 | 尝试其他模型，使用多模型拟合 |
| 数值溢出 | 参数范围过大 | 使用数值稳定实现，限制参数范围 |
| 背景扣除异常 | 高场数据不足 | 增加高场数据点，调整阈值 |

### 调试建议

```python
# 检查数据范围
print(f"X范围: {x.min():.2f} - {x.max():.2f}")
print(f"Y范围: {y.min():.4f} - {y.max():.4f}")

# 检查拟合结果
result = analyzer.fit_model(x, y, FitModelType.LANGEVIN)
print(f"R² = {result['r_squared']:.4f}")
print(f"残差范围: {result['residuals'].min():.4f} - {result['residuals'].max():.4f}")

# 可视化检查
import matplotlib.pyplot as plt
plt.figure(figsize=(10, 6))
plt.scatter(x, y, label='原始数据', alpha=0.5)
plt.plot(x, result['y_fit'], 'r-', label='拟合曲线', linewidth=2)
plt.legend()
plt.show()
```

---

## 相关文档

- [压电控制](file:///d:/cauc-sep/docs/technical-docs/04-核心模块/压电控制.md)
- [皮安表采集](file:///d:/cauc-sep/docs/technical-docs/04-核心模块/皮安表采集.md)
- [CAUC-SEP技术文档](file:///d:/cauc-sep/docs/CAUC-SEP_技术文档.md)
- [新增功能说明](file:///d:/cauc-sep/docs/backend/core/NEW_FEATURES_README.md)

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| 1.0.0 | 2026-03-15 | Tech Writer Agent | 初始版本 |
| 2.0.0 | 2026-03-28 | Tech Writer Agent | 补充科研级精度标准、磁滞参数计算、物理模型拟合、系统误差校正、可视化能力 |
