---
project: Neon Last Stand
type: project-index
module: overview
source_checked: 2026-07-29
tags:
  - Unity
  - project/NeonLastStand
  - 2D-Shooter
---
# Neon Last Stand — 架构总览与阅读路径

> 一款 Unity 2022.3.62f3c1 制作的 2D 俯视角波次射击作品集项目。本文是模块化笔记入口；项目源码位于 D:\unity-ai-career\week3-2d-shooter。

## 先看结论

- **[当前已接入]** 正式运行主线为 Bootstrap → MainMenu → Loading → Arena01，不再以单脚本灰盒作为作品集入口。
- **[当前已接入]** 新 Input System、双武器、四类普通敌人、五波、AEGIS 多阶段 Boss、三选一强化、UGUI/TMP、本地化、对象池、V2 存档、AudioMixer、URP 2D、Cinemachine、Timeline 和编辑器工具均存在实际资产与接线。
- **[本轮 MCP 证据]** 2026-07-29 使用 Unity 2022.3.62f3c1 从 `MainMenu` 的“开始任务”按钮进入 `Loading → Arena01`；Build Settings 中四个正式场景均启用，EditMode 为 **17 total / 17 passed / 0 failed / 0 skipped**，PlayMode 为 **3 / 3 / 0 / 0**。
- **[本轮阻断]** 同一次真实入口运行在 Arena 中出现多条 `The referenced script (Unknown) ... is missing`，并在 `ArenaRunController.CompleteRegularWave()`（第 261 行）出现 `NullReferenceException`。静态 Scene Validate 同时报告 Arena01 为 0 missing scripts / 0 broken prefabs，因此还需要继续定位运行时实例、池化 Prefab 或数据引用，不能把测试全绿等同于完整单局通过。
- **[有日期的历史证据]** 2026-07-22 报告记录过编辑器完整胜利链、内容校验 17 项 0 errors/0 warnings，以及 Windows x64 构建与启动冒烟；这些仍是历史证据，不覆盖 2026-07-29 的新运行异常。
- **[待验证]** 独立 EXE 的完整胜利/失败、三种分辨率、键鼠/手柄、音频听感和 10 分钟压力仍未形成最终证据。
- **[Legacy]** NeonLastStandVerticalSlice 及旧 Core/UI 仍保留作历史基线，由 NEON_LEGACY_PROTOTYPE 隔离，不是当前主线。

## 2026-07-29 实机画面

![[assets/neon-main-menu-2026-07-29.png]]

> 主菜单。2026-07-29，Unity 2022.3.62f3c1，Editor Play Mode，973 × 545。证明当前中文本地化、主菜单页面和正式美术背景已进入运行态。

![[assets/neon-arena-runtime-2026-07-29.png]]

> Arena01 开发验证画面。2026-07-29，Unity 2022.3.62f3c1，Editor Play Mode，973 × 545。画面可见五波 HUD、红色玩家血条、弹药、敌人与开发工具；`DEV TOOLS` 仅用于验收，这张图不是发布版作品集主视觉。截图对应的同次运行存在上述 Console 阻断。

## 项目玩法闭环

玩家在封闭霓虹竞技场中移动、瞄准、射击与换弹，清空每波敌人后从三项强化中选择一项。前四波组合 Chaser、Ranged、Charger、Elite，第五波对战 AEGIS；胜利播放“黎明协议”尾声并解锁回放，失败或胜利都进入统一结算。

操作意图：WASD/左摇杆移动，鼠标/右摇杆瞄准，左键/手柄开火，R 换弹，1/2 切枪，Esc 暂停，演出中使用 Skip。

~~~mermaid
flowchart TD
  Boot["Bootstrap\n常驻服务"] --> Menu["MainMenu\n开始/教程/设置/回放"]
  Menu --> Loading["Loading\n真实异步进度"]
  Loading --> Arena["Arena01"]
  Arena --> Wave["普通波战斗"]
  Wave --> Upgrade["三选一强化"]
  Upgrade --> Wave
  Wave --> Boss["AEGIS Boss"]
  Boss --> Ending["Timeline 尾声"]
  Ending --> Result["RunResult / 存档 / 结算"]
  Result --> Loading
  Arena --> Defeat["Defeat / 结算"]
