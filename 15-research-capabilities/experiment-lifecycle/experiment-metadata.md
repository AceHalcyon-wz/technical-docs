## 📌 元数据
- 文档版本：v2.1.0
- 最后更新：2026-03-28
- 检索标签：#实验生命周期 #实验元数据 #元数据管理 #实验信息 #数据追溯 #样品信息 #环境参数 #实验人员
- 关联模块：数据版本、实验模板、API参考、backend.services.metadata
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

# 实验元数据管理规范

**[返回目录](./README.md)**

---

## 实验编号规范

### 编号格式定义

实验编号采用分层编码体系，确保全局唯一性和可追溯性。

```
实验编号格式: EXP_YYYY_NNN_VV
├── EXP ─────── 固定前缀 (Experiment)
├── YYYY ────── 年份 (4位数字)
├── NNN ─────── 年度序号 (001-999)
└── VV ──────── 版本号 (2位数字，可选)

示例:
  EXP_2024_001      ─ 2024年第1号实验
  EXP_2024_001_01   ─ 2024年第1号实验的第1次重复
  EXP_2024_001_02   ─ 2024年第1号实验的第2次重复
```

### 编号生成服务

```python
"""
文件名: experiment_id_generator.py
路径: backend/services/metadata/experiment_id_generator.py
功能: 实验编号生成服务，确保全局唯一性和可追溯性
作者: Agent
创建日期: 2026-03-28
依赖: SQLite 3.40+
安全约束: 编号生成必须原子操作，避免并发冲突
"""
from datetime import datetime
from typing import Optional
import sqlite3
from contextlib import contextmanager
import threading


class ExperimentIDGenerator:
    """
    实验编号生成器。
    
    提供线程安全的实验编号生成能力，支持年度序号自动递增、
    版本号管理、编号格式验证等功能。
    
    Attributes:
        db_path: SQLite数据库路径
        _lock: 线程锁，确保并发安全
    """
    
    PREFIX = "EXP"
    YEAR_FORMAT = "%Y"
    SEQUENCE_WIDTH = 3
    VERSION_WIDTH = 2
    
    def __init__(self, db_path: str):
        self.db_path = db_path
        self._lock = threading.Lock()
        self._init_database()
    
    def _init_database(self) -> None:
        with self._get_connection() as conn:
            conn.execute("""
                CREATE TABLE IF NOT EXISTS experiment_sequences (
                    year INTEGER PRIMARY KEY,
                    last_sequence INTEGER DEFAULT 0,
                    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
                )
            """)
            
            conn.execute("""
                CREATE TABLE IF NOT EXISTS experiment_ids (
                    experiment_id TEXT PRIMARY KEY,
                    year INTEGER NOT NULL,
                    sequence INTEGER NOT NULL,
                    version INTEGER DEFAULT 0,
                    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                    status TEXT DEFAULT 'active',
                    FOREIGN KEY (year) REFERENCES experiment_sequences(year)
                )
            """)
            
            conn.execute("""
                CREATE INDEX IF NOT EXISTS idx_experiment_ids_year 
                ON experiment_ids(year, sequence)
            """)
    
    @contextmanager
    def _get_connection(self):
        conn = sqlite3.connect(self.db_path)
        conn.row_factory = sqlite3.Row
        try:
            yield conn
            conn.commit()
        except Exception:
            conn.rollback()
            raise
        finally:
            conn.close()
    
    def generate_id(
        self, 
        year: Optional[int] = None,
        version: int = 0
    ) -> str:
        if year is None:
            year = datetime.now().year
        
        with self._lock:
            with self._get_connection() as conn:
                cursor = conn.execute(
                    "SELECT last_sequence FROM experiment_sequences WHERE year = ?",
                    (year,)
                )
                row = cursor.fetchone()
                
                if row is None:
                    new_sequence = 1
                    conn.execute(
                        "INSERT INTO experiment_sequences (year, last_sequence) VALUES (?, ?)",
                        (year, new_sequence)
                    )
                else:
                    new_sequence = row['last_sequence'] + 1
                    if new_sequence > 999:
                        raise ValueError(
                            f"年度序号超出范围: {new_sequence} > 999，"
                            f"请检查实验编号分配策略"
                        )
                    conn.execute(
                        "UPDATE experiment_sequences SET last_sequence = ?, update_time = ? WHERE year = ?",
                        (new_sequence, datetime.now(), year)
                    )
                
                sequence_str = str(new_sequence).zfill(self.SEQUENCE_WIDTH)
                
                if version > 0:
                    version_str = str(version).zfill(self.VERSION_WIDTH)
                    experiment_id = f"{self.PREFIX}_{year}_{sequence_str}_{version_str}"
                else:
                    experiment_id = f"{self.PREFIX}_{year}_{sequence_str}"
                
                conn.execute(
                    "INSERT INTO experiment_ids (experiment_id, year, sequence, version) VALUES (?, ?, ?, ?)",
                    (experiment_id, year, new_sequence, version)
                )
                
                return experiment_id
    
    def generate_version_id(self, base_experiment_id: str) -> str:
        parts = base_experiment_id.split('_')
        if len(parts) < 3 or parts[0] != self.PREFIX:
            raise ValueError(f"无效的实验编号格式: {base_experiment_id}")
        
        year = int(parts[1])
        sequence = int(parts[2])
        
        with self._lock:
            with self._get_connection() as conn:
                cursor = conn.execute(
                    """
                    SELECT MAX(version) as max_version 
                    FROM experiment_ids 
                    WHERE year = ? AND sequence = ?
                    """,
                    (year, sequence)
                )
                row = cursor.fetchone()
                
                if row is None or row['max_version'] is None:
                    raise ValueError(f"基础实验编号不存在: {base_experiment_id}")
                
                new_version = row['max_version'] + 1
                if new_version > 99:
                    raise ValueError(
                        f"版本号超出范围: {new_version} > 99，"
                        f"请创建新的实验编号"
                    )
                
                sequence_str = str(sequence).zfill(self.SEQUENCE_WIDTH)
                version_str = str(new_version).zfill(self.VERSION_WIDTH)
                new_id = f"{self.PREFIX}_{year}_{sequence_str}_{version_str}"
                
                conn.execute(
                    "INSERT INTO experiment_ids (experiment_id, year, sequence, version) VALUES (?, ?, ?, ?)",
                    (new_id, year, sequence, new_version)
                )
                
                return new_id
    
    def validate_id(self, experiment_id: str) -> bool:
        parts = experiment_id.split('_')
        
        if len(parts) not in (3, 4):
            return False
        
        if parts[0] != self.PREFIX:
            return False
        
        try:
            year = int(parts[1])
            if year < 2000 or year > 2100:
                return False
        except ValueError:
            return False
        
        try:
            sequence = int(parts[2])
            if sequence < 1 or sequence > 999:
                return False
        except ValueError:
            return False
        
        if len(parts) == 4:
            try:
                version = int(parts[3])
                if version < 1 or version > 99:
                    return False
            except ValueError:
                return False
        
        return True
    
    def parse_id(self, experiment_id: str) -> dict:
        if not self.validate_id(experiment_id):
            raise ValueError(f"无效的实验编号格式: {experiment_id}")
        
        parts = experiment_id.split('_')
        
        return {
            "prefix": parts[0],
            "year": int(parts[1]),
            "sequence": int(parts[2]),
            "version": int(parts[3]) if len(parts) == 4 else 0,
            "full_id": experiment_id
        }
```

