# Working with formwork, once it is installed

For a person new to the kit, and for the agent walking them through it.

**Ask your agent "how do I use formwork?"** On Claude Code that starts the
`formwork-onboarding` skill, which `formwork install` and `formwork roles`
place in `.claude/skills/`. On the other agents, tell it: "read
`formwork/skills/formwork-onboarding/SKILL.md` and walk me through it". It
goes one short step at a time and waits for you to say **next**.

The walk is the [first run](first-run.md), done with you, then the two
sections below, fitted to what you already have.

---

## Who says what

Several files tell your agent how to behave. Each has one job.

| File | Says | Who writes it | Kept by `formwork sync`? |
|---|---|---|---|
| your personal instruction file (for Claude Code, `~/.claude/CLAUDE.md`) | who you are, in every project | you; [`templates/personal-defaults.md`](templates/personal-defaults.md) is a start | formwork never reads or writes it |
| the project instruction file (`CLAUDE.md`, `AGENTS.md` or `GEMINI.md`) | this project's rules, plus two routing lines into the kit | you; `formwork setup` writes it only when there is none | yes, it is outside `formwork/` |
| `docs/style.md` | how replies read to you | `formwork setup`, from your answers; then you | yes |
| `docs/standing.md` | where the project is | the director, from your words | yes |
| `docs/routing.md` | your corrections to routing | your words, word for word | yes |
| `formwork/rules/` | what the agent should do, each rule saying what it catches | the kit; you delete what you do not want | only if listed under `local` |
| `formwork/roles/` | one file per job | the kit; yours go in `formwork/roles/project/<name>.md` | yours always; the rest only if listed under `local` |
| your agent's role files (`.claude/agents/` and the like) | the same roles, in your agent's format | `formwork roles`, from `formwork/roles/`. Never edit these | regenerated |
| `.claude/skills/` | skills: the kit's, placed by `formwork roles`, and yours | the kit, and you | yes, it is outside `formwork/` |
| `.formwork.toml` | which agent, how hard the guards bite | the installer and `formwork setup`; then you. On Claude Code the agent cannot write it | yes |

**Where two disagree:** `docs/style.md` beats [`style.md`](style.md), and
`docs/routing.md` beats [`route.md`](route.md). Between your instruction file
and a kit rule, the kit does not pick a winner. Edit or delete one, so there is
one answer.

**If you already had your own setup**, three things are worth knowing:

- **Your instruction file stays yours.** `formwork setup` will not overwrite
  it. It shows you the two routing lines to paste
  ([`templates/project-instructions.md`](templates/project-instructions.md)).
  Without them your agent may not find the kit unless you point it there.
- **A name clash leaves your file alone.** When one of your agent files or
  skills has the same name as a kit role or skill, `formwork roles` says
  `NOT WRITTEN` and keeps yours, so the kit's is missing. Rename one of the
  two. Which one your agent loads when a personal file and a project file
  share a name is your agent's rule, and this kit has not tested it (NOT
  ESTABLISHED). Different names avoid the question.
- **Your own skills need a record.** The `skill-provenance` check reads every
  folder in `.claude/skills/` that holds a `SKILL.md`. One you wrote needs an `UPSTREAM.md` whose
  first line is `written here, no upstream`. One you took from somewhere else
  needs the record in [`bring-a-skill.md`](bring-a-skill.md). Without it the
  check goes red.

---

## Make it yours

| You want to | Do this | Survives `formwork sync`? |
|---|---|---|
| change how replies read | edit `docs/style.md` in your own words | yes |
| drop a rule | delete it from `formwork/rules/core.md` or `full.md`. There is no switch, on purpose ([`../FORMWORK.md`](../FORMWORK.md)) | add the file under `local` |
| add a rule | write it in the same shape as the rules beside it; `rule-labels` checks the label | add the file under `local` |
| add a role, or your own pack of roles | copy [`roles/TEMPLATE.md`](roles/TEMPLATE.md) into `formwork/roles/project/<name>.md` ([`roles/HOW-TO-ADD-A-ROLE.md`](roles/HOW-TO-ADD-A-ROLE.md)), then `formwork roles` | yes, always |
| change a kit role | edit its source in `formwork/roles/`, then `formwork roles`. Never edit the generated file: `formwork check` catches it | add the file under `local` |
| add a skill you wrote | `.claude/skills/<name>/SKILL.md` and an `UPSTREAM.md` saying `written here, no upstream` | yes |
| bring in somebody else's skill | [`bring-a-skill.md`](bring-a-skill.md): pinned commit, licence kept, sha256 | yes |
| tie a skill to a role | `skills:` in the role's frontmatter, then `formwork roles` (Claude Code only; elsewhere say in the role's body which file to read) | as the role |
| make a guard bite less | `.formwork.toml`, `[strength]`: `block`, `warn` or `off`. You edit it; on Claude Code the agent cannot | yes |
| change a template or a pack page | edit it under `formwork/` | add the file under `local` |

**`local` is one line in `.formwork.toml`, under `[bindings]`:**

```toml
local = ["formwork/rules/core.md", "formwork/roles/packs/ux.md"]
```

A path ending in `/` covers everything under it. Sync never writes or deletes
those paths. The price: you stop getting the kit's changes to them, so read
the release notes when you upgrade and copy across what you want by hand.

**After a sync**, run the two commands sync prints. The first records the
fingerprints, and that is your decision, so sync stops before it. The second
regenerates your role files and runs the checks.

---

## Where next

[`capabilities.md`](capabilities.md) for everything the kit can do, with one
example each. [`../FORMWORK.md`](../FORMWORK.md) for the method on one page.
[`troubleshooting.md`](troubleshooting.md) for a red message you have not seen.
