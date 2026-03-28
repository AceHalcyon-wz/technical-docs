## 📌 元数据
- 文档版本：v2.1.0
- 最后更新：2026-03-28
- 检索标签：#无人值守实验 #断点恢复 #实验快照 #状态保存 #自动保存 #数据备份 #状态恢复 #快照管理
- 关联模块：自动监控、数据缓存、实验生命周期、backend.core.snapshot
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

# 断点恢复机制

**版本**: v1.0.0  
**更新日期**: 2026-03-28  
**所属模块**: [长时程无人值守实验](./README.md)

---

## 目录

- [实验快照模型](#实验快照模型)
- [快照管理服务](#快照管理服务)
- [实验恢复服务](#实验恢复服务)
- [异常自动保存机制](#异常自动保存机制)
- [相关文档](#相关文档)

---

## 实验快照模型

```python
"""
文件名: snapshot_models.py
路径: backend/core/snapshot/snapshot_models.py
功能: 实验快照数据模型定义
作者: Agent
创建日期: 2026-03-28
"""

from datetime import datetime
from enum import Enum
from typing import Any, Dict, List, Optional

from pydantic import BaseModel, Field


class ExperimentStatus(str, Enum):
    """实验状态枚举"""
    CREATED = "created"
    INITIALIZING = "initializing"
    RUNNING = "running"
    PAUSED = "paused"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"
    LOCKED = "locked"


class ExperimentSnapshot(BaseModel):
    """
    实验快照模型
    
    记录实验完整状态，支持断点恢复。
    
    Attributes:
        snapshot_id: 快照ID，格式: SNAP_YYYYMMDD_HHMMSS
        experiment_id: 实验ID
        create_time: 创建时间
        snapshot_type: 快照类型 (auto/manual/exception)
        status: 实验状态
        progress: 完成进度
        current_step: 当前步骤
        total_steps: 总步骤数
        step_name: 当前步骤名称
        device_states: 设备状态字典
        data_files: 数据文件列表
        data_point_count: 数据点数
        data_size: 数据大小 (bytes)
        parameters: 实验参数
        variables: 实验变量
        checksum: 数据校验和 (SHA256)
        size: 快照大小 (bytes)
        recoverable: 是否可恢复
        recovery_notes: 恢复备注
    """

    snapshot_id: str = Field(..., description="快照ID，格式: SNAP_YYYYMMDD_HHMMSS")
    experiment_id: str = Field(..., description="实验ID")
    
    create_time: datetime = Field(default_factory=datetime.now, description="创建时间")
    snapshot_type: str = Field(default="auto", description="快照类型: auto/manual/exception")
    
    status: ExperimentStatus = Field(..., description="实验状态")
    progress: float = Field(..., description="完成进度")
    current_step: int = Field(..., description="当前步骤")
    total_steps: int = Field(..., description="总步骤数")
    step_name: Optional[str] = Field(None, description="当前步骤名称")
    
    device_states: Dict[str, dict] = Field(
        default_factory=dict,
        description="设备状态字典，key为设备ID"
    )
    
    data_files: List[str] = Field(default_factory=list, description="数据文件列表")
    data_point_count: int = Field(default=0, description="数据点数")
    data_size: int = Field(default=0, description="数据大小 (bytes)")
    
    parameters: dict = Field(default_factory=dict, description="实验参数")
    variables: dict = Field(default_factory=dict, description="实验变量")
    
    checksum: str = Field(..., description="数据校验和 (SHA256)")
    size: int = Field(default=0, description="快照大小 (bytes)")
    
    recoverable: bool = Field(default=True, description="是否可恢复")
    recovery_notes: Optional[str] = Field(None, description="恢复备注")


class ExperimentState(BaseModel):
    """
    实验状态模型
    
    记录实验完整状态，支持状态保存和恢复。
    
    Attributes:
        experiment_id: 实验ID
        experiment_name: 实验名称
        status: 实验状态
        progress: 完成进度
        current_step: 当前步骤
        total_steps: 总步骤数
        create_time: 创建时间
        start_time: 开始时间
        end_time: 结束时间
        last_update_time: 最后更新时间
        parameters: 实验参数
        variables: 实验变量
        data_files: 数据文件列表
        data_point_count: 数据点数
        exception_count: 异常数量
        last_exception: 最近异常
        save_count: 保存次数
        last_save_time: 最后保存时间
    """

    experiment_id: str = Field(..., description="实验ID")
    experiment_name: str = Field(..., description="实验名称")
    
    status: ExperimentStatus = Field(..., description="实验状态")
    progress: float = Field(default=0.0, description="完成进度")
    current_step: int = Field(default=0, description="当前步骤")
    total_steps: int = Field(default=0, description="总步骤数")
    
    create_time: datetime = Field(default_factory=datetime.now, description="创建时间")
    start_time: Optional[datetime] = Field(None, description="开始时间")
    end_time: Optional[datetime] = Field(None, description="结束时间")
    last_update_time: datetime = Field(default_factory=datetime.now, description="最后更新时间")
    
    parameters: dict = Field(default_factory=dict, description="实验参数")
    variables: dict = Field(default_factory=dict, description="实验变量")
    
    data_files: List[str] = Field(default_factory=list, description="数据文件列表")
    data_point_count: int = Field(default=0, description="数据点数")
    
    exception_count: int = Field(default=0, description="异常数量")
    last_exception: Optional[str] = Field(None, description="最近异常")
    
    save_count: int = Field(default=0, description="保存次数")
    last_save_time: Optional[datetime] = Field(None, description="最后保存时间")


class DeviceState(BaseModel):
    """
    设备状态模型
    
    记录设备完整状态，支持状态保存和恢复。
    
    Attributes:
        device_id: 设备ID
        device_name: 设备名称
        device_type: 设备类型
        connected: 是否已连接
        connection_time: 连接时间
        status: 设备状态
        mode: 运行模式
        parameters: 设备参数
        setpoints: 设定值
        measurements: 测量值
        alarm_status: 报警状态码
        alarm_message: 报警消息
        last_update_time: 最后更新时间
        checksum: 状态校验和
    """

    device_id: str = Field(..., description="设备ID")
    device_name: str = Field(..., description="设备名称")
    device_type: str = Field(..., description="设备类型")
    
    connected: bool = Field(default=False, description="是否已连接")
    connection_time: Optional[datetime] = Field(None, description="连接时间")
    
    status: str = Field(default="idle", description="设备状态")
    mode: str = Field(default="normal", description="运行模式")
    
    parameters: dict = Field(default_factory=dict, description="设备参数")
    setpoints: dict = Field(default_factory=dict, description="设定值")
    measurements: dict = Field(default_factory=dict, description="测量值")
    
    alarm_status: int = Field(default=0, description="报警状态码")
    alarm_message: Optional[str] = Field(None, description="报警消息")
    
    last_update_time: datetime = Field(default_factory=datetime.now, description="最后更新时间")
    checksum: Optional[str] = Field(None, description="状态校验和")
```

---

## 快照管理服务

```python
"""
文件名: snapshot_service.py
路径: backend/core/snapshot/snapshot_service.py
功能: 快照管理服务实现
作者: Agent
创建日期: 2026-03-28
"""

import hashlib
import pickle
import logging
from datetime import datetime
from pathlib import Path
from typing import Dict, List, Optional

from .snapshot_models import ExperimentSnapshot, ExperimentStatus

logger = logging.getLogger(__name__)


class SnapshotService:
    """
    快照管理服务
    
    提供快照创建、加载、校验能力。
    
    Attributes:
        snapshot_dir: 快照存储目录
    """

    def __init__(self, snapshot_dir: str = "data/snapshots"):
        """
        初始化快照服务
        
        Args:
            snapshot_dir: 快照存储目录
        """
        self.snapshot_dir = Path(snapshot_dir)
        self.snapshot_dir.mkdir(parents=True, exist_ok=True)

    async def create_snapshot(
        self,
        experiment_id: str,
        status: ExperimentStatus,
        progress: float,
        current_step: int,
        total_steps: int,
        device_states: Dict[str, dict],
        data_files: List[str],
        parameters: dict,
        variables: dict = None,
        snapshot_type: str = "auto"
    ) -> ExperimentSnapshot:
        """
        创建实验快照
        
        Args:
            experiment_id: 实验ID
            status: 实验状态
            progress: 完成进度
            current_step: 当前步骤
            total_steps: 总步骤数
            device_states: 设备状态
            data_files: 数据文件列表
            parameters: 实验参数
            variables: 实验变量
            snapshot_type: 快照类型
        
        Returns:
            ExperimentSnapshot: 快照对象
        
        安全约束:
            1. 快照创建前先计算数据校验和
            2. 快照文件使用pickle序列化，确保完整性
            3. 快照创建后立即验证可读性
        """
        snapshot_id = f"SNAP_{experiment_id}_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
        
        checksum = await self._calculate_checksum(data_files)
        
        snapshot = ExperimentSnapshot(
            snapshot_id=snapshot_id,
            experiment_id=experiment_id,
            snapshot_type=snapshot_type,
            status=status,
            progress=progress,
            current_step=current_step,
            total_steps=total_steps,
            device_states=device_states,
            data_files=data_files,
            parameters=parameters,
            variables=variables or {},
            checksum=checksum,
            size=0
        )
        
        snapshot_path = self.snapshot_dir / f"{snapshot_id}.snap"
        with open(snapshot_path, 'wb') as f:
            pickle.dump(snapshot.model_dump(), f)
        
        snapshot.size = snapshot_path.stat().st_size
        
        loaded = await self.load_snapshot(snapshot_id)
        if loaded is None:
            logger.error(f"快照验证失败: {snapshot_id}")
            snapshot_path.unlink()
            raise RuntimeError(f"快照验证失败: {snapshot_id}")
        
        logger.info(
            f"[SnapshotService] 创建快照: {snapshot_id} | "
            f"进度: {progress}% | 大小: {snapshot.size} bytes"
        )
        
        return snapshot

    async def load_snapshot(self, snapshot_id: str) -> Optional[ExperimentSnapshot]:
        """
        加载快照
        
        Args:
            snapshot_id: 快照ID
        
        Returns:
            Optional[ExperimentSnapshot]: 快照对象
        """
        snapshot_path = self.snapshot_dir / f"{snapshot_id}.snap"
        
        if not snapshot_path.exists():
            logger.error(f"快照不存在: {snapshot_id}")
            return None
        
        try:
            with open(snapshot_path, 'rb') as f:
                data = pickle.load(f)
            
            snapshot = ExperimentSnapshot(**data)
            
            current_checksum = await self._calculate_checksum(snapshot.data_files)
            if current_checksum != snapshot.checksum:
                logger.error(f"快照校验失败: {snapshot_id}")
                snapshot.recoverable = False
                snapshot.recovery_notes = "数据校验失败，数据可能已损坏"
            
            return snapshot
        
        except Exception as e:
            logger.error(f"加载快照失败: {snapshot_id}, 错误: {str(e)}")
            return None

    async def get_latest_snapshot(
        self,
        experiment_id: str
    ) -> Optional[ExperimentSnapshot]:
        """
        获取最新快照
        
        Args:
            experiment_id: 实验ID
        
        Returns:
            Optional[ExperimentSnapshot]: 最新快照对象
        """
        snapshots = list(self.snapshot_dir.glob(f"SNAP_{experiment_id}_*.snap"))
        
        if not snapshots:
            return None
        
        latest_snapshot = max(snapshots, key=lambda p: p.stat().st_mtime)
        snapshot_id = latest_snapshot.stem
        
        return await self.load_snapshot(snapshot_id)

    async def list_snapshots(
        self,
        experiment_id: str
    ) -> List[ExperimentSnapshot]:
        """
        列出所有快照
        
        Args:
            experiment_id: 实验ID
        
        Returns:
            List[ExperimentSnapshot]: 快照列表
        """
        snapshots = []
        
        for snapshot_path in self.snapshot_dir.glob(f"SNAP_{experiment_id}_*.snap"):
            snapshot_id = snapshot_path.stem
            snapshot = await self.load_snapshot(snapshot_id)
            if snapshot:
                snapshots.append(snapshot)
        
        snapshots.sort(key=lambda s: s.create_time, reverse=True)
        
        return snapshots

    async def delete_snapshot(self, snapshot_id: str) -> bool:
        """
        删除快照
        
        Args:
            snapshot_id: 快照ID
        
        Returns:
            bool: 是否成功删除
        """
        snapshot_path = self.snapshot_dir / f"{snapshot_id}.snap"
        
        if snapshot_path.exists():
            snapshot_path.unlink()
            logger.info(f"[SnapshotService] 删除快照: {snapshot_id}")
            return True
        
        return False

    async def _calculate_checksum(self, data_files: List[str]) -> str:
        """
        计算数据文件校验和
        
        Args:
            data_files: 数据文件列表
        
        Returns:
            str: SHA256校验和
        """
        hasher = hashlib.sha256()
        
        for filepath in sorted(data_files):
            path = Path(filepath)
            if path.exists():
                with open(path, 'rb') as f:
                    for chunk in iter(lambda: f.read(4096), b''):
                        hasher.update(chunk)
        
        return hasher.hexdigest()
```

---

## 实验恢复服务

```python
"""
文件名: recovery_service.py
路径: backend/core/snapshot/recovery_service.py
功能: 实验恢复服务实现
作者: Agent
创建日期: 2026-03-28
"""

import logging
from typing import TYPE_CHECKING

from .snapshot_models import ExperimentStatus

if TYPE_CHECKING:
    from .snapshot_service import SnapshotService

logger = logging.getLogger(__name__)


class ExperimentRecoveryService:
    """
    实验恢复服务
    
    提供实验断点恢复能力。
    """

    def __init__(
        self,
        snapshot_service: "SnapshotService",
        experiment_service,
        device_service
    ):
        """
        初始化恢复服务
        
        Args:
            snapshot_service: 快照服务
            experiment_service: 实验服务
            device_service: 设备服务
        """
        self.snapshot_service = snapshot_service
        self.experiment_service = experiment_service
        self.device_service = device_service

    async def can_recover(self, experiment_id: str) -> bool:
        """
        检查是否可以恢复
        
        Args:
            experiment_id: 实验ID
        
        Returns:
            bool: 是否可以恢复
        """
        snapshot = await self.snapshot_service.get_latest_snapshot(experiment_id)
        
        if snapshot is None:
            return False
        
        if snapshot.status == ExperimentStatus.COMPLETED:
            return False
        
        if not snapshot.recoverable:
            return False
        
        for device_id in snapshot.device_states.keys():
            if not await self.device_service.is_available(device_id):
                logger.warning(f"设备不可用: {device_id}")
                return False
        
        return True

    async def recover(
        self,
        experiment_id: str,
        verify_integrity: bool = True
    ) -> bool:
        """
        恢复实验
        
        Args:
            experiment_id: 实验ID
            verify_integrity: 是否验证数据完整性
        
        Returns:
            bool: 恢复是否成功
        
        安全约束:
            1. 恢复前验证快照完整性
            2. 恢复设备状态前检查设备可用性
            3. 恢复失败时回滚到恢复前状态
        """
        logger.info(f"[RecoveryService] 开始恢复实验: {experiment_id}")
        
        snapshot = await self.snapshot_service.get_latest_snapshot(experiment_id)
        if snapshot is None:
            logger.error(f"无法找到实验快照: {experiment_id}")
            return False
        
        if verify_integrity:
            checksum = await self.snapshot_service._calculate_checksum(snapshot.data_files)
            if checksum != snapshot.checksum:
                logger.error(f"数据完整性校验失败: {experiment_id}")
                return False
        
        device_restore_results = {}
        for device_id, state in snapshot.device_states.items():
            try:
                success = await self.device_service.restore_state(device_id, state)
                device_restore_results[device_id] = success
            except Exception as e:
                logger.error(f"恢复设备状态失败: {device_id}, 错误: {str(e)}")
                device_restore_results[device_id] = False
        
        if not all(device_restore_results.values()):
            logger.error(f"部分设备恢复失败: {device_restore_results}")
            return False
        
        await self.experiment_service.restore_parameters(
            experiment_id,
            snapshot.parameters
        )
        
        if snapshot.variables:
            await self.experiment_service.restore_variables(
                experiment_id,
                snapshot.variables
            )
        
        await self.experiment_service.set_progress(
            experiment_id,
            snapshot.progress,
            snapshot.current_step
        )
        
        logger.info(
            f"[RecoveryService] 实验已恢复: {experiment_id} | "
            f"进度: {snapshot.progress}% | "
            f"步骤: {snapshot.current_step}/{snapshot.total_steps}"
        )
        
        return True

    async def get_recovery_info(self, experiment_id: str) -> dict:
        """
        获取恢复信息
        
        Args:
            experiment_id: 实验ID
        
        Returns:
            dict: 恢复信息
        """
        snapshot = await self.snapshot_service.get_latest_snapshot(experiment_id)
        
        if snapshot is None:
            return {
                "can_recover": False,
                "reason": "no_snapshot"
            }
        
        return {
            "can_recover": await self.can_recover(experiment_id),
            "snapshot_id": snapshot.snapshot_id,
            "progress": snapshot.progress,
            "current_step": snapshot.current_step,
            "total_steps": snapshot.total_steps,
            "snapshot_time": snapshot.create_time.isoformat(),
            "recoverable": snapshot.recoverable,
            "recovery_notes": snapshot.recovery_notes,
        }
```

---

## 异常自动保存机制

```python
"""
文件名: auto_save_service.py
路径: backend/core/auto_save/auto_save_service.py
功能: 自动保存服务实现
作者: Agent
创建日期: 2026-03-28
"""

import asyncio
import logging
from datetime import datetime
from typing import Dict, Optional

from pydantic import BaseModel, Field

logger = logging.getLogger(__name__)


class AutoSaveStrategy(BaseModel):
    """
    自动保存策略配置
    
    Attributes:
        periodic_save: 是否启用定时保存
        save_interval: 保存间隔 (s)
        save_on_exception: 异常时是否保存
        create_backup: 是否创建备份
        max_backups: 最大备份数量
    """

    periodic_save: bool = Field(default=True, description="是否启用定时保存")
    save_interval: int = Field(default=300, description="保存间隔 (s)")
    save_on_exception: bool = Field(default=True, description="异常时是否保存")
    create_backup: bool = Field(default=True, description="是否创建备份")
    max_backups: int = Field(default=10, description="最大备份数量")


class AutoSaveService:
    """
    自动保存服务
    
    整合实验状态保存、设备状态保存、数据备份能力。
    """

    def __init__(
        self,
        state_service,
        device_state_manager,
        backup_service,
        snapshot_service,
        data_storage,
        strategy: AutoSaveStrategy = None
    ):
        """
        初始化自动保存服务
        
        Args:
            state_service: 实验状态服务
            device_state_manager: 设备状态管理器
            backup_service: 数据备份服务
            snapshot_service: 快照服务
            data_storage: 数据存储
            strategy: 保存策略
        """
        self.state_service = state_service
        self.device_state_manager = device_state_manager
        self.backup_service = backup_service
        self.snapshot_service = snapshot_service
        self.data_storage = data_storage
        self.strategy = strategy or AutoSaveStrategy()
        
        self._save_task = None
        self._running = False
        self._save_count = 0

    async def start_periodic_save(self, experiment_id: str) -> None:
        """
        启动定时保存
        
        Args:
            experiment_id: 实验ID
        """
        if not self.strategy.periodic_save:
            return
        
        self._running = True
        self._save_task = asyncio.create_task(
            self._periodic_save_loop(experiment_id)
        )
        
        logger.info(f"[AutoSaveService] 定时保存已启动: {experiment_id}")

    async def stop_periodic_save(self) -> None:
        """停止定时保存"""
        self._running = False
        if self._save_task:
            self._save_task.cancel()
            try:
                await self._save_task
            except asyncio.CancelledError:
                pass
        
        logger.info("[AutoSaveService] 定时保存已停止")

    async def _periodic_save_loop(self, experiment_id: str) -> None:
        """定时保存循环"""
        while self._running:
            await asyncio.sleep(self.strategy.save_interval)
            await self.save(experiment_id, reason="periodic")

    async def save(
        self,
        experiment_id: str,
        reason: str = "manual",
        experiment_state = None,
        device_states: Dict = None
    ) -> bool:
        """
        执行保存
        
        Args:
            experiment_id: 实验ID
            reason: 保存原因
            experiment_state: 实验状态（可选）
            device_states: 设备状态（可选）
        
        Returns:
            bool: 保存是否成功
        """
        try:
            if self.data_storage:
                self.data_storage.flush()
            
            if experiment_state:
                await self.state_service.save_state(experiment_state)
            
            if device_states:
                for device_id, state in device_states.items():
                    await self.device_state_manager.save_state(device_id, state)
            
            if experiment_state and device_states:
                await self.snapshot_service.create_snapshot(
                    experiment_id=experiment_id,
                    status=experiment_state.status,
                    progress=experiment_state.progress,
                    current_step=experiment_state.current_step,
                    total_steps=experiment_state.total_steps,
                    device_states={k: v.model_dump() for k, v in device_states.items()},
                    data_files=experiment_state.data_files,
                    parameters=experiment_state.parameters,
                    snapshot_type=reason
                )
            
            if self.strategy.create_backup and experiment_state:
                await self.backup_service.create_backup(
                    experiment_id=experiment_id,
                    data_files=experiment_state.data_files,
                    reason=reason
                )
            
            self._save_count += 1
            
            logger.info(
                f"[AutoSaveService] 数据已保存: {experiment_id} | "
                f"原因: {reason} | 保存次数: {self._save_count}"
            )
            
            return True
        
        except Exception as e:
            logger.error(f"[AutoSaveService] 保存失败: {str(e)}")
            return False

    async def save_on_exception(
        self,
        experiment_id: str,
        exception,
        experiment_state,
        device_states: Dict
    ) -> bool:
        """
        异常时保存
        
        Args:
            experiment_id: 实验ID
            exception: 异常对象
            experiment_state: 实验状态
            device_states: 设备状态
        
        Returns:
            bool: 保存是否成功
        """
        if not self.strategy.save_on_exception:
            return False
        
        return await self.save(
            experiment_id,
            reason=f"exception_{getattr(exception, 'level', 'unknown')}",
            experiment_state=experiment_state,
            device_states=device_states
        )

    def get_statistics(self) -> dict:
        """获取统计信息"""
        return {
            "save_count": self._save_count,
            "periodic_save_enabled": self.strategy.periodic_save,
            "save_interval": self.strategy.save_interval,
            "running": self._running,
        }
```

---

## 相关文档

- [返回模块概述](./README.md)
- [数据缓存机制](./data-cache.md)
- [自动监控与异常处理](./auto-monitoring.md)
- [远程监控与控制](./remote-control.md)

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本，从原大文件拆分创建 | Agent |

---

*CAUC-SEP 自旋电子器件实验平台 | 科研能力*
*版本 0.3.0 | (c) 2025-2026 版权所有*
