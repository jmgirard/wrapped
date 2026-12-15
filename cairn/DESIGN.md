# Design

_Seeded by `/cairn-init` on 2026-10-24 from SCOPE.md, the design scope written
before cairn. Nothing here is elicited yet. Refine it with `/design-interview`._

## Purpose & Scope

wrapped is a Quarto filter extension that lets body text flow around a figure.
One markdown syntax gives a wrapped figure in HTML, PDF through LaTeX, PDF
through Typst, and Word. It answers quarto-cli feature request #376. No
extension in the community index did this (observed 2026-10-24). Users will
install it with `quarto add jmgirard/wrapped`.

**Goals.**

- Wrap text to the left or right of one captioned figure. The figure keeps
  its number, caption, and `@fig-` links. A `#tbl-` table float wraps the
  same way in all four formats, except a raw LaTeX table in LaTeX (D-021,
  D-022, D-024, D-025, corrected M038, M039, M040, M041).
- Wrap text around an uncaptioned image.
- Use one width value for all formats.
- In a format or context that cannot wrap, keep a normal figure and warn
  once: once for each render in a format, once for each figure in a
  context, and once for a code cell that makes more than one figure, in a
  context or not (corrected M003, M014, M018). In LaTeX, also once for
  each wrapped table float that holds raw LaTeX (D-024, corrected M038,
  M039, M040, M041).

**Non-goals for version 1.**

- Raw LaTeX tables from R packages: a raw LaTeX table (gt, kableExtra,
  tinytable) in LaTeX keeps its normal layout (D-024). A raw Word XML
  table (gt, flextable) wraps in Word (D-025, corrected M041). Table
  floats that Pandoc writes wrap
  in all four formats; in LaTeX the filter rewrites Quarto's `longtable`
  as a `tabular`, since `wraptable` cannot hold a `longtable` (corrected
  M039, M040).
- Subfigure panels (`layout-ncol`, `layout`).
- Code listings and callouts.
- A figure in the middle of a paragraph. The figure anchors where it appears
  in the source, which is between blocks.

**Distribution.** Public. Each version gets a `v<version>` tag and a GitHub
release with notes from commit subjects. The version lives in
`_extensions/wrapped/_extension.yml` and rises at release. The
documentation site's source is `docs/`, rendered with `quarto render docs`.
`.github/workflows/docs.yml` checks its layout and publishes it from `main` to the `gh-pages`
branch, which GitHub Pages serves at https://jmgirard.github.io/wrapped/.
`README.md` is a short page that points to the site (corrected M024).

**Quarto version.** `quarto-required: ">=1.9.36"`. Quarto 1.9.36 is the first
stable release whose source has the loader for an extension's
`typst/packages` folder (`references/wrap-mechanisms.md`, open questions).
The spikes ran only on Quarto 1.10.19. Since M035, `verify.yml` runs
`tests/verify.py` on Quarto 1.9.36 as well as on the release channel, and
the full suite passed on 1.9.36 on macOS (M035 work log). Releases between
1.9.36 and the release channel get no CI run. One set of snapshots must
pass under both runs. If a later Quarto writes output that 1.9.36 cannot
match, or a change needs a later Quarto, raise the floor to the lowest
release that passes, as M035 chose over keeping old releases. A floor
change edits `quarto-required`, the matrix entry in `verify.yml`, the
install text in `README.md`, `docs/index.qmd`, and `docs/get-started.qmd`
(with its `docs/_freeze/` file), this paragraph, the Conventions line on
tests, and PROFILE.md's verify slot.

### Syntax

HTML output, PDF through LaTeX, PDF through Typst, and Word implement this
syntax (corrected M006).

Captioned figure, image form:

```markdown
![Mean ratings by condition.](ratings.png){#fig-ratings .wrap-right width="40%"}

The paragraph after the figure wraps around it.
```

Captioned figure, div form:

```markdown
::: {#fig-ratings .wrap-left width="35%"}
![](ratings.png)

Mean ratings by condition.
:::
```

