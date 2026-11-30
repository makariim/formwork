---
brief: 0038
stream: kit
title: Two changes from the intake loop: skills with several licences, and controls a change moved
status: open, 2026-11-30
starts: now
size: task
---

# 0038 Skills with several licences; controls a change moved

## His words (2026-11-30)

He shares tools and papers he finds so formwork keeps up with the field: "when i share this with you to work on each one by researching and stealing the ideas and applying it properly on formwork". After the second batch he said: "start work on them now" (relayed by the Director).

A scout judged both changes and a challenger who had not scouted narrowed them. The full record with sources is kept privately; the public sources are named below.

## What to change

1. **`formwork/bring-a-skill.md`, the licence step (step 2).** One new paragraph. A source may hold more than one licence or notice file: say, one for its code, another for the text of its skills, and a notice that changes the terms. Read all of them. In `UPSTREAM.md`, name the file whose terms govern `SKILL.md`, using the name it has in the source, and put a copy of its text in `LICENSE` next to the skill, so the provenance check has a file to hash. If the terms for the skill are not clear, the `legal` role or the person makes the call; otherwise the skill stays out. When the licence asks for credit (CC BY 4.0 is one), write that credit into `UPSTREAM.md`. Public source, read 2026-11-30: elementalsouls/Claude-BugHunter, which has an MIT `LICENSE`, a CC BY 4.0 `LICENSE-CONTENT`, and a `NOTICE` that its README disagrees with.
2. **`formwork/check/checks/skill-provenance`.** No change to what it does. Its CANNOT TELL text gets one more case: it cannot tell which of several licences governs the skill. The tests stay as they are and still pass.
3. **`formwork/roles/packs/ux.md`, consistency (section 7).** One line: when a change moves, hides or takes away a control people were already using, they pay for it, so before the work counts as done, put every changed screen next to the same screen in the last release. Its limit goes beside it. Public source, read 2026-11-30, MIT: erkamyaman/unslop-anything. In a sample of poorly rated reviews of top chart apps, roughly 7 percent on the App Store and 5 percent on Google Play raised this, and a model labelled them in a single pass that no person checked. Not in `taste/`, no new check, no detected level.
4. **CHANGELOG.md**: an "Unreleased" entry with both lines and their sources. No version bump in this brief.

## Rules

- Formwork is public. No word about the Director, his projects, his employer or any private name enters any file, report or commit message. Run the release scans from brief 0037 (`~/.formwork/tools/privacy_scan.py .` and `overlap_scan.py .`) before reporting; report counts and categories only.
- Run `formwork test` (or the repository's own test command) and `formwork check`; both green before reporting.
- No git writes; the Director commits after a separate check session reviews the change.
- Plain English, no dashes, style.md applies.
- Report `docs/reports/0038-intake-skill-licences-and-moved-controls.md` in the report template's shape, "For you" first. SendMessage the session named "Director" at the end or at any stop.
