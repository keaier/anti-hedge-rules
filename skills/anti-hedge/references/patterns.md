# Anti-Hedge & AI-Slop Rewrite Patterns (EN / ZH)

Synthesized from `Kiterlin/anti-defensive-writing`, `op7418/Humanizer-zh`, `LinYeeGiong/academic-deai`, and `unslop`.

## 1. Preemptive Disclaimers & Filler Transitions
| Pattern | Problem | Rewrite Direction |
| :--- | :--- | :--- |
| "As an AI, this is for reference only; please evaluate carefully..." / "作为一个AI，以下内容仅供参考……" | Pure disclaimer noise occupying the first screen | Delete the filler. Keep any scope limits stated in the draft. |
| "It is worth noting that..." / "值得注意的是 / 需要指出的是" | Empty opener adding zero information | Delete the opener; start directly with subject + verb |
| "In conclusion / To summarize..." / "总而言之 / 综上所述" | Mechanical wrap-up repeating earlier lines | Drop the filler. Keep any stated action or verdict. |

## 2. Hedge Stacking
| Pattern | Problem | Rewrite Direction |
| :--- | :--- | :--- |
| "Demand could potentially rise." | Redundant qualifier | "Demand could rise." |
| "需求或许可能会回升。" | Stacked qualifiers | "需求可能会回升。" |

## 3. Negative Scoping
| Pattern | Problem | Rewrite Direction |
| :--- | :--- | :--- |
| "Our modest pilot tested X only under Y. We would never presume to claim more." | Apologetic negation | "Our pilot tested X only under Y." |
| "我们并不是说 A 毫无用处。我们建议每秒请求数超过 500 时选 B，其余情况选 A。" | Defensive opener | "建议每秒请求数超过 500 时选 B，否则选 A。" |

## 4. False Balance / Fence-Sitting
| Pattern | Problem | Rewrite Direction |
| :--- | :--- | :--- |
| "Both have their merits. In our trial, A required 60% fewer maintenance hours than B. We recommend A by default and B only if offline use is required." | Buried recommendation | "We recommend A by default and B only if offline use is required. In our trial, A required 60% fewer maintenance hours than B." |
| "A 和 B 各有优劣，见仁见智。A 部署更快，B 支持离线使用。" | No preference stated | "A 部署更快，B 支持离线使用。" |

## 5. Apologies & Process Logs
| Pattern | Problem | Rewrite Direction |
| :--- | :--- | :--- |
| "First we tried X, hit an error, switched to Y, and finally landed on Z." / "一开始试了 X，报错后改用 Y，最后选了 Z。" | Chronology hides the choice | "We chose Z. Earlier, we switched from X to Y after an error in X." / "最终选了 Z。此前试过 X，报错后改用 Y。" |
| "本文仅作粗浅探讨，挂一漏万，欢迎指正" | Performative modesty | Delete |

## 6. AI Templates & Forced Triplets
| Pattern | Problem | Rewrite Direction |
| :--- | :--- | :--- |
| "The update cut generation time per run from 12 min to 90 sec, empowered the ecosystem and opened a new chapter." | Slogans bury the result | "The update cut generation time per run from 12 min to 90 sec." |
| "这次更新不仅提高了生成效率，而且赋能了生态，更是开启了新篇章。" | No measurements supplied | "这次更新提高了生成效率。" |
| Overused binary flip: "It's not about X, it's about Y" / "本质上不是 X，而是 Y" | Mechanical rhetorical tic | Say plainly what it is without negating a strawman first |
| Rhyming motivational closing line | Low-information fluff | Drop it if it adds no information. |
