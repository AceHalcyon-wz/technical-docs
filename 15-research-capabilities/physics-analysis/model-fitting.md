# 物理模型拟合算法

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#模型拟合 #物理模型 #曲线拟合 #参数估计 #布里渊函数
- 关联模块：磁滞回线分析、数据分析引擎、科学计算
- 适用范围：Trae Agent 提示词、RAG检索、项目开发


<!--
文件名: model-fitting.md
路径: docs/technical-docs/15-research-capabilities/physics-analysis/model-fitting.md
功能: 物理模型拟合算法、系统误差校正、科研规范可视化
关键词: 布里渊函数, Langevin函数, 最小二乘拟合, 置信区间, 误差校正, 可视化
作者: Tech Writer Agent
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: 2.0.0
依赖: NumPy 1.24+, SciPy 1.11+, Matplotlib 3.8+
-->

**版本**: v2.0.0  
**更新日期**: 2026-03-28  
**精度标准**: 科研级（R² > 0.99）

---

## 目录

- [物理模型拟合算法库](#物理模型拟合算法库)
  - [布里渊函数拟合](#布里渊函数拟合)
  - [朗之万函数拟合](#朗之万函数拟合)
  - [最小二乘拟合算法](#最小二乘拟合算法)
  - [置信区间计算算法](#置信区间计算算法)
  - [拟合优度评估](#拟合优度评估)
- [系统误差校正算法](#系统误差校正算法)
  - [背景扣除算法](#背景扣除算法)
  - [漂移校正算法](#漂移校正算法)
  - [仪器响应校正算法](#仪器响应校正算法)
  - [综合误差校正流程](#综合误差校正流程)
- [科研规范可视化算法](#科研规范可视化算法)
  - [误差棒绘制算法](#误差棒绘制算法)
  - [置信区间可视化](#置信区间可视化)
  - [多曲线对比算法](#多曲线对比算法)
  - [期刊发表标准图表](#期刊发表标准图表)
- [完整代码示例](#完整代码示例)

---

[返回模块索引](file:///d:/cauc-sep/docs/technical-docs/15-research-capabilities/physics-analysis/README.md) | [磁滞回线分析](file:///d:/cauc-sep/docs/technical-docs/15-research-capabilities/physics-analysis/hysteresis-analysis.md)

---

## 物理模型拟合算法库

### 布里渊函数拟合

#### 物理背景

布里渊函数描述量子自旋系统的磁化行为：

$$B_J(x) = \frac{2J+1}{2J} \coth\left(\frac{2J+1}{2J}x\right) - \frac{1}{2J} \coth\left(\frac{x}{2J}\right)$$

其中：
- $J$: 总角动量量子数
- $x = \frac{g\mu_B J H}{k_B T}$: 无量纲磁场参数
- $g$: 朗德因子
- $\mu_B$: 玻尔磁子
- $k_B$: 玻尔兹曼常数
- $T$: 温度

#### 数值稳定实现

```python
"""
文件名: physics_models.py
路径: backend/core/analysis/physics_models.py
功能: 物理模型拟合算法库
作者: Agent
创建日期: 2026-03-28
依赖: NumPy 1.24+, SciPy 1.11+
安全约束: 所有特殊函数必须包含数值稳定性处理
"""

import numpy as np
from scipy.special import coth
from typing import Tuple, Optional
import warnings


def brillouin_function(
    x: np.ndarray,
    Ms: float,
    J: float,
    alpha: float
) -> np.ndarray:
    """
    布里渊函数的数值稳定实现
    
    Args:
        x: 自变量数组（通常为磁场H）
        Ms: 饱和磁矩 (emu)
        J: 总角动量量子数（半整数：1/2, 1, 3/2, ...）
        alpha: 拟合参数 (gμB/kT)
    
    Returns:
        np.ndarray: 布里渊函数值
    
    Raises:
        ValueError: J值无效
    
    Example:
        >>> H = np.linspace(0, 10000, 100)
        >>> M = brillouin_function(H, Ms=1.0, J=2.5, alpha=0.001)
    
    安全约束:
        1. J必须为正半整数
        2. 必须处理x=0处的奇点
        3. 大参数区域必须使用渐近展开
    """
    if J <= 0:
        raise ValueError(f"J必须为正数，当前值: {J}")
    
    if not np.isclose(2 * J, int(2 * J)):
        warnings.warn(f"J={J}不是半整数，结果可能不符合物理意义")
    
    ax = alpha * x
    result = np.zeros_like(ax, dtype=float)
    
    small_mask = np.abs(ax) < 0.01
    if np.any(small_mask):
        result[small_mask] = ((J + 1) / (3 * J)) * ax[small_mask]
    
    large_mask = np.abs(ax) > 20
    if np.any(large_mask):
        result[large_mask] = 1.0 - 1.0 / ax[large_mask]
    
    medium_mask = ~small_mask & ~large_mask
    if np.any(medium_mask):
        ax_med = ax[medium_mask]
        
        arg1 = (2 * J + 1) * ax_med / (2 * J)
        coth1 = np.cosh(arg1) / np.sinh(arg1)
        term1 = (2 * J + 1) / (2 * J) * coth1
        
        arg2 = ax_med / (2 * J)
        coth2 = np.cosh(arg2) / np.sinh(arg2)
        term2 = 1 / (2 * J) * coth2
        
        result[medium_mask] = term1 - term2
    
    return Ms * result


def fit_brillouin_function(
    H: np.ndarray,
    M: np.ndarray,
    J_fixed: Optional[float] = None,
    Ms_init: Optional[float] = None,
    alpha_init: Optional[float] = None,
    bounds: Optional[Tuple[Tuple[float, float, float], Tuple[float, float, float]]] = None
) -> Dict[str, any]:
    """
    布里渊函数拟合
    
    Args:
        H: 磁场数据数组 (Oe)
        M: 磁矩数据数组 (emu)
        J_fixed: 固定的J值（如果为None则拟合J）
        Ms_init: Ms初始值（如果为None则自动估计）
        alpha_init: alpha初始值（如果为None则自动估计）
        bounds: 参数边界 ((Ms_min, J_min, alpha_min), (Ms_max, J_max, alpha_max))
    
    Returns:
        dict: 包含拟合参数、误差、协方差矩阵、R²、残差等
    
    Raises:
        ValueError: 数据无效或拟合失败
    
    Example:
        >>> H = np.linspace(0, 10000, 100)
        >>> M_true = brillouin_function(H, Ms=1.0, J=2.5, alpha=0.001)
        >>> M_noisy = M_true + np.random.normal(0, 0.01, len(H))
        >>> result = fit_brillouin_function(H, M_noisy, J_fixed=2.5)
        >>> print(f"Ms = {result['Ms']:.4f} ± {result['Ms_error']:.4f}")
    
    安全约束:
        1. 必须提供合理的初始值或边界
        2. 拟合失败时必须返回明确错误信息
        3. 必须计算拟合优度和残差
    """
    from scipy.optimize import curve_fit
    from scipy.stats import chi2
    
    if len(H) < 10:
        raise ValueError("数据长度不足，至少需要10个数据点")
    
    if Ms_init is None:
        Ms_init = np.max(np.abs(M))
    
    if alpha_init is None:
        low_field_mask = H < 0.3 * np.max(H)
        if np.sum(low_field_mask) > 3:
            slope = np.polyfit(H[low_field_mask], M[low_field_mask], 1)[0]
            alpha_init = slope / Ms_init if Ms_init > 0 else 0.001
        else:
            alpha_init = 0.001
    
    if bounds is None:
        if J_fixed is not None:
            bounds = (
                (0.1 * Ms_init, 0.0001),
                (2.0 * Ms_init, 1.0)
            )
        else:
            bounds = (
                (0.1 * Ms_init, 0.5, 0.0001),
                (2.0 * Ms_init, 10.0, 1.0)
            )
    
    if J_fixed is not None:
        def fit_func(H, Ms, alpha):
            return brillouin_function(H, Ms, J_fixed, alpha)
        
        p0 = [Ms_init, alpha_init]
    else:
        def fit_func(H, Ms, J, alpha):
            return brillouin_function(H, Ms, J, alpha)
        
        p0 = [Ms_init, 2.5, alpha_init]
    
    try:
        popt, pcov = curve_fit(
            fit_func,
            H, M,
            p0=p0,
            bounds=bounds,
            maxfev=10000,
            method='trf'
        )
    except Exception as e:
        raise RuntimeError(f"布里渊函数拟合失败: {str(e)}")
    
    perr = np.sqrt(np.diag(pcov))
    
    if J_fixed is not None:
        Ms_fit, alpha_fit = popt
        Ms_error, alpha_error = perr
        J_fit = J_fixed
        J_error = 0.0
    else:
        Ms_fit, J_fit, alpha_fit = popt
        Ms_error, J_error, alpha_error = perr
    
    M_fit = fit_func(H, *popt)
    residuals = M - M_fit
    ss_res = np.sum(residuals**2)
    ss_tot = np.sum((M - np.mean(M))**2)
    r_squared = 1 - ss_res / ss_tot if ss_tot > 0 else 0.0
    
    n = len(H)
    k = len(popt)
    aic = n * np.log(ss_res / n) + 2 * k
    bic = n * np.log(ss_res / n) + k * np.log(n)
    
    return {
        "Ms": Ms_fit,
        "J": J_fit,
        "alpha": alpha_fit,
        "Ms_error": Ms_error,
        "J_error": J_error,
        "alpha_error": alpha_error,
        "covariance": pcov,
        "r_squared": r_squared,
        "aic": aic,
        "bic": bic,
        "residuals": residuals,
        "M_fit": M_fit
    }
```

---

### 朗之万函数拟合

#### 物理背景

Langevin函数描述超顺磁颗粒的磁化行为：

$$L(x) = \coth(x) - \frac{1}{x}$$

其中 $x = \frac{\mu H}{k_B T}$，$\mu$ 为颗粒磁矩。

#### 数值稳定实现

```python
def langevin_function(
    x: np.ndarray,
    Ms: float,
    alpha: float
) -> np.ndarray:
    """
    Langevin函数的数值稳定实现
    
    Args:
        x: 自变量数组（通常为磁场H）
        Ms: 饱和磁矩 (emu)
        alpha: 拟合参数 (μ/kT)
    
    Returns:
        np.ndarray: Langevin函数值
    
    Example:
        >>> H = np.linspace(0, 10000, 100)
        >>> M = langevin_function(H, Ms=1.0, alpha=0.001)
    
    安全约束:
        1. 必须处理x=0处的奇点
        2. 大参数区域必须使用渐近展开
        3. 小参数区域必须使用泰勒展开
    """
    ax = alpha * x
    result = np.zeros_like(ax, dtype=float)
    
    small_mask = np.abs(ax) < 0.1
    if np.any(small_mask):
        ax_small = ax[small_mask]
        result[small_mask] = (
            ax_small / 3.0
            - (ax_small ** 3) / 45.0
            + 2 * (ax_small ** 5) / 945.0
            - (ax_small ** 7) / 4725.0
        )
    
    large_mask = np.abs(ax) > 20
    if np.any(large_mask):
        result[large_mask] = 1.0 - 1.0 / ax[large_mask]
    
    medium_mask = ~small_mask & ~large_mask
    if np.any(medium_mask):
        ax_med = ax[medium_mask]
        coth_ax = np.cosh(ax_med) / np.sinh(ax_med)
        result[medium_mask] = coth_ax - 1.0 / ax_med
    
    return Ms * result


def fit_langevin_function(
    H: np.ndarray,
    M: np.ndarray,
    Ms_init: Optional[float] = None,
    alpha_init: Optional[float] = None,
    bounds: Optional[Tuple[Tuple[float, float], Tuple[float, float]]] = None
) -> Dict[str, any]:
    """
    Langevin函数拟合
    
    Args:
        H: 磁场数据数组 (Oe)
        M: 磁矩数据数组 (emu)
        Ms_init: Ms初始值
        alpha_init: alpha初始值
        bounds: 参数边界
    
    Returns:
        dict: 拟合结果字典
    
    Example:
        >>> H = np.linspace(0, 10000, 100)
        >>> M_true = langevin_function(H, Ms=1.0, alpha=0.001)
        >>> M_noisy = M_true + np.random.normal(0, 0.01, len(H))
        >>> result = fit_langevin_function(H, M_noisy)
        >>> print(f"Ms = {result['Ms']:.4f}, alpha = {result['alpha']:.6f}")
    """
    from scipy.optimize import curve_fit
    
    if Ms_init is None:
        Ms_init = np.max(np.abs(M))
    
    if alpha_init is None:
        low_field_mask = H < 0.3 * np.max(H)
        if np.sum(low_field_mask) > 3:
            slope = np.polyfit(H[low_field_mask], M[low_field_mask], 1)[0]
            alpha_init = slope / Ms_init if Ms_init > 0 else 0.001
        else:
            alpha_init = 0.001
    
    if bounds is None:
        bounds = (
            (0.1 * Ms_init, 0.0001),
            (2.0 * Ms_init, 1.0)
        )
    
    def fit_func(H, Ms, alpha):
        return langevin_function(H, Ms, alpha)
    
    try:
        popt, pcov = curve_fit(
            fit_func,
            H, M,
            p0=[Ms_init, alpha_init],
            bounds=bounds,
            maxfev=10000,
            method='trf'
        )
    except Exception as e:
        raise RuntimeError(f"Langevin函数拟合失败: {str(e)}")
    
    Ms_fit, alpha_fit = popt
    Ms_error, alpha_error = np.sqrt(np.diag(pcov))
    
    M_fit = fit_func(H, *popt)
    residuals = M - M_fit
    ss_res = np.sum(residuals**2)
    ss_tot = np.sum((M - np.mean(M))**2)
    r_squared = 1 - ss_res / ss_tot if ss_tot > 0 else 0.0
    
    return {
        "Ms": Ms_fit,
        "alpha": alpha_fit,
        "Ms_error": Ms_error,
        "alpha_error": alpha_error,
        "covariance": pcov,
        "r_squared": r_squared,
        "residuals": residuals,
        "M_fit": M_fit
    }
```

---

### 最小二乘拟合算法

#### Levenberg-Marquardt算法

```python
def levenberg_marquardt_fit(
    x_data: np.ndarray,
    y_data: np.ndarray,
    model_func: callable,
    p0: np.ndarray,
    sigma: Optional[np.ndarray] = None,
    max_iter: int = 100,
    tol: float = 1e-8
) -> Dict[str, any]:
    """
    Levenberg-Marquardt最小二乘拟合算法
    
    Args:
        x_data: 自变量数据
        y_data: 因变量数据
        model_func: 模型函数 f(x, *params)
        p0: 初始参数值
        sigma: 数据不确定度（权重）
        max_iter: 最大迭代次数
        tol: 收敛容差
    
    Returns:
        dict: 拟合结果
    
    Example:
        >>> def linear_model(x, a, b):
        ...     return a * x + b
        >>> x = np.linspace(0, 10, 100)
        >>> y = 2 * x + 1 + np.random.normal(0, 0.1, 100)
        >>> result = levenberg_marquardt_fit(x, y, linear_model, [1, 0])
    
    安全约束:
        1. 必须检查雅可比矩阵奇异性
        2. 必须处理迭代不收敛情况
        3. 必须提供收敛诊断信息
    """
    from scipy.optimize import least_squares
    
    n_params = len(p0)
    n_data = len(x_data)
    
    def residuals(params):
        return y_data - model_func(x_data, *params)
    
    if sigma is not None:
        def weighted_residuals(params):
            return (y_data - model_func(x_data, *params)) / sigma
        residual_func = weighted_residuals
    else:
        residual_func = residuals
    
    try:
        result = least_squares(
            residual_func,
            p0,
            method='lm',
            max_nfev=max_iter * 10,
            ftol=tol,
            xtol=tol,
            gtol=tol
        )
    except Exception as e:
        raise RuntimeError(f"Levenberg-Marquardt拟合失败: {str(e)}")
    
    if not result.success:
        warnings.warn(f"拟合未完全收敛: {result.message}")
    
    J = result.jac
    residual = result.fun
    
    dof = n_data - n_params
    if dof > 0:
        s_squared = np.sum(residual**2) / dof
    else:
        s_squared = np.sum(residual**2) / n_data
        warnings.warn("自由度不足，协方差估计可能不准确")
    
    try:
        JTJ = J.T @ J
        covariance = np.linalg.inv(JTJ) * s_squared
    except np.linalg.LinAlgError:
        warnings.warn("雅可比矩阵奇异，协方差估计失败")
        covariance = np.eye(n_params) * np.inf
    
    perr = np.sqrt(np.diag(covariance))
    
    y_fit = model_func(x_data, *result.x)
    ss_res = np.sum(residual**2)
    ss_tot = np.sum((y_data - np.mean(y_data))**2)
    r_squared = 1 - ss_res / ss_tot if ss_tot > 0 else 0.0
    
    if sigma is not None:
        chi_squared = np.sum((residual / sigma)**2)
        p_value = 1 - chi2.cdf(chi_squared, dof)
    else:
        chi_squared = None
        p_value = None
    
    return {
        "params": result.x,
        "params_error": perr,
        "covariance": covariance,
        "r_squared": r_squared,
        "chi_squared": chi_squared,
        "p_value": p_value,
        "residuals": residual,
        "y_fit": y_fit,
        "n_iterations": result.nfev,
        "success": result.success,
        "message": result.message
    }
```

---

### 置信区间计算算法

#### 参数置信区间

```python
def calculate_confidence_intervals(
    params: np.ndarray,
    covariance: np.ndarray,
    confidence_level: float = 0.95,
    n_data: Optional[int] = None,
    method: str = "asymptotic"
) -> Dict[str, np.ndarray]:
    """
    计算参数置信区间
    
    Args:
        params: 拟合参数值
        covariance: 协方差矩阵
        confidence_level: 置信水平（默认0.95，即95%置信区间）
        n_data: 数据点数（用于t分布方法）
        method: 计算方法
            - "asymptotic": 渐近正态分布（大样本）
            - "t_distribution": t分布（小样本）
            - "bootstrap": 自助法（非参数）
    
    Returns:
        dict: 包含置信区间上下限、宽度、标准误差
    
    Example:
        >>> params = np.array([1.0, 2.0])
        >>> cov = np.array([[0.01, 0.001], [0.001, 0.02]])
        >>> ci = calculate_confidence_intervals(params, cov, 0.95)
        >>> print(f"参数1: {params[0]:.3f} [{ci['lower'][0]:.3f}, {ci['upper'][0]:.3f}]")
    
    安全约束:
        1. 协方差矩阵必须对称正定
        2. 置信水平必须在(0, 1)范围内
    """
    from scipy.stats import norm, t
    
    if not 0 < confidence_level < 1:
        raise ValueError(f"置信水平必须在(0, 1)范围内，当前值: {confidence_level}")
    
    n_params = len(params)
    standard_error = np.sqrt(np.diag(covariance))
    
    if method == "asymptotic":
        z_value = norm.ppf((1 + confidence_level) / 2)
        margin = z_value * standard_error
        
    elif method == "t_distribution":
        if n_data is None:
            warnings.warn("未提供数据点数，使用渐近方法")
            z_value = norm.ppf((1 + confidence_level) / 2)
        else:
            dof = n_data - n_params
            if dof <= 0:
                warnings.warn("自由度不足，使用渐近方法")
                z_value = norm.ppf((1 + confidence_level) / 2)
            else:
                z_value = t.ppf((1 + confidence_level) / 2, dof)
        margin = z_value * standard_error
        
    elif method == "bootstrap":
        warnings.warn("自助法需要原始数据，返回标准误差估计")
        margin = standard_error
        
    else:
        raise ValueError(f"未知的计算方法: {method}")
    
    lower = params - margin
    upper = params + margin
    width = 2 * margin
    
    return {
        "lower": lower,
        "upper": upper,
        "width": width,
        "standard_error": standard_error,
        "z_value": z_value if method != "bootstrap" else None,
        "method": method
    }


def calculate_prediction_band(
    x_data: np.ndarray,
    params: np.ndarray,
    covariance: np.ndarray,
    model_func: callable,
    confidence_level: float = 0.95,
    n_data: int = None
) -> Dict[str, np.ndarray]:
    """
    计算预测带（Prediction Band）
    
    预测带考虑了参数不确定性和数据噪声，比置信带更宽。
    
    Args:
        x_data: 自变量数据
        params: 拟合参数
        covariance: 协方差矩阵
        model_func: 模型函数
        confidence_level: 置信水平
        n_data: 数据点数
    
    Returns:
        dict: 包含预测带上下限
    
    Example:
        >>> def linear_model(x, a, b):
        ...     return a * x + b
        >>> x = np.linspace(0, 10, 100)
        >>> params = [2, 1]
        >>> cov = np.array([[0.01, 0], [0, 0.02]])
        >>> band = calculate_prediction_band(x, params, cov, linear_model, 0.95, 100)
    """
    from scipy.stats import t
    import numdifftools as nd
    
    n_params = len(params)
    
    y_pred = model_func(x_data, *params)
    
    def model_at_x(params_vec, x_val):
        return model_func(x_val, *params_vec)
    
    J = np.zeros((len(x_data), n_params))
    for i, x_val in enumerate(x_data):
        grad_func = nd.Gradient(lambda p: model_at_x(p, x_val))
        J[i, :] = grad_func(params)
    
    param_uncertainty = np.sqrt(np.diag(J @ covariance @ J.T))
    
    if n_data is not None and n_data > n_params:
        noise_estimate = np.mean(param_uncertainty) * 2
    else:
        noise_estimate = np.mean(param_uncertainty)
    
    total_uncertainty = np.sqrt(param_uncertainty**2 + noise_estimate**2)
    
    if n_data is not None and n_data > n_params:
        dof = n_data - n_params
        t_value = t.ppf((1 + confidence_level) / 2, dof)
    else:
        from scipy.stats import norm
        t_value = norm.ppf((1 + confidence_level) / 2)
    
    lower = y_pred - t_value * total_uncertainty
    upper = y_pred + t_value * total_uncertainty
    
    return {
        "y_pred": y_pred,
        "lower": lower,
        "upper": upper,
        "param_uncertainty": param_uncertainty,
        "total_uncertainty": total_uncertainty
    }
```

---

### 拟合优度评估

```python
def calculate_goodness_of_fit(
    y_data: np.ndarray,
    y_fit: np.ndarray,
    n_params: int,
    sigma: Optional[np.ndarray] = None
) -> Dict[str, float]:
    """
    计算拟合优度指标
    
    Args:
        y_data: 原始数据
        y_fit: 拟合值
        n_params: 参数个数
        sigma: 数据不确定度
    
    Returns:
        dict: 包含R²、调整后R²、RMSE、MAE、卡方值、AIC、BIC等指标
    
    Example:
        >>> y_data = np.array([1, 2, 3, 4, 5])
        >>> y_fit = np.array([1.1, 2.2, 2.9, 4.1, 4.8])
        >>> metrics = calculate_goodness_of_fit(y_data, y_fit, 2)
        >>> print(f"R² = {metrics['r_squared']:.4f}")
    """
    n_data = len(y_data)
    residuals = y_data - y_fit
    
    ss_res = np.sum(residuals**2)
    ss_tot = np.sum((y_data - np.mean(y_data))**2)
    r_squared = 1 - ss_res / ss_tot if ss_tot > 0 else 0.0
    
    dof = n_data - n_params
    if dof > 0 and n_data > 1:
        adjusted_r_squared = 1 - (1 - r_squared) * (n_data - 1) / dof
    else:
        adjusted_r_squared = r_squared
    
    rmse = np.sqrt(np.mean(residuals**2))
    mae = np.mean(np.abs(residuals))
    
    if sigma is not None:
        chi_squared = np.sum((residuals / sigma)**2)
        reduced_chi_squared = chi_squared / dof if dof > 0 else chi_squared
    else:
        chi_squared = None
        reduced_chi_squared = None
    
    if ss_res > 0:
        aic = n_data * np.log(ss_res / n_data) + 2 * n_params
        bic = n_data * np.log(ss_res / n_data) + n_params * np.log(n_data)
    else:
        aic = -np.inf
        bic = -np.inf
    
    return {
        "r_squared": r_squared,
        "adjusted_r_squared": adjusted_r_squared,
        "rmse": rmse,
        "mae": mae,
        "chi_squared": chi_squared,
        "reduced_chi_squared": reduced_chi_squared,
        "aic": aic,
        "bic": bic,
        "n_data": n_data,
        "n_params": n_params,
        "dof": dof
    }
```

---

## 系统误差校正算法

### 背景扣除算法

#### 线性背景扣除

```python
"""
文件名: error_correction.py
路径: backend/core/analysis/error_correction.py
功能: 系统误差校正算法
作者: Agent
创建日期: 2026-03-28
依赖: NumPy 1.24+, SciPy 1.11+
安全约束: 所有校正操作必须保留原始数据备份
"""

import numpy as np
from scipy.optimize import curve_fit
from scipy.signal import savgol_filter
from typing import Tuple, Optional, Dict
import warnings


def linear_background_subtraction(
    H: np.ndarray,
    M: np.ndarray,
    high_field_threshold: float = 0.8,
    fit_method: str = "least_squares"
) -> Tuple[np.ndarray, np.ndarray, Dict]:
    """
    线性背景扣除
    
    Args:
        H: 磁场数据 (Oe)
        M: 磁矩数据 (emu)
        high_field_threshold: 高场区阈值（相对于最大磁场）
        fit_method: 拟合方法 ("least_squares", "robust")
    
    Returns:
        Tuple: (校正后H, 校正后M, 拟合参数字典)
    
    Example:
        >>> H = np.linspace(-1000, 1000, 100)
        >>> M = np.tanh(H/200) + 0.001 * H
        >>> H_corr, M_corr, params = linear_background_subtraction(H, M)
    
    安全约束:
        1. 必须验证高场区数据点数
        2. 必须返回背景参数用于可追溯性
    """
    H_max = np.max(np.abs(H))
    high_field_mask = np.abs(H) > high_field_threshold * H_max
    
    if np.sum(high_field_mask) < 5:
        warnings.warn(f"高场区数据点不足（{np.sum(high_field_mask)}个），背景扣除可能不准确")
    
    H_high = H[high_field_mask]
    M_high = M[high_field_mask]
    
    if fit_method == "least_squares":
        coeffs = np.polyfit(H_high, M_high, 1)
    elif fit_method == "robust":
        from scipy.optimize import least_squares
        
        def linear_model(H, a, b):
            return a * H + b
        
        def residuals(params):
            return M_high - linear_model(H_high, *params)
        
        result = least_squares(residuals, [0, 0], loss='huber')
        coeffs = result.x[::-1]
    else:
        raise ValueError(f"未知的拟合方法: {fit_method}")
    
    background = np.polyval(coeffs, H)
    M_corrected = M - background
    
    fit_params = {
        "slope": coeffs[0],
        "intercept": coeffs[1],
        "method": fit_method,
        "n_high_field_points": np.sum(high_field_mask),
        "r_squared": 1 - np.sum((M_high - background[high_field_mask])**2) / 
                        np.sum((M_high - np.mean(M_high))**2)
    }
    
    return H, M_corrected, fit_params


def polynomial_background_subtraction(
    H: np.ndarray,
    M: np.ndarray,
    order: int = 2,
    high_field_threshold: float = 0.8
) -> Tuple[np.ndarray, np.ndarray, Dict]:
    """
    多项式背景扣除
    
    Args:
        H: 磁场数据 (Oe)
        M: 磁矩数据 (emu)
        order: 多项式阶数
        high_field_threshold: 高场区阈值
    
    Returns:
        Tuple: (校正后H, 校正后M, 拟合参数)
    """
    H_max = np.max(np.abs(H))
    high_field_mask = np.abs(H) > high_field_threshold * H_max
    
    if np.sum(high_field_mask) < order + 1:
        raise ValueError(f"高场区数据点不足，至少需要{order + 1}个点进行{order}阶拟合")
    
    H_high = H[high_field_mask]
    M_high = M[high_field_mask]
    coeffs = np.polyfit(H_high, M_high, order)
    
    background = np.polyval(coeffs, H)
    M_corrected = M - background
    
    fit_params = {
        "coefficients": coeffs.tolist(),
        "order": order,
        "n_high_field_points": np.sum(high_field_mask),
        "r_squared": 1 - np.sum((M_high - background[high_field_mask])**2) / 
                        np.sum((M_high - np.mean(M_high))**2)
    }
    
    return H, M_corrected, fit_params


def adaptive_background_subtraction(
    H: np.ndarray,
    M: np.ndarray,
    method: str = "asymmetric_least_squares",
    **kwargs
) -> Tuple[np.ndarray, np.ndarray, Dict]:
    """
    自适应背景扣除
    
    Args:
        H: 磁场数据
        M: 磁矩数据
        method: 方法
            - "asymmetric_least_squares": 非对称最小二乘
            - "morphological": 形态学方法
            - "rolling_ball": 滚球算法
        **kwargs: 方法特定参数
    
    Returns:
        Tuple: (校正后H, 校正后M, 背景参数)
    """
    if method == "asymmetric_least_squares":
        lam = kwargs.get("lam", 1e6)
        p = kwargs.get("p", 0.01)
        n_iter = kwargs.get("n_iter", 10)
        
        L = len(M)
        D = np.diff(np.eye(L), 2)
        D = lam * D.T @ D
        w = np.ones(L)
        
        for _ in range(n_iter):
            W = np.diag(w)
            Z = W + D
            z = np.linalg.solve(Z, w * M)
            w = p * (M > z) + (1 - p) * (M <= z)
        
        background = z
        
    elif method == "morphological":
        from scipy.ndimage import minimum_filter1d
        
        window_size = kwargs.get("window_size", 51)
        background = minimum_filter1d(M, size=window_size)
        background = savgol_filter(background, window_length=window_size, polyorder=2)
        
    elif method == "rolling_ball":
        radius = kwargs.get("radius", 50)
        
        from scipy.ndimage import minimum_filter1d
        background = minimum_filter1d(M, size=2 * radius + 1)
        
    else:
        raise ValueError(f"未知的背景扣除方法: {method}")
    
    M_corrected = M - background
    
    fit_params = {
        "method": method,
        "background": background,
        **kwargs
    }
    
    return H, M_corrected, fit_params
```

---

### 漂移校正算法

#### 温度漂移校正

```python
def temperature_drift_correction(
    data: np.ndarray,
    temperature: np.ndarray,
    reference_temp: float = 300.0,
    correction_coefficient: Optional[float] = None,
    method: str = "linear"
) -> Tuple[np.ndarray, Dict]:
    """
    温度漂移校正
    
    Args:
        data: 原始测量数据
        temperature: 温度数据数组 (K)
        reference_temp: 参考温度 (K)
        correction_coefficient: 温度系数（如果为None则自动拟合）
        method: 校正方法 ("linear", "polynomial")
    
    Returns:
        Tuple: (校正后数据, 校正参数)
    
    Example:
        >>> data = np.array([1.0, 1.02, 0.98, 1.01])
        >>> temp = np.array([300, 310, 290, 305])
        >>> data_corr, params = temperature_drift_correction(data, temp, 300.0)
    """
    if len(data) != len(temperature):
        raise ValueError("数据和温度数组长度不匹配")
    
    if not np.all(np.isfinite(temperature)):
        raise ValueError("温度数据包含无效值")
    
    if correction_coefficient is None:
        temp_deviation = temperature - reference_temp
        
        if method == "linear":
            coeffs = np.polyfit(temp_deviation, data, 1)
            correction_coefficient = coeffs[0]
            
        elif method == "polynomial":
            coeffs = np.polyfit(temp_deviation, data, 2)
            correction_coefficient = coeffs[1]
            
        else:
            raise ValueError(f"未知的校正方法: {method}")
    
    temp_deviation = temperature - reference_temp
    data_corrected = data - correction_coefficient * temp_deviation
    
    correction_params = {
        "correction_coefficient": correction_coefficient,
        "reference_temp": reference_temp,
        "method": method,
        "temp_range": (float(np.min(temperature)), float(np.max(temperature)))
    }
    
    return data_corrected, correction_params


def time_drift_correction(
    data: np.ndarray,
    time: np.ndarray,
    method: str = "linear",
    reference_time: Optional[float] = None
) -> Tuple[np.ndarray, Dict]:
    """
    时间漂移校正
    
    Args:
        data: 原始测量数据
        time: 时间数据数组 (s)
        method: 校正方法 ("linear", "exponential", "polynomial")
        reference_time: 参考时间（默认为时间中点）
    
    Returns:
        Tuple: (校正后数据, 校正参数)
    """
    if reference_time is None:
        reference_time = np.median(time)
    
    time_deviation = time - reference_time
    
    if method == "linear":
        coeffs = np.polyfit(time_deviation, data, 1)
        drift = np.polyval(coeffs, time_deviation)
        data_corrected = data - drift + coeffs[1]
        
    elif method == "exponential":
        from scipy.optimize import curve_fit
        
        def exp_drift(t, a, b, c):
            return a * np.exp(b * t) + c
        
        try:
            popt, _ = curve_fit(exp_drift, time_deviation, data, p0=[0.01, 0.001, np.mean(data)])
            drift = exp_drift(time_deviation, *popt)
            data_corrected = data - drift + popt[2]
        except:
            warnings.warn("指数拟合失败，使用线性校正")
            coeffs = np.polyfit(time_deviation, data, 1)
            drift = np.polyval(coeffs, time_deviation)
            data_corrected = data - drift + coeffs[1]
            
    elif method == "polynomial":
        coeffs = np.polyfit(time_deviation, data, 2)
        drift = np.polyval(coeffs, time_deviation)
        data_corrected = data - drift + coeffs[-1]
        
    else:
        raise ValueError(f"未知的校正方法: {method}")
    
    correction_params = {
        "method": method,
        "reference_time": reference_time,
        "time_range": (float(np.min(time)), float(np.max(time)))
    }
    
    return data_corrected, correction_params
```

---

### 仪器响应校正算法

#### 仪器响应函数校正

```python
def instrument_response_correction(
    signal: np.ndarray,
    response_function: np.ndarray,
    method: str = "deconvolution",
    regularization: float = 0.01
) -> Tuple[np.ndarray, Dict]:
    """
    仪器响应函数校正（去卷积）
    
    Args:
        signal: 原始信号
        response_function: 仪器响应函数（点扩散函数）
        method: 校正方法 ("deconvolution", "wiener", "richardson_lucy")
        regularization: 正则化参数
    
    Returns:
        Tuple: (校正后信号, 校正参数)
    
    Example:
        >>> signal = np.random.randn(100)
        >>> response = np.exp(-np.linspace(0, 5, 20))
        >>> response /= np.sum(response)
        >>> signal_corr, params = instrument_response_correction(signal, response)
    
    安全约束:
        1. 响应函数必须归一化
        2. 去卷积必须包含正则化避免噪声放大
    """
    from scipy.signal import convolve, deconvolve, fftconvolve
    from scipy.fft import fft, ifft, fftfreq
    
    response_function = response_function / np.sum(response_function)
    
    if method == "deconvolution":
        try:
            signal_corrected, _ = deconvolve(signal, response_function)
        except:
            warnings.warn("直接去卷积失败，使用Wiener滤波")
            method = "wiener"
            signal_corrected = None
        
    if method == "wiener":
        n = len(signal)
        m = len(response_function)
        
        signal_padded = np.zeros(n + m - 1)
        signal_padded[:n] = signal
        
        response_padded = np.zeros(n + m - 1)
        response_padded[:m] = response_function
        
        S = fft(signal_padded)
        R = fft(response_padded)
        
        H = np.conj(R) / (np.abs(R)**2 + regularization)
        
        signal_corrected = np.real(ifft(S * H))[:n]
        
    elif method == "richardson_lucy":
        n_iter = kwargs.get("n_iter", 50)
        
        signal_corrected = np.ones_like(signal)
        
        for _ in range(n_iter):
            estimate = convolve(signal_corrected, response_function, mode='same')
            estimate = np.where(estimate > 1e-10, estimate, 1e-10)
            ratio = signal / estimate
            correction = convolve(ratio, response_function[::-1], mode='same')
            signal_corrected = signal_corrected * correction
        
    else:
        raise ValueError(f"未知的校正方法: {method}")
    
    correction_params = {
        "method": method,
        "regularization": regularization,
        "response_function_length": len(response_function)
    }
    
    return signal_corrected, correction_params


def sensitivity_correction(
    signal: np.ndarray,
    sensitivity_curve: np.ndarray,
    reference_conditions: Dict
) -> Tuple[np.ndarray, Dict]:
    """
    探头灵敏度校正
    
    Args:
        signal: 原始信号
        sensitivity_curve: 灵敏度校准曲线（相对于参考条件）
        reference_conditions: 参考条件字典
    
    Returns:
        Tuple: (校正后信号, 校正参数)
    """
    if len(signal) != len(sensitivity_curve):
        raise ValueError("信号和灵敏度曲线长度不匹配")
    
    signal_corrected = signal / sensitivity_curve
    
    correction_params = {
        "reference_conditions": reference_conditions,
        "sensitivity_range": (float(np.min(sensitivity_curve)), float(np.max(sensitivity_curve)))
    }
    
    return signal_corrected, correction_params
```

---

### 综合误差校正流程

```python
class ErrorCorrectionPipeline:
    """
    综合误差校正流水线
    
    按顺序执行背景扣除、漂移校正、仪器响应校正。
    """
    
    def __init__(self):
        self.correction_steps = []
        self.correction_history = []
    
    def add_background_correction(
        self,
        method: str = "linear",
        **kwargs
    ):
        """添加背景扣除步骤"""
        self.correction_steps.append({
            "type": "background",
            "method": method,
            "params": kwargs
        })
    
    def add_drift_correction(
        self,
        drift_type: str = "temperature",
        **kwargs
    ):
        """添加漂移校正步骤"""
        self.correction_steps.append({
            "type": "drift",
            "drift_type": drift_type,
            "params": kwargs
        })
    
    def add_instrument_correction(
        self,
        method: str = "wiener",
        **kwargs
    ):
        """添加仪器响应校正步骤"""
        self.correction_steps.append({
            "type": "instrument",
            "method": method,
            "params": kwargs
        })
    
    def run(
        self,
        H: np.ndarray,
        M: np.ndarray,
        **additional_data
    ) -> Tuple[np.ndarray, np.ndarray, List[Dict]]:
        """
        执行校正流水线
        
        Args:
            H: 磁场数据
            M: 磁矩数据
            **additional_data: 附加数据（如温度、时间等）
        
        Returns:
            Tuple: (校正后H, 校正后M, 校正历史)
        """
        self.correction_history = []
        H_current = H.copy()
        M_current = M.copy()
        
        for step in self.correction_steps:
            if step["type"] == "background":
                if step["method"] == "linear":
                    H_current, M_current, params = linear_background_subtraction(
                        H_current, M_current, **step["params"]
                    )
                elif step["method"] == "polynomial":
                    H_current, M_current, params = polynomial_background_subtraction(
                        H_current, M_current, **step["params"]
                    )
                elif step["method"] == "adaptive":
                    H_current, M_current, params = adaptive_background_subtraction(
                        H_current, M_current, **step["params"]
                    )
                
            elif step["type"] == "drift":
                if step["drift_type"] == "temperature":
                    if "temperature" not in additional_data:
                        warnings.warn("未提供温度数据，跳过温度漂移校正")
                        continue
                    M_current, params = temperature_drift_correction(
                        M_current, additional_data["temperature"], **step["params"]
                    )
                elif step["drift_type"] == "time":
                    if "time" not in additional_data:
                        warnings.warn("未提供时间数据，跳过时间漂移校正")
                        continue
                    M_current, params = time_drift_correction(
                        M_current, additional_data["time"], **step["params"]
                    )
                
            elif step["type"] == "instrument":
                if "response_function" not in additional_data:
                    warnings.warn("未提供仪器响应函数，跳过仪器响应校正")
                    continue
                M_current, params = instrument_response_correction(
                    M_current, additional_data["response_function"], 
                    method=step["method"], **step["params"]
                )
            
            self.correction_history.append({
                "step": step,
                "params": params
            })
        
        return H_current, M_current, self.correction_history
```

---

## 科研规范可视化算法

### 误差棒绘制算法

#### 标准差/标准误/置信区间误差棒

```python
"""
文件名: scientific_visualization.py
路径: backend/core/visualization/scientific_visualization.py
功能: 科研规范可视化算法
作者: Agent
创建日期: 2026-03-28
依赖: Matplotlib 3.8+, NumPy 1.24+
安全约束: 所有图表必须符合期刊发表标准
"""

import numpy as np
import matplotlib.pyplot as plt
from matplotlib.figure import Figure
from typing import List, Optional, Tuple, Dict
import warnings


def calculate_error_bars(
    data: np.ndarray,
    error_type: str = "std",
    confidence_level: float = 0.95,
    n_measurements: Optional[int] = None
) -> np.ndarray:
    """
    计算误差棒
    
    Args:
        data: 数据数组（可以是多维，沿第一维计算）
        error_type: 误差类型
            - "std": 标准差
            - "sem": 标准误（标准误差）
            - "ci": 置信区间
            - "range": 数据范围
        confidence_level: 置信水平（仅用于ci类型）
        n_measurements: 测量次数（用于sem计算）
    
    Returns:
        np.ndarray: 误差值（对称误差棒）
    
    Example:
        >>> data = np.random.randn(10, 100)
        >>> errors = calculate_error_bars(data, error_type="sem")
    """
    from scipy.stats import t
    
    if data.ndim == 1:
        data = data.reshape(1, -1)
    
    n_samples = data.shape[0]
    
    if error_type == "std":
        errors = np.std(data, axis=0, ddof=1)
        
    elif error_type == "sem":
        std = np.std(data, axis=0, ddof=1)
        if n_measurements is None:
            n_measurements = n_samples
        errors = std / np.sqrt(n_measurements)
        
    elif error_type == "ci":
        std = np.std(data, axis=0, ddof=1)
        if n_measurements is None:
            n_measurements = n_samples
        sem = std / np.sqrt(n_measurements)
        
        dof = n_measurements - 1
        if dof > 0:
            t_value = t.ppf((1 + confidence_level) / 2, dof)
        else:
            from scipy.stats import norm
            t_value = norm.ppf((1 + confidence_level) / 2)
        
        errors = t_value * sem
        
    elif error_type == "range":
        errors = (np.max(data, axis=0) - np.min(data, axis=0)) / 2
        
    else:
        raise ValueError(f"未知的误差类型: {error_type}")
    
    errors = np.where(errors == 0, 1e-10, errors)
    
    return errors


def plot_with_error_bars(
    x_data: np.ndarray,
    y_data: np.ndarray,
    y_errors: Optional[np.ndarray] = None,
    x_errors: Optional[np.ndarray] = None,
    error_type: str = "std",
    confidence_level: float = 0.95,
    marker: str = "o",
    markersize: int = 6,
    capsize: int = 4,
    capthick: int = 1,
    elinewidth: int = 1,
    color: str = "blue",
    label: Optional[str] = None,
    ax: Optional[plt.Axes] = None,
    **kwargs
) -> plt.Axes:
    """
    绘制带误差棒的图表
    
    Args:
        x_data: X轴数据
        y_data: Y轴数据
        y_errors: Y轴误差（如果为None则自动计算）
        x_errors: X轴误差
        error_type: 误差类型
        confidence_level: 置信水平
        marker: 标记样式
        markersize: 标记大小
        capsize: 误差棒帽大小
        capthick: 误差棒帽线宽
        elinewidth: 误差棒线宽
        color: 颜色
        label: 图例标签
        ax: 坐标轴对象（如果为None则创建新图）
        **kwargs: 传递给errorbar的其他参数
    
    Returns:
        plt.Axes: 坐标轴对象
    """
    if ax is None:
        fig, ax = plt.subplots(figsize=(8, 6))
    
    if y_errors is None:
        if y_data.ndim > 1:
            y_errors = calculate_error_bars(y_data, error_type, confidence_level)
            y_data = np.mean(y_data, axis=0)
        else:
            warnings.warn("未提供误差数据且无法自动计算，将不显示误差棒")
            y_errors = np.zeros_like(y_data)
    
    if len(x_data) != len(y_data) or len(y_data) != len(y_errors):
        raise ValueError("x_data, y_data, y_errors长度必须一致")
    
    y_errors = np.abs(y_errors)
    if x_errors is not None:
        x_errors = np.abs(x_errors)
    
    ax.errorbar(
        x_data, y_data,
        yerr=y_errors,
        xerr=x_errors,
        fmt=marker,
        markersize=markersize,
        capsize=capsize,
        capthick=capthick,
        elinewidth=elinewidth,
        color=color,
        label=label,
        **kwargs
    )
    
    return ax
```

---

### 置信区间可视化

```python
def plot_confidence_band(
    x_data: np.ndarray,
    y_data: np.ndarray,
    y_lower: np.ndarray,
    y_upper: np.ndarray,
    confidence_level: float = 0.95,
    band_color: str = "blue",
    band_alpha: float = 0.3,
    line_color: str = "blue",
    line_width: int = 2,
    label: Optional[str] = None,
    ax: Optional[plt.Axes] = None
) -> plt.Axes:
    """
    绘制置信区间阴影带
    
    Args:
        x_data: X轴数据
        y_data: Y轴数据（中心线）
        y_lower: 置信区间下限
        y_upper: 置信区间上限
        confidence_level: 置信水平
        band_color: 阴影带颜色
        band_alpha: 阴影带透明度
        line_color: 中心线颜色
        line_width: 中心线宽度
        label: 图例标签
        ax: 坐标轴对象
    
    Returns:
        plt.Axes: 坐标轴对象
    """
    if ax is None:
        fig, ax = plt.subplots(figsize=(8, 6))
    
    ax.fill_between(
        x_data, y_lower, y_upper,
        color=band_color,
        alpha=band_alpha,
        label=f"{int(confidence_level*100)}% CI" if label is None else label
    )
    
    ax.plot(x_data, y_data, color=line_color, linewidth=line_width)
    
    return ax


def plot_prediction_band(
    x_data: np.ndarray,
    y_data: np.ndarray,
    y_pred: np.ndarray,
    y_pred_lower: np.ndarray,
    y_pred_upper: np.ndarray,
    show_data: bool = True,
    data_color: str = "black",
    pred_color: str = "red",
    band_alpha: float = 0.2,
    ax: Optional[plt.Axes] = None
) -> plt.Axes:
    """
    绘制预测带
    """
    if ax is None:
        fig, ax = plt.subplots(figsize=(8, 6))
    
    ax.fill_between(
        x_data, y_pred_lower, y_pred_upper,
        color=pred_color,
        alpha=band_alpha,
        label="Prediction Band"
    )
    
    ax.plot(x_data, y_pred, color=pred_color, linewidth=2, label="Fit")
    
    if show_data:
        ax.scatter(x_data, y_data, color=data_color, s=20, alpha=0.6, label="Data")
    
    return ax
```

---

### 多曲线对比算法

```python
def plot_multiple_curves(
    x_data_list: List[np.ndarray],
    y_data_list: List[np.ndarray],
    labels: Optional[List[str]] = None,
    colors: Optional[List[str]] = None,
    line_styles: Optional[List[str]] = None,
    markers: Optional[List[str]] = None,
    normalize: bool = False,
    offset: float = 0.0,
    show_legend: bool = True,
    legend_position: str = "best",
    ax: Optional[plt.Axes] = None,
    **kwargs
) -> plt.Axes:
    """
    绘制多曲线对比图
    
    Args:
        x_data_list: X轴数据列表
        y_data_list: Y轴数据列表
        labels: 标签列表
        colors: 颜色列表
        line_styles: 线型列表
        markers: 标记样式列表
        normalize: 是否归一化到[0, 1]
        offset: 曲线间垂直偏移（用于堆叠显示）
        show_legend: 是否显示图例
        legend_position: 图例位置
        ax: 坐标轴对象
        **kwargs: 传递给plot的其他参数
    
    Returns:
        plt.Axes: 坐标轴对象
    """
    if ax is None:
        fig, ax = plt.subplots(figsize=(8, 6))
    
    n_curves = len(x_data_list)
    
    if labels is None:
        labels = [f"Curve {i+1}" for i in range(n_curves)]
    
    if colors is None:
        colors = plt.cm.tab10(np.linspace(0, 1, n_curves))
    
    if line_styles is None:
        line_styles = ["-"] * n_curves
    
    if markers is None:
        markers = [None] * n_curves
    
    for i, (x, y) in enumerate(zip(x_data_list, y_data_list)):
        if normalize:
            y_min, y_max = np.min(y), np.max(y)
            if y_max > y_min:
                y = (y - y_min) / (y_max - y_min)
            else:
                y = np.zeros_like(y)
        
        y_plot = y + i * offset
        
        ax.plot(
            x, y_plot,
            color=colors[i],
            linestyle=line_styles[i],
            marker=markers[i],
            label=labels[i],
            **kwargs
        )
    
    if show_legend:
        ax.legend(loc=legend_position)
    
    return ax


def plot_comparison_with_difference(
    x_data: np.ndarray,
    y_data_list: List[np.ndarray],
    labels: List[str],
    reference_index: int = 0,
    show_difference: bool = True,
    figsize: Tuple[float, float] = (10, 8)
) -> Figure:
    """
    绘制对比图及差异图
    """
    if show_difference:
        fig, (ax1, ax2) = plt.subplots(2, 1, figsize=figsize, 
                                        gridspec_kw={'height_ratios': [3, 1]})
    else:
        fig, ax1 = plt.subplots(figsize=figsize)
        ax2 = None
    
    colors = plt.cm.tab10(np.linspace(0, 1, len(y_data_list)))
    
    for i, y in enumerate(y_data_list):
        ax1.plot(x_data, y, color=colors[i], label=labels[i], linewidth=2)
    
    ax1.set_ylabel("Value")
    ax1.legend()
    ax1.grid(True, alpha=0.3)
    
    if show_difference and ax2 is not None:
        reference = y_data_list[reference_index]
        
        for i, y in enumerate(y_data_list):
            if i != reference_index:
                difference = y - reference
                ax2.plot(x_data, difference, color=colors[i], 
                        label=f"{labels[i]} - {labels[reference_index]}")
        
        ax2.axhline(y=0, color='black', linestyle='--', linewidth=1)
        ax2.set_xlabel("X")
        ax2.set_ylabel("Difference")
        ax2.legend()
        ax2.grid(True, alpha=0.3)
    
    plt.tight_layout()
    
    return fig
```

---

### 期刊发表标准图表

```python
def setup_publication_style(
    font_family: str = "Arial",
    font_size: int = 12,
    line_width: float = 1.5,
    tick_size: int = 10,
    tick_direction: str = "in"
):
    """
    设置期刊发表标准样式
    
    Args:
        font_family: 字体族
        font_size: 字体大小
        line_width: 线宽
        tick_size: 刻度大小
        tick_direction: 刻度方向 ("in", "out", "inout")
    
    Example:
        >>> setup_publication_style(font_family="Times New Roman", font_size=14)
        >>> plt.plot([1, 2, 3], [1, 4, 9])
        >>> plt.savefig("figure.pdf", dpi=300)
    """
    plt.rcParams.update({
        'font.family': font_family,
        'font.size': font_size,
        'axes.labelsize': font_size,
        'axes.titlesize': font_size + 2,
        'xtick.labelsize': tick_size,
        'ytick.labelsize': tick_size,
        'legend.fontsize': tick_size,
        
        'lines.linewidth': line_width,
        'axes.linewidth': line_width,
        'xtick.major.width': line_width,
        'ytick.major.width': line_width,
        'xtick.minor.width': line_width * 0.5,
        'ytick.minor.width': line_width * 0.5,
        
        'xtick.direction': tick_direction,
        'ytick.direction': tick_direction,
        'xtick.major.size': tick_size,
        'ytick.major.size': tick_size,
        'xtick.minor.size': tick_size * 0.5,
        'ytick.minor.size': tick_size * 0.5,
        
        'legend.frameon': False,
        'legend.borderpad': 0.5,
        
        'grid.alpha': 0.3,
        'grid.linestyle': '--',
        
        'figure.dpi': 100,
        'savefig.dpi': 300,
        'savefig.bbox': 'tight',
        'savefig.pad_inches': 0.05,
        
        'axes.spines.top': False,
        'axes.spines.right': False,
    })


def save_publication_figure(
    fig: Figure,
    filename: str,
    formats: List[str] = ["pdf", "png"],
    dpi: int = 300,
    bbox_inches: str = "tight",
    **kwargs
):
    """
    保存期刊发表标准图表
    
    Args:
        fig: 图表对象
        filename: 文件名（不含扩展名）
        formats: 输出格式列表
        dpi: 分辨率
        bbox_inches: 边界框设置
        **kwargs: 传递给savefig的其他参数
    
    Example:
        >>> fig, ax = plt.subplots()
        >>> ax.plot([1, 2, 3], [1, 4, 9])
        >>> save_publication_figure(fig, "my_figure", formats=["pdf", "png", "svg"])
    """
    for fmt in formats:
        filepath = f"{filename}.{fmt}"
        
        if fmt == "pdf":
            fig.savefig(
                filepath,
                format="pdf",
                dpi=dpi,
                bbox_inches=bbox_inches,
                **kwargs
            )
        
        elif fmt == "png":
            fig.savefig(
                filepath,
                format="png",
                dpi=dpi,
                bbox_inches=bbox_inches,
                **kwargs
            )
        
        elif fmt == "svg":
            fig.savefig(
                filepath,
                format="svg",
                bbox_inches=bbox_inches,
                **kwargs
            )
        
        elif fmt == "eps":
            fig.savefig(
                filepath,
                format="eps",
                dpi=dpi,
                bbox_inches=bbox_inches,
                **kwargs
            )
        
        else:
            warnings.warn(f"不支持的格式: {fmt}")


def create_hysteresis_plot(
    H: np.ndarray,
    M: np.ndarray,
    parameters: Optional[Dict] = None,
    show_parameters: bool = True,
    figsize: Tuple[float, float] = (8, 6),
    style: str = "publication"
) -> Figure:
    """
    创建期刊发表标准磁滞回线图
    
    Args:
        H: 磁场数据 (Oe)
        M: 磁矩数据 (emu)
        parameters: 参数字典（Hc, Mr, Ms等）
        show_parameters: 是否显示参数标注
        figsize: 图表尺寸
        style: 样式 ("publication", "presentation")
    
    Returns:
        Figure: 图表对象
    """
    if style == "publication":
        setup_publication_style()
    elif style == "presentation":
        setup_publication_style(font_size=14, line_width=2.0)
    
    fig, ax = plt.subplots(figsize=figsize)
    
    ax.plot(H, M, 'b-', linewidth=1.5)
    
    if show_parameters and parameters is not None:
        if "Hc" in parameters:
            ax.axvline(x=parameters["Hc"], color='r', linestyle='--', 
                      linewidth=1, alpha=0.7)
            ax.axvline(x=-parameters["Hc"], color='r', linestyle='--', 
                      linewidth=1, alpha=0.7)
            ax.text(parameters["Hc"], ax.get_ylim()[1] * 0.9, 
                   f"Hc = {parameters['Hc']:.1f} Oe", 
                   fontsize=10, ha='center')
        
        if "Mr" in parameters:
            ax.axhline(y=parameters["Mr"], color='g', linestyle='--', 
                      linewidth=1, alpha=0.7)
            ax.axhline(y=-parameters["Mr"], color='g', linestyle='--', 
                      linewidth=1, alpha=0.7)
            ax.text(ax.get_xlim()[1] * 0.8, parameters["Mr"], 
                   f"Mr = {parameters['Mr']:.3f} emu", 
                   fontsize=10, va='bottom')
        
        if "Ms" in parameters:
            ax.axhline(y=parameters["Ms"], color='orange', linestyle=':', 
                      linewidth=1, alpha=0.7)
            ax.axhline(y=-parameters["Ms"], color='orange', linestyle=':', 
                      linewidth=1, alpha=0.7)
    
    ax.set_xlabel("Magnetic Field H (Oe)")
    ax.set_ylabel("Magnetic Moment M (emu)")
    
    ax.grid(True, alpha=0.3, linestyle='--')
    
    ax.axhline(y=0, color='k', linewidth=0.5)
    ax.axvline(x=0, color='k', linewidth=0.5)
    
    plt.tight_layout()
    
    return fig
```

---

## 完整代码示例

### 示例：物理模型拟合与置信区间

```python
"""
文件名: example_model_fitting.py
路径: backend/examples/example_model_fitting.py
功能: 物理模型拟合与置信区间计算示例
作者: Agent
创建日期: 2026-03-28
"""

import numpy as np
import matplotlib.pyplot as plt
from backend.core.analysis.physics_models import (
    langevin_function,
    fit_langevin_function
)
from backend.core.analysis.confidence_interval import (
    calculate_confidence_intervals,
    calculate_prediction_band
)
from backend.core.visualization.scientific_visualization import (
    plot_confidence_band,
    setup_publication_style
)


def langevin_fitting_example():
    """Langevin函数拟合示例"""
    
    print("=" * 60)
    print("Langevin函数拟合示例")
    print("=" * 60)
    
    print("\n1. 生成模拟超顺磁数据...")
    H = np.linspace(0, 10000, 200)
    Ms_true = 1.5
    alpha_true = 0.0008
    
    M_true = langevin_function(H, Ms_true, alpha_true)
    noise = np.random.normal(0, 0.02, len(H))
    M = M_true + noise
    
    print(f"   真实参数: Ms = {Ms_true:.4f}, alpha = {alpha_true:.6f}")
    
    print("\n2. 执行Langevin函数拟合...")
    result = fit_langevin_function(H, M)
    
    print("\n3. 拟合结果:")
    print("-" * 40)
    print(f"饱和磁矩 Ms = {result['Ms']:.4f} ± {result['Ms_error']:.4f} emu")
    print(f"拟合参数 alpha = {result['alpha']:.6f} ± {result['alpha_error']:.6f}")
    print(f"拟合优度 R² = {result['r_squared']:.4f}")
    
    print("\n4. 计算参数置信区间...")
    params = np.array([result['Ms'], result['alpha']])
    cov = result['covariance']
    
    ci_95 = calculate_confidence_intervals(params, cov, 0.95, len(H))
    
    print(f"Ms 95% CI: [{ci_95['lower'][0]:.4f}, {ci_95['upper'][0]:.4f}]")
    print(f"alpha 95% CI: [{ci_95['lower'][1]:.6f}, {ci_95['upper'][1]:.6f}]")
    
    print("\n5. 生成可视化图表...")
    setup_publication_style()
    
    fig, ax = plt.subplots(figsize=(10, 6))
    
    ax.scatter(H, M, s=20, alpha=0.6, label="Data", color="black")
    ax.plot(H, result['M_fit'], 'r-', linewidth=2, label="Langevin Fit")
    
    ax.set_xlabel("Magnetic Field H (Oe)")
    ax.set_ylabel("Magnetic Moment M (emu)")
    ax.legend()
    ax.grid(True, alpha=0.3)
    
    plt.tight_layout()
    plt.savefig("output/langevin_fit.png", dpi=300)
    print("   图表已保存至 output/langevin_fit.png")
    
    plt.show()
    
    return result


if __name__ == "__main__":
    result = langevin_fitting_example()
```

---

## 相关文档

- [返回模块索引](file:///d:/cauc-sep/docs/technical-docs/15-research-capabilities/physics-analysis/README.md)
- [磁滞回线分析算法](file:///d:/cauc-sep/docs/technical-docs/15-research-capabilities/physics-analysis/hysteresis-analysis.md)
- [数据分析引擎](file:///d:/cauc-sep/docs/technical-docs/04-核心模块/数据分析引擎.md)

---

## 版本信息

| 项目 | 版本 |
|------|------|
| 文档版本 | v2.0.0 |
| 最后更新 | 2026-03-28 |
| 维护团队 | CAUC-SEP 开发团队 |
| 精度标准 | 科研级（R² > 0.99） |
| 适用期刊 | Nature, Science, PRL, APL等 |
