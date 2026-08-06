# 接 SDK 与 API

> 把第三方 SDK 或后端 HTTP 接口接到 Unity 项目里——登录、排行榜、广告、分析、配置拉取的通用流程

## 一、两条路线先分清

| 路线 | 是什么 | 典型场景 |
|------|--------|----------|
| **接 HTTP API** | 自己用 `UnityWebRequest` / `HttpClient` 调 REST 接口 | 自研后端、排行榜、账号、配置下发 |
| **接第三方 SDK** | 导入厂商提供的 Unity 包 / DLL / Plugin，调他们的 C# API | 微信/Steam、广告（AdMob）、分析（Firebase）、支付 |

一句话：**API 是“协议 + 请求”；SDK 是“别人写好的封装包”。** 很多 SDK 内部也是帮你调 API。

```mermaid
flowchart LR
  A[游戏逻辑] --> B{怎么接}
  B -->|自研后端| C[UnityWebRequest + JSON]
  B -->|厂商能力| D[导入 SDK 包]
  D --> E[初始化 SDK]
  E --> F[调 SDK 公开 API]
  C --> G[鉴权 / 超时 / 重试]
  F --> G
```

## 二、接 HTTP API（最常用）

### 1. 选型

| 方式 | 何时用 |
|------|--------|
| **UnityWebRequest** | Unity 主推，跨平台稳，协程友好 |
| **HttpClient** | 纯 C# / 后台线程友好；注意 IL2CPP、证书、主线程回调 |
| 第三方（BestHTTP 等） | 要连接池、WebSocket、复杂重试策略时再考虑 |

新手默认：**UnityWebRequest + JsonUtility/LitJson + 协程或 async**。

### 2. GET 请求（拉数据）

```csharp
using System.Collections;
using UnityEngine;
using UnityEngine.Networking;

public class ApiClient : MonoBehaviour
{
    const string BaseUrl = "https://api.example.com";

    public IEnumerator GetPlayer(string playerId)
    {
        string url = $"{BaseUrl}/players/{playerId}";
        using (UnityWebRequest req = UnityWebRequest.Get(url))
        {
            req.timeout = 10; // 秒
            req.SetRequestHeader("Accept", "application/json");
            // 有 Token 时：
            // req.SetRequestHeader("Authorization", "Bearer " + token);

            yield return req.SendWebRequest();

            if (req.result != UnityWebRequest.Result.Success)
            {
                Debug.LogError($"GET 失败: {req.responseCode} {req.error}");
                yield break;
            }

            string json = req.downloadHandler.text;
            PlayerDto data = JsonUtility.FromJson<PlayerDto>(json);
            Debug.Log($"name={data.name}, score={data.score}");
        }
    }
}

[System.Serializable]
public class PlayerDto
{
    public string name;
    public int score;
}
```

### 3. POST 请求（提交 JSON）

```csharp
public IEnumerator Login(string user, string password)
{
    var body = new LoginRequest { username = user, password = password };
    string json = JsonUtility.ToJson(body);
    byte[] raw = System.Text.Encoding.UTF8.GetBytes(json);

    using (UnityWebRequest req = new UnityWebRequest($"{BaseUrl}/auth/login", "POST"))
    {
        req.uploadHandler = new UploadHandlerRaw(raw);
        req.downloadHandler = new DownloadHandlerBuffer();
        req.SetRequestHeader("Content-Type", "application/json");
        req.timeout = 10;

        yield return req.SendWebRequest();

        if (req.result != UnityWebRequest.Result.Success)
        {
            Debug.LogError($"登录失败: {req.responseCode} {req.error}");
            yield break;
        }

        LoginResponse resp = JsonUtility.FromJson<LoginResponse>(req.downloadHandler.text);
        PlayerPrefs.SetString("token", resp.token); // 示例：仅演示，正式项目注意安全存储
    }
}

[System.Serializable]
public class LoginRequest
{
    public string username;
    public string password;
}

[System.Serializable]
public class LoginResponse
{
    public string token;
    public int expiresIn;
}
```

### 4. async/await 写法（Unity 2021+ 更自然）

```csharp
using System.Threading.Tasks;
using UnityEngine.Networking;

public static async Task<string> GetJsonAsync(string url, string bearerToken = null)
{
    using (UnityWebRequest req = UnityWebRequest.Get(url))
    {
        req.timeout = 10;
        if (!string.IsNullOrEmpty(bearerToken))
            req.SetRequestHeader("Authorization", "Bearer " + bearerToken);

        var op = req.SendWebRequest();
        while (!op.isDone)
            await Task.Yield(); // 回到下一帧，不阻塞主线程

        if (req.result != UnityWebRequest.Result.Success)
            throw new System.Exception($"{req.responseCode} {req.error}");

        return req.downloadHandler.text;
    }
}
```

