# 命名空间与 using

## 一、命名空间是什么？

**命名空间 = C# 的文件夹**，两个作用：

1. **组织代码** — 把类分门别类放好
2. **防止名字冲突** — 不同命名空间里可以有同名的类

```csharp
// 你的代码
namespace MyGame.UI {
    public class Button { }
}

// Unity 自带的
namespace UnityEngine.UI {
    public class Button { }
}

// 使用时各写各的路径，不冲突
MyGame.UI.Button myBtn;
UnityEngine.UI.Button unityBtn;
```

## 二、using 的三种写法

### 1. using 指令 — 导入命名空间（最常用）

```csharp
using UnityEngine.UI;   // 文件顶部声明一次

Button btn = new Button();  // 后面直接用类名，不用写全路径
```

### 2. using static — 导入类的静态成员（C# 6）

```csharp
using static System.Math;
using static System.Console;

double r = Sqrt(25);   // 不用写 Math.Sqrt
WriteLine("hello");     // 不用写 Console.WriteLine
```

> 适合 Math、Console 这种全静态工具类。别滥用，可读性会下降。

### 3. 全限定名 — 不依赖 using，写完整路径

```csharp
var btn = new UnityEngine.UI.Button();
System.Console.WriteLine("hello");
```

> 只有一种情况必须用：两个命名空间各有一个同名类，且你两个都要用到。

## 三、使用原则

| 场景 | 用哪种 |
|------|--------|
| 日常开发 | `using 命名空间` |
| 静态工具类 | `using static` |
| 两个同名类冲突 | 全限定名 |

## 四、今日要点

- `namespace` = 文件夹，`using` = 导入
- `using static` 是语法糖，省写类名
- 全限定名是避免冲突的最后手段
- 嵌套命名空间（`A.B.C`）只是逻辑分层，不继承不共享

## 相关笔记

- [[访问修饰符]] — internal 的跨程序集可见性
- [[泛型]] — System.Collections.Generic 命名空间
- [[LINQ]] — System.Linq 命名空间
