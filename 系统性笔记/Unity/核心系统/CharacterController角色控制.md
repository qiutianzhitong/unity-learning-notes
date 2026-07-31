---
tags:
  - Unity
  - core
  - character-controller
---

# CharacterController 角色控制

> **一句话**：CharacterController 是"胶囊体 + 自带的移动和碰撞"——它不参与物理模拟（没有 Rigidbody），专为第三人称/第一人称角色设计，防穿墙、能爬坡、带碰撞回调。

## 和 Rigidbody 怎么选

| | CharacterController | Rigidbody |
|---|---|---|
| 物理模拟 | ❌ 不受力、不参与碰撞模拟 | ✅ 完整物理（力、碰撞、关节） |
| 移动方式 | `Move()` / `SimpleMove()` 主动推 | velocity / AddForce |
| 碰撞 | 胶囊体碰撞，自动挡墙防穿墙 | Collider + 物理引擎 |
| 适用 | 角色、NPC、需要"脚底贴合地形"的人形单位 | 物体、子弹、可被推动的对象 |
| 缺点 | 不响应力（不会被撞飞）；移动要自己写 | 角色手感要花功夫调 |

> 一句话选型：**人形角色用 CharacterController，物体用 Rigidbody**。玩家控制的角色要"不穿墙、能爬坡、斜坡不滑"，CC 开箱即用。

## 基本用法

```csharp
public class PlayerMove : MonoBehaviour
{
    public float speed = 5f;
    public float jumpSpeed = 8f;
    public float gravity = 20f;

    private CharacterController _cc;
    private Vector3 _velocity;

    void Awake() => _cc = GetComponent<CharacterController>();

    void Update()
    {
        Vector3 input = new Vector3(Input.GetAxis("Horizontal"), 0, Input.GetAxis("Vertical"));
        Vector3 move = transform.right * input.x + transform.forward * input.z;

        if (_cc.isGrounded)
        {
            _velocity.y = 0f;
            if (Input.GetButtonDown("Jump"))
                _velocity.y = jumpSpeed;
        }
        _velocity.y -= gravity * Time.deltaTime;      // 手动模拟重力

        _cc.Move((move * speed + _velocity) * Time.deltaTime);
    }
}
```

| API | 作用 |
|-----|------|
| `Move(offset)` | 移动 offset，被墙挡住时滑动/停下（防穿墙） |
| `SimpleMove(speed)` | 只处理水平移动，自动应用重力，速度单位 m/s |
| `isGrounded` | 是否站在地面上 |
| `controller.isGrounded` 依赖 `skinWidth` | 贴地判定的敏感度 |

关键参数：

- **Slope Limit**：能爬的最大坡度，超过就挡住（默认 45°）；
- **Step Offset**：能自动迈上的台阶高度（默认 0.3m）；
- **Skin Width**：贴地判定和碰撞缓冲，太小容易卡缝，太大容易飘；
- **Center / Radius / Height**：胶囊体形状，通常比模型略瘦一圈，避免卡墙角。

## 常用配套

```csharp
// 碰撞回调：CC 没有物理事件，需要 Raycast 或手动检测
if (Physics.Raycast(transform.position, Vector3.down, out var hit, 2f, groundMask))
{
    // 检测脚下地面
}

// 动画驱动：把移动速度传给 Animator
_animator.SetFloat("Speed", _cc.velocity.magnitude);
```

- **旋转**：CC 不管朝向，转向要自己做（`transform.rotation` 平滑插值或 Cinemachine 带 LookAt）；
- **重力是手动模拟的**——不写 `_velocity.y -= g*dt` 角色会飘在空中；
- **和 Cinemachine 配合**：第三人称 FreeLook 跟随角色，移动输入转成世界方向（见 [[Cinemachine与Timeline]]）。

## 常见误区

1. **把 CC 当物理体** — 没有 Rigidbody 就收不到碰撞事件（OnCollisionEnter 不会触发），需要外力/击退要自己写；
2. **不用 Time.deltaTime** — Move 的参数是"这段位移"，忘了乘 deltaTime 会得到帧率相关速度；
3. **isGrounded 判断玄学** — 受 Skin Width 和移动方式影响，跳崖后落地一瞬间可能误判，用 Down 射线兜底；
4. **2D 游戏用 CharacterController** — 2D 用 Rigidbody2D，CC 是 3D 胶囊体概念（[[刚体与碰撞体]]）。

## 面试速查

| 问题 | 答案要点 |
|------|----------|
| CC 和 Rigidbody 区别 | CC 无物理模拟、主动移动、防穿墙；Rigidbody 全物理，可被推 |
| CC 的重力 | 自己模拟（velocity.y -= g*dt），SimpleMove 自动处理水平重力 |
| CC 能收到碰撞事件吗 | 不能，需要射线/触发器手动检测 |
| 角色撞墙 | Move 自动滑动/挡住，不需要额外处理 |

## 相关笔记

- [[刚体与碰撞体]] — 为什么 CC 和物理体不能混用
- [[输入系统]] — 移动输入的读取方式
- [[Cinemachine与Timeline]] — 第三人称相机与角色控制配合
- [[学习路线图]] — 阶段 2（3D 冒险）的角色移动计划
