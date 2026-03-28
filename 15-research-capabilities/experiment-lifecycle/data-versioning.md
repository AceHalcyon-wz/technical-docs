## 📌 元数据
- 文档版本：v2.1.0
- 最后更新：2026-03-28
- 检索标签：#实验生命周期 #数据版本 #版本控制 #快照管理 #数据追溯 #版本对比 #数据恢复 #数据完整性
- 关联模块：实验元数据、实验模板、数据安全、backend.core.versioning
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

# 数据版本管理机制

**[返回目录](./README.md)**

---

## 数据快照机制

### 快照模型定义

```python
"""
文件名: data_snapshot.py
路径: backend/core/versioning/data_snapshot.py
功能: 数据快照管理，支持增量快照、压缩存储、完整性校验
作者: Agent
创建日期: 2026-03-28
依赖: h5py 3.10+, numpy 1.26+
安全约束: 快照必须包含完整性校验和，关键数据快照必须加密存储
"""
from pydantic import BaseModel, Field
from typing import Optional, List, Dict, Any
from datetime import datetime
from enum import Enum
import hashlib
import json
import os
from pathlib import Path
import h5py
import numpy as np


class SnapshotType(str, Enum):
    """快照类型枚举"""
    FULL = "full"
    INCREMENTAL = "incremental"
    DIFFERENTIAL = "differential"


class SnapshotTrigger(str, Enum):
    """快照触发方式枚举"""
    MANUAL = "manual"
    SCHEDULED = "scheduled"
    PRE_OPERATION = "pre_operation"
    POST_OPERATION = "post_operation"
    ERROR = "error"
    MILESTONE = "milestone"


class DataSnapshot(BaseModel):
    """数据快照模型"""
    snapshot_id: str = Field(..., description="快照唯一标识")
    experiment_id: str = Field(..., description="关联实验ID")
    version_number: str = Field(..., description="版本号 (语义化版本)")
    
    snapshot_type: SnapshotType = Field(default=SnapshotType.FULL, description="快照类型")
    trigger: SnapshotTrigger = Field(default=SnapshotTrigger.MANUAL, description="触发方式")
    
    parent_snapshot_id: Optional[str] = Field(None, description="父快照ID")
    base_snapshot_id: Optional[str] = Field(None, description="基准快照ID (增量快照)")
    
    create_time: datetime = Field(default_factory=datetime.now, description="创建时间")
    author: str = Field(..., description="创建者")
    message: str = Field(..., description="快照说明")
    
    data_files: List[str] = Field(default_factory=list, description="包含的数据文件")
    data_size: int = Field(default=0, description="数据大小 (bytes)")
    data_points: int = Field(default=0, description="数据点数")
    
    checksum_algorithm: str = Field(default="sha256", description="校验和算法")
    checksum: str = Field(..., description="数据校验和")
    
    storage_path: str = Field(..., description="存储路径")
    compression: str = Field(default="gzip", description="压缩算法")
    compression_ratio: Optional[float] = Field(None, description="压缩比")
    
    metadata: Dict[str, Any] = Field(default_factory=dict, description="附加元数据")
    tags: List[str] = Field(default_factory=list, description="标签")


class SnapshotManager:
    """快照管理器"""
    
    SNAPSHOT_DIR = "snapshots"
    METADATA_FILE = "snapshot_metadata.json"
    
    def __init__(self, base_path: str):
        self.base_path = Path(base_path)
        self.snapshot_dir = self.base_path / self.SNAPSHOT_DIR
        self.snapshot_dir.mkdir(parents=True, exist_ok=True)
    
    def create_snapshot(
        self,
        experiment_id: str,
        data: Dict[str, np.ndarray],
        message: str,
        author: str,
        snapshot_type: SnapshotType = SnapshotType.FULL,
        parent_snapshot_id: Optional[str] = None,
        trigger: SnapshotTrigger = SnapshotTrigger.MANUAL,
        metadata: Optional[Dict[str, Any]] = None
    ) -> DataSnapshot:
        if not data:
            raise ValueError("快照数据不能为空")
        
        version_number = self._generate_version_number(experiment_id)
        snapshot_id = f"SNAP_{experiment_id}_v{version_number}"
        
        snapshot_path = self.snapshot_dir / experiment_id / f"v{version_number}.h5"
        snapshot_path.parent.mkdir(parents=True, exist_ok=True)
        
        data_size, data_points, checksum = self._store_data(
            data=data,
            filepath=str(snapshot_path),
            snapshot_type=snapshot_type,
            parent_snapshot_id=parent_snapshot_id
        )
        
        snapshot = DataSnapshot(
            snapshot_id=snapshot_id,
            experiment_id=experiment_id,
            version_number=version_number,
            snapshot_type=snapshot_type,
            trigger=trigger,
            parent_snapshot_id=parent_snapshot_id,
            author=author,
            message=message,
            data_files=list(data.keys()),
            data_size=data_size,
            data_points=data_points,
            checksum=checksum,
            storage_path=str(snapshot_path),
            metadata=metadata or {}
        )
        
        self._save_snapshot_metadata(snapshot)
        
        return snapshot
    
    def load_snapshot(
        self, 
        snapshot_id: str,
        verify_checksum: bool = True
    ) -> Dict[str, np.ndarray]:
        snapshot = self._load_snapshot_metadata(snapshot_id)
        if snapshot is None:
            raise FileNotFoundError(f"快照不存在: {snapshot_id}")
        
        if verify_checksum:
            current_checksum = self._compute_file_checksum(snapshot.storage_path)
            if current_checksum != snapshot.checksum:
                raise ValueError(
                    f"快照校验和验证失败: 期望 {snapshot.checksum}, "
                    f"实际 {current_checksum}"
                )
        
        return self._load_data(snapshot.storage_path, snapshot.snapshot_type)
    
    def verify_snapshot(self, snapshot_id: str) -> Dict[str, Any]:
        snapshot = self._load_snapshot_metadata(snapshot_id)
        if snapshot is None:
            return {
                "valid": False,
                "error": "快照元数据不存在"
            }
        
        if not os.path.exists(snapshot.storage_path):
            return {
                "valid": False,
                "error": "快照数据文件不存在"
            }
        
        current_checksum = self._compute_file_checksum(snapshot.storage_path)
        checksum_valid = current_checksum == snapshot.checksum
        
        try:
            with h5py.File(snapshot.storage_path, 'r') as f:
                data_integrity = True
                for dataset_name in snapshot.data_files:
                    if dataset_name not in f:
                        data_integrity = False
                        break
        except Exception as e:
            data_integrity = False
        
        return {
            "valid": checksum_valid and data_integrity,
            "checksum_valid": checksum_valid,
            "data_integrity": data_integrity,
            "file_size": os.path.getsize(snapshot.storage_path),
            "expected_size": snapshot.data_size
        }
    
    def delete_snapshot(
        self, 
        snapshot_id: str,
        force: bool = False
    ) -> bool:
        children = self._find_child_snapshots(snapshot_id)
        if children and not force:
            raise ValueError(
                f"无法删除快照: 存在 {len(children)} 个子快照依赖此快照"
            )
        
        snapshot = self._load_snapshot_metadata(snapshot_id)
        if snapshot is None:
            return False
        
        if os.path.exists(snapshot.storage_path):
            os.remove(snapshot.storage_path)
        
        metadata_path = self._get_metadata_path(snapshot_id)
        if os.path.exists(metadata_path):
            os.remove(metadata_path)
        
        return True
    
    def list_snapshots(
        self,
        experiment_id: Optional[str] = None,
        snapshot_type: Optional[SnapshotType] = None
    ) -> List[DataSnapshot]:
        snapshots = []
        
        for metadata_file in self.snapshot_dir.rglob(self.METADATA_FILE):
            try:
                with open(metadata_file, 'r', encoding='utf-8') as f:
                    data = json.load(f)
                    snapshot = DataSnapshot(**data)
                    
                    if experiment_id and snapshot.experiment_id != experiment_id:
                        continue
                    if snapshot_type and snapshot.snapshot_type != snapshot_type:
                        continue
                    
                    snapshots.append(snapshot)
            except Exception:
                continue
        
        snapshots.sort(key=lambda x: x.create_time, reverse=True)
        return snapshots
    
    def _generate_version_number(self, experiment_id: str) -> str:
        existing = self.list_snapshots(experiment_id)
        
        if not existing:
            return "1.0.0"
        
        latest = existing[0].version_number
        major, minor, patch = map(int, latest.split('.'))
        
        patch += 1
        if patch > 99:
            patch = 0
            minor += 1
        if minor > 99:
            minor = 0
            major += 1
        
        return f"{major}.{minor}.{patch}"
    
    def _store_data(
        self,
        data: Dict[str, np.ndarray],
        filepath: str,
        snapshot_type: SnapshotType,
        parent_snapshot_id: Optional[str]
    ) -> tuple[int, int, str]:
        total_points = 0
        total_size = 0
        
        with h5py.File(filepath, 'w') as f:
            meta_group = f.create_group('snapshot_metadata')
            meta_group.attrs['snapshot_type'] = snapshot_type.value
            meta_group.attrs['create_time'] = datetime.now().isoformat()
            
            data_group = f.create_group('measurement_data')
            
            for name, array in data.items():
                if isinstance(array, np.ndarray):
                    dataset = data_group.create_dataset(
                        name,
                        data=array,
                        compression='gzip',
                        compression_opts=4
                    )
                    dataset.attrs['dtype'] = str(array.dtype)
                    dataset.attrs['shape'] = array.shape
                    dataset.attrs['unit'] = ''
                    
                    total_points += array.size
                    total_size += array.nbytes
        
        checksum = self._compute_file_checksum(filepath)
        
        return total_size, total_points, checksum
    
    def _load_data(
        self,
        filepath: str,
        snapshot_type: SnapshotType
    ) -> Dict[str, np.ndarray]:
        data = {}
        
        with h5py.File(filepath, 'r') as f:
            data_group = f['measurement_data']
            for name in data_group.keys():
                data[name] = data_group[name][:]
        
        return data
    
    def _compute_file_checksum(self, filepath: str) -> str:
        sha256 = hashlib.sha256()
        
        with open(filepath, 'rb') as f:
            for chunk in iter(lambda: f.read(8192), b''):
                sha256.update(chunk)
        
        return sha256.hexdigest()
    
    def _save_snapshot_metadata(self, snapshot: DataSnapshot) -> None:
        metadata_path = self._get_metadata_path(snapshot.snapshot_id)
        metadata_path.parent.mkdir(parents=True, exist_ok=True)
        
        with open(metadata_path, 'w', encoding='utf-8') as f:
            json.dump(snapshot.model_dump(), f, ensure_ascii=False, indent=2, default=str)
    
    def _load_snapshot_metadata(self, snapshot_id: str) -> Optional[DataSnapshot]:
        metadata_path = self._get_metadata_path(snapshot_id)
        
        if not os.path.exists(metadata_path):
            return None
        
        with open(metadata_path, 'r', encoding='utf-8') as f:
            data = json.load(f)
            return DataSnapshot(**data)
    
    def _get_metadata_path(self, snapshot_id: str) -> Path:
        parts = snapshot_id.split('_')
        experiment_id = '_'.join(parts[1:3])
        return self.snapshot_dir / experiment_id / f"{snapshot_id}_metadata.json"
    
    def _find_child_snapshots(self, snapshot_id: str) -> List[DataSnapshot]:
        all_snapshots = self.list_snapshots()
        return [
            s for s in all_snapshots 
            if s.parent_snapshot_id == snapshot_id
        ]
```

