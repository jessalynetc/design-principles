# Guide: teach an AI your taste

How to set up an AI so that every new chat starts with the owner's taste, knows where the project stands, and reviews its own work. Follow it when someone asks for this setup, for themselves or for a brand.

This file is the version agents follow. The owner keeps a visual version for people in Figma. The method comes from [Michael Barsky](../sources/barsky-teaching-ai-to-design.md). Steps marked **Ours** are changes we made.

## The three parts

| Part | Holds | How many |
| --- | --- | --- |
| Taste | What the owner likes and dislikes, and what they check first | One per person or brand |
| Project notebook | What the project is, where it stands, the one next task | One per project |
| Critic | A second agent that sees screenshots only | One, reused |

## Steps

Do them in order. Do not start a step until the one before it passes its "Done when" check. Skip a step only if the owner says so.

### 1. Interview

- **Do:** ask a few questions at a time about feeling, type, color, layout, density, motion, dislikes and what they check first. Follow up on vague answers.
- **Write:** `STYLE.md` (Confirmed and To confirm) and `rubric.md`, from the templates in [`taste/`](../taste/README.md). Barsky calls the first file `DESIGN-STYLE.md`.
- **Never:** add anything the owner did not say without marking it `[guess]`.
- **Done when:** the owner reads it and says it sounds like them.

### 2. Compare with references

- **Do:** study the owner's saved work, grouped by theme. Also ask for examples of the style words they use often. Extract principles such as contrast, density, spacing and type rhythm. Then list where the references disagree with the interview.
- **Write:** `TASTE-ANALYSIS.md`.
- **Never:** copy a layout. Admiring something does not make it a default, so ask.
- **Done when:** the owner has settled every disagreement.

### 3. Load it in every chat

- **Do:** make the global instructions load the style file and the rubric. If a global file exists, show it before changing it.
- **Write:** `~/.claude/CLAUDE.md`, or the equivalent for the tool.
- **Ours, for someone who works only in the cloud:** nothing is written to a computer. Keep the style file in a private repo, load it from that repo's `CLAUDE.md`, and attach the repo to every project. Install the skills as a plugin, as the [README](../README.md) describes.
#### Private taste loading contract

Project instructions must name an authorized private entry point and its owner or brand and medium. That entry point must identify the current confirmed direction, review rubric, decision sources and any task-specific brief. Existing files need not be renamed to `STYLE.md`. Public blank templates are not loaded personal taste.

Every new maker session and every independent critic session must actually read the files it needs. Reading in the parent session does not prove transfer. Before work, record a receipt in a private work record: `owner/medium; source paths; versions or dates actually read; loaded / partial / unavailable; unconfirmed items and missing inputs`. If a source is not versioned, say so rather than guessing.

If access or the rubric is missing, report it. General-principles work that does not depend on taste may continue; clarify first if missing inputs would change the direction. Never treat old chat memory, research inferences or public blank templates as loaded Confirmed taste.

**Done when:** a fresh session reports its actual read list, applicable scope and unconfirmed items, and can locate the current effective rules. Separately verify that the critic receives the same versions of applicable files. Reciting taste alone is not proof of loading. Public records contain only whether loading passed, never private paths, quotations or preferences. Distinguish manual entry loading from runtime auto-loading; test results must say which was checked.

### 4. Make the project starter

- **Do:** install the [`project-starter`](../skills/project-starter/SKILL.md) skill.
- **Done when:** a new chat can say what the skill does.

### 5. Run it on a real project

- **Do:** read the project and look at it, then write the notebook. Do not change the project.
- **Write:** `CLAUDE.md`, `FEATURES.md` and `PROGRESS.md`.
- **Done when:** the owner has checked every `[guess]`, and there is one clear next task.

### 6. Add the critic (optional)

- **Do:** ask what the owner looks at first, put it in the rubric, and install the [`design-critic`](../agents/design-critic.md) agent.
- **Rules:** screenshots only, no reasoning from the maker, two rounds at most.
- **Done when:** it names specific problems on a real screen. If it only praises, make it stricter.

## Daily use

1. The owner asks for one thing.
2. The agent makes it, with the taste and notebook already loaded.
3. The critic reviews screenshots, and the agent fixes what it finds.
4. The owner reacts honestly.
5. The agent records the reaction as a `[guess]`. It becomes Confirmed only when the owner says yes.

If the critic misses the same thing twice, add a line to the rubric.

## Check that it helps

Run the [blind test](../tests/README.md). **Ours:** it adds a version with the principles but without the taste.

## For a brand instead of a person

**Ours, not yet tried:** interview the person who approves the work, use the brand's own past work as the references, and keep its files in that brand's private repo. Never mix two brands' taste files.
