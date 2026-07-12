# UGUI 进阶技巧

> 事件接口 / Mask / Sprite Atlas / Event Trigger — 从"能用"到"用好"

## 一、UI 事件监听接口

UGUI 提供了一组 `IPointerXxx` 接口，继承后实现方法即可响应事件。比 Button.onClick 更底层、更灵活。

### 常用接口速查

| 接口 | 方法 | 触发时机 |
|------|------|---------|
| IPointerEnterHandler | OnPointerEnter | 鼠标进入 |
| IPointerExitHandler | OnPointerExit | 鼠标离开 |
| IPointerDownHandler | OnPointerDown | 按下 |
| IPointerUpHandler | OnPointerUp | 抬起（在按下的同一对象上）|
| IPointerClickHandler | OnPointerClick | 同一对象按下+抬起 |
| IBeginDragHandler | OnBeginDrag | 开始拖拽 |
| IDragHandler | OnDrag | 拖拽中 |
| IEndDragHandler | OnEndDrag | 结束拖拽 |

> 前提：**Raycast Target 必须勾选**，否则任何事件都收不到。

### 完整示例

```csharp
using UnityEngine;
using UnityEngine.EventSystems;

public class DragableItem : MonoBehaviour,
    IPointerDownHandler, IPointerUpHandler,
    IBeginDragHandler, IDragHandler, IEndDragHandler
{
    public void OnPointerDown(PointerEventData eventData)
    {
        Debug.Log("按下");
    }

    public void OnPointerUp(PointerEventData eventData)
    {
        Debug.Log("抬起");
    }

    public void OnBeginDrag(PointerEventData eventData)
    {
        Debug.Log("开始拖拽");
    }

    public void OnDrag(PointerEventData eventData)
    {
        transform.position = eventData.position;  // 跟随鼠标
    }

    public void OnEndDrag(PointerEventData eventData)
    {
        Debug.Log("结束拖拽");
    }
}
```

## 二、PointerEventData

拖拽事件回调的参数，包含丰富的输入信息：

| 属性 | 含义 |
|------|------|
| pointerId | 鼠标按键 ID（-1=左键, -2=右键, -3=中键） |
| position | 当前指针位置（屏幕坐标） |
| delta | 指针移动增量（上一帧到这一帧） |
| clickCount | 连击次数 |
| clickTime | 点击时间 |
| pressEventCamera | 按下事件关联的相机 |
| enterEventCamera | 进入事件关联的相机 |

```csharp
public void OnPointerDown(PointerEventData eventData)
{
    if (eventData.pointerId == -2)
        Debug.Log("右键点击");
    else if (eventData.clickCount == 2)
        Debug.Log("双击");
}
```

## 三、Event Trigger（事件触发器）

在 GameObject 上挂 `Event Trigger` 组件，Inspector 里直接拖方法，不用写代码实现接口。

```
操作：Add Component → Event → Event Trigger
   → Add New Event Type → 选事件类型
   → 拖目标 GameObject + 选方法
```

| Event Trigger | 代码实现 | 什么时候用 |
|---|---|---|
| Inspector 可视化 | 手写 IPointerXxx 接口 | 快速原型、简单交互 |
| — | — | 复杂逻辑、需要代码控制 |

> Event Trigger 封装了所有 IPointerXxx 接口，但本质还是调用底层接口，性能差距可忽略。

## 四、RectTransformUtility

把屏幕坐标（Input.mousePosition）转成 UI 本地坐标。

```csharp
public void OnDrag(PointerEventData eventData)
{
    // 核心方法：屏幕坐标 → UI 父容器内的本地坐标
    RectTransformUtility.ScreenPointToLocalPointInRectangle(
        transform.parent as RectTransform,   // 相对哪个父对象
        eventData.position,                   // 屏幕坐标
        eventData.pressEventCamera,           // 相机
        out Vector2 localPoint                // 输出：本地坐标
    );

    // 应用到自身
    (transform as RectTransform).anchoredPosition = localPoint;
}
```

参数说明：

