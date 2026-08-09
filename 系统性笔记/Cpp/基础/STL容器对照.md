# STL 容器对照

> **一句话**：把 STL 想成 C# 集合的 C++ 版——`vector`≈`List`，`unordered_map`≈`Dictionary`，选容器看「中间插删 / 随机访问 / 按键查」哪件事最频繁。

## 速查表

| STL | 近似 C# | 底层直觉 | 典型复杂度 |
|-----|---------|----------|------------|
| `std::vector<T>` | `List<T>` | 动态数组 | 尾插摊还 O(1)，中间 O(n)，下标 O(1) |
| `std::array<T,N>` | 固定 `T[]` | 栈上定长 | 全 O(1) 访问 |
| `std::deque<T>` | 较少直接对应 | 分块数组 | 头尾插 O(1) |
| `std::list<T>` | `LinkedList<T>` | 双向链表 | 已知位置插删 O(1)，随机访问无 |
| `std::map<K,V>` | 有序字典 | 红黑树 | 查插删 O(log n)，有序 |
| `std::unordered_map<K,V>` | `Dictionary<K,V>` | 哈希表 | 平均 O(1) |
| `std::set<T>` | 有序 `SortedSet` | 红黑树 | O(log n) |
| `std::unordered_set<T>` | `HashSet<T>` | 哈希 | 平均 O(1) |
| `std::string` | `string`（但可变） | 动态字符序列 | 类似 vector\<char\> |
| `std::queue` / `stack` | `Queue` / `Stack` | 适配器 | 两端/顶操作 O(1) |

游戏客户端高频：**vector、unordered_map、string**。`list` 很少是第一选择。

## vector 要点

```cpp
std::vector<int> v;
v.push_back(1);
v.emplace_back(2);     // 原地构造，类对象时更优
v[0] = 10;             // 不检查边界
v.at(0);               // 越界抛异常
v.size(); v.capacity();
v.reserve(100);        // 预分配，减少扩容拷贝/移动
```

| 点 | 说明 |
|----|------|
| 扩容 | 容量不够时分配更大块并搬迁元素 |
| 迭代器失效 | 扩容、中间 insert/erase 后旧迭代器/指针/引用可能失效 |
| 对照 C# | `List` 也扩容；C# 里拿元素引用较少，失效感弱 |

**面试句**：热路径先 `reserve`；不要在遍历时无脑 `push_back` 却假设指针一直有效。

## map vs unordered_map

```cpp
std::map<std::string, int> ordered;           // 按 key 排序
std::unordered_map<std::string, int> fast;  // 哈希，无序

fast["hp"] = 100;
if (fast.find("hp") != fast.end()) { /* 有 */ }
// 或 C++20: fast.contains("hp")
```

| 需求 | 选 |
|------|-----|
| 平均最快查找 | `unordered_map` |
| 要有序遍历 / 自定义比较 | `map` |
| key 不好哈希 | `map` 或自己特化 hash |

自定义类型当 key：`unordered_map` 要 `operator==` + hash；`map` 要 `operator<` 或 comparator。对照 C#：`GetHashCode` + `Equals`。

## string

```cpp
std::string s = "hello";
s += " world";              // 可变！
s.c_str();                  // 以 '\0' 结尾的 const char*，对接 C API
```

| | C# `string` | `std::string` |
|--|-------------|---------------|
| 可变 | 不可变 | 可变 |
| 空 | `null` 或 `""` | 默认 `""`，是对象不是指针 |
| 拼接 | 多次 `+` 用 `StringBuilder` | 多次 `+=` 注意分配，或 `reserve` |

## 迭代与算法（知道存在即可）

```cpp
#include <algorithm>
std::sort(v.begin(), v.end());
auto it = std::find(v.begin(), v.end(), 3);
```

范围是半开区间 `[begin, end)`。C# LINQ 更表达式化；STL 是迭代器对 + 算法函数。

## 失效规则（常考概念）

| 操作 | vector | unordered_map |
|------|--------|----------------|
| 尾部 push 未扩容 | 迭代器可能仍有效（实现相关，别赌） | — |
| 扩容 | 全部失效 | — |
| 中间 erase | 其后失效 | 仅被删元素失效（一般） |
| rehash | — | 可能全部失效 |

**稳妥写法**：按索引倒序删；或 `erase` 返回的下一迭代器；或标记延迟删。

## 和 C# 数据结构笔记的映射

更细的选型（对象池、Queue 子弹、HashSet 去重）见 [[数据结构]]——把那里的场景换成 STL 名字即可答题。

## 面试速答

| 问 | 答 |
|----|----|
| vector 和 list 怎么选 | 默认 vector；只有频繁中间插删且已持有迭代器才考虑 list |
| map 和 unordered_map | 有序/比较用 map；一般查找用 unordered_map |
| 什么是迭代器失效 | 容器重分配或结构变化后，旧迭代器/引用不再安全 |
| string 和 C# 差异 | C++ 可变；C# 不可变 |
| 为什么游戏多用 vector | 连续内存缓存友好，遍历快 |

## 相关笔记

- [[从CSharp看Cpp]]
- [[数据结构]]
- [[内存模型与指针]]
- [[面试高频速答-Cpp]]
