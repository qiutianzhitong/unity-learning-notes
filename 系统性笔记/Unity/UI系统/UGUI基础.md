# UGUI 基础

## 一、Canvas —— 所有 UI 的根

UI 必须挂在 Canvas 下面才能渲染。三种渲染模式：

| 模式 | Render Mode | 特点 | 什么时候用 |
|------|------------|------|-----------|
| **覆盖模式** | Screen Space - Overlay | UI 铺满屏幕，永远在最前面，跟相机无关 | 标准 HUD、菜单、血条 |
| **相机模式** | Screen Space - Camera | UI 在世界里但面朝指定相机 | UI 要跟 3D 物体有遮挡关系 |
| **世界空间** | World Space | UI 像 3D 物体一样存在于世界坐标系 | 浮血条、NPC 头顶气泡、游戏内电子屏 |

> **记忆口诀**：Overlay = 贴屏幕，Camera = 跟相机，World = 放世界。

> **性能注意**：Canvas 里的元素变化（改文字、改位置）会导致 Canvas **重建网格（Rebuild）**。把静态 UI 和动态 UI 拆到不同 Canvas，变化时只重建自己的子 Canvas。

## 二、RectTransform —— UI 的 Transform

UI 不用 Transform，用 **RectTransform**。核心两个概念：

### 锚点（Anchors）

锚点是把 UI 元素"钉"在父容器边缘的方式。

```
Min = Max（锚点合在一处）：锚点决定"以父容器的哪个比例位置为原点"
    例如 Min=Max=(0.5, 0.5) → 以父容器中心为原点，不管屏幕多大始终居中

Min ≠ Max（锚点拉开）：元素随父容器拉伸
    例如 Min=(0,0) Max=(1,1) → 四个角钉死在父容器四角
```

**面试题：怎么做一个始终在屏幕底部的血条？** → 锚点设在底部（Min Y=0, Max Y=0），Pos Y 设一点偏移。

### Pivot（轴心点）

元素的"旋转中心"和"缩放原点"。默认 (0.5, 0.5) 是元素几何中心。改成 (0, 0) 就是左下角。

判断标准：改变锚点 → 元素位置变了；改变 Pivot → 元素不移动，但旋转/缩放围绕新点。

## 三、常用 UI 组件速查

| 组件 | 作用 | 关键属性 |
|------|------|---------|
| **TextMeshPro - Text** | 显示文字（取代旧 Text） | Font Asset, Font Size, Alignment, Rich Text |
| **Image** | 显示图片 | Source Image, Color, Image Type（Sliced/Tiled/Filled 做血条） |
| **Button** | 可点击按钮 | onClick 事件 |
| **Slider** | 滑动条 | Min/Max Value, OnValueChanged |
| **Toggle** | 复选框 | Is On, OnValueChanged |
| **Scrollbar** | 滚动条 | Value 0-1, Size |
| **Dropdown** | 下拉菜单 | Options 列表 |
| **InputField** | 输入框 | Text, Content Type |

### TextMeshPro（TMP）

TMP 是 Unity 的高质量文字渲染方案。用 Signed Distance Field（SDF）技术，放大后依然清晰锐利。

**面试必考题**："你用过 TextMeshPro 吗？和普通 Text 有什么区别？"

答："SDF 渲染，任意缩放不失真，支持富文本，性能更好。"

### Button 点击的底层原理

Button 继承自 Selectable，内部用 IPointerClickHandler 接口 + GraphicRaycaster 检测。Inspector 里的 `onClick` 本质是 `UnityEvent`。

```csharp
button.onClick.AddListener(() => Debug.Log("点击！"));
button.onClick.RemoveAllListeners(); // 防止重复绑定
```

### Image Filled 做血条

Image Type 选 Filled → Fill Method 选 Horizontal → Fill Amount 0~1 → 代码改 `image.fillAmount = hp / maxHp`。比 Slider 轻量。

## 四、布局组件

