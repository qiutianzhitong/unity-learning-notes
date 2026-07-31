---
tags:
  - Unity
  - camera
  - cinemachine
  - timeline
---

# Cinemachine 与 Timeline

> **一句话**：Cinemachine 管"镜头怎么拍"（虚拟相机 + 规则跟随），Timeline 管"演出怎么放"（时间轴编排动画、镜头、事件），两者经常配合做剧情演出。

## Cinemachine 心智模型

主 Camera 上挂 **CinemachineBrain**（负责混合所有虚拟相机），真正的镜头不是 Camera 而是 **虚拟相机（Virtual Camera）**：

- 虚拟相机只是"参数配方"：位置规则、跟随目标、FOV、阻尼，不产生渲染；
- 多个虚拟相机按 **Priority** 竞争，优先级高的接管 Brain；
- Brain 在两个虚拟相机之间做**混合过渡**（Cut / Ease In Out），切镜头不跳变。

```
主 Camera（CinemachineBrain 混合输出）
   ├── Virtual Camera A（Priority 10，Follow 玩家）
   └── Virtual Camera B（Priority 20，Cutscene 机位）
        └── 启用 B → Brain 自动从 A 混合到 B
```

### 核心组件速查

| 组件/概念 | 作用 |
|-----------|------|
| **Follow / LookAt** | 跟随目标 Transform；LookAt 让镜头盯着目标 |
| **Body 规则（Transposer 等）** | 决定跟随方式：第三人称（Orbital）、直接、锁定到点 |
| **Aim 规则（Composer 等）** | 决定朝向：对准目标、朝向世界方向 |
| **Confiner / Confiner2D** | 把镜头限制在边界内（碰撞体或 Collider2D 区域），2D 关卡必备 |
| **Impulse** | 冲击震动（爆炸、受击），幅度/频率可调，表现与玩法解耦 |
| **Noise** | 给镜头加随机晃动（恐怖、紧张氛围） |

```csharp
// 代码里触发冲击（[[项目笔记/2D-Shooter/11-渲染、Tilemap、Cinemachine与Timeline|Neon Last Stand]] 的受击震动）
GetComponent<CinemachineImpulseSource>().GenerateImpulse();
```

## 2D 项目的 Cinemachine

- 用 **Cinemachine 2D** 虚拟相机，Follow 玩家；
- **Confiner2D** 接一个包含 Collider2D 的区域物体，画面永远不露出地图外；
- 注意：Confiner 边界要和 Tilemap 碰撞、可玩区协调，不能盲目复用同一尺寸（[[项目笔记/2D-Shooter/11-渲染、Tilemap、Cinemachine与Timeline|项目笔记]] 的实战结论）；
- 不同宽高比会改变可视范围，UI 适配要一起测。

## Timeline 心智模型

Timeline 是"时间轴导演工具"：`PlayableDirector` 播放一个 **Timeline Asset（.playable）**，里面按轨道（Track）组织关键帧：

| 轨道类型 | 控制什么 |
|----------|----------|
| **Animation Track** | 角色/物体的动画片段或记录式动画 |
| **Activation Track** | 物体/组件在某个时间点启用/禁用 |
| **Cinemachine Track** | 在指定时间点切换/混合虚拟相机 |
| **Signal / 自定义 Track** | 到点触发事件（音效、回调、剧情逻辑） |

```csharp
public class EndingSequenceController : MonoBehaviour
{
    public PlayableDirector director;

    public void Play()
    {
        director.Play();   // 从头播放
        // 或者 director.time = 0; director.Play();
    }

    public void Skip()
    {
        director.Stop();
        director.time = director.duration; // 时间推到结尾
    }
}
```

实战要点（来自 [[项目笔记/2D-Shooter/11-渲染、Tilemap、Cinemachine与Timeline|Neon Last Stand 的尾声演出]]）：

- **暂停隔离**：演出推进用 `Time.unscaledDeltaTime`，即使 `timeScale = 0` 也能播完，不会被暂停卡住；
- **Skip 要统一收口**：停止协程 → 推时间到结尾 → 应用最终状态 → 统一回调，而不是各写各的；
- **Overlay 显隐**：演出层默认隐藏，播放时启用，完成/Skip/OnDisable 时停止并隐藏，防止场景重进后残留；
- **Cinematic 输入 Map**：演出期间只保留 Skip 一个 Action，屏蔽玩法输入。

## 常见误区

1. **直接移动主 Camera** — 被 Brain 接管后会被虚拟相机覆盖，应该改虚拟相机或切换它；
2. **Confiner 没配/没烘焙** — 画面露出地图外或边界错误；
3. **Timeline 演出用 deltaTime** — 游戏暂停时演出也停，还会被卡死；
4. **多相机切 Priority 忘恢复** — 演出结束后 Brain 可能一直停在演出机位，记得切回或把演出机位禁用。

## 相关笔记

- [[Camera深入]] — 相机与渲染的底层概念
- [[Animator状态机]] — Timeline Animation Track 与状态机的配合边界
- [[生命周期]] — 演出协程与 OnDisable 清理
- [[项目笔记/2D-Shooter/11-渲染、Tilemap、Cinemachine与Timeline|Neon Last Stand：Cinemachine 与 Timeline 实战]]