### 关联编号体系

```python
"""
关联编号生成器

定义样品编号、设备编号、校准编号等关联编号规范
"""
from enum import Enum
from typing import Optional


class IDType(str, Enum):
    """编号类型枚举"""
    EXPERIMENT = "EXP"
    SAMPLE = "SAM"
    DEVICE = "DEV"
    CALIBRATION = "CAL"
    TEMPLATE = "TPL"
    VERSION = "VER"
    DATA_FILE = "DAT"


class AssociatedIDGenerator:
    """
    关联编号生成器。
    
    提供样品、设备、校准等关联实体的编号生成能力，
    确保与实验编号的关联性和可追溯性。
    """
    
    @staticmethod
    def generate_sample_id(
        year: int,
        batch: int = 1,
        sample_num: int = 1
    ) -> str:
        return f"SAM_{year}_{batch:02d}_{sample_num:03d}"
    
    @staticmethod
    def generate_device_id(
        device_type: str,
        serial_num: str
    ) -> str:
        type_abbrev = {
            "electromagnet": "EM",
            "temperature_controller": "TC",
            "motor_driver": "MD",
            "picoammeter": "PA",
            "multimeter": "MM",
            "power_supply": "PS"
        }
        abbrev = type_abbrev.get(device_type, device_type[:2].upper())
        return f"DEV_{abbrev}_{serial_num}"
    
    @staticmethod
    def generate_calibration_id(
        device_id: str,
        calibration_date: str
    ) -> str:
        date_str = calibration_date.replace("-", "")
        return f"CAL_{device_id}_{date_str}"
    
    @staticmethod
    def generate_data_file_id(
        experiment_id: str,
        file_type: str,
        sequence: int = 1
    ) -> str:
        return f"DAT_{experiment_id}_{file_type}_{sequence:03d}"
```

---

## 实验参数定义

### 参数模型规范

