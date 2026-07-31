---
tags:
  - Unity
  - performance
  - rendering
---

# 合批与 Draw Call

> **一句话**：Draw Call 是 CPU 向 GPU 提交的一次渲染指令，数量越多 CPU 越累；合批就是把多条指令合并成一条，让同材质/同网格的物体一起画。

## Draw Call 为什么贵

每次 Draw Call 都要 CPU 设置渲染状态（材质、贴图、Shader 参数、变换）再提交给 GPU。对象越多、材质切换越频繁，CPU 的提交开销越大。**GPU 干得快，CPU 喂不饱**是移动端最常见的瓶颈之一。

判断工具：`Window → Analysis → Frame Debugger` 能逐条看到当前帧的绘制调用和合批情况；Profiler 的 Rendering 模块直接给出 Draw Call / Batch / SetPass 数量。

## 五种合批手段

| 方式 | 原理 | 适用 | 限制 |
|------|------|------|------|
| **静态合批** | 标记 Static 的静态物体，Build 时合并网格 | 不会移动的地形、建筑 | 每批顶点上限 65535；占用更多内存 |
| **动态合批** | 运行时把满足条件的动态物体合成一次调用 | 小物件、粒子外的小网格 | 顶点数上限约 900（Built-in）；SkinMesh、粒子不参与 |
| **SRP Batcher** | URP/HDRP 把同 Shader 的物体批量提交，材质属性变化不再打断 | URP/HDRP 项目首选 | Shader 必须兼容 SRP Batcher |
| **GPU Instancing** | 一次提交绘制大量同网格同材质物体，变换数据打包上传 | 大量同种物体：草丛、子弹、敌人 | 每个实例只能靠材质属性/变换区分 |
| **图集（Sprite Atlas / Texture Atlas）** | 多张小图合并一张大图，减少贴图切换 | 2D Sprite、UI 图标 | 图集有尺寸上限，超了要分多张 |

> Built-in 下 3D 网格的合批由"静态/动态合批"完成；2D Sprite 合批靠 **Sprite Atlas**。URP/HDRP 中 SRP Batcher 是主力，动态合批在 URP 移动平台默认关闭，优先保证 SRP Batcher 兼容。

## 合批为什么会失败（中断因素）

| 中断原因 | 说明 |
|----------|------|
| 材质不同 | 每个材质切换都是一次状态切换，最根本的中断 |
| 贴图不同 | 即使材质相同，贴图绑定切换也打断（图集解决） |
| 阴影/光照变化 | 阴影接收状态不同会拆批 |
| Render Queue 不同 | 混合模式、透明排序导致绘制顺序变化 |
| UI：Mask / 不同图集 / 修改透明度顺序 | Canvas 合批规则严格按层级相邻 + 材质相同 |
| 动态合批超顶点上限 | 超出上限的网格直接放弃合批 |

## Canvas（UGUI）合批

UI 的合批逻辑独立于 3D 合批，按 **Canvas 内的层级顺序 + 材质相同** 决定能否合批：

- 相邻节点使用同图集/同材质 → 合并；中间隔了一个不同材质的元素 → 拆成两段；
- `Mask` 会创建独立的裁剪区域，破坏合批；
- 运行时动态改 `alpha`/`color` 只要不换材质通常仍可合批，但改 `material` 或 Sprite 会打断。

验证：Frame Debugger 看 UI 的 Batch 数；优化方向是保证图集合理、层级按材质聚集、少用 Mask。

## 实战建议

1. 先开 Frame Debugger / Profiler 看现状：**没有数据就不优化**；
2. 3D 项目：静态物体勾 Static → 用 SRP Batcher（URP）→ 大规模同类物体上 Instancing；
3. 2D 项目：所有美术进 Sprite Atlas，粒子/特效注意图集与材质统一；
4. UI：按材质归拢层级、少用 Mask、图集内布局合理；
5. 合批优化换取的是内存/包体（图集、静态合批都会增内存），要对照记录。

## 面试速查

| 问题 | 答案要点 |
|------|----------|
| Draw Call 是什么 | CPU 向 GPU 提交的一次绘制命令，越多 CPU 开销越大 |
| 合批方式有哪些 | 静态合批 / 动态合批 / SRP Batcher / GPU Instancing / 图集 |
| UGUI 怎么减 Draw Call | 图集化、层级按材质聚集、少用 Mask、避免运行时换材质 |
| 怎么确认合批效果 | Frame Debugger 和 Profiler Rendering 模块看 Batch 数 |

## 相关笔记

- [[Profiler性能分析]] — Rendering 模块与 Frame Debugger 的数据入口
- [[UGUI进阶技巧]] — Mask / Sprite Atlas 对 UI 合批的影响
- [[Tilemap瓦片地图]] — TilemapRenderer 的合批特性
- [[Shader与URP基础]] — SRP Batcher 与 URP 渲染链
