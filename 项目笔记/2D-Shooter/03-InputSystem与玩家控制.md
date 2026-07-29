---
project: Neon Last Stand
type: project-module
module: input-player
source_checked: 2026-07-29
tags:
  - Unity
  - project/NeonLastStand
  - input-system
---
# Input System 与玩家控制

> 状态：**[当前已接入]** 新 Input System、键鼠/手柄与三类 Action Map。返回 [[NeonLastStand架构]]。

## 解决什么问题

输入层应表达“玩家意图”，而不是直接移动 Rigidbody 或生成子弹。这样暂停、UI、演出、手柄适配和自动化测试都能只控制 Action Map，而不必在每个玩法类里散落按键判断。

## 三类输入上下文

| Map | 代表动作 | 使用时机 |
|---|---|---|
| Gameplay | Move、Aim、Fire、Reload、Pause、Weapon1、Weapon2 | 正常战斗 |
| UI | Navigate、Submit、Cancel、Point、Click | 菜单、暂停、强化、结算 |
| Cinematic | Skip | 结局 Timeline |

PlayerInputReader 持有 InputActionReference，并暴露连续值 Move、Aim、FireHeld，以及一次性事件 ReloadPressed、PausePressed、WeaponSlotPressed 等。SetGameplayEnabled、SetUiEnabled、SetCinematicEnabled 是状态切换的唯一入口。

## 订阅与清理

OnEnable 订阅 performed/started/canceled，再默认启用 Gameplay；OnDisable 先禁用全部 Map、解绑回调、清零缓存。清零很重要：只 Disable Action 但保留 FireHeld=true，会在恢复时出现“幽灵射击”。subscribed 标记防止重复注册。

## 鼠标与手柄瞄准

AimInputMode 区分两种语义：

- MouseScreenPosition：得到屏幕坐标，经 Camera.ScreenToWorldPoint 转世界方向。
- GamepadDirection：摇杆本身就是方向向量，超过死区后归一化。

PortfolioPlayerController 保存最后有效 aimDirection，避免鼠标与玩家重合或摇杆回中时产生零向量旋转。`e391190` 后不再旋转物理根，而是旋转子节点 `AimPivot`；立绘与 Muzzle 同属 Pivot，并用 `artworkForwardDegrees=-35` 校正素材自身朝向。这样瞄准表现可以旋转，而 Rigidbody2D 根、Collider 与移动坐标系保持稳定。

## Update 与 FixedUpdate 分工

- Update：读取已缓存输入、更新瞄准、推进 WeaponRuntime 计时、检查持续开火。
- FixedUpdate：Vector2.ClampMagnitude 消除斜向加速，再用 Rigidbody2D.MovePosition 驱动物理；根对象保持冻结旋转。
- 移速来自 PlayerDefinition，并乘 RunSession 的 MoveSpeedMultiplier。

这遵循“输入采样跟随帧，物理运动跟随固定步长”。直接在 Update 修改 Transform 会绕过 Rigidbody2D 碰撞解算。

~~~mermaid
flowchart LR
  Device["键鼠 / 手柄"] --> Actions["Input Actions"]
  Actions --> Reader["PlayerInputReader 意图缓存"]
  Reader --> Player["PortfolioPlayerController"]
  Player --> Rigidbody["FixedUpdate / Rigidbody2D"]
  Reader --> Flow["ArenaRunController 切换 Map"]
~~~

## 暂停、强化与演出

ArenaRunController 在暂停/强化时设置 timeScale=0，同时关闭 Gameplay、开启 UI；结局时关闭 Gameplay/UI、开启 Cinematic。恢复战斗时反向切换。这比在每个玩法组件里询问“是否暂停”更可靠。

## 两套玩家组件的关系

PlayerMotor 是早期拆分脚手架，展示 Update 计算瞄准、FixedUpdate 移动的最小职责。正式 Prefab 主要使用 PortfolioPlayerController，它还协调武器、生命、强化和投射物。阅读时不要把两者误认为同时叠加移动。

Player Prefab 的根缩放已从 0.9 调整为 1，CircleCollider2D 半径由 0.42 调整为 0.378；两者乘积相同，目的是在引入 AimPivot 时保持原世界碰撞尺寸，而不是扩大或缩小玩家判定。

## 常见错误与验证

- 未在 OnDisable 解绑事件，重开场景后一次按键触发多次。
- Gameplay 与 UI 同时启用，点击按钮时角色也开火。
- 未归一化二维输入，斜向速度约为单轴的 1.414 倍。
- 手柄方向被当作屏幕坐标，瞄准完全错误。
- Camera.main 未就绪或 Aim 引用为空时要安全返回。

2026-07-29 本轮 MCP 的 PlayMode 结果为 **3 total / 3 passed / 0 failed / 0 skipped**，其中包含 Action Map 切换测试。AimPivot 与 Prefab 引用已由源码和序列化资产确认，但没有自动化四向瞄准测试；键鼠/手柄朝向、枪口位置与独立 EXE 人工覆盖仍待完成。

参见 [[04-战斗、武器与伤害链路]]、[[09-UGUI、TMP、本地化与DOTween]]。