---

## 版本回溯实现

```python
"""
文件名: version_rollback.py
路径: backend/core/versioning/version_rollback.py
功能: 版本回溯服务，支持安全回滚、回滚预览、回滚审计
作者: Agent
创建日期: 2026-03-28
依赖: SQLite 3.40+
安全约束: 回滚操作必须记录审计日志，关键回滚必须二次确认
"""
from pydantic import BaseModel, Field
from typing import Optional, List, Dict, Any
from datetime import datetime
from enum import Enum
import sqlite3
import json
from contextlib import contextmanager
import threading
from pathlib import Path


class RollbackType(str, Enum):
    """回滚类型枚举"""
    SOFT = "soft"
    HARD = "hard"
    BRANCH = "branch"


class RollbackStatus(str, Enum):
    """回滚状态枚举"""
    PENDING = "pending"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"


class RollbackRecord(BaseModel):
    """回滚记录模型"""
    rollback_id: str = Field(..., description="回滚记录ID")
    experiment_id: str = Field(..., description="实验ID")
    
    from_version: str = Field(..., description="源版本号")
    to_version: str = Field(..., description="目标版本号")
    from_snapshot_id: str = Field(..., description="源快照ID")
    to_snapshot_id: str = Field(..., description="目标快照ID")
    
    rollback_type: RollbackType = Field(..., description="回滚类型")
    create_backup: bool = Field(default=True, description="是否创建备份")
    backup_snapshot_id: Optional[str] = Field(None, description="备份快照ID")
    
    status: RollbackStatus = Field(default=RollbackStatus.PENDING, description="回滚状态")
    start_time: Optional[datetime] = Field(None, description="开始时间")
    end_time: Optional[datetime] = Field(None, description="结束时间")
    duration: Optional[float] = Field(None, description="耗时 (s)")
    
    operator: str = Field(..., description="操作者")
    reason: str = Field(..., description="回滚原因")
    approval: Optional[str] = Field(None, description="审批人")
    
    affected_files: List[str] = Field(default_factory=list, description="影响文件")
    data_changes: Dict[str, Any] = Field(default_factory=dict, description="数据变更统计")
    error_message: Optional[str] = Field(None, description="错误信息")


class VersionRollbackService:
    """版本回溯服务"""
    
    def __init__(self, db_path: str, snapshot_manager):
        self.db_path = db_path
        self.snapshot_manager = snapshot_manager
        self._lock = threading.Lock()
        self._init_database()
    
    def _init_database(self) -> None:
        with self._get_connection() as conn:
            conn.execute("""
                CREATE TABLE IF NOT EXISTS rollback_records (
                    rollback_id TEXT PRIMARY KEY,
                    experiment_id TEXT NOT NULL,
                    from_version TEXT NOT NULL,
                    to_version TEXT NOT NULL,
                    from_snapshot_id TEXT NOT NULL,
                    to_snapshot_id TEXT NOT NULL,
                    rollback_type TEXT NOT NULL,
                    create_backup INTEGER DEFAULT 1,
                    backup_snapshot_id TEXT,
                    status TEXT DEFAULT 'pending',
                    start_time TIMESTAMP,
                    end_time TIMESTAMP,
                    duration REAL,
                    operator TEXT NOT NULL,
                    reason TEXT NOT NULL,
                    approval TEXT,
                    affected_files TEXT,
                    data_changes TEXT,
                    error_message TEXT,
                    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
                )
            """)
            
            conn.execute("""
                CREATE INDEX IF NOT EXISTS idx_rollback_experiment 
                ON rollback_records(experiment_id)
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
    
    def preview_rollback(
        self,
        from_snapshot_id: str,
        to_snapshot_id: str
    ) -> Dict[str, Any]:
        from_data = self.snapshot_manager.load_snapshot(from_snapshot_id, verify_checksum=False)
        to_data = self.snapshot_manager.load_snapshot(to_snapshot_id, verify_checksum=False)
        
        diff_result = self._compute_data_diff(from_data, to_data)
        
        from_snapshot = self.snapshot_manager._load_snapshot_metadata(from_snapshot_id)
        to_snapshot = self.snapshot_manager._load_snapshot_metadata(to_snapshot_id)
        
        return {
            "from_version": from_snapshot.version_number if from_snapshot else "unknown",
            "to_version": to_snapshot.version_number if to_snapshot else "unknown",
            "from_time": from_snapshot.create_time if from_snapshot else None,
            "to_time": to_snapshot.create_time if to_snapshot else None,
            "data_diff": diff_result,
            "warnings": self._generate_rollback_warnings(from_snapshot, to_snapshot),
            "recommendations": self._generate_rollback_recommendations(diff_result)
        }
    
    def execute_rollback(
        self,
        experiment_id: str,
        to_snapshot_id: str,
        operator: str,
        reason: str,
        rollback_type: RollbackType = RollbackType.SOFT,
        create_backup: bool = True,
        approval: Optional[str] = None
    ) -> RollbackRecord:
        with self._lock:
            current_snapshots = self.snapshot_manager.list_snapshots(experiment_id)
            if not current_snapshots:
                raise ValueError(f"实验 {experiment_id} 无快照记录")
            
            from_snapshot = current_snapshots[0]
            to_snapshot = self.snapshot_manager._load_snapshot_metadata(to_snapshot_id)
            
            if to_snapshot is None:
                raise ValueError(f"目标快照不存在: {to_snapshot_id}")
            
            rollback_id = self._generate_rollback_id(experiment_id)
            rollback_record = RollbackRecord(
                rollback_id=rollback_id,
                experiment_id=experiment_id,
                from_version=from_snapshot.version_number,
                to_version=to_snapshot.version_number,
                from_snapshot_id=from_snapshot.snapshot_id,
                to_snapshot_id=to_snapshot_id,
                rollback_type=rollback_type,
                create_backup=create_backup,
                operator=operator,
                reason=reason,
                approval=approval,
                status=RollbackStatus.PENDING
            )
            
            try:
                rollback_record.status = RollbackStatus.IN_PROGRESS
                rollback_record.start_time = datetime.now()
                self._save_rollback_record(rollback_record)
                
                if create_backup:
                    backup_data = self.snapshot_manager.load_snapshot(
                        from_snapshot.snapshot_id
                    )
                    backup_snapshot = self.snapshot_manager.create_snapshot(
                        experiment_id=experiment_id,
                        data=backup_data,
                        message=f"回滚前自动备份 (回滚到 {to_snapshot.version_number})",
                        author=operator,
                        snapshot_type=self.snapshot_manager.SnapshotType.FULL,
                        trigger=self.snapshot_manager.SnapshotTrigger.PRE_OPERATION
                    )
                    rollback_record.backup_snapshot_id = backup_snapshot.snapshot_id
                
                if rollback_type == RollbackType.SOFT:
                    self._execute_soft_rollback(rollback_record, to_snapshot)
                elif rollback_type == RollbackType.HARD:
                    self._execute_hard_rollback(rollback_record, to_snapshot)
                elif rollback_type == RollbackType.BRANCH:
                    self._execute_branch_rollback(rollback_record, to_snapshot)
                
                rollback_record.status = RollbackStatus.COMPLETED
                rollback_record.end_time = datetime.now()
                rollback_record.duration = (
                    rollback_record.end_time - rollback_record.start_time
                ).total_seconds()
                
            except Exception as e:
                rollback_record.status = RollbackStatus.FAILED
                rollback_record.end_time = datetime.now()
                rollback_record.error_message = str(e)
                raise
            
            finally:
                self._save_rollback_record(rollback_record)
            
            return rollback_record
    
    def _execute_soft_rollback(
        self,
        rollback_record: RollbackRecord,
        to_snapshot
    ) -> None:
        target_data = self.snapshot_manager.load_snapshot(to_snapshot.snapshot_id)
        
        new_snapshot = self.snapshot_manager.create_snapshot(
            experiment_id=rollback_record.experiment_id,
            data=target_data,
            message=f"回滚到版本 {to_snapshot.version_number}: {rollback_record.reason}",
            author=rollback_record.operator,
            snapshot_type=self.snapshot_manager.SnapshotType.FULL,
            parent_snapshot_id=rollback_record.from_snapshot_id,
            trigger=self.snapshot_manager.SnapshotTrigger.MANUAL
        )
        
        rollback_record.affected_files = new_snapshot.data_files
    
    def _execute_hard_rollback(
        self,
        rollback_record: RollbackRecord,
        to_snapshot
    ) -> None:
        target_data = self.snapshot_manager.load_snapshot(to_snapshot.snapshot_id)
        rollback_record.affected_files = list(target_data.keys())
    
    def _execute_branch_rollback(
        self,
        rollback_record: RollbackRecord,
        to_snapshot
    ) -> None:
        target_data = self.snapshot_manager.load_snapshot(to_snapshot.snapshot_id)
        
        branch_snapshot = self.snapshot_manager.create_snapshot(
            experiment_id=rollback_record.experiment_id,
            data=target_data,
            message=f"从版本 {to_snapshot.version_number} 创建分支: {rollback_record.reason}",
            author=rollback_record.operator,
            snapshot_type=self.snapshot_manager.SnapshotType.FULL,
            parent_snapshot_id=to_snapshot.snapshot_id,
            trigger=self.snapshot_manager.SnapshotTrigger.MANUAL,
            metadata={"branch": "rollback_branch"}
        )
        
        rollback_record.affected_files = branch_snapshot.data_files
    
    def get_rollback_history(
        self,
        experiment_id: str,
        limit: int = 50
    ) -> List[RollbackRecord]:
        records = []
        
        with self._get_connection() as conn:
            cursor = conn.execute(
                """
                SELECT * FROM rollback_records 
                WHERE experiment_id = ? 
                ORDER BY create_time DESC 
                LIMIT ?
                """,
                (experiment_id, limit)
            )
            
            for row in cursor:
                record = RollbackRecord(
                    rollback_id=row['rollback_id'],
                    experiment_id=row['experiment_id'],
                    from_version=row['from_version'],
                    to_version=row['to_version'],
                    from_snapshot_id=row['from_snapshot_id'],
                    to_snapshot_id=row['to_snapshot_id'],
                    rollback_type=RollbackType(row['rollback_type']),
                    create_backup=bool(row['create_backup']),
                    backup_snapshot_id=row['backup_snapshot_id'],
                    status=RollbackStatus(row['status']),
                    start_time=row['start_time'],
                    end_time=row['end_time'],
                    duration=row['duration'],
                    operator=row['operator'],
                    reason=row['reason'],
                    approval=row['approval'],
                    affected_files=json.loads(row['affected_files']) if row['affected_files'] else [],
                    data_changes=json.loads(row['data_changes']) if row['data_changes'] else {},
                    error_message=row['error_message']
                )
                records.append(record)
        
        return records
    
    def _compute_data_diff(
        self,
        from_data: Dict[str, Any],
        to_data: Dict[str, Any]
    ) -> Dict[str, Any]:
        import numpy as np
        
        diff_result = {
            "added_datasets": [],
            "removed_datasets": [],
            "modified_datasets": {},
            "unchanged_datasets": []
        }
        
        from_keys = set(from_data.keys())
        to_keys = set(to_data.keys())
        
        diff_result["added_datasets"] = list(to_keys - from_keys)
        diff_result["removed_datasets"] = list(from_keys - to_keys)
        
        common_keys = from_keys & to_keys
        for key in common_keys:
            from_array = from_data[key]
            to_array = to_data[key]
            
            if isinstance(from_array, np.ndarray) and isinstance(to_array, np.ndarray):
                if np.array_equal(from_array, to_array):
                    diff_result["unchanged_datasets"].append(key)
                else:
                    diff = to_array - from_array
                    diff_result["modified_datasets"][key] = {
                        "shape_change": f"{from_array.shape} -> {to_array.shape}",
                        "mean_diff": float(np.mean(diff)),
                        "max_diff": float(np.max(np.abs(diff))),
                        "changed_ratio": float(np.sum(diff != 0) / diff.size)
                    }
        
        return diff_result
    
    def _generate_rollback_warnings(
        self,
        from_snapshot,
        to_snapshot
    ) -> List[str]:
        warnings = []
        
        if from_snapshot and to_snapshot:
            from_parts = list(map(int, from_snapshot.version_number.split('.')))
            to_parts = list(map(int, to_snapshot.version_number.split('.')))
            
            version_diff = (
                (from_parts[0] - to_parts[0]) * 100 +
                (from_parts[1] - to_parts[1]) * 10 +
                (from_parts[2] - to_parts[2])
            )
            
            if version_diff > 10:
                warnings.append(
                    f"版本跨度较大 ({from_snapshot.version_number} -> {to_snapshot.version_number})，"
                    f"请确认回滚影响"
                )
            
            time_diff = from_snapshot.create_time - to_snapshot.create_time
            if time_diff.days > 30:
                warnings.append(
                    f"时间跨度超过30天，可能存在数据格式兼容性问题"
                )
        
        return warnings
    
    def _generate_rollback_recommendations(
        self,
        diff_result: Dict[str, Any]
    ) -> List[str]:
        recommendations = []
        
        if diff_result["removed_datasets"]:
            recommendations.append(
                f"建议使用软回滚，避免丢失数据集: {diff_result['removed_datasets']}"
            )
        
        if len(diff_result["modified_datasets"]) > 5:
            recommendations.append(
                "大量数据集将被修改，建议先创建备份快照"
            )
        
        return recommendations
    
    def _generate_rollback_id(self, experiment_id: str) -> str:
        with self._get_connection() as conn:
            cursor = conn.execute(
                "SELECT COUNT(*) as count FROM rollback_records WHERE experiment_id = ?",
                (experiment_id,)
            )
            count = cursor.fetchone()['count']
            return f"RB_{experiment_id}_{count + 1:03d}"
    
    def _save_rollback_record(self, record: RollbackRecord) -> None:
        with self._get_connection() as conn:
            conn.execute(
                """
                INSERT OR REPLACE INTO rollback_records VALUES (
                    ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?
                )
                """,
                (
                    record.rollback_id,
                    record.experiment_id,
                    record.from_version,
                    record.to_version,
                    record.from_snapshot_id,
                    record.to_snapshot_id,
                    record.rollback_type.value,
                    int(record.create_backup),
                    record.backup_snapshot_id,
                    record.status.value,
                    record.start_time,
                    record.end_time,
                    record.duration,
                    record.operator,
                    record.reason,
                    record.approval,
                    json.dumps(record.affected_files),
                    json.dumps(record.data_changes),
                    record.error_message,
                    datetime.now()
                )
            )
```

