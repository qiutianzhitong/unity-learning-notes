---
tags:
  - Unity
  - shader
  - urp
  - rendering
---

# Shader 与 URP 基础

> **一句话**：Shader 决定物体"怎么被画出来"（颜色、光照、溶解、描边都是它）；URP 是现代 Unity 的默认渲染管线，Shader 要兼容管线才有 SRP Batcher 合批收益。

## Shader 是什么

Material（材质）= **Shader（画法）** + 参数（颜色、贴图、数值）。Shader 是一段运行在 GPU 上的程序，输入顶点和材质参数，输出每个像素的颜色。

没有 Shader 知识也能用材质，但面试和调优绕不开这三个问题：

| 概念 | 一句话 |
|------|--------|
| 顶点着色器（Vertex） | 算顶点位置、法线、UV，决定"画在哪" |
| 片元着色器（Fragment） | 算每个像素最终颜色，决定"画成什么样" |
| 光照模型 | 兰伯特（漫反射）、半兰伯特、Blinn-Phong（高光）等，描述光如何被表面反射 |

## Built-in vs URP vs HDRP

| | Built-in | URP | HDRP |
|---|----------|-----|------|
| 定位 | 旧默认管线 | 通用现代管线（移动友好） | 高端画质（PC/主机） |
| 性能 | 依赖手动合批 | **SRP Batcher** 自动批量提交同 Shader 物体 | SRP Batcher + 更多高级特性 |
| 灯光 | 4 类 Light | Light + Light2D（2D 专用） | 实时 Area Light 等 |
| 后处理 | 需 Post Processing 包 | **Volume** 框架（Unity 内置） | Volume 框架 |
| 适用 | 老项目/教学 | **新项目默认选它** | 追求画质的 3A 级项目 |

> 同一份 Shader 不能保证三套管线通用；换管线必须重新核对材质表现（见 [[版本与证据边界]]）。[[项目笔记/2D-Shooter/NeonLastStand架构|Neon Last Stand]] 用的就是 **URP 14.0.12 + 2D Renderer**。

## 代码写 Shader 的最小例子（理解结构）

```hlsl
Shader "Custom/UnlitColor"
{
    Properties { _Color ("Color", Color) = (1,1,1,1) }
    SubShader
    {
        Tags { "RenderType"="Opaque" }
        Pass
        {
            CGPROGRAM
            #pragma vertex vert
            #pragma fragment frag
            #include "UnityCG.cginc"

            fixed4 _Color;

            struct appdata { float4 vertex : POSITION; };
            struct v2f { float4 pos : SV_POSITION; };

            v2f vert (appdata v) { v2f o; o.pos = UnityObjectToClipPos(v.vertex); return o; }

            fixed4 frag (v2f i) : SV_Target { return _Color; }
            ENDCG
        }
    }
}
```

不需要背，但要知道：**Properties 定义面板参数、Pass 里 vert/frag 组成一次绘制**。

## 不写代码的现代做法：Shader Graph

- `Create → Shader Graph → URP` 系列模板，可视化连线实现效果；
- 常用效果：溶解（Dissolve，按噪声贴图 + 阈值裁切）、边缘高光（菲涅尔）、扭曲、描边；
- 注意 Shader Graph 生成的 Shader 天然兼容 URP 和 SRP Batcher，这是它比手写 HLSL 更适合项目的另一个原因。

## MaterialPropertyBlock：不实例化材质改参数

直接改 `renderer.material` 会**隐式实例化材质**（每次复制一份，长期内存泄漏）。只影响单个 Renderer 用 **MaterialPropertyBlock**：

```csharp
// [[项目笔记/2D-Shooter/11-渲染、Tilemap、Cinemachine与Timeline|Neon Last Stand]] 的 Boss 溶解实现
var block = new MaterialPropertyBlock();
renderer.GetPropertyBlock(block);
block.SetFloat("_DissolveAmount", 1f);   // 只影响当前 Renderer
block.SetColor("_DissolveColor", Color.white);
renderer.SetPropertyBlock(block);
```

## URP 的 2D 渲染链

- URP 2D Renderer：Sprite 用 **Sprite-Lit 材质**才响应 2D 灯光；
- **Light2D**：Global Light（整体可见度）+ Point Light（局部霓虹层次）；
- 后处理走 **Volume**（Bloom、色差等），用 Volume Profile 资产统一配置；
- Bloom 调节注意：过高会让轮廓和 HUD 糊成一片（[[项目笔记/2D-Shooter/11-渲染、Tilemap、Cinemachine与Timeline|项目笔记]] 的实战警告）。

## 常见误区

1. **改 renderer.material** — 隐式实例化材质，内存泄漏；用 MaterialPropertyBlock；
2. **手写 Shader 不兼容 SRP Batcher** — 合批失效，性能打折；能用 Shader Graph 就别手写；
3. **Built-in 的 Shader 直接搬 URP** — 材质丢失/表现异常，换管线要重核对；
4. **Bloom 拉满** — 画面糊、性能高，后处理要按"信号"适度调节。

## 面试速查

| 问题 | 答案要点 |
|------|----------|
| Shader 是什么 | GPU 上的绘制程序，Material 是 Shader + 参数 |
| URP 为什么默认选它 | 跨平台、SRP Batcher 合批、内置后处理 Volume、官方长期维护 |
| 怎么改单个物体的材质参数 | MaterialPropertyBlock，避免隐式实例化 |
| 2D 灯怎么用 | URP 2D Renderer + Light2D + Sprite-Lit 材质 |

## 相关笔记

- [[光照与阴影]] — 光照基础（Built-in 视角）
- [[合批与DrawCall]] — SRP Batcher 与合批原理
- [[版本与证据边界]] — Built-in / URP / HDRP 的结论边界
- [[项目笔记/2D-Shooter/11-渲染、Tilemap、Cinemachine与Timeline|Neon Last Stand：URP 2D 渲染链]]
