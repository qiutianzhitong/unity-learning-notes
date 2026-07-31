---
tags:
  - Unity
  - performance
  - profiling
---

# Unity Profiler 性能分析

> **一句话**：Profiler 是"先看数据，再改代码"的入口——找瓶颈必须用数据说话，而不是猜。

## Profiler 窗口结构

`Window → Analysis → Profiler`（2022.3 起也可以 `Window → Performance → Profiler`）。

| 区域 | 用途 |
|------|------|
| **CPU Usage** | 各线程耗时（Main、Render、Physics、Job 等），按 PlayerLoop 分组 |
| **GPU Usage** | GPU 时间，需要 Graphics Jobs / 特定平台支持 |
| **Rendering** | Draw Call、三角形、SetPass 数、批次数（Batch） |
| **Memory** | 总内存、各资产占用、GC 分配 |
| **Audio / Video / Physics** | 各系统耗时与状态 |

### 三种视图

| 视图 | 看什么 |
|------|--------|
| **Timeline** | 一帧内各模块的时间条，适合看卡顿发生在哪一段（脚本/物理/渲染） |
| **Hierarchy** | 按方法调用栈列表，**每行有 GC Alloc 列**——找"每帧都在分配内存"的热路径 |
| **Raw** | 所有事件的原始列表，最深最慢，一般排查到函数级时用 |

## 标准排查流程

1. **复现**：固定场景、固定分辨率、真实操作路径（不是编辑器空场景）。
2. **看 Timeline**：先确定卡顿属于 Scripts / Physics / Rendering 哪一段。
3. **切 Hierarchy**：在 Scripts 里按 **GC Alloc** 排序，找出每帧都在分配内存的调用。
4. **双击定位到行**：跳到具体方法，检查是否在 Update / 高频路径里 new 了东西。
5. **改代码 → 重测同一路径**：记录前后帧时间与 GC 数字，做对比证据。

> 卡顿分两类：**单帧峰值**（某帧突然变慢，常见于 Instantiate、场景加载、资源同步加载）和**稳态开销**（每帧都慢，常见于 Update 里的轮询/分配）。先分辨是哪一类再动手。

## GC Alloc：最常查的列

Hierarchy 视图的 GC Alloc 列表示**这一帧这个方法分配了多少字节**。常见来源：

| 写法 | 问题 |
|------|------|
| `string + string` 拼接 | 每次 new 一个 string |
| `GetComponent<T>()` 每帧调用 | 每帧一次查找（建议 Awake 缓存） |
| `new WaitForSeconds(x)` 每帧 | 缓存实例或改用自定义计时 |
| LINQ（Where/OrderBy/ToList） | 产生迭代器与临时对象 |
| `foreach` 旧版集合 | 装箱迭代器（数组 foreach 安全） |
| 值类型装箱：`int` → `object` | 参数是 object 的 API（如 Debug.Log 拼接） |

改法不是"Update 里禁止 new"，而是**先拿数据确认热点在哪，再针对持续分配做缓存/复用/对象池**。

## Deep Profile 与 Marker

- **Deep Profile**：展开全部函数调用，定位到具体代码行，但运行速度慢 10 倍以上，只在定位时用。
- **自定义 Marker**：用 Profiler 包在代码里打标记，让关键路径在 Timeline 里可见：

```csharp
using Unity.Profiling;

static readonly ProfilerMarker s_RentMarker = new ProfilerMarker("Neon.Pool.Rent");

void Rent()
{
    s_RentMarker.Begin();
    // ...
    s_RentMarker.End();
}
```

[[项目笔记/2D-Shooter/13-测试、构建、Profiler与证据边界|Neon Last Stand]] 已用 `Neon.Pool.Rent / Return`、`Neon.Gameplay.SpawnEnemy`、`Neon.GameFlow.FinishRun` 等 Marker 标记了关键路径——但"有 Marker"不等于"性能已达标"，还需要记录 FPS 与各项时间数据。

## Profiler 数据怎么成为简历证据

- 同一硬件、同一分辨率、同一构建版本下记录；
- 明确写出测试环境（Unity 版本、质量设置、系统）；
- 对比要有**同一场景相同对象数量**的池化前后数据；
- "对象池提升了 80%"这种没有对照条件的数字不要写。

## 面试速查

| 问题 | 答案要点 |
|------|----------|
| 怎么定位卡顿 | Timeline 看段（脚本/物理/渲染）→ Hierarchy 按 GC Alloc 排序 → 定位到行 |
| GC 怎么查 | Hierarchy 视图 GC Alloc 列 + Memory 模块看堆增长 |
| Profiler 会拖慢游戏吗 | 会，尤其 Deep Profile；线上数据可用 Profile Player + 打点上报 |
| 有 Marker 算性能达标吗 | 不算，Marker 只是定位工具，达标要 FPS/帧时间/GC 数字 |

## 相关笔记

- [[GC机制与性能]] — GC 触发时机与 5 条 Update 铁律
- [[合批与DrawCall]] — Rendering 模块里 Draw Call / Batch 的含义
- [[对象池]] — 消除高频 new 的标准手段
- [[项目笔记/2D-Shooter/13-测试、构建、Profiler与证据边界|Neon Last Stand：测试与 Profiler 证据]]
