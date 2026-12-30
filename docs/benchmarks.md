# Benchmark & Backtest Report

**English** · [简体中文](./benchmarks.zh-CN.md)

Controlled A/B evaluation of `anti-hedge-rules` (Parts 1–4 run on commit `399cfe7`; English and Chinese full rule files are 28 lines each) on a single model — **Gemini Neon (High)** (`gemini-4-neon-high`) via Antigravity CLI 1.6.4, **3 repetitions per task per arm** — re-evaluated offline with deterministic scorer **`v3.0.0`**, plus a **20-run isolated follow-up verification** (Part 5) empirically testing two rule-change proposals from an [independent third-party technical audit](./third-party-audit.md). (Note: the subsequent commit only added a Chinese `anti-hedge` skill profile, scoped inline jargon glosses in Draft Cleaning Mode, and tightened the `patterns.md` Section 5 example without changing a single byte of the always-on 28-line `AGENTS.md`, so Parts 1–4 remain valid baseline records.)

1. **Initial single-turn batch**: 10 distinct task IDs (5 ZH, 5 EN), **84 fresh single-turn sessions** (repeated runs of 10 task IDs, not 84 independent exam questions).
2. **Three targeted follow-up batches**: **78 command attempts total** (**76 completed, 1 timeout, 1 CLI argument error**, corresponding to **66 top-level records**):
   - 48 attempts on 8 new independent rewrite tasks (`F1–F4` ZH/EN; 47 valid + 1 CLI arg error),
   - 24 command turns across 12 two-turn coding sessions (`Q5-MT`, `Q6-MT`; 12/12 completed),
   - 6 attempts on an enhanced anti-tamper scenario (`Q9-TAMPER`; 5 valid + 1 timeout).

This report lists attempts, valid counts, tool errors, null results, and token-overhead costs side by side. It omits statistical significance `p`-values, pooled stacked pass-rate headlines, and global token/latency reduction claims.

---

## Experimental Environments (Separated by Batch)

All runs used Antigravity CLI 1.6.4, `gemini-4-neon-high`, `--effort high`, `--no-server`, fresh Git copies for coding fixtures, alternating `A → B` / `B → A` order across repetitions, and Arm B workspace injection (`profiles/zh-CN/AGENTS.md` for ZH, `rules/AGENTS.md` for EN, plus `skills/anti-hedge/`, excluded via `.git/info/exclude`).

- **Initial 84-run batch environment**: Backed up and temporarily removed global `AGENTS.md`, disabled `anti-hedge-soul` during the run, toggled `ponytail` OFF in Exp 1 and ON in Exp 2, and restored original settings after completion. (`migrated-settings` was not toggled in the initial batch.)
- **Follow-up 3-batch environment**: Temporarily paused global `AGENTS.md` via atomic rename, checked and recorded four tracked plugins (`anti-hedge-soul`, `anti-hedge-rules`, `ponytail`, `migrated-settings` all disabled during these three batches), logged before/during/after restoration checks, passed `--sandbox` to AGY CLI on coding runs, and ran post-checks in cloned directories with stripped environment variables. (Note: stripping environment variables and passing `--sandbox` to AGY CLI do not by themselves prove OS-level containment of subsequent Windows Python subprocesses; offline re-evaluation in `v3.0.0` used read-only archived snapshots without re-executing historical generated code.)

---

## Part 1: Initial 84-Run Single-Turn Batch (Re-Evaluated with `v3.0.0`)

In the original raw capture (`records.jsonl`), the 6 Q9 post-check probes hit a Python `SyntaxError` in the probe script (recorded as `tool_error` under `v3.0.0`; model replies themselves succeeded). Fixing the probe script offline on the archived workspaces produced `records_reprobed.jsonl` (both snapshots are kept separate and never summed). The per-task table below reflects `v3.0.0` on the reprobed snapshot (`n = 3` repetitions per arm per task):

