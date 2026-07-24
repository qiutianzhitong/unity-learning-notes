# Neon Last Stand — 2D Shooter 项目笔记

## 项目概述

**Neon Last Stand** 是一个俯视角 2D 射击游戏（Week 3 作业），包含完整的波次系统、武器系统、Boss 战和升级选择机制。

### 技术栈

- Unity 引擎（URP 管线）
- 输入系统：`Input System`（`InputAction` + `InputActionReference`）
- 架构模式：组件化 + 状态机 + 对象池 + 事件驱动
- 两个代码版本并存：Legacy 原型 + 重构框架

---

## 双代码路径（Dual Code Path）

项目中有两套实现，通过[[系统性笔记/CSharp/基础/预处理指令与宏|宏]] `NEON_LEGACY_PROTOTYPE` 隔离：

| 路径 | 入口 | 特点 |
|------|------|------|
| **Legacy 原型** | `NeonLastStandVerticalSlice.cs`（根目录） | 单体式 ~100 行，所有逻辑挤在一个类里，UI 纯代码创建 |
| **重构框架** | `Framework/` + `Core/` + `Managers/` | 命名空间化、单一职责、组件分离、含 Editor 工具 |

- Legacy 原型位于 `Assets/Scripts/` 根目录，条件编译 `#if NEON_LEGACY_PROTOTYPE`
- 重构框架位于 `Assets/Scripts/Framework/`，以 `Neon.Framework.*` 命名空间组织

> **概念参考**：`#if` / `#define` 等预处理指令 → [[系统性笔记/CSharp/基础/预处理指令与宏|预处理指令与宏]]

---

## 架构分层

```
┌──────────────────────────────────────────┐
│              Bootstrap                   │
│  ProjectBootstrapper → SceneLoading      │
├──────────────────────────────────────────┤
│              Game Flow                   │
│  ArenaRunController (State Machine)      │
├──────┬───────┬───────┬───────┬───────────┤
│Combat│Player │Enemies│Waves  │  Session  │
│Health│Motor  │Brain  │Ctrl   │  RunSession│
│Weapon│Ctrl   │Boss   │Spawner│  RunResult │
├──────┴───────┴───────┴───────┴───────────┤
│          Infrastructure                  │
│  PoolService  AudioService  SceneService  │
│  ObjectPool   InputReader   StateMachine  │
├──────────────────────────────────────────┤
│              Presentation                │
│  ArenaHud UI  EndingSequence  MainMenu   │
└──────────────────────────────────────────┘
```

---

## 关键系统

