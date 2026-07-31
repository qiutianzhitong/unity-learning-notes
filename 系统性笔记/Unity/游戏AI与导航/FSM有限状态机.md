---
tags:
  - Unity
  - ai
  - state-machine
  - design-pattern
---

# FSM 有限状态机

> **一句话**：状态机 = 状态（此刻在干什么）+ 转移（什么条件下切到下一个状态），把"敌人该干什么"拆成互斥的阶段，避免一堆 if 互相打架。

## 为什么需要状态机

用布尔值管理 AI 是灾难：

```csharp
// ❌ 3 个布尔就有 8 种组合，而且很多组合是无效的
if (isChasing && !isAttacking && isDead) { ... }
```

状态机让**同一时刻只有一个状态**，转移是显式的一条条规则，逻辑可读、可测、可画图。

## 方式一：枚举 + 方法（简单项目首选）

```csharp
enum EnemyState { Spawning, Pursuing, Telegraphing, Attacking, Recovering, Dead }

public class ChaserEnemy : MonoBehaviour
{
    private EnemyState _state = EnemyState.Spawning;
    private float _stateTimer;

    void Update()
    {
        _stateTimer -= Time.deltaTime;
        switch (_state)
        {
            case EnemyState.Spawning: TickSpawning(); break;
            case EnemyState.Pursuing: TickPursuing(); break;
            case EnemyState.Telegraphing: TickTelegraphing(); break;
            case EnemyState.Attacking: TickAttacking(); break;
            case EnemyState.Recovering: TickRecovering(); break;
        }
    }

    void Enter(EnemyState next)
    {
        _state = next;
        _stateTimer = 0f;
        // 进入状态的初始化：比如 Telegraphing 时把颜色变白做预警
    }
}
```

关键纪律（[[项目笔记/2D-Shooter/05-敌人AI、FSM与AEGIS Boss|Neon Last Stand]] 的实战规则）：

- **Enter 负责初始化**：state、计时器、视觉预警（Telegraph 变白）都在切进状态时设好；
- **状态必须收敛到终态**：Dead 之后不能再移动、再记分、再发事件；
- **Update 管决策和计时，FixedUpdate 管物理位移**——别在 Update 里推 Rigidbody；
- **同状态不允许重复转移、转移顺序固定（Exit → Enter）**。

## 方式二：状态类（State Pattern，复杂场景）

每个状态一个类，实现接口，状态对象可复用、可独立测试：

```csharp
public interface IRuntimeState<TContext>
{
    void Enter(TContext ctx);
    void Tick(TContext ctx);
    void Exit(TContext ctx);
}

public class ChaseState : IRuntimeState<EnemyBrain>
{
    public void Enter(EnemyBrain ctx) { ctx.Agent.isStopped = false; }
    public void Tick(EnemyBrain ctx)  { ctx.Agent.destination = ctx.Player.position; }
    public void Exit(EnemyBrain ctx)  { ctx.Agent.isStopped = true; }
}

public class EnemyBrain : MonoBehaviour
{
    public IRuntimeState<EnemyBrain> Current { get; private set; }

    public void Change(IRuntimeState<EnemyBrain> next)
    {
        Current.Exit(this);   // 保证先退再进
        Current = next;
        Current.Enter(this);
    }
}
```

[[项目笔记/2D-Shooter/05-敌人AI、FSM与AEGIS Boss|Neon Last Stand]] 里 `RuntimeStateMachine<TContext>` 就是这类脚手架（保证 Exit 在下一个 Enter 前执行、拒绝同状态转移），但正式敌人用的是枚举 + Enter 方法。

## 两种方式怎么选

| | 枚举 + 方法 | 状态类（State Pattern） |
|---|---|---|
| 状态少（5 个左右） | ✅ 直接清晰 | 类多，过度设计 |
| 共享数据紧密 | ✅ switch 里共享字段方便 | 要往 Context 塞一堆引用 |
| 状态需要复用/组合 | ❌ 代码重复 | ✅ 状态对象可复用 |
| 独立测试每个状态 | 一般 | ✅ 状态类可单测 |
| 项目参考 | 普通敌人（EnemyActor） | 通用 RuntimeStateMachine 脚手架 |

**面试如实说**：不要宣称"所有敌人都是泛型 FSM"，把两种方案都讲出来，说明选型依据，比硬吹一种更有说服力（[[项目笔记/2D-Shooter/05-敌人AI、FSM与AEGIS Boss|项目笔记]] 专门强调了这一点）。

## 状态机实战：多阶段 Boss

Boss 状态机常按 **HP 阈值**切阶段：

```
Intro → Phase1 →(HP≤60%)→ Transition → Phase2 →(HP≤25%)→ Enrage → Dead
```

- 阶段切换时让 Boss 有明确表现（过渡、召唤小兵、变色），玩家能读懂"它变强了"；
- 攻击招式的轮换（攻击索引循环）是状态内部的选择逻辑，不属于状态本身；
- 阶段倍率（Phase2 攻击间隔 ×0.8）做成可配置数据，不要散落在代码里。

## 常见误区

1. **状态不收敛** — 死亡后还移动/还发事件，回池后旧监听污染下一局；
2. **没有 Enter/Exit** — 状态切换时旧状态的东西没清理，新状态的东西没初始化；
3. **用 bool 模拟状态** — 组合爆炸、互相矛盾；
4. **状态机塞进单个方法** — 一个 500 行 Update 没人敢改；按状态拆方法或拆类。

## 面试速查

| 问题 | 答案要点 |
|------|----------|
| 为什么用状态机 | 同一时刻一个状态，转移显式化，避免 if 组合爆炸 |
| 两种实现 | 枚举+switch（简单） / 状态类 State Pattern（复用+可测） |
| 状态转移注意什么 | Exit 先于 Enter、拒绝同状态、终态收敛、Enter 做初始化 |
| 和 Behavior Tree 的区别 | FSM 显式状态转移；行为树是节点决策树，适合复杂 AI 可扩展（详见 [[学习路线图]]） |

## 相关笔记

- [[NavMesh寻路]] — 追击/巡逻是状态机里的常见状态
- [[设计模式]] — 状态模式（State Pattern）的定位
- [[对象池]] — 状态机与回池重置的配合（OnSpawn/OnDespawn）
- [[项目笔记/2D-Shooter/05-敌人AI、FSM与AEGIS Boss|Neon Last Stand：敌人 AI 与 Boss 状态机]]
