# Instructions for design agents

Use these principles whenever you make or review something visual: an interface, poster, deck, document, logo system or social post.

## Load what you need

| When you are deciding | Read |
| --- | --- |
| Position, alignment, columns, margins, spacing, breakpoints | [`principles/grid-and-layout/README.md`](principles/grid-and-layout/README.md) |
| Text sizes, heading levels, line height, line length | [`principles/type-scale/README.md`](principles/type-scale/README.md) |
| How to set up an owner's taste, notebook and critic | [`guides/teach-ai-your-taste.md`](guides/teach-ai-your-taste.md) |
| New maker or independent critic session | [Private taste loading contract](guides/teach-ai-your-taste.md#private-taste-loading-contract) |
| Anything the principles leave open: mood, density, character | The owner's style file, if you were given one. [`taste/`](taste/README.md) holds blank templates |

Nearly every piece needs the first two. Then open `fields.md` beside each one for starting values in your field. You do not need `sources/` to design; it is there for checking where a rule came from.

## Work in this order

1. **Rank the content.** Write down the one thing a viewer must see first, then second, then third. If you cannot rank it, ask or state your assumption.
2. **Fix the format.** Record the size, viewing distance, and every other size the piece must work at.
3. **Set the body text.** Choose its size, line height and line length. Everything else is measured against it.
4. **Choose the grid.** Pick the type that suits the content, then set margins, columns and gutters.
5. **Choose the scale.** Pick one ratio and assign each size a role.
6. **Compose.** Give the first-ranked item the most space, size or isolation. Place everything else on the grid.
7. **Look at the result.** Render it and view it at full size and at thumbnail size. Code or coordinates alone do not show whether a layout works.
8. **Check it yourself.** Go through the checklist at the end of each principle and the owner's rubric if there is one, and fix what fails. Never say something looks right if you have not seen it.
9. **Get an independent review.** Follow the steps below.

Before composing, state your choices in a few lines, so that they can be checked:

```text
Priority:  1. event name  2. date  3. venue
Format:    A3 portrait, read from about 2 m, also a 1080 x 1350 px post
Body:      18 pt on 24 pt
Grid:      6 columns, 5 mm gutters, 20 mm margins
Scale:     1.5, using 18 / 27 / 60.75 / 136.69 pt
```

## Independent review

Use the [`design-review`](skills/design-review/SKILL.md) skill, which runs the steps below.

The maker knows the reason for every compromise and stops seeing the flaws, so someone else must look.

1. Take screenshots at every size the piece must work at. For web work, default to 390, 768 and 1440 px wide. For a poster, post or slide, use full size and thumbnail size.
2. Start the [`design-critic`](agents/design-critic.md) agent with only the screenshots and one line saying what the piece is, who it is for and what must be seen first. Add the path of the owner's style file if there is one. If your tool has no such agent, open a new session and give it that file as instructions.
3. Do not explain your choices, share code or mention known problems.
4. Fix what it finds and run it once more. Stop after two rounds.
5. Tell the owner the last verdict, what you did not fix and why, and what could not be checked. The final call is theirs.

## Learning the owner's taste

When the owner reacts to something, follow [`taste/README.md`](taste/README.md): record inferences as `[guess]`, ask, and change Confirmed entries only with their approval.

## When principles conflict

Settle it in this order:

1. The content can be read and used by everyone it is for.
2. The most important thing is seen first.
3. The system is consistent.
4. The piece is expressive.

Personal taste decides between options that satisfy the first three. A project's own brief overrides personal taste.

An existing brand or design system overrides the starting values here. It does not override legibility. If it causes a legibility problem, say so.

## Breaking a rule

Break one rule at a time, on the element that matters most, and be able to say what the break achieves. If you cannot, it is a mistake, so put the element back.

## How to read the rules

- **Must** marks a rule whose failure makes the piece hard to read or use.
- **Default** marks a starting point. Change it when the content gives you a reason.
- A linked source after a rule shows where it came from. Rules without one are general design practice, not a claim from the source list.
