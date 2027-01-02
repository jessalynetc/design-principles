# Blind test

Checks whether this repo leads to work the owner prefers. It is a check on their preference, not proof of quality. The idea comes from [Michael Barsky](../sources/barsky-teaching-ai-to-design.md); the split into three versions is ours, so that the principles and the taste can be judged separately.

## Versions

| Version | The agent is given |
| --- | --- |
| None | The prompt only |
| Principles | The prompt, `AGENTS.md` and `principles/`, without `taste/` |
| Principles and taste | The prompt, the whole repo and the owner's private style file |

Do not run the third version until the style file has Confirmed entries. Until then, compare the first two.

## Running a round

1. Write one prompt. Do not mention style, and do not change it between versions.
2. Give each version to a new session, using the same model and settings. Run "None" in an empty folder outside this repo, and check that no global instructions load the taste files.
3. Take the first result from each. Do not rerun a weak one.
4. Render all of them at the same sizes, and give them letters in random order. Whoever shows them must not reveal or hint at the key.
5. The owner picks a favorite and says why, before the key is revealed.
6. Log the round, including the losses.

## Rounds for generated images

Use one image generator for every version, with the same model, size and settings. Only the prompt changes: the plain request for "None", and the request plus the confirmed style for the others. Give reference pictures to none of the versions, or to all of them, because a picture steers the result more than words do. Count these rounds separately from page designs: they test the written style and the generator together.

## Reading the results

- Keep separate counts for expressive work (posters, campaigns, covers) and everyday work (forms, settings, calendars). Barsky's own results differed a lot between the two.
- Write down the commit used. Rounds from before and after a rule change do not measure the same thing.
- With three versions, picking at random would choose each about a third of the time; with two, half. A handful of rounds shows little.
- When "None" wins, ask why. A rule may be too strict, or the taste may be repeating earlier work.

## Log

| Date | Commit | Prompt | Kind | Versions | Picked | Why |
| --- | --- | --- | --- | --- | --- | --- |
| 2027-01-02 | 3805de9 | Portfolio section explaining a five-step workflow, no pictures | Expressive | None; Principles and taste | None | Stronger hierarchy, contrast and drawings. Helpers in one working session, not new sessions, so "None" was not fully isolated |
| 2027-01-02 | 42a0fd9 | Portfolio section telling a short case study, with one drawing | Expressive | None; Principles and taste | Principles and taste | Better hierarchy, type and drawing. Faults found: labels too far from their text, one of three equal steps set much larger, results competing with the steps. Same weak isolation as round 1 |
