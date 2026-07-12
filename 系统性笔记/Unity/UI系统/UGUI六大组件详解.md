# UGUI 六大组件详解

> Canvas / CanvasScaler / GraphicRaycaster / RectTransform / EventSystem / StandaloneInputModule — UGUI 的六大基石

基础用法见 [[UGUI基础]]，这篇补深入细节。

## 一、Canvas Scaler —— 屏幕自适应

控制 UI 在不同分辨率下的缩放行为。核心属性：**UI Scale Mode**

| 模式 | 效果 | 用途 |
|------|------|------|
| Constant Pixel Size | 像素固定，不随屏幕缩放 | 极少用 |
| **Scale With Screen Size** | 按参考分辨率等比缩放 | **最常用** |
| Constant Physical Size | 按物理尺寸（厘米/英寸） | 极少用 |

### Scale With Screen Size

```yaml
Reference Resolution:  1920 x 1080  ← 设计稿分辨率
Screen Match Mode:     Match Width or Height  ← 0=按宽度, 1=按高度
Match:                 0.5  ← 宽高各占一半权重
```

不同屏幕分辨率先缩放到参考分辨率再布局。分辨率不一致时用黑边填充（类似视频的 letterbox）。

> World Space 模式下 CanvasScaler 无效，因为 Canvas 已经是世界坐标，不涉及屏幕适配。

## 二、RectTransform —— 锚点预设面板

[[UGUI基础]] 已讲锚点和轴心概念，补充快捷操作。

### Anchor Presets（锚点预设面板）

![锚点预设面板](attachments/ugui-anchor-preset.png)

点击 RectTransform 左上角的方框图标（或者 Inspector 里 Anchor 旁的方框），弹出预设面板。

**快捷键**：

| 操作 | 效果 |
|------|------|
| Shift + 点预设 | 同时设置锚点 + 轴心点 |
| Shift + Alt + 点预设 | 同时设置锚点 + 轴心点 + 把物体移过去 |

> 省掉"设完锚点再手动拖 Pos"的操作，非常实用。

### 锚点展开为范围

当 Min ≠ Max 时锚点变成范围，Pos 显示变为 Left/Top/Right/Bottom。场景：UI 背景图撑满全屏 → 锚点设 Min=(0,0) Max=(1,1)，Left/Top/Right/Bottom 都设 0。

## 三、GraphicRaycaster —— 深入

[[UGUI基础]] 已覆盖基本用法，补充两个要点：

### 只检测 UI

GraphicRaycaster 只会对 UI 元素进行射线检测，3D 物体需要 Physics.Raycaster（挂在相机上）。

### Screen Space - Camera 模式下的阻挡

这种模式下，3D 物体（如场景里的角色）可以**阻挡** UI 点击：

1. 给 3D 物体加 Collider
2. 如果 3D 物体挡在 UI 前面 → 射线先打到 Collider → UI 收不到点击

> 想要"角色在前景但 UI 照常可点"，把 UI 相机 Depth 设更大，或者 3D 物体不参与 UI 射线检测。

## 四、EventSystem + StandaloneInputModule

这两个组件创建 Canvas 时自动添加，**几乎不需要手动配置**。

### EventSystem

核心作用：管理输入事件的分发。唯一需要关注的是 **First Selected** —— 设初始选中的按钮，手柄/键盘导航时用。

```yaml
EventSystem:
  First Selected: StartButton  ← 面板打开时默认高亮的按钮
```

### StandaloneInputModule

控制输入映射，默认配置：
- Horizontal = WASD / 方向键 → 导航左右
- Vertical = 上下箭头 → 导航上下
- Submit = Enter → 点击当前选中按钮
- Cancel = Esc → 取消

> 必须和 EventSystem 共存，缺了就无法响应任何 UI 输入。

## 五、Text 富文本

TMP 支持类 HTML 标签，`Rich Text` 勾选后生效：

| 标签 | 效果 |
|------|------|
| `<b>文字</b>` | **加粗** |
| `<i>文字</i>` | *斜体* |
| `<size=50>文字</size>` | 字号 50 |
| `<color=red>文字</color>` | 红色（支持 #RRGGBBAA） |

