# Running Codex + Antigravity + Hermes Together Without Rule Conflicts or Token Bloat

Practical notes from running three AI agent environments side by side on Windows (without Docker or WSL), pairing our lightweight `anti-hedge-rules` with [`ponytail`](https://github.com/DietrichGebert/ponytail) and [`mattpocock/skills`](https://github.com/mattpocock/skills).

---

## 1. Clean Division of Labor Across Three Agents

Running multiple coding/assistant agents fails fast when every tool tries to do everything. Assigning clear primary roles removes duplication:

| Agent | Primary Role | Where It Shines | What NOT to Duplicate Here |
| :--- | :--- | :--- | :--- |
| **Hermes Agent** | 24/7 personal gateway & chat coordinator | Messaging gateways (Telegram topics), local STT, lightweight daily digest cron jobs, delegating coding work | Heavy multi-file refactors or stacking coding plugins when coding is delegated out |
| **Codex (OpenAI)** | Deep planning, architecture, office/doc workflows & local MCP hub | Structured specs, code review, local MCP tools (file search, browser automation, mobile debugging) | Background polling cron jobs that burn primary quota |
| **Antigravity (AGY)** | Primary coding workhorse & scheduled read-only monitors | Heavy development/debugging sessions + lightweight scheduled sidecar monitors (market/deal/quota watchers) | Always-on coding rules injected into non-coding monitoring sidecars |

---

## 2. Four Real Pitfalls & How We Fixed Them

### Pitfall 1: Overlapping Review Skills (`ponytail-review` vs `code-review`)
Installing `ponytail` alongside `mattpocock/skills` puts two strong review skills in the same environment with overlapping triggers ("review this", "code review", "review my PR"):
- `code-review` requires a valid Git base (branch, tag, or commit) and a nonempty `git diff <base>...HEAD`. Ask for the base if none was given. The skill checks coding standards and compares changes with a spec when available. If no spec turns up, ask the user and skip the spec check if they confirm there is none.
- `ponytail-review` works even without Git/specs and greps callers outside the diff to catch cross-file breakage.

Add this routing rule to your global `AGENTS.md`.
> Prefer `/ponytail-review` for routine checks and cross-file regressions. For a review against a Git base, verify the base and confirm `git diff <base>...HEAD` is nonempty before using `code-review`. A spec is optional. If the relevant skill is unavailable, review directly.

This survives plugin upgrades and leaves upstream skills untouched.

### Pitfall 2: Rule Tension Between External Plugins and Personal Guardrails
External coding plugins often include behavior rules that subtly collide with personal standards:
- `ponytail` says: *"A vague request ('build me X') gets the smallest version that does the core job"* and *"End your reply with one or two lines: what you skipped or did not check..."*
- Our guardrails say: **State assumptions and ask on ambiguity** (Karpathy-inspired) and **report risks only when material** (`SOUL`).

**Fix:** Instead of patching cached plugin files (which get overwritten on Codex marketplace updates), declare explicit precedence once in global `AGENTS.md`:
> If external plugins (such as `ponytail`) conflict with this file or `SOUL`, this file and `SOUL` win.

### Pitfall 3: Don't Force Coding Plugins Always-On in Environments That Run Non-Coding Monitors
On **Codex**, `ponytail` runs via native lifecycle hooks (`SessionStart` / `SubagentStart` / `UserPromptSubmit`), which fits a coding-first workspace.
On **Antigravity**, installing `ponytail` via `agy plugin install` registers its 7 skills on demand without forcing an always-on global rule. **Keep it that way** if your AGY instance runs scheduled non-coding sidecars (e.g., daily data/quote/deal monitors): injecting ~700 coding-rule tokens into every non-coding monitor run wastes quota for zero benefit.

### Pitfall 4: `ponytail-map.js` Noise in Mixed Workspaces (`PONYTAIL_MAP=0`)
On Codex, `ponytail`'s `SessionStart` hook runs `ponytail-map.js` to scan the working directory and inject a symbol map into turn 1.
In a **clean single-repo code directory**, that map helps the model reuse existing helpers.
In a **mixed root workspace** containing docs, archives, or vendored diagnostic dumps (`diagnostics/`, cached third-party libraries), it scrapes irrelevant library symbols into every new session.

**Measured before/after in a real mixed Windows workspace:**

| Metric (`SessionStart` hook) | Default (`PONYTAIL_MAP` unset) | With `PONYTAIL_MAP=0` | Delta |
| :--- | :---: | :---: | :---: |
| Hook runtime | `2.00s` | `0.18s` | **11x faster** |
| Injected first-turn context | `4,957` chars | `2,859` chars | **-42% (-2,098 chars of noise)** |
| Ponytail coding rules intact | Yes | Yes | Zero loss |

This setting affects all workspaces for the current user. Record the previous user-level value of `PONYTAIL_MAP` first. Run only the block you need, then restart Codex.

**Disable the code map scan**

```powershell
[Environment]::SetEnvironmentVariable('PONYTAIL_MAP', '0', 'User')
```

**Restore the previous setting**

Use the command below if the variable was originally unset. If it had a custom value, replace `$null` with that value in single quotes.

```powershell
[Environment]::SetEnvironmentVariable('PONYTAIL_MAP', $null, 'User')
```

---

## 3. Why "No Hash Self-Lock" Earned a Permanent Spot in `AGENTS.md`

When asked to harden local scripts or configs, coding agents repeatedly invent byte-hash tamper-lock checks on source files, editable JSON configs, or prompt files—causing the project to refuse to start the moment a developer makes a legitimate edit.

Adding an explicit **No Hash Self-Lock** clause stops agents from equating "unchanged bytes" with "correct behavior" while explicitly preserving legitimate hash uses (deduplication, caching, build artifact checks, audit logs) and forbidding agents from using the rule as an excuse to weaken real authorization checks.

---

## 4. How this project keeps global rules short

We decide which rules to keep active based on how often we use them. This project's **28-line** `AGENTS.md` covers communication, hash self-locks, coding discipline, and plugin precedence. We load test-driven development, draft editing, and code review workflows on demand.