Uncaptioned image: `![](logo.png){.wrap-right width="20%" fig-alt="Lab logo"}`.
The same image as the only content of a link, with the link alone in its
paragraph, wraps and keeps its link:
`[![](logo.png){.wrap-right}](https://example.com)` (corrected M031).

Figure from a code cell: `#| classes: wrap-right` beside `#| fig-cap:`. The
class lands on the cell's enclosing div, not on the figure node, and the
filter carries it to the figure (`references/wrap-mechanisms.md`, S1; D-001).
knitr puts a cell's `#| width:` and `#| wrap-gap:` on the cell div, and a
table float gets them too. A cell's one figure float does not, so
`cell_div` carries the gap to that figure, whose width comes from
`#| out-width:`; a figure cell's `#| width:` warns (corrected M043).

| Attribute | Values | Default | Notes |
|---|---|---|---|
| `.wrap-left`, `.wrap-right` | class | none | Turns wrapping on and picks the side. |
| `width` | percent of text width (in Typst with `columns:` set, of column width), or an absolute length | `40%` | Width of the figure box, caption included. |
| `wrap-gap` | length | `1em` | Space between the figure and the text. A gap below zero takes the default with a warning (corrected M012). |
| `wrap-lines` | integer | auto | LaTeX only. The most narrowed lines; a stop block ends the wrap earlier (changed M007, D-007). After a smaller value than the height needs, the stop block starts below the figure in body text (changed M025, D-015). |

Document or project defaults go under one metadata key:

```yaml
wrapped:
  width: 35%
  gap: 0.75em
  breakpoint: 576px   # HTML: at this width or narrower, figures stop floating
```

Any other key under `wrapped:` is ignored with a warning, and `wrap-gap`
there names `gap` (D-027, corrected M043).

Stop rule: the figure, or a table float (M038, M039, M040), wraps
the paragraphs that follow it. Wrapping stops at
the first block that is not a paragraph: a heading, list, figure, table, code
block, callout, or horizontal rule. A paragraph that holds one shortcode
and nothing else that shows also stops it, such as `{{< pagebreak >}}` or
`{{< video >}}`, because at `pre-quarto` the shortcode is not yet rendered
and can make a block (corrected by the page-break hotfix, M020, D-011).
Spaces, soft breaks, HTML comments, and one span around the shortcode show
nothing (corrected M021, D-012). Eight shortcodes that usually make text,
an image, or paragraphs join instead, also with a comment beside them:
`meta`, `var`, `env`, `kbd`, `lipsum`, `placeholder`, `version`, and
`brand`. A `meta` shortcode that is its paragraph's one inline stops when
its value holds a block other than `Para` or `Plain`; a value of paragraphs
only joins, and in any other form Quarto renders the value as text, so it
joins (M021, D-012). Quarto expands `{{< include >}}` and `{{< embed >}}`
before the filter runs, so their blocks follow the rule as written. An empty `::: {.wrap-clear}` div stops
it earlier. HTML, LaTeX, Typst, and Word enforce the rule. In LaTeX a
`\wrappedstop` after the group skips the lines the figure's height still
needs, and puts out a figure that moved and still waits, centered with no
text beside it (corrected M007). After a `wrap-lines` value smaller than
the height needs, whose narrowed lines have ended, it skips to below the
figure on the figure's page, outside boxes (corrected M025).

Next-block rule (D-003): a wrapped figure whose next block is not a
paragraph has no text to wrap, so it keeps a normal figure with no warning.
A paragraph that stops wrapping under the stop rule, such as a lone
`{{< video >}}` with or without comments or a span around it, or a lone
`meta` whose value holds a block other than a paragraph, does not count as
a paragraph here (M020, D-011; corrected M021). Neither does a paragraph
that holds only a wrapped image, or only a link that holds only one, since
that image wraps on its own (corrected M031). Of two wrapped figures in
a row, the first keeps a normal figure and the second wraps. The figures of one code cell are the exception: a wrapped
cell that makes more than one figure without `fig-subcap` keeps all of them
normal, with one warning for the cell (D-010, M014). That warning names
the cell's context as its reason, and a cell in no context with no
paragraph after it prints none (corrected M018).

## Function Families