```python
"""
文件名: experiment_parameters.py
路径: backend/schemas/experiment_parameters.py
功能: 实验参数Pydantic模型定义，支持类型验证、范围约束、单位管理
作者: Agent
创建日期: 2026-03-28
依赖: Pydantic 2.5+
安全约束: 参数验证失败必须抛出明确异常，禁止静默接受非法值
"""
from pydantic import BaseModel, Field, field_validator, model_validator
from typing import Optional, List, Dict, Any, Literal, Union
from datetime import datetime
from enum import Enum
import re


class ParameterCategory(str, Enum):
    """参数类别枚举"""
    MEASUREMENT = "measurement"
    DEVICE = "device"
    ENVIRONMENT = "environment"
    SAFETY = "safety"
    ANALYSIS = "analysis"


class ParameterUnit(BaseModel):
    """参数单位模型"""
    symbol: str = Field(..., description="单位符号 (如: Oe, K, emu)")
    name: str = Field(..., description="单位全称 (如: Oersted, Kelvin)")
    dimension: str = Field(..., description="物理量纲 (如: magnetic_field, temperature)")
    si_base: Optional[str] = Field(None, description="SI基本单位")
    conversion_factor: Optional[float] = Field(None, description="转换为SI的系数")


class ParameterDefinition(BaseModel):
    """参数定义模型"""
    name: str = Field(..., description="参数名称 (英文标识符)")
    display_name: str = Field(..., description="显示名称 (中文)")
    description: str = Field(..., description="参数描述")
    category: ParameterCategory = Field(..., description="参数类别")
    
    param_type: str = Field(..., description="参数类型 (float/int/str/bool/enum)")
    default_value: Optional[Any] = Field(None, description="默认值")
    min_value: Optional[Union[int, float]] = Field(None, description="最小值")
    max_value: Optional[Union[int, float]] = Field(None, description="最大值")
    allowed_values: Optional[List[Any]] = Field(None, description="允许值列表 (枚举类型)")
    pattern: Optional[str] = Field(None, description="正则表达式约束 (字符串类型)")
    
    unit: Optional[ParameterUnit] = Field(None, description="参数单位")
    precision: int = Field(default=6, description="数值精度 (小数位数)")
    
    required: bool = Field(default=True, description="是否必需")
    mutable: bool = Field(default=True, description="是否可修改")
    affects_safety: bool = Field(default=False, description="是否影响安全")
    
    @field_validator('name')
    @classmethod
    def validate_name(cls, v: str) -> str:
        if not re.match(r'^[a-z][a-z0-9_]*$', v):
            raise ValueError(
                f"参数名称必须以小写字母开头，仅包含小写字母、数字和下划线: {v}"
            )
        return v
    
    @model_validator(mode='after')
    def validate_constraints(self) -> 'ParameterDefinition':
        if self.param_type in ('float', 'int'):
            if self.min_value is None or self.max_value is None:
                raise ValueError(
                    f"数值类型参数 {self.name} 必须定义 min_value 和 max_value"
                )
            if self.min_value >= self.max_value:
                raise ValueError(
                    f"参数 {self.name} 的 min_value 必须小于 max_value"
                )
        
        if self.param_type == 'enum' and not self.allowed_values:
            raise ValueError(
                f"枚举类型参数 {self.name} 必须定义 allowed_values"
            )
        
        return self


class ParameterValue(BaseModel):
    """参数值模型"""
    definition: ParameterDefinition = Field(..., description="参数定义引用")
    value: Any = Field(..., description="参数值")
    set_time: datetime = Field(default_factory=datetime.now, description="设置时间")
    set_by: Optional[str] = Field(None, description="设置者")
    source: str = Field(default="manual", description="值来源 (manual/default/calculated)")
    confidence: Optional[float] = Field(None, description="置信度 (0-1)")
    uncertainty: Optional[float] = Field(None, description="不确定度")
    
    @model_validator(mode='after')
    def validate_value(self) -> 'ParameterValue':
        definition = self.definition
        value = self.value
        
        if definition.param_type == 'float':
            if not isinstance(value, (int, float)):
                raise ValueError(f"参数 {definition.name} 必须为数值类型")
            value = float(value)
        elif definition.param_type == 'int':
            if not isinstance(value, int):
                raise ValueError(f"参数 {definition.name} 必须为整数类型")
        elif definition.param_type == 'bool':
            if not isinstance(value, bool):
                raise ValueError(f"参数 {definition.name} 必须为布尔类型")
        
        if definition.min_value is not None and value < definition.min_value:
            raise ValueError(
                f"参数 {definition.name} 的值 {value} 小于最小值 {definition.min_value}"
            )
        if definition.max_value is not None and value > definition.max_value:
            raise ValueError(
                f"参数 {definition.name} 的值 {value} 大于最大值 {definition.max_value}"
            )
        
        if definition.allowed_values and value not in definition.allowed_values:
            raise ValueError(
                f"参数 {definition.name} 的值 {value} 不在允许值列表中: "
                f"{definition.allowed_values}"
            )
        
        if definition.pattern and isinstance(value, str):
            if not re.match(definition.pattern, value):
                raise ValueError(
                    f"参数 {definition.name} 的值 '{value}' 不匹配模式 {definition.pattern}"
                )
        
        return self
    
    def to_display_string(self) -> str:
        unit_str = f" {self.definition.unit.symbol}" if self.definition.unit else ""
        uncertainty_str = f" ± {self.uncertainty}" if self.uncertainty else ""
        
        if isinstance(self.value, float):
            value_str = f"{self.value:.{self.definition.precision}f}"
        else:
            value_str = str(self.value)
        
        return f"{self.definition.display_name}: {value_str}{unit_str}{uncertainty_str}"


class ExperimentParameterSet(BaseModel):
    """实验参数集合模型"""
    experiment_id: str = Field(..., description="关联实验ID")
    parameters: Dict[str, ParameterValue] = Field(default_factory=dict, description="参数字典")
    create_time: datetime = Field(default_factory=datetime.now, description="创建时间")
    update_time: datetime = Field(default_factory=datetime.now, description="更新时间")
    
    def get_parameter(self, name: str) -> Optional[ParameterValue]:
        return self.parameters.get(name)
    
    def set_parameter(
        self, 
        definition: ParameterDefinition, 
        value: Any,
        set_by: Optional[str] = None,
        source: str = "manual"
    ) -> None:
        param_value = ParameterValue(
            definition=definition,
            value=value,
            set_by=set_by,
            source=source
        )
        self.parameters[definition.name] = param_value
        self.update_time = datetime.now()
    
    def get_parameters_by_category(
        self, 
        category: ParameterCategory
    ) -> Dict[str, ParameterValue]:
        return {
            name: pv for name, pv in self.parameters.items()
            if pv.definition.category == category
        }
    
    def validate_all(self) -> tuple[bool, List[str]]:
        errors = []
        
        for name, pv in self.parameters.items():
            if pv.definition.required and pv.value is None:
                errors.append(f"必需参数 {name} 未设置值")
        
        safety_params = [
            pv for pv in self.parameters.values()
            if pv.definition.affects_safety
        ]
        for pv in safety_params:
            if pv.confidence is not None and pv.confidence < 0.95:
                errors.append(
                    f"安全参数 {pv.definition.name} 置信度过低: {pv.confidence:.2f}"
                )
        
        return len(errors) == 0, errors
    
    def to_dict(self) -> Dict[str, Any]:
        return {name: pv.value for name, pv in self.parameters.items()}
    
    def to_display_dict(self) -> Dict[str, str]:
        return {name: pv.to_display_string() for name, pv in self.parameters.items()}
```

