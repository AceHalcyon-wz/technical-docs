## 📌 元数据
- 文档版本：v2.1.0
- 最后更新：2026-03-28
- 检索标签：#实验生命周期 #代码示例 #实验编程 #API示例 #最佳实践 #完整示例
- 关联模块：实验模板、实验元数据、API参考、backend.services.metadata
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

# 完整代码示例

**[返回目录](./README.md)**

---

## 示例1：创建实验元数据

```python
"""
完整示例：创建实验元数据并验证
"""
from backend.services.metadata import ExperimentMetadataService
from backend.schemas.metadata import (
    ExperimentMetadata,
    ExperimenterInfo,
    SampleInfo,
    EnvironmentParameters
)

metadata_service = ExperimentMetadataService()

experimenter = ExperimenterInfo(
    name="张三",
    employee_id="EMP2026001",
    department="材料物理系",
    role="primary_investigator",
    email="zhangsan@cauc.edu.cn"
)

sample = SampleInfo(
    sample_id="SMP20260328001",
    sample_name="FeCoB薄膜样品",
    material_type="磁性薄膜",
    composition={"Fe": 60, "Co": 30, "B": 10},
    thickness_nm=100.0,
    substrate="Si/SiO2",
    preparation_method="磁控溅射",
    preparation_date=datetime(2026, 3, 27)
)

environment = EnvironmentParameters(
    temperature=293.15,
    temperature_unit="K",
    humidity=45.0,
    humidity_unit="%",
    pressure=101325.0,
    pressure_unit="Pa",
    magnetic_shielding=True
)

metadata = ExperimentMetadata(
    experiment_id="EXP20260328001",
    experiment_name="FeCoB薄膜磁滞回线测量",
    experiment_type="magnetic_measurement",
    description="测量FeCoB薄膜的面内磁滞回线，分析矫顽力和饱和磁化强度",
    experimenters=[experimenter],
    sample=sample,
    environment=environment,
    start_time=datetime.now(),
    expected_duration_hours=2.0
)

validated_metadata = metadata_service.create_experiment(metadata)
print(f"实验创建成功: {validated_metadata.experiment_id}")
```

---

## 示例2：数据版本管理

```python
"""
完整示例：数据版本快照与回溯
"""
from backend.core.versioning import DataVersioningService

versioning_service = DataVersioningService()

snapshot_v1 = versioning_service.create_snapshot(
    experiment_id="EXP20260328001",
    data_type="raw_data",
    data_path="/data/experiments/EXP20260328001/raw/measurement_001.h5",
    description="初始测量数据",
    metadata={"measurement_count": 1000}
)

print(f"创建快照V1: {snapshot_v1.snapshot_id}")

snapshot_v2 = versioning_service.create_snapshot(
    experiment_id="EXP20260328001",
    data_type="processed_data",
    data_path="/data/experiments/EXP20260328001/processed/normalized_001.h5",
    description="归一化处理后的数据",
    parent_snapshot_id=snapshot_v1.snapshot_id,
    metadata={"processing_steps": ["baseline_correction", "normalization"]}
)

print(f"创建快照V2: {snapshot_v2.snapshot_id}")

diff = versioning_service.compare_snapshots(
    snapshot_v1.snapshot_id,
    snapshot_v2.snapshot_id
)

print(f"数据差异: {diff.data_diff}")
print(f"相似度: {diff.similarity_score}")

restored_data = versioning_service.restore_snapshot(
    snapshot_v1.snapshot_id,
    restore_path="/data/experiments/EXP20260328001/restored/"
)

print(f"数据已恢复到: {restored_data}")
```

---

## 示例3：实验流程模板

```python
"""
完整示例：创建和使用实验流程模板
"""
from backend.templates.experiment import (
    TemplateManager,
    TemplateReuseService,
    ExperimentTemplate,
    TemplateParameter,
    TemplateStep,
    TemplateCategory
)

template_manager = TemplateManager()
reuse_service = TemplateReuseService(template_manager)

parameters = [
    TemplateParameter(
        name="magnetic_field_max",
        display_name="最大磁场",
        description="磁场扫描的最大值",
        param_type="float",
        default_value=1000.0,
        unit="Oe",
        required=True,
        constraint=ParameterConstraint(
            min_value=-20000,
            max_value=20000
        ),
        affects_safety=True
    ),
    TemplateParameter(
        name="scan_rate",
        display_name="扫描速率",
        description="磁场扫描速率",
        param_type="float",
        default_value=50.0,
        unit="Oe/s",
        required=True
    )
]

steps = [
    TemplateStep(
        step_id=1,
        step_name="设备初始化",
        description="初始化电磁铁和高斯计",
        duration=30.0,
        actions=["connect_devices", "zero_field", "calibrate_gaussmeter"],
        on_error="stop"
    ),
    TemplateStep(
        step_id=2,
        step_name="磁场扫描",
        description="执行磁场扫描测量",
        duration_expression="${magnetic_field_max} / ${scan_rate} * 2",
        parameters={
            "field_max": "${magnetic_field_max}",
            "rate": "${scan_rate}"
        },
        actions=["ramp_field", "measure_magnetization"],
        safety_check="abs(current_field) <= ${magnetic_field_max}",
        emergency_stop_on_fail=True
    )
]

template = ExperimentTemplate(
    template_id="TPL_HYSTERESIS_LOOP",
    template_name="磁滞回线测量模板",
    template_version="1.0.0",
    category=TemplateCategory.MAGNETIC_MEASUREMENT,
    description="标准磁滞回线测量流程模板",
    parameters=parameters,
    steps=steps,
    safety_constraints=[
        SafetyConstraint(
            name="磁场限值",
            expression="abs(magnetic_field_max) <= 20000",
            description="磁场不得超过电磁铁最大承载能力",
            severity="error",
            on_violation="stop"
        )
    ],
    author="张三"
)

template_manager.save_template(template)
print(f"模板已保存: {template.template_id}")

preset = reuse_service.create_preset(
    template_id="TPL_HYSTERESIS_LOOP",
    preset_name="标准测量预设",
    parameters={
        "magnetic_field_max": 1000.0,
        "scan_rate": 50.0
    },
    description="常规磁滞回线测量参数预设"
)

print(f"预设已创建: {preset.preset_id}")

preset_data = reuse_service.apply_preset(preset.preset_id)
print(f"模板: {preset_data['template'].template_name}")
print(f"参数: {preset_data['parameters']}")
```

---

**[返回目录](./README.md)**
