# 流程定义

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#设备控制 #流程模板 #FlowTemplate #DeviceControlNode #ConditionNode
- 关联模块：[14-multi-device-coordination/experiment-orchestration/README.md](./README.md)、[workflow-execution.md](./workflow-execution.md)
- 适用范围：CAUC-SEP项目实验流程模板定义与节点类型开发

## 文档导航

- **[README.md](./README.md)** - 流程编排概述
- **[workflow-definition.md](./workflow-definition.md)** - 流程定义（当前文档）
- **[workflow-execution.md](./workflow-execution.md)** - 流程执行

---

## 目录

- [实验流程模板结构](#实验流程模板结构)
  - [模板数据结构定义](#模板数据结构定义)
  - [流程节点结构](#流程节点结构)
  - [节点连接结构](#节点连接结构)
  - [参数配置结构](#参数配置结构)
  - [模板存储结构](#模板存储结构)
- [流程节点类型](#流程节点类型)
  - [节点类型枚举定义](#节点类型枚举定义)
  - [设备控制节点](#设备控制节点)
  - [条件判断节点](#条件判断节点)
  - [循环节点](#循环节点)
  - [数据采集节点](#数据采集节点)
- [相关文档](#相关文档)

- [版本历史](#版本历史)

---

## 实验流程模板结构

### 模板数据结构定义

```python
"""
文件名: flow_template.py
路径: backend/schemas/flow_template.py
功能: 实验流程模板数据结构定义
作者: Agent
创建日期: 2026-03-28
依赖: Pydantic 2.5+, typing_extensions 4.8+
"""

from __future__ import annotations

from dataclasses import dataclass, field
from datetime import datetime
from enum import Enum
from typing import Any
import json
import uuid


class FlowTemplateStatus(str, Enum):
    """
    流程模板状态枚举。

    Attributes:
        DRAFT: 草稿状态，可编辑不可执行
        PUBLISHED: 已发布状态，可执行不可编辑
        DEPRECATED: 已废弃状态，不可执行不可编辑
        ARCHIVED: 已归档状态，仅保留历史记录
    """

    DRAFT = "draft"
    PUBLISHED = "published"
    DEPRECATED = "deprecated"
    ARCHIVED = "archived"


class FlowTemplateCategory(str, Enum):
    """
    流程模板分类枚举。

    Attributes:
        MAGNETIC: 磁学测量类
        ELECTRIC: 电学测量类
        OPTICAL: 光学测量类
        THERMAL: 热学测量类
        MECHANICAL: 力学测量类
        CUSTOM: 自定义类
    """

    MAGNETIC = "magnetic"
    ELECTRIC = "electric"
    OPTICAL = "optical"
    THERMAL = "thermal"
    MECHANICAL = "mechanical"
    CUSTOM = "custom"


@dataclass
class FlowTemplateMetadata:
    """
    流程模板元数据。

    Attributes:
        template_id: 模板唯一标识，UUID格式
        template_name: 模板名称，最大长度100字符
        template_version: 模板版本号，语义化版本格式
        description: 模板描述，最大长度500字符
        category: 模板分类
        status: 模板状态
        tags: 标签列表，用于搜索和分类
        author: 创建者用户名
        created_at: 创建时间，ISO 8601格式
        updated_at: 更新时间，ISO 8601格式
        published_at: 发布时间，ISO 8601格式
        version_history: 版本历史记录
    """

    template_id: str = field(default_factory=lambda: str(uuid.uuid4()))
    template_name: str = ""
    template_version: str = "1.0.0"
    description: str = ""
    category: FlowTemplateCategory = FlowTemplateCategory.CUSTOM
    status: FlowTemplateStatus = FlowTemplateStatus.DRAFT
    tags: list[str] = field(default_factory=list)
    author: str = ""
    created_at: str = field(default_factory=lambda: datetime.now().isoformat())
    updated_at: str = field(default_factory=lambda: datetime.now().isoformat())
    published_at: str | None = None
    version_history: list[dict[str, Any]] = field(default_factory=list)


@dataclass
class FlowTemplate:
    """
    实验流程模板完整数据结构。

    包含模板元数据、节点定义、边定义、全局配置、执行约束等完整信息。

    Attributes:
        metadata: 模板元数据
        nodes: 流程节点列表
        edges: 流程边列表（节点连接关系）
        global_config: 全局配置参数
        execution_constraints: 执行约束配置
        data_config: 数据存储配置
        safety_config: 安全配置

    Example:
        >>> template = FlowTemplate(
        ...     metadata=FlowTemplateMetadata(
        ...         template_name="磁电阻测量流程",
        ...         category=FlowTemplateCategory.MAGNETIC
        ...     ),
        ...     nodes=[...],
        ...     edges=[...]
        ... )
    """

    metadata: FlowTemplateMetadata = field(default_factory=FlowTemplateMetadata)
    nodes: list[dict[str, Any]] = field(default_factory=list)
    edges: list[dict[str, Any]] = field(default_factory=list)
    global_config: dict[str, Any] = field(default_factory=dict)
    execution_constraints: dict[str, Any] = field(default_factory=dict)
    data_config: dict[str, Any] = field(default_factory=dict)
    safety_config: dict[str, Any] = field(default_factory=dict)

    def __post_init__(self) -> None:
        """初始化后处理，设置默认配置。"""
        if not self.global_config:
            self.global_config = {
                "experiment_name": f"experiment_{self.metadata.template_id[:8]}",
                "log_level": "INFO",
                "enable_realtime_monitor": True,
                "enable_data_backup": True,
            }

        if not self.execution_constraints:
            self.execution_constraints = {
                "max_execution_time_ms": 86400000,
                "max_retry_count": 3,
                "retry_delay_ms": 1000,
                "enable_auto_rollback": True,
                "enable_emergency_stop_check": True,
            }

        if not self.data_config:
            self.data_config = {
                "storage_format": "hdf5",
                "compression": "gzip",
                "compression_level": 4,
                "chunk_size": 10000,
                "enable_resumable": True,
            }

        if not self.safety_config:
            self.safety_config = {
                "enable_limit_check": True,
                "enable_interlock_check": True,
                "enable_alarm_monitor": True,
                "emergency_stop_priority": 0,
            }

    def to_json(self) -> str:
        """
        转换为JSON字符串。

        Returns:
            str: JSON格式字符串
        """
        data = {
            "metadata": {
                "template_id": self.metadata.template_id,
                "template_name": self.metadata.template_name,
                "template_version": self.metadata.template_version,
                "description": self.metadata.description,
                "category": self.metadata.category.value,
                "status": self.metadata.status.value,
                "tags": self.metadata.tags,
                "author": self.metadata.author,
                "created_at": self.metadata.created_at,
                "updated_at": self.metadata.updated_at,
                "published_at": self.metadata.published_at,
                "version_history": self.metadata.version_history,
            },
            "nodes": self.nodes,
            "edges": self.edges,
            "global_config": self.global_config,
            "execution_constraints": self.execution_constraints,
            "data_config": self.data_config,
            "safety_config": self.safety_config,
        }
        return json.dumps(data, ensure_ascii=False, indent=2)

    @classmethod
    def from_json(cls, json_str: str) -> "FlowTemplate":
        """
        从JSON字符串解析模板。

        Args:
            json_str: JSON格式字符串

        Returns:
            FlowTemplate: 模板对象

        Raises:
            ValueError: JSON格式错误或数据不完整
        """
        try:
            data = json.loads(json_str)
            metadata_data = data.get("metadata", {})

            metadata = FlowTemplateMetadata(
                template_id=metadata_data.get("template_id", str(uuid.uuid4())),
                template_name=metadata_data.get("template_name", ""),
                template_version=metadata_data.get("template_version", "1.0.0"),
                description=metadata_data.get("description", ""),
                category=FlowTemplateCategory(metadata_data.get("category", "custom")),
                status=FlowTemplateStatus(metadata_data.get("status", "draft")),
                tags=metadata_data.get("tags", []),
                author=metadata_data.get("author", ""),
                created_at=metadata_data.get("created_at", datetime.now().isoformat()),
                updated_at=metadata_data.get("updated_at", datetime.now().isoformat()),
                published_at=metadata_data.get("published_at"),
                version_history=metadata_data.get("version_history", []),
            )

            return cls(
                metadata=metadata,
                nodes=data.get("nodes", []),
                edges=data.get("edges", []),
                global_config=data.get("global_config", {}),
                execution_constraints=data.get("execution_constraints", {}),
                data_config=data.get("data_config", {}),
                safety_config=data.get("safety_config", {}),
            )
        except (json.JSONDecodeError, KeyError, ValueError) e:
            raise ValueError(f"模板JSON解析失败: {str(e)}") from e

```

### 流程节点结构

```python
"""
文件名: flow_node.py
路径: backend/schemas/flow_node.py
功能: 流程节点数据结构定义
作者: Agent
创建日期: 2026-03-28
"""

from __future__ import annotations

from dataclasses import dataclass, field
from enum import Enum
from typing import Any


class NodeType(str, Enum):
    """
    流程节点类型枚举。

    Attributes:
        DEVICE_CONTROL: 设备控制节点，执行设备操作
        CONDITION: 条件判断节点，根据条件分支执行
        LOOP: 循环节点，重复执行循环体
        PARALLEL: 并行执行节点,并行执行多个分支
        DELAY: 延时节点,等待指定时间
        DATA_ACQUISITION: 数据采集节点,采集设备数据
        DATA_SAVE: 数据保存节点,保存实验数据
        SCRIPT: 自定义脚本节点,执行Python脚本
        SUBFLOW: 子流程节点,调用其他流程模板
        TRIGGER: 触发节点,等待外部触发事件
    """

    DEVICE_CONTROL = "device_control"
    CONDITION = "condition"
    LOOP = "loop"
    PARALLEL = "parallel"
    DELAY = "delay"
    DATA_ACQUISITION = "data_acquisition"
    DATA_SAVE = "data_save"
    SCRIPT = "script"
    SUBFLOW = "subflow"
    TRIGGER = "trigger"


class NodeExecutionStatus(str, Enum):
    """
    节点执行状态枚举。

    Attributes:
        PENDING: 等待执行
        RUNNING: 执行中
        COMPLETED: 执行完成
        FAILED: 执行失败
        SKIPPED: 已跳过
        CANCELLED: 已取消
    """

    PENDING = "pending"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"
    SKIPPED = "skipped"
    CANCELLED = "cancelled"


@dataclass
class NodePosition:
    """
    节点在画布中的位置信息。

    Attributes:
        x: X坐标
        y: Y坐标
    """

    x: float = 0.0
    y: float = 0.0


@dataclass
class NodeStyle:
    """
    节点样式配置。

    Attributes:
        color: 节点颜色
        icon: 节点图标
        size: 节点尺寸
    """

    color: str = "#409EFF"
    icon: str = ""
    size: tuple[int, int] = (180, 80)


@dataclass
class FlowNodeBase:
    """
    流程节点基类。

    所有节点类型的基础数据结构，包含节点ID、名称、类型、位置等通用属性。

    Attributes:
        node_id: 节点唯一标识
        node_type: 节点类型
        node_name: 节点名称
        description: 节点描述
        position: 画布位置
        style: 节点样式
        timeout_ms: 执行超时时间（毫秒）
        retry_count: 失败重试次数
        retry_delay_ms: 重试间隔时间（毫秒）
        continue_on_error: 失败后是否继续执行
        skip_condition: 跳过条件表达式
        enabled: 是否启用
        metadata: 扩展元数据
    """

    node_id: str
    node_type: NodeType
    node_name: str = ""
    description: str = ""
    position: NodePosition = field(default_factory=NodePosition)
    style: NodeStyle = field(default_factory=NodeStyle)
    timeout_ms: int = 30000
    retry_count: int = 3
    retry_delay_ms: int = 1000
    continue_on_error: bool = False
    skip_condition: str = ""
    enabled: bool = True
    metadata: dict[str, Any] = field(default_factory=dict)

    def to_dict(self) -> dict[str, Any]:
        """
        转换为字典格式。

        Returns:
            dict[str, Any]: 节点数据字典
        """
        return {
            "node_id": self.node_id,
            "node_type": self.node_type.value,
            "node_name": self.node_name,
            "description": self.description,
            "position": {"x": self.position.x, "y": self.position.y},
            "style": {
                "color": self.style.color,
                "icon": self.style.icon,
                "size": self.style.size,
            },
            "timeout_ms": self.timeout_ms,
            "retry_count": self.retry_count,
            "retry_delay_ms": self.retry_delay_ms,
            "continue_on_error": self.continue_on_error,
            "skip_condition": self.skip_condition,
            "enabled": self.enabled,
            "metadata": self.metadata,
        }


@dataclass
class DeviceControlNode(FlowNodeBase):
    """
    设备控制节点。

    执行设备控制操作，如电机运动、温度设置、磁场设置等。

    Attributes:
        device_type: 设备类型（motor, electromagnet, temperature, piezo, ammeter）
        device_id: 设备实例ID
        action: 设备操作名称
        action_params: 操作参数字典
        wait_for_completion: 是否等待操作完成
        completion_check_interval_ms: 完成检查间隔（毫秒）
        safety_check_enabled: 是否启用安全检查

    Example:
        >>> node = DeviceControlNode(
        ...     node_id="motor_move_001",
        ...     node_type=NodeType.DEVICE_CONTROL,
        ...     node_name="电机移动到位置",
        ...     device_type="motor",
        ...     device_id="stepper_01",
        ...     action="absolute_move",
        ...     action_params={"target_position": 10000, "speed": 500}
        ... )
    """

    device_type: str = ""
    device_id: str = ""
    action: str = ""
    action_params: dict[str, Any] = field(default_factory=dict)
    wait_for_completion: bool = True
    completion_check_interval_ms: int = 100
    safety_check_enabled: bool = True

    def __post_init__(self) -> None:
        """初始化后处理。"""
        self.node_type = NodeType.DEVICE_CONTROL
        if not self.style.icon:
            self.style.icon = "Setting"
        if not self.style.color:
            self.style.color = "#67C23A"

    def to_dict(self) -> dict[str, Any]:
        """转换为字典格式。"""
        data = super().to_dict()
        data.update({
            "device_type": self.device_type,
            "device_id": self.device_id,
            "action": self.action,
            "action_params": self.action_params,
            "wait_for_completion": self.wait_for_completion,
            "completion_check_interval_ms": self.completion_check_interval_ms,
            "safety_check_enabled": self.safety_check_enabled,
        })
        return data


@dataclass
class ConditionNode(FlowNodeBase):
    """
    条件判断节点。

    根据条件表达式判断执行分支，支持多条件分支。

    Attributes:
        condition_type: 条件类型（expression, device_status, variable）
        condition_expression: 条件表达式
        branches: 分支配置列表
        default_branch_id: 默认分支节点ID

    Example:
        >>> node = ConditionNode(
        ...     node_id="check_temp_001",
        ...     node_type=NodeType.CONDITION,
        ...     node_name="检查温度是否稳定",
        ...     condition_expression="variables['current_temp'] < 100",
        ...     branches=[
        ...         {"condition": "True", "target_node_id": "node_a"},
        ...         {"condition": "False", "target_node_id": "node_b"}
        ...     ]
        ... )
    """

    condition_type: str = "expression"
    condition_expression: str = ""
    branches: list[dict[str, Any]] = field(default_factory=list)
    default_branch_id: str = ""

    def __post_init__(self) -> None:
        """初始化后处理。"""
        self.node_type = NodeType.CONDITION
        if not self.style.icon:
            self.style.icon = "Share"
        if not self.style.color:
            self.style.color = "#E6A23C"

    def to_dict(self) -> dict[str, Any]:
        """转换为字典格式。"""
        data = super().to_dict()
        data.update({
            "condition_type": self.condition_type,
            "condition_expression": self.condition_expression,
            "branches": self.branches,
            "default_branch_id": self.default_branch_id,
        })
        return data


@dataclass
class LoopNode(FlowNodeBase):
    """
    循环节点。

    支持数值循环、列表循环、条件循环三种模式。

    Attributes:
        loop_type: 循环类型（range, list, condition）
        loop_variable: 循环变量名
        start_value: 起始值（range模式）
        end_value: 结束值（range模式）
        step_value: 步长值（range模式）
        list_values: 列表值（list模式）
        condition_expression: 循环条件（condition模式）
        loop_body_node_ids: 循环体节点ID列表
        max_iterations: 最大迭代次数（防止死循环）
        parallel_execution: 是否并行执行循环体

    Example:
        >>> node = LoopNode(
        ...     node_id="temp_loop_001",
        ...     node_type=NodeType.LOOP,
        ...     node_name="温度循环扫描",
        ...     loop_type="range",
        ...     loop_variable="current_temp",
        ...     start_value=300,
        ...     end_value=10,
        ...     step_value=-10,
        ...     loop_body_node_ids=["wait_stable", "field_loop"]
        ... )
    """

    loop_type: str = "range"
    loop_variable: str = ""
    start_value: float = 0
    end_value: float = 0
    step_value: float = 1
    list_values: list[Any] = field(default_factory=list)
    condition_expression: str = ""
    loop_body_node_ids: list[str] = field(default_factory=list)
    max_iterations: int = 10000
    parallel_execution: bool = False

    def __post_init__(self) -> None:
        """初始化后处理。"""
        self.node_type = NodeType.LOOP
        if not self.style.icon:
                self.style.icon = "Refresh"
        if not self.style.color:
            self.style.color = "#409EFF"

    def to_dict(self) -> dict[str, Any]:
        """转换为字典格式。"""
        data = super().to_dict()
        data.update({
            "loop_type": self.loop_type,
            "loop_variable": self.loop_variable,
            "start_value": self.start_value,
            "end_value": self.end_value,
            "step_value": self.step_value,
            "list_values": self.list_values,
            "condition_expression": self.condition_expression,
            "loop_body_node_ids": self.loop_body_node_ids,
            "max_iterations": self.max_iterations,
            "parallel_execution": self.parallel_execution,
        })
        return data


```

---

## 节点连接结构

```python
"""
文件名: flow_edge.py
路径: backend/schemas/flow_edge.py
功能: 流程边（节点连接）数据结构定义
作者: Agent
创建日期: 2026-03-28
"""

from dataclasses import dataclass, field
from enum import Enum
from typing import Any


class EdgeType(str, Enum):
    """
    边类型枚举。

    Attributes:
        SEQUENCE: 顺序执行边
        CONDITION_TRUE: 条件为真分支
        CONDITION_FALSE: 条件为假分支
        PARALLEL: 并行分支
        LOOP_BODY: 循环体连接
        LOOP_EXIT: 循环退出连接
        ERROR: 错误处理连接
    """

    SEQUENCE = "sequence"
    CONDITION_TRUE = "condition_true"
    CONDITION_FALSE = "condition_false"
    PARALLEL = "parallel"
    LOOP_BODY = "loop_body"
    LOOP_EXIT = "loop_exit"
    ERROR = "error"


@dataclass
class EdgeStyle:
    """
    边样式配置。

    Attributes:
        color: 边颜色
        width: 边宽度
        animated: 是否显示动画
        dash: 是否虚线
    """

    color: str = "#909399"
    width: int = 2
    animated: bool = False
    dash: bool = False


@dataclass
class FlowEdge:
    """
    流程边（节点连接）数据结构。

    定义节点之间的连接关系和执行条件。

    Attributes:
        edge_id: 边唯一标识
        source: 源节点ID
        target: 目标节点ID
        source_handle: 源节点连接点
        target_handle: 目标节点连接点
        edge_type: 边类型
        condition: 执行条件表达式
        priority: 执行优先级（数值越小优先级越高）
        style: 边样式
        metadata: 扩展元数据

    Example:
        >>> edge = FlowEdge(
        ...     edge_id="edge_001",
        ...     source="node_001",
        ...     target="node_002",
        ...     edge_type=EdgeType.SEQUENCE
        ... )
    """

    edge_id: str = ""
    source: str = ""
    target: str = ""
    source_handle: str = ""
    target_handle: str = ""
    edge_type: EdgeType = EdgeType.SEQUENCE
    condition: str = ""
    priority: int = 100
    style: EdgeStyle = field(default_factory=EdgeStyle)
    metadata: dict[str, Any] = field(default_factory=dict)

    def __post_init__(self) -> None:
        """初始化后处理，根据边类型设置样式。"""
        if not self.edge_id:
            self.edge_id = f"edge_{self.source}_{self.target}"

        if self.edge_type == EdgeType.CONDITION_TRUE:
            self.style.color = "#67C23A"
        elif self.edge_type == EdgeType.CONDITION_FALSE:
            self.style.color = "#F56C6C"
        elif self.edge_type == EdgeType.ERROR:
            self.style.color = "#F56C6C"
            self.style.dash = True
        elif self.edge_type == EdgeType.PARALLEL:
            self.style.color = "#409EFF"
            self.style.animated = True

    def to_dict(self) -> dict[str, Any]:
        """
        转换为字典格式。

        Returns:
            dict[str, Any]: 边数据字典
        """
        return {
            "edge_id": self.edge_id,
            "source": self.source,
            "target": self.target,
            "sourceHandle": self.source_handle,
            "targetHandle": self.target_handle,
            "edge_type": self.edge_type.value,
            "condition": self.condition,
            "priority": self.priority,
            "style": {
                "color": self.style.color,
                "width": self.style.width,
                "animated": self.style.animated,
                "dash": self.style.dash,
            },
            "metadata": self.metadata,
        }
```

---

## 参数配置结构

```python
"""
文件名: flow_config.py
路径: backend/schemas/flow_config.py
功能: 流程参数配置数据结构定义
作者: Agent
创建日期: 2026-03-28
"""

from dataclasses import dataclass, field
from typing import Any


@dataclass
class GlobalConfig:
    """
    全局配置参数。

    Attributes:
        experiment_name: 实验名称
        experiment_description: 实验描述
        log_level: 日志级别
        enable_realtime_monitor: 是否启用实时监控
        enable_data_backup: 是否启用数据备份
        backup_interval_ms: 备份间隔（毫秒）
        websocket_update_interval_ms: WebSocket更新间隔（毫秒）
        max_concurrent_nodes: 最大并发节点数
    """

    experiment_name: str = ""
    experiment_description: str = ""
    log_level: str = "INFO"
    enable_realtime_monitor: bool = True
    enable_data_backup: bool = True
    backup_interval_ms: int = 60000
    websocket_update_interval_ms: int = 100
    max_concurrent_nodes: int = 10


@dataclass
class ExecutionConstraints:
    """
    执行约束配置。

    Attributes:
        max_execution_time_ms: 最大执行时间（毫秒）
        max_retry_count: 最大重试次数
        retry_delay_ms: 重试间隔（毫秒）
        retry_backoff_factor: 重试退避因子
        enable_auto_rollback: 是否启用自动回滚
        enable_emergency_stop_check: 是否启用急停检查
        emergency_stop_check_interval_ms: 急停检查间隔（毫秒）
        enable_device_health_check: 是否启用设备健康检查
        device_health_check_interval_ms: 设备健康检查间隔（毫秒）
    """

    max_execution_time_ms: int = 86400000
    max_retry_count: int = 3
    retry_delay_ms: int = 1000
    retry_backoff_factor: float = 2.0
    enable_auto_rollback: bool = True
    enable_emergency_stop_check: bool = True
    emergency_stop_check_interval_ms: int = 100
    enable_device_health_check: bool = True
    device_health_check_interval_ms: int = 1000


@dataclass
class DataStorageConfig:
    """
    数据存储配置。

    Attributes:
        storage_format: 存储格式（hdf5, csv, sqlite）
        storage_path: 存储路径
        compression: 压缩算法
        compression_level: 压缩级别
        chunk_size: 数据块大小
        enable_resumable: 是否启用断点续存
        enable_metadata_index: 是否启用元数据索引
        max_file_size_mb: 单文件最大大小（MB）
    """

    storage_format: str = "hdf5"
    storage_path: str = "/data/experiments"
    compression: str = "gzip"
    compression_level: int = 4
    chunk_size: int = 10000
    enable_resumable: bool = True
    enable_metadata_index: bool = True
    max_file_size_mb: int = 1024


@dataclass
class SafetyConfig:
    """
    安全配置。

    Attributes:
        enable_limit_check: 是否启用限位检查
        enable_interlock_check: 是否启用互锁检查
        enable_alarm_monitor: 是否启用报警监控
        alarm_check_interval_ms: 报警检查间隔（毫秒）
        emergency_stop_priority: 急停优先级（0为最高）
        enable_operation_audit: 是否启用操作审计
        enable_parameter_validation: 是否启用参数校验
        max_parameter_value: 参数最大值限制
        min_parameter_value: 参数最小值限制
    """

    enable_limit_check: bool = True
    enable_interlock_check: bool = True
    enable_alarm_monitor: bool = True
    alarm_check_interval_ms: int = 100
    emergency_stop_priority: int = 0
    enable_operation_audit: bool = True
    enable_parameter_validation: bool = True
    max_parameter_value: float = 1e9
    min_parameter_value: float = -1e9
```

---

## 模板存储结构
```sql
/*
 * SQLite数据库表结构定义
 * 路径: backend/migrations/sql/005_create_flow_tables.sql
 */

-- 流程模板主表
CREATE TABLE IF NOT EXISTS flow_templates (
    template_id TEXT PRIMARY KEY,
    template_name TEXT NOT NULL,
    template_version TEXT NOT NULL DEFAULT '1.0.0',
    description TEXT,
    category TEXT NOT NULL DEFAULT 'custom',
    status TEXT NOT NULL DEFAULT 'draft',
    tags TEXT,
    author TEXT,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    published_at TEXT,
    nodes_json TEXT NOT NULL,
    edges_json TEXT NOT NULL,
    global_config_json TEXT,
    execution_constraints_json TEXT,
    data_config_json TEXT,
    safety_config_json TEXT,
    version_history_json TEXT,
    is_deleted INTEGER DEFAULT 0
);

CREATE INDEX IF NOT EXISTS idx_flow_templates_name ON flow_templates(template_name);
CREATE INDEX IF NOT EXISTS idx_flow_templates_status ON flow_templates(status);
CREATE INDEX IF NOT EXISTS idx_flow_templates_category ON flow_templates(category);
CREATE INDEX IF NOT EXISTS idx_flow_templates_author ON flow_templates(author);
CREATE INDEX IF NOT EXISTS idx_flow_templates_created_at ON flow_templates(created_at);

-- 流程执行记录表
CREATE TABLE IF NOT EXISTS flow_executions (
    execution_id TEXT PRIMARY KEY,
    template_id TEXT NOT NULL,
    template_version TEXT NOT NULL,
    execution_name TEXT,
    status TEXT NOT NULL DEFAULT 'pending',
    start_time TEXT,
    end_time TEXT,
    duration_ms INTEGER,
    current_node_id TEXT,
    variables_json TEXT,
    error_message TEXT,
    error_node_id TEXT,
    progress_percent INTEGER DEFAULT 0,
    total_nodes INTEGER DEFAULT 0,
    completed_nodes INTEGER DEFAULT 0,
    created_at TEXT NOT NULL,
    created_by TEXT,
    FOREIGN KEY (template_id) REFERENCES flow_templates(template_id)
);

CREATE INDEX IF NOT EXISTS idx_flow_executions_template_id ON flow_executions(template_id);
CREATE INDEX IF NOT EXISTS idx_flow_executions_status ON flow_executions(status);
CREATE INDEX IF NOT EXISTS idx_flow_executions_start_time ON flow_executions(start_time);

-- 节点执行记录表
CREATE TABLE IF NOT EXISTS flow_node_executions (
    node_execution_id TEXT PRIMARY KEY,
    execution_id TEXT NOT NULL,
    node_id TEXT NOT NULL,
    node_type TEXT NOT NULL,
    node_name TEXT,
    status TEXT NOT NULL DEFAULT 'pending',
    start_time TEXT,
    end_time TEXT,
    duration_ms INTEGER,
    retry_count INTEGER DEFAULT 0,
    error_message TEXT,
    output_data_json TEXT,
    created_at TEXT NOT NULL,
    FOREIGN KEY (execution_id) REFERENCES flow_executions(execution_id)
);

CREATE INDEX IF NOT EXISTS idx_flow_node_executions_execution_id ON flow_node_executions(execution_id);
CREATE INDEX IF NOT EXISTS idx_flow_node_executions_status ON flow_node_executions(status);

-- 流程执行日志表
CREATE TABLE IF NOT EXISTS flow_execution_logs (
    log_id INTEGER PRIMARY KEY AUTOINCREMENT,
    execution_id TEXT NOT NULL,
    node_id TEXT,
    log_level TEXT NOT NULL,
    message TEXT NOT NULL,
    details_json TEXT,
    created_at TEXT NOT NULL,
    FOREIGN KEY (execution_id) REFERENCES flow_executions(execution_id)
);

CREATE INDEX IF NOT EXISTS idx_flow_execution_logs_execution_id ON flow_execution_logs(execution_id);
CREATE INDEX IF NOT EXISTS idx_flow_execution_logs_level ON flow_execution_logs(log_level);
```

---

## 流程节点类型

### 节点类型枚举定义
```python
"""
文件名: node_types.py
路径: backend/schemas/node_types.py
功能: 流程节点类型完整定义
作者: Agent
创建日期: 2026-03-28
"""

from enum import Enum
from typing import ClassVar


class NodeType(str, Enum):
    """
    流程节点类型枚举。

    每种节点类型对应特定的执行器实现。

    Attributes:
        DEVICE_CONTROL: 设备控制节点
        CONDITION: 条件判断节点
        LOOP: 循环节点
        PARALLEL: 并行执行节点
        DELAY: 延时节点
        DATA_ACQUISITION: 数据采集节点
        DATA_SAVE: 数据保存节点
        SCRIPT: 自定义脚本节点
        SUBFLOW: 子流程节点
        TRIGGER: 触发节点
    """

    DEVICE_CONTROL = "device_control"
    CONDITION = "condition"
    LOOP = "loop"
    PARALLEL = "parallel"
    DELAY = "delay"
    DATA_ACQUISITION = "data_acquisition"
    DATA_SAVE = "data_save"
    SCRIPT = "script"
    SUBFLOW = "subflow"
    TRIGGER = "trigger"

    @classmethod
    def get_executor_class(cls, node_type: "NodeType") -> str:
        """
        获取节点类型对应的执行器类名。

        Args:
            node_type: 节点类型

        Returns:
            str: 执行器类名
        """
        executor_map: ClassVar[dict[NodeType, str]] = {
            cls.DEVICE_CONTROL: "DeviceControlExecutor",
            cls.CONDITION: "ConditionExecutor",
            cls.LOOP: "LoopExecutor",
            cls.PARALLEL: "ParallelExecutor",
            cls.DELAY: "DelayExecutor",
            cls.DATA_ACQUISITION: "DataAcquisitionExecutor",
            cls.DATA_SAVE: "DataSaveExecutor",
            cls.SCRIPT: "ScriptExecutor",
            cls.SUBFLOW: "SubflowExecutor",
            cls.TRIGGER: "TriggerExecutor",
        }
        return executor_map.get(node_type, "BaseNodeExecutor")

    @classmethod
    def get_category(cls, node_type: "NodeType") -> str:
        """
        获取节点类型所属分类。

        Args:
            node_type: 节点类型

        Returns:
            str: 分类名称
        """
        if node_type in [cls.DEVICE_CONTROL, cls.DATA_ACQUISITION, cls.DATA_SAVE]:
            return "operation"
        elif node_type in [cls.CONDITION, cls.LOOP, cls.PARALLEL]:
            return "control"
        elif node_type in [cls.DELAY, cls.TRIGGER]:
            return "timing"
        else:
            return "advanced"
```

---

## 相关文档

- [返回模块概述](./README.md)
- [流程执行](./workflow-execution.md)
- [多设备协同](../)
- [设备管理](../../08-设备驱动/)

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本，从原大文件拆分创建 | Agent |

---

*CAUC-SEP 自旋电子器件实验平台 | 多设备协同*
*版本 0.3.0 | (c) 2025-2026 版权所有*
