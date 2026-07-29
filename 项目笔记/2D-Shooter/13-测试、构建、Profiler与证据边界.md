---
project: Neon Last Stand
type: project-module
module: tests-build-profiler
source_checked: 2026-07-29
tags:
  - Unity
  - project/NeonLastStand
  - testing
  - profiler
---
# 测试、构建、Profiler 与证据边界

> 状态：**[本轮 MCP 证据]** 2026-07-29 自动化与编辑器入口；**[历史证据]** 2026-07-22 Windows 构建；**[待验证]** 独立程序完整流程和压力指标。返回 [[NeonLastStand架构]]。

## 四层证据模型

| 层级 | 能证明什么 | 不能证明什么 |
|---|---|---|
| 源码/静态编译 | 类型、语法、依赖可编译 | 场景引用、玩家实际体验 |
| EditMode 测试 | 纯规则和边界可重复 | 真实帧、物理、场景生命周期 |
| PlayMode/内容校验 | Unity 对象生命周期、Action Map、资产约束 | 独立 Player 环境和长时间稳定性 |
| Windows Player + Profiler | 发布环境、性能和完整流程 | 未实际跑过的分辨率/输入组合 |

任何“已完成”都必须说明属于哪一层，并附日期。早期 FINAL_AUDIT、旧 README 和当前 Portfolio 报告结论不同，是项目随时间演进，不应互相删改伪装成同一时点。

## 自动化测试

### EditMode

2026-07-29 MCP Test Runner：**17 total / 17 passed / 0 failed / 0 skipped**。覆盖：

- Legacy NeonStateMachine 的重复转移；
- 存档默认值和基础 JSON 回读；
- RuntimeStateMachine 的 Exit→Enter 顺序；
- WeaponRuntime 冷却和换弹；
- V1→V2 存档迁移、非法 JSON；
- RunSession 计分/连击、RunResult 不可变；
- 三选一固定 seed 唯一性和非法配置拒绝。
- HealthComponent 扣血、Changed 事件与受击无敌窗口；
- PortfolioPlayerController 在 Awake 顺序未确定前仍能惰性取得 Health；
- Chaser 接触距离边界。

最后三项是 `e391190` 新增的 EditMode 用例。Health 与近战范围测试仍是规则/组件边界，不等于 Physics2D 场景碰撞或 HUD 已验收。

### PlayMode

2026-07-29 MCP Test Runner：**3 total / 3 passed / 0 failed / 0 skipped**：

1. PoolService 归还时调用重置、再次 Rent 复用同一实例；
2. RunResult 跨帧仍是不变快照；
3. Gameplay/UI/Cinematic Map 只启用请求的 Actions。

测试结果必须报告 total/passed/failed/skipped；“Runner Passed”但 total=0 不算验证。

## 内容校验与编辑器运行链

2026-07-22 报告记录内容校验器检查 17 项正式资产，0 errors / 0 warnings；编辑器内完成 MainMenu → Loading → 四次强化 → AEGIS 全阶段 → 尾声/跳过 → Result → MainMenu → Ending Replay。

2026-07-29 本轮 MCP 的当前证据：

- 从 MainMenu Play Mode 的“开始任务”按钮事件进入 Loading，最终活动场景为 Arena01；
- Build Settings 的 Bootstrap、MainMenu、Loading、Arena01 均启用；
- Arena01 静态 Scene Validate 为 0 missing scripts / 0 broken prefabs；
- 同次真实运行 Console 却出现多条 `The referenced script (Unknown) ... is missing`，以及 `ArenaRunController.CompleteRegularWave()` 第 261 行 `NullReferenceException`；
- 因此只证明“入口可达 Arena”，没有重新证明强化、Boss、结算和返回菜单。

静态校验与运行错误看似矛盾，优先排查运行时实例、池化 Prefab、动态加载资产和数据引用。自动化全绿不覆盖这条真实场景失败。

## Windows 构建

2026-07-22 报告记录 Windows x64 Player 构建成功，完整目录约 113.45 MiB，0 errors / 0 warnings；当前磁盘仍存在 Build/Windows/NeonLastStand.exe，并有 2026-07-23 时间戳。独立进程只完成启动冒烟，日志未发现异常。

**尚未完成：** 在独立 EXE 中完整胜利、失败、重开、语言保持、三种分辨率、键鼠/手柄和至少 10 分钟连续运行。

## Profiler

代码已有标记：Neon.Pool.Rent、Return、ReturnAll、Neon.Gameplay.SpawnEnemy、Neon.GameFlow.FinishRun。它们能在 CPU Timeline 中定位关键路径，但“有 Marker”不等于“性能已达标”。

发布前应记录同一硬件/分辨率/构建：

- 40–60 敌人、100–200 投射物时 FPS；
- Main Thread、Scripts、Physics2D、Rendering 时间；
- 稳态 GC Alloc/frame 与波次/UI 峰值；
- Pool Created/Active/Peak/Misses；
- 菜单与 Arena 往返五次后的常驻对象、订阅和内存；
- 测试环境、Unity 版本、质量设置。

不要写“对象池提升了 80%”之类无对照数字。需要同一场景、相同对象数量下池化前后 Profiler 对照。

## 当前工作树边界

2026-07-29 当前 shooter HEAD 为 `e391190`。本轮 MCP 截图与测试曾临时改动动态字体图集、EditorSettings 和截图目录；这些验证副作用已清理/恢复，已跟踪工作树保持干净，仅保留用户自己的 `.claude/` 未跟踪配置。笔记仓中的两张 PNG 是复制出的证据，不属于游戏提交。

## 建议补测

- Health 死亡一次、无敌帧、最大生命强化；
- Projectile 命中/超时/穿透/重复碰撞只归还一次；
- 普通敌人/Boss 状态阈值与回池重置；
- SceneLoading 快速连点、失败路径和五次往返；
- 存档磁盘 .tmp/.bak、Reset 二次确认；
- UI 三种比例和本地化文本裁切；
- `CompleteRegularWave()` 空引用与运行时 missing-script 来源，修复后从主菜单重跑完整五波；
- 独立 Player 胜负闭环与 10 分钟压力。

只有这些证据补齐后，简历才可以写具体帧率、GC 和稳定性数字。

参见 [[系统性笔记/Unity/版本与证据边界|版本与证据边界]]。
