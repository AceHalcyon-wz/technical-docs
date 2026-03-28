<!--

## 📌 元数据
- 文档版本：v2.1.0
- 最后更新：2026-03-28
- 检索标签：#实验生命周期 #实验模板 #模板复用 #参数预设 #工作流模板 #模板管理 #参数约束 #安全约束
- 关联模块：实验元数据、数据版本、API参考、backend.templates.experiment
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

文件名: experiment-templates.md
路径: docs/technical-docs/15-research-capabilities/experiment-lifecycle/experiment-templates.md
功能: 实验流程模板管理文档
作者: Tech Writer Agent
创建日期: 2026-03-28
更新日期: 2026-03-28
版本: 2.1.0
-->

# 实验流程模板管理

**[返回目录](./README.md)**

---

## 模板定义规范

### 模板基础模型

```python
"""
文件名: experiment_template.py
路径: backend/templates/experiment/experiment_template.py
功能: 实验流程模板Pydantic模型定义，支持参数化、安全约束、版本管理
作者: Agent
创建日期: 2026-03-28
依赖: Pydantic 2.5+
安全约束: 模板安全约束必须在执行前强制验证，违反约束必须终止执行
"""
from pydantic import BaseModel, Field, field_validator, model_validator
from typing import Optional, List, Dict, Any, Union, Literal
from datetime import datetime
from enum import Enum
import re


class TemplateCategory(str, Enum):
    """模板类别枚举"""
    MAGNETIC_MEASUREMENT = "magnetic_measurement"
    ELECTRICAL_MEASUREMENT = "electrical_measurement"
    TEMPERATURE_SWEEP = "temperature_sweep"
    FIELD_DEPENDENCE = "field_dependence"
    TIME_DEPENDENT = "time_dependent"
    CALIBRATION = "calibration"
    CUSTOM = "custom"


class TemplateStatus(str, Enum):
    """模板状态枚举"""
    DRAFT = "draft"
    ACTIVE = "active"
    DEPRECATED = "deprecated"
    ARCHIVED = "archived"


class ParameterConstraint(BaseModel):
    """参数约束模型"""
    min_value: Optional[Union[int, float]] = Field(None, description="最小值")
    max_value: Optional[Union[int, float]] = Field(None, description="最大值")
    pattern: Optional[str] = Field(None, description="正则表达式 (字符串类型)")
    allowed_values: Optional[List[Any]] = Field(None, description="允许值列表")
    custom_validator: Optional[str] = Field(None, description="自定义验证表达式")


class TemplateParameter(BaseModel):
    """模板参数模型"""
    name: str = Field(..., description="参数名称 (英文标识符)")
    display_name: str = Field(..., description="显示名称 (中文)")
    description: str = Field(..., description="参数描述")
    
    param_type: Literal["int", "float", "str", "bool", "enum", "array"] = Field(
        ..., description="参数类型"
    )
    default_value: Optional[Any] = Field(None, description="默认值")
    unit: Optional[str] = Field(None, description="单位")
    
    required: bool = Field(default=True, description="是否必需")
    mutable: bool = Field(default=True, description="是否可修改")
    affects_safety: bool = Field(default=False, description="是否影响安全")
    
    constraint: Optional[ParameterConstraint] = Field(None, description="参数约束")
    
    group: Optional[str] = Field(None, description="参数分组")
    order: int = Field(default=0, description="显示顺序")
    
    @field_validator('name')
    @classmethod
    def validate_name(cls, v: str) -> str:
        if not re.match(r'^[a-z][a-z0-9_]*$', v):
            raise ValueError(
                f"参数名称必须以小写字母开头，仅包含小写字母、数字和下划线: {v}"
            )
        return v
    
    @model_validator(mode='after')
    def validate_constraint(self) -> 'TemplateParameter':
        if self.constraint:
            if self.default_value is not None:
                if self.constraint.min_value is not None:
                    if self.default_value < self.constraint.min_value:
                        raise ValueError(
                            f"默认值 {self.default_value} 小于最小值 {self.constraint.min_value}"
                        )
                if self.constraint.max_value is not None:
                    if self.default_value > self.constraint.max_value:
                        raise ValueError(
                            f"默认值 {self.default_value} 大于最大值 {self.constraint.max_value}"
                        )
        return self


class SafetyConstraint(BaseModel):
    """安全约束模型"""
    name: str = Field(..., description="约束名称")
    expression: str = Field(..., description="约束表达式")
    description: str = Field(..., description="约束描述")
    severity: Literal["warning", "error", "critical"] = Field(
        default="error", description="严重级别"
    )
    on_violation: Literal["warn", "stop", "abort"] = Field(
        default="stop", description="违反时的行为"
    )
    enabled: bool = Field(default=True, description="是否启用")


class TemplateStep(BaseModel):
    """模板步骤模型"""
    step_id: int = Field(..., description="步骤ID", ge=1)
    step_name: str = Field(..., description="步骤名称")
    description: str = Field(..., description="步骤描述")
    
    duration: Optional[float] = Field(None, description="预计时长 (s)")
    duration_expression: Optional[str] = Field(None, description="时长计算表达式")
    
    parameters: Dict[str, Any] = Field(default_factory=dict, description="步骤参数")
    actions: List[str] = Field(default_factory=list, description="执行动作列表")
    
    preconditions: Optional[List[str]] = Field(None, description="前置条件")
    postconditions: Optional[List[str]] = Field(None, description="后置条件")
    
    safety_check: Optional[str] = Field(None, description="安全检查表达式")
    emergency_stop_on_fail: bool = Field(default=False, description="失败时是否急停")
    
    on_error: Literal["stop", "skip", "retry", "abort"] = Field(
        default="stop", description="错误处理策略"
    )
    retry_count: int = Field(default=0, description="重试次数", ge=0)
    retry_delay: float = Field(default=1.0, description="重试延迟 (s)", ge=0)
    
    dependencies: Optional[List[int]] = Field(None, description="依赖步骤ID列表")
    parallel_with: Optional[List[int]] = Field(None, description="可并行步骤ID列表")
    
    @model_validator(mode='after')
    def validate_duration(self) -> 'TemplateStep':
        if self.duration is None and self.duration_expression is None:
            pass
        elif self.duration is not None and self.duration_expression is not None:
            raise ValueError("duration 和 duration_expression 不能同时指定")
        return self


class ExperimentTemplate(BaseModel):
    """实验流程模板模型"""
    template_id: str = Field(..., description="模板唯一标识")
    template_name: str = Field(..., description="模板名称")
    template_version: str = Field(default="1.0.0", description="模板版本")
    
    category: TemplateCategory = Field(..., description="模板类别")
    description: str = Field(..., description="模板描述")
    
    parameters: List[TemplateParameter] = Field(
        default_factory=list, description="参数定义列表"
    )
    steps: List[TemplateStep] = Field(
        default_factory=list, description="执行步骤列表"
    )
    safety_constraints: List[SafetyConstraint] = Field(
        default_factory=list, description="安全约束列表"
    )
    
    parent_template_id: Optional[str] = Field(None, description="父模板ID (继承)")
    tags: List[str] = Field(default_factory=list, description="标签")
    
    status: TemplateStatus = Field(default=TemplateStatus.DRAFT, description="模板状态")
    
    author: str = Field(..., description="作者")
    create_time: datetime = Field(default_factory=datetime.now, description="创建时间")
    update_time: datetime = Field(default_factory=datetime.now, description="更新时间")
    
    metadata: Dict[str, Any] = Field(default_factory=dict, description="附加元数据")
    
    @field_validator('template_id')
    @classmethod
    def validate_template_id(cls, v: str) -> str:
        if not re.match(r'^TPL_[A-Z][A-Z0-9_]*$', v):
            raise ValueError(
                f"模板ID必须以TPL_开头，仅包含大写字母、数字和下划线: {v}"
            )
        return v
    
    @field_validator('template_version')
    @classmethod
    def validate_version(cls, v: str) -> str:
        if not re.match(r'^\d+\.\d+\.\d+$', v):
            raise ValueError(f"版本号必须符合语义化版本格式: {v}")
        return v
    
    @model_validator(mode='after')
    def validate_steps(self) -> 'ExperimentTemplate':
        step_ids = [step.step_id for step in self.steps]
        if len(step_ids) != len(set(step_ids)):
            raise ValueError("步骤ID不能重复")
        
        for step in self.steps:
            if step.dependencies:
                for dep_id in step.dependencies:
                    if dep_id not in step_ids:
                        raise ValueError(
                            f"步骤 {step.step_id} 依赖的步骤 {dep_id} 不存在"
                        )
        
        return self
    
    def get_parameter(self, name: str) -> Optional[TemplateParameter]:
        for param in self.parameters:
            if param.name == name:
                return param
        return None
    
    def get_step(self, step_id: int) -> Optional[TemplateStep]:
        for step in self.steps:
            if step.step_id == step_id:
                return step
        return None
    
    def get_required_parameters(self) -> List[TemplateParameter]:
        return [p for p in self.parameters if p.required]
    
    def get_safety_parameters(self) -> List[TemplateParameter]:
        return [p for p in self.parameters if p.affects_safety]
    
    def estimate_total_duration(self, parameter_values: Dict[str, Any]) -> float:
        total = 0.0
        
        for step in self.steps:
            if step.duration is not None:
                total += step.duration
            elif step.duration_expression is not None:
                try:
                    duration = eval(
                        step.duration_expression,
                        {"__builtins__": {}},
                        parameter_values
                    )
                    total += float(duration)
                except Exception:
                    pass
        
        return total
```