| 组件 | 效果 |
|------|------|
| **Horizontal Layout Group** | 子元素水平一字排开 |
| **Vertical Layout Group** | 子元素垂直一字排开 |
| **Grid Layout Group** | 子元素按网格排列（指定 Cell Size / Spacing） |
| **Content Size Fitter** | 根据内容自动调整自身大小 |
| **Aspect Ratio Fitter** | 按宽高比自动调整 |

### 典型组合

```
背包格子的做法：
ScrollRect (Grid Layout Group + Content Size Fitter)
  └── Item (Image + TextMeshPro)
  └── Item
  └── Item ...
```

### CanvasGroup

控制一组 UI 的整体显隐和交互，不影响布局：

```csharp
CanvasGroup cg = GetComponent<CanvasGroup>();
cg.alpha = 0f;             // 整体透明度（淡入淡出）
cg.interactable = false;   // 不可交互
cg.blocksRaycasts = false; // 射线穿透
```

**对比 SetActive(false)**：SetActive 会触发 OnEnable/OnDisable + Canvas 重建；CanvasGroup 不会重建，性能更好。频繁显隐用 CanvasGroup。

## 五、GraphicRaycaster — UI 点击检测

```csharp
GraphicRaycaster raycaster = canvas.GetComponent<GraphicRaycaster>();
PointerEventData ped = new PointerEventData(EventSystem.current);
ped.position = Input.mousePosition;

List<RaycastResult> results = new List<RaycastResult>();
raycaster.Raycast(ped, results);

foreach (var result in results)
    Debug.Log($"点击到 UI: {result.gameObject.name}");
```

**常见用法**：判断是否点击到了 UI 上（如果是，就不处理 3D 世界的点击——防止穿透点地板时误触 UI 按钮）。

```csharp
bool IsPointerOverUI()
{
    PointerEventData ped = new PointerEventData(EventSystem.current);
    ped.position = Input.mousePosition;
    List<RaycastResult> results = new List<RaycastResult>();
    EventSystem.current.RaycastAll(ped, results);
    return results.Count > 0;
}
```

## 六、ScrollRect 循环复用

### 问题

排行榜 1000 条数据，全 Instantiate → 1000 个 GameObject 占满内存。

### 思路

**只创建屏幕可见数量的 item（约 11~12 个），滑出屏幕的 item 移到另一端复用。** 本质是对象池思想——换数据不换对象。

### 核心算法

```
屏幕可见范围：content.anchoredPosition.y ~ content.anchoredPosition.y + viewportHeight

对于每个 item：
  如果 item 的 y 位置 > 可见范围顶部 → 移到底部，更新数据为下一个
  如果 item 的 y 位置 < 可见范围底部 → 移到顶部，更新数据为上一个
```

### 面试怎么说

> "循环复用的核心是：只创建屏幕可见+缓冲区数量的 item（约 12 个），滑动时把滑出屏幕的 item 移到另一端、更新数据。本质是对象池思想——不 Destroy 也不 Instantiate，只换数据。"

## 七、面试速查表

| 问题 | 答案 |
|------|------|
| Canvas 三种模式？ | Overlay（屏幕覆盖）、Camera（面朝相机）、World Space（3D 世界中） |
| 锚点是干什么的？ | 把 UI 钉在父容器某个比例位置或随父容器拉伸 |
| SetActive(false) vs CanvasGroup？ | SetActive 触发重建，CanvasGroup 不改布局 |
| 怎么做排行榜？ | ScrollRect + 循环复用 |
| UI 点击怎么检测？ | GraphicRaycaster + EventSystem |

## 一句总结

**Canvas 是画布，RectTransform 是定位器，布局组件是自动化排版，循环复用是性能关键。**

## 相关笔记

- [[碰撞检测与射线]] — GraphicRaycaster vs Physics.Raycast 对比
- [[生命周期]] — OnEnable 刷新 UI 数据
- [[UGUI实战-开始菜单]] — 实操案例
