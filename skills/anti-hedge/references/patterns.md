# Anti-Hedge & AI-Slop Rewrite Patterns (EN / ZH)

Synthesized from `Kiterlin/anti-defensive-writing`, `op7418/Humanizer-zh`, `LinYeeGiong/academic-deai`, and `unslop`.

## 1. Preemptive Disclaimers & Filler Transitions
| Pattern | Problem | Rewrite Direction |
| :--- | :--- | :--- |
| "As an AI, this is for reference only; please evaluate carefully..." / "作为一个AI，以下内容仅供参考……" | Pure disclaimer noise occupying the first screen | Delete outright; state concrete scope only when load-bearing (e.g., "Based on Q3 financial filings") |
| "It is worth noting that..." / "值得注意的是 / 需要指出的是" | Empty opener adding zero information | Delete the opener; start directly with subject + verb |
| "In conclusion / To summarize..." / "总而言之 / 综上所述" | Mechanical wrap-up repeating earlier lines | Drop the filler; end with a concrete action item or verdict |

## 2. Hedge Stacking
| Pattern | Problem | Rewrite Direction |
| :--- | :--- | :--- |
| "This could potentially might cautiously suggest..." | Multiple weak modals stacked together | Converge to a single evidence-matched verb: `shows` / `indicates` / `suggests` |
| "这或许可能在某种程度上稍微说明了……" | Stacked weak qualifiers sound evasive | Keep at most one calibrated qualifier: "数据显示……" or "在当前样本下，这表明……" |

## 3. Negative Scoping
| Pattern | Problem | Rewrite Direction |
| :--- | :--- | :--- |
| "It is beyond the scope of this modest preliminary inquiry to claim..." | Apologetic negation | Positive scope: "This study evaluates X under Y." |
| "我们并不是说方案 A 毫无用处，也绝不意味着 B 在所有场景下都完美……" | Pre-defending against imaginary nitpickers | Positive scope: "并发高于 500 QPS 选 B；低并发脚本选 A 维护更省事。" |

## 4. False Balance / Fence-Sitting
| Pattern | Problem | Rewrite Direction |
| :--- | :--- | :--- |
| "A has strengths, while on the other hand B also has value; it depends on your needs." / "各有优劣，仁者见仁" | Pushes the decision back onto the user | Pick a default and give the exact switch condition: "Default to A (cuts maintenance by 60%); switch to B only if offline execution is required." |

## 5. Apologies & Process Logs
| Pattern | Problem | Rewrite Direction |
| :--- | :--- | :--- |
| "First we tried X, hit an error, switched to Y, and finally landed on Z" / "一开始试了 X 报错，后来改成 Y……" | Lab notebook narration instead of outcome | Lead directly with the working solution Z and why it holds |
| "本文仅作粗浅探讨，挂一漏万，欢迎指正" | Performative modesty | Delete |

## 6. AI Templates & Forced Triplets
| Pattern | Problem | Rewrite Direction |
| :--- | :--- | :--- |
| "Not only boosts efficiency, but also empowers the ecosystem and opens a new chapter" / "不仅提升了效率，而且赋能了生态，更是开启了新篇章" | Empty inflation + forced three-item parallel | Replace with verifiable outcome: "Cut single-run generation time from 12 min to 90 sec." |
| Overused binary flip: "It's not about X, it's about Y" / "本质上不是 X，而是 Y" | Mechanical rhetorical tic | Say plainly what it is without negating a strawman first |
| Rhyming motivational closing line | Low-information fluff | End naturally on the concrete verdict or next step |
