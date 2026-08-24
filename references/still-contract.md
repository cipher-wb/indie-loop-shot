# 可玩截图合同

一张图必须让人觉得「这是正在运行的、一人能做出来的独立游戏截图」。
不是概念图、电影静帧、挂轴摄影、宣纸静物、说明书、第一人称写实、3A 预告片。

本 skill 的用途是**找独立游戏创意**。画面太难做（写实、电影级、工作室大作）= 找错了对象。

## 画面里必须同时有

- 玩家是谁：必须是**画面里可见的角色/载具/棋子**，不能是「我就是摄像机」
- 所在空间（可走 / 可抓 / 可放 / 可躲）
- **这一帧**正在发生的动词
- **游戏 UI**（硬性，见下节）
- 至少一种系统线索（选择、资源、探测、失败将至）

## 游戏 UI（硬性）

没有 HUD 的插画一律作废，即使水墨再像。

每张图至少 **两类** 可见 UI，且其中一类必须报循环零件（体力、选中、路线、物品）：

| 算 UI | 不算 UI |
|---|---|
| 心/点体力槽、空心条（不要数字） | 纯画面、无任何叠加 |
| 快捷栏、物品槽、技能圆 | 博物馆挂轴、宣纸摄影 |
| 准星、交互菱形、选中高亮 | 角落一枚闲章当装饰 |
| 小地图色块、指南针环 | Step 1/2/3 图例、任务日志长句 |
| 世界内物件当 UI（浮标、令牌、绳）**且**另有一角 HUD | GAME OVER / PRESS / TURN 14 等字 |

Imagine 容易把字写错：prompt 里点名 **icon-only / shape HUD**，不要点名英文单词。出了乱码字就 `image_edit` 改成图标，**不要**把整个 HUD 擦掉。准星可以用在侧面/俯视射击，不能配第一人称手部。

## 机位（硬性）

玩家必须作为**被看见的角色**出现。机位只许从这里选：

| 允许 | 禁止 |
|---|---|
| 侧面横版 / 房间切片 | 第一人称、FPS、VR、驾驶舱第一人称 |
| 俯视 / 顶视 | 玩家的手、枪、手电筒填满前景 |
| 等距 / 2.5D / 四分之三正交 | 过肩电影机位、大作预告跟拍 |
| 简易跟随，但全身或大半身可见 | 实拍街景/浴室/巷道的「我在走」 |

用户点名第一人称：改成侧面、俯视或等距，角色仍做同一个动词。不要按 FPS 出图。说明本 skill 用来找独立创意。

## 造像预算（硬性）

风格 = 整帧怎么被画出来，不是滤镜。媒介要吃进世界 **和** HUD（条、心、槽也是同一套笔触）。

过关测试：一个熟练独立作者 / 一两个人，用常见工具看起来做得出这一帧。做不出 = 作废。

| 允许（个人独立） | 禁止（3A / 写实） |
|---|---|
| 像素、水墨、木刻、剪纸、黏土、毡、水粉 | 照片、PBR、影视级调色、胶片颗粒大作 |
| 简单手绘 3D、低面、体素、纸剧场 | 摄影测量场景、皮肤毛孔、电影灯光 |
| 有限色板、手工笔触清楚可见 | Unreal/Nanite/光线追踪气质、8K 写实 |

允许精致，不允许「这游戏看起来要一个电影团队」。不要点名商业成作。用户点名写实/3A：改成表里最接近的风格化媒介，不要按大作出图。

## Prompt 骨架

4–6 句自然英文：

1. `Authentic in-engine screenshot of a solo-made stylized indie {类型} game, visible on-screen player character, {允许机位}, visible icon HUD. Not first-person, not photoreal, not AAA, not cinematic Unreal, not concept art, not a painting on a wall.`
2. 正在发生的动词 + **画面里的角色** + 空间
3. 整帧造像系统（点名一种允许媒介：pixel / ink-wash-as-picture-making / clay / paper / gouache / simple painted low-poly）
4. 镜头只写允许机位：side-scrolling / top-down / isometric / 2.5D / three-quarter orthographic. 禁止写 first-person、FPS、over-the-shoulder、player's hands。
5. **点名两类 HUD**（例：bottom stamina pips + highlighted climb hold; corner heart icons + hotbar）
6. `Icon-only HUD, no readable words, numbers, logos, or quest text. Handmade indie look a single developer could ship.`

正面写要有什么。整帧必须是该媒介。禁止：写实照片角落摆一张水墨。Prompt 里不要出现 photoreal / PBR / Unreal / ray tracing / 8K / cinematic AAA / first-person。

## 像素验收

作废重画：

- 无游戏 UI
- 看起来是插画/挂轴/静物，不是截图
- 概念图构图（无人称、无互动）
- 第一人称：只能看见手/枪/准星贴脸，看不见角色
- 过肩电影机位、预告片跟拍
- 写实/PBR/照片世界、3A 大作感（即使有 HUD）
- 媒介合同失败
- 伪差异（只换颜色/天气/衣服）

乱码字：`image_edit` 去字留图标 HUD。Imagine 429 缩小并发。审核挡住换卡，不改写绕过。

## 批量差异

新卡至少改 3 项：类型、镜头、媒介、空间、色彩、光照、UI 形态、玩法视觉化。一批约 30/50/20。
