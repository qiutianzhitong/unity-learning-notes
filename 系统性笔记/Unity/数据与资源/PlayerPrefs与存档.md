---
tags:
  - Unity
  - persistence
  - save-system
---

# PlayerPrefs 与存档

> **一句话**：PlayerPrefs 是存"设置"的（音量、分辨率、进度小数），存档是存"游戏进度"的（世界状态），后者要上 JSON 文件，别把两种东西混在一个方案里。

## PlayerPrefs 基础

```csharp
// 写入
PlayerPrefs.SetInt("level", 3);
PlayerPrefs.SetString("playerName", "Neon");
PlayerPrefs.SetFloat("volume", 0.8f);
PlayerPrefs.Save(); // 立即落盘，默认在合适时机自动保存

// 读取
int level = PlayerPrefs.GetInt("level", 0);        // 第二个参数是默认值
string name = PlayerPrefs.GetString("playerName", "");
float vol = PlayerPrefs.GetFloat("volume", 1f);

// 删除
PlayerPrefs.DeleteKey("level");
PlayerPrefs.DeleteAll();
```

只有三种类型：`int` / `float` / `string`。存复杂数据必须自己序列化（JSON 字符串再塞进去，不建议）。

## PlayerPrefs 的边界

| 问题 | 说明 |
|------|------|
| 只适合小数据 | 平台实现里本质是键值表（注册表/plist/XML），数据量大必崩 |
| 存不了对象 | 要自己拼 JSON 字符串，绕一圈不如直接写文件 |
| 写入时机不可控 | 崩溃/杀进程可能丢最近修改，关键数据要显式 `Save()` |
| 平台行为不同 | 各平台存储位置不同；`DeleteAll` 会清掉**该应用所有**键 |
| 不适合加密 | 明文存储，作弊/修改门槛低 |

**什么时候用 PlayerPrefs**：音量、画质、语言、分辨率、上次选择的存档槽——"设置类"数据。

## 存档的正确姿势：JSON 文件

```csharp
[System.Serializable]
public class SaveData
{
    public int playerLevel;
    public int runCount;
    public List<string> unlockedWeapons = new List<string>();
    public string saveVersion = "1";
}

public static class SaveSystem
{
    private static string Path() => System.IO.Path.Combine(Application.persistentDataPath, "save.json");

    public static void Save(SaveData data)
    {
        string json = JsonUtility.ToJson(data, true);
        System.IO.File.WriteAllText(Path(), json);
    }

    public static SaveData Load()
    {
        if (!System.IO.File.Exists(Path())) return new SaveData();
        string json = System.IO.File.ReadAllText(Path());
        return JsonUtility.FromJson<SaveData>(json);
    }
}
```

要点：

- **持久目录用 `Application.persistentDataPath`**，不要写相对路径或临时目录；
- 保存用临时文件 + 原子替换（先写 `.tmp`，成功后改名覆盖），防止写一半断电损坏；
- 数据类里带 `saveVersion` 字段，加载时做**版本迁移**（V1 → V2 的字段变化逻辑），而不是直接崩溃；
- 加载失败（文件损坏/非法 JSON）要有默认值兜底，不能闪退。

## 存档 vs PlayerPrefs 选型表

| 场景 | 用什么 | 为什么 |
|------|--------|--------|
| 音量/画质/语言设置 | PlayerPrefs | 简单键值，无需结构 |
| 关卡进度/世界状态 | JSON 文件（persistentDataPath） | 结构化、可版本迁移、可加密 |
| 网络存档 | 服务端存储 | 本地只是缓存 |
| 大对象缓存 | Addressables/文件分块 | 不适合单文件 JSON |

## 常见误区

1. **把整个游戏状态塞 PlayerPrefs** — 键值表扛不住，且无法迁移版本；
2. **存档中途崩溃损坏** — 先写 .tmp 再替换，或保留 .bak 备份；
3. **不做版本字段** — 加一个字段后旧档直接反序列化失败；
4. **存了不校验** — 手改存档作弊很常见，加载后做一次数值合理性检查（[[项目笔记/2D-Shooter/13-测试、构建、Profiler与证据边界|Neon Last Stand]] 的 V1→V2 迁移测试就是反例驱动的）。

## 相关笔记

- [[JSON序列化]] — JsonUtility / LitJson 的选型与限制
- [[项目笔记/2D-Shooter/10-存档、音频与跨场景服务|Neon Last Stand：存档服务]] — 跨场景存档服务的实战设计
- [[Addressables与AssetBundle]] — 远程配置更新与存档的关系
- [[GC机制与性能]] — 序列化在 Update 高频路径上的代价
