# Singleton 单例模式与 Git

## Git 初始化

- 本地 `git init` → Unity `.gitignore`（排除 Library/Temp/UserSettings 等大缓存目录）→ 首次 commit
- Unity 序列化模式设为 Force Text（`m_SerializationMode: 2`），场景和 prefab 在 git 中可读
- `git remote add origin` + `git branch -M main` + `git push -u origin main`
- GitHub 建空仓库时不勾 README/.gitignore/License，以免和本地冲突

## Singleton 单例模式

### 为什么 Unity 需要 Singleton

Unity 中有大量"全局唯一管理者"的诉求：
- GameManager（游戏状态、分数、关卡切换）
- AudioManager（背景音乐、音效统一管理）
- UIManager（面板开关、弹窗层级）

如果每个需要用到的地方都 `FindObjectOfType<GameManager>()`，性能差且代码耦合。Singleton 保证**全局只有一个实例 + 任意位置直接访问**。

### 两种实现方式

| 方式 | 写法 | 适用场景 |
|------|------|---------|
| **普通 MonoBehaviour Singleton** | Instance = this（Awake 中赋值） | 场景内唯一，不跨场景 |
| **跨场景 DontDestroyOnLoad** | Instance = this + DontDestroyOnLoad | GameManager/AudioManager 等需全局持久 |

### 核心代码骨架

```csharp
public class GameManager : MonoBehaviour
{
    public static GameManager Instance { get; private set; }

    private void Awake()
    {
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject);  // 重复的实例直接销毁
            return;
        }
        Instance = this;
        DontDestroyOnLoad(gameObject);  // 切场景不销毁
    }
}
```

### 关键细节

1. **`Instance != null` 检查**：场景切回来又挂了一个新的 GameManager，旧的还在（DontDestroyOnLoad），新的必须销毁
2. **`Destroy(gameObject)` vs `Destroy(this)`**：前者删整个 GameObject，后者只删脚本组件——必须删 GameObject
3. **`Awake` 里做，不用 `Start`**：Awake 比 Start 更早调用，确保其他脚本在 Start 里访问 Instance 时已经就绪

### `GameManager.Instance.AddScore(10)` 拆解

```csharp
public static GameManager Instance { get; private set; }
```

- `static` — 属性属于**类本身**，不属于任何实例。任何地方写 `GameManager.Instance` 都能拿到它
- `private set` — 外部只能读，只有这个类自己（Awake 里）才能赋值一次

```csharp
public int Score { get; private set; }
```

同样的 `private set` 套路：外部脚本能看到分数，但不能直接 `= 999` 作弊

`GameManager.Instance.AddScore(10)`：找到总管 → 让总管加分 → 总管记下来并打印。后续接 UGUI 时分数 UI 直接从 `GameManager.Instance.Score` 取值。

### 面试常问

- Q: Singleton 有什么缺点？
- A: 全局访问导致模块间耦合强；不利于单元测试（难以 mock）；如果滥用，项目到处是"全局变量"。

- Q: 怎么规避？
- A: 只让"管理者类"用 Singleton（GameManager/AudioManager），不要什么类都单例；或者用依赖注入/Service Locator 替代。

## 相关笔记

- [[生命周期]] — Awake 里实现 Singleton 的原因
- [[UGUI基础]] — GameManager 的 Score 绑定到 UI
- [[UGUI实战-开始菜单]] — SceneManager 场景切换
