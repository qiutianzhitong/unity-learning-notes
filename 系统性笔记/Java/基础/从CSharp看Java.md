# 从 C# 看 Java

> **一句话**：Java 和 C# 同属托管、GC、C 系语法的「表亲」——语法 70% 能猜，差异集中在属性/事件、泛型实现、异常体系和生态（JVM vs CLR）。你要的是能讲清工作、能跟后端对齐，不是转 Java 岗。

## 为什么笔记库要有 Java

| 目的 | 怎么用这些笔记 |
|------|----------------|
| **Java 工程实践** | 集合、IO、并发和工具链概念可与 C# 对照学习 |
| **和游戏后端沟通** | 共同词汇：DTO、REST、集合、线程、JSON |
| **防八股追问** | equals、集合、异常、并发基础 | 

路线定位：**不迁移主栈**；插空速查，主线仍是 Unity。

## 语法与类型对照

| 维度 | C# | Java |
|------|----|------|
| 入口 | `Main` / top-level | `public static void main(String[] args)` |
| 文件与类 | 较灵活 | public 类名 = 文件名 |
| 属性 | `Prop { get; set; }` | getter/setter 方法（或 record） |
| 事件 | `event Action` | 无语言级 event，用监听器/观察者接口 |
| 委托 | `delegate` / `Action` | 单方法接口 或 `java.util.function.*` |
| 值类型 | `struct` | **无 struct**；只有原始类型 + 对象 |
| 枚举 | 更强（可方法） | `enum` 也是类，可有字段方法 |
| 空 | `null` + 可空引用类型 | `null`；Optional 作返回值习惯 |
| 字符串 | `string` | `String`（大写，类） |
| 命名空间 | `namespace` / `using` | `package` / `import` |
| 访问控制 | 含 `internal` | `package-private`（默认无修饰符） |
| 预处理器 | `#if` 常用 | 无；用构建变体 |
| 异步 | `async/await` | `CompletableFuture` 等，无同等语法糖 |
| 泛型 | 运行时保留 | **类型擦除** |

## 最小程序

```csharp
// C#
Console.WriteLine("hi");
```

```java
// Java
public class Hello {
    public static void main(String[] args) {
        System.out.println("hi");
    }
}
```

## OOP 同与不同

```java
public abstract class Enemy {
    protected int hp;
    public abstract void attack();
    public void move() { /* 默认 */ }
}

public interface Damageable {
    void takeDamage(int dmg);
}

public class Boss extends Enemy implements Damageable {
    @Override
    public void attack() { }
    @Override
    public void takeDamage(int dmg) { hp -= dmg; }
}
```

| | C# | Java |
|--|----|------|
| 类继承 | 单继承 | 单继承 |
| 接口 | 多实现，可默认实现 | 多实现，可 default 方法 |
| 虚方法 | 默认非虚，要 `virtual` | **默认都可覆写**（除非 `final`） |
| 覆写标记 | `override` 强制建议 | `@Override` 注解强建议 |
| 密封 | `sealed` | `final` 类/方法 |

## 内存与运行时

两者都是：**原始类型按值，对象在堆上由 GC 管**。  
差异面试够用版：

| | CLR (C#) | JVM (Java) |
|--|-----------|------------|
| 常见 GC | 分代 + 工作站/服务器等 | 分代 + G1 等 |
| 泛型 | 再化（List\<int\> 真是 int） | 擦除（List\<Integer\> 编译后近似 List） |
| 值类型用户自定义 | struct | 无（Valhalla 长期规划不展开） |

Unity 侧 GC 压力见 [[GC机制与性能]]；Java 工具代码同样要避免无界分配、线程泄漏和流未关闭。

## 工具链一句话

| | C# / Unity | Java（常见工具链） |
|--|------------|-----------------|
| 构建 | Unity / dotnet | Maven / Gradle |
| IDE | Rider / VS | IDEA |
| 包 | NuGet / UPM | Maven Central |
| 测试 | NUnit / Unity Test | JUnit |

## 面试怎么介绍自己的 Java

> Java 在这里主要作为 C# 的语言与工程对照，重点理解类型系统、集合、IO、并发和后端协作词汇；主投方向仍是 Unity/C#，不以 Java 后端岗位为目标。

## 相关笔记

- [[类型系统与equals]]
- [[集合与泛型擦除]]
- [[异常与IO基础]]
- [[并发基础]]
- [[后端沟通词汇]]
- [[从CSharp看Cpp]] — 另一侧语言对照
