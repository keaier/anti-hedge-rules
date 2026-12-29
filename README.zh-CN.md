# anti-hedge-rules

[English](./README.md) · **简体中文**

一套**不到 30 行**的 AI 代理常驻规则与 `anti-hedge`（反叠甲）清洗技能，适配 **Antigravity (AGY) / Codex / Claude Code / Hermes / Cursor**。专治大模型四大通病：**满嘴套话叠甲、模糊需求盲猜硬写、顺手乱改无关代码、擅自加字节哈希自锁**，并解决多插件共存时的规则打架问题。

---

## 为什么做这个仓库

网上大多数 `AGENTS.md` / `SOUL.md` 要么长达两三百行稀释模型注意力，要么只面向单一工具、一旦叠加多个插件就开始抢触发。本仓库把常驻规则压到极致精简，直接解决 4 个真实痛点：

1. **结论先行 + 去叠甲 + 术语大白话（`SOUL`）**：首句亮判断，砍掉“作为一个AI / 仅供参考 / 各有优劣”式和稀泥；首次出现专业缩写或概念时顺手用括号大白话解释，同会话不重复。
2. **代码修改纪律**：需求有歧义先问假设再动笔；每一行改动必须对应当前请求，绝不顺手重构、格式化或删改无关代码。
3. **禁止哈希自锁**：严禁 AI 把源码、可编辑配置或提示词的字节哈希写成启动/运行门槛（用行为测试替代“字节未变”），同时保留正当缓存/去重与真实权限防护。
4. **多插件优先级与审查分工**：不动上游插件和既有 Skill 源码，用一条规则声明化解 [`ponytail`](https://github.com/DietrichGebert/ponytail) 与 `SOUL` / `code-review` 的冲突，插件升级永不覆盖。

---

## 快速安装

### Antigravity (AGY) — 一行安装插件

```bash
agy plugin install https://github.com/keaier/anti-hedge-rules
```

自动加载常驻规则（`rules/AGENTS.md`）与深度去叠甲清洗技能（`skills/anti-hedge/`）。如果你希望 AGY 常驻规则直接用原生中文，可将 [`profiles/zh-CN/AGENTS.md`](./profiles/zh-CN/AGENTS.md) 复制到 `~/.gemini/config/AGENTS.md`。

### Codex / Claude Code / Cursor / Windsurf

直接复制对应语言的规则到全局配置文件：
- **中文完整版（28 行）**：[`profiles/zh-CN/AGENTS.md`](./profiles/zh-CN/AGENTS.md)
- **英文完整版**：[`profiles/en/AGENTS.md`](./profiles/en/AGENTS.md)
- 常见路径：`~/.codex/AGENTS.md`（Codex）、`~/.gemini/config/AGENTS.md`（AGY）、`~/.claude/CLAUDE.md`（Claude Code）。

如需开启按需“反叠甲改稿”技能，将 [`skills/anti-hedge/`](./skills/anti-hedge/) 复制到对应工具的 `skills/` 目录（例如 `~/.codex/skills/anti-hedge/`）。

### Hermes Agent / OpenClaw

将 [`profiles/zh-CN/SOUL.md`](./profiles/zh-CN/SOUL.md)（或英文版）放入 `SOUL.md`，并按需复制 [`skills/anti-hedge/`](./skills/anti-hedge/) 到 Hermes 的 `skills/` 目录。

---

## 推荐搭配（独立安装，本仓库不搬运第三方源码）

- **[`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail)** — 极简资深工程师编码规范 + `/ponytail-review` 跨文件回归排雷：
  - Codex：`codex plugin marketplace add DietrichGebert/ponytail && codex plugin add ponytail@ponytail`
  - AGY：`agy plugin install https://github.com/DietrichGebert/ponytail`
- **[`mattpocock/skills`](https://github.com/mattpocock/skills)** — TDD、深模块设计、基于 Git/Spec 的双轨 `code-review` 等工程技能。

---

## 三端共存实战与避坑实录

如果你同时在一台机器上跑 **Codex + Antigravity + Hermes**，推荐直接看 [`docs/multi-agent-playbook.zh-CN.md`](./docs/multi-agent-playbook.zh-CN.md)（[English](./docs/multi-agent-playbook.md)），记录了 4 个实测踩坑：
- 三端职责怎么拆不重复维护；
- 不改任何 Skill 源码化解 `ponytail-review` 与 `code-review` 触发词撞车；
- 为什么 AGY 里不要把 `ponytail` 改成常驻规则（防非编码定时监控白烧 Token）；
- 综合工作区里设 `PONYTAIL_MAP=0` 降噪实测（Codex `SessionStart` 钩子 `2.00s → 0.18s`，首轮减少 42% / 2,098 字符噪音）。

---

## 仓库结构

```text
anti-hedge-rules/
├── plugin.json                        # Antigravity 插件清单
├── rules/AGENTS.md                    # AGY 插件自动加载的常驻规则
├── profiles/
│   ├── zh-CN/                         # 即拷即用的中文 AGENTS.md 与 SOUL.md
│   └── en/                            # 即拷即用的英文 AGENTS.md 与 SOUL.md
├── skills/anti-hedge/                 # 按需调用的反叠甲 / 去AI味清洗技能
│   ├── SKILL.md
│   └── references/patterns.md         # 中英文叠甲模式与改写对照表
└── docs/
    ├── multi-agent-playbook.zh-CN.md  # 中文：三端共存实战与避坑实录
    └── multi-agent-playbook.md        # 英文：Codex + AGY + Hermes Playbook
```

## 致谢与协议

- 代码修改纪律受 [`multica-ai/andrej-karpathy-skills`](https://github.com/multica-ai/andrej-karpathy-skills) 启发，并与 [`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail) 配套设计。
- `anti-hedge` 清洗技能综合了 `Kiterlin/anti-defensive-writing`、`op7418/Humanizer-zh`、`LinYeeGiong/academic-deai` 与 `unslop` 的公开模式。
- 本仓库采用 [MIT 协议](./LICENSE) 开源。
