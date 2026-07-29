---
project: Neon Last Stand
type: project-module
module: enemy-ai-boss
source_checked: 2026-07-29
tags:
  - Unity
  - project/NeonLastStand
  - ai
  - state-machine
---
# 敌人 AI、FSM 与 AEGIS Boss

> 状态：**[当前已接入]** 四类普通敌人和多阶段 Boss；**[本轮 MCP 证据]** Arena 已实时运行，但未走完 Boss 链。返回 [[NeonLastStand架构]]。

## 普通敌人的状态流

正式 Arena 使用 PortfolioEnemyActor。它以 EnemyRuntimeState 表示生命周期：

~~~mermaid
stateDiagram-v2
  [*] --> Spawning
  Spawning --> Pursuing
  Pursuing --> Telegraphing: 进入攻击范围且冷却结束
  Telegraphing --> Attacking: 预警计时结束
  Attacking --> Recovering
  Recovering --> Pursuing
  Spawning --> Dead
  Pursuing --> Dead
  Telegraphing --> Dead
  Attacking --> Dead
  Recovering --> Dead
  Dead --> [*]: 回对象池
~~~

Update 管计时、转移和攻击决策，FixedUpdate 管 Rigidbody2D 位移。Enter 会更新 State、stateTimer，并在 Telegraphing 时把颜色变白，保证危险动作在视觉上可预判。

## 四种 Archetype

- **Chaser**：接近到 AttackRange，预警后近战结算。
- **Ranged**：保持 PreferredRange；过远靠近、过近后退，预警后从池中发射敌方投射物。
- **Charger**：在较远触发范围锁定方向，Telegraph 后按 ChargeSpeed 直线冲锋，再 Recover。
- **Elite**：沿用追击/远程逻辑但一次发射中间弹和两枚 ±14° 散射弹；数值、尺寸与颜色由 EnemyDefinition 区分。

攻击目标只依赖 Transform 和 IDamageable，阵营由 CombatTeamMember 过滤。`e391190` 将近战触发与实际伤害统一为 `AttackRange + 0.08`，移除了旧伤害判定额外的 `+0.35`，避免“尚未进入预警范围却已经受伤”。DamagePlayerInRange 可能在冲锋阶段多帧调用，但玩家 HealthComponent 的无敌窗口阻止瞬间重复扣血；普通敌人死亡时还会触发 EnemyDeath 音效。

## 通用 FSM 与正式实现的区别

项目还有 RuntimeStateMachine<TContext> 与 EnemyBrain 脚手架。通用状态机保证 Exit 在下一个 Enter 前执行、拒绝同一状态和嵌套转移，并提供 Tick/FixedTick。正式 PortfolioEnemyActor 当前使用枚举 + Enter 方法，而不是把每个状态实现成 IRuntimeState 类。

这说明项目同时展示了两种复杂度：

- 状态较少、共享数据紧密时，枚举状态流程更直接；
- 状态需要复用、独立测试或组合时，State Pattern 更合适。

面试时应如实说明，不要宣称普通敌人全部使用通用泛型 FSM。

## AEGIS Boss

~~~mermaid
stateDiagram-v2
  [*] --> Intro
  Intro --> Phase1: 入场计时结束
  Phase1 --> Transition: HP <= 60%
  Transition --> Phase2: 过渡结束并召唤 3 名敌人
  Phase2 --> Enrage: HP <= 25%
  Phase1 --> Dead
  Transition --> Dead
  Phase2 --> Dead
  Enrage --> Dead
~~~

Boss 攻击由 attackIndex 轮换：

- FireBurst：朝玩家发射三向窄散射；
- FireRadial：12 枚环形弹，Enrage 增加 4 枚并旋转起始角；
- ChargeRoutine：0.65 秒白色预警后高速冲锋；
- SummonRequested：由 ArenaRunController 生成 Chaser/Ranged 支援。

Phase2 将攻击间隔乘 0.8，Enrage 乘 0.55。移动会在靠近目标与环绕切线之间插值。Boss 只发布状态、召唤和死亡事件，波次、得分、尾声由 ArenaRunController 处理。

## 回池与死亡终态

普通敌人 Died 时先检查是否已是 Dead，再发布 Defeated；Arena 移出 HashSet、解绑、记分并 ReleaseToPool。OnSpawn 清初始化与速度，OnDespawn 清目标和事件，防止下一次租借继承旧局监听。

AegisBossController 实现 IPoolable，但当前正式 StartBossWave 使用 Instantiate 创建单个 Boss；接口是可复用准备，不应误写成“Boss 已由 PoolService 租借”。OnDisable/OnDespawn 会停止协程并清事件。

## 常见错误与测试

- Telegraph 没有视觉变化，玩家无法理解伤害来源。
- Dead 不是终态，死亡后仍移动或再次记分。
- 锁定冲锋方向后继续追踪玩家，预警失去意义。
- 回池未清 Defeated/SummonRequested，下一波回调重复。
- 只改颜色不改轮廓、尺寸和行为，敌人角色仍不可辨识。

**[本轮自动化证据]** 2026-07-29 的 `ChaserMeleeRange_CoversColliderContactWithoutReachingTooFar` 验证默认 0.85 范围下距离 0.90 可命中、0.95 不命中；这是纯边界测试，不是 Physics2D PlayMode 碰撞测试。**[历史运行证据]** 2026-07-22 报告记录 Boss 实际经过 Intro/Phase1/Transition/Phase2/Enrage/Dead；本轮没有重走 Boss 链，仍应补状态阈值、冲锋命中一次、回池重置和死亡只触发一次的自动化测试。