---

## 模板管理服务

```python
"""
文件名: template_manager.py
路径: backend/templates/experiment/template_manager.py
功能: 模板管理服务，支持模板CRUD、版本控制、验证
作者: Agent
创建日期: 2026-03-28
依赖: SQLite 3.40+, PyYAML 6.0+
"""
from pydantic import BaseModel, Field
from typing import Optional, List, Dict, Any
from datetime import datetime
import sqlite3
import json
import yaml
from pathlib import Path
from contextlib import contextmanager
import threading
import shutil
import os

from backend.templates.experiment.experiment_template import (
    ExperimentTemplate,
    TemplateStatus,
    TemplateCategory
)


class TemplateManager:
    """模板管理器"""
    
    TEMPLATE_DIR = "templates"
    VERSION_DIR = "versions"
    
    def __init__(self, db_path: str, storage_path: str):
        self.db_path = db_path
        self.storage_path = Path(storage_path)
        self.template_dir = self.storage_path / self.TEMPLATE_DIR
        self.version_dir = self.storage_path / self.VERSION_DIR
        
        self.template_dir.mkdir(parents=True, exist_ok=True)
        self.version_dir.mkdir(parents=True, exist_ok=True)
        
        self._lock = threading.Lock()
        self._init_database()
    
    def _init_database(self) -> None:
        with self._get_connection() as conn:
            conn.execute("""
                CREATE TABLE IF NOT EXISTS templates (
                    template_id TEXT PRIMARY KEY,
                    template_name TEXT NOT NULL,
                    template_version TEXT NOT NULL,
                    category TEXT NOT NULL,
                    description TEXT,
                    parameters TEXT,
                    steps TEXT,
                    safety_constraints TEXT,
                    parent_template_id TEXT,
                    tags TEXT,
                    status TEXT DEFAULT 'draft',
                    author TEXT NOT NULL,
                    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                    metadata TEXT,
                    UNIQUE(template_id, template_version)
                )
            """)
            
            conn.execute("""
                CREATE TABLE IF NOT EXISTS template_versions (
                    version_id TEXT PRIMARY KEY,
                    template_id TEXT NOT NULL,
                    version_number TEXT NOT NULL,
                    snapshot_path TEXT NOT NULL,
                    change_summary TEXT,
                    author TEXT NOT NULL,
                    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                    FOREIGN KEY (template_id) REFERENCES templates(template_id)
                )
            """)
            
            conn.execute("""
                CREATE INDEX IF NOT EXISTS idx_templates_category 
                ON templates(category)
            """)
            
            conn.execute("""
                CREATE INDEX IF NOT EXISTS idx_templates_status 
                ON templates(status)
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
    
    def create_template(self, template: ExperimentTemplate) -> ExperimentTemplate:
        with self._lock:
            existing = self.get_template(template.template_id, template.template_version)
            if existing:
                raise ValueError(
                    f"模板已存在: {template.template_id} v{template.template_version}"
                )
            
            self._save_template(template)
            
            self._create_version_snapshot(
                template,
                "初始版本",
                template.author
            )
            
            return template
    
    def update_template(
        self,
        template_id: str,
        updates: Dict[str, Any],
        author: str,
        change_summary: str = ""
    ) -> ExperimentTemplate:
        with self._lock:
            existing = self.get_template(template_id)
            if not existing:
                raise ValueError(f"模板不存在: {template_id}")
            
            if existing.status == TemplateStatus.ARCHIVED:
                raise ValueError("已归档的模板无法修改")
            
            update_data = existing.model_dump()
            update_data.update(updates)
            update_data['update_time'] = datetime.now()
            
            major_fields = {'parameters', 'steps', 'safety_constraints'}
            needs_version = any(field in updates for field in major_fields)
            
            if needs_version:
                new_version = self._increment_version(existing.template_version, 'minor')
                update_data['template_version'] = new_version
            
            updated_template = ExperimentTemplate(**update_data)
            self._save_template(updated_template)
            
            if needs_version:
                self._create_version_snapshot(
                    updated_template,
                    change_summary,
                    author
                )
            
            return updated_template
    
    def get_template(
        self,
        template_id: str,
        version: Optional[str] = None
    ) -> Optional[ExperimentTemplate]:
        with self._get_connection() as conn:
            if version:
                cursor = conn.execute(
                    "SELECT * FROM templates WHERE template_id = ? AND template_version = ?",
                    (template_id, version)
                )
            else:
                cursor = conn.execute(
                    """
                    SELECT * FROM templates 
                    WHERE template_id = ? 
                    ORDER BY create_time DESC 
                    LIMIT 1
                    """,
                    (template_id,)
                )
            
            row = cursor.fetchone()
            if row is None:
                return None
            
            return self._row_to_template(row)
    
    def list_templates(
        self,
        category: Optional[TemplateCategory] = None,
        status: Optional[TemplateStatus] = None,
        tags: Optional[List[str]] = None,
        limit: int = 100
    ) -> List[ExperimentTemplate]:
        templates = []
        
        with self._get_connection() as conn:
            query = "SELECT * FROM templates WHERE 1=1"
            params = []
            
            if category:
                query += " AND category = ?"
                params.append(category.value)
            
            if status:
                query += " AND status = ?"
                params.append(status.value)
            
            query += " ORDER BY update_time DESC LIMIT ?"
            params.append(limit)
            
            cursor = conn.execute(query, params)
            
            for row in cursor:
                templates.append(self._row_to_template(row))
        
        if tags:
            templates = [
                t for t in templates
                if any(tag in t.tags for tag in tags)
            ]
        
        return templates
    
    def delete_template(
        self,
        template_id: str,
        version: Optional[str] = None,
        force: bool = False
    ) -> bool:
        with self._lock:
            if version:
                template = self.get_template(template_id, version)
            else:
                template = self.get_template(template_id)
            
            if template is None:
                return False
            
            if template.status == TemplateStatus.ACTIVE and not force:
                raise ValueError("活跃状态的模板无法删除，请先归档或使用force=True")
            
            with self._get_connection() as conn:
                if version:
                    conn.execute(
                        "DELETE FROM templates WHERE template_id = ? AND template_version = ?",
                        (template_id, version)
                    )
                else:
                    conn.execute(
                        "DELETE FROM templates WHERE template_id = ?",
                        (template_id,)
                    )
            
            return True
    
    def archive_template(self, template_id: str) -> ExperimentTemplate:
        return self.update_template(
            template_id,
            {"status": TemplateStatus.ARCHIVED.value},
            "system",
            "模板归档"
        )
    
    def get_template_versions(
        self,
        template_id: str,
        limit: int = 20
    ) -> List[Dict[str, Any]]:
        versions = []
        
        with self._get_connection() as conn:
            cursor = conn.execute(
                """
                SELECT * FROM template_versions 
                WHERE template_id = ? 
                ORDER BY create_time DESC 
                LIMIT ?
                """,
                (template_id, limit)
            )
            
            for row in cursor:
                versions.append({
                    "version_id": row['version_id'],
                    "template_id": row['template_id'],
                    "version_number": row['version_number'],
                    "snapshot_path": row['snapshot_path'],
                    "change_summary": row['change_summary'],
                    "author": row['author'],
                    "create_time": row['create_time']
                })
        
        return versions
    
    def restore_version(
        self,
        template_id: str,
        version_number: str,
        author: str
    ) -> ExperimentTemplate:
        with self._lock:
            version_info = None
            with self._get_connection() as conn:
                cursor = conn.execute(
                    """
                    SELECT * FROM template_versions 
                    WHERE template_id = ? AND version_number = ?
                    """,
                    (template_id, version_number)
                )
                version_info = cursor.fetchone()
            
            if version_info is None:
                raise ValueError(f"版本不存在: {template_id} v{version_number}")
            
            snapshot_path = Path(version_info['snapshot_path'])
            if not snapshot_path.exists():
                raise FileNotFoundError(f"快照文件不存在: {snapshot_path}")
            
            with open(snapshot_path, 'r', encoding='utf-8') as f:
                template_data = yaml.safe_load(f)
            
            new_version = self._increment_version(version_number, 'patch')
            template_data['template_version'] = new_version
            template_data['update_time'] = datetime.now()
            
            restored_template = ExperimentTemplate(**template_data)
            self._save_template(restored_template)
            
            self._create_version_snapshot(
                restored_template,
                f"从版本 {version_number} 恢复",
                author
            )
            
            return restored_template
    
    def export_template(
        self,
        template_id: str,
        format: str = "yaml",
        version: Optional[str] = None
    ) -> str:
        template = self.get_template(template_id, version)
        if template is None:
            raise ValueError(f"模板不存在: {template_id}")
        
        template_data = template.model_dump()
        
        if format == "yaml":
            return yaml.dump(template_data, allow_unicode=True, sort_keys=False)
        elif format == "json":
            return json.dumps(template_data, ensure_ascii=False, indent=2, default=str)
        else:
            raise ValueError(f"不支持的导出格式: {format}")
    
    def import_template(
        self,
        content: str,
        format: str = "yaml",
        author: str = "importer"
    ) -> ExperimentTemplate:
        if format == "yaml":
            template_data = yaml.safe_load(content)
        elif format == "json":
            template_data = json.loads(content)
        else:
            raise ValueError(f"不支持的导入格式: {format}")
        
        template_data['author'] = author
        template_data['create_time'] = datetime.now()
        template_data['update_time'] = datetime.now()
        
        template = ExperimentTemplate(**template_data)
        
        return self.create_template(template)
    
    def _save_template(self, template: ExperimentTemplate) -> None:
        with self._get_connection() as conn:
            conn.execute(
                """
                INSERT OR REPLACE INTO templates VALUES (
                    ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?
                )
                """,
                (
                    template.template_id,
                    template.template_name,
                    template.template_version,
                    template.category.value,
                    template.description,
                    json.dumps([p.model_dump() for p in template.parameters]),
                    json.dumps([s.model_dump() for s in template.steps]),
                    json.dumps([c.model_dump() for c in template.safety_constraints]),
                    template.parent_template_id,
                    json.dumps(template.tags),
                    template.status.value,
                    template.author,
                    template.create_time,
                    template.update_time,
                    json.dumps(template.metadata)
                )
            )
    
    def _row_to_template(self, row) -> ExperimentTemplate:
        from backend.templates.experiment.experiment_template import (
            TemplateParameter,
            TemplateStep,
            SafetyConstraint
        )
        
        parameters = [
            TemplateParameter(**p) 
            for p in json.loads(row['parameters'])
        ]
        steps = [
            TemplateStep(**s) 
            for s in json.loads(row['steps'])
        ]
        safety_constraints = [
            SafetyConstraint(**c) 
            for c in json.loads(row['safety_constraints'])
        ]
        
        return ExperimentTemplate(
            template_id=row['template_id'],
            template_name=row['template_name'],
            template_version=row['template_version'],
            category=TemplateCategory(row['category']),
            description=row['description'],
            parameters=parameters,
            steps=steps,
            safety_constraints=safety_constraints,
            parent_template_id=row['parent_template_id'],
            tags=json.loads(row['tags']),
            status=TemplateStatus(row['status']),
            author=row['author'],
            create_time=row['create_time'],
            update_time=row['update_time'],
            metadata=json.loads(row['metadata']) if row['metadata'] else {}
        )
    
    def _create_version_snapshot(
        self,
        template: ExperimentTemplate,
        change_summary: str,
        author: str
    ) -> str:
        version_id = f"VER_{template.template_id}_{template.template_version}"
        snapshot_filename = f"{template.template_id}_v{template.template_version}.yaml"
        snapshot_path = self.version_dir / snapshot_filename
        
        with open(snapshot_path, 'w', encoding='utf-8') as f:
            yaml.dump(
                template.model_dump(),
                f,
                allow_unicode=True,
                sort_keys=False
            )
        
        with self._get_connection() as conn:
            conn.execute(
                """
                INSERT OR REPLACE INTO template_versions VALUES (
                    ?, ?, ?, ?, ?, ?, ?
                )
                """,
                (
                    version_id,
                    template.template_id,
                    template.template_version,
                    str(snapshot_path),
                    change_summary,
                    author,
                    datetime.now()
                )
            )
        
        return version_id
    
    def _increment_version(
        self,
        version: str,
        level: str = 'patch'
    ) -> str:
        major, minor, patch = map(int, version.split('.'))
        
        if level == 'major':
            major += 1
            minor = 0
            patch = 0
        elif level == 'minor':
            minor += 1
            patch = 0
        else:
            patch += 1
        
        return f"{major}.{minor}.{patch}"
```

