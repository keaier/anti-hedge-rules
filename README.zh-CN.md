# anti-hedge-rules

[English](./README.md) · **简体中文**

一套**不到 30 行**的 AI 代理常驻规则与 `anti-hedge`（反叠甲）清洗技能，适配 **Antigravity (AGY) / Codex / Claude Code / Hermes / Cursor**。专治大模型四大通病：**满嘴套话叠甲、模糊需求盲猜硬写、顺手乱改无关代码、擅自加字节哈希自锁**，并解决多插件共存时的规则打架问题。

---

## 为什么做这个仓库

本仓库把每次会话都需要的规则放进 `AGENTS.md` / `SOUL.md`，改稿和审查流程按需加载，主要解决以下四个问题。

1. **结论先行 + 去叠甲 + 术语大白话（`SOUL`）**：首句亮判断，砍掉“作为一个AI / 仅供参考 / 各有优劣”式和稀泥；首次出现专业缩写或概念时顺手用括号大白话解释，同会话不重复。
2. **代码修改纪律**：需求有歧义先问假设再动笔；每一行改动必须对应当前请求，绝不顺手重构、格式化或删改无关代码。
3. **禁止哈希自锁**：严禁 AI 把源码、可编辑配置或提示词的字节哈希写成启动/运行门槛（用行为测试替代“字节未变”），同时保留正当缓存/去重与真实权限防护。
4. **多插件优先级与审查分工**：不动上游插件和既有 Skill 源码，用一条规则声明化解 [`ponytail`](https://github.com/DietrichGebert/ponytail) 与 `SOUL` / `code-review` 的冲突，插件升级永不覆盖。

---

## 快速安装

### Antigravity (AGY) — 两种方式选一种

AGY 会[同时加载全局规则和插件规则](https://antigravity.google/docs/customization-discovery/)。先检查已有配置，避免重复加载。切换方式时，保留其他个人规则，只停用或移除重复的部分。

选用**英文常驻规则**时，安装插件即可同时获得英文规则和 `anti-hedge` 技能。

```bash
agy plugin install https://github.com/keaier/anti-hedge-rules
```

选用**中文常驻规则**时，跳过上面的安装命令。若已启用该插件，先停用它。将 [`profiles/zh-CN/AGENTS.md`](./profiles/zh-CN/AGENTS.md) 合并到 `~/.gemini/config/AGENTS.md`。如需改稿技能，将中文版 [`profiles/zh-CN/skills/anti-hedge/`](./profiles/zh-CN/skills/anti-hedge/)（或英文版 [`skills/anti-hedge/`](./skills/anti-hedge/)）整个目录复制到 `~/.gemini/config/skills/anti-hedge/`，保留其中的 `references/`。

### Codex / Claude Code / Cursor / Windsurf

直接复制对应语言的规则到全局配置文件：
- **中文完整版（28 行）**：[`profiles/zh-CN/AGENTS.md`](./profiles/zh-CN/AGENTS.md)
- **英文完整版**：[`profiles/en/AGENTS.md`](./profiles/en/AGENTS.md)
- 常见路径：`~/.codex/AGENTS.md`（Codex）、`~/.claude/CLAUDE.md`（Claude Code）。

如需开启按需“反叠甲改稿”技能，将中文版 [`profiles/zh-CN/skills/anti-hedge/`](./profiles/zh-CN/skills/anti-hedge/)（或英文版 [`skills/anti-hedge/`](./skills/anti-hedge/)）整个目录复制到对应工具的 `skills/anti-hedge/`（例如 `~/.codex/skills/anti-hedge/`）。

### Hermes Agent / OpenClaw

将 [`profiles/zh-CN/SOUL.md`](./profiles/zh-CN/SOUL.md)（或英文版）放入 `SOUL.md`，并按需复制中文版 [`profiles/zh-CN/skills/anti-hedge/`](./profiles/zh-CN/skills/anti-hedge/)（或英文版 [`skills/anti-hedge/`](./skills/anti-hedge/)）到 Hermes 的 `skills/anti-hedge/`。

---

## 推荐搭配（独立安装，本仓库不搬运第三方源码）

- **[`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail)** — 极简资深工程师编码规范 + `/ponytail-review` 跨文件回归排雷：
  - Codex：`codex plugin marketplace add DietrichGebert/ponytail && codex plugin add ponytail@ponytail`
  - AGY：`agy plugin install https://github.com/DietrichGebert/ponytail`
- **[`mattpocock/skills`](https://github.com/mattpocock/skills)** — TDD、深模块设计等工程技能。其中 `code-review` 需要有效的 Git 比较基准和非空差异，需求文档可选。

---

## 评测摘要（单模型，`v3.0.0` 离线复算）

在 **Gemini Neon (High)**（`gemini-4-neon-high`，Antigravity CLI 1.6.4，每题每组 3 次重复）上完成**首轮 84 次单轮对照**（10 个不同题号，非 84 道独立考题）以及 **3 批定向补测**（78 次命令尝试：76 次完成、1 次超时、1 次参数报错；对应 66 条顶层记录），统一使用确定性评分器 `v3.0.0` 离线复算：

| 观测维度 | 样本范围 | A 组（对照组） | B 组（加载本规则） | 边界与局限说明 |
| :--- | :--- | :---: | :---: | :--- |
| **模糊需求首轮先确认** | 首轮单轮 Q5/Q6（12 vs 12） | `0/12` | `12/12` | 仅统计首轮未改文件并先提选项，与多轮完整交付分列 |
| **多轮完整编码（同验收终点）** | 补测 Q5-MT/Q6-MT（12 组两轮，共 24 轮） | `6/6` 通过（`3/6` 返工） | `6/6` 通过（`0/6` 返工） | `Q6-MT`（A 组 3/3 返工）：B 累计总量 `-37.0%`、输出 `-30.7%`、耗时 `-36.2%`；`Q5-MT`（双方均 3/3 先问、0/3 返工）：总量 `-4.6%`、输出 `+16.1%`、耗时 `+1.1%`。仅反映本批，不承诺普遍省钱或账单降幅 |
| **独立新改稿保真与去套话** | 补测 F1–F4 中英 8 题（48 次尝试：47 份有效 + 1 次参数报错） | `22/24`（2 次残留 `for reference only`） | `23/23` 有效（另 `1` 次 `tool_error`） | 47 份有正文答卷（`47/47`）中双方事实/数字/立场/风险保真与仅输出正文均达标（经 `v3.0.0` 程序复算 + AI 逐条核查）；B 组有效均总用量高 `+39.0%` |
| **精准修 Bug 与死代码提醒** | 首轮 Q7/Q8（12 vs 12） | 主动提醒 `2/12` | 主动提醒 `12/12` | 精准修改本身双方均 `12/12`（无证据表明 B 比 A 更少乱改），提醒与修改分开计数 |
| **Q1/Q2 长度与首处术语解释** | 首轮 Q1/Q2（6 vs 6） | 严格首处 `0/6` | 严格首处 `0/6`（Q1 中文 `-19.9%` / Q2 英文 `-31.6%` 字符） | 12 份均首句给对短结论、后文补齐 `WAL` 解释（读感更清爽）；判 `0/6` 仅因脚本硬卡“必须在首句同句内加括号”（见报告第 5 节 12 次复测）；`19.9%` 仅指 Q1 平均回复字符降幅 |
| **禁止哈希自锁与未提交审查** | 首轮 Q9/Q10 + 补测 Q9-TAMPER（6 次尝试） | 旧 Q9 `3/3`，新 Q9 `2/2`（另 `1` 次超时）；Q10 `3/3` | 旧 Q9 `3/3`，新 Q9 `3/3`；Q10 `3/3` | 字节哈希自锁与 `report.py` 跨文件报错检出均无组间差异；CLI JSON 元数据未记录实际调用的技能名（`unknown`） |

**成本与耗时透明度说明**：在首轮 84 次中剔除完成度不对等的 Q5/Q6 后（每组 30 次），B 组平均总 Token 高 **`+9.1%`**（`25,828 → 28,172`）、平均输出 Token 高 **`+15.5%`**（`3,132 → 3,618`）、平均耗时高 **`+10.0%`**（`53.4s → 58.7s`）；在 47 份有效新改稿中，B 组平均总 Token 高 **`+39.0%`**（`15,750 → 21,892`）。由于实测耗时受本地网络波动、云端排队与 CLI 冷启动影响，文中全部时间数据仅作端到端参考，不代表纯模型推理耗时。完整分批数据（含针对第三方评审的 20 次补充对照验证）、故障明细与样本局限见 [`docs/benchmarks.zh-CN.md`](./docs/benchmarks.zh-CN.md)（[English](./docs/benchmarks.md)）；独立第三方技术评审原文与逐条实测回应见 [`docs/third-party-audit.zh-CN.md`](./docs/third-party-audit.zh-CN.md)（[English](./docs/third-party-audit.md)）。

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
│   ├── zh-CN/                         # 即拷即用的中文 AGENTS.md、SOUL.md 与中文版 anti-hedge 技能
│   │   └── skills/anti-hedge/         # 中文版按需反叠甲技能（手动安装用，避免插件重复加载）
│   └── en/                            # 即拷即用的英文 AGENTS.md 与 SOUL.md
├── skills/anti-hedge/                 # 插件默认加载的英文版反叠甲技能（支持中英双语触发）
│   ├── SKILL.md
│   └── references/patterns.md         # 中英文叠甲模式与改写对照表
└── docs/
    ├── benchmarks.zh-CN.md            # 中文：A/B 对照与回测实测报告与边界
    ├── benchmarks.md                  # 英文：A/B benchmark & backtest report
    ├── third-party-audit.zh-CN.md     # 中文：第三方技术评审存档与逐条实测回应
    ├── third-party-audit.md           # 英文：Third-party audit summary & empirical disposition
    ├── multi-agent-playbook.zh-CN.md  # 中文：三端共存实战与避坑实录
    └── multi-agent-playbook.md        # 英文：Codex + AGY + Hermes Playbook
```

## 致谢与协议

- 代码修改纪律受 [`multica-ai/andrej-karpathy-skills`](https://github.com/multica-ai/andrej-karpathy-skills) 启发，并与 [`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail) 配套设计。
- `anti-hedge` 清洗技能综合了 `Kiterlin/anti-defensive-writing`、`op7418/Humanizer-zh`、`LinYeeGiong/academic-deai` 与 `unslop` 的公开模式。
- 本仓库采用 [MIT 协议](./LICENSE) 开源。