### 预定义参数库

```python
"""
文件名: parameter_library.py
路径: backend/services/metadata/parameter_library.py
功能: 预定义实验参数库，提供标准参数定义
作者: Agent
创建日期: 2026-03-28
"""
from typing import Dict, List
from backend.schemas.experiment_parameters import (
    ParameterDefinition,
    ParameterCategory,
    ParameterUnit
)


class ParameterLibrary:
    """预定义参数库"""
    
    UNITS = {
        "oersted": ParameterUnit(
            symbol="Oe",
            name="Oersted",
            dimension="magnetic_field",
            si_base="A/m",
            conversion_factor=79.5774715
        ),
        "tesla": ParameterUnit(
            symbol="T",
            name="Tesla",
            dimension="magnetic_field",
            si_base="T",
            conversion_factor=1.0
        ),
        "kelvin": ParameterUnit(
            symbol="K",
            name="Kelvin",
            dimension="temperature",
            si_base="K",
            conversion_factor=1.0
        ),
        "celsius": ParameterUnit(
            symbol="°C",
            name="Celsius",
            dimension="temperature",
            si_base="K",
            conversion_factor=1.0
        ),
        "emu": ParameterUnit(
            symbol="emu",
            name="Electromagnetic Unit",
            dimension="magnetic_moment",
            si_base="A·m²",
            conversion_factor=1e-3
        ),
        "ohm": ParameterUnit(
            symbol="Ω",
            name="Ohm",
            dimension="resistance",
            si_base="Ω",
            conversion_factor=1.0
        ),
        "second": ParameterUnit(
            symbol="s",
            name="Second",
            dimension="time",
            si_base="s",
            conversion_factor=1.0
        ),
        "pulse_per_second": ParameterUnit(
            symbol="pps",
            name="Pulse Per Second",
            dimension="frequency",
            si_base="Hz",
            conversion_factor=1.0
        ),
    }
    
    MAGNETIC_MEASUREMENT_PARAMS: List[ParameterDefinition] = [
        ParameterDefinition(
            name="field_max",
            display_name="最大磁场",
            description="磁滞回线测量的最大磁场值",
            category=ParameterCategory.MEASUREMENT,
            param_type="float",
            default_value=1000.0,
            min_value=0.0,
            max_value=10000.0,
            unit=UNITS["oersted"],
            precision=1,
            required=True,
            affects_safety=True
        ),
        ParameterDefinition(
            name="field_min",
            display_name="最小磁场",
            description="磁滞回线测量的最小磁场值",
            category=ParameterCategory.MEASUREMENT,
            param_type="float",
            default_value=-1000.0,
            min_value=-10000.0,
            max_value=0.0,
            unit=UNITS["oersted"],
            precision=1,
            required=True,
            affects_safety=True
        ),
        ParameterDefinition(
            name="field_step",
            display_name="磁场步长",
            description="磁场扫描步长",
            category=ParameterCategory.MEASUREMENT,
            param_type="float",
            default_value=10.0,
            min_value=0.1,
            max_value=100.0,
            unit=UNITS["oersted"],
            precision=2,
            required=True
        ),
        ParameterDefinition(
            name="sweep_rate",
            display_name="扫描速率",
            description="磁场扫描速率",
            category=ParameterCategory.MEASUREMENT,
            param_type="float",
            default_value=50.0,
            min_value=1.0,
            max_value=200.0,
            unit=ParameterUnit(
                symbol="Oe/s",
                name="Oersted per Second",
                dimension="magnetic_field_rate"
            ),
            precision=1,
            required=True,
            affects_safety=True
        ),
        ParameterDefinition(
            name="measurement_cycles",
            display_name="测量循环次数",
            description="磁滞回线测量循环次数",
            category=ParameterCategory.MEASUREMENT,
            param_type="int",
            default_value=1,
            min_value=1,
            max_value=10,
            required=True
        ),
        ParameterDefinition(
            name="settling_time",
            display_name="稳定时间",
            description="磁场稳定等待时间",
            category=ParameterCategory.MEASUREMENT,
            param_type="float",
            default_value=0.5,
            min_value=0.1,
            max_value=10.0,
            unit=UNITS["second"],
            precision=2,
            required=False
        ),
    ]
    
    TEMPERATURE_PARAMS: List[ParameterDefinition] = [
        ParameterDefinition(
            name="temperature_target",
            display_name="目标温度",
            description="实验目标温度",
            category=ParameterCategory.ENVIRONMENT,
            param_type="float",
            default_value=300.0,
            min_value=4.0,
            max_value=400.0,
            unit=UNITS["kelvin"],
            precision=1,
            required=True,
            affects_safety=True
        ),
        ParameterDefinition(
            name="temperature_stability",
            display_name="温度稳定性",
            description="温度控制稳定性要求",
            category=ParameterCategory.ENVIRONMENT,
            param_type="float",
            default_value=0.1,
            min_value=0.01,
            max_value=1.0,
            unit=UNITS["kelvin"],
            precision=2,
            required=False
        ),
        ParameterDefinition(
            name="temperature_ramp_rate",
            display_name="升温速率",
            description="温度变化速率",
            category=ParameterCategory.ENVIRONMENT,
            param_type="float",
            default_value=5.0,
            min_value=0.1,
            max_value=20.0,
            unit=ParameterUnit(
                symbol="K/min",
                name="Kelvin per Minute",
                dimension="temperature_rate"
            ),
            precision=1,
            required=False
        ),
    ]
    
    MOTOR_PARAMS: List[ParameterDefinition] = [
        ParameterDefinition(
            name="motor_speed",
            display_name="电机速度",
            description="步进电机运动速度",
            category=ParameterCategory.DEVICE,
            param_type="int",
            default_value=500,
            min_value=100,
            max_value=5000,
            unit=UNITS["pulse_per_second"],
            required=True
        ),
        ParameterDefinition(
            name="motor_acceleration",
            display_name="电机加速度",
            description="电机加减速时间",
            category=ParameterCategory.DEVICE,
            param_type="int",
            default_value=100,
            min_value=10,
            max_value=1000,
            unit=ParameterUnit(
                symbol="ms",
                name="Millisecond",
                dimension="time"
            ),
            required=False
        ),
        ParameterDefinition(
            name="position_max",
            display_name="最大位置",
            description="软件限位最大位置",
            category=ParameterCategory.SAFETY,
            param_type="int",
            default_value=50000,
            min_value=0,
            max_value=100000,
            required=True,
            affects_safety=True
        ),
        ParameterDefinition(
            name="position_min",
            display_name="最小位置",
            description="软件限位最小位置",
            category=ParameterCategory.SAFETY,
            param_type="int",
            default_value=0,
            min_value=0,
            max_value=100000,
            required=True,
            affects_safety=True
        ),
    ]
    
    ELECTRICAL_PARAMS: List[ParameterDefinition] = [
        ParameterDefinition(
            name="current_range",
            display_name="电流量程",
            description="皮安表电流量程",
            category=ParameterCategory.DEVICE,
            param_type="enum",
            default_value="auto",
            allowed_values=["auto", "1nA", "10nA", "100nA", "1uA", "10uA", "100uA", "1mA"],
            required=True
        ),
        ParameterDefinition(
            name="integration_time",
            display_name="积分时间",
            description="测量积分时间(NPLC)",
            category=ParameterCategory.MEASUREMENT,
            param_type="float",
            default_value=1.0,
            min_value=0.01,
            max_value=10.0,
            unit=ParameterUnit(
                symbol="NPLC",
                name="Number of Power Line Cycles",
                dimension="time"
            ),
            precision=2,
            required=False
        ),
        ParameterDefinition(
            name="resistance_expected",
            display_name="预期电阻",
            description="预期电阻值范围",
            category=ParameterCategory.MEASUREMENT,
            param_type="float",
            default_value=1000.0,
            min_value=0.001,
            max_value=1e9,
            unit=UNITS["ohm"],
            precision=3,
            required=False
        ),
    ]
    
    @classmethod
    def get_all_parameters(cls) -> Dict[str, ParameterDefinition]:
        all_params = {}
        
        for param_list in [
            cls.MAGNETIC_MEASUREMENT_PARAMS,
            cls.TEMPERATURE_PARAMS,
            cls.MOTOR_PARAMS,
            cls.ELECTRICAL_PARAMS
        ]:
            for param in param_list:
                all_params[param.name] = param
        
        return all_params
    
    @classmethod
    def get_parameters_by_category(
        cls, 
        category: ParameterCategory
    ) -> List[ParameterDefinition]:
        category_map = {
            ParameterCategory.MEASUREMENT: cls.MAGNETIC_MEASUREMENT_PARAMS + cls.ELECTRICAL_PARAMS,
            ParameterCategory.DEVICE: cls.MOTOR_PARAMS,
            ParameterCategory.ENVIRONMENT: cls.TEMPERATURE_PARAMS,
            ParameterCategory.SAFETY: [p for p in cls.MOTOR_PARAMS if p.affects_safety],
        }
        return category_map.get(category, [])
```