---

## 模板复用机制

```python
"""
文件名: template_reuse.py
路径: backend/templates/experiment/template_reuse.py
功能: 模板复用服务，支持预设、组合、继承
作者: Agent
创建日期: 2026-03-28
依赖: SQLite 3.40+
"""
from pydantic import BaseModel, Field
from typing import Optional, List, Dict, Any
from datetime import datetime
from enum import Enum
import sqlite3
import json
from contextlib import contextmanager
import threading
import copy

from backend.templates.experiment.experiment_template import ExperimentTemplate
from backend.templates.experiment.template_manager import TemplateManager


class PresetType(str, Enum):
    """预设类型枚举"""
    STANDARD = "standard"
    CUSTOM = "custom"
    SHARED = "shared"


class TemplatePreset(BaseModel):
    """模板预设模型"""
    preset_id: str = Field(..., description="预设ID")
    preset_name: str = Field(..., description="预设名称")
    template_id: str = Field(..., description="关联模板ID")
    template_version: Optional[str] = Field(None, description="模板版本")
    
    parameters: Dict[str, Any] = Field(default_factory=dict, description="参数值")
    description: str = Field(default="", description="预设描述")
    
    preset_type: PresetType = Field(default=PresetType.CUSTOM, description="预设类型")
    tags: List[str] = Field(default_factory=list, description="标签")
    
    author: str = Field(..., description="创建者")
    create_time: datetime = Field(default_factory=datetime.now, description="创建时间")
    update_time: datetime = Field(default_factory=datetime.now, description="更新时间")
    
    usage_count: int = Field(default=0, description="使用次数")
    last_used: Optional[datetime] = Field(None, description="最后使用时间")


class TemplateComposition(BaseModel):
    """模板组合模型"""
    composition_id: str = Field(..., description="组合ID")
    composition_name: str = Field(..., description="组合名称")
    description: str = Field(default="", description="组合描述")
    
    templates: List[Dict[str, Any]] = Field(
        default_factory=list,
        description="模板列表 [{template_id, version, order, parameters}]"
    )
    
    execution_mode: str = Field(default="sequential", description="执行模式")
    
    author: str = Field(..., description="创建者")
    create_time: datetime = Field(default_factory=datetime.now, description="创建时间")


class TemplateReuseService:
    """模板复用服务"""
    
    def __init__(self, template_manager: TemplateManager, db_path: str):
        self.template_manager = template_manager
        self.db_path = db_path
        self._lock = threading.Lock()
        self._init_database()
    
    def _init_database(self) -> None:
        with self._get_connection() as conn:
            conn.execute("""
                CREATE TABLE IF NOT EXISTS template_presets (
                    preset_id TEXT PRIMARY KEY,
                    preset_name TEXT NOT NULL,
                    template_id TEXT NOT NULL,
                    template_version TEXT,
                    parameters TEXT,
                    description TEXT,
                    preset_type TEXT DEFAULT 'custom',
                    tags TEXT,
                    author TEXT NOT NULL,
                    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                    usage_count INTEGER DEFAULT 0,
                    last_used TIMESTAMP
                )
            """)
            
            conn.execute("""
                CREATE TABLE IF NOT EXISTS template_compositions (
                    composition_id TEXT PRIMARY KEY,
                    composition_name TEXT NOT NULL,
                    description TEXT,
                    templates TEXT,
                    execution_mode TEXT DEFAULT 'sequential',
                    author TEXT NOT NULL,
                    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
                )
            """)
            
            conn.execute("""
                CREATE INDEX IF NOT EXISTS idx_presets_template 
                ON template_presets(template_id)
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
    
    def create_preset(
        self,
        template_id: str,
        preset_name: str,
        parameters: Dict[str, Any],
        author: str,
        description: str = "",
        template_version: Optional[str] = None,
        preset_type: PresetType = PresetType.CUSTOM,
        tags: Optional[List[str]] = None
    ) -> TemplatePreset:
        template = self.template_manager.get_template(template_id, template_version)
        if template is None:
            raise ValueError(f"模板不存在: {template_id}")
        
        validated_params = self._validate_parameters(template, parameters)
        
        preset_id = f"PRESET_{template_id}_{datetime.now().strftime('%Y%m%d%H%M%S')}"
        
        preset = TemplatePreset(
            preset_id=preset_id,
            preset_name=preset_name,
            template_id=template_id,
            template_version=template_version or template.template_version,
            parameters=validated_params,
            description=description,
            preset_type=preset_type,
            tags=tags or [],
            author=author
        )
        
        with self._lock:
            self._save_preset(preset)
        
        return preset
    
    def get_preset(self, preset_id: str) -> Optional[TemplatePreset]:
        with self._get_connection() as conn:
            cursor = conn.execute(
                "SELECT * FROM template_presets WHERE preset_id = ?",
                (preset_id,)
            )
            row = cursor.fetchone()
            
            if row is None:
                return None
            
            return self._row_to_preset(row)
    
    def list_presets(
        self,
        template_id: Optional[str] = None,
        preset_type: Optional[PresetType] = None,
        limit: int = 50
    ) -> List[TemplatePreset]:
        presets = []
        
        with self._get_connection() as conn:
            query = "SELECT * FROM template_presets WHERE 1=1"
            params = []
            
            if template_id:
                query += " AND template_id = ?"
                params.append(template_id)
            
            if preset_type:
                query += " AND preset_type = ?"
                params.append(preset_type.value)
            
            query += " ORDER BY usage_count DESC, create_time DESC LIMIT ?"
            params.append(limit)
            
            cursor = conn.execute(query, params)
            
            for row in cursor:
                presets.append(self._row_to_preset(row))
        
        return presets
    
    def apply_preset(self, preset_id: str) -> Dict[str, Any]:
        preset = self.get_preset(preset_id)
        if preset is None:
            raise ValueError(f"预设不存在: {preset_id}")
        
        template = self.template_manager.get_template(
            preset.template_id,
            preset.template_version
        )
        if template is None:
            raise ValueError(
                f"模板不存在: {preset.template_id} v{preset.template_version}"
            )
        
        with self._lock:
            with self._get_connection() as conn:
                conn.execute(
                    """
                    UPDATE template_presets 
                    SET usage_count = usage_count + 1, last_used = ? 
                    WHERE preset_id = ?
                    """,
                    (datetime.now(), preset_id)
                )
        
        return {
            "template": template,
            "parameters": preset.parameters,
            "preset": preset
        }
    
    def create_composition(
        self,
        composition_name: str,
        templates: List[Dict[str, Any]],
        author: str,
        description: str = "",
        execution_mode: str = "sequential"
    ) -> TemplateComposition:
        for template_info in templates:
            template_id = template_info.get('template_id')
            version = template_info.get('version')
            
            template = self.template_manager.get_template(template_id, version)
            if template is None:
                raise ValueError(f"模板不存在: {template_id}")
        
        composition_id = f"COMP_{datetime.now().strftime('%Y%m%d%H%M%S')}"
        
        composition = TemplateComposition(
            composition_id=composition_id,
            composition_name=composition_name,
            description=description,
            templates=templates,
            execution_mode=execution_mode,
            author=author
        )
        
        with self._lock:
            self._save_composition(composition)
        
        return composition
    
    def get_composition(self, composition_id: str) -> Optional[TemplateComposition]:
        with self._get_connection() as conn:
            cursor = conn.execute(
                "SELECT * FROM template_compositions WHERE composition_id = ?",
                (composition_id,)
            )
            row = cursor.fetchone()
            
            if row is None:
                return None
            
            return TemplateComposition(
                composition_id=row['composition_id'],
                composition_name=row['composition_name'],
                description=row['description'] or "",
                templates=json.loads(row['templates']),
                execution_mode=row['execution_mode'],
                author=row['author'],
                create_time=row['create_time']
            )
    
    def expand_composition(
        self,
        composition_id: str
    ) -> List[Dict[str, Any]]:
        composition = self.get_composition(composition_id)
        if composition is None:
            raise ValueError(f"组合不存在: {composition_id}")
        
        expanded = []
        
        for template_info in sorted(composition.templates, key=lambda x: x.get('order', 0)):
            template_id = template_info.get('template_id')
            version = template_info.get('version')
            parameters = template_info.get('parameters', {})
            
            template = self.template_manager.get_template(template_id, version)
            if template:
                merged_params = self._merge_parameters(template, parameters)
                
                expanded.append({
                    "template": template,
                    "parameters": merged_params,
                    "order": template_info.get('order', 0)
                })
        
        return expanded
    
    def inherit_template(
        self,
        parent_template_id: str,
        child_template_id: str,
        child_template_name: str,
        parameter_overrides: Dict[str, Any],
        additional_steps: Optional[List[Dict[str, Any]]] = None,
        author: str = "inheritor"
    ) -> ExperimentTemplate:
        parent = self.template_manager.get_template(parent_template_id)
        if parent is None:
            raise ValueError(f"父模板不存在: {parent_template_id}")
        
        child_data = parent.model_dump()
        child_data['template_id'] = child_template_id
        child_data['template_name'] = child_template_name
        child_data['parent_template_id'] = parent_template_id
        child_data['template_version'] = "1.0.0"
        child_data['author'] = author
        child_data['create_time'] = datetime.now()
        child_data['update_time'] = datetime.now()
        
        for param in child_data['parameters']:
            param_name = param['name']
            if param_name in parameter_overrides:
                param['default_value'] = parameter_overrides[param_name]
        
        if additional_steps:
            max_step_id = max(s['step_id'] for s in child_data['steps']) if child_data['steps'] else 0
            for step_data in additional_steps:
                max_step_id += 1
                step_data['step_id'] = max_step_id
                child_data['steps'].append(step_data)
        
        child_template = ExperimentTemplate(**child_data)
        
        return self.template_manager.create_template(child_template)
    
    def _validate_parameters(
        self,
        template: ExperimentTemplate,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        validated = {}
        
        for param_def in template.parameters:
            param_name = param_def.name
            
            if param_name in parameters:
                value = parameters[param_name]
                
                if param_def.constraint:
                    if param_def.constraint.min_value is not None:
                        if value < param_def.constraint.min_value:
                            raise ValueError(
                                f"参数 {param_name} 的值 {value} 小于最小值 "
                                f"{param_def.constraint.min_value}"
                            )
                    if param_def.constraint.max_value is not None:
                        if value > param_def.constraint.max_value:
                            raise ValueError(
                                f"参数 {param_name} 的值 {value} 大于最大值 "
                                f"{param_def.constraint.max_value}"
                            )
                
                validated[param_name] = value
            elif param_def.default_value is not None:
                validated[param_name] = param_def.default_value
            elif param_def.required:
                raise ValueError(f"必需参数 {param_name} 未提供值")
        
        return validated
    
    def _merge_parameters(
        self,
        template: ExperimentTemplate,
        overrides: Dict[str, Any]
    ) -> Dict[str, Any]:
        merged = {}
        
        for param_def in template.parameters:
            if param_def.name in overrides:
                merged[param_def.name] = overrides[param_def.name]
            elif param_def.default_value is not None:
                merged[param_def.name] = param_def.default_value
        
        return merged
    
    def _save_preset(self, preset: TemplatePreset) -> None:
        with self._get_connection() as conn:
            conn.execute(
                """
                INSERT OR REPLACE INTO template_presets VALUES (
                    ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?
                )
                """,
                (
                    preset.preset_id,
                    preset.preset_name,
                    preset.template_id,
                    preset.template_version,
                    json.dumps(preset.parameters),
                    preset.description,
                    preset.preset_type.value,
                    json.dumps(preset.tags),
                    preset.author,
                    preset.create_time,
                    preset.update_time,
                    preset.usage_count,
                    preset.last_used
                )
            )
    
    def _save_composition(self, composition: TemplateComposition) -> None:
        with self._get_connection() as conn:
            conn.execute(
                """
                INSERT OR REPLACE INTO template_compositions VALUES (
                    ?, ?, ?, ?, ?, ?, ?
                )
                """,
                (
                    composition.composition_id,
                    composition.composition_name,
                    composition.description,
                    json.dumps(composition.templates),
                    composition.execution_mode,
                    composition.author,
                    composition.create_time
                )
            )
    
    def _row_to_preset(self, row) -> TemplatePreset:
        return TemplatePreset(
            preset_id=row['preset_id'],
            preset_name=row['preset_name'],
            template_id=row['template_id'],
            template_version=row['template_version'],
            parameters=json.loads(row['parameters']) if row['parameters'] else {},
            description=row['description'] or "",
            preset_type=PresetType(row['preset_type']),
            tags=json.loads(row['tags']) if row['tags'] else [],
            author=row['author'],
            create_time=row['create_time'],
            update_time=row['update_time'],
            usage_count=row['usage_count'],
            last_used=row['last_used']
        )
```

---

**[返回目录](./README.md)**
