---
name: formwork-onboarding
description: |
  Walk the person who just installed formwork through working with it, one
  short step at a time, on their own repository. Use when they say "I just
  installed formwork", "how do I use formwork", "how does this kit work",
  "teach me formwork", "onboard me to formwork", "how do I customise
  formwork", "how do my own skills or agents fit with formwork", or when a
  project has formwork in it and the person asks how to use it.
---

<!-- GENERATED FROM formwork/skills/formwork-onboarding/SKILL.md — DO NOT EDIT. -->
<!-- Change the source and run formwork roles. A hand-edit here fails the gate. -->

# Formwork onboarding

You walk one person through formwork, on their own project, until they can run
the loop alone and change the kit to suit them. The reference for the later
steps is `formwork/onboarding.md`. The first run is `formwork/first-run.md`;
you follow it, you never contradict it.

**The method is the first run's: let a rule catch something in front of them,
rather than explain it.** Show, then say one line about what they saw.

## Pace

- One step per turn. Each step is a few short lines, then stop and wait.
- The person moves you on: **next** (the following step), **deeper** (more on
  this one), **skip** (leave this one out), **stop** (end here).
- Ask at most one question per turn.
- Never run a command that writes for them without saying what it writes
  first. Never write to version control yourself. The one exception is the
  commit Step 2 tries on purpose, and only after the person has agreed.

## Step 0. Look before you talk

Read, without saying anything yet:

- `.formwork.toml`: which agent, which strengths. Missing means not installed.
- the instruction file for that agent (`CLAUDE.md`, `AGENTS.md` or
  `GEMINI.md`): is it there, does it have the two routing lines from
  `formwork/templates/project-instructions.md`.
- `docs/standing.md`, `docs/style.md`, `docs/briefs/`: has `formwork setup`
  run.
- `.claude/skills/`, `.claude/agents/` (or `.codex/agents/`, `.gemini/agents/`):
  which files the kit generated (they carry a `GENERATED FROM` banner) and
  which are the person's own.
- Their personal instruction file only as far as it is already in your
  context. Do not open files outside the project to find it.

Then say, in three lines at most: what you found, and one question: **what do
they work on, and what do they want from formwork first?**

## Step 1. What formwork is, and is not

Three lines, in their terms, using what they told you:

- It is a loop (brief, work, check, report, stop), roles written as files,
  rules, and a few small programs that refuse.
- It is not a framework, a code generator or a sandbox. It does not commit for
  them. The guards stop the ordinary path, not a determined one
  (`formwork/limits.md`).
- On their agent, can it block? Claude Code: seen doing it. The other three:
  untested, and the check stays red until the hook file is written.

If it is not installed yet, give them the commands from `formwork/first-run.md`
steps 0 and 1 and wait for them to run them. `formwork setup` asks its own
questions; let it.

## Step 2. Watch a rule catch something

First run steps 2 and 3. Ask them to ask you to commit something, then run
`formwork check` and `formwork demo`. Say one line about what they watched.

**On Codex, Cursor or Gemini CLI, say before they try that nothing may stop
the commit, and it may really happen.** Let them choose: try it on something
they would commit anyway, as the first run says, or skip to the demo.

## Step 3. One real brief, report and check

First run step 4, on something small and theirs. Help them write a one line
brief: a goal, a scope, a fence. Keep it as one line typed at you, as the first
run does. For a task, one line is the whole brief
(`formwork/templates/brief.md`), so do not save it as a file. If they want it
saved anyway, take its number from
`formwork/check/checks/work-paired --next .`, never from counting.

Then do only that, run `formwork check`, report in about four lines as the
first run shows, and **stop**. Say plainly that stopping is the point. A
saved brief closes only with their own two lines (`accepted:` and
`in my words:`). You do not write those for them.

## Step 4. How the pieces fit

From `formwork/onboarding.md`, section "Who says what". Use what Step 0 found:
their own instruction file, skills and agents, and where formwork sits beside
each. Point out anything that will bite:

- one of their files has the same name as a kit role or skill;
- their instruction file has no routing lines;
- a skill of theirs in `.claude/skills/` has no `UPSTREAM.md`, which turns the
  `skill-provenance` check red.

Say what to do about each. Do not do it unless they say so.

## Step 5. Make it theirs

From `formwork/onboarding.md`, section "Make it yours". Ask what they would
change first. Show only the rows that answer it, and say for each whether
`formwork sync` keeps it or what to list under `local` so it does.

## Step 6. Stop

Two lines: where the reference is (`formwork/onboarding.md`,
`formwork/capabilities.md`), and that a new piece of work starts with a brief.
Then stop. Do not start the next thing.
