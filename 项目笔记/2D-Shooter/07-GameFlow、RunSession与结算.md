---
project: Neon Last Stand
type: project-module
module: gameflow-session-result
source_checked: 2026-07-29
tags:
  - Unity
  - project/NeonLastStand
  - game-flow
---
# GameFlow、RunSession 与结算

> 状态：**[当前已接入]** 局内状态、统计快照、胜负结算与结局回放；**[本轮阻断]** 波末强化筛选异常，完整局未通过。返回 [[NeonLastStand架构]]。

## ArenaRunController 的职责

它是单局编排器，不负责投射物碰撞或 UI 排版。它连接波次配置、玩家、输入、对象池、敌人/Boss、HUD、尾声和存档，并保证一次运行只结束一次。

~~~mermaid
stateDiagram-v2
  [*] --> Preparing
  Preparing --> WaveActive
  WaveActive --> UpgradeSelecting: 普通波清空
  UpgradeSelecting --> WaveActive: 选择强化
  WaveActive --> BossIntro: 第五波
  BossIntro --> BossFight
  BossFight --> VictorySequence: AEGIS 死亡
  VictorySequence --> Result
  WaveActive --> Defeat: 玩家死亡
  BossFight --> Defeat: 玩家死亡
  WaveActive --> Paused
  BossFight --> Paused
  Paused --> WaveActive
  Paused --> BossFight
~~~

CurrentState 变化通过 StateChanged 发布。runEnded 防止同帧重复结算；OnPlayerDied 会停止生成协程再 FinishRun(false)。胜利先停止玩家战斗、清事件、ReturnAll，播放 EndingSequence，回调后 FinishRun(true)。

为避免 Unity 生命周期函数顺序导致 HUD 拿到空生命引用，当前版本在 Awake 读取玩家的惰性 `Health` 属性，并在 `ResetForRun()` 后再次绑定。音频状态点也由 GameFlow 统一编排：进入战斗、Boss、强化/暂停确认、胜利和失败分别调用 AudioService，而不是散落在 UI 文本更新里。

## RunSession：可变的单局模型

RunSession 是普通 C# 类，没有场景引用。它记录 Score、Kills、CurrentCombo、MaxCombo、ElapsedSeconds、BossKillTimeSeconds、已选 UpgradeId 和六类倍率。

- Tick 只接受有限且非负时间；
- RegisterKill 同时加分、击杀和连击；
- BreakCombo 清当前连击但保留最高连击；
- MarkBossKilled 只记录第一次；
- SelectUpgrade 拒绝重复 ID，并使用乘法叠加倍率。

使用乘法能自然组合百分比强化，但需要明确显示“连续乘算”而不是简单相加。

## RunResult：不可变结算快照

CreateResult 把当前值复制到 RunResult，并把 UpgradeId 列表复制成 ReadOnlyCollection。这样 UI、跨帧协程或存档拿到的是结束瞬间的快照，之后即使 Session 继续变化也不会污染结果。

这是“运行时可变模型”和“边界处不可变 DTO”的典型分工：前者便于累积，后者适合跨系统传递。

## 暂停与输入

暂停时 timeScale=0、HUD 显示 Pause、Gameplay 关闭、UI 开启。恢复后根据当前是否为最终波返回 WaveActive 或 BossFight。UpgradeSelecting 和 VictorySequence 禁止普通暂停，避免两个模态状态重叠。

## 结算与持久化

FinishRun：

1. 统一恢复 timeScale；
2. 关闭 Gameplay/Cinematic，开启 UI；
3. 创建 RunResult；
4. 更新最高分、累计击杀、Boss 次数、最佳时间、结局解锁和最近结果；
5. NeonSaveService.Save；
6. ArenaHudPresenter 显示统计与新纪录。

ReplayEnding 使用 PortfolioLaunchContext.ReplayEnding 作为一次性跨场景意图。Arena 启动时消费并立即清零，生成 Boss 视觉后只播放尾声，完成后返回菜单。

## 常见错误

- 胜利和玩家死亡在同一帧都触发结算；runEnded 必须是统一门闩。
- 结果 UI 直接引用 RunSession，异步动画期间数字继续变化。
- 暂停只设置 timeScale，不切输入，玩家仍能触发动作。
- 重开前未恢复 timeScale=1，目标场景永久暂停。
- 结局回放标志不消费，之后每次进 Arena 都播放结局。

## 验证与边界

2026-07-29 本轮 EditMode 17/17、PlayMode 3/3，RunSession/RunResult 规则仍通过；但真实菜单入口在第一波结束进入 `CompleteRegularWave()` 时出现空引用，因此没有重新到达 Result。2026-07-22 的完整胜利链、MainMenu 与 Ending Replay 只能保留为历史证据。修复后需重跑编辑器闭环，再补独立 EXE 的胜利、失败、重开、五次场景往返和 10 分钟稳定性。

参见 [[10-存档、音频与跨场景服务]]、[[13-测试、构建、Profiler与证据边界]]。
