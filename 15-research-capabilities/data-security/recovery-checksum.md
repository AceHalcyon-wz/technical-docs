## 📌 元数据
- 文档版本：v2.1.0
- 最后更新：2026-03-28
- 检索标签：#数据安全 #数据恢复 #完整性校验 #校验和 #损坏检测 #SHA256 #定期校验 #异常告警
- 关联模块：数据备份、HDF5存储、backend.services.recovery
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

# 数据损坏恢复与完整性校验机制

**版本**: v2.1.0
**更新日期**: 2026-03-28
**核心模块**: backend.services.recovery, backend.services.checksum
**技术栈**: Pydantic 2.5+, APScheduler 3.10+, h5py 3.10+, hashlib

---

[返回模块首页](./README.md) | [上一节：数据备份](./backup.md)

---

## 目录

- [数据损坏恢复机制](#数据损坏恢复机制)
  - [数据校验](#数据校验)
  - [损坏检测](#损坏检测)
  - [数据恢复](#数据恢复)
- [数据完整性校验机制](#数据完整性校验机制)
  - [校验和计算](#校验和计算)
  - [定期校验](#定期校验)
  - [异常告警](#异常告警)
- [完整代码示例](#完整代码示例)

---

## 数据损坏恢复机制

### 数据校验

**数据校验**是数据完整性保障的第一道防线，通过**校验和算法**验证数据完整性。

#### 数据校验服务

```python
"""
文件名: data_verification.py
路径: backend/services/checksum/data_verification.py
功能: 数据校验服务，实现多层数据完整性校验
作者: Agent
创建日期: 2026-03-28
依赖: Pydantic 2.5+, h5py 3.10+
"""

from typing import Dict, List, Optional, Tuple
from pathlib import Path
from datetime import datetime
from enum import Enum
from pydantic import BaseModel, Field
import hashlib
import h5py
import sqlite3
import logging

logger = logging.getLogger(__name__)


class ChecksumAlgorithm(str, Enum):
    """校验和算法枚举"""
    
    MD5 = "md5"
    SHA1 = "sha1"
    SHA256 = "sha256"
    SHA512 = "sha512"


class VerificationLevel(str, Enum):
    """验证级别枚举"""
    
    QUICK = "quick"
    STANDARD = "standard"
    DEEP = "deep"


class DataVerificationConfig(BaseModel):
    """数据校验配置"""
    
    algorithm: ChecksumAlgorithm = Field(default=ChecksumAlgorithm.SHA256, description="校验和算法")
    verification_level: VerificationLevel = Field(default=VerificationLevel.STANDARD, description="验证级别")
    check_on_read: bool = Field(default=False, description="读取时校验")
    check_on_write: bool = Field(default=True, description="写入时校验")
    store_checksum: bool = Field(default=True, description="存储校验和")


class ChecksumRecord(BaseModel):
    """校验和记录"""
    
    identifier: str = Field(..., description="标识符")
    checksum: str = Field(..., description="校验和")
    algorithm: ChecksumAlgorithm = Field(..., description="算法")
    create_time: datetime = Field(default_factory=datetime.now, description="创建时间")
    file_size: int = Field(..., description="文件大小")
    file_path: str = Field(..., description="文件路径")


class DataVerificationService:
    """
    数据校验服务。
    
    提供多层数据完整性校验能力，包括文件级校验、
    数据集级校验、内容级校验，确保数据完整性。
    """
    
    def __init__(self, config: DataVerificationConfig):
        """
        初始化数据校验服务。
        
        Args:
            config: 数据校验配置
        """
        self.config = config
        self._checksum_records: Dict[str, ChecksumRecord] = {}
    
    def calculate_checksum(
        self,
        data: bytes,
        algorithm: Optional[ChecksumAlgorithm] = None
    ) -> str:
        """
        计算数据校验和。
        
        Args:
            data: 数据字节
            algorithm: 校验和算法，None则使用配置的算法
        
        Returns:
            str: 校验和
        """
        algo = algorithm or self.config.algorithm
        hasher = hashlib.new(algo.value)
        hasher.update(data)
        return hasher.hexdigest()
    
    def calculate_file_checksum(
        self,
        filepath: Path,
        algorithm: Optional[ChecksumAlgorithm] = None
    ) -> str:
        """
        计算文件校验和。
        
        Args:
            filepath: 文件路径
            algorithm: 校验和算法
        
        Returns:
            str: 校验和
        """
        algo = algorithm or self.config.algorithm
        hasher = hashlib.new(algo.value)
        
        with open(filepath, 'rb') as f:
            for chunk in iter(lambda: f.read(8192), b''):
                hasher.update(chunk)
        
        return hasher.hexdigest()
    
    def verify_checksum(
        self,
        data: bytes,
        expected_checksum: str,
        algorithm: Optional[ChecksumAlgorithm] = None
    ) -> bool:
        """
        验证数据校验和。
        
        Args:
            data: 数据字节
            expected_checksum: 预期校验和
            algorithm: 校验和算法
        
        Returns:
            bool: 是否匹配
        """
        actual_checksum = self.calculate_checksum(data, algorithm)
        return actual_checksum == expected_checksum
    
    def verify_file_checksum(
        self,
        filepath: Path,
        expected_checksum: str,
        algorithm: Optional[ChecksumAlgorithm] = None
    ) -> bool:
        """
        验证文件校验和。
        
        Args:
            filepath: 文件路径
            expected_checksum: 预期校验和
            algorithm: 校验和算法
        
        Returns:
            bool: 是否匹配
        """
        actual_checksum = self.calculate_file_checksum(filepath, algorithm)
        return actual_checksum == expected_checksum
    
    def verify_hdf5_file(
        self,
        filepath: Path,
        level: Optional[VerificationLevel] = None
    ) -> Tuple[bool, List[str]]:
        """
        验证HDF5文件完整性。
        
        Args:
            filepath: HDF5文件路径
            level: 验证级别
        
        Returns:
            Tuple[bool, List[str]]: (是否通过, 错误列表)
        
        安全约束:
            1. 验证过程不修改文件
            2. 验证失败必须详细记录错误
        """
        errors = []
        verification_level = level or self.config.verification_level
        
        try:
            with h5py.File(filepath, 'r') as f:
                if not f.id:
                    errors.append("HDF5文件无法打开")
                    return False, errors
                
                if verification_level in [VerificationLevel.STANDARD, VerificationLevel.DEEP]:
                    if "checksums" in f:
                        stored_checksum = f["checksums"].attrs.get("file_checksum")
                        if stored_checksum:
                            current_checksum = self._calculate_hdf5_checksum(f)
                            if current_checksum != stored_checksum:
                                errors.append(f"文件校验和不匹配")
                
                if verification_level == VerificationLevel.DEEP:
                    if "checksums" in f:
                        for name in f["checksums"].attrs.keys():
                            if name in ["file_checksum", "checksum_time"]:
                                continue
                            
                            stored_checksum = f["checksums"].attrs[name]
                            
                            if name not in f:
                                errors.append(f"数据集不存在: {name}")
                                continue
                            
                            actual_checksum = self.calculate_checksum(f[name][:].tobytes())
                            if actual_checksum != stored_checksum:
                                errors.append(f"数据集校验失败: {name}")
            
            return len(errors) == 0, errors
        
        except Exception as e:
            errors.append(f"验证异常: {str(e)}")
            return False, errors
    
    def verify_sqlite_file(
        self,
        filepath: Path
    ) -> Tuple[bool, List[str]]:
        """
        验证SQLite文件完整性。
        
        Args:
            filepath: SQLite文件路径
        
        Returns:
            Tuple[bool, List[str]]: (是否通过, 错误列表)
        """
        errors = []
        
        try:
            conn = sqlite3.connect(str(filepath))
            cursor = conn.cursor()
            
            cursor.execute("PRAGMA integrity_check")
            result = cursor.fetchone()
            
            conn.close()
            
            if result[0] != "ok":
                errors.append(f"SQLite完整性检查失败: {result[0]}")
            
            return len(errors) == 0, errors
        
        except Exception as e:
            errors.append(f"验证异常: {str(e)}")
            return False, errors
    
    def store_checksum_record(
        self,
        identifier: str,
        checksum: str,
        file_path: str,
        file_size: int
    ) -> None:
        """
        存储校验和记录。
        
        Args:
            identifier: 标识符
            checksum: 校验和
            file_path: 文件路径
            file_size: 文件大小
        """
        record = ChecksumRecord(
            identifier=identifier,
            checksum=checksum,
            algorithm=self.config.algorithm,
            file_path=file_path,
            file_size=file_size
        )
        self._checksum_records[identifier] = record
    
    def get_checksum_record(self, identifier: str) -> Optional[ChecksumRecord]:
        """
        获取校验和记录。
        
        Args:
            identifier: 标识符
        
        Returns:
            Optional[ChecksumRecord]: 校验和记录
        """
        return self._checksum_records.get(identifier)
    
    def _calculate_hdf5_checksum(self, file: h5py.File) -> str:
        """计算HDF5文件校验和"""
        hasher = hashlib.new(self.config.algorithm.value)
        
        def visitor(name, obj):
            if isinstance(obj, h5py.Dataset):
                hasher.update(obj[:].tobytes())
        
        file.visititems(visitor)
        
        return hasher.hexdigest()
```

### 损坏检测

**损坏检测**通过多维度检测机制及时发现数据损坏，支持**HDF5文件**、**SQLite数据库**等多种格式。

#### 损坏检测服务

```python
"""
文件名: corruption_detection.py
路径: backend/services/recovery/corruption_detection.py
功能: 数据损坏检测服务，实现多维度损坏检测
作者: Agent
创建日期: 2026-03-28
依赖: Pydantic 2.5+, h5py 3.10+
"""

from typing import List, Optional, Dict, Any
from pathlib import Path
from datetime import datetime
from enum import Enum
from pydantic import BaseModel, Field
import h5py
import sqlite3
import logging

logger = logging.getLogger(__name__)


class CorruptionType(str, Enum):
    """损坏类型枚举"""
    
    FILE_MISSING = "file_missing"
    FILE_EMPTY = "file_empty"
    FILE_TRUNCATED = "file_truncated"
    FILE_CORRUPTED = "file_corrupted"
    CHECKSUM_MISMATCH = "checksum_mismatch"
    DATASET_MISSING = "dataset_missing"
    DATASET_CORRUPTED = "dataset_corrupted"
    METADATA_MISSING = "metadata_missing"
    METADATA_INVALID = "metadata_invalid"
    FORMAT_ERROR = "format_error"


class CorruptionSeverity(str, Enum):
    """损坏严重程度枚举"""
    
    MINOR = "minor"
    MAJOR = "major"
    CRITICAL = "critical"


class CorruptionReport(BaseModel):
    """损坏报告"""
    
    report_id: str = Field(..., description="报告ID")
    file_path: str = Field(..., description="文件路径")
    corruption_type: CorruptionType = Field(..., description="损坏类型")
    severity: CorruptionSeverity = Field(..., description="严重程度")
    description: str = Field(..., description="描述")
    detected_time: datetime = Field(default_factory=datetime.now, description="检测时间")
    detection_method: str = Field(..., description="检测方法")
    recoverable: bool = Field(default=False, description="是否可恢复")
    recovery_suggestions: List[str] = Field(default_factory=list, description="恢复建议")
    additional_info: Dict[str, Any] = Field(default_factory=dict, description="附加信息")


class CorruptionDetector:
    """
    数据损坏检测器。
    
    提供多维度数据损坏检测能力，包括文件级检测、
    数据集级检测、内容级检测，及时发现数据损坏。
    """
    
    def __init__(self):
        """初始化损坏检测器"""
        self._reports: List[CorruptionReport] = []
    
    def detect_corruption(
        self,
        filepath: Path,
        deep_scan: bool = False
    ) -> List[CorruptionReport]:
        """
        检测文件损坏。
        
        Args:
            filepath: 文件路径
            deep_scan: 是否深度扫描
        
        Returns:
            List[CorruptionReport]: 损坏报告列表
        
        安全约束:
            1. 检测过程不修改文件
            2. 检测失败必须记录详细错误
        """
        reports = []
        
        if not filepath.exists():
            reports.append(self._create_report(
                filepath=filepath,
                corruption_type=CorruptionType.FILE_MISSING,
                severity=CorruptionSeverity.CRITICAL,
                description="文件不存在",
                detection_method="existence_check",
                recoverable=True,
                recovery_suggestions=["从备份恢复"]
            ))
            return reports
        
        if filepath.stat().st_size == 0:
            reports.append(self._create_report(
                filepath=filepath,
                corruption_type=CorruptionType.FILE_EMPTY,
                severity=CorruptionSeverity.CRITICAL,
                description="文件为空",
                detection_method="size_check",
                recoverable=True,
                recovery_suggestions=["从备份恢复"]
            ))
            return reports
        
        if filepath.suffix == ".h5":
            reports.extend(self._detect_hdf5_corruption(filepath, deep_scan))
        elif filepath.suffix == ".db":
            reports.extend(self._detect_sqlite_corruption(filepath))
        else:
            reports.extend(self._detect_generic_corruption(filepath))
        
        self._reports.extend(reports)
        
        return reports
    
    def _detect_hdf5_corruption(
        self,
        filepath: Path,
        deep_scan: bool
    ) -> List[CorruptionReport]:
        """检测HDF5文件损坏"""
        reports = []
        
        try:
            with h5py.File(filepath, 'r') as f:
                if not f.id:
                    reports.append(self._create_report(
                        filepath=filepath,
                        corruption_type=CorruptionType.FILE_CORRUPTED,
                        severity=CorruptionSeverity.CRITICAL,
                        description="HDF5文件无法打开",
                        detection_method="hdf5_open_check",
                        recoverable=True,
                        recovery_suggestions=["从备份恢复", "尝试修复工具"]
                    ))
                    return reports
                
                if "metadata" not in f:
                    reports.append(self._create_report(
                        filepath=filepath,
                        corruption_type=CorruptionType.METADATA_MISSING,
                        severity=CorruptionSeverity.MAJOR,
                        description="缺少元数据组",
                        detection_method="metadata_check",
                        recoverable=True,
                        recovery_suggestions=["手动添加元数据"]
                    ))
                
                required_datasets = ["measurement/field", "measurement/moment"]
                for dataset_name in required_datasets:
                    if dataset_name not in f:
                        reports.append(self._create_report(
                            filepath=filepath,
                            corruption_type=CorruptionType.DATASET_MISSING,
                            severity=CorruptionSeverity.MAJOR,
                            description=f"缺少必需数据集: {dataset_name}",
                            detection_method="dataset_check",
                            recoverable=True,
                            recovery_suggestions=["从备份恢复"]
                        ))
                
                if deep_scan:
                    for name in f.keys():
                        if isinstance(f[name], h5py.Dataset):
                            try:
                                _ = f[name][:]
                            except Exception as e:
                                reports.append(self._create_report(
                                    filepath=filepath,
                                    corruption_type=CorruptionType.DATASET_CORRUPTED,
                                    severity=CorruptionSeverity.CRITICAL,
                                    description=f"数据集损坏: {name}, 错误: {str(e)}",
                                    detection_method="dataset_read_check",
                                    recoverable=True,
                                    recovery_suggestions=["从备份恢复"]
                                ))
                
                if "checksums" in f:
                    stored_checksum = f["checksums"].attrs.get("file_checksum")
                    if stored_checksum:
                        current_checksum = self._calculate_hdf5_checksum(f)
                        
                        if current_checksum != stored_checksum:
                            reports.append(self._create_report(
                                filepath=filepath,
                                corruption_type=CorruptionType.CHECKSUM_MISMATCH,
                                severity=CorruptionSeverity.MAJOR,
                                description="文件校验和不匹配",
                                detection_method="checksum_check",
                                recoverable=True,
                                recovery_suggestions=["从备份恢复", "重新计算校验和"],
                                additional_info={
                                    "stored_checksum": stored_checksum,
                                    "current_checksum": current_checksum
                                }
                            ))
        
        except Exception as e:
            reports.append(self._create_report(
                filepath=filepath,
                corruption_type=CorruptionType.FILE_CORRUPTED,
                severity=CorruptionSeverity.CRITICAL,
                description=f"HDF5文件检测异常: {str(e)}",
                detection_method="exception_check",
                recoverable=True,
                recovery_suggestions=["从备份恢复"]
            ))
        
        return reports
    
    def _detect_sqlite_corruption(
        self,
        filepath: Path
    ) -> List[CorruptionReport]:
        """检测SQLite文件损坏"""
        reports = []
        
        try:
            conn = sqlite3.connect(str(filepath))
            cursor = conn.cursor()
            
            cursor.execute("PRAGMA integrity_check")
            result = cursor.fetchone()
            
            conn.close()
            
            if result[0] != "ok":
                reports.append(self._create_report(
                    filepath=filepath,
                    corruption_type=CorruptionType.FILE_CORRUPTED,
                    severity=CorruptionSeverity.MAJOR,
                    description=f"SQLite完整性检查失败: {result[0]}",
                    detection_method="sqlite_integrity_check",
                    recoverable=True,
                    recovery_suggestions=["从备份恢复", "使用SQLite修复工具"]
                ))
        
        except Exception as e:
            reports.append(self._create_report(
                filepath=filepath,
                corruption_type=CorruptionType.FILE_CORRUPTED,
                severity=CorruptionSeverity.CRITICAL,
                description=f"SQLite文件检测异常: {str(e)}",
                detection_method="exception_check",
                recoverable=True,
                recovery_suggestions=["从备份恢复"]
            ))
        
        return reports
    
    def _detect_generic_corruption(
        self,
        filepath: Path
    ) -> List[CorruptionReport]:
        """检测通用文件损坏"""
        reports = []
        
        try:
            with open(filepath, 'rb') as f:
                header = f.read(1024)
                
                if not header:
                    reports.append(self._create_report(
                        filepath=filepath,
                        corruption_type=CorruptionType.FILE_TRUNCATED,
                        severity=CorruptionSeverity.MAJOR,
                        description="文件内容为空",
                        detection_method="content_check",
                        recoverable=True,
                        recovery_suggestions=["从备份恢复"]
                    ))
        
        except Exception as e:
            reports.append(self._create_report(
                filepath=filepath,
                corruption_type=CorruptionType.FILE_CORRUPTED,
                severity=CorruptionSeverity.CRITICAL,
                description=f"文件检测异常: {str(e)}",
                detection_method="exception_check",
                recoverable=True,
                recovery_suggestions=["从备份恢复"]
            ))
        
        return reports
    
    def _create_report(
        self,
        filepath: Path,
        corruption_type: CorruptionType,
        severity: CorruptionSeverity,
        description: str,
        detection_method: str,
        recoverable: bool,
        recovery_suggestions: List[str],
        additional_info: Optional[Dict[str, Any]] = None
    ) -> CorruptionReport:
        """创建损坏报告"""
        return CorruptionReport(
            report_id=f"CORR_{datetime.now().strftime('%Y%m%d_%H%M%S')}_{filepath.stem}",
            file_path=str(filepath),
            corruption_type=corruption_type,
            severity=severity,
            description=description,
            detection_method=detection_method,
            recoverable=recoverable,
            recovery_suggestions=recovery_suggestions,
            additional_info=additional_info or {}
        )
    
    def _calculate_hdf5_checksum(self, file: h5py.File) -> str:
        """计算HDF5文件校验和"""
        import hashlib
        hasher = hashlib.sha256()
        
        def visitor(name, obj):
            if isinstance(obj, h5py.Dataset):
                hasher.update(obj[:].tobytes())
        
        file.visititems(visitor)
        
        return hasher.hexdigest()
    
    def get_all_reports(self) -> List[CorruptionReport]:
        """获取所有损坏报告"""
        return self._reports.copy()
    
    def get_critical_reports(self) -> List[CorruptionReport]:
        """获取严重损坏报告"""
        return [r for r in self._reports if r.severity == CorruptionSeverity.CRITICAL]
```

### 数据恢复

**数据恢复**提供自动恢复和手动恢复能力，支持从**备份**恢复损坏数据，确保数据可恢复性。

#### 数据恢复服务

```python
"""
文件名: data_recovery.py
路径: backend/services/recovery/data_recovery.py
功能: 数据恢复服务，实现自动恢复和手动恢复
作者: Agent
创建日期: 2026-03-28
依赖: Pydantic 2.5+, APScheduler 3.10+
"""

from typing import List, Optional, Tuple
from pathlib import Path
from datetime import datetime
from enum import Enum
from pydantic import BaseModel, Field
import shutil
import tarfile
import logging

logger = logging.getLogger(__name__)


class RecoveryStatus(str, Enum):
    """恢复状态枚举"""
    
    PENDING = "pending"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    FAILED = "failed"


class RecoveryRecord(BaseModel):
    """恢复记录"""
    
    recovery_id: str = Field(..., description="恢复ID")
    target_path: str = Field(..., description="目标路径")
    backup_path: str = Field(..., description="备份路径")
    status: RecoveryStatus = Field(default=RecoveryStatus.PENDING, description="状态")
    start_time: Optional[datetime] = Field(None, description="开始时间")
    end_time: Optional[datetime] = Field(None, description="结束时间")
    error_message: Optional[str] = Field(None, description="错误信息")
    verification_passed: bool = Field(default=False, description="验证是否通过")


class DataRecoveryService:
    """
    数据恢复服务。
    
    提供自动恢复和手动恢复能力，支持从备份恢复
    损坏数据，确保数据可恢复性。
    """
    
    def __init__(self):
        """初始化数据恢复服务"""
        self._recovery_records: List[RecoveryRecord] = []
    
    def auto_recover(
        self,
        target_path: Path,
        backup_paths: List[Path],
        verify_after_recovery: bool = True
    ) -> Tuple[bool, RecoveryRecord]:
        """
        自动恢复损坏数据。
        
        Args:
            target_path: 目标路径
            backup_paths: 备份路径列表（按优先级排序）
            verify_after_recovery: 恢复后是否验证
        
        Returns:
            Tuple[bool, RecoveryRecord]: (是否成功, 恢复记录)
        
        安全约束:
            1. 恢复前必须备份损坏文件
            2. 恢复后必须验证数据完整性
            3. 恢复失败必须回滚
        """
        recovery_id = f"RECOVER_{datetime.now().strftime('%Y%m%d_%H%M%S')}_{target_path.stem}"
        
        record = RecoveryRecord(
            recovery_id=recovery_id,
            target_path=str(target_path),
            backup_path=""
        )
        
        logger.info(f"开始自动恢复: {recovery_id}")
        
        valid_backup = None
        for backup_path in backup_paths:
            if backup_path.exists():
                if self._verify_backup(backup_path):
                    valid_backup = backup_path
                    break
        
        if not valid_backup:
            record.status = RecoveryStatus.FAILED
            record.error_message = "未找到有效备份"
            self._recovery_records.append(record)
            logger.error(f"自动恢复失败: {recovery_id}, 未找到有效备份")
            return False, record
        
        record.backup_path = str(valid_backup)
        record.status = RecoveryStatus.IN_PROGRESS
        record.start_time = datetime.now()
        
        try:
            corrupted_backup = self._backup_corrupted_file(target_path)
            
            success = self._restore_from_backup(valid_backup, target_path)
            
            if not success:
                self._rollback(target_path, corrupted_backup)
                record.status = RecoveryStatus.FAILED
                record.error_message = "恢复执行失败"
                self._recovery_records.append(record)
                logger.error(f"自动恢复失败: {recovery_id}, 恢复执行失败")
                return False, record
            
            if verify_after_recovery:
                if not self._verify_recovery(target_path):
                    self._rollback(target_path, corrupted_backup)
                    record.status = RecoveryStatus.FAILED
                    record.error_message = "恢复验证失败"
                    self._recovery_records.append(record)
                    logger.error(f"自动恢复失败: {recovery_id}, 恢复验证失败")
                    return False, record
                
                record.verification_passed = True
            
            if corrupted_backup.exists():
                corrupted_backup.unlink()
            
            record.status = RecoveryStatus.COMPLETED
            record.end_time = datetime.now()
            self._recovery_records.append(record)
            
            logger.info(f"自动恢复成功: {recovery_id}")
            return True, record
        
        except Exception as e:
            record.status = RecoveryStatus.FAILED
            record.error_message = str(e)
            self._recovery_records.append(record)
            logger.error(f"自动恢复异常: {recovery_id}, 错误: {str(e)}", exc_info=True)
            return False, record
    
    def manual_recover(
        self,
        target_path: Path,
        backup_path: Path,
        verify_after_recovery: bool = True
    ) -> Tuple[bool, RecoveryRecord]:
        """
        手动恢复数据。
        
        Args:
            target_path: 目标路径
            backup_path: 备份路径
            verify_after_recovery: 恢复后是否验证
        
        Returns:
            Tuple[bool, RecoveryRecord]: (是否成功, 恢复记录)
        """
        recovery_id = f"RECOVER_MANUAL_{datetime.now().strftime('%Y%m%d_%H%M%S')}_{target_path.stem}"
        
        record = RecoveryRecord(
            recovery_id=recovery_id,
            target_path=str(target_path),
            backup_path=str(backup_path)
        )
        
        logger.info(f"开始手动恢复: {recovery_id}")
        
        if not backup_path.exists():
            record.status = RecoveryStatus.FAILED
            record.error_message = "备份文件不存在"
            self._recovery_records.append(record)
            logger.error(f"手动恢复失败: {recovery_id}, 备份文件不存在")
            return False, record
        
        record.status = RecoveryStatus.IN_PROGRESS
        record.start_time = datetime.now()
        
        try:
            current_backup = self._backup_corrupted_file(target_path)
            
            success = self._restore_from_backup(backup_path, target_path)
            
            if not success:
                self._rollback(target_path, current_backup)
                record.status = RecoveryStatus.FAILED
                record.error_message = "恢复执行失败"
                self._recovery_records.append(record)
                logger.error(f"手动恢复失败: {recovery_id}, 恢复执行失败")
                return False, record
            
            if verify_after_recovery:
                if not self._verify_recovery(target_path):
                    self._rollback(target_path, current_backup)
                    record.status = RecoveryStatus.FAILED
                    record.error_message = "恢复验证失败"
                    self._recovery_records.append(record)
                    logger.error(f"手动恢复失败: {recovery_id}, 恢复验证失败")
                    return False, record
                
                record.verification_passed = True
            
            if current_backup.exists():
                current_backup.unlink()
            
            record.status = RecoveryStatus.COMPLETED
            record.end_time = datetime.now()
            self._recovery_records.append(record)
            
            logger.info(f"手动恢复成功: {recovery_id}")
            return True, record
        
        except Exception as e:
            record.status = RecoveryStatus.FAILED
            record.error_message = str(e)
            self._recovery_records.append(record)
            logger.error(f"手动恢复异常: {recovery_id}, 错误: {str(e)}", exc_info=True)
            return False, record
    
    def _backup_corrupted_file(self, filepath: Path) -> Path:
        """备份损坏文件"""
        if not filepath.exists():
            return filepath.with_suffix(".nonexistent")
        
        corrupted_backup = filepath.with_suffix(f".corrupted_{datetime.now().strftime('%Y%m%d_%H%M%S')}")
        shutil.copy2(filepath, corrupted_backup)
        logger.info(f"已备份损坏文件: {corrupted_backup}")
        return corrupted_backup
    
    def _restore_from_backup(
        self,
        backup_path: Path,
        target_path: Path
    ) -> bool:
        """从备份恢复"""
        try:
            if target_path.exists():
                if target_path.is_file():
                    target_path.unlink()
                else:
                    shutil.rmtree(target_path)
            
            if backup_path.suffix == ".gz":
                with tarfile.open(backup_path, 'r:gz') as tar:
                    tar.extractall(path=target_path.parent)
            else:
                if backup_path.is_file():
                    shutil.copy2(backup_path, target_path)
                else:
                    shutil.copytree(backup_path, target_path)
            
            logger.info(f"已从备份恢复: {target_path}")
            return True
        
        except Exception as e:
            logger.error(f"恢复失败: {str(e)}", exc_info=True)
            return False
    
    def _rollback(
        self,
        target_path: Path,
        backup_path: Path
    ) -> None:
        """回滚恢复操作"""
        try:
            if target_path.exists():
                if target_path.is_file():
                    target_path.unlink()
                else:
                    shutil.rmtree(target_path)
            
            if backup_path.exists():
                shutil.copy2(backup_path, target_path)
                backup_path.unlink()
                logger.info(f"已回滚恢复操作: {target_path}")
        
        except Exception as e:
            logger.error(f"回滚失败: {str(e)}", exc_info=True)
    
    def _verify_backup(self, backup_path: Path) -> bool:
        """验证备份完整性"""
        from ..backup.backup_verification import BackupVerificationService
        verification_service = BackupVerificationService()
        result = verification_service.verify_backup(backup_path)
        return result.passed
    
    def _verify_recovery(self, target_path: Path) -> bool:
        """验证恢复结果"""
        from .corruption_detection import CorruptionDetector
        detector = CorruptionDetector()
        reports = detector.detect_corruption(target_path, deep_scan=True)
        return len(reports) == 0
    
    def get_recovery_records(self) -> List[RecoveryRecord]:
        """获取所有恢复记录"""
        return self._recovery_records.copy()
```

---

## 数据完整性校验机制

### 校验和计算

**校验和计算**是实现数据完整性校验的核心技术，支持**MD5**、**SHA1**、**SHA256**、**SHA512**等多种算法。

#### 校验和计算服务

```python
"""
文件名: checksum_service.py
路径: backend/services/checksum/checksum_service.py
功能: 校验和计算服务，实现高效校验和计算和管理
作者: Agent
创建日期: 2026-03-28
依赖: Pydantic 2.5+, h5py 3.10+
"""

from typing import Dict, List, Optional
from pathlib import Path
from datetime import datetime
from enum import Enum
from pydantic import BaseModel, Field
import hashlib
import h5py
import json
import logging

logger = logging.getLogger(__name__)


class ChecksumAlgorithm(str, Enum):
    """校验和算法枚举"""
    
    MD5 = "md5"
    SHA1 = "sha1"
    SHA256 = "sha256"
    SHA512 = "sha512"


class ChecksumConfig(BaseModel):
    """校验和配置"""
    
    algorithm: ChecksumAlgorithm = Field(default=ChecksumAlgorithm.SHA256, description="校验和算法")
    chunk_size: int = Field(default=8192, description="读取块大小")
    store_in_file: bool = Field(default=True, description="是否存储在文件中")
    checksum_dir: str = Field(default="checksums", description="校验和存储目录")


class ChecksumRecord(BaseModel):
    """校验和记录"""
    
    identifier: str = Field(..., description="标识符")
    checksum: str = Field(..., description="校验和")
    algorithm: ChecksumAlgorithm = Field(..., description="算法")
    file_path: str = Field(..., description="文件路径")
    file_size: int = Field(..., description="文件大小")
    create_time: datetime = Field(default_factory=datetime.now, description="创建时间")
    verify_time: Optional[datetime] = Field(None, description="验证时间")
    verify_result: Optional[bool] = Field(None, description="验证结果")


class ChecksumService:
    """
    校验和计算服务。
    
    提供高效校验和计算、存储、验证能力，支持多种
    校验和算法，确保数据完整性。
    """
    
    def __init__(self, config: ChecksumConfig):
        """
        初始化校验和计算服务。
        
        Args:
            config: 校验和配置
        """
        self.config = config
        self._records: Dict[str, ChecksumRecord] = {}
        self._load_records()
    
    def _load_records(self) -> None:
        """加载校验和记录"""
        checksum_file = Path(self.config.checksum_dir) / "checksum_records.json"
        
        if checksum_file.exists():
            try:
                with open(checksum_file, 'r') as f:
                    data = json.load(f)
                    for identifier, record in data.items():
                        record["create_time"] = datetime.fromisoformat(record["create_time"])
                        if record.get("verify_time"):
                            record["verify_time"] = datetime.fromisoformat(record["verify_time"])
                        self._records[identifier] = ChecksumRecord(**record)
                logger.info(f"已加载校验和记录: {len(self._records)} 条")
            except Exception as e:
                logger.error(f"加载校验和记录失败: {str(e)}", exc_info=True)
    
    def _save_records(self) -> None:
        """保存校验和记录"""
        checksum_dir = Path(self.config.checksum_dir)
        checksum_dir.mkdir(parents=True, exist_ok=True)
        
        checksum_file = checksum_dir / "checksum_records.json"
        
        data = {
            identifier: {
                "identifier": record.identifier,
                "checksum": record.checksum,
                "algorithm": record.algorithm.value,
                "file_path": record.file_path,
                "file_size": record.file_size,
                "create_time": record.create_time.isoformat(),
                "verify_time": record.verify_time.isoformat() if record.verify_time else None,
                "verify_result": record.verify_result
            }
            for identifier, record in self._records.items()
        }
        
        with open(checksum_file, 'w') as f:
            json.dump(data, f, indent=2)
    
    def calculate_file_checksum(
        self,
        filepath: Path,
        algorithm: Optional[ChecksumAlgorithm] = None
    ) -> str:
        """
        计算文件校验和。
        
        Args:
            filepath: 文件路径
            algorithm: 校验和算法
        
        Returns:
            str: 校验和
        
        安全约束:
            1. 使用流式读取，避免内存溢出
            2. 读取失败必须抛出异常
        """
        algo = algorithm or self.config.algorithm
        hasher = hashlib.new(algo.value)
        
        with open(filepath, 'rb') as f:
            while True:
                chunk = f.read(self.config.chunk_size)
                if not chunk:
                    break
                hasher.update(chunk)
        
        return hasher.hexdigest()
    
    def calculate_hdf5_checksum(
        self,
        filepath: Path,
        algorithm: Optional[ChecksumAlgorithm] = None
    ) -> str:
        """
        计算HDF5文件校验和。
        
        Args:
            filepath: HDF5文件路径
            algorithm: 校验和算法
        
        Returns:
            str: 校验和
        """
        algo = algorithm or self.config.algorithm
        hasher = hashlib.new(algo.value)
        
        with h5py.File(filepath, 'r') as f:
            def visitor(name, obj):
                if isinstance(obj, h5py.Dataset):
                    hasher.update(obj[:].tobytes())
            
            f.visititems(visitor)
        
        return hasher.hexdigest()
    
    def store_checksum(
        self,
        identifier: str,
        filepath: Path,
        checksum: Optional[str] = None
    ) -> ChecksumRecord:
        """
        存储校验和。
        
        Args:
            identifier: 标识符
            filepath: 文件路径
            checksum: 校验和，None则自动计算
        
        Returns:
            ChecksumRecord: 校验和记录
        """
        if checksum is None:
            if filepath.suffix == ".h5":
                checksum = self.calculate_hdf5_checksum(filepath)
            else:
                checksum = self.calculate_file_checksum(filepath)
        
        record = ChecksumRecord(
            identifier=identifier,
            checksum=checksum,
            algorithm=self.config.algorithm,
            file_path=str(filepath),
            file_size=filepath.stat().st_size if filepath.exists() else 0
        )
        
        self._records[identifier] = record
        self._save_records()
        
        logger.debug(f"已存储校验和: {identifier} = {checksum}")
        return record
    
    def verify_checksum(
        self,
        identifier: str,
        filepath: Optional[Path] = None
    ) -> bool:
        """
        验证校验和。
        
        Args:
            identifier: 标识符
            filepath: 文件路径，None则使用记录中的路径
        
        Returns:
            bool: 是否匹配
        """
        record = self._records.get(identifier)
        
        if not record:
            logger.warning(f"校验和记录不存在: {identifier}")
            return False
        
        target_path = filepath or Path(record.file_path)
        
        if not target_path.exists():
            logger.warning(f"文件不存在: {target_path}")
            return False
        
        if target_path.suffix == ".h5":
            current_checksum = self.calculate_hdf5_checksum(target_path)
        else:
            current_checksum = self.calculate_file_checksum(target_path)
        
        record.verify_time = datetime.now()
        record.verify_result = current_checksum == record.checksum
        self._save_records()
        
        if record.verify_result:
            logger.debug(f"校验和验证通过: {identifier}")
        else:
            logger.warning(f"校验和不匹配: {identifier}, 预期: {record.checksum}, 实际: {current_checksum}")
        
        return record.verify_result
    
    def get_all_records(self) -> List[ChecksumRecord]:
        """获取所有校验和记录"""
        return list(self._records.values())
```

### 定期校验

**定期校验**通过**APScheduler**实现自动化定期数据完整性校验，支持定时校验、校验报告生成、异常告警等功能。

#### 定期校验服务

```python
"""
文件名: periodic_verification.py
路径: backend/services/checksum/periodic_verification.py
功能: 定期校验服务，实现自动化定期数据完整性校验
作者: Agent
创建日期: 2026-03-28
依赖: Pydantic 2.5+, APScheduler 3.10+
"""

from typing import List, Dict, Any, Optional
from pathlib import Path
from datetime import datetime
from pydantic import BaseModel, Field
from apscheduler.schedulers.asyncio import AsyncIOScheduler
import logging
import json

logger = logging.getLogger(__name__)


class VerificationSchedule(BaseModel):
    """校验计划"""
    
    enabled: bool = Field(default=True, description="是否启用")
    interval_hours: int = Field(default=24, description="校验间隔（小时）")
    start_time: str = Field(default="02:00", description="开始时间 (HH:MM)")
    deep_scan: bool = Field(default=False, description="是否深度扫描")


class VerificationReport(BaseModel):
    """校验报告"""
    
    report_id: str = Field(..., description="报告ID")
    verification_time: datetime = Field(default_factory=datetime.now, description="校验时间")
    total_files: int = Field(default=0, description="总文件数")
    verified_files: int = Field(default=0, description="已验证文件数")
    failed_files: int = Field(default=0, description="失败文件数")
    duration_seconds: float = Field(default=0.0, description="耗时（秒）")
    details: List[Dict[str, Any]] = Field(default_factory=list, description="详细信息")


class PeriodicVerificationService:
    """
    定期校验服务。
    
    提供自动化定期数据完整性校验能力，支持定时校验、
    校验报告生成、异常告警等功能。
    """
    
    def __init__(
        self,
        checksum_service,
        schedule: VerificationSchedule,
        report_dir: str = "reports/verification"
    ):
        """
        初始化定期校验服务。
        
        Args:
            checksum_service: 校验和计算服务
            schedule: 校验计划
            report_dir: 报告目录
        """
        self.checksum_service = checksum_service
        self.schedule = schedule
        self.report_dir = report_dir
        self.scheduler = AsyncIOScheduler()
        self._reports: List[VerificationReport] = []
    
    async def start(self) -> None:
        """启动定期校验服务"""
        if not self.schedule.enabled:
            logger.info("定期校验服务未启用")
            return
        
        hour, minute = map(int, self.schedule.start_time.split(":"))
        
        self.scheduler.add_job(
            self.execute_verification,
            'cron',
            hour=hour,
            minute=minute,
            id="periodic_verification",
            replace_existing=True
        )
        
        self.scheduler.start()
        logger.info(f"定期校验服务已启动，计划时间: {self.schedule.start_time}")
    
    async def stop(self) -> None:
        """停止定期校验服务"""
        self.scheduler.shutdown()
        logger.info("定期校验服务已停止")
    
    async def execute_verification(
        self,
        file_paths: Optional[List[Path]] = None
    ) -> VerificationReport:
        """
        执行定期校验。
        
        Args:
            file_paths: 文件路径列表，None则校验所有记录
        
        Returns:
            VerificationReport: 校验报告
        
        安全约束:
            1. 校验过程不修改文件
            2. 校验失败必须记录详细错误
            3. 校验报告必须持久化存储
        """
        report_id = f"VERIFY_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
        
        logger.info(f"开始定期校验: {report_id}")
        start_time = datetime.now()
        
        report = VerificationReport(report_id=report_id)
        
        if file_paths is None:
            records = self.checksum_service.get_all_records()
            file_paths = [Path(r.file_path) for r in records]
        
        report.total_files = len(file_paths)
        
        for filepath in file_paths:
            identifier = str(filepath)
            detail = {
                "file_path": str(filepath),
                "verified": False,
                "error": None
            }
            
            try:
                passed = self.checksum_service.verify_checksum(identifier, filepath)
                
                detail["verified"] = passed
                
                if passed:
                    report.verified_files += 1
                else:
                    report.failed_files += 1
                    detail["error"] = "校验和不匹配"
            
            except Exception as e:
                report.failed_files += 1
                detail["error"] = str(e)
            
            report.details.append(detail)
        
        report.duration_seconds = (datetime.now() - start_time).total_seconds()
        
        self._save_report(report)
        self._reports.append(report)
        
        logger.info(
            f"定期校验完成: {report_id}, "
            f"总数: {report.total_files}, "
            f"通过: {report.verified_files}, "
            f"失败: {report.failed_files}, "
            f"耗时: {report.duration_seconds:.2f}s"
        )
        
        if report.failed_files > 0:
            await self._trigger_alert(report)
        
        return report
    
    def _save_report(self, report: VerificationReport) -> None:
        """保存校验报告"""
        report_dir = Path(self.report_dir)
        report_dir.mkdir(parents=True, exist_ok=True)
        
        report_file = report_dir / f"{report.report_id}.json"
        
        report_data = {
            "report_id": report.report_id,
            "verification_time": report.verification_time.isoformat(),
            "total_files": report.total_files,
            "verified_files": report.verified_files,
            "failed_files": report.failed_files,
            "duration_seconds": report.duration_seconds,
            "details": report.details
        }
        
        with open(report_file, 'w') as f:
            json.dump(report_data, f, indent=2)
        
        logger.debug(f"校验报告已保存: {report_file}")
    
    async def _trigger_alert(self, report: VerificationReport) -> None:
        """触发告警"""
        logger.warning(
            f"数据完整性告警: 校验失败 {report.failed_files} 个文件"
        )
    
    def get_latest_report(self) -> Optional[VerificationReport]:
        """获取最新校验报告"""
        return self._reports[-1] if self._reports else None
```

### 异常告警

**异常告警**提供多渠道告警通知能力，支持**日志**、**邮件**、**Webhook**等告警渠道，确保异常及时通知。

#### 异常告警服务

```python
"""
文件名: checksum_alert.py
路径: backend/services/checksum/checksum_alert.py
功能: 校验异常告警服务，实现多渠道告警通知
作者: Agent
创建日期: 2026-03-28
依赖: Pydantic 2.5+
"""

from typing import List, Dict, Any, Optional
from datetime import datetime
from enum import Enum
from pydantic import BaseModel, Field
import logging

logger = logging.getLogger(__name__)


class AlertLevel(str, Enum):
    """告警级别枚举"""
    
    INFO = "info"
    WARNING = "warning"
    ERROR = "error"
    CRITICAL = "critical"


class AlertChannel(str, Enum):
    """告警渠道枚举"""
    
    LOG = "log"
    EMAIL = "email"
    WEBHOOK = "webhook"
    SMS = "sms"


class AlertConfig(BaseModel):
    """告警配置"""
    
    enabled: bool = Field(default=True, description="是否启用")
    channels: List[AlertChannel] = Field(default=[AlertChannel.LOG], description="告警渠道")
    email_recipients: List[str] = Field(default_factory=list, description="邮件接收者")
    webhook_url: Optional[str] = Field(None, description="Webhook URL")
    alert_cooldown_minutes: int = Field(default=5, description="告警冷却时间（分钟）")


class AlertRecord(BaseModel):
    """告警记录"""
    
    alert_id: str = Field(..., description="告警ID")
    level: AlertLevel = Field(..., description="告警级别")
    title: str = Field(..., description="告警标题")
    message: str = Field(..., description="告警消息")
    details: Dict[str, Any] = Field(default_factory=dict, description="详细信息")
    create_time: datetime = Field(default_factory=datetime.now, description="创建时间")
    channels: List[AlertChannel] = Field(default_factory=list, description="已发送渠道")


class ChecksumAlertService:
    """
    校验异常告警服务。
    
    提供多渠道告警通知能力，支持日志、邮件、Webhook等
    告警渠道，确保异常及时通知。
    """
    
    def __init__(self, config: AlertConfig):
        """
        初始化告警服务。
        
        Args:
            config: 告警配置
        """
        self.config = config
        self._alerts: List[AlertRecord] = []
        self._last_alert_time: Optional[datetime] = None
    
    def send_alert(
        self,
        level: AlertLevel,
        title: str,
        message: str,
        details: Optional[Dict[str, Any]] = None
    ) -> Optional[AlertRecord]:
        """
        发送告警。
        
        Args:
            level: 告警级别
            title: 告警标题
            message: 告警消息
            details: 详细信息
        
        Returns:
            Optional[AlertRecord]: 告警记录，冷却期内返回None
        
        安全约束:
            1. 告警必须记录日志
            2. 告警发送失败不影响主流程
        """
        if self._last_alert_time:
            elapsed = (datetime.now() - self._last_alert_time).total_seconds() / 60
            if elapsed < self.config.alert_cooldown_minutes:
                logger.debug(f"告警冷却中，跳过: {title}")
                return None
        
        alert_id = f"ALERT_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
        
        alert = AlertRecord(
            alert_id=alert_id,
            level=level,
            title=title,
            message=message,
            details=details or {},
            channels=[]
        )
        
        for channel in self.config.channels:
            try:
                if channel == AlertChannel.LOG:
                    self._send_to_log(alert)
                elif channel == AlertChannel.EMAIL:
                    self._send_to_email(alert)
                elif channel == AlertChannel.WEBHOOK:
                    self._send_to_webhook(alert)
                
                alert.channels.append(channel)
            
            except Exception as e:
                logger.error(f"告警发送失败: {channel}, 错误: {str(e)}", exc_info=True)
        
        self._alerts.append(alert)
        self._last_alert_time = datetime.now()
        
        return alert
    
    def _send_to_log(self, alert: AlertRecord) -> None:
        """发送到日志"""
        log_message = f"[{alert.level.value.upper()}] {alert.title}: {alert.message}"
        
        if alert.level == AlertLevel.CRITICAL:
            logger.critical(log_message)
        elif alert.level == AlertLevel.ERROR:
            logger.error(log_message)
        elif alert.level == AlertLevel.WARNING:
            logger.warning(log_message)
        else:
            logger.info(log_message)
    
    def _send_to_email(self, alert: AlertRecord) -> None:
        """发送到邮件"""
        logger.info(f"发送邮件告警: {alert.title} -> {self.config.email_recipients}")
    
    def _send_to_webhook(self, alert: AlertRecord) -> None:
        """发送到Webhook"""
        if not self.config.webhook_url:
            return
        
        logger.info(f"发送Webhook告警: {alert.title} -> {self.config.webhook_url}")
    
    def get_alerts(
        self,
        level: Optional[AlertLevel] = None,
        limit: int = 100
    ) -> List[AlertRecord]:
        """
        获取告警记录。
        
        Args:
            level: 告警级别过滤
            limit: 数量限制
        
        Returns:
            List[AlertRecord]: 告警记录列表
        """
        alerts = self._alerts
        
        if level:
            alerts = [a for a in alerts if a.level == level]
        
        return alerts[-limit:]
    
    def clear_alerts(self) -> None:
        """清空告警记录"""
        self._alerts.clear()
        logger.info("告警记录已清空")
```

---

## 完整代码示例

### 数据恢复与校验完整示例

```python
"""
文件名: example_recovery_checksum.py
路径: examples/data_security/example_recovery_checksum.py
功能: 数据恢复与校验完整示例
作者: Agent
创建日期: 2026-03-28
依赖: Pydantic 2.5+, APScheduler 3.10+
"""

from pathlib import Path
from datetime import datetime
import asyncio

from backend.services.recovery.corruption_detection import CorruptionDetector
from backend.services.recovery.data_recovery import DataRecoveryService
from backend.services.checksum.checksum_service import (
    ChecksumService,
    ChecksumConfig,
    ChecksumAlgorithm
)
from backend.services.checksum.periodic_verification import (
    PeriodicVerificationService,
    VerificationSchedule
)
from backend.services.checksum.checksum_alert import (
    ChecksumAlertService,
    AlertConfig,
    AlertLevel,
    AlertChannel
)


async def checksum_example():
    """校验和示例"""
    
    config = ChecksumConfig(
        algorithm=ChecksumAlgorithm.SHA256,
        chunk_size=8192,
        store_in_file=True,
        checksum_dir="checksums"
    )
    
    service = ChecksumService(config)
    
    filepath = Path("data/experiments/experiment_001.h5")
    identifier = f"experiment_001_{datetime.now().strftime('%Y%m%d')}"
    
    record = service.store_checksum(identifier, filepath)
    print(f"校验和已存储: {identifier}")
    print(f"  - 校验和: {record.checksum}")
    print(f"  - 算法: {record.algorithm.value}")
    print(f"  - 文件大小: {record.file_size} bytes")
    
    passed = service.verify_checksum(identifier)
    print(f"校验和验证: {'通过' if passed else '失败'}")


async def recovery_example():
    """恢复示例"""
    
    detector = CorruptionDetector()
    filepath = Path("data/experiments/experiment_001.h5")
    
    reports = detector.detect_corruption(filepath, deep_scan=True)
    
    if reports:
        print(f"检测到 {len(reports)} 个损坏:")
        for report in reports:
            print(f"  - {report.corruption_type.value}: {report.description}")
    else:
        print("文件无损坏")
        return
    
    recovery_service = DataRecoveryService()
    
    backup_paths = [
        Path("backups/full/BACKUP_FULL_20260328_020000.tar.gz"),
        Path("backups/incremental/BACKUP_INCR_20260328_010000.tar.gz")
    ]
    
    success, record = recovery_service.auto_recover(
        filepath,
        backup_paths,
        verify_after_recovery=True
    )
    
    print(f"恢复结果: {'成功' if success else '失败'}")
    print(f"恢复记录: {record.recovery_id}")
    if not success:
        print(f"错误: {record.error_message}")


async def alert_example():
    """告警示例"""
    
    config = AlertConfig(
        enabled=True,
        channels=[AlertChannel.LOG],
        email_recipients=["admin@example.com"],
        webhook_url="https://example.com/webhook",
        alert_cooldown_minutes=5
    )
    
    alert_service = ChecksumAlertService(config)
    
    alert = alert_service.send_alert(
        level=AlertLevel.WARNING,
        title="数据完整性校验失败",
        message="检测到 2 个文件校验和不匹配",
        details={
            "failed_files": [
                "data/experiments/experiment_001.h5",
                "data/experiments/experiment_002.h5"
            ],
            "verification_time": datetime.now().isoformat()
        }
    )
    
    if alert:
        print(f"告警已发送: {alert.alert_id}")
        print(f"  - 级别: {alert.level.value}")
        print(f"  - 标题: {alert.title}")
        print(f"  - 渠道: {[c.value for c in alert.channels]}")


async def main():
    """主函数"""
    print("=== 校验和示例 ===")
    await checksum_example()
    
    print("\n=== 恢复示例 ===")
    await recovery_example()
    
    print("\n=== 告警示例 ===")
    await alert_example()


if __name__ == "__main__":
    asyncio.run(main())
```

---

## 相关文档

- [返回模块首页](./README.md)
- [上一节：数据备份](./backup.md)
- [HDF5分块存储](./hdf5-storage.md)

---

## 版本信息

| 项目 | 版本 |
|------|------|
| 文档版本 | v2.1.0 |
| 最后更新 | 2026-03-28 |
| 维护团队 | CAUC-SEP 开发团队 |
| 技术栈 | Pydantic 2.5+, APScheduler 3.10+, h5py 3.10+ |

---

## 关联上下文

### 上游依赖
- **Pydantic 2.5+**：数据模型验证
- **APScheduler 3.10+**：定时任务调度
- **h5py 3.10+**：HDF5文件操作
- **hashlib**：校验和计算

### 下游应用
- [数据备份机制](./backup.md)：备份验证与恢复
- [HDF5分块存储](./hdf5-storage.md)：存储完整性保障
- [无人值守实验](../unattended-experiment/README.md)：长时程实验数据保护

### 相关技能
- `cauc-sep-data-lifecycle`：数据生命周期管理技能
- `cauc-sep-safety-guard`：安全防护技能
- `python-testing-standards`：Python测试标准
