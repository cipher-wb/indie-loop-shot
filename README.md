# indie-loop-shot

Grok Build skill：用独立游戏的**核心循环**约束出图，产出「一图流」**带 HUD 的游戏截图**。

不是 GDD，不是插画，不是挂轴摄影，不是第一人称写实，不是 3A 预告片，不是手工艺品照片贴 HUD。画面必须一眼是**一人能做的风格化独立游戏 framebuffer**，并让旁观者读出正在按什么。画风从大池抽签，禁止把同一套工艺媒介轮换当随机。看起来太难做 = 失败。

## 安装

复制到：

```
~/.grok/skills/indie-loop-shot/
```

Grok TUI 里输入 `/indie-loop-shot`。技能改磁盘后几秒内会进斜杠菜单。

依赖（本机已有即可）：

- Grok Imagine（`image_gen` / `image_edit`）
- 可选：`~/.grok/skills/indie-dossier/`（循环细则；没有也能靠本 skill 的卡片最低集出图）

## 用法

```
/indie-loop-shot
/indie-loop-shot 水墨 攀岩 3 张
/indie-loop-shot 一批探索 全部按你建议来
```

出稿默认写在当前工作区 `_loop-shots/<短名>/`（`cards.md` + `001.jpg`…）。

## 铁律（摘要）

- 先写镜头卡再出图
- 必须有游戏 UI；循环同时写在动作和 HUD 上；能说出正在按什么
- 整帧是游戏 framebuffer，禁止绣绷/软木板/工艺品照片
- 禁止第一人称与过肩电影机位；玩家必须作为画面里的角色出现
- 画风从视觉池抽签，同批不重复媒介族；禁止写实/PBR/3A
- 禁止无 UI 插画；禁止任务日志长句
- 过关看像素，不看 prompt
- 审核拦截换卡，不换说法硬闯

## 许可

MIT