### 1. 启动流（Bootstrap）
- **`ProjectBootstrapper`** (`-1000` 执行顺序)
- 开发模式通过 [[系统性笔记/Unity/核心系统/生命周期#补充：RuntimeInitializeOnLoadMethod（场景加载前的静态初始化）|RuntimeInitializeOnLoadMethod]] 自动创建
- 创建 `SceneLoadingService` + `AudioService` + `PoolService`
- 从 Bootstrap 场景自动跳转到 MainMenu

### 2. 游戏流程（ArenaRunController）

核心状态机 `GameFlowState`：
```
Preparing → WaveActive → UpgradeSelecting → WaveActive → ... → BossIntro → BossFight → VictorySequence → Result
                                                                                             → Defeat
                              ↑ Paused（任何时刻按 ESC）
```

- 管理波次、升级、Boss 战、得分结算
- 使用 `RunSession` 记录运行期纯数据（无场景依赖）
- 通过 `PoolService` 缓存敌人生成

### 3. 对象池（PoolService）

- 通用 Prefab-keyed 池，支持 `Register`（带预生成）、`Rent`、`Return`、`ReturnAll`
- 支持 `IPoolable` 接口（OnPoolCreate / OnSpawn / OnDespawn）
- 历史最高活跃数 + Miss 统计
- Legacy 原型使用 `NeonProjectilePool`（简版）

### 4. 输入系统（PlayerInputReader）

- 基于 `InputActionReference` 的事件驱动输入适配器
- 三个模式：Gameplay / UI / Cinematic，可分别开关
- 支持鼠标和手柄双模式瞄准
- 发射事件：FireHeld、ReloadPressed、WeaponSlotPressed、PausePressed

### 5. 战斗系统

- **HealthComponent**：血量 + 无敌帧（invulnerabilityAfterHit），事件驱动（Changed / Damaged / Died）
- **IDamageable** 接口
- **WeaponController**/**WeaponRuntime**：武器运行时 + 射速 / 装弹 / 散射
- **PortfolioProjectile**：带穿透的弹道
- **CombatTeam**：阵营区分（Player / Enemy），防止友伤

### 6. 敌人 AI（EnemyBrain）

基于 `RuntimeStateMachine<EnemyBrain>` 的状态机：
```
SpawnState → ChaseState ↔ AttackState
                ↓
            DeadState
```
- 每个状态独立类，包含 Enter/Tick/FixedTick/Exit
- 碰撞攻击 + 范围检测

### 7. Boss（AegisBossController）

多阶段 Boss（Phase1 → Phase2 → Enrage），可召唤小怪
- 通过事件通知 ArenaRunController 状态变化
- 击败后播放 EndingSequence

### 8. 升级系统

- `UpgradeDefinition` ScriptableObject 定义属性乘区
- `WeightedUpgradeSelector` 按权重选 3 个
- `RunSession.SelectUpgrade()` 累乘叠加
- 奖励项目：伤害、射速、移速、血量、穿透、换弹速度

### 9. 波次系统

- `WaveController` + `WaveSequenceConfig` ScriptableObject
- 可配置每波敌人种类、数量、间隔
- 支持升级点暂停等待

### 10. UI 系统

- `ArenaHudPresenter`：HUD 绑定
- `UiPageStack`：页面栈管理
- `EndingSequenceController`：结局播放
- `MainMenuController`：主菜单
- `NeonTweenFeedback`：UI 动画反馈

---

## Scripts 目录结构

```
Assets/Scripts/
├── Core/                          # 核心基础设施
│   ├── NeonArchitectureSystems.cs # NeonEvents, NeonStateMachine, NeonSceneLoader
│   ├── NeonObjectPool.cs          # 简版对象池
│   ├── NeonDamagePopup.cs         # 伤害数字弹窗
│   ├── NeonImpactFeedback.cs      # 命中反馈
│   ├── NeonLocalization.cs        # 多语言
│   ├── NeonPoolable.cs            # 池化接口
│   ├── NeonProjectilePool.cs      # 弹丸池
│   ├── NeonSaveService.cs         # 存档
│   └── NeonPoolDebugHotkey.cs     # 池调试
│
├── Data/
│   └── NeonCombatConfigs.cs       # 战斗配置
│
├── Managers/
│   └── GameManager.cs             # 简易单例 GameManager
│
├── Framework/                     # 重构框架主目录
│   ├── Bootstrap/                 # ProjectBootstrapper
│   ├── Player/                    # PortfolioPlayerController, PlayerMotor
│   ├── Combat/                    # HealthComponent, WeaponController, WeaponRuntime, etc.
│   ├── Enemies/                   # EnemyBrain (状态机), PortfolioEnemyActor, AegisBossController
│   ├── Waves/                     # WaveController, EnemyPoolSpawner, WaveSequenceConfig
│   ├── GameFlow/                  # ArenaRunController (核心运行循环)
│   ├── StateMachine/              # RuntimeStateMachine<TContext> 泛型状态机
│   ├── Input/                     # PlayerInputReader (InputSystem 适配器)
│   ├── Audio/                     # AudioService
│   ├── Pooling/                   # PoolService (通用池)
│   ├── Session/                   # RunSession, RunResult (纯数据)
│   ├── Upgrade/                   # UpgradeDefinition, WeightedUpgradeSelector
│   ├── Data/                      # ScriptableObject 定义 (EnemyDef, PlayerDef, WeaponDef, etc.)
│   ├── Presentation/              # ArenaHudPresenter, MainMenu, EndingSequence, etc.
│   └── Scenes/                    # SceneLoadingService, LaunchContext
│
├── UI/                            # UI 组件
│   ├── NeonResultOverlay.cs       # 结算界面
│   ├── NeonSettingsOverlay.cs     # 设置界面
│   └── NeonTweenFeedback.cs       # Tween 反馈
│
├── Editor/                        # 编辑器工具
│   ├── NeonPortfolioProjectBuilder.cs   # 构建工具
│   ├── NeonPortfolioContentValidator.cs # 校验工具
│   ├── TileGenerator.cs          # 瓦片生成器
│   └── TilemapFiller.cs          # Tilemap 填充器
│
├── NeonLastStandVerticalSlice.cs  # Legacy 原型（单文件）
└── PlayerController.cs            # 简易玩家控制（旧版）
```

---

## 存读档

- `NeonSaveService`：基于 `JsonUtility` 的持久化
- 保存内容：highScore、totalKills、bossDefeats、endingUnlocked、bestTime
- `RunResult` + `PersistedRunResult` 序列化

---

## 开发工具

- `#if UNITY_EDITOR || DEVELOPMENT_BUILD` 内嵌调试面板
- Editor 目录下：`NeonPortfolioProjectBuilder`、`NeonPortfolioContentValidator`、`TileGenerator`、`TilemapFiller`
- Legacy 原型含调试热键和 GUI

---

## 编程规范总结

- 命名空间：`Neon.Framework.*`
- 组件化：`[RequireComponent]` 声明依赖
- 事件驱动：C# `event Action` 解耦
- 状态机：泛型 `RuntimeStateMachine<TContext>` + `IRuntimeState<T>` 接口
- 条件编译：`NEON_LEGACY_PROTOTYPE` 隔离新旧代码
- Profiler：`ProfilerMarker` 标注关键路径
- ScriptableObject 集中配置数据
