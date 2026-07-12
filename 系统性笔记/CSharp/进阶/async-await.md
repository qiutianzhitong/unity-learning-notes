# async/await

## 1. 为什么需要异步？

用餐厅类比：

| 模式 | 做法 | 问题 |
|------|------|------|
| **同步** | 服务员站在桌边等客人吃完才去服务下一桌 | 一个线程卡住，其他人干等 |
| **异步** | 服务员点完菜就去服务别的桌，菜好了厨房铃响回来 | 线程不阻塞，先去干别的 |

**代码层面**：
```csharp
// 同步：线程被 Sleep 卡住 3 秒，啥都干不了
void DoAllSync()
{
    DownloadSync("A");  // 1s
    DownloadSync("B");  // 1s
    DownloadSync("C");  // 1s
    // 总共 3s，线程卡住 3s
}

// 异步：3 个任务同时跑，总共 1s
async Task DoAllAsync()
{
    var t1 = DownloadAsync("A");
    var t2 = DownloadAsync("B");
    var t3 = DownloadAsync("C");
    await Task.WhenAll(t1, t2, t3);
    // 总共 ~1s
}
```

**Unity 场景**：主线程卡住 = 游戏画面冻结 = 玩家以为崩了。

## 2. 核心关键字

### `async` — 标记方法
- 加在方法签名上，告诉编译器"这个方法里有 await"
- 返回类型必须是 `Task`（无返回值）或 `Task<T>`（有返回值）或 `void`（仅限事件处理器，别用）

```csharp
async Task DoSomethingAsync() { }        // 无返回值
async Task<string> GetDataAsync() { }    // 返回 string
```

### `await` — 真正干活的
- 作用："等这个 Task 完成，期间把线程释放出去"
- **await 后面的代码 = 回调**，Task 完成后才执行

```csharp
await Task.Delay(1000);          // 等 1 秒，不阻塞线程
var result = await GetDataAsync(); // 等异步操作完成，拿返回值
```

## 3. Task 关键操作

| 操作 | 作用 |
|------|------|
| `Task.Delay(ms)` | 异步等待，不阻塞线程（对比 `Thread.Sleep` 阻塞） |
| `Task.Run(() => ...)` | 把工作丢到线程池 |
| `Task.WhenAll(t1, t2)` | 并发等所有任务完成 |
| `Task.WhenAny(t1, t2)` | 等任意一个任务完成 |

### 异步不需要多核

异步 ≠ 并行：异步解决"等待时不占线程"（单核够），并行解决"计算拆多份同时跑"（需多核）。`await Task.WhenAll(t1, t2, t3)` 是"等它们都完成"，不是"让它们同时执行"。C# async 方法返回热启动 Task——调用即启动。WhenAll 只是同步点（集合点），不是发令枪。

## 4. 死锁陷阱 .Result

```csharp
// ❌ 死锁配方（在 UI 线程/Unity 主线程上必死）
var data = GetDataAsync().Result;   // 阻塞主线程等结果
var data = GetDataAsync().Wait();   // 同上

// ✅ 正确做法
var data = await GetDataAsync();    // 不阻塞
```

**死锁原理**：
1. 主线程调用 `.Result`，阻塞等待 Task 完成
2. Task 内部的 `await` 完成后需要回到主线程继续执行
3. 但主线程被 `.Result` 卡住了 → 互相等 → 死锁

**Unity 里三种解决方案：**
1. **用 await**：`async void Start() { var data = await GetDataAsync(); }`
2. **ConfigureAwait(false)**：纯 C# 后端好用，Unity 里不行（后续还要碰 Unity API）
3. **协程**（Unity 正道）：`yield return request.SendWebRequest()` — 天然主线程，无死锁风险

## 5. 异常处理

和同步代码一模一样写 try-catch：
```csharp
try
{
    await FetchDataAsync();
}
catch (HttpRequestException ex)
{
    // 和同步异常处理完全一样
}
```

## 6. async void vs async Task

| | async Task | async void |
|--|-----------|------------|
| 调用方可 await | ✅ | ❌ |
| 异常可捕获 | ✅ | ❌（炸到全局） |
| Unity 何时用 | 大部分场景 | 事件处理（Button.onClick）、Start() |

## 7. 判断标准

| 场景 | 用哪个 |
|------|--------|
| I/O 操作（网络请求、文件读写、数据库） | `await xxxAsync()` |
| CPU 密集计算（大循环、加密解密） | `Task.Run(() => ...)` |
| 多个 I/O 同时发 | `Task.WhenAll(t1, t2, t3)` |
| 定时等待 | `Task.Delay(ms)` |

**面试一句话总结**：async/await 让你用同步的写法写异步代码，编译器帮你把 await 后面的代码变成回调，线程不阻塞。

## 相关笔记

- [[协程]] — Unity 协程与 async/await 的对比和使用场景
- [[GC机制与性能]] — await 会产生少量分配
- [[委托与事件]] — async void 的事件处理用法
