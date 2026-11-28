# 公式复现与实测记录

## 中文复现题

> 设随机变量 X 服从率参数为 1 的指数分布，令 Y=e^X。请用变量变换法推导 Y 的密度，并把不同取值范围写成一个分段公式。

这是根据截图整理的题目，不是原始提示词的逐字记录。预期密度在 $y>1$ 时为 $1/y^2$，在 $y\le 1$ 时可取 $0$。检查两行条件是否可见、有无源码外露。

## English reproduction prompt

> Let X be exponentially distributed with rate 1 and let Y=e^X. Derive the density of Y using a change of variables, and write it as a piecewise formula.

This prompt is adapted from the screenshots, not the original prompt verbatim. The density is $1/y^2$ for $y>1$ and can be set to $0$ for $y\le 1$. Check that both branches are visible and no raw TeX appears.

## 实测范围 / Test scope

- 主例 / Main example: $Y=e^X$。作者的前后截图中，原先显示为源码的分段密度，在使用原版 Skill 后正常排版。Both screenshots show the `Hydrogen 中` model label.
- 补充例 / Additional examples: $Y=X^2$ 和 $Y=|X|$。正态密度从源码变成了公式，但使用后的截图仍有长等式右端未完整显示。This is not evidence that every long equation fits the viewport.
- 截图来自原版 Skill。作者另确认中文版发布稿通过复测；英文版尚未单独复测。具体设备及系统版本、每轮是否自动选用均未记录。The author reports that the Chinese release version passed the follow-up check. The English version has not been tested separately; device and OS versions and automatic selection were not documented.

## 怎么复查 / How to check

1. 固定设备、模型和题目，在新对话中分别停用 Skill、仅启用、手动选用。Keep device, model, and prompt constant across fresh chats with the Skill off, enabled but not selected, and manually selected.
2. 在同一对话追问「变量变换里为什么要乘反函数的导数绝对值？请用分行公式说明。」For a follow-up, ask “Why do we multiply by the absolute value of the inverse derivative? Please show the derivation over multiple lines.”
3. 分别记录选择证据、渲染、可见范围和数学正确性。Record selection evidence, rendering, visible width, and mathematical correctness separately. If selection cannot be observed, mark it unknown.
