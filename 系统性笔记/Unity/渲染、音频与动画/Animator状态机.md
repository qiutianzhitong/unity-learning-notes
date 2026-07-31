# Animator 状态机

> Unity 动画系统的核心——用状态切换替代代码里的 if-else 动画逻辑

## 一、Animator vs Animation

| | Animation | Animator |
|---|---|---|
| 控制方式 | 代码手动 `animation.Play("Idle")` | 状态机自动过渡 |
| 动画混合 | 不支持 | Blend Tree |
| 分层 | 不支持 | Avatar Mask + Layer |
| 复杂度 | 简单，适合单一动画 | 复杂角色、多状态切换 |
| 现在还用吗 | 基本被 Animator 取代 | Unity 现在的主流 |

**结论**：新项目全都用 Animator。

## 二、核心组件关系

```
Animator Controller (.controller 文件)  ← 状态机配置
        │
        ├── State "Idle"     → Animation Clip "idle.anim"
        ├── State "Walk"     → Animation Clip "walk.anim"
        ├── State "Run"      → Animation Clip "run.anim"
        └── State "Attack"   → Animation Clip "attack.anim"
                │
        Transition（过渡线）：Idle → Walk 条件为 Speed > 0.1
```

Animator 组件挂在 GameObject 上，引用 Controller 文件。

## 三、参数（Parameters）

动画切换靠参数驱动，四种类型：

| 类型 | 用途 | 示例 |
|------|------|------|
| **Float** | 连续值 | Speed（0=静止, 1=走路, 2=跑步） |
| **Int** | 离散值 | WeaponType（0=剑, 1=弓, 2=枪） |
| **Bool** | 开关 | IsGrounded, IsDead, HasTarget |
| **Trigger** | 瞬时信号 | Attack, Jump, TakeDamage |

Trigger 和 Bool 的关键区别：Trigger 置 true 后**自动复位**，不像 Bool 需要手动设回 false。

### 代码端设参数

```csharp
Animator anim;

void Awake() { anim = GetComponent<Animator>(); }

void Update()
{
    float speed = rb.velocity.magnitude;
    anim.SetFloat("Speed", speed);       // Float
    anim.SetBool("IsGrounded", isGrounded);  // Bool
}

void Attack()
{
    anim.SetTrigger("Attack");       // Trigger（瞬时）
}

void EquipWeapon(int type)
{
    anim.SetInteger("WeaponType", type);  // Int
}
```

> `SetFloat`/`SetBool` 比直接用字符串快，因为 Unity 内部把参数名 hash 了。所以参数名拼错不会报错——**没效果就是拼错了**。

## 四、Transition（过渡）

状态间的连线就是过渡线：

```
Idle ──[Speed > 0.1]──→ Walk
Walk ──[Speed < 0.1]──→ Idle
Walk ──[Speed > 1.5]──→ Run
Run  ──[Speed < 1.5]──→ Walk
```

### Transition 关键设置

| 参数 | 含义 | 建议 |
|------|------|------|
| **Has Exit Time** | 等当前动画播完再过渡 | 攻击动画勾，移动动画不勾 |
| **Exit Time** | 过渡开始时间（0~1） | 0.8 = 播到 80% 开始过渡 |
| **Transition Duration** | 过渡时长（秒） | 0.1~0.25，太长显拖沓 |
| **Fixed Duration** | 过渡时长用秒（勾）还是归一化时间（不勾） | 勾，用秒更直观 |
| **Conditions** | 触发条件 | Speed > 0.1 && IsGrounded == true |

### 多个条件

可以 AND（都满足才过渡），不支持 OR（需要两个过渡线各自设）。

### Any State

从 Any State 拉出的过渡 = 任何状态都能切过来。典型用途：
- Any State → Death：任何状态被击杀立即播死亡动画
- Any State → Hit：任何状态挨打播受击动画

> Any State 慎用，太多过渡线会让状态机难以维护。

## 五、Blend Tree（混合树）

一个状态里融合多个动画，按参数在它们之间插值。

### 1D Blend Tree

```
Speed 参数: 0 ─── 0.5 ─── 1.0 ─── 2.0
             │      │      │      │
           Idle   Walk   Run   Sprint
```

代码只要设 `anim.SetFloat("Speed", speed)`，Animator 自动在 Idle 和 Walk 之间插值。

### 2D Blend Tree

