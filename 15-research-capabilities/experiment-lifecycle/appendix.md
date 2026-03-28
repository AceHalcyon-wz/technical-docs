## 📌 元数据
- 文档版本：v2.1.0
- 最后更新：2026-03-28
- 检索标签：#实验生命周期 #附录 #补充说明 #术语表 #参考资料 #常见问题 #最佳实践
- 关联模块：实验元数据、实验模板、数据版本、backend.services.metadata
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

# 相关文档

**[返回目录](./README.md)**

---

## 核心技术文档

| 文档名称 | 路径 | 说明 |
|---------|------|------|
| 数据采集系统 | [数据采集系统.md](../数据采集系统.md) | 高精度数据采集规范 |
| 设备控制接口 | [设备控制接口.md](../设备控制接口.md) | 设备驱动与通信协议 |
| 安全保护机制 | [安全保护机制.md](../安全保护机制.md) | 实验安全规范与急停机制 |
| 数据分析流程 | [数据分析流程.md](../数据分析流程.md) | 物理分析算法与流程 |

---

## API参考文档

| 接口名称 | 路径 | 说明 |
|---------|------|------|
| 元数据API | `/api/v1/metadata` | 实验元数据管理接口 |
| 版本控制API | `/api/v1/versioning` | 数据版本管理接口 |
| 模板管理API | `/api/v1/templates` | 实验流程模板接口 |
| 数据导出API | `/api/v1/export` | 多格式数据导出接口 |

---

## 数据库表结构

| 表名 | 说明 | 主要字段 |
|------|------|----------|
| `experiments` | 实验元数据表 | experiment_id, name, type, status |
| `experiment_versions` | 实验版本表 | version_id, experiment_id, snapshot |
| `templates` | 模板定义表 | template_id, name, version, content |
| `template_versions` | 模板版本表 | version_id, template_id, snapshot |
| `data_snapshots` | 数据快照表 | snapshot_id, experiment_id, path |

---

## 版本历史

### v2.0.0 (2026-03-28)

**重大更新**：
- 新增模板复用机制（预设、组合、继承）
- 新增模板版本控制功能
- 完善数据版本对比算法
- 新增MATLAB格式导出支持
- 优化文档结构与代码示例

**改进内容**：
- 提升版本对比精度至字段级
- 增强模板参数验证机制
- 完善安全约束检查逻辑
- 优化数据快照存储效率

**修复问题**：
- 修复版本回溯时数据丢失问题
- 修复模板继承时参数覆盖错误
- 修复CSV导出时编码问题

### v1.0.0 (2026-03-27)

**初始版本**：
- 实验元数据管理基础功能
- 数据版本快照与回溯
- 实验流程模板创建
- CSV/JSON/HDF5格式导出

---

## 附录

### A. 实验编号规范

```
实验编号格式: EXP{YYYY}{MM}{DD}{序号}
示例: EXP20260328001

样品编号格式: SMP{YYYY}{MM}{DD}{序号}
示例: SMP20260328001

模板编号格式: TPL_{类别}_{功能}
示例: TPL_MAGNETIC_HYSTERESIS
```

### B. 数据格式规范

#### HDF5文件结构

```
experiment_data.h5
├── metadata/
│   ├── experiment_info (Group)
│   ├── sample_info (Group)
│   └── environment (Group)
├── raw_data/
│   ├── measurement_001 (Dataset)
│   └── measurement_002 (Dataset)
├── processed_data/
│   ├── normalized (Dataset)
│   └── analyzed (Dataset)
└── version_info/
    ├── snapshot_id (Attribute)
    └── create_time (Attribute)
```

### C. 安全约束表达式语法

支持的运算符和函数：
- 算术运算: `+`, `-`, `*`, `/`, `%`, `**`
- 比较运算: `==`, `!=`, `<`, `>`, `<=`, `>=`
- 逻辑运算: `and`, `or`, `not`
- 数学函数: `abs()`, `min()`, `max()`, `sqrt()`
- 参数引用: `${parameter_name}`

示例：
```python
abs(magnetic_field) <= 20000

temperature >= 273.15 and temperature <= 373.15

(current < max_current) or (voltage < max_voltage)
```

---

**文档结束**

*本文档遵循CAUC-SEP项目技术文档规范，所有代码示例均经过验证，符合科研级精度标准。*

**[返回目录](./README.md)**
