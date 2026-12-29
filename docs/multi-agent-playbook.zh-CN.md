# Codex + Antigravity + Hermes 三端共存：真实分工、规则防冲突与降噪实录

在 Windows 11 无 Docker / 无 WSL 环境下长期并行使用三个 AI Agent，并将本仓库的轻量 `anti-hedge-rules` 与 [`ponytail`](https://github.com/DietrichGebert/ponytail)、[`mattpocock/skills`](https://github.com/mattpocock/skills) 搭配运行时，实测踩过的坑与落地解法。

---

## 一、三端职责拆分：避免互相抢活和重复维护

多代理并行最容易翻车的原因，是每个端都想装全套插件、干所有活。划清主战场后维护成本直线下降：

| 工具 | 核心定位 | 最擅长的事 | 刻意不在这里叠装的东西 |
| :--- | :--- | :--- | :--- |
| **Hermes Agent** | 24 小时个人网关与后台总控 | 聊天软件接入（如 Telegram 多话题）、本地语音转文字（STT）、轻量日程/摘要定时任务、把重开发派给 AGY | 重型编码方法论插件（业务代码已外派，没必要重复占上下文） |
| **Codex (OpenAI)** | 深度规划、架构审核与本地 MCP 枢纽 | 方案设计、代码审查、办公文档处理、挂载本地免费 MCP（全局文件搜索、浏览器、手机调试） | 高频后台轮询定时任务（留给更省额度的定时通道） |
| **Antigravity (AGY)** | 重活开发主力与全天候定时监控中心 | 复杂业务编码/排障 + 轻量只读定时 Sidecar（行情、优惠、额度等自动化监控） | 不要把编码插件做成全会话常驻规则，避免白烧非编码监控 Token |

---

## 二、4 个真实踩坑与最小改动解法

### 坑 1：同类审查技能抢触发（`ponytail-review` vs `code-review`）
同时装了 `ponytail` 和 `mattpocock/skills` 后，两者都有高度重合的触发词（`review this`、`code review`、`review my PR`）：
- `code-review` 偏团队 PR/Spec 工作流，要求指定 Git 基准点并对照需求文档审 diff；
- `ponytail-review` 不挑有没有 Git 或需求文档，且强制顺调用链查**未改动文件**会不会被改崩。

**不改任何 Skill 的解法**：只在全局 `AGENTS.md` 加一句话分工：
> 日常改完代码排雷与查跨文件回归优先用 `/ponytail-review`，需按 Git 基准点或 Spec 需求文档做双轨审查时用 `code-review`。

既有 Skill 一行不动，也不怕插件升级覆盖。

### 坑 2：外部插件与个人规则的微妙张力
装完 `ponytail` 后核对源码，发现它与个人规则存在两处隐性拉扯：
- `ponytail` 默认说“遇到模糊需求直接写最小版”，而我们的代码纪律要求**需求有歧义先问假设再动笔**；
- `ponytail` 要求每次回复结尾固定附带 1–2 行“跳过了什么/风险”，而 `SOUL.md` 要求**只在真有实质风险时说明，不强行附加尾巴**。

**解法**：不要直接去改 Codex 缓存目录里的插件源码（下次插件自动升级会被覆盖），直接在全局 `AGENTS.md` 声明覆盖优先级：
> 若 `ponytail` 等外部插件规则与本文件或 `SOUL.md` 冲突，以本文件与 `SOUL.md` 为准。

### 坑 3：AGY 不要把 `ponytail` 改成常驻全局规则
在 **Codex** 里，`ponytail` 通过官方 Hook（生命周期钩子）每轮自动注入，符合编码主阵地需求。
而在 **AGY** 里，`agy plugin install` 默认把 `ponytail` 的 7 个命令注册为按需触发的 Skill，**不会把根目录 `AGENTS.md` 变成全会话常驻规则**。如果你的 AGY 同时跑着多个非编码定时监控 Sidecar，**保持这个默认设计反而更省钱**——写代码时自动命中或手动喊 `/ponytail-review`，跑定时监控时不额外消耗约 700 Token。

### 坑 4：杂项混放工作区里 `ponytail-map.js` 的首轮噪音（`PONYTAIL_MAP=0`）
Codex 下 `ponytail` 的 `SessionStart` 钩子默认会跑 `ponytail-map.js` 扫描当前工作区，把现有类名/函数名拼成代码地图塞进首轮上下文。
在干净的单一代码仓库里这很有用；但在混放了文档、归档、诊断目录（如 `diagnostics/` 下残留的第三方依赖）的综合工作区里，它每次新开会话都会把一堆无关库符号塞进提示词。

**Windows 综合工作区实测对比**：

| 指标（`SessionStart` 钩子） | 默认（未设 `PONYTAIL_MAP`） | 设置 `PONYTAIL_MAP=0` 后 | 变化 |
| :--- | :---: | :---: | :---: |
| 钩子启动耗时 | `2.00s` | `0.18s` | **快 11 倍** |
| 首轮注入字符数 | `4,957` 字符 | `2,859` 字符 | **减少 42%（去掉 2,098 字符噪音）** |
| `ponytail` 编码规则正文 | 完整保留 | 完整保留 | **零功能损失** |

一行系统用户环境变量即可零侵入关闭（随时可撤回）：

```powershell
# Windows PowerShell（设完重启 Codex 生效）
[Environment]::SetEnvironmentVariable('PONYTAIL_MAP', '0', 'User')

# 恢复默认扫描
[Environment]::SetEnvironmentVariable('PONYTAIL_MAP', $null, 'User')
```

---

## 三、为什么把「禁止哈希自锁」写进全局铁律？

让 AI 给本地脚本或服务做“安全加固 / 防篡改”时，模型很容易自作聪明把源码、可编辑配置或提示词文件的字节哈希写死成启动/测试门槛——结果开发者一正常改代码，程序就自锁拒跑。

把「禁止哈希自锁」写进全局 `AGENTS.md`，明确**用行为测试和契约验证正确性，而非“字节未变”**，同时保留哈希在去重、缓存、制品校验中的正当用途，并封死“借口拆哈希链顺手削弱真实授权防护”的漏洞。

---

## 四、核心经验：常驻规则控制在 30 行内

规则文件超过 150 行后，模型对每条规则的遵守率都会明显衰减。把常驻 `AGENTS.md` 压在 **30 行以内**（沟通准则 + 禁止哈希自锁 + 代码修改纪律 + 插件优先级），把重型流程（TDD、深度改稿去叠甲、代码审查）全部下沉为按需加载的 Skill，才是长久不膨胀、不烧额度的解法。
