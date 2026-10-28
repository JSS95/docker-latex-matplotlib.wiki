# How to add nested figures using matplotlib + Inkscape

> This document is written by Claude Code

A common way to make a paper figure is to draw panels with matplotlib, arrange them in Inkscape with extra drawings and labels, and include the result in LaTeX. This page describes a setup in which:

- every piece of text in the figure uses the fonts of the paper,
- math is typeset as LaTeX math,
- text keeps its size, so the layout you design is the layout you get,
- text in the final PDF can be selected, copied and searched.

## The idea

There are three files:

| File | Made by | Contains |
|---|---|---|
| `A.pdf` | matplotlib (`text.usetex`) | a panel, with its text typeset by LaTeX |
| `B.svg` | Inkscape | the layout: your drawings, your labels, and *where* `A.pdf` goes |
| `C.tex` | you | `\includesvg{B.svg}` |

The key point: **`A.pdf` never goes through Inkscape.** `B.svg` holds only a placeholder, a text object that reads `\svgpanel{A.pdf}`. When LaTeX builds `C.tex`, the `svg` package has Inkscape export `B.svg` as a PDF of the drawings plus a `.pdf_tex` file of the text. LaTeX then typesets the text, so the placeholder runs as LaTeX code and includes `A.pdf` as it is. Its embedded fonts, its math and its selectable text all stay intact.

### Why not just import `A.pdf` into Inkscape?

Inkscape converts an imported PDF to SVG, and SVG text keeps only a font name and a string, not the embedded font. So on import you can only choose between:

- **Replace** (substitute fonts): the text stays text but in a different font, and with the setup below LaTeX re-typesets it glyph by glyph and fails, e.g. `Unicode character ξ (U+03BE)`.
- **Draw**: the text becomes paths. It looks right, but it can't be selected or searched in the final PDF.

Exporting the panel as SVG with raw LaTeX strings (`svg.fonttype: none`, `text.parse_math: False`) keeps the text as text, but matplotlib then measures the *source* strings (e.g. `$\mathdefault{10^{-1}}$`), and its automatic layout breaks: axes collapse, axis labels drift, legend boxes blow up.

## Setup

First decide the **text style of your figures**: a font family and a size, e.g. the sans-serif of your paper at 7 pt. The LaTeX and matplotlib settings below must both use that same style. The values marked `<...>` are yours to fill in.

### LaTeX

```tex
\usepackage{svg}
\usepackage{amsmath}

% LaTeX typesets the text of the SVG files, in the text style of the figures.
% The text does not scale with the drawing, so the SVG files are drawn at their
% final size and included unscaled.
\svgsetup{inkscapelatex=true, inkscapearea=page,
  pretex={\fontsize{<size>}{<baselineskip>}\selectfont<family>}}

% svg patches \includegraphics in the files that Inkscape exports, so the
% panels take the original.
\let\svgpanel\includegraphics
```

- `pretex` sets the font and size of all text in the SVG files, e.g. `\fontsize{7pt}{8.5pt}\selectfont\sffamily`. `.pdf_tex` files carry no font size, so all text gets this size unless you write otherwise, e.g. `{\large ...}`, in the text itself.
- `\let\svgpanel\includegraphics` is required: inside the exported `.pdf_tex`, `svg` redefines `\includegraphics` to include only the SVG's own PDF and ignores the file name. A plain `\includegraphics{A.pdf}` in the SVG silently includes nothing.
- The build needs Inkscape on `PATH` and `pdflatex --shell-escape`.

### matplotlib

Make the panel text look like the figure text: the same family, size and math. Load in `text.latex.preamble` the font packages of your paper that matter for figures, i.e. the ones that set the chosen family and the math font:

```
font.size: <size, in pt>
font.family: <family>
text.usetex: True
text.latex.preamble: \usepackage[T1]{fontenc}<font packages of the paper>\usepackage{amsmath}
```

For example, a paper that uses `mathptmx` for math and the default sans-serif (Computer Modern Sans) for figures:

```
font.size: 7
font.family: computer modern sans serif
text.usetex: True
text.latex.preamble: \usepackage[T1]{fontenc}\usepackage{mathptmx}\usepackage{amsmath}\let\mathdefault\mathsf
```