One filter, `_extensions/wrapped/wrapped.lua`, with the syntax above, its
Word part `wrapped-docx.lua`, its stylesheet `wrapped.css`, its LaTeX
wrapper `wrapped.tex`, and a bundled copy of the Typst package wrap-it 0.1.1
under `typst/packages/` (D-004, corrected M006). Users reach it through
`filters: - wrapped`.

## Conventions

- Numeric-results rule: off. The repo produces no statistical or scoring
  results. Its only arithmetic converts widths, for example 40% to Word twips,
  and ordinary fixture tests cover it. Decided at init on 2026-10-24.
- The version in `_extension.yml` rises at release, not at each merge
  (CLAUDE.md, `PROFILE.md` release-walk).
- Tests render fixture documents and compare the output. See `PROFILE.md`
  test-doctrine. GitHub Actions runs the same test command on each pull
  request to `main`, each push to `main` outside `cairn/`, and by hand,
  under Quarto's release channel and under Quarto 1.9.36
  (`.github/workflows/verify.yml`, D-008, D-009, corrected M035).
- The documentation site in `docs/` is a Quarto website that uses the
  extension through a `docs/_extensions` symlink. `.github/workflows/docs.yml`
  runs, with no R, on any pull request and any push to `main` that changes
  `docs/`, `_extensions/`, `tests/docs_layout.py`, `tests/layout.js`, or the
  workflow, and by hand. Its render job runs `quarto render docs` and then
  the layout checks of `tests/docs_layout.py` in LaTeX, Typst, and HTML
  (D-016). On `main` of `jmgirard/wrapped` the publish job then renders and
  publishes the site to `gh-pages`, only after the render job passes
  (corrected M024, M027). Code cells take their results from the committed
  `docs/_freeze/`, so an edit to a page with a code cell is rendered
  locally with R and its `_freeze/` changes are committed with it (M023).

## Design Principles

Not yet elicited. `/design-interview` fills this section.

### Inviolable (IP)

None yet.

### Guiding (GP)

None yet.

## Architecture

The extension is `_extensions/wrapped/`. `_extension.yml` holds the one
version marker, runs `wrapped.lua` at `pre-quarto`, and runs
`wrapped-docx.lua` at `post-render` (corrected M006). The filter makes eight
passes, two in step 1 (corrected M003, and by the page-break hotfix):

1. It reads the `wrapped:` metadata, checks each length, and warns for each
   unknown key in byte order of the key (corrected M043). In LaTeX it
   reads `classoption`, and a two-column document keeps normal figures.
   Columns that a class, `\twocolumn`, or `multicols` sets are found only
   while LaTeX runs, by the check in `wrapped.tex` at each figure (step 7)
   (corrected M009). In a second pass, a `Shortcode` handler records the
   name of each shortcode by its custom id, so that the stop rule can tell
   a paragraph with a lone joining shortcode from one with any other
   shortcode (corrected by the page-break hotfix, M020). It also records
   each `meta` shortcode's key, which the stop rule looks up in the
   metadata that the first pass keeps (corrected M021).
2. It finds the contexts that cannot wrap: lists (definition lists
   included), callouts, column layouts, panel layouts, tabsets, asides,
   margin blocks (a `fig-column: margin` or `tbl-column: margin` cell
   included; a cell's `fig-column-*` class holds only for its figure
   floats and its `tbl-column-*` class only for its table floats, as
   Quarto places them, `scoped_context`, corrected M038), subfigure
   panels, and in a dashboard code cells outside a `.card` div (corrected
   M022). revealjs slides have no margin column, so there the margin
   classes and a document margin value name no context, and an aside still
   does (`margin_context`) (corrected M017). Some contexts depend on the
   format: a block quote in LaTeX, a
   table in LaTeX and Word, and a page-wide column class in HTML, and in
   LaTeX and Typst for the classes Quarto sets page-wide there
   (`page_context`; in Typst a float's own class counts only for the
   column-page and column-screen names without -inset) (corrected M015). In
   LaTeX and Typst, a code cell's own column class names no context when
   the document sets `fig-column` or `column`, because the document's value
   decides there (corrected M016). In a dashboard, a code cell outside a
   `.card` div is a context ("is outside a card in a dashboard"), because
   Quarto's post-render dashboard filter makes such a cell a card of its
   own; the walk tracks the `.card` divs around each
   block, and a `.card` div that is itself a context, such as one with
   `layout-ncol`, stays that context (corrected M022). It
   records each float there by its custom id, and it removes the wrap class
   from a captioned image with no id or an image there, with a warning. In
   HTML, step 4 also keeps a float whose caption goes to the margin in its
   normal layout (`caption_in_margin`), by a caption location or by the
   `margin-caption` or `caption-margin` class (corrected M013, M015). It
   reads the caption locations in Quarto's order: the figure's own
   `cap-location` decides when set, and otherwise any one of the figure's
   `fig-cap-location` and the two document keys set to `margin` sends the
   caption there (corrected by the cap-location hotfix).