两个参数控制：
- X: Horizontal（左右方向）
- Y: Vertical（前后方向）

```
        Forward (Y=1)
            ↑
Left (X=-1) ← → Right (X=1)
            ↓
        Back (Y=-1)
```

8 方向动画全塞进一个 Blend Tree。

### 创建步骤

1. 右键 Animator 窗口 → Create State → From New Blend Tree
2. 双击进入 Blend Tree
3. Inspector 里设 Blend Type（1D / 2D Simple Directional / 2D Freeform Directional）
4. 点 + 添加 Motion（Animation Clip）
5. 拖拽 Threshold 值

## 六、Layer（动画层）

不同身体部分播不同动画：下半身走路，上半身射击。

| 属性 | 含义 |
|------|------|
| **Weight** | 层权重 0~1 |
| **Mask** | Avatar Mask，指定影响哪些骨骼 |
| **Blending** | Override（覆盖）或 Additive（叠加） |
| **Sync** | 同步另一层的状态机 |

### Avatar Mask

在 Project 窗口右键 → Create → Avatar Mask → 配置哪些骨骼受影响：
- 勾 IK 绿色 = 该骨骼的动画会被这一层控制
- 红色 = 该骨骼不受影响

```yaml
Base Layer（全身）：Idle/Walk/Run 状态机，控制全身
Upper Body Layer（上半身）：Shoot/Reload 状态机，Mask 只勾脊椎以上
```

## 七、StateMachineBehaviour

挂在状态上的脚本，可以监听状态机事件：

```csharp
public class AttackStateBehaviour : StateMachineBehaviour
{
    // 进入状态第一帧
    override public void OnStateEnter(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
        animator.GetComponent<PlayerCombat>().EnableWeaponCollider();
    }

    // 退出状态第一帧
    override public void OnStateExit(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
        animator.GetComponent<PlayerCombat>().DisableWeaponCollider();
    }

    // 状态持续中每帧
    override public void OnStateUpdate(Animator animator, AnimatorStateInfo stateInfo, int layerIndex) { }

    // 类似 LateUpdate
    override public void OnStateIK(Animator animator, AnimatorStateInfo stateInfo, int layerIndex) { }
}
```

> 比 Animation Event 更适合管理状态的进入/退出逻辑。攻击状态开始开碰撞器，退出关碰撞器。

## 八、Root Motion

勾上 Animator 的 Apply Root Motion → 动画里的位移应用到 GameObject：
- 优点：动画师精确控制角色位移，脚步不会滑步
- 缺点：程序侧不能控制移动速度，相机跟随难做

大部分项目不勾，代码用 CharacterController.Move() 控制位移。

## 九、常用 API

```csharp
Animator anim = GetComponent<Animator>();

// 直接切状态（跳过过渡）
anim.Play("Attack");

// 带过渡切状态
anim.CrossFade("Death", 0.1f);  // 0.1 秒过渡

// 获取当前状态信息
AnimatorStateInfo state = anim.GetCurrentAnimatorStateInfo(0);
if (state.IsName("Attack")) { }

// 检查过渡中
if (anim.IsInTransition(0)) { }

// 当前动画播到第几秒
float time = state.normalizedTime;  // 0~1

// 替换 Controller 里的 Clip（换皮）
AnimatorOverrideController overrideCtrl = new AnimatorOverrideController(anim.runtimeAnimatorController);
overrideCtrl["originalIdle"] = newIdleClip;
anim.runtimeAnimatorController = overrideCtrl;
```

### AnimatorOverrideController 用途

换皮系统：同一种 Enemy 状态机（Patrol/Chase/Attack），不同敌人换不同动画。配置一次逻辑，复用。

## 十、面试速查

| 问题 | 答案 |
|------|------|
| Animator 和 Animation 区别 | Animator 状态机驱动，Animation 代码手动 Play |
| Parameter 四种类型 | Float/Int/Bool/Trigger |
| Trigger 和 Bool 区别 | Trigger 自动复位，Bool 要手动设回 |
| Blend Tree 干什么 | 一个状态融合多个动画，按参数插值 |
| Layer + Avatar Mask | 身体不同部分播不同动画（下半身走+上半身射） |
| Root Motion 要不要开 | 大多不开，代码控制位移 |

## 相关笔记

- [[音频与动画事件]] — Animation Event 在动画帧触发方法
- [[生命周期]] — Animator.Update 在 Update 和 LateUpdate 之间
