# Tilemap 瓦片地图

## 一、为什么学 Tilemap

2D 俯视角射击/塔防/平台跳跃的标准场景搭建方案。面试常见：
- "2D 场景怎么搭的？"
- "Tilemap 怎么分层？"
- "瓦片碰撞怎么处理？"

## 二、无美术资源的方案：代码生成纯色瓦片

### 管线

```
Texture2D (纯色像素) → Sprite.Create() → Tile.sprite → Tile Palette 刷地图
```

### 核心 API

#### Texture2D — 纯色纹理

```csharp
Texture2D tex = new Texture2D(32, 32);
Color[] pixels = new Color[32 * 32];
for (int i = 0; i < pixels.Length; i++)
    pixels[i] = Color.green;
tex.SetPixels(pixels);
tex.Apply();  // 提交修改到 GPU，必须调用
```

#### Sprite.Create — 从纹理创建精灵

```csharp
Sprite sprite = Sprite.Create(
    tex,                            // 源纹理
    new Rect(0, 0, 32, 32),        // 裁剪矩形
    new Vector2(0.5f, 0.5f),       // pivot（中心点）
    32                              // Pixels Per Unit
);
```

**Pixels Per Unit 的含义**：

| PPU | 效果 |
|-----|------|
| 32 | 32px = 1 个格子单位，瓦片恰好填满一格 |
| 100 | 32px = 0.32 单位，瓦片比格子小 |
| 16 | 32px = 2 单位，瓦片比格子大 |

> Unity 默认 PPU = 100，但 Tilemap 场景用瓦片实际像素值（32 或 64），保证一格对应一个 Sprite。

**Pivot**：(0.5, 0.5) 是中心对齐格子。

#### Tile 资产（ScriptableObject）

```csharp
Tile tile = ScriptableObject.CreateInstance<Tile>();
tile.sprite = sprite;
```

### 完整代码骨架

```csharp
// Assets/Scripts/Editor/TileGenerator.cs
using UnityEngine;
using UnityEditor;
using UnityEngine.Tilemaps;

public class TileGenerator : MonoBehaviour
{
    [MenuItem("Tools/Generate Tiles")]
    public static void GenerateTiles()
    {
        if (!AssetDatabase.IsValidFolder("Assets/Tiles"))
            AssetDatabase.CreateFolder("Assets", "Tiles");

        CreateTile(Color.green,  "GroundTile");
        CreateTile(Color.gray,   "WallTile");
        CreateTile(new Color(0.6f, 0.3f, 0.1f), "DecoTile");

        AssetDatabase.Refresh();
    }

    static void CreateTile(Color color, string tileName)
    {
        Texture2D tex = new Texture2D(32, 32);
        Color[] pixels = new Color[32 * 32];
        for (int i = 0; i < pixels.Length; i++) pixels[i] = color;
        tex.SetPixels(pixels);
        tex.Apply();
        AssetDatabase.CreateAsset(tex, $"Assets/Tiles/{tileName}_tex.asset");

        Sprite sprite = Sprite.Create(tex, new Rect(0, 0, 32, 32),
            new Vector2(0.5f, 0.5f), 32);
        sprite.name = tileName;
        AssetDatabase.CreateAsset(sprite, $"Assets/Tiles/{tileName}_sprite.asset");

        Tile tile = ScriptableObject.CreateInstance<Tile>();
        tile.sprite = sprite;
        tile.name = tileName;
        AssetDatabase.CreateAsset(tile, $"Assets/Tiles/{tileName}.asset");
    }
}
```

> **注意**：脚本放 `Editor/` 目录（`MenuItem` 和 `AssetDatabase` 都是 Editor API）。

## 三、Tilemap 分层体系

### Grid 是根，Tilemap 是层

```
Grid (网格系统)
├── GroundLayer  (Tilemap)        ← 绿色，无碰撞，最底层
├── WallLayer    (Tilemap)        ← 灰色，有碰撞
│   ├── TilemapCollider2D
│   └── CompositeCollider2D       ← 合并所有瓦片碰撞体
└── DecoLayer    (Tilemap)        ← 棕色，无碰撞，最顶层
```

### 为什么要分层？

| 层 | 职责 | 如果混在一起 |
|----|------|-------------|
| Ground | 地面视觉效果 | 无法单独修改地面 |
| Wall | 碰撞 | 全场景都有碰撞，角色走不动 |
| Deco | 装饰物 | 装饰物也有碰撞 |

分层 = 关注点分离，每个 Tilemap 管一件事。

### 碰撞层配置

WallLayer 上：
- 添加 `TilemapCollider2D`
- 添加 `Rigidbody2D` → Body Type 改为 **Static**
- 添加 `CompositeCollider2D`（自动合并相邻瓦片碰撞体）
- 勾选 TilemapCollider2D 的 **Used by Composite**

## 四、Render Order（层序）

Tilemap Renderer 的 **Order in Layer** 控制层级：

| 层 | Order in Layer |
|----|---------------|
| GroundLayer | 0 |
| WallLayer | 1 |
| DecoLayer | 2 |

数字越大越靠前。

## 五、Tile Palette 操作

1. Window → 2D → Tile Palette
2. 把 Tile 资产拖到 Palette 窗口
3. 选刷子工具在 Scene 窗口画
4. `Shift + 点击` 擦除
5. **画之前确保 Hierarchy 选中的是你要画的层**

## 六、面试总结

| 学到的 | 面试能说 |
|--------|---------|
| `Texture2D` + `Sprite.Create` 程序化生成 | "我们用代码生成纯色 Tile，不用等美术给图" |
| Tilemap 三层分离 | "Ground/Wall/Deco 分层，各自独立管理碰撞和渲染" |
| CompositeCollider2D | "大量 Tile 碰撞用 Composite 合并，减少物理计算" |
| Pixels Per Unit | "PPU = 瓦片像素值，保证一格对应一个 Sprite" |

## 相关笔记

- [[碰撞检测与射线]] — TilemapCollider2D + CompositeCollider2D
- [[UGUI基础]] — Canvas（另一个"画布"概念）