| 参数 | 说明 |
|------|------|
| RectTransform rect | 父容器（相对谁） |
| Vector2 screenPoint | 屏幕坐标点 |
| Camera cam | 渲染该 UI 的相机（Overlay 模式传 null） |
| out Vector2 localPoint | 输出的本地坐标 |

> 典型用途：拖拽物品跟鼠标走。`UIToolkit` 模式下全部用这个做。

## 五、Mask（遮罩）

父对象挂 `Mask` 组件，子对象超出父对象范围的部分被裁掉。

```
CardPanel (挂 Mask + Image)
  ├── Icon (超出部分不可见)
  └── Description (超出部分不可见)
```

### 关键前提

- 被遮罩的 Image 需要勾选 **Maskable**
- 父对象的图片：**不透明处显示，透明处遮罩**（用图片形状控制遮罩区域）
- 遮罩对 Draw Call 不友好——每个 Mask 会额外增加一个

### RectMask2D（替代方案）

比 Mask 性能更好，只支持矩形遮罩：

- 不需要父对象有图片
- 裁切区域是 RectTransform 的矩形范围
- 纯矩形遮罩用这个，别用 Mask

## 六、Sprite Atlas（图集）

**V7 及之后已改为 Sprite Atlas**，入口：

![Sprite Atlas设置](attachments/ugui-sprite-atlas.png)

> Edit → Project Settings → **Sprite Atlas**（旧版路径为 Editor 下的 Sprite Packer）

### 三种模式

| 模式 | 效果 |
|------|------|
| **Disabled** | 不打包图集（默认） |
| **Enabled For Builds** | 只在打包时合并，编辑器不合并（推荐） |
| **Always Enabled** | 编辑器运行时也合并（调试用） |

### 创建图集

1. 确保 Package Manager 已安装 **2D Sprite** 包
2. 右键 Project 窗口 → Create → 2D → Sprite Atlas
3. 把图片拖到 Objects for Packing 列表

### 关键选项

| 选项 | 建议 | 原因 |
|------|------|------|
| **Allow Rotation** | **不勾** | 图片旋转会挤压在一起，UI 不建议 |
| **Tight Packing** | **不勾** | 图片间见缝插针，UI 不建议 |

> 图集中的图片如果被非图集的图片遮挡，会增加 Draw Call。同图集的连续绘制才合批。

## 七、Layout Element

控制布局子元素的最大/最小尺寸和弹性比例：

| 属性 | 含义 |
|------|------|
| Min Width / Height | 最小宽高 |
| Preferred Width / Height | 首选宽高 |
| Flexible Width / Height | 弹性比例（填剩余空间时按比例分配） |

> 配合 HorizontalLayoutGroup / VerticalLayoutGroup 使用。不单独工作。

### 典型组合

```
背包面板:
VerticalLayoutGroup
  ├── Header  (LayoutElement: MinHeight=50)
  ├── Grid    (LayoutElement: FlexibleHeight=1)  ← 占满剩余空间
  └── Footer  (LayoutElement: MinHeight=30)
```

## 八、Canvas Group

见 [[UGUI基础]]，补充：`Ignore Parent Groups` — 勾选后不受父级 CanvasGroup 影响。

## 面试速查

| 问题 | 答案 |
|------|------|
| UI 拖拽怎么实现 | IBeginDragHandler + IDragHandler + IEndDragHandler |
| ScreenPointToLocalPointInRectangle 干什么 | 屏幕坐标转 UI 本地坐标，拖拽核心 |
| Mask vs RectMask2D | Mask 支持异形裁切但费性能，矩形用 RectMask2D |
| Sprite Atlas 有什么用 | 多张小图打包成一张大图，减少 Draw Call |
| Event Trigger vs 手写接口 | Event Trigger 可视化拖，手写接口更灵活 |

## 相关笔记

- [[UGUI基础]] — Canvas / RectTransform / 基础控件 / 循环复用
- [[UGUI六大组件详解]] — CanvasScaler / EventSystem / 控件深入
- [[UGUI实战-开始菜单]] — 实操项目