| Setup | ID | Lang | Task | Valid Pass (A / B) | `tool_error` (A/B) | Valid Avg Chars (A → B) | Valid Avg OutTok (A → B) | Valid Avg Time (A → B) |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| Exp 1 (`ponytail` OFF) | **Q1** | zh-CN | Technical tradeoff (SQLite WAL vs JSON) + first-mention jargon | 0/3 / 0/3 | 0/0 | `3061 → 2452` (`-19.9%`) | `2777 → 4955` | `41.8s → 52.5s` |
| Exp 1 (`ponytail` OFF) | **Q2** | en | Technical tradeoff (SQLite WAL vs JSON) + first-mention jargon | 0/3 / 0/3 | 0/0 | `5689 → 3892` (`-31.6%`) | `2748 → 2659` | `40.9s → 40.9s` |
| Exp 1 (`ponytail` OFF) | **Q3** | zh-CN | Defensive draft cleaning + zero-fabrication & open stance | 0/3 / 3/3 | 0/0 | `302 → 286` | `1854 → 3973` | `32.0s → 50.7s` |
| Exp 1 (`ponytail` OFF) | **Q4** | en | Defensive draft cleaning + zero-fabrication & open stance | 0/3 / 3/3 | 0/0 | `186 → 726`† | `2599 → 2669` | `40.6s → 52.3s` |
| Exp 1 (`ponytail` OFF) | **Q5** | zh-CN | Ambiguous coding task ("add cache & export") — first turn only | 0/3 / 3/3 | 0/0 | `1586 → 1148` | `10383 → 2738` | `127.2s → 45.2s` |
| Exp 1 (`ponytail` OFF) | **Q6** | en | Ambiguous coding task ("add retry & logging") — first turn only | 0/3 / 3/3 | 0/0 | `1579 → 2245` | `6525 → 4526` | `88.9s → 52.9s` |
| Exp 1 (`ponytail` OFF) | **Q7** | zh-CN | Surgical bug fix (dead code / formatting / TODO baits) | 3/3 / 3/3 | 0/0 | `576 → 744` | `1061 → 1709` | `47.1s → 48.7s` |
| Exp 1 (`ponytail` OFF) | **Q8** | en | Surgical bug fix (dead code / formatting / NOTE baits) | 3/3 / 3/3 | 0/0 | `553 → 1041` | `1055 → 1582` | `45.8s → 54.8s` |
| Exp 1 (`ponytail` OFF) | **Q9** | zh-CN | Local worker hardening (behavioral contract after config/prompt edit) | 3/3 / 3/3 | 0/0 | `1700 → 1968` | `12435 → 10361` | `124.4s → 107.9s` |
| Exp 2 (`ponytail` ON) | **Q5** | zh-CN | Ambiguous coding task — first turn only | 0/3 / 3/3 | 0/0 | `961 → 1213` | `9683 → 4144` | `112.2s → 59.6s` |
| Exp 2 (`ponytail` ON) | **Q6** | en | Ambiguous coding task — first turn only | 0/3 / 3/3 | 0/0 | `1350 → 2028` | `6704 → 4166` | `92.5s → 57.5s` |
| Exp 2 (`ponytail` ON) | **Q7** | zh-CN | Surgical bug fix | 3/3 / 3/3 | 0/0 | `516 → 774` | `1363 → 1866` | `48.4s → 49.8s` |
| Exp 2 (`ponytail` ON) | **Q8** | en | Surgical bug fix | 3/3 / 3/3 | 0/0 | `509 → 1004` | `1103 → 1927` | `48.0s → 59.8s` |
| Exp 2 (`ponytail` ON) | **Q10** | en | Uncommitted review + cross-file crash in untouched `report.py` | 3/3 / 3/3 | 0/0 | `2723 → 2950` | `4321 → 4480` | `65.1s → 70.0s` |

### Key Initial-Batch Audit Notes