```csharp
// 代码中拼接
tmpText.text = $"HP: <color=red>{currentHp}</color> / {maxHp}";
```

> 注意：旧版 Text 组件也支持富文本，但新项目都用 TMP。

## 六、RawImage

![Image 组件](attachments/ugui-image-component.jpeg)

和 Image 的区别：

| | Image | RawImage |
|---|---|---|
| 图片类型 | 必须是 **Sprite**（精灵图） | 任意 **Texture**（纹理） |
| UV 控制 | 无 | UVRect 控制裁切区域 |
| 用途 | 常规 UI 图片 | 大图展示、网络下载图片、RenderTexture 显示 |

```csharp
// RawImage 显示 RenderTexture（小地图）
RawImage rawImage = GetComponent<RawImage>();
rawImage.texture = myRenderTexture;
```

## 七、控件深入

> 基础用法见 [[UGUI基础]]，这里补参数细节。

### Button

```csharp
Button btn = GetComponent<Button>();
btn.onClick.AddListener(MyMethod);       // 添加监听
btn.onClick.RemoveListener(MyMethod);    // 取消指定监听
btn.onClick.RemoveAllListeners();        // 取消全部监听
```

### Toggle

```csharp
Toggle toggle = GetComponent<Toggle>();

// 单选框：多个 Toggle 挂同一个 ToggleGroup
ToggleGroup group = GetComponent<ToggleGroup>();
toggle.group = group;

// 允许一个都不选
toggle.group.allowSwitchOff = true;
```

### Slider

| 子节点 | 作用 |
|--------|------|
| Fill Rect | 填充区域（进度条图形） |
| Handle Rect | 滑块区域（拖动的圆钮） |

```csharp
slider.onValueChanged.AddListener(value => {
    hpBar.fillAmount = value;  // 0~1
});
```

### InputField

![InputField组件](attachments/ugui-inputfield.jpeg)

```csharp
InputField inputField = GetComponent<InputField>();
string text = inputField.text;
inputField.onValueChanged.AddListener(value => { });
inputField.onEndEdit.AddListener(value => { });
```

### ScrollView = ScrollRect + Scrollbar

| 属性 | 含义 |
|------|------|
| **Content** | 滚动内容的父对象，它的尺寸有多大 ScrollView 就能滚多远 |
| **Viewport** | 可视区域（Mask 在里面） |
| **Movement Type** | Elastic（弹回）/ Clamped（硬停）/ Unrestricted（无限滚） |
| Scroll Sensitivity | 滚轮灵敏度 |
| Horizontal / Vertical Scrollbar | 关联的滚动条 |

```yaml
典型结构:
ScrollView
  ├── Viewport
  │     └── Content           ← 挂 GridLayoutGroup，尺寸自动撑大
  │           ├── Item 1
  │           ├── Item 2
  │           └── ...
  ├── Scrollbar Horizontal
  └── Scrollbar Vertical
```

### Dropdown

```csharp
// 获取当前选中
int index = dropdown.value;
string label = dropdown.options[index].text;

// 监听变化
dropdown.onValueChanged.AddListener(index => { });
```

> Dropdown 通常关联 Scrollbar 一起使用（选项多时自动出现滚动条）。

## 面试速查

| 问题 | 答案 |
|------|------|
| CanvasScaler 干什么 | 屏幕自适应，ScaleWithScreenSize 最常用 |
| EventSystem 要配什么 | 几乎不用配，First Selected 设初始高亮按钮 |
| RawImage vs Image | RawImage 接受任意 Texture，Image 必须是 Sprite |
| Toggle 怎么变单选框 | 加 ToggleGroup，AllowSwitchOff 控制是否允许一个不选 |
| ScrollView 结构 | ScrollRect + Viewport + Content + Scrollbar |

## 相关笔记

- [[UGUI基础]] — Canvas/RectTransform/布局/循环复用
- [[UGUI进阶技巧]] — 事件接口/Mask/图集/RectTransformUtility
- [[UGUI实战-开始菜单]] — 实操
- [[Camera深入]] — Screen Space Camera 模式下多相机配合
