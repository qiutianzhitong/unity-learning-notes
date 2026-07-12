# UGUI 实战：开始菜单

## 涉及知识点

Canvas、RectTransform 锚点、TextMeshPro、Button、场景加载

## 操作步骤

### 步骤 1：创建 Canvas

Hierarchy 右键 → UI → Canvas（自动创建 Canvas + EventSystem）
- Render Mode：**Screen Space - Overlay**
- Canvas Scaler → UI Scale Mode：**Scale With Screen Size**
- Reference Resolution：**1920 x 1080**

### 步骤 2：创建开始菜单面板

Canvas 右键 → UI → Panel，设置：
- Rect Transform → Anchor Presets → 按住 Alt 点 stretch-stretch（全屏展开）
- Image 组件 → Color：半透明黑色（R=0, G=0, B=0, A=150）

### 步骤 3：添加标题文字

Panel 右键 → UI → Text - TextMeshPro（第一次使用需 Import TMP Essentials）

设置：
- Text：`俯视角射击`
- Font Size：**72**
- Alignment：居中
- Pos Y：**200**

### 步骤 4：添加开始按钮

Panel 右键 → UI → Button - TextMeshPro
- 宽 300，高 80，Pos Y = **-50**
- 子物体 Text 改为 `开始游戏`，Font Size：**36**
- Button 组件：Interactable 勾选，Transition = Color Tint

### 步骤 5：写开始菜单脚本

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UI;

public class StartMenuController : MonoBehaviour
{
    [SerializeField] private Button startButton;

    private void Start()
    {
        startButton.onClick.AddListener(OnStartClicked);
    }

    private void OnStartClicked()
    {
        SceneManager.LoadScene("SampleScene");
    }
}
```

> **关键点**：
> - `[SerializeField]` 让 private 字段在 Inspector 中可见，外部不能直接赋值（封装性）
> - `onClick.AddListener()` 是代码动态绑定点击事件
> - `SceneManager.LoadScene("SampleScene")` 用场景名字加载，名字必须和 **Build Settings 中的场景名完全一致**

### 步骤 6：绑定脚本 + Build Settings

1. 创建空物体 `MenuController`，挂脚本，拖 StartButton 到 Inspector 的 Start Button 字段
2. File → Build Settings，把 StartMenu 和 SampleScene 两个场景都拖进去
3. 第一个拖进去的是启动场景，确保 StartMenu 在最上面

## 常见坑

1. **点了按钮没反应** → 检查 EventSystem 是否存在，Button 的 Interactable 是否勾选
2. **加载场景报错 "Scene not found"** → 场景名没加到 Build Settings
3. **UI 在不同分辨率下位置偏了** → Canvas Scaler 没设 Scale With Screen Size，或锚点没调好
4. **TMP 文字是紫粉色方块** → 没导入 TMP Essentials

## 相关笔记

- [[UGUI基础]] — Canvas、RectTransform、TextMeshPro、Button 详解
- [[生命周期]] — Start() 方法的使用时机
- [[Singleton 单例模式与 Git]] — GameManager 跨场景
