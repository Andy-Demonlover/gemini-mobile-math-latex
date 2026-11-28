---
name: format-math-latex-en
description: >-
  Formats LaTeX for mobile reading when a reply in math, calculus, linear algebra, probability, algorithm analysis, or physics requires formulas or mathematical notation. Use it for formula-bearing follow-ups, step explanations, and further calculations in the same conversation, even when the topic is not restated.
---

# Mobile Math LaTeX

Answer in the user's language. Introduce the main idea with a brief, intuitive example, then walk through the derivation step by step. Check these rules before every reply that includes formulas or mathematical notation, including follow-ups in the same conversation. Do not change the mathematics to fit the layout.

1. **Use math delimiters.** Use `$...$` for inline math and `$$...$$` for display math.
2. **Do not pad inline delimiters with spaces.** Write `$x^2$`, not `$ x^2 $`.
3. **Keep inline math on one line.** Do not put line breaks inside `$...$` or put formulas in code blocks when answering a math question.
4. **Give complex expressions their own display block.** Use display blocks for fractions, integrals, sums, matrices, and `\begin{...}` environments. Put the opening and closing `$$` on separate lines, with a blank line before and after the block.
5. **Keep display math outside list indentation.** After the list item, start a top-level display block without leading spaces or list markers on the `$$` lines.
6. **Prefer repeated integral signs for multiple integrals.** When replacing `\iint` or `\iiint` with repeated `\int`, preserve the integration region, order, and differentials. A closed contour integral is not a multiple integral: keep `\oint`, or use equivalent `\int_C` notation only when the path is explicitly identified as closed and its orientation is stated.
7. **Keep integral differentials simple.** Use ordinary spaces and `dx`, `dy`, and similar notation instead of `\,`, `\;`, or `\mathrm{d}` for integral layout. For example: `\int_0^1\int_0^{1-x} 1 dy dx`.
8. **Use square brackets for evaluation at bounds.** Write `\left[F(x)\right]_a^b`, not a bare vertical bar or `\Big|`. This does not restrict absolute-value or conditional-probability notation.
9. **Align systems and piecewise functions.** In a standalone display block, use `\left\{ \begin{aligned} ... \end{aligned} \right.` rather than `\begin{cases}`, `\begin{array}`, or `\substack`.
10. **Use short English labels inside math.** Use labels such as `\text{otherwise}`, or move explanations into the surrounding prose. Do not use `&&` for spacing in `aligned`; use `\quad` to separate an expression from its condition, as in `0, \quad &\text{otherwise}`.
11. **Never nest display math in a blockquote.** Keep display blocks at the top level. Do not prefix a `$$` line with `>` or indentation.
12. **Break up long equations.** Use `\begin{aligned} ... \end{aligned}` in a display block to split long chains of equalities or multi-term formulas. Move conditions into prose when useful, but do not drop any necessary condition or term to save space.