3. It applies the next-block rule: it records each float with no paragraph
   after it, and removes the wrap class from such a captioned image with no
   id or image.
4. In a top-down pass, it carries a code cell's wrap class to that cell's
   floats and moves an image's class to its float. A figure float and a
   table float wrap (D-021). A table float that holds raw LaTeX keeps its
   normal layout in LaTeX with a warning (`raw_latex_table`, D-024). One
   that holds raw openxml wraps in Word (D-025, corrected M041). A LaTeX table float
   that wraps takes `fig-env` `wrappedtable` and `tbl-pos` options, and
   `latex_tabular` rewrites each Pandoc table in it as a `tabular`: it
   gives the columns shares of the box (a `tbl-colwidths` list from the
   table or its float, as Quarto applies it, else
   `text_shares`: by each column's longest cell text when no column has a
   width, else `column_shares`), writes the table with Pandoc, keeps the
   first head, and sets the foot after the body. Each cell is written as a
   token, which the cell's own content replaces between raw pieces of the
   tabular (a one-paragraph cell's inlines, or another cell's blocks in a
   minipage), so Quarto resolves its shortcodes,
   cross-references, and citations and the main writer loads what its
   formatting needs. `wrapped.tex` sets a wrappedtable's footnote text
   after the environment (M040 review return 1). Its caption location key is `tbl-cap-location`
   (corrected M038, M039, M040). A code cell anchors the group of
   a wrapped float inside it, with or without a wrap class of its own,
   since a table float can take its class from its caption block, and a
   cell's `margin-caption` class reaches its floats either way. Quarto
   moves a knitr table cell's column class, as from `column: page`, from
   the cell to a div inside the table float, which this step reads for a
   table, in every format: Quarto 1.10.19's LaTeX and Typst output keep
   that column with a document `tbl-column` or `column` of `body` set too
   (corrected M038). A float that step 2 or
   3 recorded, a float other than a figure or a table, a float with a margin or page-wide class or a
   layout attribute, any figure float when the document's `fig-column` or
   `column` decides its column (`column_context`, below) and names the
   margin, or a page-wide column in a format where step
   2's page-wide rule holds for it (`meta_column_context`, which reads a
   code cell's float as a cell and any other float as a float's own class),
   or a figure of a code cell with more than one float outside other
   floats keeps its normal layout (corrected M014, M015). In LaTeX and
   Typst, `column_context` reads a float's column in Quarto's order: its own
   `fig-column-*` class, the document's `fig-column`, its own `column-*` or
   `aside` class, then the document's `column`; the first one set decides.
   A table float reads `tbl-column-*` and the document's `tbl-column` in
   place of the `fig-column` pair, and HTML and Word drop the other float
   type's scoped class (`own_type_classes`) (corrected M038).
   A code cell's own column sits on the cell, which step 2 reads only when
   the document sets neither key. A layout attribute comes before a
   document value, so a panel warns as a subfigure panel. HTML reads a
   margin or page-wide class on the float or its cell, and Word a margin
   class, then the document's value, so a body class does not override the
   document there (corrected M016). On revealjs slides a margin class or a
   document margin value keeps no float normal, by step 2's rule
   (corrected M017). In HTML,
   each other float gets its
   box width and gap as CSS custom properties, and a captioned image with
   no id gets a `.wrapped-image` box. In LaTeX, each other float and
   captioned image gets `fig-env="wrappedfigure"` and a `fig-pos` that
   holds its side, width, gap, and line count as LaTeX values (corrected
   M004), and each float is recorded for the grouping pass as in HTML
   (corrected M007). In Typst, each other float records the opening of its
   `wrap-content` call by its custom id, and a captioned image with no id
   gets a `.wrapped-image` box that holds that opening (corrected M005).
