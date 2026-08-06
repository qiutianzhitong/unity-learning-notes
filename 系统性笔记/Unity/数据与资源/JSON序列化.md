# JSON 序列化

> 把数据存成文本 / 从文本读回来 — 存档、配表、网络消息的基础

## 一、JSON 格式速览

```json
{
    "name": "father",
    "age": 18,
    "sex": true,
    "float": 3.3,
    "array": [1, 2, 3, 4],
    "son": [
        { "name": "son", "age": 18, "sex": true },
        { "name": "daughter", "age": 18, "sex": false }
    ],
    "money": null
}
```

| 符号 | 含义 |
|------|------|
| `{}` 大括号 | 对象 |
| `[]` 中括号 | 数组 |
| `:` 冒号 | 键值对对应 |
| `,` 逗号 | 数据分隔 |
| `""` 双引号 | 键名 / 字符串值 |

## 二、文件读写基础

```csharp
// 写入
File.WriteAllText("Assets/Resources/test.txt", "Hello World");

// 持久化路径（PC/Android/iOS 自动适配）
File.WriteAllText(Application.persistentDataPath + "/save.json", jsonStr);

// 读取
string str = File.ReadAllText(Application.persistentDataPath + "/save.json");
```

`Application.persistentDataPath` 是 Unity 提供的跨平台持久化目录，Windows 上约 `C:\Users\xxx\AppData\LocalLow\<公司>\<项目>`，Android/iOS 也自动对应。**存档、配置文件放这里。**

## 三、JsonUtility（Unity 内置）

### 序列化：对象 → JSON 字符串

```csharp
[System.Serializable]
public class PlayerData
{
    public string name;
    public int age;
    [SerializeField] private float hp;  // 私有字段要加这个才能序列化
}

PlayerData data = new PlayerData();
data.name = "Alice";
data.age = 30;

string json = JsonUtility.ToJson(data);
File.WriteAllText(Application.persistentDataPath + "/save.json", json);
```

### 反序列化：JSON 字符串 → 对象

```csharp
string readJson = File.ReadAllText(Application.persistentDataPath + "/save.json");
PlayerData loadedData = JsonUtility.FromJson<PlayerData>(readJson);

// 旧写法（不常用）
PlayerData loadedData2 = JsonUtility.FromJson(readJson, typeof(PlayerData)) as PlayerData;
```

> JSON 里的字段比类少不会报错，多出来的字段会被忽略。

### 限制和注意事项

| 问题 | 说明 |
|------|------|
| **不支持字典** | Dictionary 直接序列化会失败 |
| 需要 `[Serializable]` | 自定义类必须加 `[System.Serializable]` |
| 私有字段要 `[SerializeField]` | private 字段不会被序列化 |
| **不支持顶层数组** | `FromJson<PlayerData[]>(json)` 会报错，需要包一层类 |
| float 精度 | 0.1 可能变成 0.100000001 |
| null 不准确 | 存储 null 对象会被序列化为默认值数据 |
| **编码必须 UTF-8** | 否则 `ReadAllText` 乱码 |

### 数组/List 的坑

```csharp
// ❌ 不行：JsonUtility 不支持直接序列化数组
string json = JsonUtility.ToJson(myList);
List<Enemy> enemies = JsonUtility.FromJson<List<Enemy>>(json);  // 报错

// ✅ 解决：包一层类
[System.Serializable]
public class EnemyListWrapper
{
    public List<Enemy> enemies;
}

EnemyListWrapper wrapper = new EnemyListWrapper { enemies = myList };
string json = JsonUtility.ToJson(wrapper);
EnemyListWrapper loaded = JsonUtility.FromJson<EnemyListWrapper>(json);
```

## 四、LitJson（第三方库）

GitHub: https://github.com/LitJSON/litjson

导入后需要 `using LitJson;`

### 序列化

```csharp
string json = JsonMapper.ToJson(data);
```

**vs JsonUtility 的区别：**

| | JsonUtility | LitJson |
|---|---|---|
| 需要 `[Serializable]` | ✅ 需要 | ❌ 不需要 |
| 私有变量 | `[SerializeField]` 后支持 | ❌ 不支持 |
| **字典** | ❌ 不支持 | ✅ 支持（键建议用字符串） |
| **null** | 序列化为默认值 | 准确保存 null |
| **顶层数组/List** | ❌ 不支持 | ✅ 直接支持 |
| 依赖 | Unity 内置 | 需额外导入 DLL |
| 无参构造函数 | 不需要 | ✅ **必须有**（否则报错） |

### 反序列化

```csharp
PlayerData readData = JsonMapper.ToObject<PlayerData>(readJson);

// 不转类，直接读某个键的值（不常用）
JsonData data1 = JsonMapper.ToObject(readJson);
Debug.Log(data1["name"]);
```

### LitJson 字典注意

字典的键在 JSON 中会被强制转为字符串。数值型键建议避免，或者全部用字符串型。

## 五、Excel 转 JSON

配置表通常 Excel 编辑，导出 JSON 给游戏用。

- 在线工具：https://www.bejson.com/json/col2json/
- 进阶做法：自己写 Unity Editor 工具自动导出

## 六、二进制存储（补充）

计算机中所有数据本质是 0 和 1。二进制直接存数值比 JSON 文本小得多：

| | JSON | 二进制 |
|---|---|---|
| 数值 255 | `"255"`（3 字节） | `0xFF`（1 字节） |
| 可读性 | ✅ 可读 | ❌ 不可读 |
| 体积 | 大（有格式字符） | 小 |
| 用途 | 存档、配表、网络消息 | 大文件、图片、音频 |

Unity 中二进制读写：

```csharp
// 写入
byte[] bytes = Encoding.UTF8.GetBytes("some data");
File.WriteAllBytes(path, bytes);

// 读取
byte[] loaded = File.ReadAllBytes(path);
```

> JSON 足够应对存档和配表。二进制一般在资源打包（AssetBundle）、自定义文件格式时才用。

## 七、选型速查

| 场景 | 推荐 |
|------|------|
| 项目配置、物品属性 | **ScriptableObject**（工程内，不用序列化） |
| 游戏存档 | **JsonUtility**（内置，轻量） |
| 需要字典 | **LitJson** |
| 网络消息 | **JsonUtility**（不用额外导入） |
| 大量数值数据 | 二进制（体积小） |

## 八、面试速查

| 问题 | 答案 |
|------|------|
| JsonUtility vs LitJson | 内置 vs 第三方；LitJson 支持字典和顶层数组，不需要 [Serializable] |
| 私有字段怎么序列化 | [SerializeField] |
| 字典怎么序列化 | JsonUtility 不支持，用 LitJson 或手动遍历转 List |
| JSON 少了字段会报错吗 | 不会，反序列化时多余字段取默认值 |
| 存档放哪个目录 | Application.persistentDataPath |

## 相关笔记

- [[ScriptableObject基础]] — SO vs JSON 的选型
- [[Singleton单例模式]] — GameManager 里存档读档
- [[场景切换]] — PlayerPrefs 传参给下一个场景
- [[接SDK与API]] — HTTP 请求 body / 响应 JSON 实战
