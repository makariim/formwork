# Check of the intake loop task, before 1.2.1

Date 2026-12-01. A separate check session. It built nothing and changed no
file except this one.

## Verdict

**The text is ready. The release is not: fix first.** Both sentences are
true against the code, clear, free of dashes and free of private words. Tests,
the gate and the privacy scan are green. The overlap scan is red on 5 file
pairs. None of them carries private content into the kit, but RELEASING.md
says a red scan is a stop, so 1.2.1 waits until the scan says clean.

## What I ran, and what it printed

- `formwork/fw test`: "53 passed, 0 failed" and "578 tests, all passed".
- `formwork/fw check`: "GATE: green. 19 check(s), each shown to reject the
  wrong and accept the right."
- `python3 ~/.formwork/tools/privacy_scan.py .`: "privacy_scan: clean. 1611
  files examined, 18 entries, 1 allowed".
- `python3 ~/.formwork/tools/overlap_scan.py .`: "overlap_scan: RED. 48 shared
  12-word run(s), 5 file pair(s); 1611 published, 33836 source files
  examined". Its exit status was not captured (the run sat behind a pipe):
  NOT ESTABLISHED.
- A search of the diff for en and em dashes, and for spaced hyphens: none.
- A search of the diff for the owner's private project and person names: none.

## Sentence 1, `formwork/bring-a-skill.md`

True. `formwork/check/checks/skill-provenance`, `problems_in`, hashes
`["SKILL.md"] + licences[:1]`: `SKILL.md` and the first licence file by sorted
name. Nothing else in the folder is read. A second licence file, or a sha256
line in `UPSTREAM.md` for any other file, is ignored, so "any other file ...
can change without the check noticing" holds. It fits under "What this does
not do" beside the bullet that already describes the check. Clear and short.

## Sentence 2, `formwork/operations/README.md`

True and consistent. RELEASING.md names no re-check, so nothing contradicts
it. "Scope freeze before release" a few lines below allows only fixes for
breakage after the freeze; the new sentence says such a fix needs the
re-check again, which agrees.

One optional wording point, not a blocker: "It covers the files it read"
could be read as "only the files it opened". A re-check reruns every gate, so
it covers the repository as it was when it ran. "It covers the files as they
were when it ran" says that without the doubt.

## CHANGELOG and standing

- CHANGELOG `Unreleased`: matches both sentences and the style of the 1.2.0
  entries (source and read date).
- `docs/standing.md`: true where I could check it. The `v1.2.0` tag is on
  `335432a` and on origin (`git ls-remote --tags origin v1.2.0`). The PyPI
  upload waiting for a token is the director's claim: NOT ESTABLISHED here.
  One small inaccuracy: "Briefs 0036 to 0039 stay open ... (open briefs at the
  limit of 5)" lists 4. The fifth is 0034, also open
  (`grep -h "^status:" docs/briefs/*.md`). Name it, or say "0034 and 0036 to
  0039".

## Fix first, for the release

1. **The overlap scan must say clean.** The 5 pairs, all against one private
   project of the owner's:
   - `CHANGELOG.md` line 11, `formwork/bring-a-skill.md` line 128 and
     `formwork/operations/README.md` lines 212 to 213 share runs with that
     project's intake record, because the record holds the proposed wording.
     The wording is about public sources and the kit's own code. Nothing
     private flows into the kit.
   - `docs/design.md` line 159: the intake record quotes the kit. Same
     direction, harmless.
   - `FORMWORK.md` lines 246 to 250: that project carries a copy of the kit's
     own root `FORMWORK.md`. The scan skips installed `formwork/` folders but
     not this root file (already noted in `docs/reviews/check-0038-0039.md`,
     item 9).
   The allow list lives outside the repository, so this is the owner's step:
   allow entries for these pairs, or a skip rule for the root kit file.
2. **Standing:** add 0034 to the list of open briefs (above). Small.

The optional wording point under sentence 2 is the builder's call.

## Recheck

Date 2026-12-01, same session, after the director reworded both sentences,
the CHANGELOG entry and the standing entry.

**Verdict: ready, with one small fix and one owner step.** Both sentences are
true, clear, free of dashes and free of private words. The three pairs the
first check found on the new text are gone. Two pairs remain, both kit text
going outwards; proposed allow entries clear them (shown below). Release once
the owner has added them.

### What I ran, and what it printed

- `formwork/fw test`: "578 tests, all passed", exit 0.
- `formwork/fw check`: gate green on 19 checks, exit 0 (the line is not
  quoted here: its full wording matches a private record and trips the
  overlap scan).
- `python3 ~/.formwork/tools/privacy_scan.py .`: "privacy_scan: clean. 1612
  files examined, 18 entries, 1 allowed", exit 0.
- `python3 ~/.formwork/tools/overlap_scan.py .`: "overlap_scan: RED. 34 shared
  12-word run(s), 2 file pair(s); 1612 published, 33836 source files
  examined", exit 1.
