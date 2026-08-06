---
tags:
  - Unity
  - CSharp
---

# 常用 Attribute 速查

> Unity 中 `[ ]` 语法叫 C# Attribute（特性），挂在类/字段/方法上改变脚本行为。

## 执行顺序类

### [DefaultExecutionOrder]

**一句话**：强制指定脚本的执行顺序数字，越小越先执行。

```csharp
[DefaultExecutionOrder(-1000)]
public class ProjectBootstrapper : MonoBehaviour { }
```

Unity 默认所有脚本的执行顺序都是 0。给负数让脚本先跑，给正数让脚本后跑。

| 场景                    | 推荐值   | 原因                             |
| --------------------- | ----- | ------------------------------ |
| 跨场景全局服务（Bootstrapper） | -1000 | 它必须先 Awake，其他对象才能在 Start 里安全引用 |
| 输入管理器                 | -100  | 必须在角色移动前读完输入                   |
| 相机跟随                  | 100   | 必须在角色移动后执行                     |

等价于去 `Edit → Project Settings → Script Execution Order` 手动加减，但写在代码里更可追溯、不会被人误改。

### [RuntimeInitializeOnLoadMethod]

**一句话**：让静态方法在启动阶段自动执行，不依赖场景里的 GameObject。

```csharp
[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
static void Boot()
{
    new GameObject("GameManager").AddComponent<GameManager>();
}
```

五种时机（`RuntimeInitializeLoadType`）：

| 枚举值 | 时机 | 典型用途 |
|---|---|---|
| `SubsystemRegistration` | 子系统注册阶段 | 重置静态状态 |
| `AfterAssembliesLoaded` | 程序集加载完毕 | 底层系统注册 |
| `BeforeSplashScreen` | Logo 画面之前 | 早期设置 |
| `BeforeSceneLoad` | 场景对象载入内存，Awake 之前 | 保证先于所有场景对象初始化 |
| `AfterSceneLoad` | 场景对象完成 Awake/OnEnable 后 | 查找已激活的场景对象 |

要求：方法必须 `static`。详见 [[生命周期#补充：RuntimeInitializeOnLoadMethod（运行时启动阶段的静态初始化）|生命周期]]。

## 组件依赖类

### [RequireComponent]

**一句话**：挂这个脚本时，自动给 GameObject 补上指定组件，防止漏挂。

```csharp
[RequireComponent(typeof(SceneLoadingService), typeof(AudioService), typeof(PoolService))]
public class ProjectBootstrapper : MonoBehaviour { }
```

效果：
- 在 Inspector 添加脚本时，自动补上缺少的依赖组件
- 你不能删除被 Require 的组件——除非先把 Require 它的脚本删掉
- 它只保证"存在"，不保证初始化顺序

```csharp
// 写法一：多个 typeof 写一起（推荐）
[RequireComponent(typeof(A), typeof(B), typeof(C))]

// 写法二：分开写多行
[RequireComponent(typeof(A))]
[RequireComponent(typeof(B))]
[RequireComponent(typeof(C))]
```

**误区**：只在 Editor 里**首次添加**脚本时自动补组件。手动删除被 Require 的组件后，运行时不会自动补回来。

## Inspector 显示类

### [SerializeField]

**一句话**：让 private 字段在 Inspector 里可见可编辑。

```csharp
[SerializeField] private float speed = 5f;
[SerializeField] private GameObject bulletPrefab;
```

- 不用把字段改成 public 就能在 Inspector 调参
- 仍保持封装，外部脚本无法直接访问

### [HideInInspector]

**一句话**：让 public 字段在 Inspector 里隐藏。

```csharp
[HideInInspector] public bool isDead; // 运行时赋值的状态，不需要手动调
```

### [Header]

**一句话**：在 Inspector 里加粗体分隔标题。

```csharp
[Header("Movement")]
[SerializeField] private float walkSpeed = 5f;
[SerializeField] private float runSpeed = 10f;

[Header("Combat")]
[SerializeField] private int maxHP = 100;
```

### [Tooltip]

**一句话**：鼠标悬停在字段上时显示提示文字。

```csharp
[Tooltip("子弹飞行速度，单位 m/s")]
[SerializeField] private float bulletSpeed = 20f;
```

### [Range]

**一句话**：把数值字段变成滑块。

```csharp
[Range(0f, 1f)]
[SerializeField] private float volume = 0.8f;

[Range(1, 100)]
[SerializeField] private int maxEnemies = 10;
```

### [Space]

**一句话**：在字段间添加垂直间距。

```csharp
[SerializeField] private string playerName;
[Space(10)]
[SerializeField] private int level;
```

## ScriptableObject 类

### [CreateAssetMenu]

**一句话**：让 ScriptableObject 类可以通过右键菜单创建资产文件。

```csharp
[CreateAssetMenu(fileName = "NewWeapon", menuName = "Game/Weapon Data")]
public class WeaponData : ScriptableObject
{
    public string weaponName;
    public float damage;
}
```

在 Project 窗口 `右键 → Create → Game → Weapon Data` 即可创建。

## 来自项目的例子

[[项目笔记/2D-Shooter/02-Bootstrap与场景加载|Neon Last Stand]] 的 `ProjectBootstrapper` 同时用了三个 Attribute：

```csharp
[DefaultExecutionOrder(-1000)]
[RequireComponent(typeof(SceneLoadingService), typeof(AudioService), typeof(PoolService))]
public class ProjectBootstrapper : MonoBehaviour
{
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
    static void EnsureDevelopmentBootstrap() { /* 开发时自动补建 */ }
}
```

- `DefaultExecutionOrder(-1000)` → 保证 Awake 最先执行
- `RequireComponent` → 保证三个服务组件不会漏挂
- `RuntimeInitializeOnLoadMethod` → 开发者直接 Play 其他场景时自动补建整套服务

## 相关笔记

- [[生命周期]] — 执行顺序与 RuntimeInitializeOnLoadMethod 详解
- [[ScriptableObject基础]] — CreateAssetMenu 实战
- [[项目笔记/2D-Shooter/02-Bootstrap与场景加载|Bootstrap 与场景加载]] — 项目实战
- [[反射]] — Attribute 靠反射读取；Invoke 动态调用
- [[接SDK与API]] — SDK 启动 Init 常用 RuntimeInitializeOnLoadMethod
