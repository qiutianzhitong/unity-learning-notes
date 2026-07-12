# DoTween 基础

> 免费动画插件，几行代码搞定位移/旋转/淡入淡出/缓动

## 一、安装

Package Manager → Add package from git URL:
```
https://github.com/Demigiant/dotween.git
```

或 Asset Store 搜 "DOTween (HOTween v2)"。导入后运行 Tools → Demigiant → DOTween Utility Panel → Setup DOTween。

## 二、核心概念

Tween = 补间动画。给一个值指定起点和终点，DoTween 自动补中间每一帧。

```csharp
// 1 秒内把 Cube 从当前位置移动到 (0, 3, 0)
transform.DOMove(new Vector3(0, 3, 0), 1f);
```

不需要在 Update 里写 `transform.position = Vector3.Lerp(...)`，一句搞定。

## 三、常用 API 速查

### Transform 动画

| API | 效果 |
|-----|------|
| `transform.DOMove(Vector3, duration)` | 移动 |
| `transform.DOLocalMove(Vector3, duration)` | 本地坐标移动 |
| `transform.DORotate(Vector3, duration)` | 旋转 |
| `transform.DOScale(Vector3, duration)` | 缩放 |
| `transform.DOPunchPosition(Vector3, duration)` | 弹回式位移（击中反馈） |
| `transform.DOShakePosition(duration, strength)` | 抖动（爆炸效果） |

### UI 动画

| API | 效果 |
|-----|------|
| `image.DOFade(float, duration)` | 图片淡入淡出 |
| `text.DOFade(float, duration)` | 文字淡入淡出 |
| `rectTransform.DOAnchorPos(Vector2, duration)` | UI 锚点位移 |
| `rectTransform.DOSizeDelta(Vector2, duration)` | UI 尺寸变化 |

> 注意：`DOFade` 是 CanvasGroup 层面的透明度，不会覆盖 Image.color 的 RGB 通道。

### 数值变化

```csharp
// 血量从满到空，每帧回调更新 UI
DOTween.To(() => currentHP, x => currentHP = x, 0, 0.5f)
       .OnUpdate(() => hpBar.fillAmount = currentHP / maxHP);
```

## 四、Ease（缓动曲线）

```csharp
transform.DOMoveX(5, 1f).SetEase(Ease.OutBounce);  // 弹跳感
transform.DOMoveX(5, 1f).SetEase(Ease.InOutQuad);   // 先加速后减速
```

| 常用 | 感觉 |
|------|------|
| Ease.Linear | 匀速 |
| Ease.OutQuad | 快到慢（UI 入场默认） |
| Ease.OutBack | 先冲过头再弹回 |
| Ease.OutBounce | 弹跳 |
| Ease.OutElastic | 弹簧 |

> 别挨个试，记住三个就行：**Linear（机械运动）、OutQuad（自然过渡）、OutBack（有弹性）**。

## 五、Sequence（动画序列）

多个 Tween 串成流程：

```csharp
Sequence seq = DOTween.Sequence();

seq.Append(transform.DOMoveX(5, 0.5f));          // 1.右移
seq.Join(transform.DORotate(new Vector3(0,180,0), 0.5f));  // 2.同时旋转
seq.AppendInterval(0.3f);                          // 3.等0.3秒
seq.Append(transform.DOMoveX(0, 0.5f));           // 4.回原位
seq.AppendCallback(() => Debug.Log("完成！"));     // 5.回调

seq.SetLoops(3, LoopType.Yoyo);  // 来回3次
```

| 方法 | 效果 |
|------|------|
| Append(tween) | 前一个播完再播 |
| Join(tween) | 跟前一个同时播 |
| Prepend(tween) | 插到最前面 |
| AppendInterval(duration) | 等一段时间 |
| AppendCallback(() => { }) | 执行回调 |
| SetLoops(n, type) | 循环 n 次（-1 无限） |

### LoopType

| 类型 | 效果 |
|------|------|
| Restart | 从头再来 |
| Yoyo | 来回（倒带） |
| Incremental | 每次循环叠加增量 |

## 六、常用设置

```csharp
transform.DOMove(Vector3.up * 3, 1f)
    .SetEase(Ease.OutBack)          // 缓动
    .SetLoops(3, LoopType.Yoyo)     // 循环3次来回
    .SetDelay(0.5f)                 // 延迟0.5秒开始
    .SetRelative()                  // 相对当前位置移动（不加就是绝对坐标）
    .OnComplete(() => { })          // 播完回调
    .OnStart(() => { })             // 开始回调
    .OnKill(() => { })              // 被 Kill 时回调
    .SetUpdate(UpdateType.LateUpdate); // 在 LateUpdate 而非 Update 中更新
```

### SetRelative vs 绝对

```csharp
transform.DOMove(new Vector3(3, 0, 0), 1f);           // 移到世界坐标 (3,0,0)
transform.DOMove(new Vector3(3, 0, 0), 1f).SetRelative();  // 从当前位置向 X 轴移动 3 单位
```

### SetUpdate 时机

| UpdateType | 更新时机 |
|------------|---------|
| Normal | Update（默认） |
| Late | LateUpdate |
| Fixed | FixedUpdate |
| Manual | 手动调 DOTween.ManualUpdate() |

Time.timeScale = 0 时（暂停），DoTween 默认也停。想要忽略时间缩放：
```csharp
.SetUpdate(true)  // 忽略 Time.timeScale
```

## 七、停止与销毁

```csharp
tween.Kill();                        // 停止并销毁单个 Tween
transform.DOKill();                  // 停止该物体上所有 Tween
DOTween.KillAll();                   // 全局停止（切场景时常用）
DOTween.Kill("myId");                // 按 ID 停止
```

### 切场景必须 Kill

场景卸载后 Tween 还在跑 → 报错。在 OnDestroy 或 OnDisable 中：

```csharp
void OnDestroy() => transform.DOKill();
```

或者在 DOTween 设置中勾选 Safe Mode / AutoKill。

## 八、面试速查

| 问题 | 答案 |
|------|------|
| DoTween 是干嘛的 | 补间动画库，几行代码实现位移/旋转/淡入淡出，替代手写 Update 里的 Lerp |
| Append vs Join | Append 等前一个播完再播，Join 同时播 |
| 暂停时 DoTween 还跑吗 | 默认不跑（跟随 Time.timeScale），用 SetUpdate(true) 忽略 |
| 切场景怎么处理 | OnDestroy 里 DOKill()，否则 Tween 引用丢失但还会跑，报异常 |

## 相关笔记

- [[Singleton单例模式与Git]] — GameManager 中调用 DoTween
- [[UGUI基础]] — CanvasGroup + DOFade 做 UI 过渡
- [[生命周期]] — OnDestroy 里 DOKill()