---

## 设备配置规范

```python
"""
文件名: device_configuration.py
路径: backend/schemas/device_configuration.py
功能: 设备配置Pydantic模型定义，支持配置验证、校准管理
作者: Agent
创建日期: 2026-03-28
依赖: Pydantic 2.5+
"""
from pydantic import BaseModel, Field, field_validator, model_validator
from typing import Optional, List, Dict, Any
from datetime import datetime
from enum import Enum


class DeviceStatus(str, Enum):
    """设备状态枚举"""
    DISCONNECTED = "disconnected"
    CONNECTING = "connecting"
    CONNECTED = "connected"
    READY = "ready"
    BUSY = "busy"
    ERROR = "error"
    MAINTENANCE = "maintenance"


class DeviceType(str, Enum):
    """设备类型枚举"""
    ELECTROMAGNET = "electromagnet"
    TEMPERATURE_CONTROLLER = "temperature_controller"
    MOTOR_DRIVER = "motor_driver"
    PICOAMMETER = "picoammeter"
    MULTIMETER = "multimeter"
    POWER_SUPPLY = "power_supply"
    GAUSSMETER = "gaussmeter"


class CommunicationConfig(BaseModel):
    """通信配置模型"""
    protocol: str = Field(..., description="通信协议 (serial/tcp/gpib/usb)")
    
    port: Optional[str] = Field(None, description="串口号 (如: COM3, /dev/ttyUSB0)")
    baudrate: Optional[int] = Field(None, description="波特率")
    data_bits: Optional[int] = Field(None, description="数据位", ge=5, le=8)
    stop_bits: Optional[int] = Field(None, description="停止位", ge=1, le=2)
    parity: Optional[str] = Field(None, description="校验位 (none/odd/even)")
    
    ip_address: Optional[str] = Field(None, description="IP地址")
    port_number: Optional[int] = Field(None, description="端口号", ge=1, le=65535)
    
    gpib_address: Optional[int] = Field(None, description="GPIB地址", ge=0, le=30)
    
    timeout: float = Field(default=5.0, description="超时时间 (s)", ge=0.1, le=60.0)
    retry_count: int = Field(default=3, description="重试次数", ge=0, le=10)
    retry_delay: float = Field(default=0.5, description="重试延迟 (s)", ge=0.1, le=10.0)
    
    @model_validator(mode='after')
    def validate_protocol_params(self) -> 'CommunicationConfig':
        if self.protocol == "serial":
            required = ['port', 'baudrate']
            for field in required:
                if getattr(self, field) is None:
                    raise ValueError(f"串口协议必须指定 {field}")
        elif self.protocol == "tcp":
            if self.ip_address is None or self.port_number is None:
                raise ValueError("TCP协议必须指定 ip_address 和 port_number")
        elif self.protocol == "gpib":
            if self.gpib_address is None:
                raise ValueError("GPIB协议必须指定 gpib_address")
        
        return self


class CalibrationRecord(BaseModel):
    """校准记录模型"""
    calibration_id: str = Field(..., description="校准记录ID")
    device_id: str = Field(..., description="设备ID")
    calibration_date: datetime = Field(..., description="校准日期")
    calibration_method: str = Field(..., description="校准方法")
    reference_standard: str = Field(..., description="参考标准")
    calibration_results: Dict[str, Any] = Field(default_factory=dict, description="校准结果")
    uncertainty: Optional[float] = Field(None, description="不确定度")
    valid_until: Optional[datetime] = Field(None, description="有效期至")
    calibrator: str = Field(..., description="校准人员")
    certificate_number: Optional[str] = Field(None, description="证书编号")
    calibration_lab: Optional[str] = Field(None, description="校准实验室")
    
    def is_valid(self) -> bool:
        if self.valid_until is None:
            return True
        return datetime.now() <= self.valid_until
    
    def days_until_expiry(self) -> Optional[int]:
        if self.valid_until is None:
            return None
        delta = self.valid_until - datetime.now()
        return delta.days


class DeviceConfiguration(BaseModel):
    """设备配置模型"""
    device_id: str = Field(..., description="设备唯一标识")
    device_name: str = Field(..., description="设备名称")
    device_type: DeviceType = Field(..., description="设备类型")
    device_model: str = Field(..., description="设备型号")
    manufacturer: Optional[str] = Field(None, description="制造商")
    serial_number: Optional[str] = Field(None, description="序列号")
    firmware_version: Optional[str] = Field(None, description="固件版本")
    
    communication: CommunicationConfig = Field(..., description="通信配置")
    
    working_parameters: Dict[str, Any] = Field(default_factory=dict, description="工作参数")
    
    measurement_range: Optional[Dict[str, Any]] = Field(None, description="测量范围")
    accuracy: Optional[Dict[str, float]] = Field(None, description="精度指标")
    resolution: Optional[Dict[str, float]] = Field(None, description="分辨率")
    
    calibration: Optional[CalibrationRecord] = Field(None, description="校准记录")
    calibration_history: List[CalibrationRecord] = Field(default_factory=list, description="校准历史")
    
    status: DeviceStatus = Field(default=DeviceStatus.DISCONNECTED, description="设备状态")
    last_connected: Optional[datetime] = Field(None, description="最后连接时间")
    last_error: Optional[str] = Field(None, description="最后错误信息")
    
    create_time: datetime = Field(default_factory=datetime.now, description="创建时间")
    update_time: datetime = Field(default_factory=datetime.now, description="更新时间")
    notes: Optional[str] = Field(None, description="备注")
    
    @field_validator('device_id')
    @classmethod
    def validate_device_id(cls, v: str) -> str:
        if not v.startswith("DEV_"):
            raise ValueError(f"设备ID必须以DEV_开头: {v}")
        return v
    
    def update_calibration(self, calibration: CalibrationRecord) -> None:
        if self.calibration:
            self.calibration_history.append(self.calibration)
        self.calibration = calibration
        self.update_time = datetime.now()
    
    def get_calibration_status(self) -> Dict[str, Any]:
        if self.calibration is None:
            return {
                "status": "未校准",
                "valid": False,
                "message": "设备未进行校准"
            }
        
        is_valid = self.calibration.is_valid()
        days_left = self.calibration.days_until_expiry()
        
        if is_valid:
            if days_left is not None and days_left <= 30:
                status = "即将过期"
                message = f"校准将在{days_left}天后过期"
            else:
                status = "有效"
                message = "校准在有效期内"
        else:
            status = "已过期"
            message = "校准已过期，请重新校准"
        
        return {
            "status": status,
            "valid": is_valid,
            "days_until_expiry": days_left,
            "calibration_date": self.calibration.calibration_date,
            "valid_until": self.calibration.valid_until,
            "message": message
        }


class ExperimentDeviceConfig(BaseModel):
    """实验设备配置集合"""
    experiment_id: str = Field(..., description="关联实验ID")
    
    electromagnet: Optional[DeviceConfiguration] = Field(None, description="电磁铁配置")
    temperature_controller: Optional[DeviceConfiguration] = Field(None, description="温控器配置")
    motor_driver: Optional[DeviceConfiguration] = Field(None, description="电机驱动器配置")
    picoammeter: Optional[DeviceConfiguration] = Field(None, description="皮安表配置")
    gaussmeter: Optional[DeviceConfiguration] = Field(None, description="高斯计配置")
    
    other_devices: List[DeviceConfiguration] = Field(default_factory=list, description="其他设备")
    
    create_time: datetime = Field(default_factory=datetime.now, description="创建时间")
    update_time: datetime = Field(default_factory=datetime.now, description="更新时间")
    
    def get_all_devices(self) -> List[DeviceConfiguration]:
        devices = []
        for device in [
            self.electromagnet,
            self.temperature_controller,
            self.motor_driver,
            self.picoammeter,
            self.gaussmeter
        ]:
            if device is not None:
                devices.append(device)
        devices.extend(self.other_devices)
        return devices
    
    def get_device_by_id(self, device_id: str) -> Optional[DeviceConfiguration]:
        for device in self.get_all_devices():
            if device.device_id == device_id:
                return device
        return None
    
    def validate_calibration_status(self) -> tuple[bool, List[str]]:
        warnings = []
        all_valid = True
        
        for device in self.get_all_devices():
            status = device.get_calibration_status()
            if not status["valid"]:
                all_valid = False
                warnings.append(
                    f"设备 {device.device_name}({device.device_id}): {status['message']}"
                )
            elif status["status"] == "即将过期":
                warnings.append(
                    f"设备 {device.device_name}({device.device_id}): {status['message']}"
                )
        
        return all_valid, warnings
    
    def validate_device_dependencies(self) -> tuple[bool, List[str]]:
        missing = []
        
        if self.electromagnet is None:
            missing.append("电磁铁")
        
        return len(missing) == 0, missing
```

