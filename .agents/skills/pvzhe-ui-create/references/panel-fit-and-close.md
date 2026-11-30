# 战斗内浮层面板：尺寸上限与关闭入口（0.33 实测）

适用于所有自建「CanvasLayer + CenterContainer + PanelContainer」的战斗内 Mod 面板
（CD 开关面板、时停面板、按钮位置面板、出怪倍率面板……）。

## 1. 硬数字：逻辑视口高度恒为 600

宿主 `project.godot`：

```
window/size/viewport_height=600
window/stretch/mode="canvas_items"
window/stretch/aspect="keep_height"      # ← 高度固定，宽度随屏幕比例变
```

⇒ **逻辑视口高度永远是 600**，宽度 = 600 × 屏幕宽高比：

| 屏幕 | 逻辑视口 |
|---|---|
| 20:9 手机（2400×1080 / 1920×864 窗口） | 1333×600 |
| 16:9（1920×1080 / 1620×900 默认窗口） | 1067×600 / 1080×600 |

所以**面板内容高度必须在 ~560 逻辑像素以内**（留 40px 边距），与玩家屏幕分辨率/Pixel 密度无关。

## 2. CenterContainer 不会"居中一个超高的孩子"

`CenterContainer` 的子节点最小尺寸 > 容器时，子节点**不再居中**：它被钉在容器左上、
向右下溢出。表现就是：**标题贴着屏幕上沿，面板底部的「关闭」被推到屏幕外（整颗按钮不可见）**。
这不是按钮没创建 —— 用探针看节点仍在、`visible=true`，只是 rect 在视口外。

实测案例（血条·装填倒计时 1.29.0）：逻辑视口 1333×600，两列内容 **691 逻辑高**，
底部关闭按钮 `rect.y=971.7`（窗口高 864）。加了「图鉴显示冷却」「僵尸显示加成」两个开关 + 小字后
第一次超过 600。

## 3. 配方：关闭入口放标题栏 + 点面板外关闭

```
CanvasLayer(150, ProcessMode=Always)
├── ColorRect(压暗, MouseFilter=Ignore)
├── Button "Backdrop"(全屏, Flat, MouseFilter=Stop, 空 StyleBox → 点面板外关闭)
└── CenterContainer(MouseFilter=Ignore)
    └── PanelContainer(CustomMinimumSize 宽, MouseFilter=Stop)   ← 必须 Stop，否则点面板空白会漏给 Backdrop
        └── VBox
            ├── HBox 标题栏：Label(SizeFlagsHorizontal=ExpandFill, 居中) + Button "关闭"(72×34)
            └── HBox 内容列（1~3 列 VBox）
```

要点：

1. **关闭按钮放标题栏右上角**，永远不要放面板底部 —— 内容一长就最先被挤出屏幕。
2. 遮罩按钮的 `normal/hover/pressed/focus/disabled` 五个 StyleBox 全换成 `StyleBoxEmpty`
   （否则全屏悬浮高亮很吓人）；`Pressed` 里调本面板的隐藏函数。
3. 面板本体 `MouseFilter=Stop`，压缩/内容容器默认也可能是 Stop，但显式写一行最稳。
4. 加全屏遮罩时把原来的 `ColorRect` 压暗层改成 `MouseFilter=Ignore`，点击交给遮罩按钮。

## 4. 行高估算（游戏大主题，0.33 实测）

| 构件 | 逻辑高度 |
|---|---|
| `CheckBox` 一行（font_size=14） | ~47 |
| 说明小字 `Label` font_size=11，一行 | ~14（两行 ~31） |
| VBox separation=4 / HBox separation=24 | 4 / 24 |
| 标题栏（Label 18 + 72×34 按钮） | ~34 |

面板宽 780 时最多放 **3 列 × 230 宽 + 2×24 间距 = 738**（别再往 4 列塞，宽了会顶出 1080 逻辑宽）。
新增开关时先按行数估总高，超 560 就**加列**或删小字，不要继续往下堆。

## 5. 验证（AI 调试桥）

1. 打开面板后 `node name=<关闭按钮节点名>` 取 rect：
   **`rect.y + rect.h` 必须 ≤ 视口高**（桥返回的窗口像素含窗口位置偏移，记得减去窗口左上角）。
2. `shot` 截图逐项核对每个开关都在面板内、最后一行不贴边。
3. 点关闭 → 面板 `visible=false` 且 `paused=false`；再打开一次确认内容仍全（幂等）。
4. 至少测 **1920×864（20:9）** 与 **1620×900（16:9）** 两种窗口；逻辑高度相同，但宽度不同。

案例与证据：工作区 `证据-20261130-CD面板关闭按钮修复\`、`网盘上传包\发布记录-20261130-血条1.29.1-CD面板关闭按钮.md`。