~~~

## 推荐阅读路径

### 第一次理解项目

1. [[01-从Legacy原型到正式Framework]]：先分清历史原型、通用脚手架和正式 Portfolio 主线。
2. [[02-Bootstrap与场景加载]]：理解程序如何启动并进入 Arena。
3. [[07-GameFlow、RunSession与结算]]：看完整一局如何被编排。
4. [[13-测试、构建、Profiler与证据边界]]：知道哪些结论有证据、哪些仍待验证。
5. [[14-闭卷答辩题20道]]：合上电脑口述自测（含参考答案）。

### 学习核心玩法

- [[03-InputSystem与玩家控制]]
- [[04-战斗、武器与伤害链路]]
- [[05-敌人AI、FSM与AEGIS Boss]]
- [[06-波次、对象池与强化系统]]
- [[08-ScriptableObject数据驱动]]

### 学习表现与工程化

- [[09-UGUI、TMP、本地化与DOTween]]
- [[10-存档、音频与跨场景服务]]
- [[11-渲染、Tilemap、Cinemachine与Timeline]]
- [[12-编辑器工具与程序集边界]]

## 架构分层

~~~mermaid
flowchart TB
  P["Presentation\nUGUI/TMP、Localization、DOTween、Cinemachine、Timeline"]
  G["Gameplay\nPlayer、Combat、Enemy/Boss、Wave、Upgrade、GameFlow"]
  C["Core / Runtime Rules\nWeaponRuntime、RunSession、StateMachine、Pool lifecycle"]
  I["Infrastructure\nSceneLoading、Save、Audio、Editor Tools"]
  D["Data\nScriptableObject + JSON Save"]
  P -->|用户意图/Presenter| G
  G --> C
  G --> I
  D --> G
  I --> D
~~~

核心依赖原则：表现观察玩法；玩法使用运行时规则和服务；SO 提供静态配置，JSON 保存玩家数据；Core 不应反向依赖具体 UI。MonoBehaviour 负责 Unity 生命周期与场景引用，纯规则尽量放普通 C# 类。

## 技术栈状态矩阵

| 技术点 | 当前状态 | 主入口 |
|---|---|---|
| 四场景与异步加载 | [当前已接入] | ProjectBootstrapper、SceneLoadingService |
| Input System 三类 Map | [当前已接入] | PlayerInputReader |
| Rigidbody2D 玩家与双武器 | [当前已接入] | PortfolioPlayerController、WeaponRuntime |
| 伤害/阵营/投射物 | [当前已接入] | HealthComponent、DamageInfo、PortfolioProjectile |
| 普通敌人与 Boss 状态 | [当前已接入] | PortfolioEnemyActor、AegisBossController |
| 五波与强化 | [当前已接入；本轮波末异常] | PortfolioWaveSequence、WeightedUpgradeSelector |
| 对象池 | [当前已接入] | PoolService、IPoolable |
| 单局状态与结算 | [当前已接入；完整闭环待修复复测] | ArenaRunController、RunSession、RunResult |
| UGUI/TMP/Localization | [当前已接入] | ArenaHudPresenter、MainMenuController、LocalizedTmpText |
| DOTween | [当前已接入] | NeonTweenFeedback |
| V2 JSON 存档 | [当前已接入] | NeonSaveService |
| AudioMixer、音源池与程序化占位音 | [当前已接入，需人工听感验收] | AudioService |
| URP 2D/Tilemap/Cinemachine/Timeline | [本轮已截图；完整演出仍待复测] | Arena01、EndingSequenceController |
| EditMode/PlayMode | [本轮 MCP 证据] | 17/17、3/3（2026-07-29，均 0 failed / 0 skipped） |
| Windows Player | [有启动冒烟证据] | Build/Windows（2026-07-22/23） |
| 10 分钟压力与最终 Profiler | [待验证] | 尚无最终数据 |

## 类型与资产覆盖矩阵

