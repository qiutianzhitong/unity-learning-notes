---
project: Neon Last Stand
type: project-module
module: rendering-camera-timeline
source_checked: 2026-07-29
tags:
  - Unity
  - project/NeonLastStand
  - urp
  - tilemap
---
# 渲染、Tilemap、Cinemachine 与 Timeline

> 状态：**[当前已接入]** URP 2D 资产、地图碰撞、镜头和结局演出；**[本轮 MCP 证据]** 已截图菜单与 Arena，完整尾声仍待复测。返回 [[NeonLastStand架构]]。

## URP 2D 渲染链

项目使用 Universal Render Pipeline 14.0.12 和 2D Renderer。Assets/NeonPortfolio/Rendering 包含 NeonURP、NeonRenderer2D、NeonPostProcess、NeonSpriteLit、AegisDissolve 和 NeonAudioMixer。

- Global Light 提供整体可见度；Arena 的 Point Light 强化局部霓虹层次。
- Sprite-Lit 材质让 2D Sprite 响应 2D Light。
- Bloom 在 Volume Profile 中放大发光材质的高亮，形成霓虹外溢。
- 颜色、光强和 Bloom 应共同调节；Bloom 过高会让敌人轮廓和 HUD 信息糊成一片。

## Tilemap 与碰撞

编辑器生成器创建 Ground 和 Walls Tilemap：地面铺满 -16..16 × -9..9，墙体包围更外一圈。墙体配 TilemapCollider2D，并通过 CompositeCollider2D/边界 Collider 合并形状，减少大量独立 Collider 的接触成本。

地图技术点不仅是“画格子”：

- Tile 资产控制 Sprite、碰撞类型和复用；
- TilemapRenderer 控制排序；
- Rigidbody2D Static + CompositeCollider2D 形成稳定场地边界；
- 出生点应位于可玩区边缘但不能生成到墙内；
- 摄像机 Confiner 的边界应与碰撞范围协调，而非盲目复用同一尺寸。

## Cinemachine

正式 Arena 使用 Cinemachine Brain、跟随相机、Confiner2D 和 Impulse：

- Brain 在主 Camera 上混合虚拟相机输出；
- 跟随相机追踪玩家并可设置阻尼；
- Confiner2D 把视野限制在竞技场边界；
- Impulse 用于受击/爆炸震动，表现与玩法解耦。

镜头震动应限制幅度和频率，避免持续噪声影响瞄准。不同宽高比会改变可视范围，必须与 UI 适配一起测试。

## AEGIS 溶解 Shader 与 MaterialPropertyBlock

EndingSequenceController 不直接修改共享材质资产，而是用 MaterialPropertyBlock 为 Boss Renderer 设置 _Dissolve/_DissolveAmount，并同步降低 alpha。这样只影响当前 Renderer，不会让其他使用同材质的实例一起溶解，也避免实例化材质产生额外内存。

## Timeline 与不受暂停影响的演出

DawnProtocol.playable 由 PlayableDirector 播放。尾声协程用 Time.unscaledDeltaTime 推进覆盖层、警报灯恢复和溶解，因此即使此前曾暂停也不会卡住。Cinematic Action Map 只保留 Skip；Skip 会停止协程、把 Director 时间推到结尾、应用最终溶解并统一 Finish。EndingOverlay 默认隐藏，播放时显式启用，完成、Skip 或 OnDisable 时停止协程并再次隐藏，避免场景重进后残留。

~~~mermaid
sequenceDiagram
  participant Flow as ArenaRunController
  participant End as EndingSequenceController
  participant Dir as PlayableDirector
  participant Input as Cinematic Map
  Flow->>End: Play(bossVisual, callback)
  End->>Input: 只启用 Skip
  End->>Dir: Play DawnProtocol
  End->>End: unscaledDeltaTime 更新溶解/灯光/Overlay
  Input-->>End: 可选 SkipPressed
  End-->>Flow: 完成回调 -> FinishRun(true)
~~~

## 常见错误与验证

- 修改 renderer.material 导致隐式材质实例，长期产生内存。
- 使用 Time.deltaTime 播放暂停态 UI/尾声，timeScale=0 时永不完成。
- Camera Confiner 未烘焙或边界错误，画面露出地图外。
- CompositeCollider2D 配置不完整，TilemapCollider 仍产生大量碎片。
- Bloom 掩盖敌我颜色和预警白闪。

**[本轮视觉证据]** 2026-07-29 MCP 截图确认当前 MainMenu 与 Arena 的 URP 2D 运行画面；Arena 图偏暗且带开发工具，只适合作为验证图。**[历史证据]** 2026-07-22 报告记录 AEGIS 尾声/跳过和结局回放完成。本轮因波末异常未到达尾声，发布前仍需新 Boss/Timeline 截图、三种比例和独立 EXE 演出复核。