5. In HTML it groups each wrapped figure or table float with the
   paragraphs after it in a
   `.wrap-group` div. The group's `display: flow-root` gives the stop rule.
   A dashboard marks the group and a cell's `.cell` and
   `.cell-output-display` wrappers as flex fill items and containers;
   `wrapped.css` sets those cell wrappers to `display: block`, so the float
   reaches the paragraphs, and the group to `flex: 0 0 auto`, so a card
   that fills its height does not shrink it (corrected M022). These rules
   and the group's `flow-root` have the same specificity as the fill
   rules, so they win only because `wrapped.css` loads after Bootstrap.
   In LaTeX it finds the same groups by the stop rule but writes no div: it
   puts an image with no caption in a raw `wrappedfigure`, and a raw
   `\wrappedstop` follows each group's last paragraph (corrected M007). In Typst it writes each group as raw Typst blocks around the figure and the
   paragraphs, which make one `layout(wrapped-size => wrap-content(...,
   box(width: 100%)[figure], [paragraphs]))` call. The width sets wrap-it's
   grid column. A percent of 100% or more, or a percent width and gap with
   a sum of 100% or more, takes the default width with a warning. Any
   other width that with the gap is as wide as the text or wider takes the
   default in Typst, with no warning, through `wrapped-width` (corrected
   M010, corrected M011). With `columns:` set, the text is the figure's
   column (M019). A code cell keeps its code above the call (corrected M005). In Word it groups as in HTML,
   and the `.wrap-group` div's `data-wrap-frame` holds the frame's side,
   width, and gap in twips. A percent is a share of the text width in the
   reference doc's `w:sectPr`, or 6.5 in when it has no page size or
   margins. Each image takes the frame width (corrected M006). A frame
   whose width plus gap is as wide as the text or wider takes the first of
   the document default and 40% that with the gap is narrower, else 40%,
   with a warning: in `docx_frame` for a figure that sets its own width or
   gap, and in `read_meta` for the `wrapped` metadata (corrected M012).
   A function gap that is below zero or not finite at every size takes the
   default gap with a warning that says so. The check is in
   `checked_length`, so it runs in every format, but only HTML takes a
   function gap; elsewhere such a gap warns in any case (corrected M012).
6. It warns for a wrap class on an image or a div that it cannot place,
   and for a wrap class on a link, span, heading, inline code, code block,
   or table with no `#tbl-` id, which it never places. It reads a table's
   class from the attribute block at its caption's end, as Quarto does
   after the filter runs (corrected M032, M033). On a `#tbl-` float, step
   4 reads that block too, takes a wrap class there as the float's own, and
   writes the block again without its wrap classes, since Quarto would add
   them to the float (corrected M034, M038).
7. In HTML it adds the stylesheet and the breakpoint rule when a figure
   or table float wraps (corrected M038). In LaTeX it adds wrapfig and `wrapped.tex`, which defines
   `wrappedfigure` and `wrappedtable` over wrapfig's floating placements
   (`wrapfigure` and `wraptable`, M040) and `\wrappedstop`,
   which ends a wrap (corrected M007). Where the text runs in columns,
   inside `multicols` or where `\if@twocolumn` is true, either environment
   sets a normal float and writes a warning to the LaTeX log: a `figure`
   or `table` float, or the float in place inside `multicols`, or in
   two-column text inside a box or with no caption. The multicols warning
   names the float's kind (corrected M040). It sets the
   gap as `\columnsep` only inside wrapfig's placement of the figure
   (corrected M009). In Typst it imports
   `wrap-content` from `@preview/wrap-it:0.1.1`, which Quarto loads from the
   extension's `typst/packages` folder, and defines the helpers that turn a
   physical side into wrap-it's side in right-to-left text, read in context
   (corrected M005), and `wrapped-width`, which picks the first width that
   with the gap fits the text width that `layout` gives, the column width
   with `columns:` set (corrected M010, corrected M011, corrected M019). Word needs nothing here. Elsewhere it prints
   one format warning.

