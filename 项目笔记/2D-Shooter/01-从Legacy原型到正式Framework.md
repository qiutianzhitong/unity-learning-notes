---
project: Neon Last Stand
type: project-module
module: architecture-evolution
source_checked: 2026-07-29
tags:
  - Unity
  - project/NeonLastStand
  - architecture
---
# 从 Legacy 原型到正式 Framework

> 状态：**[当前已接入]** 正式四场景与 Portfolio 运行链路；**[Legacy]** 单脚本灰盒保留作回归参照。返回 [[NeonLastStand架构]]。

## 解决什么问题

早期的 **NeonLastStandVerticalSlice** 用一个 MonoBehaviour 在运行时创建玩家、敌人、UI、波次和结算。它适合快速证明玩法，但输入、战斗、存档和表现互相知道太多，任何改动都可能影响整局。正式版本的目标不是“文件变多”，而是让变化被限制在一个职责内，并且能单独测试。

## 两条代码路径

| 路径 | 主要入口 | 定位 |
|---|---|---|
| Legacy | NeonLastStandVerticalSlice、旧 Core/UI 类 | 灰盒原型、历史对照；由 NEON_LEGACY_PROTOTYPE 条件隔离 |
| 正式 Portfolio | Bootstrap、MainMenu、Loading、Arena01；ArenaRunController | 当前作品集运行主线 |
| 通用脚手架 | PlayerMotor、WeaponController、EnemyBrain、WaveController、EnemyPoolSpawner | 可复用框架实验；并非每个类都由正式 Arena 使用 |

正式 Arena 实际使用 **PortfolioPlayerController、PortfolioEnemyActor、AegisBossController、PortfolioWaveSequence、PoolService、ArenaHudPresenter**。理解代码时应从场景序列化引用和 ArenaRunController 出发，不能只看类名推断接线状态。

## 职责迁移

| 原型中的职责 | 正式归属 |
|---|---|
| 键鼠读取 | PlayerInputReader |
| 玩家移动、瞄准、开火 | PortfolioPlayerController + WeaponRuntime |
| 生命与伤害 | HealthComponent + DamageInfo + IDamageable |
| 敌人行为 | PortfolioEnemyActor / AegisBossController |
| 波次、暂停、强化、胜负 | ArenaRunController + PortfolioWaveSequence |
| 局内统计 | RunSession，结束时生成 RunResult |
| 高频对象创建 | PoolService + IPoolable |
| HUD 和模态页 | ArenaHudPresenter / UiPageStack |
| 场景切换 | SceneLoadingService |
| 持久化 | NeonSaveService V2 |

~~~mermaid
flowchart LR
  Legacy["Legacy 单脚本原型"] -->|验证玩法| Baseline["可玩回归基线"]
  Baseline --> Framework["职责拆分与数据驱动"]
  Framework --> Portfolio["正式 Portfolio 场景链路"]
  Portfolio --> Evidence["测试、构建、内容校验"]
~~~

## 为什么保留 Legacy

- 新链路未完成前可对照操作、节奏和视觉反馈。
- 出现回归时能区分“玩法原本就如此”还是重构引入。
- 展示从快速原型到工程化的取舍，而不是假装项目从一开始就完美分层。

保留不等于继续维护两套功能。正式功能只进入 Framework/Portfolio，Legacy 不再扩展；否则修复要做两遍，状态会再次分叉。

## 当前事实与文档时间差

- 2026-07-20 的 FINAL_AUDIT 正确描述了当时的“灰盒 + 未接线脚手架”。
- 2026-07-22 的提交 `152a8f6` 与 PORTFOLIO_IMPLEMENTATION_REPORT 记录正式场景、配置资产、Boss、测试和 Windows 构建落地。
- 2026-07-29 的 `ad1a569` 修正玩家配置引用、字体/场景与结局 Overlay；`e391190` 把只读血条、AimPivot、近战范围和程序化音频接到当前主线。
- 2026-07-29 本轮 MCP 已重新确认四场景 Build Settings、菜单到 Arena 的真实入口以及 17/17 EditMode、3/3 PlayMode；同次 Arena 运行仍出现缺失脚本信息与 `CompleteRegularWave` 空引用，说明“正式链路已接入”仍不等于“完整闭环无阻断”。
- 根 README 仍保留旧口径，因此只能作为历史运行说明，不能覆盖当前源码、Build Settings 和 Portfolio 报告。

## 常见误区与验证方式

- **误区：有 FSM 类就表示敌人用了该 FSM。** 应检查场景实际挂载的是 EnemyBrain 还是 PortfolioEnemyActor。
- **误区：编译通过就表示接线完成。** 还要检查 Prefab、SO 资产、Inspector 引用和 Play Mode 路径。
- **误区：旧审计永远代表现状。** 使用日期和 Git 状态判断证据有效期。
- 验证时从 Build Settings、场景引用、运行层级、Console、测试执行数四层交叉确认。

## 可扩展方向

未来若统一脚手架与 Portfolio，可逐个替换而不是大爆炸重写：先固定接口和回归测试，再迁移玩家、敌人、波次。每次迁移都必须证明行为等价并更新 [[13-测试、构建、Profiler与证据边界]]。
