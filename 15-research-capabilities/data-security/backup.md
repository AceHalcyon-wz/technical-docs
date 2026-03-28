## 📌 元数据
- 文档版本：v2.1.0
- 最后更新：2026-03-28
- 检索标签：#数据安全 #数据备份 #增量备份 #全量备份 #备份验证 #文件变更追踪 #备份策略
- 关联模块：HDF5存储、恢复与校验、backend.services.backup
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

# 数据自动备份机制

**版本**: v2.1.0  
**更新日期**: 2026-03-28  
**核心模块**: backend.services.backup  
**技术栈**: Pydantic 2.5+, APScheduler 3.10+

---

[返回模块首页](./README.md) | [下一节：恢复与校验](./recovery-checksum.md)

---

## 目录

- [增量备份](#增量备份)
  - [增量备份策略](#增量备份策略)
- [全量备份](#全量备份)
  - [全量备份实现](#全量备份实现)
- [备份验证](#备份验证)
  - [备份验证服务](#备份验证服务)

---

## 增量备份

### 增量备份策略

```python
"""
文件名: incremental_backup.py
路径: backend/services/backup/incremental_backup.py
功能: 增量备份服务，基于文件变更追踪实现高效备份
作者: Agent
创建日期: 2026-03-28
依赖: Pydantic 2.5+, APScheduler 3.10+
"""

from typing import Dict, List, Optional, Set
from pathlib import Path
from datetime import datetime
from pydantic import BaseModel, Field
import hashlib
import json
import tarfile
import logging

logger = logging.getLogger(__name__)


class FileChangeRecord(BaseModel):
    """文件变更记录"""
    
    filepath: str = Field(..., description="文件路径")
    last_modified: datetime = Field(..., description="最后修改时间")
    file_size: int = Field(..., description="文件大小")
    checksum: str = Field(..., description="文件校验和")
    change_type: str = Field(..., description="变更类型 (created/modified/deleted)")


class IncrementalBackupConfig(BaseModel):
    """增量备份配置"""
    
    enabled: bool = Field(default=True, description="是否启用")
    interval_minutes: int = Field(default=60, description="备份间隔（分钟）")
    max_incremental_backups: int = Field(default=24, description="最大增量备份数量")
    backup_dir: str = Field(..., description="备份目录")
    compress: bool = Field(default=True, description="是否压缩")
    compression_level: int = Field(default=6, description="压缩级别")


class IncrementalBackupService:
    """
    增量备份服务。
    
    基于 **文件变更追踪** 实现增量备份，仅备份自上次备份以来
    发生变化的文件，大幅减少备份时间和存储空间。
    """
    
    CHANGE_TRACKING_FILE = "change_tracking.json"
    
    def __init__(self, config: IncrementalBackupConfig):
        """
        初始化增量备份服务。
        
        Args:
            config: 增量备份配置
        """
        self.config = config
        self._change_records: Dict[str, FileChangeRecord] = {}
        self._last_backup_time: Optional[datetime] = None
        self._load_change_tracking()
    
    def _load_change_tracking(self) -> None:
        """加载变更追踪记录"""
        tracking_file = Path(self.config.backup_dir) / self.CHANGE_TRACKING_FILE
        
        if tracking_file.exists():
            try:
                with open(tracking_file, 'r') as f:
                    data = json.load(f)
                    self._last_backup_time = datetime.fromisoformat(data.get("last_backup_time", ""))
                    for filepath, record in data.get("records", {}).items():
                        record["last_modified"] = datetime.fromisoformat(record["last_modified"])
                        self._change_records[filepath] = FileChangeRecord(**record)
                logger.info(f"已加载变更追踪记录: {len(self._change_records)} 条")
            except Exception as e:
                logger.error(f"加载变更追踪记录失败: {str(e)}", exc_info=True)
    
    def _save_change_tracking(self) -> None:
        """保存变更追踪记录"""
        tracking_file = Path(self.config.backup_dir) / self.CHANGE_TRACKING_FILE
        tracking_file.parent.mkdir(parents=True, exist_ok=True)
        
        data = {
            "last_backup_time": self._last_backup_time.isoformat() if self._last_backup_time else None,
            "records": {
                filepath: {
                    "filepath": record.filepath,
                    "last_modified": record.last_modified.isoformat(),
                    "file_size": record.file_size,
                    "checksum": record.checksum,
                    "change_type": record.change_type
                }
                for filepath, record in self._change_records.items()
            }
        }
        
        with open(tracking_file, 'w') as f:
            json.dump(data, f, indent=2)
    
    def detect_changes(self, source_paths: List[Path]) -> List[FileChangeRecord]:
        """
        检测文件变更。
        
        Args:
            source_paths: 源路径列表
        
        Returns:
            List[FileChangeRecord]: 变更记录列表
        """
        changes = []
        current_files: Set[str] = set()
        
        for source_path in source_paths:
            if not source_path.exists():
                continue
            
            if source_path.is_file():
                files = [source_path]
            else:
                files = list(source_path.rglob("*"))
            
            for filepath in files:
                if not filepath.is_file():
                    continue
                
                filepath_str = str(filepath)
                current_files.add(filepath_str)
                
                checksum = self._calculate_file_checksum(filepath)
                stat = filepath.stat()
                
                if filepath_str not in self._change_records:
                    changes.append(FileChangeRecord(
                        filepath=filepath_str,
                        last_modified=datetime.fromtimestamp(stat.st_mtime),
                        file_size=stat.st_size,
                        checksum=checksum,
                        change_type="created"
                    ))
                else:
                    old_record = self._change_records[filepath_str]
                    if (checksum != old_record.checksum or
                        stat.st_size != old_record.file_size):
                        changes.append(FileChangeRecord(
                            filepath=filepath_str,
                            last_modified=datetime.fromtimestamp(stat.st_mtime),
                            file_size=stat.st_size,
                            checksum=checksum,
                            change_type="modified"
                        ))
        
        for filepath in set(self._change_records.keys()) - current_files:
            old_record = self._change_records[filepath]
            changes.append(FileChangeRecord(
                filepath=filepath,
                last_modified=datetime.now(),
                file_size=0,
                checksum="",
                change_type="deleted"
            ))
        
        return changes
    
    def execute_backup(
        self,
        source_paths: List[Path],
        backup_id: str
    ) -> Path:
        """
        执行增量备份。
        
        Args:
            source_paths: 源路径列表
            backup_id: 备份ID
        
        Returns:
            Path: 备份文件路径
        
        安全约束:
            1. 备份前必须检测变更
            2. 备份后必须验证完整性
            3. 备份失败必须回滚
        """
        logger.info(f"开始增量备份: {backup_id}")
        
        changes = self.detect_changes(source_paths)
        
        if not changes:
            logger.info("无文件变更，跳过备份")
            return None
        
        backup_dir = Path(self.config.backup_dir)
        backup_dir.mkdir(parents=True, exist_ok=True)
        
        if self.config.compress:
            backup_path = backup_dir / f"{backup_id}.tar.gz"
        else:
            backup_path = backup_dir / backup_id
            backup_path.mkdir(parents=True, exist_ok=True)
        
        try:
            if self.config.compress:
                self._create_compressed_backup(changes, backup_path)
            else:
                self._create_uncompressed_backup(changes, backup_path)
            
            for change in changes:
                if change.change_type == "deleted":
                    if change.filepath in self._change_records:
                        del self._change_records[change.filepath]
                else:
                    self._change_records[change.filepath] = change
            
            self._last_backup_time = datetime.now()
            self._save_change_tracking()
            
            if not self._verify_backup(backup_path, changes):
                raise RuntimeError("备份验证失败")
            
            logger.info(f"增量备份完成: {backup_path}, 变更文件数: {len(changes)}")
            return backup_path
        
        except Exception as e:
            logger.error(f"增量备份失败: {str(e)}", exc_info=True)
            if backup_path.exists():
                if backup_path.is_file():
                    backup_path.unlink()
                else:
                    import shutil
                    shutil.rmtree(backup_path)
            raise
    
    def _create_compressed_backup(
        self,
        changes: List[FileChangeRecord],
        backup_path: Path
    ) -> None:
        """创建压缩备份"""
        with tarfile.open(backup_path, "w:gz", compresslevel=self.config.compression_level) as tar:
            for change in changes:
                if change.change_type == "deleted":
                    continue
                
                filepath = Path(change.filepath)
                if filepath.exists():
                    tar.add(filepath, arcname=filepath.name)
    
    def _create_uncompressed_backup(
        self,
        changes: List[FileChangeRecord],
        backup_path: Path
    ) -> None:
        """创建非压缩备份"""
        import shutil
        
        for change in changes:
            if change.change_type == "deleted":
                continue
            
            filepath = Path(change.filepath)
            if filepath.exists():
                dest = backup_path / filepath.name
                shutil.copy2(filepath, dest)
    
    def _verify_backup(
        self,
        backup_path: Path,
        changes: List[FileChangeRecord]
    ) -> bool:
        """验证备份完整性"""
        try:
            if backup_path.suffix == ".gz":
                with tarfile.open(backup_path, 'r:gz') as tar:
                    members = tar.getnames()
                    for change in changes:
                        if change.change_type != "deleted":
                            if Path(change.filepath).name not in members:
                                logger.error(f"备份缺少文件: {change.filepath}")
                                return False
            
            return True
        
        except Exception as e:
            logger.error(f"备份验证失败: {str(e)}", exc_info=True)
            return False
    
    def _calculate_file_checksum(self, filepath: Path) -> str:
        """计算文件校验和"""
        hasher = hashlib.sha256()
        with open(filepath, 'rb') as f:
            for chunk in iter(lambda: f.read(8192), b''):
                hasher.update(chunk)
        return hasher.hexdigest()
```

---

## 全量备份

### 全量备份实现

```python
"""
文件名: full_backup.py
路径: backend/services/backup/full_backup.py
功能: 全量备份服务，实现完整数据备份和验证
作者: Agent
创建日期: 2026-03-28
依赖: Pydantic 2.5+, APScheduler 3.10+
"""

from typing import List, Optional
from pathlib import Path
from datetime import datetime
from pydantic import BaseModel, Field
import tarfile
import shutil
import hashlib
import logging

logger = logging.getLogger(__name__)


class FullBackupConfig(BaseModel):
    """全量备份配置"""
    
    enabled: bool = Field(default=True, description="是否启用")
    interval_hours: int = Field(default=24, description="备份间隔（小时）")
    max_backups: int = Field(default=7, description="最大备份数量")
    retention_days: int = Field(default=30, description="保留天数")
    backup_dir: str = Field(..., description="备份目录")
    compress: bool = Field(default=True, description="是否压缩")
    compression_level: int = Field(default=6, description="压缩级别")
    verify_after_backup: bool = Field(default=True, description="备份后是否验证")


class FullBackupService:
    """
    全量备份服务。
    
    实现完整的数据备份，包含所有文件和元数据，
    支持 **压缩存储** 和 **完整性验证**。
    """
    
    def __init__(self, config: FullBackupConfig):
        """
        初始化全量备份服务。
        
        Args:
            config: 全量备份配置
        """
        self.config = config
    
    def execute_backup(
        self,
        source_paths: List[Path],
        backup_id: str
    ) -> Path:
        """
        执行全量备份。
        
        Args:
            source_paths: 源路径列表
            backup_id: 备份ID
        
        Returns:
            Path: 备份文件路径
        
        安全约束:
            1. 备份前必须检查磁盘空间
            2. 备份后必须验证完整性
            3. 备份失败必须清理临时文件
        """
        logger.info(f"开始全量备份: {backup_id}")
        start_time = datetime.now()
        
        backup_dir = Path(self.config.backup_dir)
        backup_dir.mkdir(parents=True, exist_ok=True)
        
        if self.config.compress:
            backup_path = backup_dir / f"{backup_id}.tar.gz"
        else:
            backup_path = backup_dir / backup_id
            backup_path.mkdir(parents=True, exist_ok=True)
        
        try:
            self._check_disk_space(source_paths, backup_dir)
            
            if self.config.compress:
                self._create_compressed_backup(source_paths, backup_path)
            else:
                self._create_uncompressed_backup(source_paths, backup_path)
            
            if self.config.verify_after_backup:
                if not self._verify_backup(backup_path, source_paths):
                    raise RuntimeError("备份验证失败")
            
            backup_size = backup_path.stat().st_size if backup_path.is_file() else sum(
                f.stat().st_size for f in backup_path.rglob("*") if f.is_file()
            )
            
            duration = (datetime.now() - start_time).total_seconds()
            logger.info(f"全量备份完成: {backup_path}, 大小: {backup_size / 1024 / 1024:.2f} MB, 耗时: {duration:.2f}s")
            
            return backup_path
        
        except Exception as e:
            logger.error(f"全量备份失败: {str(e)}", exc_info=True)
            if backup_path.exists():
                if backup_path.is_file():
                    backup_path.unlink()
                else:
                    shutil.rmtree(backup_path)
            raise
    
    def _check_disk_space(
        self,
        source_paths: List[Path],
        backup_dir: Path
    ) -> None:
        """检查磁盘空间"""
        source_size = 0
        for source_path in source_paths:
            if source_path.exists():
                if source_path.is_file():
                    source_size += source_path.stat().st_size
                else:
                    source_size += sum(f.stat().st_size for f in source_path.rglob("*") if f.is_file())
        
        import os
        stat = os.statvfs(backup_dir.parent)
        available_space = stat.f_frsize * stat.f_bavail
        
        required_space = source_size * 2
        
        if available_space < required_space:
            raise RuntimeError(
                f"磁盘空间不足: 需要 {required_space / 1024 / 1024:.2f} MB, "
                f"可用 {available_space / 1024 / 1024:.2f} MB"
            )
    
    def _create_compressed_backup(
        self,
        source_paths: List[Path],
        backup_path: Path
    ) -> None:
        """创建压缩备份"""
        with tarfile.open(backup_path, "w:gz", compresslevel=self.config.compression_level) as tar:
            for source_path in source_paths:
                if source_path.exists():
                    tar.add(source_path, arcname=source_path.name)
    
    def _create_uncompressed_backup(
        self,
        source_paths: List[Path],
        backup_path: Path
    ) -> None:
        """创建非压缩备份"""
        for source_path in source_paths:
            if source_path.exists():
                if source_path.is_file():
                    shutil.copy2(source_path, backup_path / source_path.name)
                else:
                    shutil.copytree(source_path, backup_path / source_path.name)
    
    def _verify_backup(
        self,
        backup_path: Path,
        source_paths: List[Path]
    ) -> bool:
        """验证备份完整性"""
        try:
            if backup_path.suffix == ".gz":
                with tarfile.open(backup_path, 'r:gz') as tar:
                    members = tar.getnames()
                    
                    for source_path in source_paths:
                        if source_path.exists():
                            if source_path.name not in members:
                                logger.error(f"备份缺少文件: {source_path}")
                                return False
                            
                            for member in tar.getmembers():
                                if member.name == source_path.name:
                                    if source_path.is_file():
                                        if member.size != source_path.stat().st_size:
                                            logger.error(f"备份文件大小不匹配: {source_path}")
                                            return False
                                    break
            else:
                for source_path in source_paths:
                    if source_path.exists():
                        dest = backup_path / source_path.name
                        if not dest.exists():
                            logger.error(f"备份缺少文件: {source_path}")
                            return False
                        
                        if source_path.is_file():
                            if dest.stat().st_size != source_path.stat().st_size:
                                logger.error(f"备份文件大小不匹配: {source_path}")
                                return False
            
            logger.info("备份验证通过")
            return True
        
        except Exception as e:
            logger.error(f"备份验证失败: {str(e)}", exc_info=True)
            return False
    
    def cleanup_old_backups(self) -> int:
        """
        清理旧备份。
        
        Returns:
            int: 清理的备份数量
        """
        backup_dir = Path(self.config.backup_dir)
        
        if not backup_dir.exists():
            return 0
        
        backups = sorted(
            backup_dir.glob("BACKUP_FULL_*"),
            key=lambda p: p.stat().st_mtime,
            reverse=True
        )
        
        cleaned = 0
        
        while len(backups) > self.config.max_backups:
            old_backup = backups.pop()
            if old_backup.is_file():
                old_backup.unlink()
            else:
                shutil.rmtree(old_backup)
            cleaned += 1
            logger.info(f"删除旧备份: {old_backup}")
        
        cutoff_time = datetime.now().timestamp() - self.config.retention_days * 86400
        for backup in backups:
            if backup.stat().st_mtime < cutoff_time:
                if backup.is_file():
                    backup.unlink()
                else:
                    shutil.rmtree(backup)
                cleaned += 1
                logger.info(f"删除过期备份: {backup}")
        
        return cleaned
```

---

## 备份验证

### 备份验证服务

```python
"""
文件名: backup_verification.py
路径: backend/services/backup/backup_verification.py
功能: 备份验证服务，确保备份数据的完整性和可恢复性
作者: Agent
创建日期: 2026-03-28
依赖: Pydantic 2.5+, h5py 3.10+
"""

from typing import List, Dict, Any, Optional
from pathlib import Path
from datetime import datetime
from pydantic import BaseModel, Field
import hashlib
import tarfile
import h5py
import sqlite3
import logging
import json

logger = logging.getLogger(__name__)


class VerificationResult(BaseModel):
    """验证结果"""
    
    backup_path: str = Field(..., description="备份路径")
    verification_time: datetime = Field(default_factory=datetime.now, description="验证时间")
    passed: bool = Field(..., description="是否通过")
    errors: List[str] = Field(default_factory=list, description="错误列表")
    warnings: List[str] = Field(default_factory=list, description="警告列表")
    details: Dict[str, Any] = Field(default_factory=dict, description="详细信息")


class BackupVerificationService:
    """
    备份验证服务。
    
    提供备份完整性验证、可恢复性测试、数据一致性检查能力，
    确保备份数据在需要时可以成功恢复。
    """
    
    def __init__(self):
        """初始化备份验证服务"""
        pass
    
    def verify_backup(
        self,
        backup_path: Path,
        expected_checksum: Optional[str] = None
    ) -> VerificationResult:
        """
        验证备份完整性。
        
        Args:
            backup_path: 备份路径
            expected_checksum: 预期校验和
        
        Returns:
            VerificationResult: 验证结果
        
        安全约束:
            1. 验证过程不修改备份文件
            2. 验证失败必须详细记录错误信息
        """
        result = VerificationResult(
            backup_path=str(backup_path),
            passed=True
        )
        
        if not backup_path.exists():
            result.passed = False
            result.errors.append(f"备份文件不存在: {backup_path}")
            return result
        
        if backup_path.is_file():
            if backup_path.stat().st_size == 0:
                result.passed = False
                result.errors.append("备份文件为空")
                return result
        
        if expected_checksum:
            actual_checksum = self._calculate_checksum(backup_path)
            if actual_checksum != expected_checksum:
                result.passed = False
                result.errors.append(f"校验和不匹配: 预期 {expected_checksum}, 实际 {actual_checksum}")
            result.details["checksum"] = actual_checksum
        
        if backup_path.suffix == ".gz":
            self._verify_tarball(backup_path, result)
        elif backup_path.is_dir():
            self._verify_directory(backup_path, result)
        
        self._verify_file_contents(backup_path, result)
        
        return result
    
    def _verify_tarball(
        self,
        backup_path: Path,
        result: VerificationResult
    ) -> None:
        """验证tarball备份"""
        try:
            with tarfile.open(backup_path, 'r:gz') as tar:
                members = tar.getmembers()
                result.details["file_count"] = len(members)
                result.details["total_size"] = sum(m.size for m in members)
                
                for member in members:
                    if member.isfile() and member.size < 0:
                        result.warnings.append(f"可疑文件大小: {member.name}")
        
        except Exception as e:
            result.passed = False
            result.errors.append(f"无法打开tarball: {str(e)}")
    
    def _verify_directory(
        self,
        backup_path: Path,
        result: VerificationResult
    ) -> None:
        """验证目录备份"""
        try:
            files = list(backup_path.rglob("*"))
            file_count = sum(1 for f in files if f.is_file())
            total_size = sum(f.stat().st_size for f in files if f.is_file())
            
            result.details["file_count"] = file_count
            result.details["total_size"] = total_size
        
        except Exception as e:
            result.passed = False
            result.errors.append(f"无法遍历目录: {str(e)}")
    
    def _verify_file_contents(
        self,
        backup_path: Path,
        result: VerificationResult
    ) -> None:
        """验证文件内容"""
        if backup_path.suffix == ".gz":
            with tarfile.open(backup_path, 'r:gz') as tar:
                files = [Path(m.name) for m in tar.getmembers() if m.isfile()]
        else:
            files = list(backup_path.rglob("*")) if backup_path.is_dir() else [backup_path]
        
        for filepath in files:
            if filepath.suffix == ".h5":
                self._verify_hdf5_file(backup_path, filepath, result)
            elif filepath.suffix == ".db":
                self._verify_sqlite_file(backup_path, filepath, result)
    
    def _verify_hdf5_file(
        self,
        backup_path: Path,
        filepath: Path,
        result: VerificationResult
    ) -> None:
        """验证HDF5文件"""
        try:
            if backup_path.suffix == ".gz":
                import tempfile
                with tempfile.NamedTemporaryFile(suffix=".h5", delete=False) as tmp:
                    tmp_path = Path(tmp.name)
                
                with tarfile.open(backup_path, 'r:gz') as tar:
                    member = tar.getmember(str(filepath))
                    with open(tmp_path, 'wb') as f:
                        f.write(tar.extractfile(member).read())
                
                file_to_check = tmp_path
            else:
                file_to_check = backup_path / filepath if backup_path.is_dir() else filepath
            
            with h5py.File(file_to_check, 'r') as f:
                if not f.id:
                    result.passed = False
                    result.errors.append(f"HDF5文件无法打开: {filepath}")
                    return
                
                required_datasets = ["measurement/field", "measurement/moment"]
                for dataset_name in required_datasets:
                    if dataset_name not in f:
                        result.warnings.append(f"HDF5文件缺少数据集: {dataset_name}")
                
                if "checksums" in f:
                    stored_checksum = f["checksums"].attrs.get("file_checksum")
                    if stored_checksum:
                        current_checksum = self._calculate_hdf5_checksum(f)
                        if current_checksum != stored_checksum:
                            result.passed = False
                            result.errors.append(f"HDF5文件校验和不匹配: {filepath}")
            
            if backup_path.suffix == ".gz" and tmp_path.exists():
                tmp_path.unlink()
        
        except Exception as e:
            result.passed = False
            result.errors.append(f"HDF5文件验证失败: {filepath}, 错误: {str(e)}")
    
    def _verify_sqlite_file(
        self,
        backup_path: Path,
        filepath: Path,
        result: VerificationResult
    ) -> None:
        """验证SQLite文件"""
        try:
            if backup_path.suffix == ".gz":
                import tempfile
                with tempfile.NamedTemporaryFile(suffix=".db", delete=False) as tmp:
                    tmp_path = Path(tmp.name)
                
                with tarfile.open(backup_path, 'r:gz') as tar:
                    member = tar.getmember(str(filepath))
                    with open(tmp_path, 'wb') as f:
                        f.write(tar.extractfile(member).read())
                
                file_to_check = tmp_path
            else:
                file_to_check = backup_path / filepath if backup_path.is_dir() else filepath
            
            conn = sqlite3.connect(str(file_to_check))
            cursor = conn.cursor()
            cursor.execute("PRAGMA integrity_check")
            check_result = cursor.fetchone()
            conn.close()
            
            if check_result[0] != "ok":
                result.passed = False
                result.errors.append(f"SQLite完整性检查失败: {filepath}, 结果: {check_result[0]}")
            
            if backup_path.suffix == ".gz" and tmp_path.exists():
                tmp_path.unlink()
        
        except Exception as e:
            result.passed = False
            result.errors.append(f"SQLite文件验证失败: {filepath}, 错误: {str(e)}")
    
    def _calculate_checksum(self, filepath: Path) -> str:
        """计算文件校验和"""
        hasher = hashlib.sha256()
        with open(filepath, 'rb') as f:
            for chunk in iter(lambda: f.read(8192), b''):
                hasher.update(chunk)
        return hasher.hexdigest()
    
    def _calculate_hdf5_checksum(self, file: h5py.File) -> str:
        """计算HDF5文件校验和"""
        hasher = hashlib.sha256()
        
        def visitor(name, obj):
            if isinstance(obj, h5py.Dataset):
                hasher.update(obj[:].tobytes())
        
        file.visititems(visitor)
        
        return hasher.hexdigest()
    
    def generate_verification_report(
        self,
        results: List[VerificationResult]
    ) -> Dict[str, Any]:
        """
        生成验证报告。
        
        Args:
            results: 验证结果列表
        
        Returns:
            Dict[str, Any]: 验证报告
        """
        report = {
            "timestamp": datetime.now().isoformat(),
            "total_backups": len(results),
            "passed_backups": sum(1 for r in results if r.passed),
            "failed_backups": sum(1 for r in results if not r.passed),
            "total_errors": sum(len(r.errors) for r in results),
            "total_warnings": sum(len(r.warnings) for r in results),
            "details": []
        }
        
        for result in results:
            report["details"].append({
                "backup_path": result.backup_path,
                "passed": result.passed,
                "errors": result.errors,
                "warnings": result.warnings,
                "verification_time": result.verification_time.isoformat()
            })
        
        return report
```

---

## 相关文档

- [返回模块首页](./README.md)
- [下一节：恢复与校验](./recovery-checksum.md)
- [HDF5分块存储](./hdf5-storage.md)

---

## 关联上下文

### 上游依赖
- **HDF5分块存储**：提供数据存储文件，详见 [HDF5分块存储](./hdf5-storage.md)
- **实验管理层**：提供实验数据目录，详见 [实验全生命周期管理](../experiment-lifecycle/README.md)

### 下游应用
- **恢复与校验**：使用备份数据进行恢复，详见 [恢复与校验](./recovery-checksum.md)
- **监控告警**：接收备份异常告警，详见 [监控告警](../../10-部署运维/监控告警.md)

### 相关技能
- `cauc-sep-data-lifecycle`：实验生命周期管理技能，包含数据备份配置

---

## 版本信息

| 项目 | 版本 |
|------|------|
| 文档版本 | v2.1.0 |
| 最后更新 | 2026-03-28 |
| 维护团队 | CAUC-SEP 开发团队 |
| 技术栈 | Pydantic 2.5+, APScheduler 3.10+ |

---

## 更新日志

| 版本 | 日期 | 说明 |
|------|------|------|
| v2.1.0 | 2026-03-28 | 增补元数据块、加粗核心术语、添加关联上下文 |
| v2.0.0 | 2026-03-28 | 初始版本，建立数据备份机制文档框架 |
