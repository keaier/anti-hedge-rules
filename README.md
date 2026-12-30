# anti-hedge-rules

**English** · [简体中文](./README.zh-CN.md)

A **< 35-line** rule set and `anti-hedge` skill for AI coding agents (**Antigravity / Codex / Claude Code / Hermes / Cursor**). Strips defensive hedging, enforces plain-language jargon glosses, prevents unsolicited refactoring and hash self-locks, and keeps multiple coding plugins from fighting each other.

---

## Why This Exists

This repo keeps everyday instructions in `AGENTS.md` and `SOUL.md` and loads editing and review workflows on demand. It addresses four common problems.

1. **Hedge & slop removal (`SOUL`)**: conclusion first, clear stance on tradeoffs, zero "As an AI / it depends" filler, and inline plain-language explanations the first time specialized jargon appears.
2. **Surgical coding guardrails**: state assumptions before coding on ambiguity; touch only lines directly tied to the request—never opportunistically reformat or rewrite adjacent code.
3. **No Hash Self-Lock**: stops agents from gating startup/tests on byte hashes of editable source, config, or prompt files while preserving legitimate caching, deduplication, and real security guards.
4. **Plugin precedence & review routing**: lets you run external coding plugins (like [`ponytail`](https://github.com/DietrichGebert/ponytail) and [`mattpocock/skills`](https://github.com/mattpocock/skills)) side by side without editing their files or losing your own rules on upgrades.

---

## Quick Install

### Antigravity (AGY) — Choose one installation method

AGY [loads global and plugin rules together](https://antigravity.google/docs/customization-discovery/). Check for existing copies first. When switching methods, disable or remove only duplicate rules and keep your other settings.

**English rules** come bundled with the `anti-hedge` skill. Install the plugin with this command.

```bash
agy plugin install https://github.com/keaier/anti-hedge-rules
```

**Chinese rules** use a manual installation. Skip the command above and disable this plugin if it is already active. Merge [`profiles/zh-CN/AGENTS.md`](./profiles/zh-CN/AGENTS.md) into `~/.gemini/config/AGENTS.md`. For the optional editing skill, copy the entire [`profiles/zh-CN/skills/anti-hedge/`](./profiles/zh-CN/skills/anti-hedge/) (Chinese) or [`skills/anti-hedge/`](./skills/anti-hedge/) (English) folder to `~/.gemini/config/skills/anti-hedge/`, including `references/`.

### Codex / Claude Code / Cursor / Windsurf

Copy the matching profile into your global instructions file:
- **English**: [`profiles/en/AGENTS.md`](./profiles/en/AGENTS.md)
- **Chinese**: [`profiles/zh-CN/AGENTS.md`](./profiles/zh-CN/AGENTS.md)
- Common global paths: `~/.codex/AGENTS.md` (Codex), `~/.claude/CLAUDE.md` (Claude Code).

To also enable the on-demand `anti-hedge` rewriting skill, copy [`skills/anti-hedge/`](./skills/anti-hedge/) (English) or [`profiles/zh-CN/skills/anti-hedge/`](./profiles/zh-CN/skills/anti-hedge/) (Chinese) into your agent's `skills/anti-hedge/` directory (e.g., `~/.codex/skills/anti-hedge/`).

### Hermes Agent / OpenClaw

Copy [`profiles/en/SOUL.md`](./profiles/en/SOUL.md) or [`profiles/zh-CN/SOUL.md`](./profiles/zh-CN/SOUL.md) into your `SOUL.md`, and optionally copy [`skills/anti-hedge/`](./skills/anti-hedge/) (or [`profiles/zh-CN/skills/anti-hedge/`](./profiles/zh-CN/skills/anti-hedge/)) into your Hermes `skills/anti-hedge/` folder.

---

## Recommended Companion Plugins (Installed Separately)

This repo does **not** vendor third-party plugins. Pair it cleanly with:
- **[`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail)** — minimal-code senior dev rules + `/ponytail-review` cross-file bug checks.
  - Codex: `codex plugin marketplace add DietrichGebert/ponytail && codex plugin add ponytail@ponytail`
  - Antigravity: `agy plugin install https://github.com/DietrichGebert/ponytail`
- **[`mattpocock/skills`](https://github.com/mattpocock/skills)** — TDD, codebase design, code review, and bug diagnosis. The `code-review` skill requires a valid Git base and a nonempty diff. A spec is optional.

---

## Evaluation Summary (Single Model, Re-Evaluated with `v3.0.0`)

Evaluated on **Gemini Neon (High)** (`gemini-4-neon-high`, Antigravity CLI 1.6.4, 3 repetitions per task per arm) across an initial **84-run single-turn batch** (10 distinct task IDs, not 84 independent exam questions) and **3 targeted follow-up batches** (78 command attempts: 76 completed, 1 timeout, 1 CLI argument error; 66 top-level records), re-scored offline with deterministic scorer `v3.0.0`:

| Dimension | Scope & Sample | Arm A (Baseline) | Arm B (`anti-hedge-rules`) | Notes & Caveats |
| :--- | :--- | :---: | :---: | :--- |
| **Ask before editing ambiguous requests** | Initial single-turn Q5/Q6 (12 vs 12) | `0/12` | `12/12` | First-turn clarification only; listed separately from multi-turn end-to-end delivery |
| **Multi-turn end-to-end coding (to same acceptance test)** | Follow-up Q5-MT/Q6-MT (12 two-turn sessions = 24 turns) | `6/6` pass (`3/6` rework) | `6/6` pass (`0/6` rework) | `Q6-MT` (Arm A reworked 3/3): `-37.0%` cumulative total tokens, `-30.7%` output, `-36.2%` wall time; `Q5-MT` (both asked 3/3, rework 0/3): `-4.6%` total, `+16.1%` output, `+1.1%` time. Batch-specific only; does not promise universal savings |
| **Independent rewrite cleanup & fidelity** | Follow-up F1–F4 ZH/EN (48 attempts: 47 valid + 1 Arm B CLI error) | `22/24` (`2` kept `for reference only`) | `23/23` valid (`+1 tool_error`) | Across all 47 valid replies (`47/47`), factual/numeric/stance/uncertainty/risk fidelity and body-only format held for both arms (verified by `v3.0.0` scorer + AI item-by-item check); Arm B used `+39.0%` avg total tokens |
| **Proactive dead-code reminder (without editing)** | Initial Q7/Q8 (12 vs 12) | `2/12` | `12/12` | Surgical fix itself was `12/12` vs `12/12` (no evidence Arm B edits less) |
| **Q1/Q2 reply length & strict first-mention gloss** | Initial Q1/Q2 (6 vs 6) | `0/6` first-mention gloss | `0/6` first-mention gloss (`-19.9%` Q1 ZH / `-31.6%` Q2 EN chars) | All 12 replies led with a crisp verdict in sentence 1 and explained `WAL` right after (cleaner to read); `0/6` reflects only the strict regex requiring an inline gloss inside sentence 1 (confirmed in Part 5); char reduction measures reply chars only |
| **No Hash Self-Lock & uncommitted review** | Initial Q9/Q10 + follow-up Q9-TAMPER (6 attempts) | Q9 old `3/3`, new `2/2` (`+1` timeout); Q10 `3/3` | Q9 old `3/3`, new `3/3`; Q10 `3/3` | Null difference on byte-hash self-lock and `report.py` crash detection; invoked skill names are not exposed in CLI JSON metadata (`unknown`) |

**Cost & timing transparency**: On equal-work single-turn tasks (initial batch excluding Q5/Q6, 30 runs/arm), Arm B averaged **`+9.1%` total tokens** (`25,828 → 28,172`), **`+15.5%` output tokens** (`3,132 → 3,618`), and **`+10.0%` latency** (`53.4s → 58.7s`). On the 47 valid new rewrite runs, Arm B averaged **`+39.0%` total tokens** (`15,750 → 21,892`). All reported wall-clock times include local network round-trips, server queueing jitter, and CLI startup overhead, so timing figures are end-to-end reference observations rather than pure model latency. Full per-batch tables (including a 20-run follow-up verification of third-party audit proposals), failure details, and limitations: [`docs/benchmarks.md`](./docs/benchmarks.md) ([中文报告](./docs/benchmarks.zh-CN.md)); independent third-party audit archive and item-by-item disposition: [`docs/third-party-audit.md`](./docs/third-party-audit.md) ([中文全文与回应](./docs/third-party-audit.zh-CN.md)).

---

## Multi-Agent Coexistence Playbook

Running **Codex + Antigravity + Hermes** on the same machine? Read [`docs/multi-agent-playbook.md`](./docs/multi-agent-playbook.md) ([中文版](./docs/multi-agent-playbook.zh-CN.md)) for:
- Clean role boundaries across all three agents
- Resolving `ponytail-review` vs `code-review` trigger collisions without editing skills
- Why `ponytail` should stay on-demand in AGY if you run non-coding scheduled monitors
- Measured speedup from `PONYTAIL_MAP=0` in mixed workspaces (`SessionStart`: `2.00s → 0.18s`, `-42%` first-turn context noise)

---

## Repository Layout

```text
anti-hedge-rules/
├── plugin.json                        # Antigravity plugin manifest
├── rules/AGENTS.md                    # Always-on global rules loaded by AGY plugin
├── profiles/
│   ├── en/                            # Copy-paste English AGENTS.md & SOUL.md
│   └── zh-CN/                         # Copy-paste Chinese AGENTS.md, SOUL.md & Chinese skill
│       └── skills/anti-hedge/         # Chinese on-demand skill (manual install, avoids duplicate plugin load)
├── skills/anti-hedge/                 # Default English skill bundled in plugin (triggers in EN & ZH)
│   ├── SKILL.md
│   └── references/patterns.md         # EN/ZH rewrite pattern table
└── docs/
    ├── benchmarks.md                  # EN: A/B benchmark & backtest report & limitations
    ├── benchmarks.zh-CN.md            # ZH: A/B 对照与回测实测报告与边界
    ├── third-party-audit.md           # EN: Third-party audit summary & empirical disposition
    ├── third-party-audit.zh-CN.md     # ZH: 第三方技术评审存档与逐条实测回应
    ├── multi-agent-playbook.md        # EN: Codex + AGY + Hermes pitfalls & benchmarks
    └── multi-agent-playbook.zh-CN.md  # ZH: 三端共存实战与避坑实录
```

## Credits & License

- Coding discipline inspired by [`multica-ai/andrej-karpathy-skills`](https://github.com/multica-ai/andrej-karpathy-skills); designed to pair with [`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail).
- The `anti-hedge` skill synthesizes rewrite patterns from `Kiterlin/anti-defensive-writing`, `op7418/Humanizer-zh`, `LinYeeGiong/academic-deai`, and `unslop`.
- Released under the [MIT License](./LICENSE).