> 细节与死锁坑见 [[async-await]]。网络回调里改 UI / 改场景物体必须回主线程。

### 5. 工程化清单（接真实后端必做）

| 项 | 做法 |
|----|------|
| **BaseUrl 可配置** | ScriptableObject 或 `Application.isEditor` 切 dev/prod |
| **超时** | `req.timeout`，UI 给“重试” |
| **HTTP 状态码** | 区分 401（重新登录）、404、5xx（稍后重试） |
| **鉴权** | Header 里带 `Authorization: Bearer <token>` |
| **JSON 契约** | 字段名与后端一致；顶层数组用 wrapper，见 [[JSON序列化]] |
| **取消** | 场景销毁时 `req.Abort()`，避免回调打到已销毁对象 |
| **日志** | 开发打 URL + code；**禁止**打完整 Token / 密码 |
| **HTTPS** | 正式环境强制 https；自签证书仅调试用且勿进包 |
| **重试** | 仅对幂等 GET / 明确可重试的 5xx；POST 登录勿盲目连点 |

### 6. 最小封装示例

```csharp
public static class Http
{
    public static IEnumerator PostJson(string url, string json, System.Action<string> onOk, System.Action<string> onFail)
    {
        byte[] raw = System.Text.Encoding.UTF8.GetBytes(json);
        using (var req = new UnityWebRequest(url, "POST"))
        {
            req.uploadHandler = new UploadHandlerRaw(raw);
            req.downloadHandler = new DownloadHandlerBuffer();
            req.SetRequestHeader("Content-Type", "application/json");
            req.timeout = 10;
            yield return req.SendWebRequest();

            if (req.result == UnityWebRequest.Result.Success)
                onOk?.Invoke(req.downloadHandler.text);
            else
                onFail?.Invoke($"{req.responseCode}:{req.error}");
        }
    }
}
```

## 三、接第三方 SDK（通用教程）

不同厂商文档不同，**步骤模板几乎一样**：

### 步骤总览

1. **读官方 Unity 接入文档**（版本、最低 Unity、IL2CPP/ARM64 要求）
2. **导入包**
   - Package Manager：`manifest.json` / Git URL / tarball
   - 或 `.unitypackage`
   - 或 `Plugins/` 下 DLL + Android AAR / iOS `.framework`
3. **平台开关**：Player Settings 里开 Internet、相应平台能力（如 Android 网络权限）
4. **初始化**：通常在启动最早阶段调一次 `XxxSdk.Init(appId, options)`
5. **业务调用**：登录 / 支付 / 展示广告等，一律走 SDK 公开 C# API
6. **回调处理**：成功/失败/取消；切场景时解绑事件，防泄漏
7. **出包验证**：真机 + IL2CPP + 对应架构；看 Logcat / Xcode 日志

### 初始化放哪

| 位置 | 适合 |
|------|------|
| `RuntimeInitializeOnLoadMethod(BeforeSceneLoad)` | 全局分析、崩溃上报 |
| Bootstrapper `Awake`（`DefaultExecutionOrder` 很早） | 依赖场景服务、要挂组件 |
| 首次用到时懒加载 | 可选 SDK、减小启动耗时 |

```csharp
// 伪代码：所有 SDK 都长这样
public static class AnalyticsBootstrap
{
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
    static void Init()
    {
        // XxxAnalytics.Init(appId);
        // XxxAnalytics.SetUserId(...);
    }
}
```

### asmdef 与依赖隔离

- 业务程序集 **不要** 直接引用一堆第三方程序集时，可用 **接口 + 适配器** 包一层
- 可选 SDK（编辑器没有、某些渠道没有）可用 **反射调用** 或 条件编译，避免硬引用导致编译失败

```csharp
// 可选 SDK：编译期没有类型时，用反射调（初始化阶段做一次，缓存 MethodInfo）
// 详见 [[反射]]
Type t = System.Type.GetType("Vendor.Sdk.Api, Vendor.Sdk");
if (t != null)
{
    var init = t.GetMethod("Init", System.Reflection.BindingFlags.Public | System.Reflection.BindingFlags.Static);
    init?.Invoke(null, new object[] { "app_id_xxx" });
}
else
{
    Debug.LogWarning("Vendor SDK 未导入，跳过初始化");
}
```

> 反射慢、难重构，**只适合可选依赖 / 插件边界**。主路径能直接引用就直接引用。

