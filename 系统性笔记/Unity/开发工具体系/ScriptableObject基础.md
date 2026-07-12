# ScriptableObject 基础

> 数据容器，不用挂 GameObject，存到 .asset 文件里，运行时和编辑器都能读写

## 一、是什么

ScriptableObject = 轻量级数据类。不像 MonoBehaviour 必须挂 GameObject 上，它以 `.asset` 文件存在项目里。

```csharp
using UnityEngine;

[CreateAssetMenu(fileName = "NewItem", menuName = "Game/Item")]
public class ItemData : ScriptableObject
{
    public string itemName;
    public Sprite icon;
    public int price;
    public string description;
}
```

保存后，右键 Project 窗口 → Create → Game → Item，创建一个 `.asset` 配置。

### CreateAssetMenu 参数

```csharp
[CreateAssetMenu(
    fileName = "NewPlayerStats",          // 新建文件默认名
    menuName = "Game/Player/Stats",       // Create 菜单中的路径
    order = 1                             // 菜单排序（越小越靠上）
)]
```

| 参数 | 含义 |
|------|------|
| fileName | 创建新 .asset 时的默认文件名 |
| menuName | 在 Assets → Create 菜单中显示的层级路径 |
| order | 菜单项排序，不写默认最后 |

## 二、和 MonoBehaviour 的区别

| | MonoBehaviour | ScriptableObject |
|---|---|---|
| 挂在哪 | 必须在 GameObject 上 | 独立 .asset 文件 |
| Awake/Start | 有 | 没有（但可手动 Init） |
| Update | 有 | 没有 |
| OnEnable/OnDisable | 有 | 有 |
| 生命周期 | 完整 | 极简 |
| 用途 | 行为逻辑 | 数据容器 |

## 三、典型用途

### 1. 物品/装备配置

```csharp
[CreateAssetMenu]
public class WeaponData : ScriptableObject
{
    public string weaponName;
    public int damage;
    public float attackSpeed;
    public GameObject prefab;      // 武器的 3D 模型
    public AudioClip attackSound;
}
```

策划在 Inspector 里填数据，不用动代码。

### 2. 敌人属性表

```csharp
[CreateAssetMenu]
public class EnemyStats : ScriptableObject
{
    public string enemyName;
    public int maxHP;
    public float moveSpeed;
    public int expReward;
    public GameObject modelPrefab;
}
```

不同敌人 = 不同 `.asset` 文件，一张表一种怪。

### 3. 关卡数据

```csharp
[CreateAssetMenu]
public class LevelConfig : ScriptableObject
{
    public string levelName;
    public int enemyCount;
    public float timeLimit;
    public string nextLevelSceneName;
}
```

### 4. 全局事件通道

```csharp
[CreateAssetMenu]
public class GameEvent : ScriptableObject
{
    private List<UnityAction> listeners = new List<UnityAction>();

    public void Raise()
    {
        foreach (var listener in listeners)
            listener.Invoke();
    }

    public void AddListener(UnityAction action) => listeners.Add(action);
    public void RemoveListener(UnityAction action) => listeners.Remove(action);
}
```

不依赖 GameObject，纯数据驱动的发布订阅。两个 prefab 之间通信不需要 FindObjectOfType。

## 四、内存秘密：引用共享

MonoBehaviour 的 `public WeaponData weaponData` 字段：100 个 Enemy prefab 引用同一个 `SwordData.asset`，**内存里只有一份**。

```
Enemy_1 ─┐
Enemy_2 ─┤
Enemy_3 ─┼─→ SwordData.asset (仅在内存中占用一份)
...      ─┤
Enemy_100┘
```

vs 如果把属性写死每个 prefab：100 个 Enemy 各存一份字符串 `"Sword"` `100` `2.5f` = 100 份独立数据。

> 这就是 ScriptableObject 的核心优势——数据集中管理，引用共享。

## 五、运行时修改的坑

**ScriptableObject 在编辑器运行期间的修改会被持久化！**

```csharp
// ❌ 危险：跑一下把配置改了
weaponData.damage = 999;  // 这个值会被写入 .asset 文件
```

解决方案：运行时用 Instantiate 克隆一份副本：

```csharp
WeaponData runtimeCopy = Instantiate(originalWeaponData);
runtimeCopy.damage = 999;  // 只改副本，不影响原文件
```

或者用 `[NonSerialized]` 标记运行时字段：

```csharp
[System.NonSerialized] public int currentHP;  // 运行时数据，不存盘
public int maxHP;  // 配置数据，存盘
```

## 六、非持久化 ScriptableObject

不用 .asset 文件，纯代码创建，运行时用，退出就没了：

```csharp
// 不关联 .asset 文件，只在内存中存在
PlayerStats stats = ScriptableObject.CreateInstance<PlayerStats>();
stats.maxHP = 100;
```

> 注意：这样创建的实例，字段默认值**不受脚本里赋的值影响**（与 new 普通 class 不同），全是 C# 默认值（int=0, float=0f, 引用=null）。

**用途**：运行时临时数据、不需要存盘的数据包装。

### JSON + ScriptableObject

可以用 JSON 持久化 SO 的数据，但**不推荐**——JSON 不能存 Unity 资源引用（Sprite/AudioClip），拿回来还是得重新绑定。

```csharp
// 不推荐的混用
string json = JsonUtility.ToJson(soInstance);
File.WriteAllText(path, json);

// 反序列化回来资源引用全丢，只剩数值字段
```

> 纯数值用 JSON，要拖资源引用用 ScriptableObject。不要混着用。

## 七、JSON/XML 对比

| | ScriptableObject | JSON |
|---|---|---|
| 编辑器可视化 | Inspector 直接编辑 | 要写编辑器工具 |
| 引用 Unity 资源 | Sprite/AudioClip/GameObject 直接拖 | 要靠路径字符串加载 |
| 热更新 | 不支持 | 支持 |
| 引用共享 | 自动 | 手动 |
| 性能 | 快（C++ 序列化） | 慢（字符串解析） |

> **选择标准**：不需要热更的配置 → ScriptableObject。需要热更的配置 → JSON 或 AssetBundle。

## 八、代码查找 ScriptableObject

```csharp
// 方式一：拖到 Inspector
public ItemData swordData;

// 方式二：代码加载
ItemData data = Resources.Load<ItemData>("Items/SwordData");

// 方式三：Addressables
ItemData data = await Addressables.LoadAssetAsync<ItemData>("SwordData").Task;
```

## 九、面试速查

| 问题 | 答案 |
|------|------|
| ScriptableObject 是什么 | 轻量级数据容器，.asset 文件独立于 GameObject |
| 和 MonoBehaviour 区别 | 不挂场景里，没有 Update，纯数据 |
| 为什么用它不用 JSON | Inspector 可视化，拖引用，引用共享省内存 |
| 运行时改值有什么坑 | 会持久化到 .asset，要 Instantiate 副本 |
| 典型用途 | 物品配置、敌人属性、关卡数据、全局事件通道 |

## 相关笔记

- [[接口与抽象类]] — ScriptableObject 配合接口实现多类型物品
- [[Singleton单例模式与Git]] — SO 做事件通道，替代 Singleton 部分职责
