# LINQ

## 1. 为什么用 LINQ？

不用 LINQ：foreach + if 嵌套，3 行变 10 行。
用 LINQ：**声明式**，告诉编译器"我要什么"而不是"怎么一步步做"。

## 2. 核心操作符

| 操作符 | 作用 | 示例 |
|--------|------|------|
| `Where` | 筛选 | `.Where(e => e.Hp > 60)` |
| `Select` | 投影/转换 | `.Select(e => e.Name)` |
| `OrderBy` | 升序 | `.OrderBy(e => e.Level)` |
| `OrderByDescending` | 降序 | `.OrderByDescending(e => e.Hp)` |
| `FirstOrDefault` | 取第一个，没有则 default | `.FirstOrDefault(e => e.Type == Elite)` |
| `Any` | 是否存在 | `.Any(e => e.Type == Boss)` |
| `Count` | 计数 | `.Count(e => e.Type == Normal)` |
| `ToList` | 立即执行，生成 List | `.ToList()` |

## 3. 延迟执行（面试必问）

**LINQ 查询在创建时不会执行，遍历时才执行。**

```csharp
var query = enemies.Where(e => e.Hp > 100); // 还没查

enemies[0].Hp = 999;  // 更改原数据

// 这时候遍历 query，能看到 Hp=999 的敌人
// 因为查询是"此时此刻"执行的
```

**立即执行的操作**：`ToList()`、`ToArray()`、`Count()`、`First()`、`Any()`
**延迟执行的**：`Where`、`Select`、`OrderBy`

> 记忆技巧：返回新集合/标量的立即执行；返回 `IEnumerable<T>` 的延迟执行。

## 4. 链式调用

```csharp
var result = enemies
    .Where(e => e.Hp > 50)
    .OrderByDescending(e => e.Hp)
    .Select(e => $"{e.Name}(HP:{e.Hp})");
```

执行顺序：筛选 → 排序 → 投影，每条数据依次走完整个管道。

`list.Where(x => x > 5).First()` 只遍历 **1 次** — Where() 不立即执行，只是搭查询管道，First() 开始迭代，拿到第一个满足条件的就停。

## 5. 查询语法 vs 方法语法

```csharp
// 方法语法（推荐，更灵活）
var m = enemies.Where(e => e.Hp > 50).Select(e => e.Name);

// 查询语法（像 SQL，复杂 join 更清晰）
var q = from e in enemies
        where e.Hp > 50
        select e.Name;
```

完全等价，编译成一样的 IL。项目里统一用一种。

## 6. Unity 中的坑

```csharp
// GameObject 的 LINQ 操作会产生 GC！
// 因为 LINQ 内部迭代器是引用类型

// 不推荐（每帧调用会持续 GC Alloc）
var alive = enemies.Where(e => e.Hp > 0);

// 推荐：高频调用时自己用 for/foreach，或用对象池
```

## 课后问答

### 啥时候 ToList()，啥时候 ToArray()？

| | ToList() | ToArray() |
|------|----------|----------|
| 返回类型 | `List<T>` | `T[]` |
| 可增删 | 能 Add/Remove | 不能，长度写死 |
| 内存 | 略大（内部数组有预留空间） | 刚好，不多不少 |
| 性能 | 差不多 | 理论上快一丝丝 |

后面还要增删 → ToList()。只是读 → ToArray()。Unity 里大多用 List<T>，因为运行时集合经常动态改。

### 多字段排序怎么搞？

用 `ThenBy` / `ThenByDescending`：

```csharp
enemies.OrderBy(e => e.Type).ThenByDescending(e => e.Hp);
// 先按类型升序，同类型内按HP降序
```

## 相关笔记

- [[泛型]] — LINQ 大量使用泛型
- [[GC机制与性能]] — LINQ 在 Update 中的 GC 陷阱
- [[委托与事件]] — LINQ 的 lambda 本质是委托
