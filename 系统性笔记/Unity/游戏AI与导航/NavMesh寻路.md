---
tags:
  - Unity
  - ai
  - navigation
---

# NavMesh 寻路

> **一句话**：NavMesh 是把场景地面烘焙成"可走的导航网格"，NavMeshAgent 沿着网格自动找路，敌人巡逻/追击/寻路都是它。

## 三个角色

| 对象 | 干什么 |
|------|--------|
| **NavMesh（导航网格）** | 烘焙出的数据：地面上哪些区域可走、怎么连成图 |
| **NavMeshAgent** | 挂在角色上，负责"找路径 + 沿路径走 + 避障" |
| **NavMeshObstacle** | 挂在不动的/动态障碍物上，让 Agent 绕开 |

## 基础流程

1. **烘焙**：地形和静态障碍物勾 `Static` → `Window → AI → Navigation`（2022.3 起也可用 `NavMeshSurface` 组件，AI Navigation 包）→ Bake；
2. **挂 Agent**：给角色加 `NavMeshAgent` 组件；
3. **代码让 AI 走路**：

```csharp
agent.isStopped = false;
agent.destination = target.position;      // 设目标点，自动寻路
// 停下
agent.isStopped = true;
// 判断是否到达
if (!agent.pathPending && agent.remainingDistance <= agent.stoppingDistance)
{
    // 到达目标
}
```

参数速查：

| 参数 | 作用 |
|------|------|
| `speed` | 移动速度 |
| `stoppingDistance` | 离目标多远算"到达" |
| `angularSpeed` | 转向速度 |
| `acceleration` | 加速感 |
| `radius / height` | Agent 的形状，比实际碰撞体略小更不容易卡 |
| `avoidancePriority` | 避障优先级（低数值优先让路） |

## 状态：巡逻 → 追击

```csharp
void Update()
{
    if (CanSeeTarget())
    {
        agent.isStopped = false;
        agent.destination = target.position;   // 追击
    }
    else if (!agent.pathPending && agent.remainingDistance <= agent.stoppingDistance)
    {
        WanderToNextPoint();                   // 到点换下一个巡逻点
    }
}
```

注意：**追击时不要把目标设成玩家脚下**——NavMesh 上只有"可走区域"，目标点必须落在网格上；玩家站在悬崖边时设置无效。实战常用"目标减一个偏移/投影到网格"（`NavMesh.SamplePosition`）。

## NavMeshObstacle

- 静态障碍在烘焙时就决定了，Agent 天然绕开；
- **动态障碍**（会开关的门、移动的平台）用 `NavMeshObstacle` 组件：`carve` 勾上时会在运行时动态挖掉一块可走区域，Agent 会实时绕路；
- 频繁开关 carve 有性能开销，别把大量小障碍都设成动态挖洞。

## 2D 项目的真相

**NavMesh 是 3D 的**：烘焙基于 XZ 平面高度差，2D 游戏（XY 平面）不能直接用。常用替代：

| 方案 | 说明 |
|------|------|
| 把 2D 场景转成 3D 烘焙（XZ 平面） | 2D 项目常用 hack：把世界压扁到 XZ 面，Agent 在 2D 里用 |
| 自写 A* / 网格寻路 | 2D Tilemap 项目常用 A* 方案（第三方库），配合对象池 |
| 直线追击 + 射线检测 | 简单敌人用不上寻路，直线走过去就够 |

面试要能说清"NavMesh 是 3D 导航，2D 项目要么压平面烘焙要么自写 A*"。

## 常见误区

1. **目标点不在 NavMesh 上** — `SetDestination` 静默失败，先用 `NavMesh.SamplePosition` 投影；
2. **到达判定用距离==0** — 用 `remainingDistance <= stoppingDistance`；
3. **Agent 卡墙角** — 半径调小、贴地、路径回归（`path.ResetForRepath`）；
4. **动态障碍全上 carve** — 性能爆炸，静态场景尽量靠烘焙；
5. **把 NavMeshAgent 当 Rigidbody 用** — 两者是不同移动方案，别混着加力推。

## 面试速查

| 问题 | 答案要点 |
|------|----------|
| NavMesh 怎么工作 | 场景烘焙成可走网格图，Agent 用 A* 在这张图上找最短路径 |
| Agent 怎么避障 | 自带 avoidance 逻辑，动态障碍用 NavMeshObstacle(carve) |
| 2D 能不能用 | 3D 网格；2D 要么压 XZ 烘焙，要么自写 A* |
| 和 Animator 怎么配合 | Agent 管移动，Animator 参数（Speed/IsMoving）管表现，二者解耦 |

## 相关笔记

- [[FSM有限状态机]] — 巡逻/追击/攻击用状态机组织
- [[Animator状态机]] — 移动表现与寻路解耦
- [[刚体与碰撞体]] — Agent 与物理碰撞体的边界
- [[学习路线图]] — 阶段 2 的 NavMesh 烘焙计划（3D 冒险）
