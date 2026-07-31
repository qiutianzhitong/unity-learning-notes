---
tags:
  - Unity
  - testing
  - tooling
---

# Unity Test 框架（EditMode / PlayMode）

> **一句话**：Unity Test Framework（UTest）让规则和对象行为可以自动化验证——EditMode 测纯逻辑，PlayMode 测真实对象生命周期；"Runner 显示 Passed 但 total=0"不算测试通过。

## 两种模式

| | EditMode | PlayMode |
|---|----------|----------|
| 运行环境 | 编辑器域（不进 Play） | 真实 Play Mode |
| 能测什么 | 纯规则、算法、数据、无场景依赖的组件逻辑 | GameObject 生命周期、协程、物理、输入 |
| 速度 | 快（无场景加载） | 慢（每次进 Play） |
| 适用 | 计算/边界/序列化 | 集成、流程、跨帧行为 |

## 最小示例

```csharp
using NUnit.Framework;
using UnityEngine.TestTools;

// EditMode：普通测试方法
public class WeaponRuntimeTests
{
    [Test]
    public void Cooldown_AfterFire_IsNotReady()
    {
        var weapon = new WeaponRuntime();
        weapon.Fire();
        Assert.IsFalse(weapon.IsReady());
    }
}

// PlayMode：用 IEnumerator 协程做异步/多帧验证
public class PoolPlayModeTests
{
    [UnityTest]
    public IEnumerator Rent_Return_ReusesSameInstance()
    {
        var pool = new GameObject("pool").AddComponent<PoolService>();
        var a = pool.Rent();
        pool.Return(a);
        var b = pool.Rent();
        Assert.AreSame(a, b);   // 归还后复用同一实例
        yield return null;
    }
}
```

断言常用：

```csharp
Assert.That(value, Is.EqualTo(3));
Assert.That(list.Count, Is.GreaterThan(0));
Assert.IsNull(obj);
Assert.Throws<FormatException>(() => JsonUtility.FromJson<SaveData>("{bad json}"));
```

## 工程化：测试怎么接入 asmdef

- 测试代码要放进**独立测试程序集**（`右键 → Create → Testing → Assembly Definition` 勾 Test Assemblies，或用 Test Runner 的创建按钮）；
- `autoReferenced = false`：测试能引用业务代码，业务代码看不到测试（[[项目笔记/2D-Shooter/12-编辑器工具与程序集边界|Neon Last Stand]] 的做法）；
- 测试目录一般在 `Assets/Tests/`，命名 `Neon.Tests.EditMode` / `Neon.Tests.PlayMode`。

## 测试报告标准

报告必须带数字：**total / passed / failed / skipped**。

> [[项目笔记/2D-Shooter/13-测试、构建、Profiler与证据边界|Neon Last Stand]] 2026-07-29 实测：EditMode `17/17`、PlayMode `3/3`。"Runner Passed 但 total=0"是最常见的假绿——可能是测试被 `#if` 宏隐藏或程序集没配 TestAssemblies。

## 证据边界（重要）

| 层级 | 能证明 | 不能证明 |
|------|--------|----------|
| EditMode 测试 | 规则、边界、数据正确 | 真实帧、物理、场景生命周期 |
| PlayMode 测试 | 对象生命周期、事件链路 | 独立 Player 环境、长时间稳定性 |
| 静态校验（Content Validator） | 资产引用、数值范围存在 | 运行行为正确 |

测试全绿 ≠ 游戏能通关：[[项目笔记/2D-Shooter/13-测试、构建、Profiler与证据边界|项目笔记]] 记录了自动化全绿但真实运行 `CompleteRegularWave()` 抛 `NullReferenceException` 的案例——自动化不覆盖真实场景链路，两者都要跑。

## 常见误区

1. **测试被宏隐藏** — `#if UNITY_EDITOR` 包测试，Runner 可能显示 0 tests；
2. **断言太弱** — `Assert.IsNotNull` 到处用，不如验证具体值；
3. **PlayMode 测试不清理** — 创建的对象要在 Test 里销毁，否则污染后续用例；
4. **只测好路** — 边界和异常路径（非法 JSON、重复归还、快速连点）才是测试价值所在；
5. **把"能编译"当"已验证"** — 编译通过只证明类型正确，行为要用测试证明。

## 面试速查

| 问题 | 答案要点 |
|------|----------|
| EditMode 和 PlayMode 区别 | 域内纯逻辑 vs 真实对象生命周期/协程 |
| 测试怎么组织 | 独立测试 asmdef（autoReferenced=false）+ TestAssemblies |
| 怎么证明测试真跑了 | 报告 total/passed/failed/skipped，警惕 total=0 假绿 |
| 测试能代替运行验证吗 | 不能，静态/自动化与真实运行是不同证据层级 |

## 相关笔记

- [[AssemblyDefinition]] — 测试程序集的 asmdef 配置
- [[生命周期]] — PlayMode 测试依赖的生命周期语义
- [[Profiler性能分析]] — 性能证据与测试证据是两种证据
- [[项目笔记/2D-Shooter/13-测试、构建、Profiler与证据边界|Neon Last Stand：测试与证据边界]]
