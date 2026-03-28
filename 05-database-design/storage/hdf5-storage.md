# HDF5数据存储方案

## 📌 元数据
- 文档版本：v2.0.0
- 最后更新：2026-03-28
- 检索标签：#数据库设计 #HDF5 #分块存储 #压缩配置 #元数据管理 #时序数据 #科学数据
- 关联模块：[SQLite性能优化](./sqlite-performance.md)、[SQLite并发控制](./sqlite-concurrency.md)、[数据模型](../data-model/README.md)
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

<!--
文件名: hdf5-storage.md
路径: docs/technical-docs/05-database-design/storage/hdf5-storage.md
功能: 定义CAUC-SEP项目HDF5数据存储规范，包含文件结构、分块存储、压缩配置、元数据管理
关键词: HDF5, 分块存储, 压缩, 元数据, 时序数据
作者: CAUC-SEP开发团队
创建日期: 2026-03-15
更新日期: 2026-03-28
版本: v2.0
依赖: HDF5 1.14+, h5py 3.10+, NumPy 1.26+
安全约束: 所有数据存储操作必须包含完整性校验，关键数据必须备份
-->

> **文档版本**: v2.0
> **最后更新**: 2026-03-28
> **维护者**: CAUC-SEP 开发团队

## 目录

- [1. HDF5存储概述](#1-hdf5存储概述)
- [2. HDF5文件结构规范](#2-hdf5文件结构规范)
- [3. 分块存储规范](#3-分块存储规范)
- [4. 压缩规范](#4-压缩规范)
- [5. 元数据规范](#5-元数据规范)

---

## 1. HDF5存储概述

**HDF5（Hierarchical Data Format 5）**是一种用于存储和组织大量数据的文件格式，特别适合科学计算和大数据应用。

### 1.1 HDF5优势

| 特性 | 说明 | 性能提升 |
|------|------|----------|
| **高效压缩** | 支持多种压缩算法，显著减少存储空间 | 存储空间节省50-80% |
| **分层结构** | 类似文件系统的层次结构，便于组织数据 | 数据管理效率提升 |
| **并行I/O** | 支持并行读写，提高大数据处理效率 | 读写性能提升200%+ |
| **元数据支持** | 可存储丰富的元数据信息 | 数据可追溯性提升 |
| **跨平台** | 支持多种编程语言和操作系统 | 兼容性保障 |

---

## 2. HDF5文件结构规范

### 2.1 标准文件结构

```
experiment_data.h5
├── metadata/                    # 实验元数据
│   ├── experiment_info          # 实验基本信息
│   ├── device_config            # 设备配置
│   └── user_info                # 用户信息
├── timeseries/                  # 时序数据
│   ├── position                 # 位置数据
│   ├── magnetic_field           # 磁场数据
│   ├── current                  # 电流数据
│   └── temperature              # 温度数据
├── processed/                   # 处理后的数据
│   ├── normalized               # 归一化数据
│   └── analyzed                 # 分析结果
└── archives/                    # 归档数据
    └── compressed_datasets      # 压缩数据集
```

### 2.2 文件结构定义

```python
"""
HDF5文件结构定义模块

文件名: hdf5_structure.py
路径: backend/core/storage/hdf5_structure.py
功能: 定义HDF5文件的标准结构和命名规范
"""

from dataclasses import dataclass
from enum import Enum
from typing import Dict, List, Optional
from pathlib import Path


class HDF5GroupPath(Enum):
    """**HDF5组路径枚举**。"""
    METADATA = "/metadata"
    TIMESERIES = "/timeseries"
    PROCESSED = "/processed"
    ARCHIVES = "/archives"
    
    @classmethod
    def experiment_metadata(cls, exp_id: int) -> str:
        """获取实验元数据路径。"""
        return f"/experiments/{exp_id}/metadata"
    
    @classmethod
    def experiment_timeseries(cls, exp_id: int) -> str:
        """获取实验时序数据路径。"""
        return f"/experiments/{exp_id}/timeseries"


class HDF5DatasetName(Enum):
    """**HDF5数据集名称枚举**。"""
    # 时序数据
    TIMESTAMP = "timestamp"
    POSITION = "position"
    MAGNETIC_FIELD = "magnetic_field"
    CURRENT = "current"
    TEMPERATURE = "temperature"
    
    # 元数据
    EXPERIMENT_INFO = "experiment_info"
    DEVICE_CONFIG = "device_config"
    USER_INFO = "user_info"


@dataclass
class HDF5FileStructure:
    """
    **HDF5文件结构配置**。
    
    Attributes:
        root_groups: 根组列表
        timeseries_datasets: 时序数据集列表
        metadata_attributes: 元数据属性列表
        compression_config: 压缩配置
    """
    
    root_groups: List[str]
    timeseries_datasets: List[str]
    metadata_attributes: List[str]
    compression_config: Dict[str, any]
    
    @classmethod
    def create_default(cls) -> "HDF5FileStructure":
        """
        创建默认文件结构。
        
        Returns:
            默认文件结构配置
        """
        return cls(
            root_groups=[
                "metadata",
                "timeseries",
                "processed",
                "archives",
            ],
            timeseries_datasets=[
                "timestamp",
                "position",
                "magnetic_field",
                "current",
                "temperature",
            ],
            metadata_attributes=[
                "experiment_id",
                "experiment_name",
                "created_at",
                "user_id",
                "device_ids",
                "sample_rate",
                "duration_seconds",
            ],
            compression_config={
                "compression": "gzip",
                "compression_opts": 4,
                "shuffle": True,
                "fletcher32": True,
            },
        )
```

---

## 3. 分块存储规范

### 3.1 分块策略

| 数据类型 | 分块大小 | 说明 |
|----------|----------|------|
| **时序数据** | 10000条/块 | 平衡读写性能与内存占用 |
| **图像数据** | 256x256/块 | 适配图像处理算法 |
| **光谱数据** | 1024点/块 | 适配FFT算法 |

### 3.2 分块存储实现

```python
"""
HDF5分块存储实现模块

文件名: hdf5_chunked_storage.py
路径: backend/core/storage/hdf5_chunked_storage.py
功能: 实现HDF5分块存储，优化大数据读写性能
"""

import logging
from dataclasses import dataclass
from typing import Any, Dict, List, Optional, Tuple, Union
from pathlib import Path

import h5py
import numpy as np
from numpy.typing import NDArray

logger = logging.getLogger(__name__)


@dataclass
class ChunkConfig:
    """
    **分块配置**。
    
    Attributes:
        chunk_size: 分块大小（元素数量）
        compression: 压缩算法
        compression_level: 压缩级别（0-9）
        shuffle: 是否启用字节洗牌
        fletcher32: 是否启用校验和
    """
    
    chunk_size: int = 10000
    compression: str = "gzip"
    compression_level: int = 4
    shuffle: bool = True
    fletcher32: bool = True
    
    def to_hdf5_kwargs(self, shape: Tuple[int, ...]) -> Dict[str, Any]:
        """
        转换为HDF5数据集创建参数。
        
        Args:
            shape: 数据形状
        
        Returns:
            HDF5数据集创建参数字典
        """
        # 计算分块形状
        chunk_shape = (min(self.chunk_size, shape[0]),) + shape[1:]
        
        return {
            "chunks": chunk_shape,
            "compression": self.compression,
            "compression_opts": self.compression_level,
            "shuffle": self.shuffle,
            "fletcher32": self.fletcher32,
        }


class HDF5ChunkedStorage:
    """
    **HDF5分块存储管理器**。
    
    提供高效的时序数据分块存储和检索功能，
    支持**增量写入**、**压缩存储**、**完整性校验**。
    
    Attributes:
        file_path: HDF5文件路径
        chunk_config: 分块配置
    """
    
    def __init__(
        self,
        file_path: Union[str, Path],
        chunk_config: Optional[ChunkConfig] = None,
    ):
        """
        初始化分块存储管理器。
        
        Args:
            file_path: HDF5文件路径
            chunk_config: 分块配置，默认使用推荐配置
        """
        self.file_path = Path(file_path)
        self.chunk_config = chunk_config or ChunkConfig()
        
        # 确保目录存在
        self.file_path.parent.mkdir(parents=True, exist_ok=True)
    
    def create_experiment_dataset(
        self,
        experiment_id: int,
        dataset_names: List[str],
        dtype: np.dtype = np.float64,
        metadata: Optional[Dict[str, Any]] = None,
    ) -> None:
        """
        **为实验创建数据集结构**。
        
        触发条件：新实验创建时调用
        执行步骤：
        1. 创建实验组
        2. 存储元数据
        3. 创建可扩展数据集
        输出标准：数据集创建成功，可追加数据
        异常处理：实验ID已存在时抛出ValueError
        
        Args:
            experiment_id: 实验ID
            dataset_names: 数据集名称列表
            dtype: 数据类型
            metadata: 实验元数据
        
        Raises:
            ValueError: 实验ID已存在
            IOError: 文件创建失败
        """
        with h5py.File(self.file_path, "a") as f:
            # 创建实验组
            exp_group_path = f"/experiments/{experiment_id}"
            
            if exp_group_path in f:
                raise ValueError(f"实验ID {experiment_id} 已存在")
            
            exp_group = f.create_group(exp_group_path)
            
            # 存储元数据
            if metadata:
                meta_group = exp_group.create_group("metadata")
                for key, value in metadata.items():
                    meta_group.attrs[key] = str(value)
            
            # 创建时序数据组
            timeseries_group = exp_group.create_group("timeseries")
            
            # 创建可扩展数据集
            for name in dataset_names:
                # 分块配置
                chunk_kwargs = self.chunk_config.to_hdf5_kwargs((self.chunk_config.chunk_size,))
                
                # 创建可扩展数据集
                timeseries_group.create_dataset(
                    name,
                    shape=(0,),
                    maxshape=(None,),
                    dtype=dtype,
                    **chunk_kwargs,
                )
            
            logger.info(f"创建实验数据集: {experiment_id}, 数据集: {dataset_names}")
    
    def append_data(
        self,
        experiment_id: int,
        data: Dict[str, NDArray],
    ) -> int:
        """
        **追加时序数据**。
        
        触发条件：实验数据采集时调用
        执行步骤：
        1. 定位数据集
        2. 扩展数据集大小
        3. 写入新数据
        输出标准：返回追加的数据点数量
        异常处理：实验或数据集不存在时抛出KeyError
        
        Args:
            experiment_id: 实验ID
            data: 数据字典 {数据集名称: 数据数组}
        
        Returns:
            追加的数据点数量
        
        Raises:
            KeyError: 实验或数据集不存在
            ValueError: 数据形状不匹配
        """
        with h5py.File(self.file_path, "a") as f:
            timeseries_path = f"/experiments/{experiment_id}/timeseries"
            
            if timeseries_path not in f:
                raise KeyError(f"实验 {experiment_id} 不存在")
            
            timeseries = f[timeseries_path]
            
            # 获取第一个数据集的当前大小
            first_dataset = list(data.keys())[0]
            old_size = timeseries[first_dataset].shape[0]
            new_size = old_size + len(data[first_dataset])
            
            # 扩展并写入数据
            for name, values in data.items():
                if name not in timeseries:
                    raise KeyError(f"数据集 {name} 不存在")
                
                dataset = timeseries[name]
                
                # 扩展数据集
                dataset.resize(new_size, axis=0)
                
                # 写入新数据
                dataset[old_size:new_size] = values
            
            logger.debug(f"追加数据: 实验={experiment_id}, 数量={new_size - old_size}")
            
            return new_size - old_size
    
    def read_data(
        self,
        experiment_id: int,
        dataset_names: Optional[List[str]] = None,
        start_idx: Optional[int] = None,
        end_idx: Optional[int] = None,
    ) -> Dict[str, NDArray]:
        """
        **读取时序数据**。
        
        触发条件：数据查询或分析时调用
        执行步骤：
        1. 定位数据集
        2. 按索引范围读取
        3. 返回数据字典
        输出标准：返回数据字典
        异常处理：实验不存在时抛出KeyError
        
        Args:
            experiment_id: 实验ID
            dataset_names: 数据集名称列表，None表示读取所有
            start_idx: 起始索引
            end_idx: 结束索引
        
        Returns:
            数据字典 {数据集名称: 数据数组}
        
        Raises:
            KeyError: 实验不存在
        """
        with h5py.File(self.file_path, "r") as f:
            timeseries_path = f"/experiments/{experiment_id}/timeseries"
            
            if timeseries_path not in f:
                raise KeyError(f"实验 {experiment_id} 不存在")
            
            timeseries = f[timeseries_path]
            
            # 确定要读取的数据集
            if dataset_names is None:
                dataset_names = list(timeseries.keys())
            
            # 读取数据
            result = {}
            for name in dataset_names:
                if name in timeseries:
                    dataset = timeseries[name]
                    
                    if start_idx is not None and end_idx is not None:
                        result[name] = dataset[start_idx:end_idx]
                    else:
                        result[name] = dataset[:]
            
            return result
    
    def read_chunked(
        self,
        experiment_id: int,
        dataset_name: str,
        chunk_index: int,
    ) -> NDArray:
        """
        **按块读取数据**。
        
        触发条件：大数据分块处理时调用
        执行步骤：计算块索引范围并读取
        输出标准：返回数据块数组
        异常处理：索引越界时返回空数组
        
        Args:
            experiment_id: 实验ID
            dataset_name: 数据集名称
            chunk_index: 块索引
        
        Returns:
            数据块数组
        """
        start_idx = chunk_index * self.chunk_config.chunk_size
        end_idx = start_idx + self.chunk_config.chunk_size
        
        data = self.read_data(
            experiment_id,
            [dataset_name],
            start_idx,
            end_idx,
        )
        
        return data[dataset_name]
    
    def get_statistics(self, experiment_id: int) -> Dict[str, Any]:
        """
        **获取实验数据统计信息**。
        
        触发条件：数据概览或监控时调用
        执行步骤：遍历数据集统计信息
        输出标准：返回统计信息字典
        
        Args:
            experiment_id: 实验ID
        
        Returns:
            统计信息字典
        """
        with h5py.File(self.file_path, "r") as f:
            timeseries_path = f"/experiments/{experiment_id}/timeseries"
            
            if timeseries_path not in f:
                raise KeyError(f"实验 {experiment_id} 不存在")
            
            timeseries = f[timeseries_path]
            
            stats = {
                "experiment_id": experiment_id,
                "datasets": {},
            }
            
            for name in timeseries.keys():
                dataset = timeseries[name]
                
                stats["datasets"][name] = {
                    "shape": dataset.shape,
                    "dtype": str(dataset.dtype),
                    "size_bytes": dataset.nbytes,
                    "compressed_bytes": dataset.id.get_storage_size(),
                    "compression_ratio": dataset.nbytes / max(dataset.id.get_storage_size(), 1),
                }
            
            return stats
    
    def get_metadata(self, experiment_id: int) -> Dict[str, Any]:
        """
        **获取实验元数据**。
        
        触发条件：实验信息查询时调用
        执行步骤：读取元数据组属性
        输出标准：返回元数据字典
        
        Args:
            experiment_id: 实验ID
        
        Returns:
            元数据字典
        """
        with h5py.File(self.file_path, "r") as f:
            metadata_path = f"/experiments/{experiment_id}/metadata"
            
            if metadata_path not in f:
                return {}
            
            metadata_group = f[metadata_path]
            
            return dict(metadata_group.attrs)
```

---

## 4. 压缩规范

### 4.1 压缩算法选择

| 压缩算法 | 压缩比 | 压缩速度 | 解压速度 | 适用场景 |
|----------|--------|----------|----------|----------|
| **gzip** | 高 | 中 | 中 | 通用场景（推荐） |
| **lzf** | 中 | 快 | 快 | 实时数据 |
| **szip** | 高 | 快 | 快 | 科学数据（需许可） |
| **none** | - | 最快 | 最快 | 临时数据 |

### 4.2 压缩配置实现

```python
"""
HDF5压缩配置模块

文件名: hdf5_compression.py
路径: backend/core/storage/hdf5_compression.py
功能: 定义HDF5压缩策略和配置
"""

from dataclasses import dataclass
from enum import Enum
from typing import Any, Dict, Optional


class CompressionAlgorithm(Enum):
    """**压缩算法枚举**。"""
    NONE = None
    GZIP = "gzip"
    LZF = "lzf"
    SZIP = "szip"


@dataclass
class CompressionConfig:
    """
    **压缩配置**。
    
    Attributes:
        algorithm: 压缩算法
        level: 压缩级别（0-9，仅gzip）
        shuffle: 是否启用字节洗牌
        fletcher32: 是否启用校验和
    """
    
    algorithm: CompressionAlgorithm = CompressionAlgorithm.GZIP
    level: int = 4
    shuffle: bool = True
    fletcher32: bool = True
    
    def to_hdf5_kwargs(self) -> Dict[str, Any]:
        """
        转换为HDF5数据集创建参数。
        
        Returns:
            HDF5数据集创建参数字典
        """
        kwargs = {}
        
        if self.algorithm != CompressionAlgorithm.NONE:
            kwargs["compression"] = self.algorithm.value
            
            if self.algorithm == CompressionAlgorithm.GZIP:
                kwargs["compression_opts"] = self.level
        
        if self.shuffle:
            kwargs["shuffle"] = True
        
        if self.fletcher32:
            kwargs["fletcher32"] = True
        
        return kwargs


# 预定义压缩配置
COMPRESSION_CONFIGS = {
    "high_compression": CompressionConfig(
        algorithm=CompressionAlgorithm.GZIP,
        level=9,
        shuffle=True,
        fletcher32=True,
    ),
    "balanced": CompressionConfig(
        algorithm=CompressionAlgorithm.GZIP,
        level=4,
        shuffle=True,
        fletcher32=True,
    ),
    "fast": CompressionConfig(
        algorithm=CompressionAlgorithm.LZF,
        shuffle=True,
        fletcher32=True,
    ),
    "none": CompressionConfig(
        algorithm=CompressionAlgorithm.NONE,
        shuffle=False,
        fletcher32=False,
    ),
}


def get_compression_config(preset: str = "balanced") -> CompressionConfig:
    """
    **获取预定义压缩配置**。
    
    触发条件：创建HDF5数据集时调用
    执行步骤：根据预设名称返回配置
    输出标准：返回压缩配置对象
    异常处理：预设名称无效时抛出ValueError
    
    Args:
        preset: 预设名称（high_compression/balanced/fast/none）
    
    Returns:
        压缩配置
    
    Raises:
        ValueError: 预设名称无效
    """
    if preset not in COMPRESSION_CONFIGS:
        raise ValueError(
            f"无效的压缩预设: {preset}, "
            f"可选: {list(COMPRESSION_CONFIGS.keys())}"
        )
    
    return COMPRESSION_CONFIGS[preset]
```

---

## 5. 元数据规范

### 5.1 元数据结构

```python
"""
HDF5元数据规范模块

文件名: hdf5_metadata.py
路径: backend/core/storage/hdf5_metadata.py
功能: 定义HDF5元数据结构和验证规则
"""

from dataclasses import dataclass, field, asdict
from datetime import datetime
from typing import Any, Dict, List, Optional
import json


@dataclass
class ExperimentMetadata:
    """
    **实验元数据**。
    
    Attributes:
        experiment_id: 实验唯一标识
        experiment_name: 实验名称
        experiment_type: 实验类型
        created_at: 创建时间
        user_id: 用户ID
        user_name: 用户名
        device_ids: 设备ID列表
        sample_rate: 采样率（Hz）
        duration_seconds: 实验时长（秒）
        total_data_points: 总数据点数
        description: 实验描述
        tags: 标签列表
        custom_attributes: 自定义属性
    """
    
    experiment_id: int
    experiment_name: str
    experiment_type: str
    created_at: str
    user_id: int
    user_name: str
    device_ids: List[str] = field(default_factory=list)
    sample_rate: float = 1000.0
    duration_seconds: float = 0.0
    total_data_points: int = 0
    description: str = ""
    tags: List[str] = field(default_factory=list)
    custom_attributes: Dict[str, Any] = field(default_factory=dict)
    
    @classmethod
    def create(
        cls,
        experiment_id: int,
        experiment_name: str,
        experiment_type: str,
        user_id: int,
        user_name: str,
        **kwargs,
    ) -> "ExperimentMetadata":
        """
        创建实验元数据。
        
        Args:
            experiment_id: 实验ID
            experiment_name: 实验名称
            experiment_type: 实验类型
            user_id: 用户ID
            user_name: 用户名
            **kwargs: 其他属性
        
        Returns:
            实验元数据实例
        """
        return cls(
            experiment_id=experiment_id,
            experiment_name=experiment_name,
            experiment_type=experiment_type,
            created_at=datetime.now().isoformat(),
            user_id=user_id,
            user_name=user_name,
            **kwargs,
        )
    
    def to_hdf5_attrs(self) -> Dict[str, str]:
        """
        转换为HDF5属性字典。
        
        Returns:
            HDF5属性字典
        """
        attrs = asdict(self)
        
        # 转换列表和字典为JSON字符串
        attrs["device_ids"] = json.dumps(attrs["device_ids"])
        attrs["tags"] = json.dumps(attrs["tags"])
        attrs["custom_attributes"] = json.dumps(attrs["custom_attributes"])
        
        return attrs
    
    @classmethod
    def from_hdf5_attrs(cls, attrs: Dict[str, Any]) -> "ExperimentMetadata":
        """
        从HDF5属性创建元数据实例。
        
        Args:
            attrs: HDF5属性字典
        
        Returns:
            实验元数据实例
        """
        # 解析JSON字符串
        attrs = dict(attrs)
        
        attrs["device_ids"] = json.loads(attrs.get("device_ids", "[]"))
        attrs["tags"] = json.loads(attrs.get("tags", "[]"))
        attrs["custom_attributes"] = json.loads(attrs.get("custom_attributes", "{}"))
        
        return cls(**attrs)


@dataclass
class DeviceConfigMetadata:
    """
    **设备配置元数据**。
    
    Attributes:
        device_id: 设备ID
        device_type: 设备类型
        device_name: 设备名称
        config: 设备配置
        calibration_date: 校准日期
        calibration_params: 校准参数
    """
    
    device_id: str
    device_type: str
    device_name: str
    config: Dict[str, Any] = field(default_factory=dict)
    calibration_date: Optional[str] = None
    calibration_params: Dict[str, Any] = field(default_factory=dict)
    
    def to_hdf5_attrs(self) -> Dict[str, str]:
        """转换为HDF5属性字典。"""
        attrs = asdict(self)
        attrs["config"] = json.dumps(attrs["config"])
        attrs["calibration_params"] = json.dumps(attrs["calibration_params"])
        return attrs
    
    @classmethod
    def from_hdf5_attrs(cls, attrs: Dict[str, Any]) -> "DeviceConfigMetadata":
        """从HDF5属性创建实例。"""
        attrs = dict(attrs)
        attrs["config"] = json.loads(attrs.get("config", "{}"))
        attrs["calibration_params"] = json.loads(attrs.get("calibration_params", "{}"))
        return cls(**attrs)
```

---

## 相关文档

- [返回存储方案概述](./README.md) - 存储方案总览
- [SQLite数据库优化](./sqlite-optimization.md) - 数据库优化策略
- [数据模型](file:///d:/cauc-sep/docs/technical-docs/05-数据库设计/数据模型.md) - 数据模型设计

---

## 关联上下文
→ 关联：SQLite性能优化-数据归档规范
→ 关联：数据模型-核心数据模型
→ 关联：后端架构-存储层设计
→ 关联：数据流设计-时序数据处理

---

## 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| v1.0.0 | 2026-03-28 | Agent | 初始版本 |
| v2.0.0 | 2026-03-28 | Agent | 完善元数据规范，添加版本历史 |

---

> **文档维护**: 本文档随项目迭代持续更新，如有疑问请联系开发团队。
