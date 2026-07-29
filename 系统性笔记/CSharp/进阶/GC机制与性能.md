# GC 机制与热路径性能

> 先区分 **CPU 查询成本** 与 **托管堆分配**，再用 Profiler 找证据。`Update` 里出现某个 API，并不自动等于它会产生 GC。

## 一、GC 是什么、什么时候触发

Unity 2022.3 使用 **Boehm-Demers-Weiser GC**，属于非分代、非压缩式垃圾回收器；可启用增量 GC，把部分工作拆到多帧，但仍应控制持续的临时分配。

**为什么面试官关心？** GC 工作会占用主线程时间，集中回收可能形成帧尖峰。具体耗时取决于平台、堆规模、存活对象和增量 GC 设置，不能用固定毫秒数代替实测。

> **一句话：GC 不是因为内存不够，而是因为你分配了太多临时垃圾。**

## 二、五项热路径检查

### 1. string 拼接 → StringBuilder

`string` 是不可变类型；循环累加会反复创建新字符串。大量拼接时用 `StringBuilder`，但仍要在目标设备上测量，不能把某次本机基准写成通用结论。

### 2. GetComponent → Awake 缓存

```csharp
// ❌ 每帧重复查询组件，增加 CPU 成本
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

### 4. LINQ → 进入热路径前先测量

部分 LINQ 操作会创建枚举器、结果集合或捕获变量的闭包；是否分配取决于具体操作与写法。高频热路径通常优先显式循环，并用 Profiler 验证，而不是依赖固定的毫秒对比。

### 5. 禁用装箱

```csharp
// 两种写法都会创建结果字符串；具体是否装箱取决于 API、运行时和编译结果
int score = 100;
string a = string.Format("分数：{0}", score);
string b = $"分数：{score}";
```

字符串插值不是“编译期零分配”。如果这段逻辑每帧刷新 UI，应降低刷新频率、只在值变化时更新，并以目标 Unity/IL2CPP 配置的 Profiler 结果为准。

## 三、其他常见 GC 陷阱

| 陷阱 | 为什么 | 做法 |
|------|--------|------|
| `foreach` 在旧 Unity | 旧版 Mono 产生迭代器装箱 | Unity 5.5+ 已修复，但面试还会考 |
| 协程 `StartCoroutine("Name")` | 字符串参数版反射查找 | 用 `StartCoroutine(IEnumerator)` |
| `new` 数组/List 每帧返回 | 每次 new 都分配 | 方法返回已缓存的数组，或传 ref 参数 |
| 闭包陷阱 | `() => someVar` 生成匿名类 | 热路径避用 lambda |

## 四、怎么排查

Unity Profiler → **CPU Usage** 模块查看 `GC Alloc`，再打开 Timeline/Hierarchy 定位具体调用；Memory Profiler 更适合分析快照、持有关系和长期内存。Editor 本身也会引入开销，关键结论应在 Development Build + Autoconnect Profiler 下复核。

## 五、面试速查

| 问题 | 答案 |
|------|------|
| Update 里 string += 会怎样？ | 循环拼接会反复创建字符串并增加 GC 压力；是否造成可见卡顿要看频率、规模和 Profiler |
| 怎么解决？ | StringBuilder 只在需要结果时 ToString |
| GetComponent 为什么常缓存？ | 主要是避免每帧重复查询的 CPU 成本；不要在没有证据时断言它必然产生 GC |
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

入参和返回值不决定“要不要创建闭包”，关键是 lambda 是否捕获外部状态：

- 不捕获 → 不需要闭包对象，但委托实例是否被缓存仍取决于编译器、运行时和写法。
- 捕获 → 通常生成保存外部状态的闭包对象；在高频路径中需要特别留意。

## 相关笔记

- [[struct-vs-class]] — 减少 class 实例化 = 减少 GC 压力
- [[生命周期]] — GetComponent 在 Awake 缓存
- [[协程]] — WaitForSeconds 缓存、对象池
- [[LINQ]] — LINQ 不进 Update 热路径
- [[委托与事件]] — 闭包和 lambda 的 GC 影响
- [Unity 2022.3：垃圾回收最佳实践](https://docs.unity3d.com/cn/2022.3/Manual/performance-garbage-collection-best-practices.html)
