# 数据分析 API

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#数据分析 #信号处理 #曲线拟合 #磁滞回线 #Langevin函数 #多模型拟合 #报告生成 #历史数据查询
- 关联模块：设备控制API、实验管理API、系统监控API
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

**版本**: v1.0.0  
**最后更新**: 2026-03-28  
**作者**: CAUC-SEP Team

---

## 目录

- [概述](#概述)
- [通用规范](#通用规范)
- [信号处理 API](#信号处理-api)
- [曲线拟合 API](#曲线拟合-api)
- [磁滞回线分析 API](#磁滞回线分析-api)
- [多模型拟合 API](#多模型拟合-api)
- [报告生成 API](#报告生成-api)
- [历史数据查询 API](#历史数据查询-api)
- [数据对比 API](#数据对比-api)
- [错误码参考](#错误码参考)
- [调用示例](#调用示例)

---

## 概述

数据分析 API 提供实验数据的后处理和分析功能，支持信号处理、曲线拟合、磁滞回线分析、多模型拟合对比、报告生成等功能。所有分析算法经过科研级精度验证，适用于自旋电子器件实验数据的定量分析。

### 技术规格

| 项目 | 规格 |
|------|------|
| 基础路径 | `/api/v1/analysis` |
| 请求格式 | `application/json` |
| 响应格式 | `application/json` |
| 最大数据点 | **100,000 点/数组** |
| 字符编码 | UTF-8 |

### 支持的分析功能

| 功能 | 描述 |
|------|------|
| **信号平滑** | Savitzky-Golay 滤波、巴特沃斯低通滤波 |
| **曲线拟合** | Langevin 函数拟合、线性拟合 |
| **磁滞回线分析** | 矫顽力 Hc、剩磁 Mr、饱和磁矩 Ms 计算 |
| **多模型拟合对比** | 双曲正切、反正切、Braunbeck、Langevin 模型 |
| **分析报告生成** | 整合分析结果，支持 JSON/CSV/PDF 导出 |
| **历史数据查询** | 多条件筛选、统计分析 |
| **数据对比** | 差异指标计算、相关性分析 |

---

## 通用规范

### 数据限制

为防止内存耗尽攻击，所有数据数组输入均有以下限制：

| 参数 | 最大值 | 说明 |
|------|--------|------|
| 数据点数量 | **100,000** | 单个数组最大数据点 |
| 最小数据点 | 因分析类型而异 | 见各 API 说明 |

### 最小数据点要求

| 分析类型 | 最小数据点 | 说明 |
|----------|------------|------|
| 信号平滑 | 3 | 滤波算法基本要求 |
| 曲线拟合 | 2 | 至少需要 2 点确定拟合参数 |
| 磁滞回线分析 | 10 | 需要足够数据点识别回线特征 |
| 多模型拟合 | 5 | 多参数拟合需要足够自由度 |
| 报告生成 | 5 | 综合分析基本要求 |

### 统一响应格式

```json
{
  "success": true,
  "message": "分析完成",
  "data": {
    // 分析结果
  }
}
```

---

## 信号处理 API

### POST /smooth

对信号数据进行平滑处理，支持 **Savitzky-Golay 滤波**和**巴特沃斯低通滤波**。

#### 触发条件
- 实验数据噪声过滤
- 信号预处理
- 曲线平滑显示

#### 执行步骤
1. 验证数据点数量和参数合法性
2. 根据平滑方法选择滤波算法
3. 执行滤波处理
4. 返回平滑后数据

#### 输出标准
- 平滑后数据长度与输入一致
- 滤波参数符合要求

#### 异常处理
- 数据点不足时返回错误详情
- 数据点超限时返回错误详情

#### 请求

```http
POST /api/v1/analysis/smooth
Content-Type: application/json

{
  "y_data": [1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0],
  "method": "savgol",
  "window_length": 5,
  "polyorder": 2,
  "butter_lowcut": 0.1,
  "butter_order": 4
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 范围 | 描述 |
|------|------|------|------|------|
| **`y_data`** | float[] | 是 | 3-100,000 点 | 待平滑的数据数组 |
| **`method`** | string | 是 | 见下表 | 平滑方法 |
| **`window_length`** | int | 条件 | 奇数，≥3 | **Savitzky-Golay** 窗口长度 |
| **`polyorder`** | int | 条件 | < window_length | **Savitzky-Golay** 多项式阶数 |
| **`butter_lowcut`** | float | 条件 | 0-1（归一化频率） | **巴特沃斯滤波器**截止频率 |
| **`butter_order`** | int | 条件 | 1-10 | **巴特沃斯滤波器**阶数 |

#### 平滑方法

| 方法 | 描述 | 适用场景 |
|------|------|----------|
| **`savgol`** | Savitzky-Golay 滤波 | 保持信号形状，适合光谱数据 |
| **`butterworth`** | 巴特沃斯低通滤波 | 去除高频噪声，适合时序数据 |

#### 响应

```json
{
  "success": true,
  "message": "Signal smoothed using savgol",
  "smoothed_data": [1.1, 1.9, 3.0, 4.0, 5.0, 6.0, 7.0, 8.1, 9.0, 9.9]
}
```

#### 错误示例

**数据点不足**:
```json
{
  "detail": "数据点数量不足，至少需要 3 个数据点，当前 2 个"
}
```

**数据点超限**:
```json
{
  "detail": "数据点数量超过最大限制 100000，当前 150000 个"
}
```

---

## 曲线拟合 API

### POST /fit

对数据进行曲线拟合，支持 **Langevin 函数**和**线性拟合**。

#### 触发条件
- 磁滞回线数据拟合
- 物理参数提取
- 数据建模分析

#### 执行步骤
1. 验证数据长度一致性
2. 选择拟合模型
3. 执行非线性/线性拟合
4. 计算拟合优度指标
5. 返回拟合参数和拟合曲线

#### 输出标准
- 拟合参数合理
- 卡方值和约化卡方值准确
- 拟合曲线数据完整

#### 异常处理
- 数据长度不一致时返回错误
- 拟合失败时返回错误详情

#### 请求

```http
POST /api/v1/analysis/fit
Content-Type: application/json

{
  "x_data": [0.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0],
  "y_data": [0.0, 0.33, 0.55, 0.70, 0.80, 0.86, 0.90, 0.93, 0.95, 0.96, 0.97],
  "model_type": "langevin"
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 范围 | 描述 |
|------|------|------|------|------|
| **`x_data`** | float[] | 是 | 2-100,000 点 | X 轴数据数组 |
| **`y_data`** | float[] | 是 | 2-100,000 点 | Y 轴数据数组 |
| **`model_type`** | string | 是 | 见下表 | 拟合模型类型 |

#### 支持的拟合模型

| 模型 | 公式 | 参数说明 |
|------|------|----------|
| **`langevin`** | M(H) = Ms * L(α*H) | **Ms**: 饱和磁矩, **α**: 拟合参数 |
| **`linear`** | y = slope * x + intercept | **slope**: 斜率, **intercept**: 截距 |

**Langevin 函数定义**:
```
L(x) = coth(x) - 1/x
```

#### 响应

```json
{
  "success": true,
  "message": "Curve fitted using langevin",
  "fit_params": {
    "Ms": 1.0,
    "alpha": 5.0,
    "chi2": 0.0012,
    "redchi": 0.00015
  },
  "chi2": 0.0012,
  "redchi": 0.00015,
  "fitted_y": [0.0, 0.32, 0.54, 0.69, 0.80, 0.87, 0.91, 0.94, 0.96, 0.97, 0.98]
}
```

#### 响应字段说明

| 字段 | 类型 | 描述 |
|------|------|------|
| **`fit_params`** | object | 拟合参数字典 |
| **`chi2`** | float | 卡方值（残差平方和） |
| **`redchi`** | float | 约化卡方值（chi2 / 自由度） |
| **`fitted_y`** | float[] | 拟合曲线 Y 值 |

---

## 磁滞回线分析 API

### POST /hysteresis

对磁滞回线数据进行完整分析，包括背景扣除和关键参数提取。

#### 触发条件
- 磁滞回线测量完成
- 磁性材料参数提取
- 实验数据分析

#### 执行步骤
1. 验证数据点数量
2. 执行背景扣除（可选）
3. 识别回线特征点
4. 计算 **Hc**、**Mr**、**Ms**
5. 返回分析结果

#### 输出标准
- **Hc**（矫顽力）准确
- **Mr**（剩磁）准确
- **Ms**（饱和磁矩）准确
- 校正后数据完整

#### 异常处理
- 数据点不足时返回错误
- 回线特征识别失败时返回警告

#### 请求

```http
POST /api/v1/analysis/hysteresis
Content-Type: application/json

{
  "x_field": [-1000, -800, -600, -400, -200, 0, 200, 400, 600, 800, 1000],
  "y_moment": [-0.95, -0.92, -0.85, -0.70, -0.40, 0.0, 0.40, 0.70, 0.85, 0.92, 0.95],
  "subtract_background": true,
  "saturation_threshold": 0.8
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 范围 | 描述 |
|------|------|------|------|------|
| **`x_field`** | float[] | 是 | 10-100,000 点 | 磁场强度数据（A/m） |
| **`y_moment`** | float[] | 是 | 10-100,000 点 | 磁矩数据（任意单位） |
| **`subtract_background`** | bool | 否 | - | 是否扣除背景，默认 true |
| **`saturation_threshold`** | float | 否 | 0-1 | 饱和阈值，默认 0.8 |

#### 响应

```json
{
  "success": true,
  "message": "Hysteresis loop analysis completed",
  "Hc": 125.3,
  "Mr": 0.45,
  "Ms": 0.95,
  "background_params": {
    "coefficients": [0.001, 0.002],
    "r_squared": 0.98,
    "method": "linear"
  },
  "x_corrected": [-1000, -800, -600, -400, -200, 0, 200, 400, 600, 800, 1000],
  "y_corrected": [-0.95, -0.92, -0.85, -0.70, -0.40, 0.0, 0.40, 0.70, 0.85, 0.92, 0.95]
}
```

#### 响应字段说明

| 字段 | 类型 | 描述 |
|------|------|------|
| **`Hc`** | float | 矫顽力（A/m），磁矩为零时的磁场强度 |
| **`Mr`** | float | 剩磁（任意单位），磁场为零时的磁矩 |
| **`Ms`** | float | 饱和磁矩（任意单位），最大磁矩值 |
| **`background_params`** | object | 背景扣除参数 |
| **`x_corrected`** | float[] | 校正后的磁场数据 |
| **`y_corrected`** | float[] | 校正后的磁矩数据 |

#### 磁滞回线参数物理意义

| 参数 | 物理意义 | 单位 |
|------|----------|------|
| **Hc** | 矫顽力，反映材料磁硬度 | A/m |
| **Mr** | 剩磁，反映材料磁记忆性 | emu 或 μB |
| **Ms** | 饱和磁矩，反映材料最大磁化强度 | emu 或 μB |
| 矩形比 | Mr/Ms，反映磁滞回线形状 | 无量纲 |

---

## 多模型拟合 API

### POST /multi-fit

使用多个磁滞模型同时拟合数据，比较拟合结果并推荐最佳模型。

#### 触发条件
- 磁滞回线模型选择
- 多模型对比分析
- 最佳拟合模型确定

#### 执行步骤
1. 验证数据点数量
2. 对每个模型执行拟合
3. 计算拟合优度指标（R²、RMSE、AIC、BIC）
4. 模型对比和排序
5. 返回最佳模型推荐

#### 输出标准
- 所有模型拟合结果完整
- AIC 权重计算准确
- 最佳模型推荐合理

#### 异常处理
- 所有模型拟合失败时返回错误
- 部分模型失败时返回成功模型结果

#### 请求

```http
POST /api/v1/analysis/multi-fit
Content-Type: application/json

{
  "h_data": [-1000, -800, -600, -400, -200, 0, 200, 400, 600, 800, 1000],
  "b_data": [-1.45, -1.42, -1.38, -1.30, -1.10, 0.0, 1.10, 1.30, 1.38, 1.42, 1.45],
  "models": ["hyperbolic", "arctangent", "braunbeck", "langevin"]
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 范围 | 描述 |
|------|------|------|------|------|
| **`h_data`** | float[] | 是 | 5-100,000 点 | 磁场强度数据（A/m） |
| **`b_data`** | float[] | 是 | 5-100,000 点 | 磁感应强度数据（T） |
| **`models`** | string[] | 是 | 见下表 | 拟合模型列表 |

#### 支持的模型

| 模型 | 公式 | 参数 |
|------|------|------|
| **`hyperbolic`** | B(H) = Bs * tanh((H - Hc) / S) | **Bs**, **Hc**, **S** |
| **`arctangent`** | B(H) = (2*Bs/π) * arctan((H - Hc) / S) | **Bs**, **Hc**, **S** |
| **`braunbeck`** | B(H) = Bs * tanh((H-Hc)/S) + Bs * tanh((H+Hc)/S) | **Bs**, **Hc**, **S** |
| **`langevin`** | M(H) = Ms * L(α*H) | **Ms**, **α** |

#### 响应

```json
{
  "results": [
    {
      "model_name": "braunbeck",
      "params": {
        "Bs": 1.52,
        "Hc": 125.3,
        "S": 45.2
      },
      "r_squared": 0.9985,
      "rmse": 0.0123,
      "aic": -1250.5,
      "bic": -1245.3
    },
    {
      "model_name": "hyperbolic",
      "params": {
        "Bs": 1.50,
        "Hc": 120.0,
        "S": 50.0
      },
      "r_squared": 0.9920,
      "rmse": 0.0256,
      "aic": -1235.3,
      "bic": -1230.1
    }
  ],
  "best_model": "braunbeck",
  "comparison_metrics": {
    "rankings": [
      {"model": "braunbeck", "rank": 1, "score": 0.85},
      {"model": "hyperbolic", "rank": 2, "score": 0.15}
    ],
    "delta_aic": {
      "braunbeck": 0.0,
      "hyperbolic": 15.2
    },
    "aic_weights": {
      "braunbeck": 0.85,
      "hyperbolic": 0.15
    }
  },
  "recommendations": [
    "最佳模型 braunbeck 拟合效果优秀 (R²=0.9985)"
  ]
}
```

#### 拟合结果字段说明

| 字段 | 类型 | 描述 |
|------|------|------|
| **`model_name`** | string | 模型名称 |
| **`params`** | object | 拟合参数 |
| **`r_squared`** | float | 决定系数 R²（越接近 1 越好） |
| **`rmse`** | float | 均方根误差（越小越好） |
| **`aic`** | float | 赤池信息准则（越小越好） |
| **`bic`** | float | 贝叶斯信息准则（越小越好） |

#### 模型选择准则

| 指标 | 判断标准 |
|------|----------|
| **R²** | > 0.95 优秀，> 0.90 良好，> 0.80 一般 |
| **ΔAIC** | < 2 模型无显著差异，< 10 有一定差异，> 10 显著差异 |
| **AIC 权重** | 越大表示该模型越优 |

---

## 报告生成 API

### POST /report/generate

生成完整的分析报告，整合磁滞回线分析和多模型拟合结果。

#### 触发条件
- 实验数据分析完成
- 分析报告生成
- 数据存档需求

#### 执行步骤
1. 执行磁滞回线分析
2. 执行多模型拟合
3. 计算质量指标
4. 生成建议
5. 返回完整报告

#### 输出标准
- 报告结构完整
- 参数提取准确
- 建议合理

#### 异常处理
- 分析失败时返回错误详情

#### 请求

```http
POST /api/v1/analysis/report/generate
Content-Type: application/json

{
  "h_data": [-1000, -800, -600, -400, -200, 0, 200, 400, 600, 800, 1000],
  "b_data": [-1.45, -1.42, -1.38, -1.30, -1.10, 0.0, 1.10, 1.30, 1.38, 1.42, 1.45],
  "experiment_id": "exp_20260315_001"
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`h_data`** | float[] | 是 | 磁场强度数据（A/m） |
| **`b_data`** | float[] | 是 | 磁感应强度数据（T） |
| **`experiment_id`** | string | 否 | 实验标识符 |

#### 响应

```json
{
  "experiment_id": "exp_20260315_001",
  "timestamp": "2026-03-15T10:30:00.000Z",
  "hysteresis_params": {
    "Hc": 125.3,
    "Mr": 0.85,
    "Ms": 1.52,
    "squareness": 0.56,
    "Hc_positive": 124.8,
    "Hc_negative": 125.8
  },
  "fit_results": [
    {
      "model_name": "braunbeck",
      "params": {"Bs": 1.52, "Hc": 125.3, "S": 45.2},
      "r_squared": 0.9985,
      "rmse": 0.0123,
      "aic": -1250.5,
      "bic": -1245.3
    }
  ],
  "best_model": "braunbeck",
  "quality_metrics": {
    "n_data_points": 500,
    "h_range": 2000.0,
    "b_range": 2.9,
    "data_density": 0.25,
    "signal_to_noise": 45.2
  },
  "recommendations": [
    "数据分析完成，结果质量良好",
    "矫顽力 Hc = 125.30 A/m，可用于评估材料磁硬度"
  ]
}
```

---

### POST /report/export

导出分析报告为指定格式的文件。

#### 触发条件
- 报告导出需求
- 数据存档
- 报告分享

#### 执行步骤
1. 生成分析报告
2. 转换为目标格式
3. 返回下载链接

#### 输出标准
- 文件格式正确
- 内容完整

#### 异常处理
- 导出失败时返回错误详情

#### 请求

```http
POST /api/v1/analysis/report/export?format=json
Content-Type: application/json

{
  "h_data": [-1000, -800, -600, -400, -200, 0, 200, 400, 600, 800, 1000],
  "b_data": [-1.45, -1.42, -1.38, -1.30, -1.10, 0.0, 1.10, 1.30, 1.38, 1.42, 1.45],
  "experiment_id": "exp_20260315_001",
  "include_raw_data": true
}
```

#### 查询参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`format`** | string | 否 | 导出格式：**`json`**、**`csv`**、**`pdf`**，默认 `json` |

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`include_raw_data`** | bool | 否 | 是否包含原始数据，默认 false |

#### 支持的导出格式

| 格式 | MIME 类型 | 说明 |
|------|-----------|------|
| **`json`** | application/json | JSON 格式，包含完整结构和元数据 |
| **`csv`** | text/csv | CSV 格式，包含数据表格和关键参数 |
| **`pdf`** | application/json | PDF 格式（预留接口，当前返回 JSON） |

#### 响应

返回文件下载响应，`Content-Disposition` 头包含文件名：

```
Content-Disposition: attachment; filename="analysis_report_exp_20260315_001.json"
```

---

## 历史数据查询 API

### GET /history

查询历史实验数据，支持多条件筛选和统计分析。

#### 触发条件
- 历史数据回顾
- 数据对比分析
- 实验复现

#### 执行步骤
1. 解析查询条件
2. 从数据库检索数据
3. 计算统计信息
4. 返回结果

#### 输出标准
- 数据按时间排序
- 统计信息准确

#### 异常处理
- 查询条件非法时返回错误

#### 请求

```http
GET /api/v1/analysis/history?experiment_ids=1,2,3&devices=electromagnet&start_time=2026-03-01T00:00:00Z&limit=1000
```

#### 查询参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`experiment_ids`** | string | 否 | 实验 ID 列表，逗号分隔 |
| **`devices`** | string | 否 | 设备列表，逗号分隔 |
| **`start_time`** | string | 否 | 开始时间（ISO 格式） |
| **`end_time`** | string | 否 | 结束时间（ISO 格式） |
| **`data_types`** | string | 否 | 数据类型列表：**`field`**、**`current`**、**`temperature`**、**`position`** |
| **`limit`** | int | 否 | 返回数据点数量限制，默认 1000，最大 10000 |
| **`offset`** | int | 否 | 数据偏移量，默认 0 |

#### 响应

```json
{
  "success": true,
  "message": "查询成功，共 500 条数据",
  "total": 500,
  "data": [
    {
      "timestamp": "2026-03-15T10:30:00.000Z",
      "experiment_id": 1,
      "device": "electromagnet",
      "position_mm": 10.0,
      "field_value": 0.5,
      "current_value": 2.5,
      "temperature": 298.15,
      "value": 0.5,
      "unit": "T"
    }
  ],
  "statistics": {
    "total": 500,
    "avg": 0.45,
    "max": 1.0,
    "min": 0.0,
    "std": 0.15
  }
}
```

#### 响应字段说明

| 字段 | 类型 | 描述 |
|------|------|------|
| **`total`** | int | 符合条件的总数据点数 |
| **`data`** | array | 数据点列表 |
| **`statistics`** | object | 统计信息（均值、最大值、最小值、标准差） |

---

## 数据对比 API

### POST /compare

对比多个数据集，计算差异指标和相关性。

#### 触发条件
- 实验数据对比
- 结果验证
- 差异分析

#### 执行步骤
1. 验证数据集数量
2. 检索各数据集数据
3. 计算差异指标
4. 计算相关性
5. 返回对比结果

#### 输出标准
- 差异指标准确
- 相关系数正确

#### 异常处理
- 数据集不足时返回错误
- 数据不存在时返回错误

#### 请求

```http
POST /api/v1/analysis/compare
Content-Type: application/json

{
  "datasets": [
    {
      "experiment_id": 1,
      "name": "实验1",
      "data_type": "field"
    },
    {
      "experiment_id": 2,
      "name": "实验2",
      "data_type": "field"
    }
  ],
  "normalize": true
}
```

#### 请求参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`datasets`** | array | 是 | 数据集列表，至少 2 个 |
| **`normalize`** | bool | 否 | 是否归一化数据，默认 false |

#### 数据集参数

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| **`experiment_id`** | int | 是 | 实验 ID |
| **`name`** | string | 否 | 数据集名称 |
| **`data_type`** | string | 是 | 数据类型：**`field`**、**`current`**、**`temperature`**、**`position`** |

#### 响应

```json
{
  "success": true,
  "message": "对比完成，共 2 个数据集",
  "datasets": [
    {
      "experiment_id": 1,
      "name": "实验1",
      "data": [
        {"timestamp": "2026-03-15T10:30:00.000Z", "value": 0.5}
      ],
      "statistics": {
        "total": 100,
        "avg": 0.45,
        "max": 1.0,
        "min": 0.0,
        "std": 0.15
      }
    }
  ],
  "difference_metrics": {
    "mean_difference": 0.05,
    "max_difference": 0.15,
    "min_difference": -0.10,
    "std_difference": 0.08,
    "correlation": 0.95
  }
}
```

#### 差异指标说明

| 指标 | 描述 |
|------|------|
| **`mean_difference`** | 平均差异 |
| **`max_difference`** | 最大正差异 |
| **`min_difference`** | 最大负差异 |
| **`std_difference`** | 差异标准差 |
| **`correlation`** | 相关系数（-1 到 1） |

---

## 错误码参考

### 数据验证错误

| 错误信息 | 原因 | 解决方案 |
|----------|------|----------|
| 数据点数量超过最大限制 | 数据点 > 100,000 | 减少数据点或分批处理 |
| 数据点数量不足 | 数据点 < 最小要求 | 增加数据采集点 |
| x_data和y_data长度不一致 | 两个数组长度不同 | 确保数据长度一致 |
| 不支持的模型类型 | 模型名称错误 | 使用支持的模型名称 |

### 拟合错误

| 错误信息 | 原因 | 解决方案 |
|----------|------|----------|
| 所有模型拟合均失败 | 数据质量差或模型不适用 | 检查数据质量，尝试其他模型 |
| 拟合参数超出边界 | 初始参数估计不当 | 检查数据范围，调整初始参数 |

---

## 调用示例

### Python 示例

```python
import httpx
import asyncio
import numpy as np

BASE_URL = "http://localhost:8000/api/v1/analysis"

async def hysteresis_analysis_example():
    """磁滞回线分析完整示例"""
    async with httpx.AsyncClient(timeout=60.0) as client:
        # 生成模拟磁滞回线数据
        h_data = np.linspace(-1000, 1000, 100)
        b_data = 1.5 * np.tanh((h_data - 100) / 50) + np.random.normal(0, 0.02, 100)
        
        # 1. 磁滞回线分析
        response = await client.post(
            f"{BASE_URL}/hysteresis",
            json={
                "x_field": h_data.tolist(),
                "y_moment": b_data.tolist(),
                "subtract_background": True,
                "saturation_threshold": 0.8
            }
        )
        result = response.json()
        print(f"矫顽力 Hc: {result['Hc']:.2f} A/m")
        print(f"剩磁 Mr: {result['Mr']:.4f}")
        print(f"饱和磁矩 Ms: {result['Ms']:.4f}")
        
        # 2. 多模型拟合
        response = await client.post(
            f"{BASE_URL}/multi-fit",
            json={
                "h_data": h_data.tolist(),
                "b_data": b_data.tolist(),
                "models": ["hyperbolic", "braunbeck"]
            }
        )
        fit_result = response.json()
        print(f"最佳模型: {fit_result['best_model']}")
        print(f"R²: {fit_result['results'][0]['r_squared']:.4f}")

async def signal_processing_example():
    """信号处理示例"""
    async with httpx.AsyncClient(timeout=30.0) as client:
        # 生成含噪声信号
        x = np.linspace(0, 10, 100)
        y = np.sin(x) + np.random.normal(0, 0.1, 100)
        
        # Savitzky-Golay 滤波
        response = await client.post(
            f"{BASE_URL}/smooth",
            json={
                "y_data": y.tolist(),
                "method": "savgol",
                "window_length": 11,
                "polyorder": 3
            }
        )
        smoothed = response.json()
        print(f"平滑完成，数据点数: {len(smoothed['smoothed_data'])}")

async def report_export_example():
    """报告导出示例"""
    async with httpx.AsyncClient(timeout=60.0) as client:
        h_data = np.linspace(-1000, 1000, 100)
        b_data = 1.5 * np.tanh((h_data - 100) / 50)
        
        # 导出 JSON 格式报告
        response = await client.post(
            f"{BASE_URL}/report/export?format=json",
            json={
                "h_data": h_data.tolist(),
                "b_data": b_data.tolist(),
                "experiment_id": "exp_test_001",
                "include_raw_data": True
            }
        )
        
        # 保存文件
        with open("analysis_report.json", "w", encoding="utf-8") as f:
            f.write(response.text)
        print("报告已保存到 analysis_report.json")

if __name__ == "__main__":
    asyncio.run(hysteresis_analysis_example())
```

### cURL 示例

```bash
# 信号平滑
curl -X POST http://localhost:8000/api/v1/analysis/smooth \
  -H "Content-Type: application/json" \
  -d '{
    "y_data": [1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0],
    "method": "savgol",
    "window_length": 5,
    "polyorder": 2
  }'

# 磁滞回线分析
curl -X POST http://localhost:8000/api/v1/analysis/hysteresis \
  -H "Content-Type: application/json" \
  -d '{
    "x_field": [-1000, -500, 0, 500, 1000],
    "y_moment": [-0.95, -0.7, 0.0, 0.7, 0.95],
    "subtract_background": true
  }'

# 多模型拟合
curl -X POST http://localhost:8000/api/v1/analysis/multi-fit \
  -H "Content-Type: application/json" \
  -d '{
    "h_data": [-1000, -500, 0, 500, 1000],
    "b_data": [-1.45, -1.0, 0.0, 1.0, 1.45],
    "models": ["hyperbolic", "braunbeck"]
  }'

# 导出报告
curl -X POST "http://localhost:8000/api/v1/analysis/report/export?format=csv" \
  -H "Content-Type: application/json" \
  -d '{
    "h_data": [-1000, -500, 0, 500, 1000],
    "b_data": [-1.45, -1.0, 0.0, 1.0, 1.45],
    "experiment_id": "exp_001",
    "include_raw_data": true
  }' \
  -o analysis_report.csv

# 查询历史数据
curl -X GET "http://localhost:8000/api/v1/analysis/history?experiment_ids=1,2&limit=100"
```

---

## 科学计算说明

### Langevin 函数实现

为避免数值计算问题，**Langevin 函数**采用分段计算：

```python
def langevin_function(x):
    """
    Langevin 函数: L(x) = coth(x) - 1/x
    
    分段计算策略：
    - 小参数区域 (|x| < 0.1): 泰勒展开
    - 大参数区域 (|x| > 20): 渐近展开
    - 中等参数区域: 标准公式
    """
    if abs(x) < 0.1:
        # 泰勒展开: L(x) ≈ x/3 - x³/45 + 2x⁵/945
        return x/3 - x**3/45 + 2*x**5/945
    elif abs(x) > 20:
        # 渐近展开: L(x) ≈ 1 - 1/x
        return 1 - 1/x
    else:
        # 标准公式
        return 1/np.tanh(x) - 1/x
```

### 模型拟合参数边界

| 模型 | 参数 | 下界 | 上界 | 说明 |
|------|------|------|------|------|
| **hyperbolic** | Bs | 0.1 | ∞ | 饱和磁感应强度必须为正 |
| **hyperbolic** | Hc | 0 | ∞ | 矫顽力非负 |
| **hyperbolic** | S | 1e-6 | ∞ | 磁滞宽度必须为正 |
| **langevin** | Ms | 0.1 | ∞ | 饱和磁矩必须为正 |
| **langevin** | α | 1e-6 | ∞ | 拟合参数必须为正 |

---

## 关联上下文

→ 关联：[API概览 - 数据分析API](./00-api-overview.md#数据分析-api)
→ 关联：[设备控制API - 电磁铁扫描](./01-device-control-api.md#post-scan)
→ 关联：[实验管理API - 数据查询](./03-experiment-management-api.md#实验数据查询-api)
→ 关联：[系统监控API - 性能监控](./04-system-monitoring-api.md#性能监控-api)

---

## 📋 版本历史

| 版本 | 日期 | 变更内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本发布，完成数据分析API文档 | CAUC-SEP Team |

---

**文档版本**: v1.0.0  
**API 版本**: v1  
**维护团队**: CAUC-SEP Team
