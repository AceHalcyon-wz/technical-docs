## 📌 元数据
- 文档版本：v2.1.0
- 最后更新：2026-03-28
- 检索标签：#无人值守实验 #数据缓存 #内存缓冲 #增量存储 #完整性校验 #HDF5 #数据保护 #缓存策略
- 关联模块：自动监控、断点恢复、数据安全、backend.core.storage
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

# 数据缓存机制

**版本**: v1.0.0  
**更新日期**: 2026-03-28  
**所属模块**: [长时程无人值守实验](./README.md)

---

## 目录

- [内存数据缓存](#内存数据缓存)
- [数据缓存服务](#数据缓存服务)
- [完整性校验机制](#完整性校验机制)
- [增量数据存储](#增量数据存储)
- [相关文档](#相关文档)

---

## 内存数据缓存

```python
"""
文件名: data_buffer.py
路径: backend/core/storage/data_buffer.py
功能: 内存数据缓冲区实现
作者: Agent
创建日期: 2026-03-28
"""

from collections import deque
from typing import Dict, Optional
import asyncio
import numpy as np
import logging

logger = logging.getLogger(__name__)


class DataBuffer:
    """
    数据缓冲区
    
    提供内存级数据缓存，支持快速写入和批量刷新。
    
    Attributes:
        max_size: 最大缓冲区大小
        flush_threshold: 刷新阈值
    """

    def __init__(
        self,
        max_size: int = 10000,
        flush_threshold: int = 5000
    ):
        """
        初始化数据缓冲区
        
        Args:
            max_size: 最大缓冲区大小
            flush_threshold: 刷新阈值
        """
        self.max_size = max_size
        self.flush_threshold = flush_threshold
        self._buffers: Dict[str, deque] = {}
        self._lock = asyncio.Lock()

    async def append(
        self,
        dataset_name: str,
        data: np.ndarray
    ) -> bool:
        """
        追加数据到缓冲区
        
        Args:
            dataset_name: 数据集名称
            data: 数据数组
        
        Returns:
            bool: 是否需要刷新
        """
        async with self._lock:
            if dataset_name not in self._buffers:
                self._buffers[dataset_name] = deque(maxlen=self.max_size)
            
            self._buffers[dataset_name].append(data)
            
            total_size = sum(len(buf) for buf in self._buffers.values())
            return total_size >= self.flush_threshold

    async def get_buffer_data(self, dataset_name: str) -> Optional[np.ndarray]:
        """
        获取缓冲区数据
        
        Args:
            dataset_name: 数据集名称
        
        Returns:
            Optional[np.ndarray]: 数据数组
        """
        async with self._lock:
            if dataset_name not in self._buffers:
                return None
            
            buffer = self._buffers[dataset_name]
            if not buffer:
                return None
            
            return np.concatenate(list(buffer))

    async def clear_buffer(self, dataset_name: str) -> None:
        """清空缓冲区"""
        async with self._lock:
            if dataset_name in self._buffers:
                self._buffers[dataset_name].clear()

    async def get_all_buffers(self) -> Dict[str, np.ndarray]:
        """获取所有缓冲区数据"""
        async with self._lock:
            result = {}
            for name, buffer in self._buffers.items():
                if buffer:
                    result[name] = np.concatenate(list(buffer))
            return result

    async def clear_all(self) -> None:
        """清空所有缓冲区"""
        async with self._lock:
            for buffer in self._buffers.values():
                buffer.clear()

    async def get_buffer_size(self, dataset_name: str) -> int:
        """获取缓冲区大小"""
        async with self._lock:
            if dataset_name in self._buffers:
                return len(self._buffers[dataset_name])
            return 0

    async def get_total_size(self) -> int:
        """获取总缓冲区大小"""
        async with self._lock:
            return sum(len(buf) for buf in self._buffers.values())
```

---

## 数据缓存服务

```python
"""
文件名: data_cache_service.py
路径: backend/core/storage/data_cache_service.py
功能: 数据缓存服务实现
作者: Agent
创建日期: 2026-03-28
"""

import asyncio
import logging
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from .data_buffer import DataBuffer
    from .incremental_storage import IncrementalDataStorage

logger = logging.getLogger(__name__)


class DataCacheService:
    """
    数据缓存服务
    
    管理数据缓冲区，提供自动刷新能力。
    
    Attributes:
        buffer: 数据缓冲区
        storage: 数据存储
        auto_flush: 是否自动刷新
        flush_interval: 刷新间隔 (s)
    """

    def __init__(
        self,
        buffer: "DataBuffer",
        storage: "IncrementalDataStorage",
        auto_flush: bool = True,
        flush_interval: float = 10.0
    ):
        """
        初始化数据缓存服务
        
        Args:
            buffer: 数据缓冲区
            storage: 数据存储
            auto_flush: 是否自动刷新
            flush_interval: 刷新间隔 (s)
        """
        self.buffer = buffer
        self.storage = storage
        self.auto_flush = auto_flush
        self.flush_interval = flush_interval
        self._flush_task = None
        self._running = False
        self._flush_count = 0

    async def start_auto_flush(self) -> None:
        """启动自动刷新"""
        if not self.auto_flush:
            return
        
        self._running = True
        self._flush_task = asyncio.create_task(self._auto_flush_loop())
        logger.info("[DataCacheService] 自动刷新已启动")

    async def stop_auto_flush(self) -> None:
        """停止自动刷新"""
        self._running = False
        if self._flush_task:
            self._flush_task.cancel()
            try:
                await self._flush_task
            except asyncio.CancelledError:
                pass
        
        await self.flush()
        logger.info("[DataCacheService] 自动刷新已停止")

    async def _auto_flush_loop(self) -> None:
        """自动刷新循环"""
        while self._running:
            await asyncio.sleep(self.flush_interval)
            await self.flush()

    async def append_data(
        self,
        dataset_name: str,
        data: np.ndarray
    ) -> None:
        """
        追加数据
        
        Args:
            dataset_name: 数据集名称
            data: 数据数组
        """
        need_flush = await self.buffer.append(dataset_name, data)
        
        if need_flush:
            await self.flush()

    async def flush(self) -> None:
        """刷新缓冲区到存储"""
        buffers = await self.buffer.get_all_buffers()
        
        if not buffers:
            return
        
        for dataset_name, data in buffers.items():
            self.storage.append_data(dataset_name, data)
            await self.buffer.clear_buffer(dataset_name)
        
        self.storage.flush()
        self._flush_count += 1
        
        logger.debug(
            f"[DataCacheService] 数据缓冲区已刷新 | "
            f"数据集数: {len(buffers)} | "
            f"刷新次数: {self._flush_count}"
        )

    async def force_flush(self) -> None:
        """强制刷新（忽略自动刷新状态）"""
        await self.flush()

    def get_statistics(self) -> dict:
        """获取统计信息"""
        return {
            "flush_count": self._flush_count,
            "auto_flush_enabled": self.auto_flush,
            "flush_interval": self.flush_interval,
            "running": self._running,
        }


import numpy as np
```

---

## 完整性校验机制

```python
"""
文件名: integrity_checker.py
路径: backend/core/storage/integrity_checker.py
功能: 数据完整性校验实现
作者: Agent
创建日期: 2026-03-28
"""

import hashlib
import logging
from pathlib import Path
from typing import Dict, List

logger = logging.getLogger(__name__)


class DataIntegrityChecker:
    """
    数据完整性校验器
    
    提供多种数据完整性校验方法。
    """

    @staticmethod
    async def calculate_file_checksum(
        filepath: str,
        algorithm: str = "sha256"
    ) -> str:
        """
        计算文件校验和
        
        Args:
            filepath: 文件路径
            algorithm: 哈希算法 (md5/sha1/sha256)
        
        Returns:
            str: 校验和
        """
        if algorithm == "md5":
            hasher = hashlib.md5()
        elif algorithm == "sha1":
            hasher = hashlib.sha1()
        else:
            hasher = hashlib.sha256()
        
        path = Path(filepath)
        if not path.exists():
            raise FileNotFoundError(f"文件不存在: {filepath}")
        
        with open(path, 'rb') as f:
            for chunk in iter(lambda: f.read(4096), b''):
                hasher.update(chunk)
        
        return hasher.hexdigest()

    @staticmethod
    async def verify_file_integrity(
        filepath: str,
        expected_checksum: str,
        algorithm: str = "sha256"
    ) -> bool:
        """
        验证文件完整性
        
        Args:
            filepath: 文件路径
            expected_checksum: 预期校验和
            algorithm: 哈希算法
        
        Returns:
            bool: 是否通过验证
        """
        try:
            actual_checksum = await DataIntegrityChecker.calculate_file_checksum(
                filepath,
                algorithm
            )
            return actual_checksum == expected_checksum
        except Exception as e:
            logger.error(f"文件完整性验证失败: {filepath}, 错误: {str(e)}")
            return False

    @staticmethod
    async def verify_hdf5_integrity(filepath: str) -> bool:
        """
        验证HDF5文件完整性
        
        Args:
            filepath: HDF5文件路径
        
        Returns:
            bool: 是否通过验证
        """
        import h5py
        
        try:
            with h5py.File(filepath, 'r') as f:
                if not f.id:
                    return False
                
                def check_dataset(name, obj):
                    if isinstance(obj, h5py.Dataset):
                        _ = obj.shape
                        _ = obj.dtype
                
                f.visititems(check_dataset)
            
            return True
        
        except Exception as e:
            logger.error(f"HDF5文件完整性验证失败: {filepath}, 错误: {str(e)}")
            return False

    @staticmethod
    async def verify_experiment_data_integrity(
        data_files: List[str],
        expected_checksums: Dict[str, str]
    ) -> Dict[str, bool]:
        """
        验证实验数据完整性
        
        Args:
            data_files: 数据文件列表
            expected_checksums: 预期校验和字典
        
        Returns:
            Dict[str, bool]: 文件验证结果字典
        """
        results = {}
        
        for filepath in data_files:
            expected = expected_checksums.get(filepath)
            if expected:
                results[filepath] = await DataIntegrityChecker.verify_file_integrity(
                    filepath,
                    expected
                )
            else:
                results[filepath] = Path(filepath).exists()
        
        return results

    @staticmethod
    async def calculate_directory_checksum(
        directory: str,
        algorithm: str = "sha256"
    ) -> str:
        """
        计算目录校验和
        
        Args:
            directory: 目录路径
            algorithm: 哈希算法
        
        Returns:
            str: 校验和
        """
        if algorithm == "md5":
            hasher = hashlib.md5()
        elif algorithm == "sha1":
            hasher = hashlib.sha1()
        else:
            hasher = hashlib.sha256()
        
        dir_path = Path(directory)
        if not dir_path.exists():
            raise FileNotFoundError(f"目录不存在: {directory}")
        
        files = sorted(dir_path.rglob("*"))
        
        for filepath in files:
            if filepath.is_file():
                hasher.update(filepath.name.encode())
                with open(filepath, 'rb') as f:
                    for chunk in iter(lambda: f.read(4096), b''):
                        hasher.update(chunk)
        
        return hasher.hexdigest()
```

---

## 增量数据存储

```python
"""
文件名: incremental_storage.py
路径: backend/core/storage/incremental_storage.py
功能: HDF5增量数据存储实现
作者: Agent
创建日期: 2026-03-28
"""

import h5py
import numpy as np
import logging
from pathlib import Path
from typing import Dict, List, Optional

logger = logging.getLogger(__name__)


class IncrementalDataStorage:
    """
    增量数据存储
    
    提供HDF5增量写入能力，支持大数据量存储。
    
    Attributes:
        filepath: HDF5文件路径
        chunk_size: 分块大小
        compression: 压缩算法
        compression_level: 压缩级别
    """

    def __init__(
        self,
        filepath: str,
        chunk_size: int = 10000,
        compression: str = "gzip",
        compression_level: int = 4
    ):
        """
        初始化增量存储
        
        Args:
            filepath: HDF5文件路径
            chunk_size: 分块大小
            compression: 压缩算法
            compression_level: 压缩级别
        """
        self.filepath = filepath
        self.chunk_size = chunk_size
        self.compression = compression
        self.compression_level = compression_level
        self._buffer: Dict[str, List[np.ndarray]] = {}
        self._buffer_count = 0
        self._write_count = 0
        
        Path(filepath).parent.mkdir(parents=True, exist_ok=True)

    def append_data(self, dataset_name: str, data: np.ndarray) -> None:
        """
        追加数据
        
        Args:
            dataset_name: 数据集名称
            data: 数据数组
        """
        if dataset_name not in self._buffer:
            self._buffer[dataset_name] = []
        
        self._buffer[dataset_name].append(data)
        self._buffer_count += 1
        
        if self._buffer_count >= self.chunk_size:
            self.flush()

    def flush(self) -> None:
        """将缓冲数据写入文件"""
        if not self._buffer:
            return
        
        with h5py.File(self.filepath, 'a') as f:
            for dataset_name, data_list in self._buffer.items():
                data = np.concatenate(data_list)
                
                if dataset_name in f:
                    existing = f[dataset_name][:]
                    new_data = np.concatenate([existing, data])
                    del f[dataset_name]
                    
                    f.create_dataset(
                        dataset_name,
                        data=new_data,
                        compression=self.compression,
                        compression_opts=self.compression_level
                    )
                else:
                    f.create_dataset(
                        dataset_name,
                        data=data,
                        compression=self.compression,
                        compression_opts=self.compression_level
                    )
        
        self._buffer.clear()
        self._buffer_count = 0
        self._write_count += 1
        
        logger.debug(
            f"[IncrementalStorage] 数据已写入: {self.filepath} | "
            f"写入次数: {self._write_count}"
        )

    def get_data(self, dataset_name: str) -> Optional[np.ndarray]:
        """
        读取数据
        
        Args:
            dataset_name: 数据集名称
        
        Returns:
            Optional[np.ndarray]: 数据数组
        """
        self.flush()
        
        with h5py.File(self.filepath, 'r') as f:
            if dataset_name in f:
                return f[dataset_name][:]
        
        return None

    def get_dataset_info(self, dataset_name: str) -> Optional[dict]:
        """
        获取数据集信息
        
        Args:
            dataset_name: 数据集名称
        
        Returns:
            Optional[dict]: 数据集信息
        """
        self.flush()
        
        with h5py.File(self.filepath, 'r') as f:
            if dataset_name in f:
                dataset = f[dataset_name]
                return {
                    "shape": dataset.shape,
                    "dtype": str(dataset.dtype),
                    "size": dataset.size,
                    "compression": dataset.compression,
                    "chunks": dataset.chunks
                }
        
        return None

    def list_datasets(self) -> List[str]:
        """列出所有数据集"""
        self.flush()
        
        with h5py.File(self.filepath, 'r') as f:
            return list(f.keys())

    def get_file_info(self) -> dict:
        """获取文件信息"""
        self.flush()
        
        path = Path(self.filepath)
        if not path.exists():
            return {}
        
        with h5py.File(self.filepath, 'r') as f:
            datasets = {}
            for name in f.keys():
                datasets[name] = {
                    "shape": f[name].shape,
                    "dtype": str(f[name].dtype),
                    "size": f[name].size
                }
            
            return {
                "filepath": self.filepath,
                "file_size": path.stat().st_size,
                "datasets": datasets,
                "write_count": self._write_count
            }

    def delete_dataset(self, dataset_name: str) -> bool:
        """
        删除数据集
        
        Args:
            dataset_name: 数据集名称
        
        Returns:
            bool: 是否成功删除
        """
        self.flush()
        
        with h5py.File(self.filepath, 'a') as f:
            if dataset_name in f:
                del f[dataset_name]
                logger.info(f"[IncrementalStorage] 数据集已删除: {dataset_name}")
                return True
        
        return False

    def get_statistics(self) -> dict:
        """获取统计信息"""
        return {
            "filepath": self.filepath,
            "chunk_size": self.chunk_size,
            "compression": self.compression,
            "compression_level": self.compression_level,
            "write_count": self._write_count,
            "buffer_count": self._buffer_count,
        }
```

---

## 相关文档

- [返回模块概述](./README.md)
- [断点恢复机制](./snapshot-recovery.md)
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
