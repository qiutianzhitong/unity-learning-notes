# GC 机制与性能

> Unity 面试必考题："Update 里写 `string +=` 会怎样？"本质是在问 GC。

## 一、GC 是什么、什么时候触发

Unity 用 **Boehm GC**（非分代，简单粗暴）。当堆内存分配达到阈值，自动触发——**扫描所有对象，标记没引用的，回收**。

**为什么面试官关心？** 因为 GC 发生在主线程，扫描时整个游戏卡住。手机上可能一卡 50-100ms，玩家感觉就是"掉帧"。

> **一句话：GC 不是因为内存不够，而是因为你分配了太多临时垃圾。**

## 二、五条 Update 铁律

### 1. string 拼接 → StringBuilder

```
string += 50000次: 71ms
StringBuilder Append 50000次: 0ms
```

原理：`string` 是不可变类型，每次 `+=` 都是 `new string`，老 string 变垃圾。

### 2. GetComponent → Awake 缓存

```csharp
// ❌ 每帧遍历组件列表，产生分配
void Update() { var rb = GetComponent<Rigidbody>(); rb.AddForce(...); }

// ✅ Awake 里缓存
Rigidbody _rb;
void Awake() { _rb = GetComponent<Rigidbody>(); }
```

### 3. WaitForSeconds → 字段缓存

```csharp
// ❌ 每次 StartCoroutine 都 new
yield return new WaitForSeconds(1f);

// ✅ 存字段复用
WaitForSeconds _wait1s = new WaitForSeconds(1f);
yield return _wait1s;
```

### 4. LINQ → 不进 Update

```
循环内 LINQ FirstOrDefault (5000次): 3ms
循环内 foreach (5000次): 0ms
```

LINQ 的 lambda 产生闭包对象 + 迭代器分配。热路径用 foreach。

### 5. 禁用装箱

```csharp
// ❌ 装箱：int score = 100; string.Format("分数：{0}", score);
// ✅ 不装箱：$"分数：{score}"  // 编译期处理
```

## 三、其他常见 GC 陷阱

| 陷阱 | 为什么 | 做法 |
|------|--------|------|
| `foreach` 在旧 Unity | 旧版 Mono 产生迭代器装箱 | Unity 5.5+ 已修复，但面试还会考 |
| 协程 `StartCoroutine("Name")` | 字符串参数版反射查找 | 用 `StartCoroutine(IEnumerator)` |
| `new` 数组/List 每帧返回 | 每次 new 都分配 | 方法返回已缓存的数组，或传 ref 参数 |
| 闭包陷阱 | `() => someVar` 生成匿名类 | 热路径避用 lambda |

## 四、怎么排查

Unity Profiler → Memory 模块 → 看 **GC Alloc** 列。哪行分配内存一目了然。

也可以在代码里临时加：

```csharp
long before = GC.GetTotalMemory(false);
// ... 可疑代码 ...
long after = GC.GetTotalMemory(false);
Debug.Log($"分配了 {after - before} 字节");
```

## 五、面试速查

| 问题 | 答案 |
|------|------|
| Update 里 string += 会怎样？ | 每次产生新 string，触发 GC，卡帧 |
| 怎么解决？ | StringBuilder 只在需要结果时 ToString |
| GetComponent 为什么不能放 Update？ | 每次遍历组件列表，还有少量内存分配 |
| WaitForSeconds 怎么避免 GC？ | 缓存到字段，不要在 yield return 里 new |
| 用完的对象怎么办？ | 用对象池：不 Destroy，SetActive(false) 回收 |

## 六、闭包详解

**闭包 = 函数 + 它引用的外部变量，编译器把变量抓进来打包成一个对象。**

```csharp
int score = 100;
btn.onClick.AddListener(() => Debug.Log(score));
// 编译器生成匿名类 { int score; void Method() { Debug.Log(score); } }
// 然后 new 一个实例
```

入参和返回值不影响"要不要 new 闭包"。只看有没有抓外部变量：
- 没抓 → 静态方法，零分配
- 抓了 → 生成匿名类 + new

## 相关笔记

- [[struct vs class]] — 减少 class 实例化 = 减少 GC 压力
- [[生命周期]] — GetComponent 在 Awake 缓存
- [[协程]] — WaitForSeconds 缓存、对象池
- [[LINQ]] — LINQ 不进 Update 热路径
- [[委托与事件]] — 闭包和 lambda 的 GC 影响