- **Check which fonts your paper really uses.** A font package may change only the serif family, or change the sans-serif family only when it is given an option. Add `\typeout{\rmdefault, \sfdefault, \familydefault}` to the paper and read the log.
- `font.family` decides the font command that matplotlib wraps around all text: `serif` gives `\rmfamily`, `sans-serif` gives `\sffamily`. With `text.usetex`, matplotlib accepts the generic families and a few named fonts, e.g. `computer modern sans serif` or `helvetica` (the latter loads `helvet`).
- **Sans-serif figures:** matplotlib writes tick numbers as `$\mathdefault{...}$`, so they come out in the math font, which is usually serif. `\let\mathdefault\mathsf` makes them sans-serif like the rest of the text. Leave it out for serif figures.
- `#` starts a comment in `matplotlibrc`, even inside `text.latex.preamble`. Don't use `#1`, e.g. in `\renewcommand`; use `\let` instead.

**If you use `siunitx`:** by default, `\SI{5}{\milli\meter}` is typeset in the math font. For units in the font of the surrounding text, add `\usepackage{siunitx}\sisetup{mode=text,reset-text-family=false}` to `text.latex.preamble`, and `\sisetup{mode=text,reset-text-family=false}` to `pretex`.

## Making a figure

### 1. Draw the panel

Save it as PDF at the size it will have in the paper, in inches:

```python
fig, ax = plt.subplots(figsize=(<width>, <height>))
...
fig.savefig("figures/A.pdf")
```

### 2. Lay out `B.svg` in Inkscape

1. Set the document size to the final size of the figure, e.g. the column width or the text width of the paper.
2. Add a layer, e.g. `guide`, and import `A.pdf` into it (**Draw** is fine, since this copy is only for the layout). Place it where the panel should go. Then **hide the layer**: hidden layers are not exported. Keep this layer **at the top** of the layer list: with Inkscape 1.1, a hidden layer below other layers drops everything above it from the export.
3. On a **visible layer**, at the **lower-left corner** of the guide copy, add a **left-aligned** text object. Don't put it in the hidden layer, or it won't be exported either:
   ```
   \svgpanel{figures/A.pdf}
   ```
   The baseline and start of the text become the lower-left corner of the panel. Inkscape sets `\tabcolsep` to 0 in its export, so no offset is needed. The path is relative to the directory of the main `.tex` file, not to the SVG.
4. Add your own drawings and labels on the visible layers. Labels are ordinary text objects. Write math as `$\alpha_\text{max}$`.

Inkscape shows the placeholder and the labels as their LaTeX source. Use the guide copy to judge the layout.

### 3. Include it

```tex
\begin{figure}
\centering
\includesvg{figures/B.svg}
\caption{...}
\end{figure}
```

Don't pass `width=` or `scale=`: the drawing would scale, but the text would not.

## Rules for the text in Inkscape

- **Font size:** set it to the size in `pretex`, so that what you see is close to what you get. The font family you pick in Inkscape doesn't matter for the output.
- **Alignment:** the alignment (left, center or right) is the anchor that LaTeX keeps. The width of LaTeX's text differs from Inkscape's preview, so choose the anchor on purpose.
- **Unicode symbols:** write `$\xi$`, `$\leq$` and so on, not `ξ` or `≤`.
- **`%`:** write a bare `%`. Inkscape escapes it to `\%` itself, so `\%` would become `\\%` and break the build.
- **Avoid scaling text objects or using flowed text.** Change the font size instead. Rotation is fine.

## Updating a panel

LaTeX includes the current `A.pdf` every time it builds. You don't need to touch `B.svg` when a panel changes, unless its size changes. In that case, re-import the guide copy and move the placeholder.

If your build tool tracks dependencies (e.g. make), make the paper depend on the panel PDFs, since they are no longer prerequisites of the SVG.

## Troubleshooting

| Symptom | Cause |
|---|---|
| `LaTeX Error: Unicode character ξ (U+03BE)` | Text imported from a PDF (or typed as Unicode) is still a text object in the SVG. Delete it or convert it to paths, and place the panel with `\svgpanel`. |
| The whole figure is empty | The hidden layer is below the other layers (seen with Inkscape 1.1). Move it to the top. |
| The panel is missing; nothing else is wrong | The placeholder uses `\includegraphics` instead of `\svgpanel`, or it is in the hidden layer. |
| The panel is shifted | The placeholder is not left-aligned, or not on the lower-left corner of the guide copy. |
| Labels are too large or too small for the drawing | The SVG is included with `width=` or `scale=`, or it isn't drawn at the final size. |
| `File ended while scanning use of \put` | A label contains `\%`. Write `%`. |
| Tick numbers are serif in a sans-serif panel | `\let\mathdefault\mathsf` is missing from `text.latex.preamble`. |
| Something in the guide layer appears in the paper | The layer is not hidden. |

## Tested with

Inkscape 1.1.1, the LaTeX `svg` package with pdflatex (TeX Live 2025), and matplotlib 3.11. Other versions may behave differently, in particular the export of Inkscape.
