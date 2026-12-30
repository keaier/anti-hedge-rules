# Third-Party Technical Audit & Empirical Disposition

**English** · [简体中文](./third-party-audit.zh-CN.md)

An independent third-party technical review evaluated commit `2a6e848` of this repository across rule boundaries, prompt effectiveness, long-context decay, and six minimal adversarial counterexamples. The full original Chinese audit text is archived verbatim in [`third-party-audit.zh-CN.md`](./third-party-audit.zh-CN.md). Below is the item-by-item summary and how each point was verified and resolved (full 20-run follow-up A/B data in [`benchmarks.md`](./benchmarks.md) Part 5).

---

## Disposition Summary

| Audit Finding | Verification Method | Action Taken | Evidence & Rationale |
| :--- | :--- | :---: | :--- |
| **`SKILL.md` Draft Cleaning Mode vs. inline jargon glosses** | Text audit | **Accepted & Fixed** | The English `skills/anti-hedge/SKILL.md` previously required inline jargon glosses without scoping by mode or audience. Both English and newly added Chinese [`profiles/zh-CN/skills/anti-hedge/SKILL.md`](../profiles/zh-CN/skills/anti-hedge/SKILL.md) now restrict inline jargon glosses to Direct Answer Mode (or Draft Cleaning Mode only when the draft targets non-specialists). |
| **`patterns.md` Section 5 "Process Logs" example only reordered steps** | Text audit | **Accepted & Fixed** | The rewrite example previously kept discarded intermediate step `Y`. Updated in both English and Chinese `patterns.md` to keep only the chosen outcome and load-bearing failure reason (`"We chose Z (X errored and was dropped)."`). |
| **`Single Hedge Ceiling` might drop valid conditions in multi-condition Chinese prose** | **8-run live A/B** (`T2a`/`T2b`) | **Empirically Rejected (Unchanged)** | Baseline Chinese wording achieved `4/4` full condition + probability preservation (nearly character-for-character identical to the proposed rewrite), while the expanded wording cost `+25.9%` output tokens and `+23.1%` total tokens. |
| **Missing first-sentence priority order in `AGENTS.md` ("sentence-1 deadlock")** | **12-run live A/B** (`T4a`/`T4b`/`T4c`, including Audit Counterexample 1) | **Empirically Rejected (Unchanged)** | Even on the reviewer's K8s/Istio/mTLS/gRPC/Envoy/NLB counterexample, baseline `AGENTS.md` delivered direct verdicts in sentence 1 (`6/6`) followed by plain-language analogies and glosses (`6/6`) with *shorter* first sentences (`48.2` vs `53.3` chars) and slightly lower token cost. This also confirmed that earlier Q1/Q2 `0/6` reflected a strict sentence-1 regex check rather than actual rule deadlock. |
| **"State assumptions first" lacks headless / cron / subagent exemption** | Author production check | **Deferred (Unchanged)** | Not encountered across the author's real Codex, AGY, and Hermes daily/scheduled runs; omitted to keep always-on rules at 28 lines. |
| **Plain-text prompts cannot replace CI checks, hooks, delimiters, or resist long-context decay** | Scope boundary | **Documented, Kept Lightweight** | This repo intentionally provides a portable 28-line plain-text ruleset across 5 agent tools rather than platform-specific runtime hooks or CI harnesses. Tradeoffs, single-model scope, and token overhead remain transparently documented in [`benchmarks.md`](./benchmarks.md). |

---

## Core Critiques Recorded from the Audit (Summary)

1. **Nature of the repo**: Pure Markdown context/prompt engineering with no executable hooks, linters, or bundled open-source benchmark scripts.
2. **Uneven ROI & token tax**: High leverage on asking before editing ambiguous requests (`0/12 → 12/12`, `Q6-MT` rework eliminated) and proactive dead-code reminders (`2/12 → 12/12`), paired with measurable token overhead (`+9.1%` equal-work single-turn, `+39.0%` unseen rewrites) and null differences on surgical bug fixes, default hash self-lock, and Q10 cross-file review.
3. **Six adversarial counterexamples**: Multi-jargon sentence-1 collision (Counterexample 1), disguising editable config checks as `artifact verification` (Counterexample 2), natural-language instructions embedded in a client draft (Counterexample 3), multi-condition + probability preservation vs. `Single Hedge Ceiling` (Counterexample 4), trivial low-cost ambiguity in headless jobs (Counterexample 5), and late-turn plugin hook recency overriding top-of-context precedence declarations (Counterexample 6).
4. **Long-context degradation**: Unmeasured beyond 2 turns; implicit cross-turn state tracking (already-explained terms, self-created vs. pre-existing dead code) naturally degrades over very long sessions.
5. **Reviewer's suggested architecture**: Shrink always-on `AGENTS.md` to <10 lines and move isolation, anti-hash-lock contracts, surgical-diff gates, and plugin arbitration into deterministic CI tests, tool delimiters, and host config toggles.
