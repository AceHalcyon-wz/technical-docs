# 前端优化指南

<!--
文件名: frontend-optimization.md
路径: docs/technical-docs/12-developer-guide/perf-optimization/frontend-optimization.md
功能: 前端性能优化，包含渲染优化、资源优化、状态管理优化
作者: Tech Writer Agent
创建日期: 2026-03-28
版本: v1.0.0
-->

## 📌 元数据
- 文档版本：v1.0.0
- 最后更新：2026-03-28
- 检索标签：#前端优化 #渲染优化 #虚拟滚动 #懒加载 #状态管理
- 关联模块：Vue组件、状态管理、资源加载
- 适用范围：Trae Agent 提示词、RAG检索、项目开发

---

**版本**: v1.0.0
**更新日期**: 2026-03-28
**所属模块**: [性能优化指南](./README.md)

---

## 目录

- [渲染优化](#渲染优化)
- [资源优化](#资源优化)
- [状态管理优化](#状态管理优化)
- [网络优化](#网络优化)

---

## 渲染优化

### 组件懒加载

```typescript
/**
 * @file router/index.ts
 * @description 路由配置，使用懒加载优化首屏加载
 */

import { createRouter, createWebHistory } from 'vue-router';

const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/',
      name: 'Home',
      component: () => import('@/views/Home.vue'),
    },
    {
      path: '/experiment',
      name: 'Experiment',
      // **路由级懒加载**
      component: () => import('@/views/experiment/ExperimentList.vue'),
    },
    {
      path: '/experiment/:id',
      name: 'ExperimentDetail',
      component: () => import('@/views/experiment/ExperimentDetail.vue'),
    },
    {
      path: '/device',
      name: 'Device',
      component: () => import('@/views/device/DeviceControl.vue'),
    },
  ],
});

export default router;
```

### 虚拟滚动

大数据列表使用虚拟滚动优化：

```vue
<!-- components/common/VirtualList.vue -->
<script setup lang="ts">
/**
 * @file components/common/VirtualList.vue
 * @description 虚拟滚动列表组件
 */

import { ref, computed, onMounted, onUnmounted, watch } from 'vue';

interface Props {
  items: any[];
  itemHeight: number;
  visibleCount?: number;
}

const props = withDefaults(defineProps<Props>(), {
  visibleCount: 20,
});

const containerRef = ref<HTMLElement | null>(null);
const scrollTop = ref(0);

// 计算可见范围
const startIndex = computed(() => {
  return Math.floor(scrollTop.value / props.itemHeight);
});

const endIndex = computed(() => {
  return Math.min(
    startIndex.value + props.visibleCount,
    props.items.length
  );
});

// 可见项
const visibleItems = computed(() => {
  return props.items.slice(startIndex.value, endIndex.value);
});

// 总高度
const totalHeight = computed(() => {
  return props.items.length * props.itemHeight;
});

// 偏移量
const offsetY = computed(() => {
  return startIndex.value * props.itemHeight;
});

// 滚动处理
function handleScroll(event: Event) {
  const target = event.target as HTMLElement;
  scrollTop.value = target.scrollTop;
}

// 防抖处理
let scrollTimer: number | null = null;
function handleScrollDebounced(event: Event) {
  if (scrollTimer) {
    clearTimeout(scrollTimer);
  }
  scrollTimer = window.setTimeout(() => {
    handleScroll(event);
  }, 16); // 约60fps
}

onUnmounted(() => {
  if (scrollTimer) {
    clearTimeout(scrollTimer);
  }
});
</script>

<template>
  <div
    ref="containerRef"
    class="virtual-list"
    @scroll="handleScrollDebounced"
  >
    <div
      class="virtual-list__content"
      :style="{ height: `${totalHeight}px` }"
    >
      <div
        class="virtual-list__items"
        :style="{ transform: `translateY(${offsetY}px)` }"
      >
        <div
          v-for="(item, index) in visibleItems"
          :key="startIndex + index"
          class="virtual-list__item"
          :style="{ height: `${itemHeight}px` }"
        >
          <slot :item="item" :index="startIndex + index" />
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
.virtual-list {
  height: 100%;
  overflow-y: auto;

  &__content {
    position: relative;
  }

  &__items {
    position: absolute;
    width: 100%;
  }
}
</style>
```

### 防抖与节流

```typescript
/**
 * @file utils/performance.ts
 * @description 性能优化工具函数
 */

/**
 * **防抖函数**
 * 
 * @param fn - 要执行的函数
 * @param delay - 延迟时间（毫秒）
 * @returns 防抖后的函数
 */
export function debounce<T extends (...args: any[]) => any>(
  fn: T,
  delay: number
): (...args: Parameters<T>) => void {
  let timer: number | null = null;

  return function (this: any, ...args: Parameters<T>) {
    if (timer) {
      clearTimeout(timer);
    }

    timer = window.setTimeout(() => {
      fn.apply(this, args);
      timer = null;
    }, delay);
  };
}

/**
 * **节流函数**
 * 
 * @param fn - 要执行的函数
 * @param limit - 时间间隔（毫秒）
 * @returns 节流后的函数
 */
export function throttle<T extends (...args: any[]) => any>(
  fn: T,
  limit: number
): (...args: Parameters<T>) => void {
  let inThrottle = false;

  return function (this: any, ...args: Parameters<T>) {
    if (!inThrottle) {
      fn.apply(this, args);
      inThrottle = true;

      setTimeout(() => {
        inThrottle = false;
      }, limit);
    }
  };
}

/**
 * **requestAnimationFrame节流**
 * 
 * @param fn - 要执行的函数
 * @returns RAF节流后的函数
 */
export function rafThrottle<T extends (...args: any[]) => any>(
  fn: T
): (...args: Parameters<T>) => void {
  let rafId: number | null = null;

  return function (this: any, ...args: Parameters<T>) {
    if (rafId) {
      return;
    }

    rafId = requestAnimationFrame(() => {
      fn.apply(this, args);
      rafId = null;
    });
  };
}
```

### 组件优化示例

```vue
<!-- components/experiment/ExperimentList.vue -->
<script setup lang="ts">
/**
 * @file components/experiment/ExperimentList.vue
 * @description 实验列表组件，包含性能优化
 */

import { ref, computed, watch, onMounted, onUnmounted } from 'vue';
import { debounce, throttle } from '@/utils/performance';
import VirtualList from '@/components/common/VirtualList.vue';
import { experimentApi } from '@/api/experiment';
import type { Experiment } from '@/types/experiment';

// ============== 状态 ==============
const experiments = ref<Experiment[]>([]);
const loading = ref(false);
const searchQuery = ref('');
const page = ref(1);
const hasMore = ref(true);

// ============== 计算属性 ==============
const filteredExperiments = computed(() => {
  if (!searchQuery.value) {
    return experiments.value;
  }
  return experiments.value.filter((exp) =>
    exp.name.toLowerCase().includes(searchQuery.value.toLowerCase())
  );
});

// ============== 方法 ==============

/**
 * 加载实验列表
 */
async function loadExperiments(): Promise<void> {
  if (loading.value || !hasMore.value) return;

  loading.value = true;

  try {
    const response = await experimentApi.getList({
      page: page.value,
      page_size: 50,
    });

    if (response.items.length < 50) {
      hasMore.value = false;
    }

    experiments.value.push(...response.items);
    page.value += 1;
  } catch (error) {
    console.error('加载实验列表失败:', error);
  } finally {
    loading.value = false;
  }
}

/**
 * 搜索处理（防抖）
 */
const handleSearch = debounce((query: string) => {
  searchQuery.value = query;
  page.value = 1;
  experiments.value = [];
  hasMore.value = true;
  loadExperiments();
}, 300);

/**
 * 滚动加载更多（节流）
 */
const handleScroll = throttle(() => {
  const scrollTop = window.scrollY;
  const windowHeight = window.innerHeight;
  const documentHeight = document.documentElement.scrollHeight;

  // 距离底部200px时加载更多
  if (scrollTop + windowHeight >= documentHeight - 200) {
    loadExperiments();
  }
}, 200);

// ============== 生命周期 ==============
onMounted(() => {
  loadExperiments();
  window.addEventListener('scroll', handleScroll);
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
});
</script>

<template>
  <div class="experiment-list">
    <!-- 搜索框 -->
    <el-input
      v-model="searchQuery"
      placeholder="搜索实验..."
      clearable
      @input="handleSearch"
    />

    <!-- 虚拟滚动列表 -->
    <VirtualList
      :items="filteredExperiments"
      :item-height="80"
      :visible-count="15"
    >
      <template #default="{ item }">
        <ExperimentCard :experiment="item" />
      </template>
    </VirtualList>

    <!-- 加载状态 -->
    <div v-if="loading" class="loading-indicator">
      <el-icon class="is-loading"><Loading /></el-icon>
      <span>加载中...</span>
    </div>

    <!-- 没有更多 -->
    <div v-if="!hasMore && !loading" class="no-more">
      没有更多数据
    </div>
  </div>
</template>
```

---

## 资源优化

### 代码分割

```typescript
/**
 * @file vite.config.ts
 * @description Vite构建配置，包含代码分割优化
 */

import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';
import { resolve } from 'path';

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': resolve(__dirname, 'src'),
    },
  },
  build: {
    // 代码分割配置
    rollupOptions: {
      output: {
        // 手动分割代码块
        manualChunks: {
          // Vue核心
          'vue-vendor': ['vue', 'vue-router', 'pinia'],
          // Element Plus
          'element-plus': ['element-plus'],
          // 图表库
          'charts': ['echarts', 'vue-echarts'],
          // 工具库
          'utils': ['lodash-es', 'dayjs'],
        },
      },
    },
    // 分块大小警告阈值
    chunkSizeWarningLimit: 1000,
  },
});
```

### 图片优化

```vue
<!-- components/common/OptimizedImage.vue -->
<script setup lang="ts">
/**
 * @file components/common/OptimizedImage.vue
 * @description 优化图片组件，支持懒加载和占位图
 */

import { ref, onMounted } from 'vue';

interface Props {
  src: string;
  alt?: string;
  placeholder?: string;
  width?: number;
  height?: number;
}

const props = withDefaults(defineProps<Props>(), {
  alt: '',
  placeholder: 'data:image/svg+xml,%3Csvg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 300"%3E%3Crect fill="%23f0f0f0" width="400" height="300"/%3E%3C/svg%3E',
});

const imageSrc = ref(props.placeholder);
const isLoaded = ref(false);
const imageRef = ref<HTMLImageElement | null>(null);

onMounted(() => {
  // 使用Intersection Observer实现懒加载
  if (imageRef.value) {
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            imageSrc.value = props.src;
            observer.disconnect();
          }
        });
      },
      {
        rootMargin: '100px',
      }
    );

    observer.observe(imageRef.value);
  }
});

function handleLoad() {
  isLoaded.value = true;
}
</script>

<template>
  <img
    ref="imageRef"
    :src="imageSrc"
    :alt="alt"
    :width="width"
    :height="height"
    :class="{ 'is-loaded': isLoaded }"
    loading="lazy"
    @load="handleLoad"
  />
</template>

<style scoped lang="scss">
img {
  transition: opacity 0.3s ease;
  opacity: 0.8;

  &.is-loaded {
    opacity: 1;
  }
}
</style>
```

### 资源预加载

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  
  <!-- 预连接到API服务器 -->
  <link rel="preconnect" href="http://localhost:8000">
  <link rel="dns-prefetch" href="http://localhost:8000">
  
  <!-- 预加载关键资源 -->
  <link rel="preload" href="/fonts/inter.woff2" as="font" type="font/woff2" crossorigin>
  
  <!-- 预加载关键CSS -->
  <link rel="preload" href="/assets/index.css" as="style">
  
  <title>CAUC-SEP</title>
</head>
<body>
  <div id="app"></div>
  <script type="module" src="/src/main.ts"></script>
</body>
</html>
```

---

## 状态管理优化

### Pinia Store优化

```typescript
/**
 * @file stores/experiment.ts
 * @description 实验状态管理，包含性能优化
 */

import { defineStore } from 'pinia';
import { ref, computed } from 'vue';
import { experimentApi } from '@/api/experiment';
import type { Experiment } from '@/types/experiment';

export const useExperimentStore = defineStore('experiment', () => {
  // ============== 状态 ==============
  const experiments = ref<Map<number, Experiment>>(new Map());
  const currentExperiment = ref<Experiment | null>(null);
  const loading = ref(false);
  const error = ref<Error | null>(null);

  // ============== 缓存控制 ==============
  const lastFetchTime = ref<number>(0);
  const CACHE_TTL = 5 * 60 * 1000; // 5分钟缓存

  // ============== 计算属性 ==============
  const experimentList = computed(() => {
    return Array.from(experiments.value.values());
  });

  const experimentCount = computed(() => {
    return experiments.value.size;
  });

  // ============== 方法 ==============

  /**
   * 获取实验列表（带缓存）
   */
  async function fetchExperiments(forceRefresh = false): Promise<void> {
    const now = Date.now();

    // 检查缓存是否有效
    if (!forceRefresh && now - lastFetchTime.value < CACHE_TTL) {
      return;
    }

    loading.value = true;
    error.value = null;

    try {
      const response = await experimentApi.getList();

      // 使用Map存储，优化查找性能
      const newMap = new Map<number, Experiment>();
      response.items.forEach((exp) => {
        newMap.set(exp.id, exp);
      });

      experiments.value = newMap;
      lastFetchTime.value = now;
    } catch (e) {
      error.value = e as Error;
    } finally {
      loading.value = false;
    }
  }

  /**
   * 获取单个实验（优先从缓存读取）
   */
  async function fetchExperiment(id: number): Promise<Experiment | null> {
    // 优先从缓存读取
    const cached = experiments.value.get(id);
    if (cached) {
      currentExperiment.value = cached;
      return cached;
    }

    loading.value = true;

    try {
      const experiment = await experimentApi.getById(id);
      experiments.value.set(id, experiment);
      currentExperiment.value = experiment;
      return experiment;
    } catch (e) {
      error.value = e as Error;
      return null;
    } finally {
      loading.value = false;
    }
  }

  /**
   * 更新实验（同步更新缓存）
   */
  async function updateExperiment(
    id: number,
    data: Partial<Experiment>
  ): Promise<boolean> {
    try {
      const updated = await experimentApi.update(id, data);

      // 更新缓存
      experiments.value.set(id, updated);

      if (currentExperiment.value?.id === id) {
        currentExperiment.value = updated;
      }

      return true;
    } catch (e) {
      error.value = e as Error;
      return false;
    }
  }

  /**
   * 清除缓存
   */
  function clearCache(): void {
    experiments.value.clear();
    currentExperiment.value = null;
    lastFetchTime.value = 0;
  }

  return {
    // 状态
    experiments,
    currentExperiment,
    loading,
    error,

    // 计算属性
    experimentList,
    experimentCount,

    // 方法
    fetchExperiments,
    fetchExperiment,
    updateExperiment,
    clearCache,
  };
});
```

### 组合式函数优化

```typescript
/**
 * @file composables/use-debounce-ref.ts
 * @description 防抖响应式引用
 */

import { ref, watch, type Ref } from 'vue';

/**
 * 创建防抖响应式引用
 * 
 * @param value - 初始值
 * @param delay - 延迟时间（毫秒）
 * @returns 防抖后的响应式引用
 */
export function useDebouncedRef<T>(value: T, delay = 300): Ref<T> {
  const debouncedValue = ref(value) as Ref<T>;
  const immediateValue = ref(value) as Ref<T>;

  let timer: number | null = null;

  watch(immediateValue, (newValue) => {
    if (timer) {
      clearTimeout(timer);
    }

    timer = window.setTimeout(() => {
      debouncedValue.value = newValue;
    }, delay);
  });

  return {
    get value() {
      return immediateValue.value;
    },
    set value(newValue: T) {
      immediateValue.value = newValue;
    },
  } as Ref<T>;
}
```

---

## 网络优化

### 请求合并

```typescript
/**
 * @file api/batch-request.ts
 * @description 批量请求合并工具
 */

interface BatchRequestOptions<T, R> {
  batchFn: (items: T[]) => Promise<R[]>;
  maxBatchSize?: number;
  maxWaitTime?: number;
}

/**
 * 创建批量请求处理器
 */
export function createBatchRequest<T, R>(
  options: BatchRequestOptions<T, R>
): (item: T) => Promise<R> {
  const {
    batchFn,
    maxBatchSize = 10,
    maxWaitTime = 50,
  } = options;

  let batch: T[] = [];
  let resolvers: Array<(result: R) => void> = [];
  let timer: number | null = null;

  async function executeBatch(): Promise<void> {
    const currentBatch = batch;
    const currentResolvers = resolvers;

    batch = [];
    resolvers = [];

    if (timer) {
      clearTimeout(timer);
      timer = null;
    }

    try {
      const results = await batchFn(currentBatch);
      results.forEach((result, index) => {
        currentResolvers[index](result);
      });
    } catch (error) {
      currentResolvers.forEach((resolve) => {
        // 返回默认值或抛出错误
        resolve(null as R);
      });
    }
  }

  return function (item: T): Promise<R> {
    return new Promise((resolve) => {
      batch.push(item);
      resolvers.push(resolve);

      // 达到最大批次大小，立即执行
      if (batch.length >= maxBatchSize) {
        executeBatch();
        return;
      }

      // 设置定时器
      if (!timer) {
        timer = window.setTimeout(executeBatch, maxWaitTime);
      }
    });
  };
}
```

### 请求缓存

```typescript
/**
 * @file utils/request-cache.ts
 * @description 请求缓存工具
 */

interface CacheEntry<T> {
  data: T;
  timestamp: number;
  ttl: number;
}

class RequestCache {
  private cache = new Map<string, CacheEntry<any>>();

  /**
   * 获取缓存
   */
  get<T>(key: string): T | null {
    const entry = this.cache.get(key);

    if (!entry) {
      return null;
    }

    // 检查是否过期
    if (Date.now() - entry.timestamp > entry.ttl) {
      this.cache.delete(key);
      return null;
    }

    return entry.data as T;
  }

  /**
   * 设置缓存
   */
  set<T>(key: string, data: T, ttl: number): void {
    this.cache.set(key, {
      data,
      timestamp: Date.now(),
      ttl,
    });
  }

  /**
   * 清除缓存
   */
  clear(pattern?: string): void {
    if (!pattern) {
      this.cache.clear();
      return;
    }

    for (const key of this.cache.keys()) {
      if (key.startsWith(pattern)) {
        this.cache.delete(key);
      }
    }
  }
}

export const requestCache = new RequestCache();
```

---

## 相关文档

- [返回性能优化指南](./README.md)
- [后端优化指南](./backend-optimization.md)
- [模块开发指南](../module-development.md)
- [API扩展指南](../api-extension.md)

---

**文档修订历史**

| 版本 | 日期 | 修订内容 | 作者 |
|------|------|----------|------|
| v1.0.0 | 2026-03-28 | 初始版本，从原大文件拆分创建 | Agent |

---

## 关联上下文
→ 关联：[性能优化指南-性能指标](./README.md#性能指标)
→ 关联：[后端优化指南-缓存策略](./backend-optimization.md#缓存策略)
→ 关联：[模块开发指南-前端模块开发](../module-development.md#前端模块开发)

---

*CAUC-SEP 自旋电子器件实验平台 | 开发者指南*
*版本 0.3.0 | (c) 2025-2026 版权所有*