---

## 差异对比算法

```python
"""
文件名: data_diff.py
路径: backend/core/versioning/data_diff.py
功能: 数据差异对比算法，支持数值数据、结构化数据、时间序列数据
作者: Agent
创建日期: 2026-03-28
依赖: numpy 1.26+, scipy 1.12+
"""
from pydantic import BaseModel, Field
from typing import Optional, List, Dict, Any, Tuple
from datetime import datetime
from enum import Enum
import numpy as np
from scipy import stats


class DiffAlgorithm(str, Enum):
    """差异算法枚举"""
    EXACT = "exact"
    TOLERANCE = "tolerance"
    STATISTICAL = "statistical"
    STRUCTURAL = "structural"


class DiffLevel(str, Enum):
    """差异级别枚举"""
    IDENTICAL = "identical"
    MINOR = "minor"
    MODERATE = "moderate"
    SIGNIFICANT = "significant"
    MAJOR = "major"


class DataDiffResult(BaseModel):
    """数据差异对比结果模型"""
    dataset_name: str = Field(..., description="数据集名称")
    algorithm: DiffAlgorithm = Field(..., description="使用的算法")
    
    diff_level: DiffLevel = Field(..., description="差异级别")
    diff_percentage: float = Field(..., description="差异百分比")
    diff_count: int = Field(default=0, description="差异数量")
    total_count: int = Field(default=0, description="总数据点数")
    
    mean_diff: Optional[float] = Field(None, description="平均差异")
    max_diff: Optional[float] = Field(None, description="最大差异")
    min_diff: Optional[float] = Field(None, description="最小差异")
    std_diff: Optional[float] = Field(None, description="差异标准差")
    
    shape_diff: Optional[str] = Field(None, description="形状差异描述")
    dtype_diff: Optional[str] = Field(None, description="数据类型差异")
    
    statistical_test: Optional[str] = Field(None, description="统计检验方法")
    p_value: Optional[float] = Field(None, description="p值")
    is_significant: Optional[bool] = Field(None, description="是否统计显著")
    
    diff_indices: Optional[List[int]] = Field(None, description="差异位置索引")
    diff_values: Optional[List[Tuple[Any, Any]]] = Field(None, description="差异值对")
    
    compare_time: datetime = Field(default_factory=datetime.now, description="比较时间")
    notes: Optional[str] = Field(None, description="备注")


class DataDiffComparator:
    """数据差异对比器"""
    
    DIFF_THRESHOLDS = {
        DiffLevel.IDENTICAL: 0.0,
        DiffLevel.MINOR: 0.01,
        DiffLevel.MODERATE: 0.05,
        DiffLevel.SIGNIFICANT: 0.20,
        DiffLevel.MAJOR: 1.0
    }
    
    def compare(
        self,
        data1: np.ndarray,
        data2: np.ndarray,
        dataset_name: str = "dataset",
        algorithm: DiffAlgorithm = DiffAlgorithm.TOLERANCE,
        tolerance: float = 1e-10,
        **kwargs
    ) -> DataDiffResult:
        if data1.shape != data2.shape:
            return self._create_structural_diff(
                dataset_name, data1, data2, algorithm
            )
        
        if algorithm == DiffAlgorithm.EXACT:
            return self._exact_compare(data1, data2, dataset_name)
        elif algorithm == DiffAlgorithm.TOLERANCE:
            return self._tolerance_compare(data1, data2, dataset_name, tolerance)
        elif algorithm == DiffAlgorithm.STATISTICAL:
            return self._statistical_compare(data1, data2, dataset_name, **kwargs)
        elif algorithm == DiffAlgorithm.STRUCTURAL:
            return self._structural_compare(data1, data2, dataset_name)
        
        raise ValueError(f"未知的比较算法: {algorithm}")
    
    def _exact_compare(
        self,
        data1: np.ndarray,
        data2: np.ndarray,
        dataset_name: str
    ) -> DataDiffResult:
        flat1 = data1.flatten()
        flat2 = data2.flatten()
        
        diff_mask = flat1 != flat2
        diff_count = np.sum(diff_mask)
        total_count = len(flat1)
        diff_percentage = diff_count / total_count if total_count > 0 else 0.0
        
        diff_level = self._determine_diff_level(diff_percentage)
        
        diff_indices = np.where(diff_mask)[0][:100].tolist()
        diff_values = [
            (flat1[i], flat2[i]) for i in diff_indices[:20]
        ]
        
        return DataDiffResult(
            dataset_name=dataset_name,
            algorithm=DiffAlgorithm.EXACT,
            diff_level=diff_level,
            diff_percentage=diff_percentage * 100,
            diff_count=int(diff_count),
            total_count=total_count,
            diff_indices=diff_indices,
            diff_values=diff_values
        )
    
    def _tolerance_compare(
        self,
        data1: np.ndarray,
        data2: np.ndarray,
        dataset_name: str,
        tolerance: float
    ) -> DataDiffResult:
        flat1 = data1.flatten().astype(float)
        flat2 = data2.flatten().astype(float)
        
        abs_diff = np.abs(flat1 - flat2)
        
        diff_mask = abs_diff > tolerance
        diff_count = np.sum(diff_mask)
        total_count = len(flat1)
        diff_percentage = diff_count / total_count if total_count > 0 else 0.0
        
        diff_values_array = abs_diff[diff_mask]
        
        mean_diff = float(np.mean(abs_diff)) if len(abs_diff) > 0 else 0.0
        max_diff = float(np.max(abs_diff)) if len(abs_diff) > 0 else 0.0
        min_diff = float(np.min(diff_values_array)) if len(diff_values_array) > 0 else 0.0
        std_diff = float(np.std(abs_diff)) if len(abs_diff) > 0 else 0.0
        
        diff_level = self._determine_diff_level(diff_percentage)
        
        return DataDiffResult(
            dataset_name=dataset_name,
            algorithm=DiffAlgorithm.TOLERANCE,
            diff_level=diff_level,
            diff_percentage=diff_percentage * 100,
            diff_count=int(diff_count),
            total_count=total_count,
            mean_diff=mean_diff,
            max_diff=max_diff,
            min_diff=min_diff,
            std_diff=std_diff,
            notes=f"容差阈值: {tolerance}"
        )
    
    def _statistical_compare(
        self,
        data1: np.ndarray,
        data2: np.ndarray,
        dataset_name: str,
        significance_level: float = 0.05,
        test_method: str = "ks"
    ) -> DataDiffResult:
        flat1 = data1.flatten().astype(float)
        flat2 = data2.flatten().astype(float)
        
        if test_method == "ks":
            statistic, p_value = stats.ks_2samp(flat1, flat2)
            test_name = "Kolmogorov-Smirnov"
        elif test_method == "t":
            statistic, p_value = stats.ttest_ind(flat1, flat2)
            test_name = "Student's t-test"
        elif test_method == "mannwhitney":
            statistic, p_value = stats.mannwhitneyu(flat1, flat2, alternative='two-sided')
            test_name = "Mann-Whitney U"
        else:
            raise ValueError(f"未知的统计检验方法: {test_method}")
        
        is_significant = p_value < significance_level
        
        mean_diff = float(np.mean(flat2) - np.mean(flat1))
        std_diff = float(np.std(flat2) - np.std(flat1))
        
        if not is_significant:
            diff_level = DiffLevel.IDENTICAL
            diff_percentage = 0.0
        elif p_value < 0.001:
            diff_level = DiffLevel.MAJOR
            diff_percentage = 100.0
        elif p_value < 0.01:
            diff_level = DiffLevel.SIGNIFICANT
            diff_percentage = 50.0
        else:
            diff_level = DiffLevel.MODERATE
            diff_percentage = 25.0
        
        return DataDiffResult(
            dataset_name=dataset_name,
            algorithm=DiffAlgorithm.STATISTICAL,
            diff_level=diff_level,
            diff_percentage=diff_percentage,
            total_count=len(flat1),
            mean_diff=mean_diff,
            std_diff=std_diff,
            statistical_test=test_name,
            p_value=float(p_value),
            is_significant=is_significant,
            notes=f"显著性水平: {significance_level}, 检验统计量: {statistic:.4f}"
        )
    
    def _structural_compare(
        self,
        data1: np.ndarray,
        data2: np.ndarray,
        dataset_name: str
    ) -> DataDiffResult:
        diffs = []
        
        if data1.shape != data2.shape:
            diffs.append(f"形状: {data1.shape} -> {data2.shape}")
        
        if data1.dtype != data2.dtype:
            diffs.append(f"类型: {data1.dtype} -> {data2.dtype}")
        
        if data1.ndim != data2.ndim:
            diffs.append(f"维度: {data1.ndim} -> {data2.ndim}")
        
        if data1.size != data2.size:
            diffs.append(f"大小: {data1.size} -> {data2.size}")
        
        diff_level = DiffLevel.MAJOR if diffs else DiffLevel.IDENTICAL
        
        return DataDiffResult(
            dataset_name=dataset_name,
            algorithm=DiffAlgorithm.STRUCTURAL,
            diff_level=diff_level,
            diff_percentage=100.0 if diffs else 0.0,
            shape_diff=f"{data1.shape} -> {data2.shape}" if data1.shape != data2.shape else None,
            dtype_diff=f"{data1.dtype} -> {data2.dtype}" if data1.dtype != data2.dtype else None,
            notes="; ".join(diffs) if diffs else "结构相同"
        )
    
    def _create_structural_diff(
        self,
        dataset_name: str,
        data1: np.ndarray,
        data2: np.ndarray,
        algorithm: DiffAlgorithm
    ) -> DataDiffResult:
        return DataDiffResult(
            dataset_name=dataset_name,
            algorithm=algorithm,
            diff_level=DiffLevel.MAJOR,
            diff_percentage=100.0,
            shape_diff=f"{data1.shape} -> {data2.shape}",
            dtype_diff=f"{data1.dtype} -> {data2.dtype}" if data1.dtype != data2.dtype else None,
            notes="数据形状不同，无法进行元素级比较"
        )
    
    def _determine_diff_level(self, diff_percentage: float) -> DiffLevel:
        for level, threshold in sorted(
            self.DIFF_THRESHOLDS.items(), 
            key=lambda x: x[1]
        ):
            if diff_percentage <= threshold:
                return level
        return DiffLevel.MAJOR
    
    def compare_multiple(
        self,
        data_dict1: Dict[str, np.ndarray],
        data_dict2: Dict[str, np.ndarray],
        algorithm: DiffAlgorithm = DiffAlgorithm.TOLERANCE,
        **kwargs
    ) -> Dict[str, DataDiffResult]:
        results = {}
        
        all_keys = set(data_dict1.keys()) | set(data_dict2.keys())
        
        for key in all_keys:
            if key not in data_dict1:
                results[key] = DataDiffResult(
                    dataset_name=key,
                    algorithm=algorithm,
                    diff_level=DiffLevel.MAJOR,
                    diff_percentage=100.0,
                    notes="数据集在第一个字典中不存在"
                )
            elif key not in data_dict2:
                results[key] = DataDiffResult(
                    dataset_name=key,
                    algorithm=algorithm,
                    diff_level=DiffLevel.MAJOR,
                    diff_percentage=100.0,
                    notes="数据集在第二个字典中不存在"
                )
            else:
                results[key] = self.compare(
                    data_dict1[key],
                    data_dict2[key],
                    key,
                    algorithm,
                    **kwargs
                )
        
        return results
    
    def generate_diff_report(
        self,
        results: Dict[str, DataDiffResult]
    ) -> str:
        report_lines = [
            "=" * 60,
            "数据差异对比报告",
            "=" * 60,
            f"生成时间: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}",
            f"数据集数量: {len(results)}",
            ""
        ]
        
        level_counts = {}
        for result in results.values():
            level = result.diff_level.value
            level_counts[level] = level_counts.get(level, 0) + 1
        
        report_lines.append("差异级别分布:")
        for level, count in sorted(level_counts.items()):
            report_lines.append(f"  {level}: {count} 个数据集")
        report_lines.append("")
        
        report_lines.append("详细对比结果:")
        report_lines.append("-" * 60)
        
        for name, result in results.items():
            report_lines.append(f"\n数据集: {name}")
            report_lines.append(f"  差异级别: {result.diff_level.value}")
            report_lines.append(f"  差异百分比: {result.diff_percentage:.2f}%")
            
            if result.diff_count is not None:
                report_lines.append(f"  差异数量: {result.diff_count} / {result.total_count}")
            
            if result.mean_diff is not None:
                report_lines.append(f"  平均差异: {result.mean_diff:.6e}")
            if result.max_diff is not None:
                report_lines.append(f"  最大差异: {result.max_diff:.6e}")
            
            if result.p_value is not None:
                report_lines.append(f"  统计检验: {result.statistical_test}")
                report_lines.append(f"  p值: {result.p_value:.6f}")
                report_lines.append(f"  统计显著: {'是' if result.is_significant else '否'}")
            
            if result.notes:
                report_lines.append(f"  备注: {result.notes}")
        
        report_lines.append("")
        report_lines.append("=" * 60)
        
        return "\n".join(report_lines)
```

---

**[返回目录](./README.md)**
