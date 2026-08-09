# 类型系统与 equals

> **一句话**：Java 只有原始类型和引用类型；比较内容用 `equals`，比较是不是同一个对象用 `==`；改 `equals` 必须改 `hashCode`。

## 原始类型 vs 包装类

| 原始类型 | 包装类 | C# 近似 |
|----------|--------|---------|
| `boolean` | `Boolean` | `bool` / `bool?` |
| `byte` `short` `int` `long` | `Byte`…`Long` | `byte`…`long` |
| `float` `double` | `Float` `Double` | 同 |
| `char` | `Character` | `char` |
| 无 | 无 struct | **C# 可自定义 struct** |

```java
int a = 1;
Integer b = a;          // 自动装箱
int c = b;              // 自动拆箱
Integer x = null;
// int y = x;           // NPE
```

| 坑 | 说明 |
|----|------|
| 集合不能装原始类型 | `List<int>` 非法 → `List<Integer>` |
| 装箱开销 | 循环里反复装箱类似 C# 装箱 |
| 缓存 | `Integer` 小整数可能缓存，`==` 比较包装类不可靠 |

## == vs equals

```java
String s1 = new String("ab");
String s2 = new String("ab");
s1 == s2;           // false：两个对象
s1.equals(s2);      // true：内容相同

String a = "ab";
String b = "ab";
a == b;             // 常为 true：字符串池（别依赖讲细节）
```

| 比较 | 用 |
|------|-----|
| 同一对象？ | `==` |
| 业务相等？ | `equals` |
| 空安全 | `Objects.equals(a, b)` |

```csharp
// C# 对照
ReferenceEquals(a, b);   // 近似 ==
Equals(a, b);            // 虚方法，string 等已重写
a == b;                  // 运算符可重载（string 比的是内容）
```

**面试句**：Java 里 `==` 对对象永远是引用；C# 的 `==` 可能被重载，string 尤其容易混。

## 重写 equals / hashCode 契约

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof Player)) return false;
    Player p = (Player) o;
    return id == p.id;
}

@Override
public int hashCode() {
    return Objects.hash(id);
}
```

| 规则 | 原因 |
|------|------|
| equals 相等 ⇒ hashCode 必须相等 | HashMap/HashSet 先 hash 后 equals |
| 参与 equals 的字段都要进 hashCode | 否则丢桶 |
| 可变字段当 key 很危险 | 改字段后找不到 |

C#：`Equals` + `GetHashCode` 同一契约；`record` 自动生成。

## String 不可变

```java
String s = "hi";
s.toUpperCase();     // 返回新串，s 仍是 "hi"
StringBuilder sb = new StringBuilder();
sb.append("hi").append("!");  // 可变拼接
```

| | Java | C# |
|--|------|-----|
| 不可变字符串 | `String` | `string` |
| 可变拼接 | `StringBuilder` | `StringBuilder` |
| 字符串池 | 有 intern 概念 | 有驻留，细节不同 |

## final / const 感

```java
final int MAX = 100;           // 变量不能再赋值
final Player p = new Player(); // 引用不能改指，对象字段仍可能变
public static final String OK = "OK";  // 常量习惯
```

C#：`const` / `readonly` / `in`。Java 无真正的「对象深层不可变」关键字。

## 面试速答

| 问 | 答 |
|----|----|
| == 和 equals | == 比引用；equals 比内容（若已正确重写） |
| 为什么重写 equals 要写 hashCode | 哈希容器契约 |
| String 为什么不能改 | 不可变设计：安全、可池化、哈希稳定 |
| int 和 Integer | 原始 vs 对象；集合用 Integer；注意 NPE 与装箱 |
| Java 有 struct 吗 | 没有用户自定义值类型 |

## 相关笔记

- [[从CSharp看Java]]
- [[集合与泛型擦除]]
- [[struct-vs-class]]
