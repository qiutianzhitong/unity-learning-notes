# 引用、const 与 RAII

> **一句话**：C++ 引用是别名；`const` 表达「谁不能改」；RAII 用对象生命周期自动管理资源——智能指针是 RAII 的标准答案。

## 引用（Reference）

```cpp
int  x = 1;
int& r = x;     // r 是 x 的别名，必须绑定，不能 null
r = 2;          // x 变成 2
// int& r2;     // 错：引用必须初始化
```

| | 指针 `T*` | 引用 `T&` |
|--|-----------|-----------|
| 可空 | 可以 | 不可以（常规语义） |
| 可改绑定 | 可以 | 不可以 |
| 语法 | `*` / `->` | 当对象用 |
| 典型用途 | 可选、动态、数据结构节点 | 函数参数避免拷贝、操作符返回 |

### 函数传参对照

```csharp
// C#
void F(Player p)          // 引用类型：拷地址
void F(in Vector3 v)      // 只读类似
void F(ref int x)         // 可改调用方
```

```cpp
void F(Player p);         // 拷贝整个对象（可能很贵）
void F(const Player& p);  // 只读别名，不拷贝 ← 最常见
void F(Player& p);        // 可修改调用方对象
void F(Player* p);        // 可空，可选对象
```

**面试句**：大对象用 `const T&` 传参；需要「没有」时用指针；所有权转移用智能指针或按值+move。

## const

```cpp
const int c = 1;          // c 不能改
const int* p1 = &x;       // 不能通过 p1 改 *p1（指向常量）
int* const p2 = &x;       // p2 不能指向别处（常量指针）
const int* const p3 = &x; // 都不能

class Foo {
    int Get() const;      // 承诺不修改成员（逻辑上）
};
```

| 写法 | 含义 |
|------|------|
| `const T&` | 只读引用参数 |
| 成员函数尾 `const` | 只读方法，const 对象也能调 |
| `mutable` | 允许在 const 方法里改「缓存」类成员（少用，能讲清再提） |

C# 对照：没有同等灵活的 const 体系；靠只读属性、`in`、不可变设计近似。

## RAII（Resource Acquisition Is Initialization）

**一句话**：资源获取就是初始化——在构造函数拿资源，在析构函数放资源；对象离开作用域必定析构（栈展开时也会）。

```cpp
class FileHandle {
    FILE* f_;
public:
    explicit FileHandle(const char* path) { f_ = fopen(path, "r"); }
    ~FileHandle() { if (f_) fclose(f_); }  // 自动关
    // 通常还要禁拷贝或实现移动，避免双重 fclose
};
```

| C# 近似 | C++ RAII |
|---------|----------|
| `using` + `IDisposable` | 析构函数自动 |
| `finally` | 栈对象析构 |
| 忘记 Dispose 可能拖到 GC | 栈上 RAII 离开作用域就释放 |

游戏里：锁、文件、socket、GPU 资源、内存块，都优先 RAII，而不是手写对称的 open/close。

## 智能指针（必考）

```cpp
#include <memory>

// 独占所有权
std::unique_ptr<Player> u = std::make_unique<Player>();
// auto u2 = u;              // 错：不能拷贝
auto u2 = std::move(u);      // 所有权转移，u 之后为空

// 共享所有权（引用计数）
std::shared_ptr<Player> s1 = std::make_shared<Player>();
std::shared_ptr<Player> s2 = s1;  // 计数 +1
// 最后一个 shared_ptr 销毁时 delete

// 不增加计数，观察 shared（防循环引用）
std::weak_ptr<Player> w = s1;
if (auto locked = w.lock()) {
    // 还活着
}
```

| 类型 | 所有权 | 开销 | 什么时候用 |
|------|--------|------|------------|
| `unique_ptr` | 独占 | 几乎零 | **默认首选** |
| `shared_ptr` | 共享，引用计数 | 原子计数等 | 真需要多处共享生命周期 |
| `weak_ptr` | 无 | 配合 shared | 破环、缓存观察 |
| 裸指针 `T*` | 无（非拥有） | 零 | 观察、可选参数（不负责 delete） |

### 循环引用

```cpp
struct A { std::shared_ptr<B> b; };
struct B { std::shared_ptr<A> a; };  // A↔B 都 shared → 泄漏
// 改一边为 weak_ptr
```

C# 对照：事件订阅双方互相引用也可能逻辑泄漏；C# 靠 GC 收环，C++ `shared_ptr` 环**不会**自动破。

## move 一句话（够面试）

拷贝贵时，用移动把资源「偷」到新对象，源置空。`unique_ptr` 只能 move 不能 copy。不必先深挖万能引用，记住：**所有权转移用 move，观察用引用/裸指针**。

## 面试速答

| 问 | 答 |
|----|----|
| 指针 vs 引用 | 指针可空可改绑；引用是别名，必绑定 |
| 为什么参数用 const T& | 避免拷贝且防止误改 |
| 什么是 RAII | 用对象生命周期绑定资源释放 |
| unique vs shared | 独占 vs 共享计数；默认 unique |
| 何时裸指针 | 非拥有观察、C API、可选对象 |
| 和 C# using 比 | RAII 更普遍，不依赖程序员记得 using |

## 相关笔记

- [[内存模型与指针]]
- [[从CSharp看Cpp]]
- [[虚函数与多态]]
- [[面试高频速答-Cpp]]
