Cadenza typesets math written in LaTeX (with [KaTeX](https://katex.org)), either as an **equation** object of its own or **inline**, in the middle of any text.

![A slide with inline math in the text and an equation object, with the LaTeX source, the equation settings and the text marked](images/math-1-equation.png)

## An equation object

Click **Equation** in the toolbar, then edit it in the **Format** inspector:

1. Write the LaTeX source. The equation on the slide updates as you type. This one is

   ```latex
   \text{Extraction} = \frac{\text{TDS} \times m_{\text{drink}}}{m_{\text{coffee}}}
   ```

2. **Size**, **Color** and **Align** set how it looks. With **Fit box to equation** on, the box always matches the equation; turn it off to size the box yourself.

## Math inside text

3. In any text box, table cell or shape, write math between dollar signs: `$x^2$` for math within the line, `$$…$$` for an equation centered on its own line. To write a plain dollar sign, type `\$`.

While you edit the text, the LaTeX source shows; the math is typeset again when you click away.

![The same text while editing, showing the dollar signs and the LaTeX](images/math-2-inline.png)

The **Σ** button in the **Text** section of the inspector inserts `$…$` for you, with the caret inside.

## Some LaTeX to start with

| You write | You get |
| --- | --- |
| `x^2`, `x_i` | superscript, subscript |
| `\frac{a}{b}` | a fraction |
| `\sqrt{x}`, `\sqrt[3]{x}` | square and cube roots |
| `\sum_{i=1}^{n} x_i` | a sum |
| `\int_0^1 f(x)\,dx` | an integral |
| `\alpha \beta \pi \Delta` | Greek letters |
| `\le \ge \ne \approx \times \pm` | ≤ ≥ ≠ ≈ × ± |
| `\text{words}` | upright text inside math |

KaTeX's [list of supported functions](https://katex.org/docs/supported.html) has everything else.