| 范围 | 主讲笔记 |
|---|---|
| Legacy、Framework、Portfolio 的关系 | [[01-从Legacy原型到正式Framework]] |
| ProjectBootstrapper、SceneLoadingService、LoadingScreenPresenter | [[02-Bootstrap与场景加载]] |
| PlayerInputReader、PlayerMotor、PortfolioPlayerController | [[03-InputSystem与玩家控制]] |
| WeaponRuntime、WeaponController、HealthComponent、Projectile | [[04-战斗、武器与伤害链路]] |
| RuntimeStateMachine、PortfolioEnemyActor、AEGIS | [[05-敌人AI、FSM与AEGIS Boss]] |
| PortfolioWaveSequence、WaveController、PoolService、Upgrade | [[06-波次、对象池与强化系统]] |
| ArenaRunController、RunSession、RunResult | [[07-GameFlow、RunSession与结算]] |
| Player/Weapon/Projectile/Enemy/Boss/Wave/Upgrade/Audio 定义 | [[08-ScriptableObject数据驱动]] |
| HUD、页面栈、TMP、String Table、Tween | [[09-UGUI、TMP、本地化与DOTween]] |
| NeonSaveService、AudioService、常驻服务 | [[10-存档、音频与跨场景服务]] |
| URP、光照、Bloom、Tilemap、镜头、Timeline、Shader | [[11-渲染、Tilemap、Cinemachine与Timeline]] |
| Builder、Validator、Gizmo、asmdef | [[12-编辑器工具与程序集边界]] |
| Tests、Build、Profiler、发布边界 | [[13-测试、构建、Profiler与证据边界]] |
| 闭卷答辩 20 题（含答案） | [[14-闭卷答辩题20道]] |

## 状态标签怎么读

- **[当前已接入]**：当前源码、场景或配置资产显示正式链路正在引用；它不自动代表完整运行验收通过。
- **[本轮 MCP 证据]**：2026-07-29 由当前 Unity 实例重新执行并记录的场景、Console、截图或 Test Runner 结果。
- **[有日期的历史证据]**：有报告、测试或运行记录，但本轮没有重新实时复核。
- **[Legacy]**：旧原型或兼容路径，保留作历史对照，不代表正式主线。
- **[待验证]**：代码/资产可能存在，但缺本轮或发布级运行证据。

“类存在”“编译通过”“旧截图”都不能单独证明当前视觉和交互已经验收。

## 事实来源与时间线

1. 2026-07-29 Unity MCP：项目/Editor 状态、Build Settings、真实菜单入口、Arena 层级与截图、Console、Scene Validate、EditMode/PlayMode Test Runner。
2. Git 提交 `152a8f6`：2026-07-22 正式 Framework、四场景、SO/Prefab、本地化、对象池、测试与编辑器工具的大规模接入。
3. Git 提交 `ad1a569`、`e391190`：2026-07-29 的场景/字体/结局补充，以及血条、瞄准朝向、程序化音频和相关测试修复。
4. PORTFOLIO_IMPLEMENTATION_REPORT：2026-07-22 正式链路、内容校验和 Windows 构建证据。
5. PROJECT_BLUEPRINT / IMPLEMENTATION_PLAN_V2：目标、设计理由和验收门槛。
6. FINAL_AUDIT / FRAMEWORK_HANDOFF / FRAMEWORK_VALIDATION：2026-07-20 的阶段事实与迁移过程。

2026-07-29 核对结束后，shooter 的已跟踪工作树保持干净；仅有用户自己的 `.claude/` 未跟踪配置。本轮截图先临时写入 shooter，再复制到笔记仓并清理，没有把截图留进游戏提交。

## 与系统性知识笔记互链

- [[系统性笔记/Unity/核心系统/输入系统|输入系统基础]]
- [[系统性笔记/Unity/核心系统/对象池|对象池基础]]
- [[系统性笔记/Unity/核心系统/场景切换|场景切换基础]]
- [[系统性笔记/Unity/数据与资源/ScriptableObject基础|ScriptableObject 基础]]
- [[系统性笔记/Unity/UI系统/UGUI基础|UGUI 基础]]
- [[系统性笔记/Unity/物理系统/刚体与碰撞体|Rigidbody2D 与 Collider 基础]]

本项目笔记不重复百科式 API 罗列，而是解释这些技术如何在同一条游戏链路中组合、在哪里容易出错、怎样证明它真的工作。
