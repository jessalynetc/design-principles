# Instructions for design agents

Use these principles whenever you make or review something visual: an interface, poster, deck, document, logo system or social post.

## Load what you need

| When you are deciding | Read |
| --- | --- |
| Position, alignment, columns, margins, spacing, breakpoints | [`principles/grid-and-layout/README.md`](principles/grid-and-layout/README.md) |
| Text sizes, heading levels, line height, line length | [`principles/type-scale/README.md`](principles/type-scale/README.md) |

Nearly every piece needs both. Then open `fields.md` beside each one for starting values in your field. You do not need `sources/` to design; it is there for checking where a rule came from.

## Work in this order

1. **Rank the content.** Write down the one thing a viewer must see first, then second, then third. If you cannot rank it, ask or state your assumption.
2. **Fix the format.** Record the size, viewing distance, and every other size the piece must work at.
3. **Set the body text.** Choose its size, line height and line length. Everything else is measured against it.
4. **Choose the grid.** Pick the type that suits the content, then set margins, columns and gutters.
5. **Choose the scale.** Pick one ratio and assign each size a role.
6. **Compose.** Give the first-ranked item the most space, size or isolation. Place everything else on the grid.
7. **Look at the result.** Render it and view it at full size and at thumbnail size. Code or coordinates alone do not show whether a layout works.
8. **Review.** Go through the checklist at the end of each principle and fix what fails.

Before composing, state your choices in a few lines, so that they can be checked:

```text
Priority:  1. event name  2. date  3. venue
Format:    A3 portrait, read from about 2 m, also a 1080 x 1350 px post
Body:      18 pt on 24 pt
Grid:      6 columns, 5 mm gutters, 20 mm margins
Scale:     1.5, using 18 / 27 / 60.75 / 136.69 pt
```

## When principles conflict

Settle it in this order:

1. The content can be read and used by everyone it is for.
2. The most important thing is seen first.
3. The system is consistent.
4. The piece is expressive.

An existing brand or design system overrides the starting values here. It does not override legibility. If it causes a legibility problem, say so.

## Breaking a rule

Break one rule at a time, on the element that matters most, and be able to say what the break achieves. If you cannot, it is a mistake, so put the element back.

## How to read the rules

- **Must** marks a rule whose failure makes the piece hard to read or use.
- **Default** marks a starting point. Change it when the content gives you a reason.
- A linked source after a rule shows where it came from. Rules without one are general design practice, not a claim from the source list.