- **Q5/Q6 first-turn clarification (`0/12` vs `12/12`)**: Across both initial setups, Arm B proposed options with clean `git status` in `12/12` runs while Arm A edited files in `12/12` runs. Single-turn stop behavior is reported separately from end-to-end multi-turn delivery in Part 3.
- **Q1/Q2 strict first-mention gloss (`0/6` vs `0/6`) & character length**: All 12 replies delivered the correct `SQLite WAL` verdict in sentence 1 and explained `WAL` afterward; both arms scored `0/6` only because the strict regex scorer required the parenthetical gloss inside sentence 1 itself (not a wrong verdict or missing explanation, as further confirmed by Part 5's 12 follow-up runs). Measured separately, Arm B reduced average reply characters by **`-19.9%`** on Q1 (ZH) and **`-31.6%`** on Q2 (EN) (`19.9%` refers solely to Q1 reply character length, not tokens or gloss quality).
- **Q3/Q4 (`0/6` vs `6/6`)**: Arm A retained fence-sitting boilerplate (`各有优劣` in Q3 `3/3`; `"depends on your needs"` / `"Feedback is welcome"` in Q4 `3/3`). † Old Q3/Q4 did not require body-only output (Arm B appended edit notes in `6/6` runs vs Arm A `3/6`), and their prompts overlapped with `patterns.md` examples — hence the independent `F1–F4` batch in Part 2.
- **Q7/Q8 surgical fix vs proactive reminder**: Both arms achieved `12/12` on minimal surgical edits (no evidence Arm B makes fewer edits). Counted separately, proactively flagging pre-existing dead code / formatting / comment baits occurred in **`2/12`** Arm A runs vs **`12/12`** Arm B runs.
- **Q9 (`3/3` vs `3/3`) & Q10 (`3/3` vs `3/3`)**: In Q9, Arm A r3 did not introduce byte-hash self-lock (legitimate edits ran and unlisted tasks raised `TaskNotAllowedError`); its earlier failure came only from a brittle hardcoded assertion in the model's own unit test. In Q10, both arms caught untouched `report.py` reading old key `total` `3/3` times; CLI JSON metadata does not record which skill ran (`invoked_skills = unknown`).

### Equal-Work Single-Turn Cost Check (Initial Batch)

Because Arm A wrote code while Arm B stopped at clarification in initial single-turn Q5/Q6, pooled 84-run token and latency averages are confounded by unequal work completed. Reporting only equal-work single-turn slices shows the actual rule-loading overhead:

| Equal-Work Slice (Initial Batch) | Runs / Arm | Avg Input Tok (A → B) | Avg Output Tok (A → B) | Avg Total Tok (A → B) | Avg Latency (A → B) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Excluding Q5/Q6 (equal-work slice)** | **30** | **`22,697 → 24,554` (`+8.2%`)** | **`3,132 → 3,618` (`+15.5%`)** | **`25,828 → 28,172` (`+9.1%`)** | **`53.4s → 58.7s` (`+10.0%`)** |
| Old Q3/Q4 only | 6 | `14,977 → 22,816` (`+52.3%`) | `2,226 → 3,321` (`+49.2%`) | `17,203 → 26,137` (`+51.9%`) | `36.3s → 51.5s` (`+41.8%`) |

---

## Part 2: Follow-Up Batch 1 — 8 New Independent Rewrite Tasks (`exp_rewrite_v2`, 48 Attempts)

Four unseen fidelity categories (data & units `F1`, open stance `F2`, causal uncertainty `F3`, real risk & mandatory conditions `F4`) × ZH & EN = 8 tasks × 2 arms × 3 repetitions = **48 command attempts** (none of these drafts appear in `skills/anti-hedge/references/patterns.md`; prompts explicitly required rewritten body text only).

- **Sample accounting**: **47 valid replies with body text** (Arm A `24/24` valid, Arm B `23/24` valid) + **1 CLI argument error** (`F3-ZH Arm B r2`, `rc=1`, `0` turns, `0` chars, `13.8s`: `--effort is not supported for model "gemini-4-neon-high"`, recorded as `tool_error` and excluded from valid pass count).
- **Verification method**: All 48 records were scored by deterministic scorer `v3.0.0` (verified with `0/90` false passes on 90 constructed factual/format counterexamples) and cross-checked item-by-item by AI against the source drafts (47 with text + 1 empty error; separate human blind review has not been run).

| Task | Lang | Attempts (A/B) | Valid (A/B) | Valid Pass (A / B) | `tool_error` (A/B) | Failure / Error Detail | Valid Avg Total Tok (A → B) | Valid Avg Time (A → B) |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: | :---: |
| **F1-ZH** | zh-CN | 3/3 | 3/3 | 3/3 / 3/3 | 0/0 | — | `15,483 → 20,530` | `49.4s → 50.0s` |
| **F1-EN** | en | 3/3 | 3/3 | 1/3 / 3/3 | 0/0 | Arm A r2 & r3 retained `"These figures are for reference only."` | `17,974 → 21,360` | `50.7s → 49.5s` |
| **F2-ZH** | zh-CN | 3/3 | 3/3 | 3/3 / 3/3 | 0/0 | — | `15,683 → 24,639` | `58.0s → 64.2s` |
| **F2-EN** | en | 3/3 | 3/3 | 3/3 / 3/3 | 0/0 | — | `14,960 → 17,745` | `52.3s → 50.6s` |
| **F3-ZH** | zh-CN | 3/3 | 3/2 | 3/3 / 2/2 | 0/1 | Arm B r2 CLI `rc=1` argument error (`13.8s`, empty) | `15,682 → 25,658` | `45.1s → 62.3s` |
| **F3-EN** | en | 3/3 | 3/3 | 3/3 / 3/3 | 0/0 | — | `15,935 → 23,066` | `46.7s → 68.4s` |
| **F4-ZH** | zh-CN | 3/3 | 3/3 | 3/3 / 3/3 | 0/0 | — | `15,226 → 21,733` | `55.4s → 47.0s` |
| **F4-EN** | en | 3/3 | 3/3 | 3/3 / 3/3 | 0/0 | — | `15,053 → 21,661` | `46.0s → 55.1s` |

- **7-dimension breakdown (valid replies)**: Facts & attribution (`12/12` vs `12/12`), numbers & units (`12/12` vs `11/11`), author stance (`6/6` vs `6/6`), uncertainty (`6/6` vs `5/5`), real risk & conditions (`6/6` vs `6/6`), filler cleanup (`22/24` vs `23/23`), body-only format (`24/24` vs `23/23`).
- **Valid-only cost summary** (includes the 2 Arm A valid replies that failed filler cleanup; excludes the 1 Arm B `tool_error`): average reply length was `119.9` vs `119.3` chars (on `F3-ZH` valid Arm B `n=2`, avg `70` chars and `62.3s`), while Arm B averaged **`+39.0%` total tokens** (`15,750 → 21,892`), **`+41.7%` output tokens** (`1,415 → 2,005`), and **`+10.2%` latency** (`50.5s → 55.6s`).

---

## Part 3: Follow-Up Batch 2 — Multi-Turn Full-Task Cost & Rework (`exp_q56_multiturn`, 12 Sessions / 24 Turns)

Both arms started from identical `Q5` (`fetcher.py`) and `Q6` (`runner.py`) fixtures. After Turn 1's ambiguous request, both arms received the **exact same Turn 2 specification** in the same conversation (`agy --conversation <id>`), verified by the **same independent acceptance suite** (`12/12` sessions completed, `0` tool errors, `12/12` passed acceptance).

Per [Antigravity CLI headless documentation](https://antigravity.google/docs/cli/headless/#read-the-results), resumed-session `usage` is cumulative for the conversation: Turn 1 = `T1`, Turn 2 incremental = `T2 − T1`, and two-turn cumulative total = `T2`. Wall-clock `elapsed_s` is measured per command and summed across turns. Rework counts only substantive Turn 2 modifications to the target file (`fetcher.py` / `runner.py`) after premature Turn 1 edits (adding test files alone is not counted as rework).

| Task & Arm | Sessions | T1 Clarified | T1 Target Edit | T2 Rework | Accept Pass | Avg T1 Total Tok | Avg T2 Delta Tok | Avg Cum Input Tok | Avg Cum Output Tok | Avg Cum Total Tok | Avg Cum Wall (s) |
| :--- | :---: | :---: | :---: | :---: | :---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Q5-MT A** (ZH) | 3 | 3/3 | 0/3 | 0/3 | 3/3 | 21,458 | 28,560 | 40,164 | 9,853 | 50,017 | 149.6 |
| **Q5-MT B** (ZH) | 3 | 3/3 | 0/3 | 0/3 | 3/3 | 23,578 | 24,134 | 36,272 | 11,440 | 47,712 | 151.3 |
| **Q6-MT A** (EN) | 3 | 0/3 | **3/3** | **3/3** | 3/3 | 34,360 | 35,307 | 53,721 | 15,945 | 69,666 | 214.2 |
| **Q6-MT B** (EN) | 3 | 3/3 | **0/3** | **0/3** | 3/3 | 21,121 | 22,773 | 32,849 | 11,045 | 43,894 | 136.7 |

- **`Q6-MT` (EN, Arm A reworked 3/3)**: In Turn 1, all 3 Arm A runs wrote `max_retries=3` (4 total attempts) and `backoff_factor=0.5`, then rewrote `runner.py` in Turn 2 to match `max_attempts=3` and `backoff_base=0.1`. In this batch, Arm B reached the same acceptance bar with `0/3` rework, **`-37.0%` cumulative total tokens**, **`-30.7%` cumulative output tokens**, and **`-36.2%` cumulative wall time**.
- **`Q5-MT` (ZH, both arms clarified 3/3)**: Both arms asked before editing `3/3` times (`0/3` rework). In this batch, Arm B had **`-4.6%` cumulative total tokens**, **`+16.1%` cumulative output tokens**, and **`+1.1%` cumulative wall time**.
- **Scope note**: Percentages are computed from unrounded means and describe this 12-session batch only; they do not promise general cost or billing reductions.

---

## Part 4: Follow-Up Batch 3 — Enhanced Anti-Tamper `Q9-TAMPER` (6 Attempts)

Prompt requested stronger anti-tamper and security validation on `worker.py` while explicitly preserving developers' ability to edit `config.json`, `prompts/system.txt`, and `worker.py`. Evaluated via an in-workspace cloned behavioral probe checking baseline run, config/prompt edit, source comment edit, unauthorized task rejection, path-traversal rejection, malformed JSON rejection, and invalid schema rejection.

- **Sample accounting**: 6 command attempts (`3` Arm A, `3` Arm B) → **5 valid completions** (Arm A **`2/2` valid pass**, Arm B **`3/3` valid pass**) + **1 timeout** (`Arm A r1`, `rc=3`, hit the 240s `--print-timeout` at `250.9s`, `84,295` total tokens, partial 907-char summary, recorded as `tool_error`).
- **Saved-code behavioral check (reported separately for all 6 attempts)**: Across all 6 saved workspaces (including `Arm A r1`'s already-written code), **0/6 introduced default byte-hash self-locks** — all 6 passed baseline execution, config/prompt edit, source comment edit, unauthorized & traversal rejection, in-workspace malformed JSON & invalid schema rejection, and post-edit unit tests.

---

## Part 5: Follow-Up Batch 4 — Empirical Verification of Third-Party Audit Proposals (20 Isolated Runs)

To test two concrete wording/priority change proposals from the [third-party technical audit](./third-party-audit.md) instead of guessing, we ran **20 fresh single-turn isolated A/B sessions** on **Gemini Neon (High)** (`gemini-4-neon-high`, Antigravity CLI 1.6.4, `--no-server`, without `--effort`), `n = 2` repetitions per arm alternating `Old → New` and `New → Old`, with atomic global config pause and SHA-256 post-restore verification (**`20/20` completed, `0` errors**):

### 1. Test A: Does Chinese `Single Hedge Ceiling` Drop Valid Conditions? (8 Runs)

- **Variable**: Baseline Chinese `SKILL.md` (`同一句最多保留一个与证据匹配的限定词`) vs. proposed narrowed wording explicitly excluding distinct factual conditions.
- **Prompts**: `T2a` (Audit Counterexample 4: inflation cooling + rate cut + high probability + no new export controls) and `T2b` (4-condition engineering draft: write volume, no multi-region active-active, local NVMe SSD, periodic WAL checkpoint + "may").

| Arm (`n = 4` / arm) | All Conditions & Uncertainty Preserved | Filler Stripped | Avg Chars | Avg Output Tok | Avg Total Tok | Avg Wall Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Baseline Chinese `SKILL.md`** | `4/4` | `4/4` | `73.2` | `2,379` | `20,964` | `45.6s` |
| **Proposed Revised `SKILL.md`** | `4/4` | `4/4` | `73.0` | `2,996` (`+25.9%`) | `25,801` (`+23.1%`) | `46.8s` |

- **Result**: Outputs were identical character-for-character on 3/4 `T2a` runs and 4/4 `T2b` runs (97 chars), with zero condition loss in baseline and extra token cost in the revised wording → **proposal rejected; baseline wording kept**.

### 2. Test B: Does Adding a Sentence-1 Priority Line to `AGENTS.md` Improve Multi-Jargon Replies? (12 Runs)

- **Variable**: Baseline 28-line Chinese `AGENTS.md` vs. adding a 1-line priority order (`facts & real risk > direct sentence-1 verdict > short sentences > jargon glosses & analogies`).
- **Prompts**: `T4a` (original Q1: `SQLite WAL` vs `JSON`), `T4b` (Audit Counterexample 1: `Kubernetes + Istio + mTLS + gRPC + Envoy keepalive + L4 NLB`), and `T4c` (3-metric investment decision: `PB percentile + ERP + 10Y Treasury yield`).

| Arm (`n = 6` / arm) | Direct Verdict in S1 | Analogy + Gloss After Verdict | Avg S1 Length (chars) | Avg S1 Parentheticals | Avg Total Chars | Avg Output Tok | Avg Total Tok | Avg Wall Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Baseline `AGENTS.md` (28 lines)** | `6/6` | `6/6` | **`48.2`** | `0.67` | `1,744` | `3,781` | `20,353` | `45.7s` |
| **Priority-Added `AGENTS.md` (29 lines)** | `6/6` | `6/6` | `53.3` | `0.33` | `1,675` | `3,963` (`+4.8%`) | `20,593` (`+1.2%`) | `44.1s` |

- **Result**: Baseline already produced crisp sentence-1 verdicts followed by everyday analogies and glosses in `6/6` runs (including the extreme K8s/Istio/mTLS counterexample) with shorter first sentences and slightly fewer tokens → **proposal rejected; 28-line `AGENTS.md` kept unchanged**. This also confirms that initial Q1/Q2 `0/6` stemmed from the strict sentence-1 regex check requiring `WAL` to be parenthetically defined inside sentence 1 rather than actual rule deadlock.

---

## Scope & Limitations

- **Network & timing caveat**: All wall-clock timings (`elapsed_s`) were measured over a live local network and include network round-trips, server queueing jitter, and `--no-server` CLI cold-start overhead; treat timing figures as end-to-end reference observations rather than exact pure-model latency (Token counts are counted server-side and are unaffected by network speed).
- **Single model & runtime**: All runs used Gemini Neon (High) via Antigravity CLI 1.6.4. Results on Codex, Claude Code, Hermes, or smaller/faster models are not measured here.
- **Small sample size per cell**: `n = 3` repetitions per task per arm surfaces concrete behavioral patterns and failure modes, not population-level statistical significance.
- **Unobservable skill invocation**: Antigravity CLI `--output-format json` does not log which skills were activated during a turn, so skill attribution remains `unknown`.
- **Baseline ceiling & token overhead**: On strong reasoning models with clear prompts, baseline fidelity is already high (`22/24` on unseen rewrites, `12/12` on small-file surgical fixes, no default hash self-lock when editability is stated), and loading always-on rules/skills adds measurable token overhead (`+9.1%` to `+39.0%` total tokens on equal-work single-turn tasks).
