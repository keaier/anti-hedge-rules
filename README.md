# anti-hedge-rules

**English** · [简体中文](./README.zh-CN.md)

A **< 35-line** rule set and `anti-hedge` skill for AI coding agents (**Antigravity / Codex / Claude Code / Hermes / Cursor**). Strips defensive hedging, enforces plain-language jargon glosses, prevents unsolicited refactoring and hash self-locks, and keeps multiple coding plugins from fighting each other.

---

## Why This Exists

Most `AGENTS.md` / `SOUL.md` templates online are either 200-line novels that dilute model attention or single-tool snippets that break when you stack plugins. This repo keeps global rules ruthlessly short while solving four concrete failure modes:

1. **Hedge & slop removal (`SOUL`)**: conclusion first, clear stance on tradeoffs, zero "As an AI / it depends" filler, and inline plain-language explanations the first time specialized jargon appears.
2. **Surgical coding guardrails**: state assumptions before coding on ambiguity; touch only lines directly tied to the request—never opportunistically reformat or rewrite adjacent code.
3. **No Hash Self-Lock**: stops agents from gating startup/tests on byte hashes of editable source, config, or prompt files while preserving legitimate caching, deduplication, and real security guards.
4. **Plugin precedence & review routing**: lets you run external coding plugins (like [`ponytail`](https://github.com/DietrichGebert/ponytail) and [`mattpocock/skills`](https://github.com/mattpocock/skills)) side by side without editing their files or losing your own rules on upgrades.

---

## Quick Install

### Antigravity (AGY) — One-Line Plugin Install

```bash
agy plugin install https://github.com/keaier/anti-hedge-rules
```

Installs the always-on rules (`rules/AGENTS.md`) and the `anti-hedge` draft-cleaning skill (`skills/anti-hedge/`).

### Codex / Claude Code / Cursor / Windsurf

Copy the matching profile into your global instructions file:
- **English**: [`profiles/en/AGENTS.md`](./profiles/en/AGENTS.md)
- **Chinese**: [`profiles/zh-CN/AGENTS.md`](./profiles/zh-CN/AGENTS.md)
- Common global paths: `~/.codex/AGENTS.md` (Codex), `~/.gemini/config/AGENTS.md` (AGY), `~/.claude/CLAUDE.md` (Claude Code).

To also enable the on-demand `anti-hedge` rewriting skill, copy [`skills/anti-hedge/`](./skills/anti-hedge/) into your agent's `skills/` directory (e.g., `~/.codex/skills/anti-hedge/`).

### Hermes Agent / OpenClaw

Copy [`profiles/en/SOUL.md`](./profiles/en/SOUL.md) or [`profiles/zh-CN/SOUL.md`](./profiles/zh-CN/SOUL.md) into your `SOUL.md`, and optionally copy [`skills/anti-hedge/`](./skills/anti-hedge/) into your Hermes `skills/` folder.

---

## Recommended Companion Plugins (Installed Separately)

This repo does **not** vendor third-party plugins. Pair it cleanly with:
- **[`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail)** — minimal-code senior dev rules + `/ponytail-review` cross-file bug checks.
  - Codex: `codex plugin marketplace add DietrichGebert/ponytail && codex plugin add ponytail@ponytail`
  - Antigravity: `agy plugin install https://github.com/DietrichGebert/ponytail`
- **[`mattpocock/skills`](https://github.com/mattpocock/skills)** — TDD, codebase design, spec-based `code-review`, and bug diagnosis skills.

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
│   └── zh-CN/                         # Copy-paste Chinese AGENTS.md & SOUL.md
├── skills/anti-hedge/                 # On-demand anti-hedging & AI-slop rewrite skill
│   ├── SKILL.md
│   └── references/patterns.md         # EN/ZH rewrite pattern table
└── docs/
    ├── multi-agent-playbook.md        # EN: Codex + AGY + Hermes pitfalls & benchmarks
    └── multi-agent-playbook.zh-CN.md  # ZH: 三端共存实战与避坑实录
```

## Credits & License

- Coding discipline inspired by [`multica-ai/andrej-karpathy-skills`](https://github.com/multica-ai/andrej-karpathy-skills); designed to pair with [`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail).
- The `anti-hedge` skill synthesizes rewrite patterns from `Kiterlin/anti-defensive-writing`, `op7418/Humanizer-zh`, `LinYeeGiong/academic-deai`, and `unslop`.
- Released under the [MIT License](./LICENSE).
