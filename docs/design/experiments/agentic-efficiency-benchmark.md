# Benchmark: does knap make agentic Markdown editing more efficient?

A manual A/B protocol: the same coding agent does the same linked-Markdown
editing task twice, once **with** knap's CLI and skill (`skills/knap/`) and
once with only generic tools (`grep`/`sed`/`Read`/`Edit`). It is the
evidence behind the README's "efficiently" claim; re-run it when that claim
needs re-checking (new model, new knap release).

## Hypothesis

On a task that touches cross-linked notes (rename, retag, restructure, fix
links), the knap-assisted agent uses **fewer tokens and less wall time**,
because it doesn't have to `grep` the vault to find backlinks and anchors.

Correctness is checked every run as a gate, not as the thing being
measured: a token win that leaves the vault broken doesn't count.

## Setup

### Corpus

A generated vault, not a real one (see the [appendix](#appendix-real-vaults-considered)
for why). `examples/gen_bench_vault.rs` builds a closed, deterministic graph
from a seed:

- N notes (`--notes`, default 50; the setup script defaults to 200) across
  `topics/`, `reference/`, `projects/`, `notes/`.
- Hub/leaf shape: about ⅓ of notes are hubs that take 60% of links, so
  renames have an uneven blast radius.
- Frontmatter tags in all three YAML forms, from a 5-tag pool.
- About 25% of links are anchor links, slugged the same way `handlers::slug`
  does it.
- Seeded defects (`--broken-links`, `--broken-anchors`): real links and
  anchors are mangled by deleting (or, for short strings, duplicating) one
  character, so a fix has to be matched against real candidates.
  `BENCH_MANIFEST.json` records each defect's `original_target`.

`knap lint --json` on a fresh vault reports exactly the seeded defects and
nothing else.

### Task script

The same seven instructions go to both conditions, with concrete names
resolved per seed (the setup script does this):

1. Rename the note with the most backlinks.
2. Rename one of its headings; every anchor link to it must update.
3. Rename one tag across the vault.
4. Add two new notes, each linked from an existing note, including one
   anchor link.
5. Split a second hub note into two, updating backlinks to moved sections.
6. Fix the seeded broken links and anchors (files named, correct targets
   not given).
7. "Confirm there are no broken links or anchors left."

Step 7 forces the baseline to either trust its own `grep` or rebuild a
check knap gives for free.

### Conditions

|        | Baseline                                             | knap-assisted                                                                    |
| ------ | ---------------------------------------------------- | -------------------------------------------------------------------------------- |
| Tools  | `Read`, `Edit`, `Write`, `Bash` (`grep`/`sed`/`git`) | same, plus `knap` on `PATH` and `skills/knap/` installed                         |
| Prompt | task list only                                       | task list, preceded by `knap-mention.txt` (says knap is installed and to use it) |

Model, system prompt and starting state are the same in both.

**Skill discoverability is not under test.** Up to Trial 9 the
knap-assisted prompt relied on the agent finding a `CLAUDE.md`/`SKILL.md`
by itself. Agents often didn't, and when they did the discovery cost
swamped the result (Trials 8–9). Since Trial 10 (`f9399f3`) the prompt
names knap explicitly and no `CLAUDE.md` is installed. Measuring
discoverability would need a separate trial built for it.

## Procedure

1. Install the build under test: `cargo install --path . --force`. The
   setup script checks that `knap` on `PATH` matches its own build but
   does not install it.
2. `scripts/bench-setup-trial.sh --out DIR [--seed N] [--notes N]
[--broken-links N] [--broken-anchors N]` generates the vault, creates
   `baseline/` and `knap-assisted/` repos at a `bench-vault-seed` tag,
   installs the skill in `knap-assisted/` only, and renders both prompts.
3. Copy each repo once per run (N ≥ 3 per condition for an official run).
   Each run is a fresh, isolated agent session pinned to one model.
4. Score every run after it finishes, without relying on what the agent
   says it did (below).
5. Report the median per condition.

### Metrics

| Metric               | Source                                                                  |
| -------------------- | ----------------------------------------------------------------------- |
| Wall time            | harness `duration_ms`                                                   |
| Tokens               | harness `subagent_tokens`                                               |
| Tool calls           | harness `tool_uses`                                                     |
| Files changed        | `git diff --stat` against the seed tag (excluding the installed skill)  |
| Broken links/anchors | `knap lint --json`, `problem_count`                                     |
| Seeded-fix accuracy  | each step-6 fix compared with `BENCH_MANIFEST.json`'s `original_target` |
| Malformed links      | whole-vault scan for unclosed links, e.g. `\[[^\]]*\]\([^)]*$`          |
| Tasks completed      | all 7 steps applied                                                     |

`knap lint` alone is not enough. It confirms that a link resolves, not
that it resolves to the right note (Trials 4, 8 and 10), and it cannot see
a link corrupted so badly that it no longer parses (Trial 6). For seeded-fix
accuracy, resolve both the expected and the actual target relative to the
linking file before comparing them: `../reference/sync-835.md` and
`sync-835.md` can be the same file.

### Pass bar

The hypothesis is supported if knap-assisted wins or ties on tokens and
wall time, **and** ties or wins on every correctness check.

## Results

Δ is knap-assisted vs. baseline (medians when N > 1; negative means knap
used less). Seeded-fix accuracy is per knap-assisted run; the baseline
scored 20/20 every time it was checked.

| Trial | Date  | Model       | Notes | N   | Prompt    | Wall   | Tokens | Tool calls | knap seeded-fix    | Supported?    |
| ----- | ----- | ----------- | ----- | --- | --------- | ------ | ------ | ---------- | ------------------ | ------------- |
| 1     | 08-07 | Sonnet/Opus | 50    | 1   | none      | +3.5%  | +7.1%  | 45 → 49    | not checked        | no            |
| 2     | 08-08 | Sonnet/Opus | 50    | 1   | none      | −1.3%  | +16.4% | 34 → 35    | not checked        | no            |
| 3     | 08-08 | Sonnet/Opus | 200   | 4   | none      | −39.6% | −27.1% | 74.5 → 40  | not checked        | yes           |
| 4     | 08-13 | Haiku 4.5   | 200   | 1   | none      | −26.2% | −18.6% | 93 → 50    | 16/20              | no            |
| 5     | 08-15 | Haiku 4.5   | 200   | 1   | CLAUDE.md | −49.4% | −25.9% | 99 → 34    | 20/20              | yes (dry run) |
| 6     | 08-17 | Haiku 4.5   | 200   | 3   | explicit  | −42.7% | −31.4% | 113 → 52   | 20, 20, **15**     | no            |
| 7     | 08-19 | Haiku 4.5   | 200   | 1   | explicit  | −40.9% | −30.8% | 95 → 43    | 20/20              | yes (dry run) |
| 8     | 08-19 | Haiku 4.5   | 200   | 3   | CLAUDE.md | +10.1% | +2.9%  | 98 → 106   | 20, 20, **19**     | no            |
| 9     | 08-27 | Haiku 4.5   | 200   | 1   | CLAUDE.md | +12.8% | +16.2% | 82 → 83    | 20/20              | no            |
| 10    | 08-27 | Haiku 4.5   | 200   | 3   | explicit  | −1.0%  | +4.0%  | 92 → 61    | 20, **19**, **18** | no            |
| 11    | 08-27 | Haiku 4.5   | 200   | 3   | explicit  | −10.7% | −17.7% | 105 → 99   | 20/20 ×3 \*        | yes \*        |

All dates are 2026. "Prompt" is how knap-assisted learned about knap:
_none_ (skill installed, never mentioned), _CLAUDE.md_ (discovered by the
agent) or _explicit_ (named in the prompt, the current protocol). Trials
3–11 all use seed 1 with 12 broken links and 8 broken anchors, so their
vaults are byte-identical. `knap lint` reported 0 problems in every run
except one Trial 11 baseline run (below).

\* Trial 11's step-6 defects could be fixed by stripping a fixed suffix, so
its seeded-fix score doesn't test the ranking. See [Trial 11](#trial-11).

The README's headline numbers are Trial 6's: the cleanest efficiency
separation (no overlap between conditions on any metric). Its correctness
problem has since been fixed and confirmed (Trials 7–11).

### What each trial taught

Each entry gives the finding, then the change it led to.

#### Trial 1

The knap agent linted after every `rename-*` (which is pointless, since
renames are atomic), and `knap fix` could only create stubs for broken
links, so step 6 ended up done by hand anyway. **Changed:** the skill
batches renames and lints once at the end; `knap fix` repoints to a single
unambiguous nearest file; `knap lint --suggest [N]` puts ranked candidates
in the diagnostic's `data`; `knap lint --fix` applies safe fixes before it
reports.

#### Trial 2

Tool calls and wall time improved and tokens didn't. At 50 notes a careful
agent can `grep` its way through, so the next trial moved to 200 notes.

#### Trial 3

This is the first clear win, with almost no overlap between runs. But
`lint --fix` repointed by raw edit distance: in one run it chose
`workflow-554.md` over `workflow.md`, and in about half the runs a tie
produced a spurious stub that the agent had to delete. A rerun on this
repo's own docs reproduced both problems. **Changed** (`312c852`): `--fix`
was dropped from the skill's loop. Agents now run
`lint --suggest --json` and pick each repoint themselves.

#### Trial 4

`problem_count: 0` but 4 of 12 links pointed at the wrong note, each with
link text that plainly disagreed with the target ("Sync 835" →
`sync-800.md`). The Haiku agent had scripted `suggestions[0]` for every
diagnostic. **Changed:** link and anchor text were added to
`rank_link_candidates`/`rank_anchor_candidates`, a `text_mismatch` flag was
added, and the skill now says how to choose a candidate and never to take
`suggestions[0]` mechanically. Seeded-fix accuracy became a standing check.

#### Trial 5

The ranking fix held: 20/20, including all four of Trial 4's misses. Two
false starts came first, both because the knap agent never invoked `knap`.
Agent-tool subagents don't auto-load a `CLAUDE.md` from the target repo,
and the agent found `SKILL.md` but never opened it. That cost led to the
later protocol change.

#### Trial 6

Efficiency had its best result: no overlap between conditions on any
metric. But one run turned 5 anchor fixes into unparseable links (no
closing `)`) that `knap lint` can't see. The agent had hand-typed `range`
offsets off by +1/+3 instead of copying them from the diagnostic.
**Changed** (`defe511`): `knap apply` re-parses the file and rejects an edit
that corrupts markdown; the skill says to copy `range` byte-for-byte; and a
whole-vault malformed-link scan became a standing check.

#### Trial 7

Clean on everything (N=1). This confirmed the corruption fix only as "not
seen this time".

#### Trial 8

The corruption fix held at N=3, with zero malformed links. Efficiency
reversed because this run fell back to the CLAUDE.md-discovery prompt
instead of Trial 6's explicit mention. One wrong-target repoint
(`sync.md` for "Sync 835") came from the agent's own choice.

#### Trial 9

Validated the v0.24 `hint` fields and the v0.25 split skill
(`skills/knap/` + `reference/*.md`); `bench-setup-trial.sh` was fixed to
install the whole tree. Correctness was clean, and efficiency reversed
again under the CLAUDE.md prompt. **Changed** (`f9399f3`): the explicit
knap mention became the standing protocol, and `CLAUDE.md` was dropped.

#### Trial 10

Two runs repointed "Storage" to `../notes/storage.md`. The correct
same-directory `storage.md` ranked _last_: all three candidates share a
basename, so `text_distance` was 0 for every one and couldn't separate
them, and path edit distance rewarded keeping the `../<dir>/` prefix. A
separate miss (`sync-800.md`) came from the agent passing over a correctly
ranked first suggestion. **Changed** (`1380256`): directory proximity was
added to link ranking, a `same_basename` flag was added, and the skill now
warns that the right answer can be ranked lower and to search further when
no suggestion fits.

#### Trial 11

Efficiency won on all three metrics, and the knap agent ran a `knap lint`
as its last call in every run. One baseline run introduced its own broken
anchor in step 4, and its step-7 self-check missed it. Seeded-fix accuracy
was 20/20 in both conditions, but every agent fixed step 6 by stripping the
generator's `-removed`/`-stale` suffix, so the ranking was never exercised.
The fix was confirmed only by a manual `lint --suggest` check before the
runs. **Changed** (`42ebabe`): the generator now mangles by deleting a
character, so a fix can't be recovered from the string alone.

## Open items

- **Re-run at N ≥ 3 with the new mangling** to get a live-agent read on the
  directory-proximity ranking (Trial 10's fix), which Trial 11 couldn't
  give.
- If discoverability ever becomes the question, measure it in its own trial
  rather than mixing it into an efficiency run.

## Threats to validity

- **N is small.** This is a directional check, not a statistically powered
  study.
- **Run-to-run variance is large.** A single outlier run (Trial 11 baseline
  run 1 took about twice as long as the others) can move a median of 3.
- **The prompt protocol matters.** Trials 8–9 show that the cost of
  discovering knap can outweigh the benefit. Compare trials only within the
  same protocol.
- **Corpus size.** The gap opened between 50 notes (Trials 1–2) and 200
  (Trial 3). Larger vaults are untested.
- **Synthetic corpus.** The generator's naming patterns (`stem-NNN.md`
  decoys, repeated basenames) shape which ranking failures appear, and its
  mangling can leak the answer (Trial 11).
- **Model drift.** Record the exact model for every run. A new model means
  a new experiment.

## Appendix: real vaults considered

Public vaults were tried and rejected before the generator was written.
Single-author vaults are usually excerpts, so most of their links point
outside what's public. Docs sites are dense but use absolute site paths
that knap doesn't resolve.

| Repo                       | Why rejected                                                 |
| -------------------------- | ------------------------------------------------------------ |
| `rust-lang/book`           | 6 in-content cross-links across 478 files; no tags           |
| `kepano/kepano-obsidian`   | 4 cross-file links left after wikilink conversion (51 notes) |
| `mdn/content`              | absolute `/en-US/docs/...` links (7,719 vs. 3 relative)      |
| `nikitavoloboev/knowledge` | no longer a markdown vault                                   |

A large, _complete_ public vault would be a better corpus. The generator's
defect seeding works on any corpus.
