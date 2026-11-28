# Mobile Math LaTeX

[简体中文](README.md) · English

**Make Gemini's math easier to read on iPhone and iPad.** This Skill changes how Gemini *writes* LaTeX: for example, it puts a piecewise density in its own display block. It does not modify the app's renderer.

**Before and after:** In the same probability exercise about the density of $Y=e^X$, the piecewise result showed raw LaTeX such as `\begin{cases}` before using the Skill. With the Skill, the brace and both conditions rendered in the author's screenshot. [See the reproduction prompt and test notes](examples/render-checks.md#english-reproduction-prompt).

**Choose one version:** [中文](skills/format-math-latex-zh/SKILL.md) · [English](skills/format-math-latex-en/SKILL.md)

[Download a ZIP from GitHub Releases](https://github.com/Andy-Demonlover/gemini-mobile-math-latex/releases/tag/v0.1.0). Unzip it and import the included `SKILL.md`.

## Before and after

**Before:** The piecewise density appeared as raw LaTeX.

![Before: the piecewise density appears as raw LaTeX](assets/piecewise-before.png)

**After:** The brace and both conditions are visible.

![After: the same piecewise density shows a brace and two readable branches](assets/piecewise-after.png)

These crops show two answers to the same exercise using the original Skill for the second answer. The author reports that the Chinese release version passed the follow-up check; the English version has not been tested separately.

## Installation

**Recommended: import on Gemini web.** Download the `SKILL.md` for your preferred language. In Gemini, go to **Customize → Skills → Create → Upload**. Select the file, review its description and instructions, then create the Skill. This Skill includes no scripts and requires no extra dependencies or API key.

**On the app: create it manually.** Go to **Customize → Skills → Create → Create manually**, then fill in the three fields below. Do not include the YAML header in the Instructions field.

| Field | What to use |
|---|---|
| Name | `format-math-latex-en` or `format-math-latex-zh` |
| Description | The text in the file's `description` field, without `description: >-` |
| Instructions | The Markdown body after the second `---` line |

[Google's installation instructions](https://support.google.com/gemini/answer/17094296?co=GENIE.Platform%3DiOS&hl=en)

## Try it

In a Gemini chat, type `/` or `@`, depending on your interface. Select the Skill and send:

> Let X be exponentially distributed with rate 1 and let Y=e^X. Derive the density of Y using a change of variables, and write the result as a piecewise formula.

This prompt is adapted from the screenshot example; it is not a transcript of the original prompt. To try automatic selection, enable the Skill and send the same question in a new chat without selecting it manually.

## Limits and feedback

- The author's screenshots show rendering improvements in several probability examples, but the right ends of some long equations are still not fully visible. These examples do not establish compatibility across devices, models, or follow-up messages.
- Gemini selects Skills based on context. If the Skill is missed, especially on a brief follow-up, select it manually and try again.
- For a useful Issue, include your **device and OS, Gemini app version or model, Skill language and version, whether you selected it manually, the prompt, and what appeared**. Remove personal information from any screenshot.
