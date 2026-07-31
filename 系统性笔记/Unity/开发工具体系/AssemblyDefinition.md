---
tags:
  - Unity
  - tooling
  - compilation
---

# Assembly Definition（asmdef）

> **一句话**：把散装的 C# 脚本打包成独立的程序集（.dll），控制谁可以引用谁、什么时候编译。

## 它是什么

`asmdef` 就是 `Assembly Definition` 文件，后缀 `.asmdef`，本质是一个 JSON：

```json
{
    "name": "Neon.Framework",
    "rootNamespace": "Neon.Framework",
    "references": [
        "Neon.Core",
        "Unity.InputSystem"
    ],
    "includePlatforms": [],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": false,
    "autoReferenced": true
}
```

在 Unity 里 `右键 → Create → Scripting → Assembly Definition` 就能创建，不需要手写 JSON。

## 为什么需要它——没 asmdef 之前

Unity 默认把所有脚本扔进一个大程序集 `Assembly-CSharp.dll`：

```
所有脚本 → 一个巨大的 Assembly-CSharp.dll → 改一行代码，全部重新编译
```

后果：
- 项目越大，**改一行编译等 30 秒**
- 所有脚本互相可见，**任何人都能访问任何类**，容易乱耦合
- Editor 代码如果不小心引用了 `UnityEditor` 命名空间，**Build 直接报错**

## 有了 asmdef 之后

在你放 `.asmdef` 文件的文件夹及其子文件夹里的所有脚本，会被编译成一个**独立的程序集**：

```
Assets/
├── Scripts/
│   ├── Framework/
│   │   ├── Neon.Framework.asmdef    ← 这个文件夹及子文件夹的脚本 → Neon.Framework.dll
│   │   └── Bootstrap/
│   │       └── ProjectBootstrapper.cs
│   └── Core/
│       ├── Neon.Core.asmdef         ← 这里面的脚本 → Neon.Core.dll
│       └── Interfaces/
│           └── IDamageable.cs
```

关键效果：
- **只重编译改动的程序集**：改了 Core 里的脚本，Framework 不需要重编（只要没改接口签名）
- **强制依赖边界**：Framework 要引用 Core，就得在 asmdef 的 `references` 里显式声明，否则 IDE 里连类都找不到
- **Editor 代码隔离**：把 Editor 工具单独放一个 asmdef，勾上 `Editor` 平台，发布时自动排除

## 关键属性

| 属性 | 作用 |
|---|---|
| `name` | 程序集名称，别人引用你时用的名字 |
| `references` | 引用哪些其他 asmdef 程序集（**只能引用有 asmdef 的**） |
| `autoReferenced` | `true`：对所有 asmdef 自动可见。`false`：必须显式引用 |
| `includePlatforms` | 只在哪些平台编译（留空 = 全平台） |
| `excludePlatforms` | 在哪些平台**不**编译 |
| `rootNamespace` | 覆盖命名空间根 |
| `allowUnsafeCode` | 是否允许 unsafe 代码块 |
| `overrideReferences` | 覆盖默认的引擎引用列表 |

### autoReferenced 的陷阱

```json
// 测试程序集通常设为 false
{ "name": "Neon.Tests.EditMode", "autoReferenced": false }
```

- `true`（默认）：所有其他 asmdef 自动引用你，不用手动加 references
- `false`：只有通过 TestAssemblies 或显式 references 才能看到你

> [[项目笔记/2D-Shooter/12-编辑器工具与程序集边界|Neon Last Stand]] 的测试程序集就设了 `autoReferenced=false`，避免运行时代码不小心依赖测试代码。

### includePlatforms 隔离 Editor 代码

```json
// Editor 工具专用的 asmdef
{
    "name": "Neon.Editor",
    "includePlatforms": ["Editor"]
}
```

这样这个文件夹里的脚本只在 Editor 模式下编译，Build 时直接不存在，永远不会误把 `UnityEditor` API 打进发布包。

## 依赖规则

```mermaid
flowchart LR
    A["Neon.Core\n无项目引用"] --> B["Neon.Framework\n引用 Core + 各类包"]
    B --> C["Neon.Editor\n仅 Editor 平台"]
    B --> D["Neon.Tests.EditMode\nautoReferenced=false"]
    B --> E["Neon.Tests.PlayMode\nautoReferenced=false"]
```

- **Core 无项目引用** → 底层纯接口和数据结构，不依赖任何业务
- **Framework 引用 Core + 包** → 组装 Core 和第三方包，形成游戏框架
- **Editor 仅 Editor 平台** → 工具脚本只在编辑器里存在
- **Tests 用 autoReferenced=false** → 测试能引用业务代码，但业务代码看不到测试

## 常见错误

- **asmdef 漏引用** → IDE 里类名变红，Unity 编译报"类型不存在"。检查 references 是否加上了目标 asmdef 的名字。
- **Editor API 放入运行时 asmdef** → `#if UNITY_EDITOR` 不够，如果 asmdef 没设 `includePlatforms: ["Editor"]`，Build 时仍然编译不过。最可靠的做法是 Editor 代码独立 asmdef + 勾 Editor 平台。
- **换文件夹忘记同步 asmdef** → 把脚本从一个有 asmdef 的文件夹移到另一个没有 asmdef 的文件夹后，脚本会回到默认 `Assembly-CSharp`，之前能引用的类突然找不到了。因为 `Assembly-CSharp` 不能引用有 asmdef 的程序集。
- **循环引用** → A.asmdef 里 references 了 B，B.asmdef 里 references 了 A → Unity 直接报错，编译不过。

## 和你项目里的关系

[[项目笔记/2D-Shooter/12-编辑器工具与程序集边界|Neon Last Stand 项目]]里，`ProjectBootstrapper.cs` 在 `Neon.Framework` 程序集下。它的文件路径是 `Scripts/Framework/Bootstrap/`，被 `Neon.Framework.asmdef` 管辖。

## 相关笔记

- [[项目笔记/2D-Shooter/12-编辑器工具与程序集边界|编辑器工具与程序集边界]] — Neon Last Stand 的完整 asmdef 依赖图与 Editor 隔离实战
- [[预处理指令与宏]] — `#if UNITY_EDITOR` 的另一种隔离方式，但不如 asmdef 干净
