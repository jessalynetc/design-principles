# Grid and layout by field

These are starting values. The [rules](README.md) stay the same in every field; adjust the numbers to suit the content.

## Interface design

| Frame width | Columns | Margin | Gutter | Column width |
| --- | --- | --- | --- | --- |
| 360 px (phone) | 4 | 16 px | 16 px | 70 px |
| 768 px (tablet) | 8 | 32 px | 24 px | 67 px |
| 1440 px (desktop) | 12 | 72 px | 24 px | 86 px |

- Twelve columns divide evenly into halves, thirds, quarters and sixths, which is why they suit most desktop layouts.
- Above the largest frame, cap the content width and let the margins grow.
- Let columns flex and keep gutters fixed between breakpoints.
- Spacing steps: 4, 8, 12, 16, 24, 32, 48, 64, 96 px.
- Tell whoever builds it which columns, gutters, margins and breakpoints you used.

## Graphic design

| Format | Columns | Margin | Gutter | Column width |
| --- | --- | --- | --- | --- |
| A4 document, 210 mm wide | 6 | 17.5 mm | 5 mm | 25 mm |
| A3 poster, 297 mm wide | 6 | 20 mm | 5 mm | 38.67 mm |
| 1080 px social post | 4 | 80 px | 24 px | 212 px |
| 1920 px slide | 12 | 96 px | 24 px | 122 px |

- Set the baseline grid to the body line height, and make row heights and image heights whole numbers of lines.
- On bound pieces, allow extra inner margin for the fold.
- Add bleed for anything that prints to the edge, commonly 3 mm. Confirm the figure with the printer.
- On posters and social posts, use a hierarchical grid and let one element dominate.
- Social apps may cover the edges of a post with their own controls, so keep text well inside the frame.

## Brand design

A brand needs a grid that many people can apply to formats nobody has listed yet, so define proportions, not fixed sizes.

- Set the margin as a share of the format's shorter side. Five to eight percent is a workable start.
- Fix the logo's permitted positions to grid corners, and define its clear space using a part of the logo, such as the height of one letter.
- Give each family of formats (portrait, landscape, square, extreme banner) its own column count, and keep the proportions between margin and gutter the same.
- Choose one recognizable layout habit, such as a fixed text column or a consistent crop, and repeat it everywhere.
- Test the system on its hardest formats first: the smallest banner, the widest sign and a dense document.
