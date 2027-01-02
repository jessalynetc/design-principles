# Design principles

Design basics written so that AI agents can apply them, and people can read them. Each principle holds across graphic, interface and brand design; only the numbers and units change from field to field.

## Principles

| Principle | What it decides |
| --- | --- |
| [Grid and layout](principles/grid-and-layout/README.md) | Where things go, how they align, and how much space sits between them |
| [Type scale](principles/type-scale/README.md) | Which text sizes exist, and which role each one plays |

## Personal taste

The principles hold for anyone. Personal preferences are kept separately: [`taste/`](taste/README.md) has blank templates to fill in and keep private.

## How the repo is organized

| Path | Holds |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | The entry point for agents: working order, priorities and final review |
| `principles/<name>/README.md` | The principle itself: rules, decisions, common failures and a checklist |
| `principles/<name>/fields.md` | Starting values for interface, graphic and brand work |
| [`taste/`](taste/README.md) | Blank templates for a personal style, rubric and reference notes |
| [`agents/design-critic.md`](agents/design-critic.md) | A critic that reviews screenshots without seeing how they were made |
| [`skills/design-review/`](skills/design-review/SKILL.md) | Runs the independent review, with general criteria |
| [`skills/project-starter/`](skills/project-starter/SKILL.md) | Sets up a notebook for each project |
| [`guides/teach-ai-your-taste.md`](guides/teach-ai-your-taste.md) | Step-by-step setup for teaching an AI someone's taste |
| [`tests/`](tests/README.md) | A blind test of whether the repo helps, and its results |
| [`sources/`](sources/README.md) | One note per article, video or tool, recording what it teaches and whether it has been read in full |
| [`templates/`](templates) | Blank files for a new principle, source or project notebook |

`.claude/skills` and `.claude/agents` are links to the two folders above, so that the skills also load when this repo is attached to a session. Edit the originals.

Rules live in `principles/`, and evidence lives in `sources/`. A new resource can therefore sharpen an existing rule without creating a new folder.

## Using it with an agent

Point the agent at `AGENTS.md` and describe the piece. For example:

> Read AGENTS.md in this repo and follow it. Design an A3 poster for a jazz night. The date matters most.

### Installing it as a plugin

Nothing needs to be installed on a computer. In claude.ai, open [Customize > Plugins](https://claude.ai/customize/plugins), choose **Add > Add marketplace > Add from a repository**, enter `jessalynetc/design-principles`, then add the `design-principles` plugin. It is then available in every new session on that account, and changes merged into `main` [arrive on their own](https://claude.com/docs/plugins/overview).

The plugin is general. Personal taste stays in a private repo, attached to the project that needs it.

## Adding to it

1. Copy [`templates/source.md`](templates/source.md) into `sources/`, fill it in, and list it in the [source index](sources/README.md).
2. If the source changes or adds a rule, edit the principle it belongs to and cite the source there.
3. If no principle covers it, copy [`templates/principle.md`](templates/principle.md) to `principles/<name>/README.md`, then add it to the table above and to the one in `AGENTS.md`.
