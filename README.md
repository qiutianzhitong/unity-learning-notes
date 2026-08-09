# unity-learning-notes

Unity + C# 系统性学习笔记，Obsidian 知识库。附 C++/Java 面试对照速查。

> 系统性 Inspector 截图主要以 **Unity 2022.3.62f3c1 LTS + Built-in Render Pipeline** 为基线；[[项目笔记/2D-Shooter/NeonLastStand架构|Neon Last Stand]] 使用 **URP 14.0.12 + 2D Renderer**。先读 [[版本与证据边界]]。

## 结构

```
├── 系统性笔记/
│   ├── CSharp/             # C# 基础 + 进阶
│   ├── Cpp/                # C++ 面试对照（大厂 Unity 向）
│   ├── Java/               # Java 对照（后端沟通 / 八股）
│   └── Unity/              # 核心、物理、UI、渲染音频动画、资源、AI、性能、工具
├── 项目笔记/
│   └── 2D-Shooter/    # Neon Last Stand 架构、模块、截图与验证记录
└── .obsidian/         # Obsidian 配置
```

系统性笔记 Unity 目录按主题分组：

| 分组 | 内容 |
|------|------|
| 核心系统 | 生命周期、协程、输入、对象池、场景切换、Attribute、CharacterController |
| 物理系统 | 刚体与碰撞体、碰撞检测与射线 |
| UI系统 | UGUI 基础/六大组件/进阶/实战 |
| 渲染、音频与动画 | 光照、Camera、Animator、音频事件、Cinemachine/Timeline、Shader/URP、程序化网格 |
| 数据与资源 | ScriptableObject、JSON、PlayerPrefs 存档、Addressables/AssetBundle、接 SDK 与 API |
| 开发工具体系 | Singleton/Git、Tilemap、DoTween、asmdef、UnityTest、Editor 工具 |
| 性能优化 | Profiler、合批与 DrawCall、LOD 与遮挡剔除 |
| 游戏AI与导航 | NavMesh 寻路、FSM 状态机 |

## 主题覆盖

- C#：值类型/引用类型、委托/事件、泛型、LINQ、async/await、GC、反射、设计原则/模式、懒加载
- C++（对照速查）：内存/指针、RAII/智能指针、虚函数、STL、Unity 向面试速答
- Java（对照速查）：equals/集合/异常 IO/并发、后端 REST 词汇
- Unity：生命周期、协程、Input System、物理/碰撞/射线、UGUI、光照/阴影、音频、Animator
- 工具：Singleton、DoTween、Tilemap、对象池、场景切换、ScriptableObject、JSON 序列化、asmdef、测试、Editor 工具
- 资源与数据：PlayerPrefs/存档、Addressables/AssetBundle、资源热更、接 SDK/API（UnityWebRequest）
- 渲染：Shader/URP、Cinemachine/Timeline、程序化网格、后处理（Volume）
- AI：NavMesh、FSM、多阶段 Boss 状态机
- 性能：Profiler、GC Alloc、合批、LOD、遮挡剔除
- Camera：多相机叠层、Render Texture、Occlusion Culling

## 笔记约定

- 概念关系优先用 Mermaid 图，具体 Inspector 操作使用本地截图。
- 2D / 3D 物理、Built-in / URP / HDRP、Unity 内置 API / Package API 分开记录。
- “编译通过”“Inspector 已配置”“Play Mode 已验证”是三种不同证据，不互相替代。
- 运行截图写明日期、Unity/管线、运行环境、分辨率和证据边界；开发工具画面不当作发布版主视觉。
