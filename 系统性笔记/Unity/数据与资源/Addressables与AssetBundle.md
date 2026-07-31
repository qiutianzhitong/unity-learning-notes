---
tags:
  - Unity
  - resource-management
  - addressables
---

# Addressables 与 AssetBundle

> **一句话**：Resources 是"跟着包走、只能同步加载"，AssetBundle 是"可以远程更新但全靠手管"，Addressables 是"带引用计数的 AB 封装，可寻址、可异步、可远程"。

## 三种资源加载方式对比

| 方式 | 加载方式 | 能否远程更新 | 管理成本 | 适合 |
|------|---------|------------|---------|------|
| **Resources** | `Resources.Load<T>("path")` 同步 | ❌ 打进安装包 | 低 | 小项目、少量配置 |
| **AssetBundle** | 手写加载/卸载/依赖管理 | ✅ 可放 CDN | 高 | 需要热更的旧架构 |
| **Addressables** | `Addressables.LoadAssetAsync<T>(key)` 异步 + 引用计数 | ✅ 可放 CDN | 中 | 资源量大的现代项目 |

## Resources 的问题

- 全部打进安装包，包体膨胀；
- 只能同步加载，大资源阻塞主线程；
- 无法增量更新，想修一个贴图也要发新包。

所以"面试说清为什么不用 Resources"比"会用 Resources"更值钱。Resources 只适合少量高频的小资源。

## AssetBundle 心智模型

- 打包：选择资源 → 标记进某个 Bundle → `BuildAssetBundles` 生成 manifest 与 Bundle 文件；
- 加载：`AssetBundle.LoadFromFile` / `LoadFromMemory` → `bundle.LoadAsset<T>(name)`；
- **依赖**：Bundle 之间可以互相依赖（A 引用的贴图在 B 里），加载 A 前必须先把依赖 Bundle 都加载好；
- **卸载**：`Unload(false)` 只卸 Bundle 头，`Unload(true)` 连已加载资源一起卸——手管引用计数，稍不注意就"资源丢失"或"内存泄漏"；
- 版本更新：远程下载新 Bundle → 对比 manifest 的 hash → 只下载变更的包。

手管依赖和卸载是 AB 架构最常见的坑，也是 Addressables 存在的原因。

## Addressables 核心概念

```
Addressable Asset（给资源打上 Addressable 标记）
  ├── Group（分组：决定打包策略、是否远程、压缩方式）
  │     └── AssetBundle（组被打成 Bundle，Addressables 自动处理依赖）
  └── Label（标签：按标签批量加载，如 "Enemies"）
```

```csharp
using UnityEngine.AddressableAssets;
using UnityEngine.ResourceManagement.AsyncOperations;

// 异步加载
AsyncOperationHandle<GameObject> handle = Addressables.InstantiateAsync("Enemy/Chaser");
// 异步加载配置
AsyncOperationHandle<WeaponData> dataHandle = Addressables.LoadAssetAsync<WeaponData>("Weapon/Sword");
await dataHandle.Task;
WeaponData data = dataHandle.Result;

// 用完后释放（引用计数 -1，计数归零才真正卸载）
Addressables.Release(dataHandle);
```

关键机制：

- **引用计数**：同一资源被多处加载，计数累加；Release 一次减一次，归零才卸载——不需要手管 AB 依赖；
- **Key 可以是地址、Label、AssetReference 字段**（Inspector 里拖引用，序列化 GUID）；
- **远程分组**：把 Group 设为 Remote + Build & Load Path，配合 CDN 就能做资源热更；
- **目录（Catalog）**：客户端启动时下载 catalog 对比版本，决定需要拉哪些远程组。

```csharp
// 检查更新并加载远程目录（热更入口）
var check = await Addressables.CheckForCatalogUpdates().Task;
if (check.Count > 0)
{
    await Addressables.UpdateCatalogs(check).Task;
    // 之后 LoadAssetAsync 会命中最新远程版本
}
```

## 与热更新的关系

- **纯资源热更**：Addressables / AB 就够了——改美术、改配表、改数值，重打远程组即可；
- **代码热更新**（改 C# 逻辑）：资源方案做不到，需要 Lua（XLua）等脚本方案，见 [[学习路线图]] 阶段 3；
- 常见组合：**代码热更（XLua）+ 资源热更（Addressables 或 AB）** 双轨。

## 常见误区

1. **加载了不 Release** — 引用计数永远不归零，资源驻留内存，场景切多了爆内存；
2. **把 Addressables 当 Resources 用** — 同步 `.WaitForCompletion()` 滥用，异步变阻塞；
3. **远程组没配校验** — catalog 更新失败时旧资源不可用，要设计降级路径；
4. **忽略依赖与平台** — 一个资源的依赖图跨组变化时，打包/加载结果可能不同，发布前用 Addressables Analyze 检查。

## 面试速查

| 问题 | 答案要点 |
|------|----------|
| Resources / AB / Addressables 区别 | 见上表：同步 vs 异步、是否可远程、谁管依赖和引用计数 |
| 怎么做资源热更 | 资源进远程组 → 启动检查 catalog → 增量下载新 Bundle → Addressables 解析到新版本 |
| 引用计数怎么工作 | 每次 Load +1，Release -1，归零才真正卸载 |
| 为什么不用 Resources | 包体膨胀、不能增量更新、只能同步加载 |

## 相关笔记

- [[JSON序列化]] — 配置表在资源系统里的承载形式
- [[懒加载]] — Addressables 异步加载是懒加载的实战形态
- [[ScriptableObject基础]] — 被 Addressable 标记的常用配置资产类型
- [[学习路线图]] — 阶段 3 双轨热更（XLua + AB/Addressables）