- The same scan with the proposed entries added, through `--allow` and a
  temporary concatenation of the real list and the proposal (the real list is
  untouched): "overlap_scan: clean. 1612 published, 33836 source files
  examined, n=12, 462 baseline files and 46 allow entries subtracted", exit 0.
- Diff searches for en and em dashes, spaced hyphens and the owner's private
  names: none in new text.

### The new text

- **`bring-a-skill.md`.** True: `problems_in` hashes `SKILL.md` and
  `licences[:1]`, the first licence file by sorted name, and nothing else.
  "`formwork check` stays green" holds for a project skill: no other check
  reads `.claude/skills/` (`hidden-unicode` and `kit-leak-scan` read kit
  files and generated roles only). **One fix:** "a skill of 327 files" is a
  number with no command beside it. I did not measure it, so it is NOT
  ESTABLISHED here. Drop the count, or give the command that produced it.
- **`operations/README.md`.** True, and clearer than before: "the work as it
  stood when it ran" settles the point raised in the first check.
- **CHANGELOG.** Matches both sentences.
- **Standing.** Now names 0034. Five open briefs, matching
  `grep -h "^status:" docs/briefs/*.md`.

### The two pairs left, judged

1. `FORMWORK.md` lines 246 to 250, runs reaching line 262, against a private
   project's root `FORMWORK.md`. That file is byte identical to the kit's
   (`diff -q` printed nothing). The section changed after 1.0.1, the only
   release in the scan's baseline, so it shows. Kit text going outwards.
   Adding the 1.2.0 sdist to the baseline would likely clear it too (not
   tested).
2. `docs/design.md` line 159, against that project's intake record, which
   quotes the kit's design table row. Kit text going outwards.

Proposed entries, in the list's `text | reason` form, are in the session's job
folder, outside the repository (path sent to the director). One trap found on
the way: an entry whose text starts with `#` is read as a comment, so the
first entry leaves out the heading's `## `.

## Final check

Date 2026-12-01. A fresh check session. It built nothing and changed no file
except this one.

**Verdict: fix first, one owner step.** The text is ready. The overlap scan is
red on one pair, and RELEASING.md says red is a stop. The pair is the kit's
own gate output quoted in this review and in a private report. One allow
entry clears it. Then 1.2.1 is ready.

### The README claim, measured

In `/tmp/fwfinal.SW6K/proj`, with `FORMWORK_STATE_DIR=/tmp/fwfinal.SW6K/state`,
using the 1.2.0 build at the try folder (`formwork --version`: "formwork-kit
1.2.0"):

- `formwork init`: wrote the kit and printed "Next:  formwork install
  --runtime claude-code". Its own hint matches the README.
- `formwork install`: exit 2, "Cannot tell which runtime this project uses:
  no runtime directory found." Failure, as the README now says.
- `formwork install --runtime claude-code`: exit 0.
- `formwork check` (straight after install): exit 0, gate green on 19
  checks (line not quoted, as above). The same after `formwork setup
  --defaults`.
- Plain `formwork setup` with no terminal: exit 2, "setup asks questions, and
  nothing is typing here." Expected outside a terminal. The README line is
  for a person at a terminal, so this is not a defect in the claim.

The README claim holds: 19 checks, and `--runtime claude-code` is needed.

### The diff

- **`bring-a-skill.md`.** True against `problems_in` (hashes `SKILL.md` and
  `licences[:1]` only). The unmeasured "327 files" count from the recheck is
  gone. Sourced and dated.
- **`operations/README.md`.** True, unchanged since the recheck.
- **CHANGELOG `Unreleased`.** Three entries, matching the README change and
  both sentences.
- **`docs/standing.md`.** Names 0034 and 0036 to 0039, five open briefs.
  It does not yet mention the README change; small, the director's call.
- No en or em dashes in the diff (`git diff | grep -nP '[\x{2013}\x{2014}]'`
  matched only an old context line with a plain hyphen bullet). No private
  names in new text.

### What I ran, and what it printed

- `formwork/fw test`: "53 passed, 0 failed" and "578 tests, all passed",
  exit 0.
- `formwork/fw check`: "GATE: green. 19 check(s) ...", exit 0.
- `python3 ~/.formwork/tools/privacy_scan.py .`: "privacy_scan: clean. 1612
  files examined, 18 entries, 1 allowed", exit 0.
- `python3 ~/.formwork/tools/overlap_scan.py .`: "overlap_scan: RED. 2 shared
  12-word run(s), 1 file pair(s); 1612 published, 33856 source files
  examined", exit 1.

### The one pair left

`docs/reviews/check-1.2.1.md` line 96 (the recheck's quote of the gate line)
against a private hub report, line 96, which quotes the same gate output.
The text is the string `formwork check` prints. Kit text, nothing private.
The two pairs the recheck found (`FORMWORK.md`, `docs/design.md`) are gone.

Fix, the owner's step: an allow entry for the gate sentence ("each shown to
reject the wrong and accept the right"), since every review quotes it. This
section quotes it again, so without the entry the scan will likely show more
runs here (not rerun after this append: NOT ESTABLISHED). The other choice is
to leave this review file out of the release commit.
