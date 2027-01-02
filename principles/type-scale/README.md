# Type scale

A type scale is a short list of text sizes made by multiplying one base size by one ratio. It keeps sizes related to each other and makes each level of importance easy to tell from the next.

Starting values by field: [`fields.md`](fields.md)

## How it works

```text
size at step n = base x ratio^n
```

Step 0 is body text. Positive steps are headings and display text; negative steps are captions and labels.

The ratios below are the ones offered by [typescale.com](../../sources/typescale.md), shown from a 16 px base and rounded to two decimals. The character column is a guide from general practice, not from the tool.

| Ratio | Name | -1 | 0 | 1 | 2 | 3 | 4 | 5 | Character |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1.067 | Minor second | 15.00 | 16 | 17.07 | 18.22 | 19.44 | 20.74 | 22.13 | Steps too close to separate by size alone |
| 1.125 | Major second | 14.22 | 16 | 18.00 | 20.25 | 22.78 | 25.63 | 28.83 | Dense tools, tables, dashboards |
| 1.200 | Minor third | 13.33 | 16 | 19.20 | 23.04 | 27.65 | 33.18 | 39.81 | Apps, documentation, small screens |
| 1.250 | Major third | 12.80 | 16 | 20.00 | 25.00 | 31.25 | 39.06 | 48.83 | General websites, reports |
| 1.333 | Perfect fourth | 12.00 | 16 | 21.33 | 28.43 | 37.90 | 50.52 | 67.34 | Editorial, marketing pages |
| 1.414 | Augmented fourth | 11.32 | 16 | 22.62 | 31.99 | 45.23 | 63.96 | 90.44 | Expressive pages, presentations |
| 1.500 | Perfect fifth | 10.67 | 16 | 24.00 | 36.00 | 54.00 | 81.00 | 121.50 | Posters, covers |
| 1.618 | Golden ratio | 9.89 | 16 | 25.89 | 41.89 | 67.77 | 109.66 | 177.42 | Very few sizes, very large format |

## Choose a typeface with range

Size alone is a narrow tool. Before building the scale, check what the typeface gives you to work with:

- **Weights:** default to a family with at least a light or regular and a clearly bolder weight, so that two lines of the same size can still differ.
- **Upright and italic:** a true italic gives one more voice without another typeface.
- **One family can be enough.** Two strongly different weights of one family often contrast better than two families of similar weight.
- **If the chosen typeface has one weight,** get the contrast from size, italic, position and solid areas, or pair it with a family that has the missing weights.
- **Choose for the piece.** A typeface picked for one project is not a default for the next. The rules carry over; the typeface does not.

## Rules

### 1. Set the body size first

Choose the size that reads comfortably at the real viewing distance, in the real typeface. Typefaces with the same nominal size can look noticeably different, so judge by eye as well as by number.

### 2. Use one ratio

Pick the ratio from how much text there is and how much drama the piece needs. The more levels you need, the smaller the ratio should be; the fewer the levels, the larger it can be. A second ratio is justified only for another format, such as a smaller one for phones.

### 3. Give every size a role

Name sizes by job (body, caption, section heading, page title), not by number. The same job always gets the same size. Default to no more than four or five sizes in one piece, or three on a poster or post.

### 4. Skip steps for stronger contrast

You do not have to use neighboring steps. If a heading and its text look too alike, move the heading up a step instead of inventing a size between them.

### 5. Try weight, color and space before a new size

Two levels can share a size and differ in weight or color. Change one or two of these at a time; changing all of them at once makes every level shout.

### 6. Tighten line height as text grows

| Text | Line height, default |
| --- | --- |
| Body | 1.4 to 1.6 |
| Subheadings | 1.2 to 1.35 |
| Large headings | 1.0 to 1.2 |

Longer lines need more line height, and shorter lines need less. Large type often needs slightly tighter letter spacing, while small capitals and labels need slightly looser spacing.

### 7. Keep lines a readable length

Default to 45 to 75 characters per line for continuous reading, and stay under about 80 ([Chrome typography guidance](https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/typography?hl=en)). Set the text block to a span of columns that gives this length. If no span does, change the grid, not the body size.

### 8. Round, then fit the baseline

Round sizes to whole or half units. Round line heights to the spacing unit from [Grid and layout](../grid-and-layout/README.md), so that text and layout share one rhythm. For example, 39.06 px becomes 39 px on a 44 px line in a 4 px system.

### 9. Shrink the ratio on small formats

Keep body text about the same size and use a smaller ratio, so that headings shrink and body text does not. A 1.333 scale on desktop might become 1.2 on a phone.

### 10. Text must still enlarge

On the web, set sizes in `rem` so that they follow the reader's settings. For fluid type, combine `rem` with `vw`, and keep the maximum no more than 2.5 times the minimum so that text can still reach 200% with browser zoom ([Smashing Magazine](https://smashingmagazine.com/2023/11/addressing-accessibility-concerns-fluid-type)).

```css
/* 32 px at a 320 px viewport, rising to 48 px at 1280 px */
font-size: clamp(2rem, 1.6667rem + 1.6667vw, 3rem);
```

## Common failures

| What you see | Cause | Fix |
| --- | --- | --- |
| Headings do not stand out | The ratio is too small, or the steps are adjacent | Skip a step or raise the ratio |
| Sizes like 17, 18 and 19 px together | Sizes were chosen one by one | Return each to its nearest step and merge the duplicates |
| Large heading looks loose | It inherited the body line height | Set it between 1.0 and 1.2 |
| Heading breaks into many short lines on a phone | The desktop ratio was kept | Use a smaller ratio for that format |
| Captions cannot be read | Negative steps went too far | Stop at step -1 and use color or weight to go quieter |
| Heading order is chosen for its size | Structure and style were confused | Keep the correct heading level and style it separately |

## Checklist

- [ ] The typeface has enough weights and styles for the levels needed, or another tool replaces them.
- [ ] The body size reads comfortably at the real viewing distance.
- [ ] Every size is a step on one scale, allowing for rounding.
- [ ] Every size has a named role, and each role has one size.
- [ ] Each level can be told from the next at a glance.
- [ ] Large text has a tighter line height than body text.
- [ ] Running text is 45 to 75 characters per line.
- [ ] Web text can be enlarged to 200% without losing content.
- [ ] The scale has been viewed with the real words, including the longest heading.