At `post-render`, `wrapped-docx.lua` turns each Word figure group into a
frame (a table float's group takes a floating table, below). It
removes Quarto's one-cell figure table, or turns a Pandoc `Figure` into its
image and caption paragraphs, and puts the same `w:framePr` in a raw
`w:pPr` on the image paragraph and each caption paragraph. Word reads the
frame after Pandoc's and Quarto's own `w:pPr`. Each framed image takes
its own `fig-alt` text as its description, which Pandoc writes as its alt
text (corrected M029). Quarto puts a float's `alt`, its copy of the
float's `fig-alt`, on each of its images and on no image in a caption,
and each image with no `fig-alt` of its own takes it. Quarto 1.11.7 and
later set these descriptions themselves, before `post-render`, so the
filter sets them only on earlier versions, with the same rule. The text
goes in as one `Str`, which keeps its repeated spaces (corrected M030). A clearing break,
`<w:br w:type="textWrapping" w:clear="all"/>`, ends the group's last
paragraph (corrected M006).

A wrapped table float's group has no frame (D-022). In its place,
`wrapped-docx.lua` replaces Quarto's one-cell table with a floating table:
a raw `w:tbl` open tag whose `w:tblpPr` holds the side and the gap toward
the text, Quarto's float div with its caption, table, and bookmark, and a
raw close tag. Pandoc writes raw openxml blocks as they are, so the split
tags hold. The inner table's columns get relative widths, so Pandoc
writes it at the full width of the box (`w:tblW` of 100%). Its grid
columns still sum to Pandoc's default of 7920 twips, wider than the box,
and LibreOffice fits them to the box. The cell has no margins, and an
image outside the inner table fills the box. An image in an inner-table
cell takes at most the cell's share of the box (the shares `fit_table`
gives, summed over a column span; a row span from an earlier row is not
counted), less the Table style's 108-twip cell
margins on each side, and keeps a smaller width of its own. In a raw
openxml table (gt, flextable), `fit_raw` sets the first table's `w:tblW`
to the box width in twips, adding a `w:tblPr` where there is none, and
scales its `w:tblGrid` to the box in its own proportions, and then its
own cells' twip `w:tcW` widths by the same ratio; a gt table or an
autofit flextable has no grid, so Word sizes its columns (D-025,
corrected M041). The
cell gets a closing paragraph unless its last block, past empty divs, is
one Pandoc writes as a paragraph (a non-empty paragraph, a heading, a
code block, or a rule). Word joins two tables with
nothing between them, so a 1 pt paragraph goes before the floating table.
It keeps with the next paragraph, so a heading before the table moves
with it (seen in LibreOffice). The same clearing break ends the group
(M039).

The grouping pass finds a wrapped float by Quarto's internal
`__quarto_custom_id` attribute. `tests/verify.py` shows a change there as a
snapshot difference. The mechanism for each other format is in
`references/wrap-mechanisms.md`.

## Known issues

- PDF through LaTeX: a wrapped table float is a `tabular`, which does not
  break across pages, and keeps to the width of its box. In a narrow box a
  wide table's column text breaks inside words, and the text of columns
  side by side can overlap (the `tbl-wide` case of `tests/tables.qmd`). A
  raw LaTeX table (gt, kableExtra, tinytable) keeps its normal layout with
  a warning (D-024). The site's `docs/formats/latex.qmd`, Tables, states
  these limits (M040).
- PDF through Typst: a wrapped table float keeps to the width of its box.
  Typst narrows a wide table's columns and breaks its words, and in a
  narrow box the text of columns side by side can overlap (the
  `tbl-wide` case of `tests/tables.qmd`). The site's
  `docs/formats/typst.qmd`, Limits, states this limit (M038).
