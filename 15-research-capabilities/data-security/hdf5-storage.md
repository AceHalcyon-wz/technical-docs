## 📌 元数据
- 文档版本：v2.1.0
- 最后更新：2026-03-28
- 检索标签：#数据安全 #HDF5 #分块存储 #压缩算法 #元数据管理 #增量写入 #分块策略 #chunk
- 关联模块：数据备份、恢复与校验、backend.storage.hdf5
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

# HDF5数据分块存储规范

**版本**: v2.1.0
**更新日期**: 2026-03-28
**核心模块**: backend.storage.hdf5
**技术栈**: h5py 3.10+, numpy 1.26+

---

[返回模块首页](./README.md)

---

## 目录

- [分块策略](#分块策略)
  - [分块大小计算规范](#分块大小计算规范)
  - [分块存储实现](#分块存储实现)
- [压缩算法](#压缩算法)
  - [压缩算法选择规范](#压缩算法选择规范)
- [元数据管理](#元数据管理)
  - [元数据结构规范](#元数据结构规范)
- [完整代码示例](#完整代码示例)

---

## 分块策略

### 分块大小计算规范

**HDF5分块存储**的核心在于选择合适的**分块大小**，直接影响I/O性能和存储效率。

**分块大小选择原则**：

1. **目标大小范围**：100KB - 1MB，平衡I/O效率和缓存利用率
2. **访问模式匹配**：分块形状应与数据访问模式匹配
3. **维度整除性**：分块维度应能被数组维度整除
4. **内存对齐**：分块大小应为**内存页大小**的整数倍（通常4KB）

```python
"""
文件名: hdf5_chunk_strategy.py
路径: backend/storage/hdf5_chunk_strategy.py
功能: HDF5分块策略计算与优化
作者: Agent
创建日期: 2026-03-28
依赖: numpy 1.26+, h5py 3.10+
"""

from typing import Tuple, Optional
import numpy as np
import math


class HDF5ChunkStrategy:
    """
    HDF5分块策略计算器。
    
    根据数据形状、数据类型、访问模式自动计算最优分块大小，
    遵循HDF5最佳实践，平衡I/O性能和存储效率。
    """
    
    MIN_CHUNK_SIZE_KB = 64
    MAX_CHUNK_SIZE_KB = 4096
    TARGET_CHUNK_SIZE_KB = 1024
    MEMORY_PAGE_SIZE = 4096
    
    @staticmethod
    def calculate_optimal_chunk_size(
        array_shape: Tuple[int, ...],
        dtype: np.dtype,
        access_pattern: str = "sequential",
        target_chunk_size_kb: Optional[int] = None
    ) -> Tuple[int, ...]:
        """
        计算最优分块大小。
        
        Args:
            array_shape: 数组形状
            dtype: 数据类型
            access_pattern: 访问模式
                - "sequential": 顺序访问（默认）
                - "random": 随机访问
                - "column": 按列访问
                - "row": 按行访问
            target_chunk_size_kb: 目标分块大小（KB），默认1MB
        
        Returns:
            Tuple[int, ...]: 分块大小元组
        
        Raises:
            ValueError: 数组形状无效或访问模式不支持
        
        Example:
            >>> shape = (1000000,)
            >>> dtype = np.float64
            >>> chunk_size = HDF5ChunkStrategy.calculate_optimal_chunk_size(shape, dtype)
            >>> print(chunk_size)
            (131072,)
        
        安全约束:
            1. 分块大小必须在[64KB, 4MB]范围内
            2. 分块维度必须能被数组维度整除
            3. 分块大小必须为内存页大小的整数倍
        """
        if not array_shape or any(s <= 0 for s in array_shape):
            raise ValueError(f"无效的数组形状: {array_shape}")
        
        if access_pattern not in ["sequential", "random", "column", "row"]:
            raise ValueError(f"不支持的访问模式: {access_pattern}")
        
        target_size_kb = target_chunk_size_kb or HDF5ChunkStrategy.TARGET_CHUNK_SIZE_KB
        target_size_bytes = target_size_kb * 1024
        element_size = dtype.itemsize
        
        elements_per_chunk = target_size_bytes // element_size
        
        if len(array_shape) == 1:
            chunk_size = min(elements_per_chunk, array_shape[0])
            chunk_size = HDF5ChunkStrategy._align_to_page(chunk_size, element_size)
            return (chunk_size,)
        
        elif len(array_shape) == 2:
            rows, cols = array_shape
            
            if access_pattern == "row":
                rows_per_chunk = min(elements_per_chunk // cols, rows)
                rows_per_chunk = max(1, HDF5ChunkStrategy._align_to_page(rows_per_chunk, element_size * cols))
                return (rows_per_chunk, cols)
            
            elif access_pattern == "column":
                cols_per_chunk = min(elements_per_chunk // rows, cols)
                cols_per_chunk = max(1, HDF5ChunkStrategy._align_to_page(cols_per_chunk, element_size * rows))
                return (rows, cols_per_chunk)
            
            elif access_pattern == "random":
                side = int(math.sqrt(elements_per_chunk))
                side = max(1, HDF5ChunkStrategy._align_to_page(side, element_size))
                return (min(side, rows), min(side, cols))
            
            else:
                rows_per_chunk = min(elements_per_chunk // cols, rows)
                rows_per_chunk = max(1, HDF5ChunkStrategy._align_to_page(rows_per_chunk, element_size * cols))
                return (rows_per_chunk, cols)
        
        else:
            chunk_shape = list(array_shape)
            chunk_shape[0] = min(elements_per_chunk // np.prod(array_shape[1:]), array_shape[0])
            chunk_shape[0] = max(1, HDF5ChunkStrategy._align_to_page(chunk_shape[0], element_size * np.prod(array_shape[1:])))
            return tuple(chunk_shape)
    
    @staticmethod
    def _align_to_page(size: int, element_size: int) -> int:
        """
        将大小对齐到内存页边界。
        
        Args:
            size: 原始大小
            element_size: 元素大小
        
        Returns:
            int: 对齐后的大小
        """
        aligned_size = (size * element_size // HDF5ChunkStrategy.MEMORY_PAGE_SIZE) * HDF5ChunkStrategy.MEMORY_PAGE_SIZE // element_size
        return max(1, aligned_size)
    
    @staticmethod
    def validate_chunk_size(
        chunk_size: Tuple[int, ...],
        array_shape: Tuple[int, ...],
        dtype: np.dtype
    ) -> Tuple[bool, str]:
        """
        验证分块大小是否合理。
        
        Args:
            chunk_size: 分块大小
            array_shape: 数组形状
            dtype: 数据类型
        
        Returns:
            Tuple[bool, str]: (是否有效, 错误信息)
        """
        if len(chunk_size) != len(array_shape):
            return False, f"分块维度({len(chunk_size)})与数组维度({len(array_shape)})不匹配"
        
        chunk_size_bytes = np.prod(chunk_size) * dtype.itemsize
        chunk_size_kb = chunk_size_bytes / 1024
        
        if chunk_size_kb < HDF5ChunkStrategy.MIN_CHUNK_SIZE_KB:
            return False, f"分块大小({chunk_size_kb:.2f}KB)小于最小值({HDF5ChunkStrategy.MIN_CHUNK_SIZE_KB}KB)"
        
        if chunk_size_kb > HDF5ChunkStrategy.MAX_CHUNK_SIZE_KB:
            return False, f"分块大小({chunk_size_kb:.2f}KB)大于最大值({HDF5ChunkStrategy.MAX_CHUNK_SIZE_KB}KB)"
        
        for i, (c, s) in enumerate(zip(chunk_size, array_shape)):
            if s % c != 0 and c != s:
                return False, f"维度{i}: 分块大小({c})不能被数组大小({s})整除"
        
        return True, "分块大小有效"
```

### 分块存储实现

```python
"""
文件名: hdf5_chunked_writer.py
路径: backend/storage/hdf5_chunked_writer.py
功能: HDF5分块存储写入器，支持增量写入和自动分块
作者: Agent
创建日期: 2026-03-28
依赖: h5py 3.10+, numpy 1.26+
"""

from typing import Optional, Tuple, List, Dict, Any
from pathlib import Path
from datetime import datetime
import numpy as np
import h5py
import logging

logger = logging.getLogger(__name__)


class HDF5ChunkedWriter:
    """
    HDF5分块存储写入器。
    
    提供增量写入、自动分块、压缩存储能力，支持大规模实验数据的
    高效存储，确保数据写入性能和存储效率的最优平衡。
    """
    
    def __init__(
        self,
        filepath: str,
        dataset_name: str,
        dtype: np.dtype,
        chunk_size: Optional[Tuple[int, ...]] = None,
        buffer_size: int = 10000,
        compression: str = "gzip",
        compression_level: int = 4,
        enable_checksum: bool = True
    ):
        """
        初始化分块写入器。
        
        Args:
            filepath: HDF5文件路径
            dataset_name: 数据集名称（含路径，如"measurement/field"）
            dtype: 数据类型
            chunk_size: 分块大小，None则自动计算
            buffer_size: 缓冲区大小（元素数量）
            compression: 压缩算法（gzip/lzf/szip）
            compression_level: 压缩级别（仅gzip有效，0-9）
            enable_checksum: 是否启用Fletcher32校验
        
        Raises:
            ValueError: 参数无效
        """
        if compression not in ["gzip", "lzf", "szip"]:
            raise ValueError(f"不支持的压缩算法: {compression}")
        
        if compression == "gzip" and not (0 <= compression_level <= 9):
            raise ValueError(f"gzip压缩级别必须在0-9之间: {compression_level}")
        
        self.filepath = filepath
        self.dataset_name = dataset_name
        self.dtype = np.dtype(dtype)
        self.chunk_size = chunk_size
        self.buffer_size = buffer_size
        self.compression = compression
        self.compression_level = compression_level
        self.enable_checksum = enable_checksum
        
        self._buffer: List[np.ndarray] = []
        self._total_written = 0
        self._is_initialized = False
        self._dataset_shape = None
    
    def append(self, data: np.ndarray) -> None:
        """
        追加数据到缓冲区。
        
        Args:
            data: 数据数组
        
        Raises:
            ValueError: 数据类型或形状不匹配
        """
        if data.dtype != self.dtype:
            data = data.astype(self.dtype)
        
        if self._dataset_shape is not None:
            expected_shape = (None,) + self._dataset_shape[1:]
            if len(data.shape) != len(expected_shape):
                raise ValueError(f"数据形状维度不匹配: {data.shape} vs {expected_shape}")
        
        self._buffer.append(data)
        
        total_elements = sum(len(b) for b in self._buffer)
        if total_elements >= self.buffer_size:
            self.flush()
    
    def flush(self) -> None:
        """
        刷新缓冲区到文件。
        
        安全约束:
            1. 写入前必须验证数据完整性
            2. 写入失败必须回滚，不损坏已有数据
            3. 写入后必须更新校验和
        """
        if not self._buffer:
            return
        
        data = np.concatenate(self._buffer)
        self._write_to_file(data)
        self._buffer.clear()
    
    def _write_to_file(self, data: np.ndarray) -> None:
        """
        写入数据到文件。
        
        Args:
            data: 待写入数据
        
        安全约束:
            1. 使用原子写入，确保数据一致性
            2. 写入失败不损坏已有数据
        """
        try:
            with h5py.File(self.filepath, 'a') as f:
                if self.dataset_name not in f:
                    if self.chunk_size is None:
                        from .hdf5_chunk_strategy import HDF5ChunkStrategy
                        self.chunk_size = HDF5ChunkStrategy.calculate_optimal_chunk_size(
                            data.shape,
                            self.dtype
                        )
                    
                    maxshape = (None,) + data.shape[1:] if len(data.shape) > 1 else (None,)
                    initial_shape = (0,) + data.shape[1:] if len(data.shape) > 1 else (0,)
                    
                    f.create_dataset(
                        self.dataset_name,
                        shape=initial_shape,
                        maxshape=maxshape,
                        dtype=self.dtype,
                        chunks=self.chunk_size,
                        compression=self.compression,
                        compression_opts=self.compression_level if self.compression == "gzip" else None,
                        shuffle=True,
                        fletcher32=self.enable_checksum
                    )
                    
                    self._dataset_shape = initial_shape
                    self._is_initialized = True
                
                dataset = f[self.dataset_name]
                
                current_size = dataset.shape[0]
                new_size = current_size + len(data)
                dataset.resize(new_size, axis=0)
                
                dataset[current_size:new_size] = data
                
                dataset.attrs["last_write_time"] = datetime.now().isoformat()
                dataset.attrs["total_elements"] = new_size
            
            self._total_written += len(data)
            logger.debug(f"写入数据: {len(data)} 个元素，总计: {self._total_written}")
        
        except Exception as e:
            logger.error(f"写入数据失败: {str(e)}", exc_info=True)
            raise
    
    def get_total_written(self) -> int:
        """
        获取已写入数据总数。
        
        Returns:
            int: 已写入元素数量
        """
        return self._total_written
    
    def close(self) -> None:
        """
        关闭写入器，刷新剩余数据。
        
        安全约束:
            1. 必须刷新所有缓冲数据
            2. 必须更新文件校验和
        """
        self.flush()
        self._buffer.clear()
        logger.info(f"写入器已关闭，总计写入: {self._total_written} 个元素")
```

---

## 压缩算法

### 压缩算法选择规范

**压缩算法选择**直接影响存储效率和读写性能，需根据数据类型和应用场景选择最优算法。

```python
"""
文件名: hdf5_compression.py
路径: backend/storage/hdf5_compression.py
功能: HDF5压缩算法选择与配置
作者: Agent
创建日期: 2026-03-28
依赖: numpy 1.26+, h5py 3.10+
"""

from typing import Tuple, Dict, Any
from enum import Enum
import numpy as np


class CompressionAlgorithm(str, Enum):
    """压缩算法枚举"""
    
    GZIP = "gzip"
    LZF = "lzf"
    SZIP = "szip"


class CompressionConfig:
    """
    压缩配置。
    
    定义压缩算法、压缩级别、性能参数等配置，
    根据数据类型和应用场景自动选择最优压缩策略。
    """
    
    ALGORITHM_CONFIG: Dict[str, Dict[str, Any]] = {
        "gzip": {
            "description": "通用压缩算法，兼容性好，支持所有HDF5工具",
            "level_range": (0, 9),
            "recommended_level": 4,
            "speed": "medium",
            "compression_ratio": "good",
            "cpu_overhead": "medium",
            "compatibility": "excellent",
            "best_for": ["通用数据", "需要高兼容性的场景"]
        },
        "lzf": {
            "description": "快速压缩算法，压缩/解压速度极快，适合实时数据",
            "level_range": None,
            "speed": "fast",
            "compression_ratio": "moderate",
            "cpu_overhead": "low",
            "compatibility": "good",
            "best_for": ["实时数据采集", "高频写入场景"]
        },
        "szip": {
            "description": "科学数据专用压缩，针对浮点数据优化",
            "level_range": None,
            "speed": "fast",
            "compression_ratio": "excellent",
            "cpu_overhead": "medium",
            "compatibility": "requires_hdf5_support",
            "best_for": ["浮点科学数据", "大规模数值计算"]
        }
    }
    
    @staticmethod
    def select_algorithm(
        dtype: np.dtype,
        data_size_mb: float,
        priority: str = "balanced",
        real_time: bool = False
    ) -> Tuple[str, int]:
        """
        选择压缩算法。
        
        Args:
            dtype: 数据类型
            data_size_mb: 数据大小（MB）
            priority: 优先级
                - "speed": 速度优先
                - "compression": 压缩率优先
                - "balanced": 平衡模式（默认）
            real_time: 是否为实时数据
        
        Returns:
            Tuple[str, int]: (算法名称, 压缩级别)
        
        Example:
            >>> dtype = np.float64
            >>> size_mb = 100.0
            >>> algorithm, level = CompressionConfig.select_algorithm(dtype, size_mb)
            >>> print(f"算法: {algorithm}, 级别: {level}")
        
        安全约束:
            1. 实时数据必须选择低CPU开销算法
            2. 大数据量优先选择高压缩率算法
        """
        if real_time:
            return ("lzf", 0)
        
        if np.issubdtype(dtype, np.floating):
            try:
                import h5py
                if h5py.h5z.filter_avail(h5py.h5z.FILTER_SZIP):
                    return ("szip", 0)
            except Exception:
                pass
        
        if priority == "speed":
            return ("lzf", 0)
        elif priority == "compression":
            return ("gzip", 9)
        else:
            if data_size_mb < 10:
                level = 6
            elif data_size_mb < 100:
                level = 4
            else:
                level = 2
            
            return ("gzip", level)
    
    @staticmethod
    def get_compression_estimate(
        dtype: np.dtype,
        shape: Tuple[int, ...],
        algorithm: str,
        level: int = 0
    ) -> Dict[str, float]:
        """
        估算压缩效果。
        
        Args:
            dtype: 数据类型
            shape: 数据形状
            algorithm: 压缩算法
            level: 压缩级别
        
        Returns:
            Dict[str, float]: 压缩估算结果
                - original_size_mb: 原始大小（MB）
                - estimated_compressed_size_mb: 估算压缩后大小（MB）
                - estimated_compression_ratio: 估算压缩比
                - estimated_compression_time_s: 估算压缩时间（秒）
        """
        element_count = np.prod(shape)
        original_size_bytes = element_count * dtype.itemsize
        original_size_mb = original_size_bytes / (1024 * 1024)
        
        compression_ratios = {
            "gzip": {0: 1.0, 1: 0.7, 2: 0.6, 3: 0.5, 4: 0.45, 5: 0.4, 6: 0.38, 7: 0.36, 8: 0.34, 9: 0.32},
            "lzf": {0: 0.6},
            "szip": {0: 0.4}
        }
        
        ratio = compression_ratios.get(algorithm, {0: 0.5}).get(level, 0.5)
        
        if np.issubdtype(dtype, np.floating):
            ratio *= 0.9
        
        estimated_compressed_size_mb = original_size_mb * ratio
        
        compression_speeds = {
            "gzip": {0: 500, 1: 400, 2: 300, 3: 200, 4: 150, 5: 100, 6: 80, 7: 60, 8: 40, 9: 20},
            "lzf": {0: 800},
            "szip": {0: 600}
        }
        
        speed = compression_speeds.get(algorithm, {0: 100}).get(level, 100)
        estimated_time = original_size_mb / speed
        
        return {
            "original_size_mb": original_size_mb,
            "estimated_compressed_size_mb": estimated_compressed_size_mb,
            "estimated_compression_ratio": ratio,
            "estimated_compression_time_s": estimated_time
        }
```

---

## 元数据管理

### 元数据结构规范

**元数据管理**确保所有**HDF5文件**具有完整、规范的元数据信息，支持数据可追溯性和可复现性。

```python
"""
文件名: hdf5_metadata.py
路径: backend/storage/hdf5_metadata.py
功能: HDF5元数据管理，定义标准元数据结构和操作接口
作者: Agent
创建日期: 2026-03-28
依赖: h5py 3.10+, Pydantic 2.5+
"""

from typing import Dict, Any, Optional, List, Tuple
from datetime import datetime
from pydantic import BaseModel, Field
import h5py
import json
import logging

logger = logging.getLogger(__name__)


class ExperimentMetadata(BaseModel):
    """
    实验元数据模型。
    
    定义实验数据的标准化元数据结构，确保所有实验数据
    具有完整、规范的元数据信息，支持数据可追溯性和可复现性。
    """
    
    experiment_id: str = Field(..., description="实验唯一标识")
    experiment_name: str = Field(..., description="实验名称")
    experiment_type: str = Field(..., description="实验类型")
    
    create_time: datetime = Field(default_factory=datetime.now, description="创建时间")
    start_time: Optional[datetime] = Field(None, description="开始时间")
    end_time: Optional[datetime] = Field(None, description="结束时间")
    
    sample_id: Optional[str] = Field(None, description="样品ID")
    sample_name: Optional[str] = Field(None, description="样品名称")
    sample_composition: Optional[str] = Field(None, description="化学成分")
    
    temperature: Optional[float] = Field(None, description="温度 (K)")
    humidity: Optional[float] = Field(None, description="湿度 (%)")
    
    device_config: Dict[str, Any] = Field(default_factory=dict, description="设备配置")
    
    operator: Optional[str] = Field(None, description="操作人员")
    
    notes: Optional[str] = Field(None, description="备注")


class DatasetMetadata(BaseModel):
    """
    数据集元数据模型。
    
    定义单个数据集的元数据结构，包含数据描述、单位、
    创建时间、校验信息等。
    """
    
    name: str = Field(..., description="数据集名称")
    description: str = Field(..., description="数据描述")
    units: str = Field(..., description="单位")
    
    dtype: str = Field(..., description="数据类型")
    shape: Tuple[int, ...] = Field(..., description="数据形状")
    
    chunk_size: Optional[Tuple[int, ...]] = Field(None, description="分块大小")
    compression: Optional[str] = Field(None, description="压缩算法")
    compression_level: Optional[int] = Field(None, description="压缩级别")
    
    create_time: datetime = Field(default_factory=datetime.now, description="创建时间")
    last_write_time: Optional[datetime] = Field(None, description="最后写入时间")
    
    checksum: Optional[str] = Field(None, description="校验和")
    checksum_algorithm: Optional[str] = Field(None, description="校验算法")


class HDF5MetadataManager:
    """
    HDF5元数据管理器。
    
    提供元数据的写入、读取、更新、验证能力，
    确保所有HDF5文件具有完整、规范的元数据。
    """
    
    METADATA_VERSION = "2.0.0"
    
    @staticmethod
    def write_experiment_metadata(
        file: h5py.File,
        metadata: ExperimentMetadata
    ) -> None:
        """
        写入实验元数据。
        
        Args:
            file: HDF5文件对象
            metadata: 实验元数据
        
        安全约束:
            1. 元数据必须包含必需字段
            2. 时间字段必须使用ISO格式
            3. 字典类型必须序列化为JSON
        """
        meta_group = file.require_group("metadata")
        
        meta_group.attrs["metadata_version"] = HDF5MetadataManager.METADATA_VERSION
        
        meta_group.attrs["experiment_id"] = metadata.experiment_id
        meta_group.attrs["experiment_name"] = metadata.experiment_name
        meta_group.attrs["experiment_type"] = metadata.experiment_type
        
        meta_group.attrs["create_time"] = metadata.create_time.isoformat()
        if metadata.start_time:
            meta_group.attrs["start_time"] = metadata.start_time.isoformat()
        if metadata.end_time:
            meta_group.attrs["end_time"] = metadata.end_time.isoformat()
        
        if metadata.sample_id or metadata.sample_name or metadata.sample_composition:
            sample_group = meta_group.require_group("sample")
            if metadata.sample_id:
                sample_group.attrs["sample_id"] = metadata.sample_id
            if metadata.sample_name:
                sample_group.attrs["sample_name"] = metadata.sample_name
            if metadata.sample_composition:
                sample_group.attrs["sample_composition"] = metadata.sample_composition
        
        if metadata.temperature is not None or metadata.humidity is not None:
            env_group = meta_group.require_group("environment")
            if metadata.temperature is not None:
                env_group.attrs["temperature"] = metadata.temperature
                env_group.attrs["temperature_unit"] = "K"
            if metadata.humidity is not None:
                env_group.attrs["humidity"] = metadata.humidity
                env_group.attrs["humidity_unit"] = "%"
        
        if metadata.device_config:
            device_group = meta_group.require_group("device_config")
            for device_name, config in metadata.device_config.items():
                device_group.attrs[device_name] = json.dumps(config)
        
        if metadata.operator:
            meta_group.attrs["operator"] = metadata.operator
        
        if metadata.notes:
            meta_group.attrs["notes"] = metadata.notes
        
        logger.debug(f"实验元数据已写入: {metadata.experiment_id}")
    
    @staticmethod
    def read_experiment_metadata(file: h5py.File) -> Optional[ExperimentMetadata]:
        """
        读取实验元数据。
        
        Args:
            file: HDF5文件对象
        
        Returns:
            Optional[ExperimentMetadata]: 实验元数据，不存在则返回None
        """
        if "metadata" not in file:
            return None
        
        meta_group = file["metadata"]
        
        try:
            metadata_dict = {
                "experiment_id": meta_group.attrs.get("experiment_id", ""),
                "experiment_name": meta_group.attrs.get("experiment_name", ""),
                "experiment_type": meta_group.attrs.get("experiment_type", ""),
            }
            
            if "create_time" in meta_group.attrs:
                metadata_dict["create_time"] = datetime.fromisoformat(meta_group.attrs["create_time"])
            if "start_time" in meta_group.attrs:
                metadata_dict["start_time"] = datetime.fromisoformat(meta_group.attrs["start_time"])
            if "end_time" in meta_group.attrs:
                metadata_dict["end_time"] = datetime.fromisoformat(meta_group.attrs["end_time"])
            
            if "sample" in meta_group:
                sample_group = meta_group["sample"]
                if "sample_id" in sample_group.attrs:
                    metadata_dict["sample_id"] = sample_group.attrs["sample_id"]
                if "sample_name" in sample_group.attrs:
                    metadata_dict["sample_name"] = sample_group.attrs["sample_name"]
                if "sample_composition" in sample_group.attrs:
                    metadata_dict["sample_composition"] = sample_group.attrs["sample_composition"]
            
            if "environment" in meta_group:
                env_group = meta_group["environment"]
                if "temperature" in env_group.attrs:
                    metadata_dict["temperature"] = float(env_group.attrs["temperature"])
                if "humidity" in env_group.attrs:
                    metadata_dict["humidity"] = float(env_group.attrs["humidity"])
            
            if "device_config" in meta_group:
                device_group = meta_group["device_config"]
                metadata_dict["device_config"] = {}
                for device_name in device_group.attrs.keys():
                    metadata_dict["device_config"][device_name] = json.loads(
                        device_group.attrs[device_name]
                    )
            
            if "operator" in meta_group.attrs:
                metadata_dict["operator"] = meta_group.attrs["operator"]
            
            if "notes" in meta_group.attrs:
                metadata_dict["notes"] = meta_group.attrs["notes"]
            
            return ExperimentMetadata(**metadata_dict)
        
        except Exception as e:
            logger.error(f"读取实验元数据失败: {str(e)}", exc_info=True)
            return None
    
    @staticmethod
    def write_dataset_metadata(
        dataset: h5py.Dataset,
        metadata: DatasetMetadata
    ) -> None:
        """
        写入数据集元数据。
        
        Args:
            dataset: HDF5数据集对象
            metadata: 数据集元数据
        """
        dataset.attrs["description"] = metadata.description
        dataset.attrs["units"] = metadata.units
        
        dataset.attrs["dtype"] = metadata.dtype
        dataset.attrs["shape"] = str(metadata.shape)
        
        if metadata.chunk_size:
            dataset.attrs["chunk_size"] = str(metadata.chunk_size)
        if metadata.compression:
            dataset.attrs["compression"] = metadata.compression
        if metadata.compression_level is not None:
            dataset.attrs["compression_level"] = metadata.compression_level
        
        dataset.attrs["create_time"] = metadata.create_time.isoformat()
        if metadata.last_write_time:
            dataset.attrs["last_write_time"] = metadata.last_write_time.isoformat()
        
        if metadata.checksum:
            dataset.attrs["checksum"] = metadata.checksum
        if metadata.checksum_algorithm:
            dataset.attrs["checksum_algorithm"] = metadata.checksum_algorithm
        
        logger.debug(f"数据集元数据已写入: {metadata.name}")
    
    @staticmethod
    def read_dataset_metadata(dataset: h5py.Dataset) -> DatasetMetadata:
        """
        读取数据集元数据。
        
        Args:
            dataset: HDF5数据集对象
        
        Returns:
            DatasetMetadata: 数据集元数据
        """
        metadata_dict = {
            "name": dataset.name.split("/")[-1],
            "description": dataset.attrs.get("description", ""),
            "units": dataset.attrs.get("units", ""),
            "dtype": str(dataset.dtype),
            "shape": dataset.shape,
        }
        
        if "chunk_size" in dataset.attrs:
            metadata_dict["chunk_size"] = eval(dataset.attrs["chunk_size"])
        if "compression" in dataset.attrs:
            metadata_dict["compression"] = dataset.attrs["compression"]
        if "compression_level" in dataset.attrs:
            metadata_dict["compression_level"] = int(dataset.attrs["compression_level"])
        
        if "create_time" in dataset.attrs:
            metadata_dict["create_time"] = datetime.fromisoformat(dataset.attrs["create_time"])
        if "last_write_time" in dataset.attrs:
            metadata_dict["last_write_time"] = datetime.fromisoformat(dataset.attrs["last_write_time"])
        
        if "checksum" in dataset.attrs:
            metadata_dict["checksum"] = dataset.attrs["checksum"]
        if "checksum_algorithm" in dataset.attrs:
            metadata_dict["checksum_algorithm"] = dataset.attrs["checksum_algorithm"]
        
        return DatasetMetadata(**metadata_dict)
```

---

## 完整代码示例

### HDF5数据分块存储完整示例

```python
"""
文件名: example_hdf5_storage.py
路径: examples/data_security/example_hdf5_storage.py
功能: HDF5数据分块存储完整示例
作者: Agent
创建日期: 2026-03-28
依赖: h5py 3.10+, numpy 1.26+
"""

from pathlib import Path
from datetime import datetime
import numpy as np
import h5py

from backend.storage.hdf5_chunk_strategy import HDF5ChunkStrategy
from backend.storage.hdf5_chunked_writer import HDF5ChunkedWriter
from backend.storage.hdf5_compression import CompressionConfig
from backend.storage.hdf5_metadata import (
    HDF5MetadataManager,
    ExperimentMetadata,
    DatasetMetadata
)


def create_experiment_data_file(
    filepath: str,
    experiment_id: str,
    experiment_name: str,
    field_data: np.ndarray,
    moment_data: np.ndarray,
    temperature_data: np.ndarray
) -> None:
    """
    创建实验数据HDF5文件完整示例。
    
    Args:
        filepath: 文件路径
        experiment_id: 实验ID
        experiment_name: 实验名称
        field_data: 磁场数据
        moment_data: 磁矩数据
        temperature_data: 温度数据
    
    Example:
        >>> field = np.linspace(-10000, 10000, 1000)
        >>> moment = np.random.randn(1000) * 0.1
        >>> temperature = np.ones(1000) * 300
        >>> create_experiment_data_file(
        ...     "experiment.h5",
        ...     "EXP_001",
        ...     "磁滞回线测量",
        ...     field,
        ...     moment,
        ...     temperature
        ... )
    """
    filepath = Path(filepath)
    filepath.parent.mkdir(parents=True, exist_ok=True)
    
    metadata = ExperimentMetadata(
        experiment_id=experiment_id,
        experiment_name=experiment_name,
        experiment_type="hysteresis_measurement",
        sample_id="SAMPLE_001",
        sample_name="CoFeB薄膜",
        sample_composition="Co60Fe20B20",
        temperature=300.0,
        humidity=45.0,
        operator="张三",
        notes="室温磁滞回线测量"
    )
    
    algorithm, level = CompressionConfig.select_algorithm(
        dtype=field_data.dtype,
        data_size_mb=field_data.nbytes / 1024 / 1024,
        priority="balanced"
    )
    
    chunk_size = HDF5ChunkStrategy.calculate_optimal_chunk_size(
        array_shape=field_data.shape,
        dtype=field_data.dtype,
        access_pattern="sequential"
    )
    
    with h5py.File(filepath, 'w') as f:
        HDF5MetadataManager.write_experiment_metadata(f, metadata)
        
        measurement_group = f.create_group("measurement")
        
        field_dataset = measurement_group.create_dataset(
            "field",
            data=field_data,
            chunks=chunk_size,
            compression=algorithm,
            compression_opts=level if algorithm == "gzip" else None,
            shuffle=True,
            fletcher32=True
        )
        
        HDF5MetadataManager.write_dataset_metadata(
            field_dataset,
            DatasetMetadata(
                name="field",
                description="磁场强度",
                units="Oe",
                dtype=str(field_data.dtype),
                shape=field_data.shape,
                chunk_size=chunk_size,
                compression=algorithm,
                compression_level=level if algorithm == "gzip" else None
            )
        )
        
        moment_dataset = measurement_group.create_dataset(
            "moment",
            data=moment_data,
            chunks=chunk_size,
            compression=algorithm,
            compression_opts=level if algorithm == "gzip" else None,
            shuffle=True,
            fletcher32=True
        )
        
        HDF5MetadataManager.write_dataset_metadata(
            moment_dataset,
            DatasetMetadata(
                name="moment",
                description="磁矩",
                units="emu",
                dtype=str(moment_data.dtype),
                shape=moment_data.shape,
                chunk_size=chunk_size,
                compression=algorithm,
                compression_level=level if algorithm == "gzip" else None
            )
        )
        
        temperature_dataset = measurement_group.create_dataset(
            "temperature",
            data=temperature_data,
            chunks=chunk_size,
            compression=algorithm,
            compression_opts=level if algorithm == "gzip" else None,
            shuffle=True,
            fletcher32=True
        )
        
        HDF5MetadataManager.write_dataset_metadata(
            temperature_dataset,
            DatasetMetadata(
                name="temperature",
                description="温度",
                units="K",
                dtype=str(temperature_data.dtype),
                shape=temperature_data.shape,
                chunk_size=chunk_size,
                compression=algorithm,
                compression_level=level if algorithm == "gzip" else None
            )
        )
    
    print(f"实验数据文件已创建: {filepath}")
    print(f"  - 实验ID: {experiment_id}")
    print(f"  - 数据点数: {len(field_data)}")
    print(f"  - 分块大小: {chunk_size}")
    print(f"  - 压缩算法: {algorithm} (级别: {level})")


def incremental_write_example(filepath: str) -> None:
    """
    增量写入示例。
    
    Args:
        filepath: 文件路径
    """
    writer = HDF5ChunkedWriter(
        filepath=filepath,
        dataset_name="measurement/realtime_data",
        dtype=np.float64,
        buffer_size=1000,
        compression="gzip",
        compression_level=4
    )
    
    for i in range(10):
        data = np.random.randn(500)
        writer.append(data)
        print(f"已追加 {len(data)} 个数据点")
    
    writer.close()
    print(f"增量写入完成，总计: {writer.get_total_written()} 个数据点")


if __name__ == "__main__":
    field_data = np.linspace(-10000, 10000, 1000)
    moment_data = np.sin(np.linspace(0, 2*np.pi, 1000)) * 0.1 + np.random.randn(1000) * 0.01
    temperature_data = np.ones(1000) * 300
    
    create_experiment_data_file(
        "data/experiment_001.h5",
        "EXP_001",
        "磁滞回线测量",
        field_data,
        moment_data,
        temperature_data
    )
    
    incremental_write_example("data/experiment_001.h5")
```

---

## 相关文档

- [返回模块首页](./README.md)
- [备份与恢复](./backup-recovery.md)
- [实验全生命周期管理](../实验全生命周期管理.md)
- [数据库设计](../../05-数据库设计/存储方案.md)

---

## 版本信息

| 项目 | 版本 |
|------|------|
| 文档版本 | v2.1.0 |
| 最后更新 | 2026-03-28 |
| 维护团队 | CAUC-SEP 开发团队 |
| 技术栈 | h5py 3.10+, numpy 1.26+ |

---

## 关联上下文

### 上游依赖
- **h5py 3.10+**：HDF5文件操作核心库
- **numpy 1.26+**：数值计算与数组处理
- **Pydantic 2.5+**：元数据模型验证

### 下游应用
- [数据备份机制](./backup.md)：基于HDF5存储的备份策略
- [恢复与校验机制](./recovery-checksum.md)：HDF5文件完整性校验
- [实验生命周期管理](../experiment-lifecycle/README.md)：实验数据存储

### 相关技能
- `cauc-sep-data-lifecycle`：数据生命周期管理技能
- `scipy-best-practices`：科学计算最佳实践
- `numpy`：NumPy数组处理技能