### Android / iOS 额外注意

| 平台 | 常见坑 |
|------|--------|
| Android | `AndroidManifest` 权限与 activity；minSdk；Gradle 冲突；Proguard/R8 把 SDK 类裁掉 |
| iOS | 能力开关、Info.plist 隐私描述、Bitcode 已过时但仍见旧文档、签名与 ATT 弹窗 |
| 双端 | 用 `#if UNITY_ANDROID` / `UNITY_IOS` 包平台代码；逻辑层只依赖自己的接口 |

### 渠道 / 多 SDK 建议结构

```
Game.Core          → 只依赖 IAccount / IAds / IAnalytics 接口
Game.Platform.Dev  → 编辑器假实现（立刻成功、假 token）
Game.Platform.Official → 正式 SDK 适配器
```

切换渠道 = 换实现程序集，不改玩法代码。

## 四、端到端小教程：拉排行榜

**后端约定**（示例）：

```http
GET /v1/leaderboard?limit=10
Authorization: Bearer <token>
→ { "items": [ { "name": "A", "score": 100 }, ... ] }
```

```csharp
[System.Serializable]
public class LeaderboardResponse
{
    public LeaderboardItem[] items;
}

[System.Serializable]
public class LeaderboardItem
{
    public string name;
    public int score;
}

public IEnumerator FetchTop10()
{
    string token = PlayerPrefs.GetString("token", "");
    string url = "https://api.example.com/v1/leaderboard?limit=10";

    using (UnityWebRequest req = UnityWebRequest.Get(url))
    {
        req.timeout = 10;
        if (!string.IsNullOrEmpty(token))
            req.SetRequestHeader("Authorization", "Bearer " + token);

        yield return req.SendWebRequest();

        if (req.result != UnityWebRequest.Result.Success)
        {
            Debug.LogError(req.error);
            yield break;
        }

        // JsonUtility 支持对象里的数组字段
        var data = JsonUtility.FromJson<LeaderboardResponse>(req.downloadHandler.text);
        foreach (var item in data.items)
            Debug.Log($"{item.name}: {item.score}");
    }
}
```

## 五、调试与验证

| 步骤 | 做什么 |
|------|--------|
| 1. 用 Postman / curl 先调通接口 | 排除后端问题 |
| 2. Editor 打 `responseCode` + body 前 200 字 | 确认 JSON 字段名 |
| 3. 断网 / 超时各测一次 | UI 是否可恢复 |
| 4. IL2CPP 真机包 | 证书、ATS、明文 HTTP 是否被拦 |
| 5. SDK | 看官方 sample scene；开厂商 debug log |

```bash
# 本机先验证 API（示例）
curl -s -H "Authorization: Bearer TOKEN" "https://api.example.com/v1/leaderboard?limit=10"
```

## 六、安全与合规（最低线）

- 密钥、AppSecret **不要** 写死在客户端再指望保密；能放服务端就放服务端
- 客户端 Token 当“门票”而不是“万能钥匙”；敏感操作服务端再鉴权
- 日志、崩溃上报里脱敏
- 隐私政策 / 权限申请与 SDK 实际采集一致（尤其分析、广告 SDK）

## 七、面试速查

| 问题 | 答案 |
|------|------|
| Unity 怎么调 REST | `UnityWebRequest` + JSON 序列化 |
| GET/POST 区别 | GET 拉资源；POST 带 body 提交，注意幂等与连点 |
| 怎么带登录态 | Header `Authorization: Bearer ...` |
| SDK 接入通用步骤 | 导包 → 权限/平台设置 → Init → 调 API → 真机验证 |
| 可选 SDK 不想硬引用 | 接口隔离，或初始化时反射 + 缓存 MethodInfo |
| 和 JsonUtility 关系 | 网络 body 常用 JSON，见 [[JSON序列化]] |
| 为啥不用 Update 轮询 HTTP | 用协程/`await` 等完成；轮询要退避，别每帧请求 |

## 相关笔记

- [[JSON序列化]] — 请求/响应 body 序列化与顶层数组坑
- [[async-await]] — 异步请求与主线程回调
- [[协程]] — `yield return UnityWebRequest.SendWebRequest()`
- [[反射]] — 可选 SDK 的反射调用与 MethodInfo 缓存
- [[常用Attribute速查]] — 启动期 Init 可用 RuntimeInitializeOnLoadMethod
- [[AssemblyDefinition]] — 平台适配器与程序集隔离
- [[PlayerPrefs与存档]] — Token 等本地存储的边界（正式项目评估安全方案）
