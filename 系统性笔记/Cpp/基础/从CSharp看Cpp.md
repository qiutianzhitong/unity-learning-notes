# 从 C# 看 C++

> **一句话**：C# 是托管语言（GC 管内存、运行时管安全），C++ 是接近硬件的值语义语言（你管生命周期）。大厂 Unity 面 C++，考的是「你懂不懂引擎底下那层在干什么」。

## 心智模型对照

| 维度 | C# | C++ |
|------|----|----|
| 内存 | GC 回收堆对象 | 手动 / RAII / 智能指针 |
| 默认语义 | class 引用传递 | 几乎一切按值拷贝（除非引用/指针） |
| 空安全 | `null` + 可空标注 | 裸指针可野、可悬空 |
| 编译产物 | IL → JIT/AOT（IL2CPP） | 直接机器码 |
| 源文件组织 | 一个 `.cs` 可含多类型 | 头文件声明 + `.cpp` 定义 |
| 多态 | `virtual`/`override`/`interface` | 虚函数 + 纯虚 ≈ 接口 |
| 泛型 | 运行时真泛型（reified） | 模板（编译期展开） |
| 异常 | 常用 | 能用但游戏里常禁用或慎用 |
| 字符串 | `string` 不可变引用类型 | `std::string` 值类型可改 |

## 为什么游戏引擎爱 C++

1. **可控延迟**：没有 GC 停顿，帧时间可预测。
2. **零成本抽象**：模板、内联，抽象不必然付钱。
3. **与硬件/平台 API 直连**：图形驱动、音频、文件系统。
4. **存量生态**：Unreal 全 C++；Unity 运行时大量 native C++，C# 是脚本层。

## 和 Unity 的关系（面试常串）

```
你的 C# 脚本
    ↓
Unity 托管运行时（Mono / IL2CPP）
    ↓
引擎 Native（C++）：渲染、物理、动画、资源
    ↓
平台 / 驱动
```

| 概念 | 一句话 |
|------|--------|
| **IL2CPP** | 把 C# IL 转成 C++ 再编译，便于 iOS 等禁 JIT 平台 + 一定性能 |
| **Native Plugin** | `.dll`/`.so` 里的 C/C++，C# 用 `[DllImport]` 调用 |
| **非托管内存** | `NativeArray`、部分 Job/Burst 路径更接近「自己管内存」思维 |

## 最小编译模型

```
// foo.h — 声明（给别人看「有什么」）
#pragma once
int Add(int a, int b);

// foo.cpp — 定义（真正实现）
#include "foo.h"
int Add(int a, int b) { return a + b; }

// main.cpp
#include "foo.h"
int main() { return Add(1, 2); }
```

| C# | C++ |
|----|-----|
| `using` 命名空间 | `#include` 拷贝文本进翻译单元 |
| 程序集引用 | 链接 `.obj`/库 |
| 改一处常只重编相关 | 头文件被很多 `.cpp` 包含 → 改头可能大面积重编 |

## 值语义直觉（后面每篇都绕不开）

```csharp
// C#: class 赋值是拷地址
var a = new Player();
var b = a;          // b 和 a 指向同一对象
```

```cpp
// C++: 默认拷贝的是「整份数据」
Player a;
Player b = a;       // b 是 a 的副本（调拷贝构造）
Player* p = &a;     // p 才是「指向 a」
Player& r = a;      // r 是 a 的别名
```

## 面试怎么答「你会 C++ 吗」

> 日常主语言是 C#/Unity，C++ 按引擎面试要求掌握：内存与指针、RAII/智能指针、虚函数多态、常用 STL，以及 IL2CPP/Native 插件和 C# 的边界。能对照 C# 讲清差异，不是生产级 C++ 工程师自称。

## 相关笔记

- [[内存模型与指针]]
- [[引用const与RAII]]
- [[虚函数与多态]]
- [[STL容器对照]]
- [[面试高频速答-Cpp]]
- [[struct-vs-class]] — C# 值/引用对照
- [[GC机制与性能]] — 托管侧为什么怕 GC
