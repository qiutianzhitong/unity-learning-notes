# Camera 深入

> 不止是"画面从哪看"——Clear Flags、Culling Mask、Depth、多相机叠层、Render Texture

> 【版本边界】下图和本文 `Clear Flags + Depth` 方案以 **Unity 2022.3 + Built-in Render Pipeline** 为基线。URP 应优先使用 Base / Overlay Camera Stack，字段名称也不同。

![[assets/unity-2022-camera-inspector.png]]

## 一、Camera 核心属性速查

| 属性 | 含义 | 常用值 |
|------|------|--------|
| Clear Flags | 没像素的地方用什么填充 | Skybox / Solid Color |
| Background | Clear Flags=Solid Color 时的颜色 | — |
| Culling Mask | 渲染哪些 Layer | Everything / 自定义 |
| Projection | 透视还是正交 | Perspective / Orthographic |
| Field of View | 透视相机的视野角 | 60（默认） |
| Size | 正交相机的半高 | 5（默认） |
| Clipping Planes | 渲染范围 near~far | near=0.3, far=1000 |
| Depth | 渲染优先级（多个相机时） | 越大越后渲染（盖在上面） |
| Target Texture | 渲染到 Texture 而非屏幕 | Render Texture 资源 |
| Viewport Rect | 占屏幕的比例和位置 | x,y,w,h 归一化 0~1 |

### Built-in 与 URP 不要混用教程

| 目标 | Built-in | URP |
|---|---|---|
| 清屏方式 | `Clear Flags` | Base Camera 的 Background Type、Overlay 的 Clear Depth |
| 多相机叠加 | `Depth` 决定先后，后画相机可用 Depth Only | Base Camera 的 Stack 中加入 Overlay Camera |
| 过滤对象 | `Culling Mask` | 两者都有 `Culling Mask`，但配置位置不同 |

判断项目管线：Camera Inspector 出现 `Rendering Path`、`Clear Flags`、`Depth`，通常是 Built-in；出现 `Render Type: Base/Overlay` 和 Stack，则是 URP。

## 二、Clear Flags —— 没东西的区域画什么

```
相机渲染流程：先清空画面 → 再画物体 → 最终显示
```

| Clear Flags | 效果 | 用途 |
|-------------|------|------|
| **Skybox** | 没物体的区域显示天空盒 | 3D 场景默认 |
| **Solid Color** | 没物体的区域显示纯色 | 2D 游戏、Loading 界面 |
| **Depth Only** | 不清空，叠在前一个相机的画面上 | 武器相机、UI 叠加 |
| **Don't Clear** | 完全不清理 | 几乎不用，会残影 |

### Depth Only 详解

主相机 Skybox → 副相机 Depth Only（只画武器层）→ 武器叠在场景上。

```yaml
主相机：Clear Flags = Skybox, Depth = -1, Culling Mask = Everything except Weapon
武器相机：Clear Flags = Depth Only, Depth = 0, Culling Mask = Weapon
```

武器相机不清屏，直接画到主相机已渲染的画面上，因此武器模型**视觉上**不会被墙面遮挡。它不等于 gameplay 碰撞已解决：枪口射线、角色与墙的距离、武器动画仍要单独处理。

## 三、Culling Mask —— 选择性渲染

给不同 GameObject 设不同 Layer，相机只渲染指定 Layer：

```
GameObject:
  Environment → Layer "Environment"
  UI_3D      → Layer "UI3D"
  Weapons    → Layer "Weapon"

主相机 Culling Mask: Environment + UI3D（不渲染 Weapon）
武器相机 Culling Mask: Weapon（只渲染武器）
```

设置方式：Inspector 里勾选 Layer 名，或在代码中：

```csharp
// 只渲染 Default 层
camera.cullingMask = 1 << LayerMask.NameToLayer("Default");

// 渲染 Default + UI
camera.cullingMask = (1 << 0) | (1 << 5);

// 排除某层
camera.cullingMask &= ~(1 << LayerMask.NameToLayer("Weapon"));
```

## 四、Depth —— 多相机叠层顺序

Depth 值越大，越后渲染，画在越上面：

```
Depth -2: 背景相机（天空/远景）   ← 先画
Depth -1: 主相机（场景）          ← 中间
Depth  0: 武器相机（Clear Flags=Depth Only）  ← 后画，叠在上面
Depth  1: UI 相机                ← 最后画，最上层
```

## 五、Projection —— 透视 vs 正交

| | Perspective（透视） | Orthographic（正交） |
|---|---|---|
| 近大远小 | ✅ | ❌ |
| 远近感 | 有 | 无 |
| FOV | 控制视角宽度 | 无 |
| Size | 无 | 控制视野半高 |
| 用途 | 3D 游戏 | 2D、策略、小地图 |

