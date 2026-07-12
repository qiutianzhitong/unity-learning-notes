# struct vs class 深入

## 一句话区分

**struct 是值类型（拷贝数据），class 是引用类型（拷贝地址）。** 这是所有区别的根源。

## 内存模型

| | struct（值类型） | class（引用类型） |
|---|---|---|
| 数据存哪 | 栈，或内嵌在容器中 | 堆（GC 托管） |
| 变量存什么 | 数据本身 | 指向堆内存的地址 |
| `a = b` 做什么 | 把 b 的所有字段复制到 a | 让 a 指向 b 指向的同一块堆内存 |
| GC 会管吗 | 不会（除非装箱） | 会，每个 new 增加 GC 压力 |

## 验证结果

```
struct 赋值后: p1.Name=张三, p2.Name=李四   ← 改 p2 不影响 p1
class 赋值后: c1.Name=李四, c2.Name=李四    ← 改 c2 同时影响 c1

struct 传入方法后: s.Name=原始              ← 方法内修改不影响原值
class 传入方法后: c.Name=被修改             ← 方法内修改直接影响原对象
struct ref 传入后: s2.Name=被修改(ref)      ← ref 让 struct 也能被修改

List<struct> 100万次: 13ms  vs  List<class>: 29ms   (struct 快 2x)
struct[] 100万次:    6ms   vs  class[]:     56ms    (struct 快 9x!)
```

## 装箱拆箱

```csharp
int num = 42;
object boxed = num;        // 装箱: 值类型 → object，堆上新分配内存，有 GC 开销
int unboxed = (int)boxed;  // 拆箱: object → 值类型，返回副本
```

**陷阱**：拆箱出来的是临时副本，修改它不影响装箱对象：
```csharp
var p = new Point { X = 1 };
object o = p;           // 装箱
((Point)o).X = 999;     // 编译错误 CS0445: 不能修改拆箱结果
// 即使这样写，也改的是副本:
var temp = (Point)o; temp.X = 999;  // o 里的 X 还是 1
```

## 面试判断：什么时候用 struct？

| 场景 | 用 struct | 用 class |
|---|---|---|
| 只有几个字段，很小（<16字节） | ✅ | |
| 创建频率极高（100万+） | ✅ | |
| 需要继承 | | ✅ |
| 需要表示 null | | ✅ |
| 逻辑复杂、方法多 | | ✅ |
| Unity Vector3/Color | ✅（框架已定） | |
| 你的 Player/Enemy | | ✅（需要继承 + 复杂逻辑） |

**一句话标准**：数据容器用 struct，有行为的对象用 class。

> Unity 特例：`Vector3`、`Quaternion`、`Color` 都是 struct — 因为它们小、高频创建（每帧）、不需要继承。

### struct 必须 new 吗

**不必须。** struct 的 `new` 只是初始化字段，和 class 的 `new`（堆分配）完全不同。

```csharp
// struct: 不 new 也能用，字段是默认值
PersonStruct p1;
p1.Name = "张三";   // ✅

// class: 不 new 就炸
PersonClass c1;
c1.Name = "张三";   // ❌ 编译错误: 使用了未赋值的局部变量
```

| | struct 的 new | class 的 new |
|---|---|---|
| 做了什么 | 字段归零 | 堆分配内存 + 初始化 |
| 不 new 能用吗 | ✅ | ❌ |
| 产生 GC 吗 | 否 | 是 |

## Q&A

### Stopwatch.Restart() 是啥

`Restart()` = `Reset()` + `Start()`，即归零后立刻开始计时。

### 字符串里的 `$` 是啥

**字符串插值**（C# 6），`{}` 里的表达式会求值嵌入字符串：

```csharp
Console.WriteLine($"用时: {sw.ElapsedMilliseconds}ms");
// 等价于: Console.WriteLine("用时: " + sw.ElapsedMilliseconds + "ms");
// 等价于: Console.WriteLine(string.Format("用时: {0}ms", sw.ElapsedMilliseconds));
```

## 相关笔记

- [[GC机制与性能]] — struct 不会触发 GC（除非装箱）
- [[泛型]] — List<T> 避免装箱拆箱
- [[继承与多态]] — struct 不能继承
