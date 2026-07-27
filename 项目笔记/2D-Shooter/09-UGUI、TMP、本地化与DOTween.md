---
project: Neon Last Stand
type: project-module
module: ui-localization-tween
source_checked: 2026-07-27
tags:
  - Unity
  - project/NeonLastStand
  - ugui
  - localization
---
# UGUI、TMP、本地化与 DOTween

> 状态：**[当前已接入]** 正式场景 UI、TMP、中文/英文和交互反馈；**[待验证]** 多分辨率最终人工验收。返回 [[NeonLastStand架构]]。

## UI 的职责边界

ArenaHudPresenter 只把运行状态映射到控件，并把按钮点击转成 ArenaRunController 的公开意图。它不计算伤害、波次结束或存档结果。MainMenuController 负责菜单交互、设置和场景请求，不直接构造战斗对象。

## HUD 与模态页

HUD 显示玩家/首领生命、波次、分数/连击、计时、弹药和流程状态。ArenaRunController 每 0.1 秒刷新计时与弹药，生命条则订阅 HealthComponent.Changed，只在数据改变时更新。

强化、暂停、结算使用 CanvasGroup：

- alpha 控制视觉；
- interactable 控制 UI 可交互；
- blocksRaycasts 防止点击穿透；
- GameObject 激活状态避免隐藏页继续工作。

UiPageStack 用 Stack<CanvasGroup> 处理菜单中的设置和教程：Push 隐藏旧顶页并显示新页，Pop 恢复上一页，Clear 关闭全部。这比许多独立 bool 更容易维持“同一时间只有一个顶层页面”。

## TextMeshPro 与中文字体

正式 UI 使用 TMP_Text，SimHei SDF 资产位于 Assets/NeonPortfolio/Fonts。TMP 使用字体图集和 SDF 渲染，缩放和描边质量优于 Legacy Text。中文字符量大，需要检查图集填充模式、Fallback 和实际文案字符是否收录；字体资产变更目前在工作树中尚未提交。

## Unity Localization

LocalizedTmpText 持有表名 UI 和 entryKey：OnEnable 订阅 SelectedLocaleChanged，并异步读取 String Table；OnDisable 解绑。MainMenuController 先等待 LocalizationSettings 初始化，再根据 V2 存档的 language 选择 zh-Hans 或 English。

本地化应使用稳定 Key，而不是拿中文原文当键。新增文本只更新 String Table；不要在脚本中复制一套 if(language) 词典。

## DOTween 生命周期

NeonTweenFeedback 为按钮和模态页提供：

- OnEnable 的缩放 + 淡入；
- PointerEnter/Exit 的轻微缩放；
- PointerClick 的 PunchScale；
- SetUpdate(true)，使暂停时 UI 动画仍运行；
- SetTarget(this)，便于按目标统一 Kill。

OnDisable 和 OnDestroy 都调用 KillTweens，同时清 transform 与 CanvasGroup 上的 Tween。池化对象或频繁开关页面如果不 Kill，会出现动画继续写已禁用对象、回调晚到或状态污染。

~~~mermaid
flowchart LR
  Model["Health / RunSession / GameFlow"] --> Presenter["ArenaHudPresenter"]
  Presenter --> View["TMP / Slider / CanvasGroup"]
  View --> Intent["Button Click"]
  Intent --> Controller["ArenaRunController"]
  Locale["String Table"] --> Localized["LocalizedTmpText"] --> View
~~~

## 结算与异步文本

ShowResult 先显示页面，再启动协程获取本地化标题/新纪录文本。RunResult 是不可变快照，因此异步完成时统计仍一致。Boss 时间为空时显示 --，SelectedUpgrades 只读输出。

## 当前改进点

- MainMenuController 当前在 Slider.onValueChanged 的每次变化都保存 JSON；可即时应用音量，但更理想是在 PointerUp、关闭或 Apply 时持久化，减少磁盘写入。
- ArenaHudPresenter.Bind 给按钮 AddListener，但目前没有对应 Unbind；场景对象只绑定一次时可用，若未来重复 Bind 要先移除监听。
- 需实测 16:9、16:10、4:3 的锚点、遮罩、Slider Handle 和中文裁切。
- EndingSequenceController 当前有未提交修改，发布笔记只引用其已确认职责，不把修改后视觉视为已验收。

参见 [[03-InputSystem与玩家控制]]、[[11-渲染、Tilemap、Cinemachine与Timeline]]。