- Word: a wrapped table float keeps to the width of its box. In a
  LibreOffice PDF, a wide table's column text breaks inside words (the
  `tbl-wide` case of `tests/tables.qmd`), as it does in Word 16.114 for a
  wide gt or flextable table (an 8-column probe, M041 review), and a box taller than the rest
  of the page breaks across pages (`tbl-image` in `tests/docx-tables.qmd`,
  corrected M039 review), in Word 16.114 too (a scratch render of
  `tests/docx-raw-tables.qmd` with its code shown, corrected M041). The site's `docs/formats/word.qmd`, Tables,
  states this limit (M039). Such a box can leave its caption and header
  row alone at a page's bottom. A `w:cantSplit` box row would keep a short
  box whole in Word 16.114 but hides rows in LibreOffice 26.8 near a page's
  bottom, so the box row stays splittable (M042 probe, dropped).
- PDF through Typst: a wrapped figure whose group does not fit at the bottom
  of a page moves to the next page with the text beside it, and the rest of
  the page stays blank. With `columns:` set, the same holds at the bottom of
  a column: the group moves to the next column. wrap-it puts the group in a
  `box`, which does not break across pages or columns. The site's
  `docs/formats/typst.qmd`, Limits, states this limit (M005, columns M019,
  corrected M024).
- Word: a frame that does not fit at the bottom of a page moves to the next
  page with the paragraph after it, and the rest of the page stays blank. A
  Word frame does not break across pages. The site's
  `docs/formats/word.qmd`, Images and frames, states this limit (M006,
  corrected M024).
- PDF through Typst: a wrapped figure whose width plus its gap is as wide
  as the text or wider, or with `columns:` set as its column or wider
  (M019), takes the default width with no console warning,
  unless the width and the gap are both percents, because Typst has no
  function that prints one. When 40% plus the gap is that wide too, the
  figure keeps 40% and the gap. The site's `docs/formats/typst.qmd`,
  Widths that leave no room, states these limits (M010, corrected M011,
  corrected M024).
- HTML: newer CSS forms that browsers accept, such as `round()`, `pi`, and
  typed arithmetic, warn and take the default, because the filter checks
  the CSS Values 3 rules and `min()`, `max()`, and `clamp()`. The site's
  `docs/width-gap.qmd`, CSS functions in HTML, lists what the check
  accepts (M010, corrected M024).
- HTML: a function width that is never above zero but that the check
  cannot show to be so prints no warning, such as
  `calc(min(1%, 1px) - min(1%, 1px))` or `calc(7mm - 0.7cm)`. The check
  keeps one term's limit for `min()` and `max()`, reads each relative unit
  as unrelated to the others, and adds in floating point. The site's
  `docs/width-gap.qmd`, Widths that are never above zero, says the check
  warns only where it can show the result (M011, corrected M024).
- HTML: a `max()` or `clamp()` gap over two units whose terms are all
  below zero, such as `max(-2px, -1%)` or `clamp(-3px, -2%, -1px)`, prints
  no warning. The check reads such a value as zero or below, not as below
  zero, and a gap of zero stays. The site's `docs/width-gap.qmd`, Gaps
  below zero, states this limit (M012, corrected M024).
- Word: with only a `wrapped:` gap set, 40% plus that gap can be as wide
  as the text, and a figure that sets neither its own width nor its own
  gap then has no room for text, with no warning. The site's
  `docs/defaults.qmd`, Rules for the keys, states this limit (M012,
  corrected M024).
- PDF through LaTeX: a captioned figure in a table cell fails the build
  ("Not in outer par mode") with or without the extension, because Quarto
  puts a figure float in a `longtable`. The extension keeps a wrapped one
  in its normal layout with a warning, so the failure is Quarto's. The
  site's `docs/normal-layout.qmd`, Places that keep the normal layout in
  some formats, states this limit (M013, corrected M024).
- PDF through LaTeX: columns set by a class, `\twocolumn`, or `multicols`
  are found by `wrapped.tex` only while LaTeX runs, so the warning goes to
  the LaTeX log and Quarto's console shows none; only `classoption` gets a
  console warning. The site's `docs/formats/latex.qmd`, Columns, states
  this limit (routed from candidates 2026-10-30; added 2026-10-26 — M009).
