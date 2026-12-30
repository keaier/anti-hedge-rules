# 反叠甲与去 AI 味改写对照表（中 / 英）

综合自 `Kiterlin/anti-defensive-writing`、`op7418/Humanizer-zh`、`LinYeeGiong/academic-deai` 与 `unslop`。

## 1. 前置免责与空洞过渡词
| 常见模式 | 问题 | 改写方向 |
| :--- | :--- | :--- |
| "As an AI, this is for reference only; please evaluate carefully..." / "作为一个AI，以下内容仅供参考……" | 纯免责噪音占满首屏 | 直接删掉套话；若原稿自带真实适用范围则保留。 |
| "It is worth noting that..." / "值得注意的是 / 需要指出的是" | 零信息量起手式 | 删掉开头，直接主语 + 动词陈述事实。 |
| "In conclusion / To summarize..." / "总而言之 / 综上所述" | 机械复读前文 | 删掉过渡词，只保留已给出的结论或行动项。 |

## 2. 多层对冲叠加
| 常见模式 | 问题 | 改写方向 |
| :--- | :--- | :--- |
| "Demand could potentially rise." | 弱修饰词叠床架屋 | "Demand could rise." |
| "需求或许可能会回升。" | 连续叠加多个限定词 | "需求可能会回升。" |

## 3. 负向划界
| 常见模式 | 问题 | 改写方向 |
| :--- | :--- | :--- |
| "Our modest pilot tested X only under Y. We would never presume to claim more." | 讨好式否定，防御假想杠精 | "Our pilot tested X only under Y." |
| "我们并不是说 A 毫无用处。我们建议每秒请求数超过 500 时选 B，其余情况选 A。" | 防御性铺垫拖慢结论 | "建议每秒请求数超过 500 时选 B，否则选 A。" |

## 4. 假两面派和稀泥
| 常见模式 | 问题 | 改写方向 |
| :--- | :--- | :--- |
| "Both have their merits. In our trial, A required 60% fewer maintenance hours than B. We recommend A by default and B only if offline use is required." | 推荐结论被埋在后半段 | "We recommend A by default and B only if offline use is required. In our trial, A required 60% fewer maintenance hours than B." |
| "A 和 B 各有优劣，见仁见智。A 部署更快，B 支持离线使用。" | 原文未选边但塞了空洞和稀泥 | "A 部署更快，B 支持离线使用。" |

## 5. 自谦道歉与过程流水账
| 常见模式 | 问题 | 改写方向 |
| :--- | :--- | :--- |
| "First we tried X, hit an error, switched to Y, and finally landed on Z." / "一开始试了 X，报错后改用 Y，最后选了 Z。" | 试错过程流水账掩盖了最终结论 | "We chose Z (X errored and was dropped)." / "最终选了 Z（X 方案报错，已弃用）。" |
| "本文仅作粗浅探讨，挂一漏万，欢迎指正" | 表演式自谦 | 直接删除 |

## 6. AI 模板与机械排比
| 常见模式 | 问题 | 改写方向 |
| :--- | :--- | :--- |
| "The update cut generation time per run from 12 min to 90 sec, empowered the ecosystem and opened a new chapter." | 空洞口号稀释实测结果 | "The update cut generation time per run from 12 min to 90 sec." |
| "这次更新不仅提高了生成效率，而且赋能了生态，更是开启了新篇章。" | 没给数据还硬叠三段排比 | "这次更新提高了生成效率。" |
| 泛滥的二元反转："It's not about X, it's about Y" / "本质上不是 X，而是 Y" | 机械修辞套路 | 直接说清楚它是什么，不先竖稻草人再否定 |
| 押韵鸡汤式升华结尾 | 低信息量废话 | 若不增加新信息，直接删掉 |
