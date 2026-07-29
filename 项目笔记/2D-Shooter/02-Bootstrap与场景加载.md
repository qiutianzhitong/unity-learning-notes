---
project: Neon Last Stand
type: project-module
module: bootstrap-scenes
source_checked: 2026-07-29
tags:
  - Unity
  - project/NeonLastStand
  - scene-management
---
# Bootstrap 与场景加载

> 状态：**[当前已接入]** 四场景 Build Settings；**[本轮 MCP 证据]** 2026-07-29 从主菜单按钮经过 Loading 进入 Arena01。返回 [[NeonLastStand架构]]。

## 解决什么问题

如果每个场景都各放一个 GameManager、AudioManager 和对象池，切场景会产生重复实例、订阅泄漏和初始化顺序问题。Bootstrap 把跨场景服务的生命周期集中到唯一入口，SceneLoadingService 则把所有切换收口到同一条异步管线。

## 正式场景链路

~~~mermaid
sequenceDiagram
  participant B as Bootstrap
  participant S as SceneLoadingService
  participant M as MainMenu
  participant L as Loading
  participant A as Arena01
  B->>S: Start 后请求 MainMenu
  S->>L: LoadSceneAsync(Loading)
  L->>S: LoadingScreenPresenter 订阅 ProgressChanged
  S->>A: 异步加载目标，allowSceneActivation=false
  S-->>L: 真实进度 / 0.9，再平滑显示
  S->>A: 数据、最短展示、UI 进度均满足后激活
~~~

Build Settings 当前顺序是 Bootstrap、MainMenu、Loading、Arena01。主菜单开始、重开、返回菜单都调用 SceneLoadingService，而不是各自直接调用同步 LoadScene。

## ProjectBootstrapper 生命周期

- DefaultExecutionOrder(-1000) 让它尽早执行。
- RequireComponent 保证同一根对象具备 SceneLoadingService、AudioService、PoolService。
- Awake 执行单例保护并 DontDestroyOnLoad。
- 从 Bootstrap 场景启动时，Start 等待一帧后加载 MainMenu。
- RuntimeInitializeOnLoadMethod(AfterSceneLoad) 支持开发者直接播放 Arena：若当前不是 Bootstrap 且没有实例，就创建 Development Bootstrapper。

开发辅助入口提高调试效率，但发布路径仍应从 Bootstrap 开始；否则无法证明真实启动流程。

## 真实进度如何计算

Unity 的 AsyncOperation 在允许激活前通常最高到 0.9。服务把 progress / 0.9 映射到 0～1，再用 MoveTowards 和 unscaledDeltaTime 平滑显示。只有同时满足：

1. 目标数据达到 0.9；
2. minimumDisplaySeconds 已经过；
3. DisplayedProgress 到达 100%；

才把 allowSceneActivation 设为 true。这不是伪造加载，只是把真实进度转成可读表现。

## 重复请求与错误门槛

LoadScene 返回 bool：加载中、空目标、目标等于 Loading、目标或 Loading 未进入 Build Settings 时都会拒绝。IsLoading 在协程开始时置真，防止快速连点启动两个切换。LoadingChanged 和 ProgressChanged 只发布状态，不让 Presenter 反向决定业务。

## LoadingScreenPresenter

Start 会等待全局服务出现后绑定；OnDisable 解绑。它只把进度写入 Slider 和 TMP 百分比，不调用切场景。这是 Presenter 边界：观察状态，不拥有加载规则。

`e391190` 还把 Loading Slider 统一配置为只读状态条：关闭交互与导航、清空 TargetGraphic、隐藏并移除 Handle。进度条因此不会被键盘焦点或鼠标误拖动，也不会出现与血条相同的白色 Handle。

## 常见错误

- 在按钮上保留同步 LoadScene 旁路，导致进度页被跳过。
- 用 Time.deltaTime 平滑加载；暂停时可能不推进，应使用 unscaledDeltaTime。
- 忘记解绑 ProgressChanged，场景往返后同一进度被处理多次。
- 将最低展示时间当作假进度来源；它只能控制激活时机。
- Development Bootstrapper 掩盖正式 Bootstrap 缺引用；发布验收必须走真实入口。

## 验证与边界

- 2026-07-29 MCP 读取 Build Settings：Bootstrap、MainMenu、Loading、Arena01 均启用，索引为 0～3。
- 同日从 MainMenu Play Mode 调用“开始任务”按钮事件，活动场景最终变为 Arena01，证明正式菜单与 Loading 管线能够抵达战斗场景。
- 2026-07-22 报告记录 MainMenu → Loading → Arena → Result → MainMenu 的编辑器实测。
- 本轮没有重新完成 Result → MainMenu；Arena 内的波末空引用属于后续 GameFlow 阻断，不能用“已到达 Arena”替代完整场景闭环。
- 发布前仍需独立 EXE 中完成胜利/失败、快速连点和菜单往返五次，检查常驻服务始终唯一。

参见 [[10-存档、音频与跨场景服务]]、[[07-GameFlow、RunSession与结算]]、[[系统性笔记/Unity/核心系统/场景切换|场景切换基础]]。