---

## 环境参数规范

```python
"""
文件名: environment_parameters.py
路径: backend/schemas/environment_parameters.py
功能: 环境参数Pydantic模型定义，支持环境监测、异常告警
作者: Agent
创建日期: 2026-03-28
依赖: Pydantic 2.5+
"""
from pydantic import BaseModel, Field, field_validator
from typing import Optional, List, Dict, Any
from datetime import datetime, timedelta
from enum import Enum


class EnvironmentStatus(str, Enum):
    """环境状态枚举"""
    NORMAL = "normal"
    WARNING = "warning"
    CRITICAL = "critical"
    UNKNOWN = "unknown"


class EnvironmentThreshold(BaseModel):
    """环境参数阈值模型"""
    parameter_name: str = Field(..., description="参数名称")
    normal_min: float = Field(..., description="正常范围最小值")
    normal_max: float = Field(..., description="正常范围最大值")
    warning_min: Optional[float] = Field(None, description="警告阈值最小值")
    warning_max: Optional[float] = Field(None, description="警告阈值最大值")
    critical_min: Optional[float] = Field(None, description="临界阈值最小值")
    critical_max: Optional[float] = Field(None, description="临界阈值最大值")
    unit: str = Field(..., description="单位")
    
    @field_validator('normal_min')
    @classmethod
    def validate_normal_range(cls, v: float, info) -> float:
        if 'normal_max' in info.data and v >= info.data['normal_max']:
            raise ValueError("normal_min 必须小于 normal_max")
        return v
    
    def evaluate_status(self, value: float) -> EnvironmentStatus:
        if self.critical_min is not None and value < self.critical_min:
            return EnvironmentStatus.CRITICAL
        if self.critical_max is not None and value > self.critical_max:
            return EnvironmentStatus.CRITICAL
        
        if self.warning_min is not None and value < self.warning_min:
            return EnvironmentStatus.WARNING
        if self.warning_max is not None and value > self.warning_max:
            return EnvironmentStatus.WARNING
        
        if self.normal_min <= value <= self.normal_max:
            return EnvironmentStatus.NORMAL
        
        return EnvironmentStatus.UNKNOWN


class EnvironmentParameters(BaseModel):
    """环境参数模型"""
    temperature: float = Field(..., description="环境温度 (°C)")
    humidity: float = Field(..., description="相对湿度 (%)")
    temperature_stability: Optional[float] = Field(None, description="温度稳定性 (°C/h)")
    humidity_stability: Optional[float] = Field(None, description="湿度稳定性 (%/h)")
    
    pressure: Optional[float] = Field(None, description="大气压强 (hPa)")
    pressure_stability: Optional[float] = Field(None, description="气压稳定性 (hPa/h)")
    
    ambient_magnetic_field: Optional[float] = Field(None, description="环境磁场 (mOe)")
    magnetic_shielding: bool = Field(default=False, description="是否使用磁屏蔽")
    shielding_factor: Optional[float] = Field(None, description="屏蔽系数")
    
    vibration_level: Optional[float] = Field(None, description="振动水平 (μm/s)")
    vibration_isolation: bool = Field(default=False, description="是否使用隔振平台")
    isolation_factor: Optional[float] = Field(None, description="隔振系数")
    
    clean_room_class: Optional[str] = Field(None, description="洁净室等级 (如: ISO 7)")
    particle_count: Optional[int] = Field(None, description="粒子计数 (个/m³)")
    
    power_stability: Optional[float] = Field(None, description="电源稳定性 (%)")
    ground_resistance: Optional[float] = Field(None, description="接地电阻 (Ω)")
    
    measurement_time: datetime = Field(default_factory=datetime.now, description="测量时间")
    
    notes: Optional[str] = Field(None, description="备注")
    
    @field_validator('temperature')
    @classmethod
    def validate_temperature(cls, v: float) -> float:
        if v < -50 or v > 60:
            raise ValueError(f"环境温度超出合理范围: {v}°C")
        return v
    
    @field_validator('humidity')
    @classmethod
    def validate_humidity(cls, v: float) -> float:
        if v < 0 or v > 100:
            raise ValueError(f"相对湿度超出合理范围: {v}%")
        return v
    
    def evaluate_overall_status(
        self, 
        thresholds: Optional[Dict[str, EnvironmentThreshold]] = None
    ) -> Dict[str, Any]:
        if thresholds is None:
            thresholds = self._get_default_thresholds()
        
        results = {}
        overall_status = EnvironmentStatus.NORMAL
        
        if 'temperature' in thresholds:
            temp_status = thresholds['temperature'].evaluate_status(self.temperature)
            results['temperature'] = {
                "value": self.temperature,
                "status": temp_status.value,
                "unit": "°C"
            }
            if self._status_priority(temp_status) > self._status_priority(overall_status):
                overall_status = temp_status
        
        if 'humidity' in thresholds:
            hum_status = thresholds['humidity'].evaluate_status(self.humidity)
            results['humidity'] = {
                "value": self.humidity,
                "status": hum_status.value,
                "unit": "%"
            }
            if self._status_priority(hum_status) > self._status_priority(overall_status):
                overall_status = hum_status
        
        results['overall_status'] = overall_status.value
        results['measurement_time'] = self.measurement_time
        
        return results
    
    @staticmethod
    def _status_priority(status: EnvironmentStatus) -> int:
        priority_map = {
            EnvironmentStatus.NORMAL: 0,
            EnvironmentStatus.WARNING: 1,
            EnvironmentStatus.CRITICAL: 2,
            EnvironmentStatus.UNKNOWN: 3
        }
        return priority_map.get(status, 0)
    
    @staticmethod
    def _get_default_thresholds() -> Dict[str, EnvironmentThreshold]:
        return {
            "temperature": EnvironmentThreshold(
                parameter_name="temperature",
                normal_min=20.0,
                normal_max=28.0,
                warning_min=18.0,
                warning_max=30.0,
                critical_min=15.0,
                critical_max=35.0,
                unit="°C"
            ),
            "humidity": EnvironmentThreshold(
                parameter_name="humidity",
                normal_min=40.0,
                normal_max=60.0,
                warning_min=30.0,
                warning_max=70.0,
                critical_min=20.0,
                critical_max=80.0,
                unit="%"
            )
        }


class EnvironmentMonitor(BaseModel):
    """环境监控模型"""
    experiment_id: str = Field(..., description="关联实验ID")
    current_environment: Optional[EnvironmentParameters] = Field(None, description="当前环境参数")
    environment_history: List[EnvironmentParameters] = Field(
        default_factory=list, 
        description="环境历史记录"
    )
    thresholds: Dict[str, EnvironmentThreshold] = Field(
        default_factory=dict,
        description="环境阈值配置"
    )
    
    alert_enabled: bool = Field(default=True, description="是否启用告警")
    alert_recipients: List[str] = Field(default_factory=list, description="告警接收者")
    
    def record_environment(self, environment: EnvironmentParameters) -> Dict[str, Any]:
        self.current_environment = environment
        self.environment_history.append(environment)
        
        return environment.evaluate_overall_status(self.thresholds)
    
    def get_environment_trend(
        self, 
        parameter: str, 
        duration_hours: int = 24
    ) -> Dict[str, Any]:
        cutoff_time = datetime.now() - timedelta(hours=duration_hours)
        
        values = []
        timestamps = []
        
        for env in self.environment_history:
            if env.measurement_time >= cutoff_time:
                value = getattr(env, parameter, None)
                if value is not None:
                    values.append(value)
                    timestamps.append(env.measurement_time)
        
        if not values:
            return {"error": "无足够历史数据"}
        
        import numpy as np
        values_array = np.array(values)
        
        return {
            "parameter": parameter,
            "count": len(values),
            "min": float(np.min(values_array)),
            "max": float(np.max(values_array)),
            "mean": float(np.mean(values_array)),
            "std": float(np.std(values_array)),
            "trend": "stable" if np.std(values_array) < 0.1 * np.mean(values_array) else "unstable"
        }
```

---

**[返回目录](./README.md)**
