# unity-learning-notes

Unity + C# 系统性学习笔记，Obsidian 知识库。

> 系统性 Inspector 截图主要以 **Unity 2022.3.62f3c1 LTS + Built-in Render Pipeline** 为基线；[[项目笔记/2D-Shooter/NeonLastStand架构|Neon Last Stand]] 使用 **URP 14.0.12 + 2D Renderer**。先读 [[版本与证据边界]]。

## 结构

```
├── 系统性笔记/
│   ├── CSharp/        # C# 基础 + 进阶
│   └── Unity/         # Unity 核心、物理、UI、渲染、工具
├── 项目笔记/
│   └── 2D-Shooter/    # Neon Last Stand 架构、模块、截图与验证记录
└── .obsidian/         # Obsidian 配置
```

## 主题覆盖

- C#：值类型/引用类型、委托/事件、泛型、LINQ、async/await、GC、反射
- Unity：生命周期、协程、Input System、物理/碰撞/射线、UGUI、光照/阴影、音频、Animator
- 工具：Singleton、DoTween、Tilemap、对象池、场景切换、ScriptableObject、JSON 序列化
- Camera：多相机叠层、Render Texture、Occlusion Culling

## 笔记约定

- 概念关系优先用 Mermaid 图，具体 Inspector 操作使用本地截图。
- 2D / 3D 物理、Built-in / URP / HDRP、Unity 内置 API / Package API 分开记录。
- “编译通过”“Inspector 已配置”“Play Mode 已验证”是三种不同证据，不互相替代。
- 运行截图写明日期、Unity/管线、运行环境、分辨率和证据边界；开发工具画面不当作发布版主视觉。
