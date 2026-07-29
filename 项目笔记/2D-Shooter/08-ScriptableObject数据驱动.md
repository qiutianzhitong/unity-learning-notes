---
project: Neon Last Stand
type: project-module
module: scriptableobject-data
source_checked: 2026-07-29
tags:
  - Unity
  - project/NeonLastStand
  - scriptableobject
---
# ScriptableObject 数据驱动

> 状态：**[当前已接入]** 正式 Player/Weapon/Projectile/Enemy/Boss/Wave/Upgrade 资产。返回 [[NeonLastStand架构]]。

## 为什么用 ScriptableObject

武器伤害、敌人血量、波次配比等是设计数据。若写死在 MonoBehaviour 中，每次调参都要改代码；若每个 Prefab 各复制一份，又容易产生不一致。ScriptableObject 让多个对象共享只读配置资产，并可由 Inspector、校验器和版本控制查看。

## 正式配置关系

~~~mermaid
flowchart TD
  PlayerDef["PlayerDefinition"] --> Player["PortfolioPlayerController"]
  WeaponDef["Pulse / Scatter WeaponDefinition"] --> Player
  ProjectileDef["Player / Enemy ProjectileDefinition"] --> Projectile["PortfolioProjectile"]
  EnemyDef["Chaser / Ranged / Charger / Elite"] --> Enemy["PortfolioEnemyActor"]
  BossDef["AEGIS BossDefinition"] --> Boss["AegisBossController"]
  WaveSeq["PortfolioWaveSequence"] --> EnemyDef
  UpgradeDef["6 个 UpgradeDefinition"] --> Session["RunSession 运行时倍率"]
  AudioTable["AudioCueTable（可选资产，当前未创建）"] -.-> Audio["AudioService 优先配置 Clip，否则程序化 fallback"]
~~~

资产位于 Assets/NeonPortfolio/Data。InputActionReference 也生成在该目录，Localization 相关资产由 Addressables/Localization 管理。

## 各定义保存什么

- PlayerDefinition：MaxHealth、MoveSpeed、InvulnerabilitySeconds。
- WeaponDefinition：稳定 ID、显示名、Damage、FireInterval、MagazineSize、ReloadSeconds、Pellets、SpreadDegrees。
- ProjectileDefinition：Speed、Lifetime、Radius、Tint、VisualScale。
- EnemyDefinition：ID、Archetype、生命、移动、伤害、攻击范围/冷却、预警、保持距离、冲锋参数、分数和视觉区别。
- BossDefinition：生命、阶段阈值、攻击间隔、过渡时间、弹幕/冲锋伤害、分数。
- PortfolioWaveSequence：五波及每个敌人组的数量与间隔。
- UpgradeDefinition：UpgradeId、文本、权重和六类倍率。
- AudioCueTable：菜单/战斗/Boss 音乐和主要 SFX 的可替换引用类型；当前仓库没有对应 `.asset`，AudioService 使用程序化 fallback。

## 静态配置与运行时状态不能混用

SO 资产是共享静态输入；Ammo、Current Health、冷却、局内倍率、Score 等必须存在 WeaponRuntime、HealthComponent、RunSession 等运行时实例中。Play Mode 中写 SO 可能影响同资产的所有对象，甚至把调试值保存回工程。

正确模式是“读取配置 → 创建运行时副本/状态 → 本局只修改状态”。例如 WeaponRuntime 引用 WeaponDefinition，但 Ammo 和倍率属于 WeaponRuntime；强化乘到 RunSession，再应用到玩家，不改 UpgradeDefinition 或 WeaponDefinition。

## ID 与引用完整性

稳定 ID 用于配置关联、存档和本地化。NeonPortfolioContentValidator 检查：

- Weapon/Enemy/Boss/Wave ID 非空且同类唯一；
- 数值范围有效；
- Ranged 的 PreferredRange 合理，Charger 的速度/持续时间有效；
- 五波且恰好一个 Boss Wave；
- UpgradeId 唯一且权重/倍率大于 0；
- 序列化对象引用不指向丢失资产。

项目生成器通过 SerializedObject 创建或更新资产、Prefab 和场景引用。此方式适合可重复生成，但改字段名后生成器与已有资产都要同步迁移。

## 常见错误

- 把 CurrentHealth、Ammo 写进 SO，多个实例共享状态。
- 只创建 C# 类型却没有实际 .asset 或 Inspector 引用。
- 用显示名作为主键，改文案导致存档失配。
- ID 重复、波次数为零、权重为 NaN 却到运行时才报错。
- 自动生成器每次无条件重建资产，破坏手工调参或 GUID 引用。

## 验证与扩展

`152a8f6` 初次生成的 Player.asset 脚本 GUID 指向了错误类型，`ad1a569` 已提交修正为 PlayerDefinition；因此“类型存在”仍需和 `.asset` 的实际脚本引用交叉验证。**[有日期的历史证据]** 2026-07-22 内容校验器检查 17 项正式资产，0 errors / 0 warnings；本轮没有重新执行内容校验器。新增敌人、武器或 AudioCueTable 时应先创建配置和 Prefab，再运行校验器，最后补针对行为的测试。

参见 [[系统性笔记/Unity/开发工具体系/ScriptableObject基础|ScriptableObject 基础]]。

参见 [[12-编辑器工具与程序集边界]]。
