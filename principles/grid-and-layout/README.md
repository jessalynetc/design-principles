# Grid and layout

A grid is a set of columns, gutters and margins that gives every element a reason for its position. It makes a layout quicker to build, easier to scan, and able to change size without falling apart ([NN/g](../../sources/nngroup-using-grids.md)).

Starting values by field: [`fields.md`](fields.md)

## The parts

| Part | What it is | Rule |
| --- | --- | --- |
| Margin | Space between the content and the edge of the format | Must stay clear, except for deliberate full bleed |
| Column | Vertical strip that holds content | Elements start and end on column edges |
| Gutter | Space between columns | Must stay empty, unless an element spans across it |
| Row | Horizontal division | Added when content repeats or aligns in both directions |
| Hang line | Horizontal line that content hangs from | Repeated items start at the same height on every page or screen |
| Module | Where a column and a row cross | Images and cards fill whole modules |
| Baseline | Evenly spaced horizontal lines, one line of body text apart | Text in neighboring columns sits on the same lines |

## Choose a grid from the content

| The content is | Use | Typical pieces |
| --- | --- | --- |
| One continuous text | **Single column** (manuscript) | Essay, book, letter, article |
| Mixed text and images of varying length | **Column** | Magazine, landing page, brochure |
| Many items of equal rank | **Modular** | Product listing, gallery, dashboard, calendar |
| A few items of clearly unequal rank | **Hierarchical** | News front page, poster, campaign page |

Add a **baseline grid** to any of these when text runs in more than one column.

If two rows seem to fit, ask whether one item should always win. If so, use a hierarchical grid. If not, use a column or modular grid ([NN/g](../../sources/nngroup-using-grids.md)).

## Rules

### 1. Rank first, then draw the grid

The grid carries a hierarchy; it cannot invent one. Give the first-ranked item a clear lead through scale, contrast, isolation or position ([Satori Graphics](../../sources/satori-layout-composition-2026.md)). Two items with equal emphasis compete, and neither is seen first.

- Build the lead from size, weight, solid areas and position. Items of different importance must not get equal columns and equal marks.
- **Items in one series are peers.** Steps, features or options on the same level get the same size, weight and column. Make one larger only if the content says it matters more.
- **Lower-ranked content must not sit beside higher-ranked content at a similar size.** Place it after, and smaller.
- **Get the order right in black and white first.** If the hierarchy already reads without color, color is a bonus. If it only reads with color, fix the layout.

### 2. Align to columns, and span whole ones

Every element must begin on a column's left edge and end on a column's right edge. Text can end short of its column, but its box should not.

Column width is:

```text
column = (format width - 2 x margin - (columns - 1) x gutter) / columns
span of n columns = n x column + (n - 1) x gutter
```

For a 1440 px frame with 72 px margins, 12 columns and 24 px gutters, a column is 86 px and a 4-column card is 416 px.

### 3. Use few alignment lines

A column grid offers many edges. Use only a few of them on any one page: two or three strong vertical lines usually read as calm, and more start to look accidental. Center alignment suits short, isolated text, not paragraphs.

### 4. Take all spacing from one unit

Pick a base unit and make margins, gutters and gaps multiples of it. In interfaces, default to 8 px ([NN/g](../../sources/nngroup-using-grids.md)), with 4 px for small gaps inside a component. In print, use the body line height or half of it.

Column widths follow from the formula and need not be multiples of the unit.

### 5. Let space show what belongs together

The gap inside a group must be clearly smaller than the gap around it. Default to at least double. For example, set a heading 12 px above its paragraph and 48 px below the previous section. This is the law of proximity: a label set in its own far column, with its text across a wide gap, reads as unrelated, so put the label directly above or beside its text. Try space before adding a line, box or background.

### 6. Use empty space on purpose

White space isolates what matters and gives the eye a place to rest. Gather it into one or two large areas; the same amount spread evenly between everything does little. Do not fill a space only because it is empty.

### 7. Control the pace

Consistent spacing and repeated alignment set a rhythm. Keep that rhythm quick for simple content and slower, with more space, for dense content ([Satori Graphics](../../sources/satori-layout-composition-2026.md)). On long pieces, vary the density between sections so that the page does not become one even texture.

### 8. Change the grid with the format

When the format changes, reduce the number of columns and re-rank the content; do not shrink the large layout. Column count, gutters and margins can all change at a breakpoint ([NN/g](../../sources/nngroup-using-grids.md)). Set breakpoints where the content stops working, not at the sizes of particular devices.

Web content must work at 320 CSS px wide without horizontal scrolling, apart from items such as maps and data tables ([WCAG 1.4.10](https://www.w3.org/WAI/WCAG22/Understanding/reflow)).

### 9. Break the grid once, visibly

One element that leaves the grid draws attention, so spend that on something important. Make the break large enough to look intended. NN/g's example of a shop that aligns some product images and not others shows the cost of inconsistent breaks: the page becomes harder to scan ([NN/g](../../sources/nngroup-using-grids.md)).

## Common failures

| What you see | Cause | Fix |
| --- | --- | --- |
| Everything looks equally important | Items share one size and one gap | Return to the ranking and enlarge or isolate the first item |
| Looks slightly off, but you cannot say why | Edges differ by a few units | Snap them to the same column line |
| Sections blur together | Gaps inside and between groups are similar | Double the outer gap |
| Tidy but lifeless | Every element has the same span | Let one element span far more columns than the rest |
| Every item sits in a card | Boxes are doing the work of spacing | Remove the boxes and group with space |
| Small version is cramped | The large layout was scaled down | Use fewer columns and restack by rank |

## Checklist

- [ ] One item is clearly seen first, including at thumbnail size.
- [ ] The grid type matches the content, and you can say why.
- [ ] Every element starts and ends on a column edge.
- [ ] Margins and gutters are clear, apart from full bleed and spanning elements.
- [ ] All spacing comes from one unit.
- [ ] Gaps around groups are at least double the gaps inside them.
- [ ] The piece has been viewed at its smallest and largest sizes.
- [ ] Any break from the grid is single, obvious and on something important.
