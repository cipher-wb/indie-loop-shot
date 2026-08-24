# indie-loop-shot

Grok Build skill：用独立游戏的**核心循环**约束出图，产出「一图流」**带 HUD 的游戏截图**。

不是 GDD，不是插画，不是挂轴摄影。画面必须一眼是游戏，并让旁观者读出玩家在重复做什么。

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
- 必须有游戏 UI（心/条/栏/准星等至少两类）；循环同时写在动作和 HUD 上
- 禁止无 UI 插画；禁止任务日志长句
- 过关看像素，不看 prompt
- 审核拦截换卡，不换说法硬闯

## 许可

MIT
