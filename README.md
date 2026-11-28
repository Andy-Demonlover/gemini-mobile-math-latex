# 数学公式

简体中文 · [English](README.en.md)

**让 Gemini 的数学公式在 iPhone 和 iPad 上更好读。** 这份 Skill 调整 Gemini *生成公式的方式*，比如把分段密度放到独立公式块中。它不是 Gemini App 的渲染补丁。

**使用前后示例：** 同样是求 $Y=e^X$ 的密度，使用前，分段式显示成 `\begin{cases}` 等源码；使用后，实测截图中的大括号和两行条件正常显示。[查看复现题和实测范围](examples/render-checks.md)。

**选择一个版本：** [中文版](skills/format-math-latex-zh/SKILL.md) · [English version](skills/format-math-latex-en/SKILL.md)

[下载 ZIP（GitHub Release）](https://github.com/Andy-Demonlover/gemini-mobile-math-latex/releases/tag/v0.1.0)。解压后导入其中的 `SKILL.md`。

## 使用前后对照

**使用前：** 分段密度显示为 LaTeX 源码。

![使用前：分段密度显示为 LaTeX 源码](assets/piecewise-before.png)

**使用后：** 分段的大括号和两行取值条件都能看到。

![使用后：同一道题的分段密度显示为带大括号的两行公式](assets/piecewise-after.png)

截图裁自同一道题的两次回答，记录的是原版 Skill 的效果。作者另确认中文版发布稿通过复测；英文版尚未单独复测。

## 安装

**推荐：在 Gemini 网页端导入。** 下载对应版本的 `SKILL.md`。到 Gemini 的 **自定义 → Skills → 创建 → 上传**，选择文件并检查说明和指令，再创建。这份 Skill 不附加脚本，不需要额外依赖或 API Key。

**也可在 App 内手动创建。** 进入 **自定义 → Skills → 创建 → 手动创建**，按下面三项填写。不要把 YAML 头部一起贴进「指令」。

| 字段 | 填什么 |
|---|---|
| 名称 | `format-math-latex-zh` 或 `format-math-latex-en` |
| 说明 | 对应文件中 `description` 的文字，不含 `description: >-` |
| 指令 | 对应文件中第二条 `---` 之后的正文 |

[Google 官方安装说明](https://support.google.com/gemini/answer/17094296?co=GENIE.Platform%3DiOS&hl=zh-Hans)

## 试一题

在 Gemini 聊天中输入 `/` 或 `@`（以你的界面为准），选中 Skill，再发这道题：

> 设随机变量 X 服从率参数为 1 的指数分布，令 Y=e^X。请用变量变换法推导 Y 的密度，并把不同取值范围写成一个分段公式。

这是一道根据实测案例整理的复现题，不是原始聊天提示。若想测试自动选用，启用 Skill 后另开对话发同一题，不手动选用。

## 已知限制与反馈

- 作者截图记录了概率论题目中的几处显示改善；也有长等式的右端在截图里没有完整显示。截图不能证明其他模型、设备或每一轮追问都会有相同效果。
- Gemini 根据上下文判断是否自动选用 Skill。如果没有选用，尤其是只问「上一步为什么」时，可以手动选择后重试。
- 如果遇到问题，请在 Issues 里提供**设备与系统、Gemini App 版本或模型、Skill 语言和版本、是否手动选用、复现题、实际显示**。截图请先去掉账号和聊天信息。
