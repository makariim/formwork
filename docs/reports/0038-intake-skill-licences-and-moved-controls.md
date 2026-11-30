---
report: 0038
brief: 0038
date: 2026-11-30
---

# 0038 Skills with several licences; controls a change moved

## For you

Three of the four changes are in. One is not, because the kit's own guard refused it, and that refusal is right.

The skill guide now says to read every licence and notice file in a source, not only the first. The record names the file that covers the skill text, by its original name. That file's text goes into `LICENSE` so the provenance check can hash it. Unclear terms go to `legal` or to you, or the skill stays out. An attribution licence gets its attribution written in the record. The claude-bughunter repository is named as the example.

The `ux` role's consistency section has the new line about moved, hidden or removed controls, with its limit beside it. The changelog has an Unreleased entry with both changes and their sources. No version bump.

Not done: the one line in the `skill-provenance` check's CANNOT TELL text. The guard refuses any edit under `formwork/check/checks/` because changing a check is a decision for the human. I did not switch the guard off. If you want the line, it is one sentence to add after "A folder that says `written here` when it was not.": "Which of several licences in the source covers the skill." The changelog does not claim it.

The overlap scan is red, but not because of this work. My first wording of the `ux` line and the changelog shared phrases with a private source, because the brief's words came from there. I reworded both. Now no file I changed has a hit. What is left is 27 file pairs. 26 are in files this brief did not touch, matched against a pool of private source files that has more than doubled since brief 0037 (14,856 then, 33,817 now). One is the brief file itself, which shares a passage with a private source. Someone should judge those 27 before the next release, as 0037 did. The privacy scan is clean.

The brief stays open. The report template says your read-back closes it, and marking it done without the Accepted lines would turn the gate red.

The gate was green on this work. Two things changed at the end. Writing this report made the standing check red, because the standing brief was older than the report, so I added one dated entry to the standing brief for the director to rewrite. Then a new brief, 0039, appeared while I worked. Its size and its gate are not valid, and that turns two checks red. I did not touch it.

## Accepted

## For the director

### What changed

- `formwork/bring-a-skill.md`: the licence paragraph under step 2.
- `formwork/roles/packs/ux.md`: section 7, the moved controls line with its limit.
- `.claude/agents/ux.md`, `.codex/agents/ux.toml`, `.gemini/agents/ux.md`: regenerated from the pack.
- `CHANGELOG.md`: an Unreleased section, two entries.
- `docs/standing.md`: one dated entry for 0038 and the front matter date, so `standing-current` passes. The director rewrites it.
- This report.

### What was run

- `formwork/fw roles` then `formwork/fw roles --all`: 3 files written in the end (the three `ux` files).
- `formwork/fw test`: "578 tests, all passed".
- `formwork/fw check` before this report: "GATE: green. 19 check(s), each shown to reject the wrong and accept the right."
- `formwork/fw check` at the end: "GATE: red. 2 check(s) failed". Both on `docs/briefs/0039-self-onboarding.md`, a brief written during this session by someone else: `task-size` (size 'small' is not a known size) and `gates` (no brief names stream '0038 reports'). Every other check ok.
- `python3 ~/.formwork/tools/privacy_scan.py .`: "clean. 1597 files examined, 18 entries, 1 allowed".
- `python3 ~/.formwork/tools/overlap_scan.py .`: "RED. 308 shared 12-word run(s), 27 file pair(s); 1597 published, 33817 source files examined". Hits by category: 0 in changed files (the report itself has 1 run, its own git status line naming its path); 26 in unchanged kit files (research pitfalls, research question template, a round file, the parallel operations page, FORMWORK.md, a logo, the 1.1.0 wheel RECORD); 1 in the brief file. Sources: private project folders.

### The check

Red at the end, 2 of 19, both on brief 0039, not on this work. Green on this work alone before 0039 appeared.

### Git status

```
 M .claude/agents/ux.md
 M .codex/agents/ux.toml
 M .gemini/agents/ux.md
 M CHANGELOG.md
 M formwork/bring-a-skill.md
 M formwork/roles/packs/ux.md
?? docs/briefs/0038-intake-skill-licences-and-moved-controls.md
?? docs/reports/0038-intake-skill-licences-and-moved-controls.md
```

Plus ` M docs/standing.md` and `?? docs/briefs/0039-self-onboarding.md` (not mine), added after the snapshot above.

Nothing staged.

### The three that matter

- **Done but not asked for**: one entry in `docs/standing.md` to keep `standing-current` green. Regenerated the three `ux` role files, because `generated-current` is red otherwise. Reworded the `ux` line and the changelog entry away from the brief's exact phrasing to clear the overlap scan; the meaning and the limit are unchanged.
- **Asked for but not done**: item 2, the `skill-provenance` docstring line. Refused by `protected-files`. Left for the human.
- **Wrong in the brief**: the overlap scan cannot be clean for this brief alone; it was already red on untouched files against today's private source pool. And item 2 assumes a session may edit a check, which the guard does not allow.
