---
name: design-review
description: Independent review of finished or nearly finished visual work against the owner's taste and general design criteria. Use when the user asks to review, critique or check a page, poster, deck, post or screen, and before calling visual work done.
---

# Design review

The maker stops seeing the flaws, so a second agent reviews screenshots without knowing why anything was done.

## Steps

1. **Collect.** Take screenshots at every size the piece must work at. For web work, default to 390, 768 and 1440 px wide. For a poster, post or slide, use full size and thumbnail size. Open each one and check that it loaded fully.
2. **Find the taste file.** Use the style file and rubric that the project's instructions name. If there are none, say so and review on the general criteria only. Never fill the gap with a guess about the owner's taste.
3. **Start the critic.** Give the `design-critic` agent the screenshots, one line on what the piece is, who it is for and what must be seen first, and the paths of the taste files and of [criteria.md](criteria.md). Do not explain choices, share code or mention known problems. If no such agent is available, start a new session with [the critic's instructions](../../agents/design-critic.md).
4. **Check what a screenshot cannot show.** For web work, and separately from the critic, check keyboard use, focus states, text enlargement, reduced motion and measured contrast. Report these as your own checks, not the critic's.
5. **Fix and repeat once.** Fix what the critic found, then run it again on new screenshots. Stop after two rounds. If the owner asked only for a review, skip this step and change nothing.
6. **Report.** Give the last verdict, the main problems in order, what was not fixed and why, and what could not be checked. The owner decides.

## When the owner disagrees

Record the disagreement as a `[guess]` in the owner's private style file, and ask. If the critic misses the same thing twice, suggest a line for the rubric.