```csharp
// 代码切换
Camera.main.orthographic = true;          // 正交
Camera.main.orthographicSize = 5f;        // 正交视野大小
Camera.main.fieldOfView = 60f;            // 透视 FOV
```

### Point of Interest FOV 计算公式

```csharp
// 已知物体高度 H 和相机距离 D，求刚好装下的 FOV
float fov = 2f * Mathf.Atan2(objectHeight / 2f, distance) * Mathf.Rad2Deg;
```

## 六、Viewport Rect —— 分屏 / 小地图

```csharp
// 四分屏（玩家 1，左上角）
camera.rect = new Rect(0, 0.5f, 0.5f, 0.5f);  // x, y, w, h 归一化

// 右下角小地图
camera.rect = new Rect(0.75f, 0.75f, 0.25f, 0.25f);
```

属性都是归一化值（0~1），实际像素 = 屏幕分辨率 × rect。

## 七、Render Texture —— 渲染到纹理

把相机画面输出到一张纹理，用在别处：

```
相机 → Target Texture = RenderTexture → 放到 UI RawImage 显示
```

用途：
- 小地图（俯视相机 → RenderTexture → UI 角落显示）
- 监控画面（无人机视角 → 屏幕里的小窗口）
- 角色预览（角色选择界面）

```csharp
public RenderTexture renderTexture;
public Camera miniMapCamera;
public RawImage miniMapDisplay;

void Awake()
{
    renderTexture = new RenderTexture(256, 256, 16);
    miniMapCamera.targetTexture = renderTexture;
    miniMapDisplay.texture = renderTexture;
}

void OnDestroy()
{
    miniMapCamera.targetTexture = null;
    miniMapDisplay.texture = null;
    renderTexture.Release();
    Destroy(renderTexture);
}
```

如果尺寸固定，优先在 Project 中创建 Render Texture 资产并通过 Inspector 引用，生命周期更直观；只有分辨率需要动态变化时再考虑运行时创建。

## 八、Occlusion Culling（遮挡剔除）

相机看不到的物体不渲染：

- 被墙挡住且满足遮挡烘焙条件的静态物体 → Occlusion Culling 可剔除
- 在相机视锥体外的物体 → Frustum Culling 处理
- 超过 Far Clip Plane 的物体 → 裁剪平面处理

开启步骤：
1. Window → Rendering → Occlusion Culling
2. 点 Bake（计算场景静态遮挡数据）
3. Camera 上勾 Occlusion Culling（默认已勾）

> 需要遮挡和被遮挡的物体都标记为 Static（Occluder Static / Occludee Static）

### 和 Frustum Culling 的区别

| | Frustum Culling | Occlusion Culling |
|---|---|---|
| 剔除逻辑 | 视野外的不画 | 被挡住的不画 |
| 需要烘焙 | 不需要 | 需要 |
| 开销 | 低 | 高一点 |
| 适用 | 所有项目 | 室内场景效果明显 |

## 九、多相机实战案例

### 案例1：武器不穿墙（FPS 标配）

```
主相机：Clear Flags=Skybox, Depth=-1, Culling Mask=All except Weapon
武器相机：Clear Flags=Depth Only, Depth=0, Culling Mask=Weapon only, FOV 跟主相机一致
```

### 案例2：UI 叠加 3D 世界

```
主相机：Clear Flags=Skybox, Depth=-1
UI 相机：Clear Flags=Depth Only, Depth=0, Culling Mask=UI
Canvas：Render Mode = Screen Space - Camera, Render Camera = UI 相机
```

### 案例3：小地图

```
主相机（透视）：正常场景渲染
小地图相机（正交）：Top-Down, Target Texture = RenderTexture, Depth=1
UI Canvas RawImage 显示 RenderTexture
```

## 十、面试速查

| 问题 | 答案 |
|------|------|
| Clear Flags 四种分别干什么 | Skybox/Solid Color/Depth Only（叠层）/Don't Clear |
| Culling Mask 干什么 | 相机只渲染指定 Layer，性能优化 + 特殊效果 |
| 武器不穿墙怎么实现 | 两个相机，武器相机 Depth Only 叠在场景上 |
| Render Texture 用途 | 小地图、监控画面、角色预览 |
| Occlusion Culling 是什么 | 用预计算遮挡数据剔除被遮挡对象；收益要用 Profiler / Frame Debugger 验证 |
| Depth 属性 | 多相机渲染顺序，越大越后画 |

## 相关笔记

- [[光照与阴影]] — 阴影和相机视锥体的关系
- [[UGUI基础]] — Canvas Render Mode 和相机配合
- [[版本与证据边界]] — Built-in / URP / HDRP 的知识适用范围
