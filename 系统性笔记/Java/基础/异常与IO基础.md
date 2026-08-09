# 异常与 IO 基础

> **一句话**：Java 区分受检异常与非受检异常；IO 用完必须关，优先 try-with-resources。串口/协议工作叙事的技术底座在这里。

## 异常体系

```
Throwable
  ├── Error          // 一般不捕获：OOM 等
  └── Exception
        ├── RuntimeException 及子类   // 非受检：NPE、IllegalArgument...
        └── 其他 Exception            // 受检：IOException... 必须处理或声明
```

| 类型 | 编译器 | 例子 | C# |
|------|--------|------|-----|
| 非受检 | 可不声明 | `NullPointerException` | 异常基本都可不声明 |
| 受检 checked | 必须 catch 或 `throws` | `IOException` | **无对等**（最大差异之一） |

```java
public void read(String path) throws IOException {
    // 调用方必须处理 IOException
}

try {
    read("a.txt");
} catch (IOException e) {
    log.error("read failed", e);
} finally {
    // 释放
}
```

**面试句**：checked 逼你面对「可恢复的外部失败」（IO、网络）；Runtime 是编程错误或不必强制声明的失败。C# 全靠约定，没有 checked。

## 常见原则

| 做 | 不做 |
|----|------|
| 捕获后打日志并转换/上抛有意义异常 | 空 `catch (Exception e) {}` |
| 用具体异常类型 | 无脑 `catch (Exception)` 吞掉 |
| 在边界翻译异常 | 底层实现细节直接甩给 UI |
| finally / try-with-resources 释放 | 只靠 GC 关文件句柄 |

## try-with-resources（必会）

```java
try (InputStream in = new FileInputStream(path);
     BufferedReader reader = new BufferedReader(new InputStreamReader(in))) {
    return reader.readLine();
} // 自动 close，即使中间抛异常
```

实现 `AutoCloseable` 的资源都能进圆括号。  
C# 对照：`using` / `await using`。

## IO 分层直觉

| 层次 | 例子 | 用途 |
|------|------|------|
| 字节流 | `InputStream` / `OutputStream` | 二进制、串口原始字节 |
| 字符流 | `Reader` / `Writer` | 文本 |
| 缓冲 | `BufferedInputStream` / `BufferedReader` | 减少系统调用 |
| 数据/对象 | `DataOutputStream` 等 | 基本类型二进制读写 |

```java
// 写定长/协议感伪代码
byte[] frame = new byte[len];
// header | payload | checksum
out.write(frame);
out.flush();
```

串口场景本质：**打开流 → 按协议读写字节 → 校验 → 关闭**。具体库（如 jSerialComm、RXTX）面试说「用串口库拿 InputStream/OutputStream 或读写 API」即可，以你真实项目为准。

## 和协议组帧的关系

```
应用消息
  → 组帧：长度/魔数/命令字/payload/CRC
  → 字节数组
  → 串口/TCP 写出
  ← 读入缓冲
  → 拆帧：粘包半包处理
  → 校验
  → 反序列化为消息
```

| 概念 | 一句话 |
|------|--------|
| 粘包 | 多次写被一次读到 |
| 半包 | 一次读不完整一帧 |
| 做法 | 缓冲累积 + 按长度/分隔符拆；校验失败丢弃或重同步 |

C#/Unity 联网同样问题，见项目网络向笔记时同一套词。

## 面试速答

| 问 | 答 |
|----|----|
| checked 和非 checked | 前者必须声明/捕获（如 IOException）；后者 Runtime |
| 为什么有 checked | 强迫处理可恢复外部错误（褒贬都有，知道争议即可） |
| 如何保证流关闭 | try-with-resources |
| 串口通信本质 | 打开端口 → 字节读写 → 协议编解码 → 关闭 |
| 粘包半包 | 缓冲区 + 按协议长度拆帧 |

## 相关笔记

- [[从CSharp看Java]]
- [[后端沟通词汇]]
- [[JSON序列化]]
- [[接SDK与API]]
