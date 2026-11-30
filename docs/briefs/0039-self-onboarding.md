---
brief: 0039
stream: kit
title: Formwork onboards the person who just installed it
status: open, 2026-11-30
starts: now
size: task
---

# 0039 Self onboarding: formwork teaches its new user to work with it

## His words (2026-11-30, relayed by the Director)

He will share the formwork link with developer friends who will install it and start working. He wants formwork itself to understand that it can onboard the person who just installed it: how to work with formwork, how to harness their own agent setup with it, and how to customise it for themselves.

## What to settle first (read before designing)

- `formwork/first-run.md` (the real first run) and `docs/first-run.md` (the design record, kept as written; it says which parts were wrong). Self onboarding must build on the first run, never contradict it, and keep its principle: let a rule catch something in front of the person in the first minutes, rather than lecture.
- README.md, FORMWORK.md, FAQ.md, the role files, `bring-a-skill.md`, the CLI's commands, and how a repository adopts formwork today.
- Name what is missing for a newcomer today, by reading those files as one, before writing anything.

## Shape of the change (adapt to what the reading shows)

1. An onboarding path the agent itself runs when a person installs formwork or asks "how do I use this": it finds out what the person works on and what they already have (instruction files, skills, agents), then walks them, one short step at a time, through: what formwork is and is not; a first brief, report and check on their own repository; how instruction files, roles and skills fit together; how to customise (their own rules, roles, packs, skills via bring-a-skill) and how to keep custom parts across `formwork sync`.
2. Where it lives: likely a role or skill plus one page, wired so a fresh agent finds it from the entry files. Choose the smallest wiring that a fresh session actually discovers; show by a test or a dry run that it does.
3. One line in README's start section pointing at it.
4. CHANGELOG "Unreleased" entry. No version bump.

## Rules

- Formwork is public. No word about the Director, his projects, his employer or any private name in any file, report or commit message. Run the release scans (`~/.formwork/tools/privacy_scan.py .` and `overlap_scan.py .`) before reporting; counts and categories only.
- `formwork test` and `formwork check` green before reporting.
- No git writes; a separate check session reviews before the Director commits.
- Plain English, no dashes, style.md applies.
- End: a report in docs/reports/0039-self-onboarding.md and one line by SendMessage to the session named "Director".
