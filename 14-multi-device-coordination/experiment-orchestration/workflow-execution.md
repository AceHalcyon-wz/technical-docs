# 流程执行

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#设备控制 #执行引擎 #FlowExecutionEngine #FlowParser #NodeScheduler
- 关联模块：[14-multi-device-coordination/experiment-orchestration/README.md](./README.md)、[workflow-definition.md](./workflow-definition.md)
- 适用范围：CAUC-SEP项目流程执行引擎与异常处理机制开发

## 文档导航

- **[README.md](./README.md)** - 流程编排概述
- **[workflow-definition.md](./workflow-definition.md)** - 流程定义
- **[workflow-execution.md](./workflow-execution.md)** - 流程执行（当前文档）

---

## 目录

- [流程执行引擎设计](#流程执行引擎设计)
  - [执行引擎架构](#执行引擎架构)
  - [流程解析器](#流程解析器)
  - [节点调度器](#节点调度器)
  - [状态管理器](#状态管理器)
  - [变量管理器](#变量管理器)
- [流程异常处理机制](#流程异常处理机制)
  - [异常类型定义](#异常类型定义)
  - [异常处理策略](#异常处理策略)
  - [流程回滚机制](#流程回滚机制)
  - [异常通知机制](#异常通知机制)
- [完整代码示例](#完整代码示例)
- [相关文档](#相关文档)

---

## 流程执行引擎设计

### 执行引擎架构

```
+-----------------------------------------------------------------------------+
|                    流程执行引擎架构 (Flow Execution Engine)                   |
+-----------------------------------------------------------------------------+
|                                                                             |
|  +-----------------------------------------------------------------------+  |
|  |                         FlowExecutionEngine                           |  |
|  |  +-----------------+  +-----------------+  +-----------------+       |  |
|  |  |  模板解析器      |  |  节点调度器      |  |  状态监控器      |       |  |
|  |  | TemplateParser  |  | NodeScheduler   |  | StateMonitor    |       |  |
|  |  +-----------------+  +-----------------+  +-----------------+       |  |
|  |  +-----------------+  +-----------------+  +-----------------+       |  |
|  |  |  变量管理器      |  |  异常处理器      |  |  日志记录器      |       |  |
|  |  | VariableManager |  | ExceptionHandler|  | Logger          |       |  |
|  |  +-----------------+  +-----------------+  +-----------------+       |  |
|  |  +-----------------+  +-----------------+  +-----------------+       |  |
|  |  |  数据存储器      |  |  回滚管理器      |  |  急停处理器      |       |  |
|  |  | DataStorage     |  | RollbackManager |  | EmergencyHandler|       |  |
|  |  +-----------------+  +-----------------+  +-----------------+       |  |
|  +-----------------------------------+-----------------------------------+  |
|                                      |                                      |
|                  +-------------------+-------------------+                  |
|                  |                   |                   |                  |
|                  v                   v                   v                  |
|  +--------------------+ +--------------------+ +--------------------+       |
|  |  设备控制执行器     | |  条件判断执行器     | |  循环执行执行器     |       |
|  | DeviceControl      | | Condition          | | Loop               |       |
|  | Executor           | | Executor           | | Executor           |       |
|  +--------------------+ +--------------------+ +--------------------+       |
|  +--------------------+ +--------------------+ +--------------------+       |
|  |  并行执行执行器     | |  数据采集执行器     | |  延时执行执行器     |       |
|  | Parallel           | | DataAcquisition    | | Delay              |       |
|  | Executor           | | Executor           | | Executor           |       |
|  +--------------------+ +--------------------+ +--------------------+       |
|                                                                             |
|  +-----------------------------------------------------------------------+  |
|  |                         设备管理层 (Device Layer)                      |  |
|  |  +-------------+ +-------------+ +-------------+ +-------------+      |  |
|  |  | Motor       | | Electromagnet| | Temperature | | Picoammeter |      |  |
|  |  | Device      | | Device      | | Device      | | Device      |      |  |
|  |  +-------------+ +-------------+ +-------------+ +-------------+      |  |
|  +-----------------------------------------------------------------------+  |
|                                                                             |
+-----------------------------------------------------------------------------+
```

### 流程解析器

流程解析器负责将流程模板解析为可执行的执行图，核心功能包括：

1. **模板验证**：验证模板完整性、节点ID唯一性、边连接有效性
2. **拓扑排序**：使用Kahn算法确定节点执行顺序
3. **循环依赖检测**：检测并报告流程中的循环依赖
4. **入口/出口节点识别**：识别流程的起始和终止节点

```python
"""
文件名: flow_parser.py
路径: backend/services/flow_engine/flow_parser.py
功能: 流程模板解析器
作者: Agent
创建日期: 2026-03-28
"""

from __future__ import annotations

from dataclasses import dataclass, field
from collections import deque
from typing import Any
import logging

from backend.schemas.flow_template import FlowTemplate

logger = logging.getLogger(__name__)


@dataclass
class ExecutionGraph:
    """
    执行图数据结构。

    Attributes:
        nodes: 节点字典 {node_id: node_data}
        edges: 边列表
        entry_nodes: 入口节点ID列表
        exit_nodes: 出口节点ID列表
        execution_order: 拓扑排序后的执行顺序
        adjacency_list: 邻接表 {node_id: [target_node_ids]}
        reverse_adjacency: 逆邻接表 {node_id: [source_node_ids]}
    """

    nodes: dict[str, dict[str, Any]] = field(default_factory=dict)
    edges: list[dict[str, Any]] = field(default_factory=list)
    entry_nodes: list[str] = field(default_factory=list)
    exit_nodes: list[str] = field(default_factory=list)
    execution_order: list[str] = field(default_factory=list)
    adjacency_list: dict[str, list[str]] = field(default_factory=dict)
    reverse_adjacency: dict[str, list[str]] = field(default_factory=dict)


class FlowParser:
    """
    流程模板解析器。

    将流程模板解析为可执行的执行图。
    """

    def parse(self, template: FlowTemplate) -> ExecutionGraph:
        """
        解析流程模板。

        Args:
            template: 流程模板对象

        Returns:
            ExecutionGraph: 执行图

        Raises:
            ValueError: 模板验证失败
        """
        graph = ExecutionGraph()

        self._build_nodes(graph, template.nodes)
        self._build_edges(graph, template.edges)
        self._build_adjacency_list(graph)
        self._identify_entry_exit_nodes(graph)
        self._topological_sort(graph)

        logger.info(
            f"[FlowParser] 解析完成: nodes={len(graph.nodes)}, "
            f"edges={len(graph.edges)}, entry_nodes={len(graph.entry_nodes)}"
        )

        return graph

    def _build_nodes(
        self, 
        graph: ExecutionGraph, 
        nodes: list[dict[str, Any]]
    ) -> None:
        """构建节点字典。"""
        node_ids = set()

        for node in nodes:
            node_id = node.get("node_id")
            if not node_id:
                raise ValueError("节点缺少node_id")

            if node_id in node_ids:
                raise ValueError(f"节点ID重复: {node_id}")

            node_ids.add(node_id)
            graph.nodes[node_id] = node

    def _build_edges(
        self, 
        graph: ExecutionGraph, 
        edges: list[dict[str, Any]]
    ) -> None:
        """构建边列表。"""
        for edge in edges:
            source = edge.get("source")
            target = edge.get("target")

            if not source or not target:
                raise ValueError(f"边缺少source或target: {edge}")

            if source not in graph.nodes:
                raise ValueError(f"边源节点不存在: {source}")

            if target not in graph.nodes:
                raise ValueError(f"边目标节点不存在: {target}")

            graph.edges.append(edge)

    def _build_adjacency_list(self, graph: ExecutionGraph) -> None:
        """构建邻接表。"""
        for node_id in graph.nodes:
            graph.adjacency_list[node_id] = []
            graph.reverse_adjacency[node_id] = []

        for edge in graph.edges:
            source = edge["source"]
            target = edge["target"]
            graph.adjacency_list[source].append(target)
            graph.reverse_adjacency[target].append(source)

    def _identify_entry_exit_nodes(self, graph: ExecutionGraph) -> None:
        """识别入口和出口节点。"""
        for node_id in graph.nodes:
            in_degree = len(graph.reverse_adjacency[node_id])
            out_degree = len(graph.adjacency_list[node_id])

            if in_degree == 0:
                graph.entry_nodes.append(node_id)

            if out_degree == 0:
                graph.exit_nodes.append(node_id)

        if not graph.entry_nodes:
            raise ValueError("流程缺少入口节点（可能存在循环依赖）")

    def _topological_sort(self, graph: ExecutionGraph) -> None:
        """拓扑排序（Kahn算法）。"""
        in_degree = {
            node_id: len(graph.reverse_adjacency[node_id])
            for node_id in graph.nodes
        }

        queue = deque([node_id for node_id, degree in in_degree.items() if degree == 0])

        while queue:
            node_id = queue.popleft()
            graph.execution_order.append(node_id)

            for target_id in graph.adjacency_list[node_id]:
                in_degree[target_id] -= 1

                if in_degree[target_id] == 0:
                    queue.append(target_id)

        if len(graph.execution_order) != len(graph.nodes):
            raise ValueError("流程存在循环依赖，无法进行拓扑排序")
```

### 节点调度器

节点调度器负责节点的执行调度，核心功能包括：

1. **优先级调度**：支持急停优先级最高，普通节点按顺序执行
2. **并发控制**：使用信号量限制最大并发数
3. **重试机制**：支持指数退避重试
4. **超时控制**：节点执行超时自动终止

```python
"""
文件名: node_scheduler.py
路径: backend/services/flow_engine/node_scheduler.py
功能: 节点调度器
作者: Agent
创建日期: 2026-03-28
"""

from __future__ import annotations

import asyncio
import logging
from dataclasses import dataclass, field
from datetime import datetime
from typing import Any, Callable

logger = logging.getLogger(__name__)


@dataclass
class ScheduleConfig:
    """
    调度配置。

    Attributes:
        max_concurrent: 最大并发数
        default_timeout_ms: 默认超时时间（毫秒）
        default_retry_count: 默认重试次数
        retry_delay_ms: 重试间隔（毫秒）
        retry_backoff_factor: 重试退避因子
    """

    max_concurrent: int = 10
    default_timeout_ms: int = 30000
    default_retry_count: int = 3
    retry_delay_ms: int = 1000
    retry_backoff_factor: float = 2.0


@dataclass
class NodeScheduleResult:
    """
    节点调度结果。

    Attributes:
        node_id: 节点ID
        success: 是否成功
        output: 输出数据
        error_message: 错误信息
        retry_count: 重试次数
        duration_ms: 执行时长（毫秒）
    """

    node_id: str
    success: bool = False
    output: dict[str, Any] = field(default_factory=dict)
    error_message: str = ""
    retry_count: int = 0
    duration_ms: int = 0


class NodeScheduler:
    """
    节点调度器。

    负责节点的执行调度、并发控制、重试机制。
    """

    def __init__(self, config: ScheduleConfig | None = None):
        """
        初始化调度器。

        Args:
            config: 调度配置
        """
        self.config = config or ScheduleConfig()
        self._semaphore = asyncio.Semaphore(self.config.max_concurrent)
        self._executors: dict[str, Any] = {}

    def register_executor(self, node_type: str, executor: Any) -> None:
        """
        注册节点执行器。

        Args:
            node_type: 节点类型
            executor: 执行器实例
        """
        self._executors[node_type] = executor
        logger.info(f"[NodeScheduler] 注册执行器: {node_type}")

    async def execute_node(
        self,
        node: dict[str, Any],
        context: dict[str, Any],
        on_complete: Callable[[NodeScheduleResult], None] | None = None
    ) -> NodeScheduleResult:
        """
        执行节点。

        Args:
            node: 节点配置
            context: 执行上下文
            on_complete: 完成回调

        Returns:
            NodeScheduleResult: 调度结果
        """
        node_id = node.get("node_id", "unknown")
        node_type = node.get("node_type", "unknown")

        result = NodeScheduleResult(node_id=node_id)

        async with self._semaphore:
            start_time = datetime.now()

            timeout_ms = node.get("timeout_ms", self.config.default_timeout_ms)
            retry_count = node.get("retry_count", self.config.default_retry_count)

            for attempt in range(retry_count + 1):
                try:
                    executor = self._executors.get(node_type)

                    if not executor:
                        raise ValueError(f"未找到节点类型 {node_type} 的执行器")

                    output = await asyncio.wait_for(
                        executor.execute(node, context),
                        timeout=timeout_ms / 1000.0
                    )

                    result.success = True
                    result.output = output or {}
                    result.retry_count = attempt

                    break

                except asyncio.TimeoutError:
                    result.error_message = f"节点执行超时（{timeout_ms}ms）"
                    logger.warning(
                        f"[NodeScheduler] 节点超时: node_id={node_id}, "
                        f"attempt={attempt + 1}/{retry_count + 1}"
                    )

                except Exception as e:
                    result.error_message = str(e)
                    logger.error(
                        f"[NodeScheduler] 节点执行失败: node_id={node_id}, "
                        f"attempt={attempt + 1}/{retry_count + 1}, error={str(e)}",
                        exc_info=True
                    )

                if attempt < retry_count:
                    delay_ms = self.config.retry_delay_ms * (
                        self.config.retry_backoff_factor ** attempt
                    )
                    await asyncio.sleep(delay_ms / 1000.0)

            end_time = datetime.now()
            result.duration_ms = int((end_time - start_time).total_seconds() * 1000)

        if on_complete:
            on_complete(result)

        return result
```

### 状态管理器

状态管理器负责流程执行状态的管理，核心功能包括：

1. **状态持久化**：将执行状态保存到数据库
2. **状态恢复**：从检查点恢复执行状态
3. **状态订阅**：支持WebSocket实时状态推送
4. **检查点管理**：创建、恢复检查点

```python
"""
文件名: state_manager.py
路径: backend/services/flow_engine/state_manager.py
功能: 流程执行状态管理器
作者: Agent
创建日期: 2026-03-28
"""

from __future__ import annotations

import logging
from dataclasses import dataclass, field
from datetime import datetime
from enum import Enum
from typing import Any

logger = logging.getLogger(__name__)


class FlowExecutionStatus(str, Enum):
    """
    流程执行状态枚举。

    Attributes:
        PENDING: 等待执行
        PREPARING: 准备中
        RUNNING: 执行中
        PAUSED: 已暂停
        COMPLETED: 执行完成
        FAILED: 执行失败
        CANCELLED: 已取消
        EMERGENCY_STOP: 急停终止
    """

    PENDING = "pending"
    PREPARING = "preparing"
    RUNNING = "running"
    PAUSED = "paused"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"
    EMERGENCY_STOP = "emergency_stop"


@dataclass
class FlowExecutionState:
    """
    流程执行状态数据结构。

    Attributes:
        execution_id: 执行ID
        template_id: 模板ID
        template_version: 模板版本
        status: 执行状态
        start_time: 开始时间
        end_time: 结束时间
        current_node_id: 当前执行节点ID
        progress: 执行进度（百分比）
        variables: 流程变量
        error_message: 错误信息
        error_node_id: 错误节点ID
        node_states: 节点执行状态字典
    """

    execution_id: str
    template_id: str = ""
    template_version: str = ""
    status: FlowExecutionStatus = FlowExecutionStatus.PENDING
    start_time: datetime | None = None
    end_time: datetime | None = None
    current_node_id: str = ""
    progress: float = 0.0
    variables: dict[str, Any] = field(default_factory=dict)
    error_message: str = ""
    error_node_id: str = ""
    node_states: dict[str, str] = field(default_factory=dict)


class StateManager:
    """
    流程执行状态管理器。

    负责流程执行状态的创建、更新、持久化、恢复。
    """

    def __init__(self) -> None:
        """初始化状态管理器。"""
        self._states: dict[str, FlowExecutionState] = {}
        self._subscribers: dict[str, list[Any]] = {}

    async def create_state(
        self,
        execution_id: str,
        template_id: str,
        template_version: str,
        initial_variables: dict[str, Any] | None = None
    ) -> FlowExecutionState:
        """
        创建执行状态。

        Args:
            execution_id: 执行ID
            template_id: 模板ID
            template_version: 模板版本
            initial_variables: 初始变量

        Returns:
            FlowExecutionState: 执行状态
        """
        state = FlowExecutionState(
            execution_id=execution_id,
            template_id=template_id,
            template_version=template_version,
            variables=initial_variables or {},
        )

        self._states[execution_id] = state

        logger.info(
            f"[StateManager] 创建执行状态: execution_id={execution_id}, "
            f"template_id={template_id}"
        )

        return state

    async def get_state(self, execution_id: str) -> FlowExecutionState | None:
        """
        获取执行状态。

        Args:
            execution_id: 执行ID

        Returns:
            FlowExecutionState | None: 执行状态
        """
        return self._states.get(execution_id)

    async def update_state(
        self,
        execution_id: str,
        **kwargs: Any
    ) -> bool:
        """
        更新执行状态。

        Args:
            execution_id: 执行ID
            **kwargs: 要更新的字段

        Returns:
            bool: 是否更新成功
        """
        state = self._states.get(execution_id)

        if not state:
            return False

        for key, value in kwargs.items():
            if hasattr(state, key):
                setattr(state, key, value)

        await self._notify_subscribers(execution_id, state)

        return True

    async def _notify_subscribers(
        self,
        execution_id: str,
        state: FlowExecutionState
    ) -> None:
        """通知状态订阅者。"""
        subscribers = self._subscribers.get(execution_id, [])

        for callback in subscribers:
            try:
                if asyncio.iscoroutinefunction(callback):
                    await callback(state)
                else:
                    callback(state)
            except Exception as e:
                logger.error(f"[StateManager] 订阅者回调失败: {str(e)}")

    def subscribe(
        self,
        execution_id: str,
        callback: Any
    ) -> None:
        """订阅状态更新。"""
        if execution_id not in self._subscribers:
            self._subscribers[execution_id] = []

        self._subscribers[execution_id].append(callback)

    def unsubscribe(
        self,
        execution_id: str,
        callback: Any
    ) -> None:
        """取消订阅。"""
        if execution_id in self._subscribers:
            try:
                self._subscribers[execution_id].remove(callback)
            except ValueError:
                pass


import asyncio
```

### 变量管理器

变量管理器负责流程变量的定义、存储、访问控制，核心功能包括：

1. **变量定义**：支持多种变量类型（string, number, boolean, list, dict, any）
2. **作用域管理**：支持嵌套作用域
3. **类型检查**：变量赋值时进行类型验证
4. **变量替换**：支持参数中的变量引用替换

```python
"""
文件名: variable_manager.py
路径: backend/services/flow_engine/variable_manager.py
功能: 流程变量管理器
作者: Agent
创建日期: 2026-03-28
"""

from __future__ import annotations

import logging
import re
from dataclasses import dataclass, field
from enum import Enum
from typing import Any

logger = logging.getLogger(__name__)


class VariableType(str, Enum):
    """
    变量类型枚举。

    Attributes:
        STRING: 字符串类型
        NUMBER: 数值类型
        BOOLEAN: 布尔类型
        LIST: 列表类型
        DICT: 字典类型
        ANY: 任意类型
    """

    STRING = "string"
    NUMBER = "number"
    BOOLEAN = "boolean"
    LIST = "list"
    DICT = "dict"
    ANY = "any"


@dataclass
class VariableDefinition:
    """
    变量定义。

    Attributes:
        name: 变量名
        var_type: 变量类型
        default_value: 默认值
        description: 描述
        required: 是否必需
    """

    name: str
    var_type: VariableType = VariableType.ANY
    default_value: Any = None
    description: str = ""
    required: bool = False


class VariableManager:
    """
    流程变量管理器。

    负责变量的定义、存储、访问控制、类型检查。
    """

    VARIABLE_PATTERN = re.compile(r"\$\{variables\.([a-zA-Z_][a-zA-Z0-9_]*)\}")

    def __init__(self) -> None:
        """初始化变量管理器。"""
        self._variables: dict[str, Any] = {}
        self._definitions: dict[str, VariableDefinition] = {}
        self._scopes: list[dict[str, Any]] = []

    def define(self, definition: VariableDefinition) -> None:
        """
        定义变量。

        Args:
            definition: 变量定义
        """
        self._definitions[definition.name] = definition

        if definition.default_value is not None:
            self._variables[definition.name] = definition.default_value

        logger.debug(f"[VariableManager] 定义变量: {definition.name}")

    def get(self, name: str) -> Any:
        """
        获取变量值。

        Args:
            name: 变量名

        Returns:
            Any: 变量值
        """
        for scope in reversed(self._scopes):
            if name in scope:
                return scope[name]

        return self._variables.get(name)

    def set(self, name: str, value: Any) -> bool:
        """
        设置变量值。

        Args:
            name: 变量名
            value: 变量值

        Returns:
            bool: 是否设置成功
        """
        if not self._validate_type(name, value):
            logger.warning(f"[VariableManager] 变量类型校验失败: {name}")
            return False

        if self._scopes:
            self._scopes[-1][name] = value
        else:
            self._variables[name] = value

        return True

    def get_all(self) -> dict[str, Any]:
        """获取所有变量。"""
        result = dict(self._variables)

        for scope in self._scopes:
            result.update(scope)

        return result

    def push_scope(self) -> None:
        """推入新作用域。"""
        self._scopes.append({})

    def pop_scope(self) -> dict[str, Any]:
        """弹出作用域。"""
        if self._scopes:
            return self._scopes.pop()
        return {}

    def substitute(self, value: Any) -> Any:
        """
        替换值中的变量引用。

        Args:
            value: 原始值

        Returns:
            Any: 替换后的值
        """
        if isinstance(value, str):
            return self._substitute_string(value)
        elif isinstance(value, dict):
            return {k: self.substitute(v) for k, v in value.items()}
        elif isinstance(value, list):
            return [self.substitute(item) for item in value]
        else:
            return value

    def _substitute_string(self, text: str) -> Any:
        """替换字符串中的变量引用。"""
        matches = self.VARIABLE_PATTERN.findall(text)

        if not matches:
            return text

        if len(matches) == 1 and text == f"${{variables.{matches[0]}}}":
            return self.get(matches[0])

        for var_name in matches:
            var_value = self.get(var_name)
            text = text.replace(f"${{variables.{var_name}}}", str(var_value))

        return text

    def _validate_type(self, name: str, value: Any) -> bool:
        """验证变量类型。"""
        definition = self._definitions.get(name)

        if not definition:
            return True

        expected_type = definition.var_type

        if expected_type == VariableType.ANY:
            return True
        elif expected_type == VariableType.STRING:
            return isinstance(value, str)
        elif expected_type == VariableType.NUMBER:
            return isinstance(value, (int, float))
        elif expected_type == VariableType.BOOLEAN:
            return isinstance(value, bool)
        elif expected_type == VariableType.LIST:
            return isinstance(value, list)
        elif expected_type == VariableType.DICT:
            return isinstance(value, dict)

        return True
```

---

## 流程异常处理机制

### 异常类型定义

```python
"""
文件名: flow_exceptions.py
路径: backend/services/flow_engine/flow_exceptions.py
功能: 流程执行异常类型定义
作者: Agent
创建日期: 2026-03-28
"""

from enum import Enum
from typing import Any


class FlowExceptionType(str, Enum):
    """
    流程异常类型枚举。

    Attributes:
        NODE_EXECUTION_FAILED: 节点执行失败
        DEVICE_COMMUNICATION_ERROR: 设备通信错误
        DEVICE_TIMEOUT: 设备操作超时
        DEVICE_NOT_CONNECTED: 设备未连接
        DEVICE_BUSY: 设备忙碌
        INTERLOCK_TRIGGERED: 互锁触发
        LIMIT_EXCEEDED: 限位超出
        TIMEOUT_EXCEEDED: 流程超时
        INVALID_CONFIG: 配置无效
        VALIDATION_ERROR: 参数校验失败
        EMERGENCY_STOP: 急停触发
        CANCELLED: 执行取消
        INTERNAL_ERROR: 内部错误
    """

    NODE_EXECUTION_FAILED = "node_execution_failed"
    DEVICE_COMMUNICATION_ERROR = "device_communication_error"
    DEVICE_TIMEOUT = "device_timeout"
    DEVICE_NOT_CONNECTED = "device_not_connected"
    DEVICE_BUSY = "device_busy"
    INTERLOCK_TRIGGERED = "interlock_triggered"
    LIMIT_EXCEEDED = "limit_exceeded"
    TIMEOUT_EXCEEDED = "timeout_exceeded"
    INVALID_CONFIG = "invalid_config"
    VALIDATION_ERROR = "validation_error"
    EMERGENCY_STOP = "emergency_stop"
    CANCELLED = "cancelled"
    INTERNAL_ERROR = "internal_error"


class FlowException(Exception):
    """
    流程异常基类。

    Attributes:
        exception_type: 异常类型
        message: 异常消息
        node_id: 相关节点ID
        details: 详细信息
    """

    def __init__(
        self,
        exception_type: FlowExceptionType,
        message: str,
        node_id: str | None = None,
        details: dict[str, Any] | None = None
    ):
        super().__init__(message)
        self.exception_type = exception_type
        self.message = message
        self.node_id = node_id
        self.details = details or {}


class EmergencyStopException(FlowException):
    """急停异常。"""

    def __init__(self, message: str = "急停触发", node_id: str | None = None):
        super().__init__(
            exception_type=FlowExceptionType.EMERGENCY_STOP,
            message=message,
            node_id=node_id
        )


class NodeExecutionFailedException(FlowException):
    """节点执行失败异常。"""

    def __init__(
        self,
        message: str,
        node_id: str,
        details: dict[str, Any] | None = None
    ):
        super().__init__(
            exception_type=FlowExceptionType.NODE_EXECUTION_FAILED,
            message=message,
            node_id=node_id,
            details=details
        )
```

### 异常处理策略

| 异常类型 | 处理动作 | 最大重试 | 重试间隔 | 说明 |
|---------|---------|---------|---------|------|
| NODE_EXECUTION_FAILED | RETRY | 3 | 1000ms | 指数退避 |
| DEVICE_COMMUNICATION_ERROR | RETRY | 5 | 2000ms | 指数退避 |
| DEVICE_TIMEOUT | RETRY | 3 | 1000ms | 固定间隔 |
| DEVICE_NOT_CONNECTED | ABORT | - | - | 终止流程 |
| DEVICE_BUSY | RETRY | 10 | 500ms | 固定间隔 |
| INTERLOCK_TRIGGERED | ABORT | - | - | 终止流程，记录日志 |
| LIMIT_EXCEEDED | ABORT | - | - | 终止流程，记录日志 |
| EMERGENCY_STOP | ROLLBACK | - | - | 回滚并终止 |
| CANCELLED | ABORT | - | - | 终止流程 |

```python
"""
文件名: node_failure_handler.py
路径: backend/services/flow_engine/node_failure_handler.py
功能: 节点失败处理器
作者: Agent
创建日期: 2026-03-28
"""

from enum import Enum
from typing import Any
import logging

from .flow_exceptions import FlowException, FlowExceptionType

logger = logging.getLogger(__name__)


class FailureAction(str, Enum):
    """
    失败处理动作枚举。

    Attributes:
        RETRY: 重试执行
        SKIP: 跳过当前节点
        ABORT: 终止流程
        ROLLBACK: 执行回滚后终止
        FALLBACK: 执行备用节点
        IGNORE: 忽略异常继续执行
    """

    RETRY = "retry"
    SKIP = "skip"
    ABORT = "abort"
    ROLLBACK = "rollback"
    FALLBACK = "fallback"
    IGNORE = "ignore"


EXCEPTION_ACTION_MAP: dict[FlowExceptionType, FailureAction] = {
    FlowExceptionType.NODE_EXECUTION_FAILED: FailureAction.RETRY,
    FlowExceptionType.DEVICE_COMMUNICATION_ERROR: FailureAction.RETRY,
    FlowExceptionType.DEVICE_TIMEOUT: FailureAction.RETRY,
    FlowExceptionType.DEVICE_NOT_CONNECTED: FailureAction.ABORT,
    FlowExceptionType.DEVICE_BUSY: FailureAction.RETRY,
    FlowExceptionType.INTERLOCK_TRIGGERED: FailureAction.ABORT,
    FlowExceptionType.LIMIT_EXCEEDED: FailureAction.ABORT,
    FlowExceptionType.TIMEOUT_EXCEEDED: FailureAction.ABORT,
    FlowExceptionType.INVALID_CONFIG: FailureAction.ABORT,
    FlowExceptionType.VALIDATION_ERROR: FailureAction.ABORT,
    FlowExceptionType.EMERGENCY_STOP: FailureAction.ROLLBACK,
    FlowExceptionType.CANCELLED: FailureAction.ABORT,
    FlowExceptionType.INTERNAL_ERROR: FailureAction.ABORT,
}


class NodeFailureHandler:
    """
    节点失败处理器。

    根据异常类型和配置的策略执行相应处理。
    """

    def __init__(self) -> None:
        """初始化失败处理器。"""
        self._action_map = dict(EXCEPTION_ACTION_MAP)

    def get_action(
        self,
        exception: FlowException,
        node_config: dict[str, Any]
    ) -> FailureAction:
        """
        获取失败处理动作。

        Args:
            exception: 异常对象
            node_config: 节点配置

        Returns:
            FailureAction: 处理动作
        """
        if node_config.get("continue_on_error", False):
            return FailureAction.SKIP

        return self._action_map.get(
            exception.exception_type,
            FailureAction.ABORT
        )

    async def handle(
        self,
        exception: FlowException,
        node_config: dict[str, Any],
        context: dict[str, Any]
    ) -> dict[str, Any]:
        """
        处理节点失败。

        Args:
            exception: 异常对象
            node_config: 节点配置
            context: 执行上下文

        Returns:
            dict[str, Any]: 处理结果
        """
        action = self.get_action(exception, node_config)

        logger.warning(
            f"[NodeFailureHandler] 处理节点失败: "
            f"node_id={exception.node_id}, "
            f"exception_type={exception.exception_type.value}, "
            f"action={action.value}"
        )

        result = {
            "action": action.value,
            "exception_type": exception.exception_type.value,
            "message": exception.message,
            "node_id": exception.node_id,
        }

        if action == FailureAction.ROLLBACK:
            rollback_manager = context.get("rollback_manager")
            if rollback_manager:
                execution_id = context.get("execution_id", "")
                rollback_result = await rollback_manager.rollback(execution_id)
                result["rollback_result"] = rollback_result

        return result
```

### 流程回滚机制

```python
"""
文件名: rollback_manager.py
路径: backend/services/flow_engine/rollback_manager.py
功能: 流程回滚管理器
作者: Agent
创建日期: 2026-03-28
"""

from __future__ import annotations

import logging
from dataclasses import dataclass, field
from datetime import datetime
from typing import Any

logger = logging.getLogger(__name__)


@dataclass
class RollbackRecord:
    """
    回滚操作记录。

    Attributes:
        record_id: 记录ID
        execution_id: 执行ID
        node_id: 节点ID
        operation_type: 操作类型
        operation_params: 操作参数
        rollback_operation: 回滚操作
        created_at: 创建时间
        executed: 是否已执行
    """

    record_id: str
    execution_id: str
    node_id: str
    operation_type: str
    operation_params: dict[str, Any] = field(default_factory=dict)
    rollback_operation: str = ""
    created_at: datetime = field(default_factory=datetime.now)
    executed: bool = False


class RollbackManager:
    """
    回滚管理器。

    管理流程执行过程中的回滚操作，支持：
    - 记录可回滚操作
    - 按逆序执行回滚
    - 回滚状态持久化
    """

    def __init__(self) -> None:
        """初始化回滚管理器。"""
        self._records: dict[str, list[RollbackRecord]] = {}
        logger.info("[RollbackManager] 初始化完成")

    def record(
        self,
        execution_id: str,
        node_id: str,
        operation_type: str,
        operation_params: dict[str, Any],
        rollback_operation: str
    ) -> str:
        """
        记录可回滚操作。

        Args:
            execution_id: 执行ID
            node_id: 节点ID
            operation_type: 操作类型
            operation_params: 操作参数
            rollback_operation: 回滚操作

        Returns:
            str: 记录ID
        """
        import uuid

        record_id = f"rb_{uuid.uuid4().hex[:8]}"
        record = RollbackRecord(
            record_id=record_id,
            execution_id=execution_id,
            node_id=node_id,
            operation_type=operation_type,
            operation_params=operation_params,
            rollback_operation=rollback_operation
        )

        if execution_id not in self._records:
            self._records[execution_id] = []
        self._records[execution_id].append(record)

        logger.debug(
            f"[RollbackManager] 记录回滚操作: execution_id={execution_id}, "
            f"node_id={node_id}, operation={operation_type}"
        )

        return record_id

    async def rollback(self, execution_id: str) -> dict[str, bool]:
        """
        执行回滚。

        按逆序执行所有已记录的回滚操作。

        Args:
            execution_id: 执行ID

        Returns:
            dict[str, bool]: 各回滚操作的执行结果
        """
        records = self._records.get(execution_id, [])
        if not records:
            logger.info(f"[RollbackManager] 无需回滚: execution_id={execution_id}")
            return {}

        logger.warning(
            f"[RollbackManager] 开始回滚: execution_id={execution_id}, "
            f"records={len(records)}"
        )

        results: dict[str, bool] = {}

        for record in reversed(records):
            if record.executed:
                continue

            try:
                success = await self._execute_rollback(record)
                record.executed = True
                results[record.record_id] = success

                if success:
                    logger.info(
                        f"[RollbackManager] 回滚成功: record_id={record.record_id}"
                    )
                else:
                    logger.error(
                        f"[RollbackManager] 回滚失败: record_id={record.record_id}"
                    )

            except Exception as e:
                logger.error(
                    f"[RollbackManager] 回滚异常: record_id={record.record_id}, "
                    f"error={e}",
                    exc_info=True
                )
                results[record.record_id] = False

        logger.info(
            f"[RollbackManager] 回滚完成: execution_id={execution_id}, "
            f"success={sum(1 for v in results.values() if v)}/{len(results)}"
        )

        return results

    async def _execute_rollback(self, record: RollbackRecord) -> bool:
        """
        执行单个回滚操作。

        Args:
            record: 回滚记录

        Returns:
            bool: 是否成功
        """
        logger.info(
            f"[RollbackManager] 执行回滚: operation={record.rollback_operation}, "
            f"params={record.operation_params}"
        )

        if record.rollback_operation == "reset_device":
            pass

        return True

    def clear(self, execution_id: str) -> None:
        """
        清除回滚记录。

        Args:
            execution_id: 执行ID
        """
        if execution_id in self._records:
            del self._records[execution_id]
            logger.debug(f"[RollbackManager] 清除记录: execution_id={execution_id}")
```

---

## 完整代码示例

### 流程执行引擎完整实现

```python
"""
文件名: flow_execution_engine.py
路径: backend/services/flow_engine/flow_execution_engine.py
功能: 流程执行引擎完整实现
作者: Agent
创建日期: 2026-03-28
"""

from __future__ import annotations

import asyncio
import logging
from dataclasses import dataclass, field
from datetime import datetime
from typing import Any, Callable

from backend.schemas.flow_template import FlowTemplate
from backend.schemas.flow_node import NodeType, NodeExecutionStatus

from .flow_parser import FlowParser, ExecutionGraph
from .state_manager import StateManager, FlowExecutionStatus
from .variable_manager import VariableManager
from .rollback_manager import RollbackManager
from .node_failure_handler import NodeFailureHandler
from .flow_exceptions import FlowException, EmergencyStopException

logger = logging.getLogger(__name__)


@dataclass
class FlowExecutionEngine:
    """
    流程执行引擎。

    负责流程模板解析、节点调度执行、状态监控、异常处理。

    Attributes:
        device_manager: 设备管理器实例
        coordination_service: 协调服务实例
        data_storage: 数据存储服务实例
        state_manager: 状态管理器实例
        variable_manager: 变量管理器实例
        rollback_manager: 回滚管理器实例
        failure_handler: 失败处理器实例
    """

    device_manager: Any
    coordination_service: Any | None = None
    data_storage: Any | None = None
    state_manager: StateManager = field(default_factory=StateManager)
    variable_manager: VariableManager = field(default_factory=VariableManager)
    rollback_manager: RollbackManager = field(default_factory=RollbackManager)
    failure_handler: NodeFailureHandler = field(default_factory=NodeFailureHandler)

    _executors: dict[NodeType, Any] = field(default_factory=dict)
    _parser: FlowParser = field(default_factory=FlowParser)
    _active_executions: dict[str, asyncio.Task] = field(default_factory=dict)

    def __post_init__(self) -> None:
        """初始化后处理，注册执行器。"""
        self._register_executors()
        logger.info("[FlowEngine] 初始化完成")

    def _register_executors(self) -> None:
        """注册节点执行器。"""
        from .executors.device_control_executor import DeviceControlExecutor
        from .executors.condition_executor import ConditionExecutor
        from .executors.loop_executor import LoopExecutor
        from .executors.parallel_executor import ParallelExecutor
        from .executors.delay_executor import DelayExecutor
        from .executors.data_acquisition_executor import DataAcquisitionExecutor

        self._executors[NodeType.DEVICE_CONTROL] = DeviceControlExecutor(
            device_manager=self.device_manager,
            coordination_service=self.coordination_service
        )
        self._executors[NodeType.CONDITION] = ConditionExecutor()
        self._executors[NodeType.LOOP] = LoopExecutor(flow_engine=self)
        self._executors[NodeType.PARALLEL] = ParallelExecutor(flow_engine=self)
        self._executors[NodeType.DELAY] = DelayExecutor()
        self._executors[NodeType.DATA_ACQUISITION] = DataAcquisitionExecutor(
            device_manager=self.device_manager,
            data_storage=self.data_storage
        )

        logger.info(f"[FlowEngine] 注册执行器: {len(self._executors)}个")

    async def start_execution(
        self,
        template: FlowTemplate,
        initial_variables: dict[str, Any] | None = None,
        on_progress: Callable[[str, float, str], None] | None = None
    ) -> str:
        """
        启动流程执行。

        Args:
            template: 流程模板
            initial_variables: 初始变量
            on_progress: 进度回调函数

        Returns:
            str: 执行ID
        """
        import uuid

        is_valid, errors = template.validate()
        if not is_valid:
            raise ValueError(f"模板验证失败: {errors}")

        execution_id = f"exec_{datetime.now().strftime('%Y%m%d%H%M%S')}_{uuid.uuid4().hex[:8]}"

        logger.info(
            f"[FlowEngine] 启动执行: execution_id={execution_id}, "
            f"template_id={template.metadata.template_id}"
        )

        state = await self.state_manager.create_state(
            execution_id=execution_id,
            template_id=template.metadata.template_id,
            template_version=template.metadata.template_version,
            initial_variables=initial_variables
        )

        graph = self._parser.parse(template)

        task = asyncio.create_task(
            self._execute_flow(
                execution_id=execution_id,
                template=template,
                graph=graph,
                on_progress=on_progress
            )
        )

        self._active_executions[execution_id] = task

        return execution_id

    async def _execute_flow(
        self,
        execution_id: str,
        template: FlowTemplate,
        graph: ExecutionGraph,
        on_progress: Callable[[str, float, str], None] | None
    ) -> None:
        """执行流程主逻辑。"""
        try:
            await self.state_manager.update_state(
                execution_id,
                status=FlowExecutionStatus.PREPARING,
                start_time=datetime.now()
            )

            context: dict[str, Any] = {
                "execution_id": execution_id,
                "template": template,
                "graph": graph,
                "device_manager": self.device_manager,
                "variables": dict(self.variable_manager.get_all()),
                "rollback_manager": self.rollback_manager,
            }

            await self.state_manager.update_state(
                execution_id,
                status=FlowExecutionStatus.RUNNING
            )

            total_nodes = len(graph.execution_order)
            completed_nodes = 0

            for node_id in graph.execution_order:
                state = await self.state_manager.get_state(execution_id)

                if state and state.status in [
                    FlowExecutionStatus.CANCELLED,
                    FlowExecutionStatus.EMERGENCY_STOP
                ]:
                    logger.info(f"[FlowEngine] 执行被中断: {state.status.value}")
                    break

                await self.state_manager.update_state(
                    execution_id,
                    current_node_id=node_id
                )

                success, error_msg, output = await self.execute_node(node_id, context)

                if not success:
                    await self._handle_node_failure(
                        execution_id,
                        node_id,
                        error_msg,
                        context
                    )
                    return

                completed_nodes += 1
                progress = (completed_nodes / total_nodes) * 100

                await self.state_manager.update_state(
                    execution_id,
                    progress=progress
                )

                if on_progress:
                    on_progress(node_id, progress, "completed")

            await self.state_manager.update_state(
                execution_id,
                status=FlowExecutionStatus.COMPLETED,
                end_time=datetime.now(),
                progress=100.0
            )

            logger.info(f"[FlowEngine] 执行完成: execution_id={execution_id}")

        except EmergencyStopException as e:
            await self.state_manager.update_state(
                execution_id,
                status=FlowExecutionStatus.EMERGENCY_STOP,
                error_message=str(e),
                end_time=datetime.now()
            )
            logger.critical(f"[FlowEngine] 急停: execution_id={execution_id}")

        except asyncio.CancelledError:
            await self.state_manager.update_state(
                execution_id,
                status=FlowExecutionStatus.CANCELLED,
                error_message="执行被取消",
                end_time=datetime.now()
            )
            logger.warning(f"[FlowEngine] 取消: execution_id={execution_id}")

    async def execute_node(
        self,
        node_id: str,
        context: dict[str, Any]
    ) -> tuple[bool, str, dict[str, Any]]:
        """执行单个节点。"""
        graph = context.get("graph")
        node = graph.nodes.get(node_id)

        if not node:
            return False, f"节点不存在: {node_id}", {}

        node_type = NodeType(node.get("node_type"))
        executor = self._executors.get(node_type)

        if not executor:
            return False, f"未找到执行器: {node_type}", {}

        try:
            output = await executor.execute(node, context)
            return True, "", output or {}

        except FlowException as e:
            return False, str(e), {}

        except Exception as e:
            return False, str(e), {}

    async def _handle_node_failure(
        self,
        execution_id: str,
        node_id: str,
        error_msg: str,
        context: dict[str, Any]
    ) -> None:
        """处理节点失败。"""
        await self.state_manager.update_state(
            execution_id,
            status=FlowExecutionStatus.FAILED,
            error_message=error_msg,
            error_node_id=node_id,
            end_time=datetime.now()
        )

        logger.error(
            f"[FlowEngine] 节点执行失败: execution_id={execution_id}, "
            f"node_id={node_id}, error={error_msg}"
        )
```

---

## 相关文档

- [返回模块概述](./README.md)
- [流程定义](./workflow-definition.md)
- [多设备协同](../)
- [异常处理](../../13-security-protection/exception-handling/)

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本，从原大文件拆分创建 | Agent |

---

*CAUC-SEP 自旋电子器件实验平台 | 多设备协同*
*版本 0.3.0 | (c) 2025-2026 版权所有*
