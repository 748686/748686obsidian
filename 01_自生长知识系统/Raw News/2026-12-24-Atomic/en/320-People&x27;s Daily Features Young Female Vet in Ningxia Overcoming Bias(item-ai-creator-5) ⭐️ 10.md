---
title: "[People&\\#x27;s Daily Features Young Female Vet in Ningxia Overcoming Bias](#item-ai-creator-5) ⭐️ ?/10"
date: 2026-12-24
type: "新闻"
source: "BBC"
language: "en"
horizon_score: 0.0
original_source: "Horizon"
original_url: "https://www.lesswrong.com/posts/mAPdtf5jqzWFFAH26/how-robust-is-belief-state-geometry"
status: "待AI处理"
---

# [People&\#x27;s Daily Features Young Female Vet in Ningxia Overcoming Bias](#item-ai-creator-5) ⭐️ ?/10

## Horizon Summary

---

## Technology Blog

### [Testing Belief State Geometry Across Neural Architectures](https://www.lesswrong.com/posts/mAPdtf5jqzWFFAH26/how-robust-is-belief-state-geometry) ⭐️

rss · LessWrong AI风险社区 · Dec 24, 04:19

**「Background」** Shai et al. demonstrated that transformers trained on hidden Markov models represent the "belief state" \(the posterior probability of the hidden state\) linearly within their residual stream. However, this claim was originally tested only on simple toy transformers, leaving it unclear whether this geometric structure is a universal property of sequence models or specific to transformers.

**「Solution」** Manjot Singh extends this evaluation to a diverse range of models, including pre-trained LLMs \(Pythia, Mamba\), SSMs \(Mamba, S4D\), and recurrent architectures \(Residual GRU, Gated DeltaNet\). The experiments reveal that belief state geometry is robust across all architectures containing a residual stream, though the quality depends heavily on residual stream capacity rather than depth. For instance, the Residual GRU achieved near-perfect linear reconstruction \($R^2 = 0.9984$\) with significantly fewer tokens than transformers, suggesting recurrent models learn this representation more efficiently. Furthermore, while pre-trained LLMs can track belief states in-context, they fail on "degenerate states" where multiple belief states collapse into the same next-token probabilities unless explicitly fine-tuned. The author also confirms that models causally use this linear subspace for prediction and that Procrustes alignment shows probes from different vocabulary sizes are merely orthogonal rotations of each other, indicating a shared, token-agnostic subspace.

**「Takeaway」** Linear belief state geometry is a fundamental property of any sequence model with a residual stream, not just transformers. Architectural constraints, particularly residual stream capacity and recurrent vs. parallel processing, dictate the efficiency with which models learn these internal representations, providing a broader framework for understanding interpretability across modern neural architectures.

**Tags**: `#Interpretability`, `#Machine Learning`, `#Model Analysis`, `#HMM`, `#Transformers`

---

### [Decomposing P\(doom\) into Estimable AI Safety Subproblems](https://www.lesswrong.com/posts/Mur5whnHkhdhCYyNa/instead-of-p-doom-predict-ai-safety-subproblems) ⭐️

rss · LessWrong AI风险社区 · Dec 24, 02:25

**「Background」** The concept of P\(doom\) is often criticized for conflating the probability of an AI system causing ruin with the probability of such a system existing, a metric that lacks a concrete payout mechanism for prediction markets. This makes the overall risk difficult to estimate or act upon, particularly when opinions diverge on whether a safety case will successfully mitigate risks or if deployment without such a case will lead to catastrophic outcomes.

**「Solution」** The author proposes decomposing P\(doom\|ASI\) into a formal equation that separates the probability of a safety case passing from the conditional risks of deployment with or without that case. The safety case itself is further broken down into logically independent subproblems, such as auditor independence, lack of Goodharting, and shock resistance, which are then quantified using prediction markets and specific challenges hosted on independent platforms to ensure impartial resolution. By using a hypothetical ASI system forecast for the end of 2027 as a baseline, the framework allows for the calculation of P\(case passes\), which currently stands at a surprisingly low 0.000000116984 when using forecasted market values. While the author notes that a weak safety case that unlocks deployment might be worse than no case if it fails to reduce risk significantly, the primary value of the model lies in identifying where funding has the highest impact and providing a structured way to track progress on specific safety claims through a &\#x27;ladder&\#x27; of increasingly difficult challenges.

**「Takeaway」** By replacing the unestimable P\(doom\) with a decomposed model of safety subproblems, the AI safety community can move from abstract risk assessment to a rigorous, quantifiable framework that guides resource allocation and validates progress through independent evidence. This approach allows for actionable tracking of specific alignment claims, providing a clearer path to either solving the subproblems or determining if the risks are too high to proceed with RSI.

**Tags**: `#AI Safety`, `#Probabilistic Risk Modeling`, `#Prediction Markets`, `#Formal Methods`, `#Research Methodology`

---

### [Resolving the Sailor&\#x27;s Child Paradox with the Potted Plant Variant](https://www.lesswrong.com/posts/YoSCmffFSGYYCiBn7/sailor-s-child-or-potted-plant) ⭐️

rss · LessWrong AI风险社区 · Dec 23, 23:38

**「Background」** The classic Sailor&\#x27;s Child problem poses a probability puzzle where a man in two locations generates offspring via coin flips, leading to ambiguity about the observer&\#x27;s prior probability of the initial outcome. The central challenge is that the information available to the observer \(an Amsterdam child\) is partial, making it unclear how to define the sample space when the specific details of the other location&\#x27;s outcome are unspecified.

**「Solution」** The author introduces a &\#x27;Potted Plant&\#x27; variant where the Boston girlfriend specifically wants a plant, not a child, while the Amsterdam girlfriend wants a child. In this scenario, it is intuitive that the probability of the first coin being heads is 1/3, as the four equally likely combinations of coin results and specific outcomes are \(H, Child\_A\), \(H, Child\_B\), \(T, Child\_A\), and \(T, Child\_B\), and the observer&\#x27;s existence rules out only the case where the Boston outcome is a child. The author argues that if the answer to the original problem was not 1/3, the key difference lies in the specified outcome detail; if the diary did not specify whether the Boston partner wanted a child or a plant, that unspecified information should not be treated as relevant to the observer&\#x27;s probability assessment. This highlights that the specific identity of the outcome in the non-observed location determines the valid sample space, resolving the ambiguity by showing that &\#x27;child&\#x27; and &\#x27;plant&\#x27; are distinct states that affect the denominator of the probability calculation.

**「Takeaway」** The specific outcome details in unobserved locations are not neutral information but actively constrain the sample space, meaning that probability calculations must account for the precise nature of the alternative scenarios rather than assuming they are equivalent. This variant serves as a diagnostic tool to reveal that the confusion in the original paradox stems from incorrectly treating unspecified outcome types as irrelevant to the observer&\#x27;s conditional probability.

**Tags**: `#Probability Theory`, `#Decision Theory`, `#Puzzle Analysis`, `#Logical Reasoning`

---

### [Facebook Comments are Back Again](https://www.lesswrong.com/posts/cadRrAqvrNrNNRGsQ/facebook-comments-are-back-again) ⭐️

A brief blog post explaining the author&\#x27;s process for restoring a personal tool that archives Facebook comments, including a mention of using an LLM to write the fix.

rss · LessWrong AI风险社区 · Dec 24, 04:01

**Tags**: `#Web Scraping`, `#Personal Tech`, `#LLM Automation`

---

### [Let’s get to ASI before it has a robot army](https://www.lesswrong.com/posts/NkdRbosiFpvTRCsks/let-s-get-to-asi-before-it-has-a-robot-army) ⭐️

The author argues that we should accelerate the development of Artificial Superintelligence to maximize the window before it gains control over physical hardware, thereby ensuring a &\#x27;physical off switch&\#x27; remains available.

rss · LessWrong AI风险社区 · Dec 24, 04:21

**Tags**: `#AI Safety`, `#Risk Analysis`, `#Speculation`, `#Policy`, `#Physical AI`

---

### [Reviewing AI-2027: Insufficient Divergence](https://www.lesswrong.com/posts/r9zmKxd8cZBese3cd/reviewing-ai-2027-insufficient-divergence) ⭐️

A speculative post that imagines a 2027 AI safety scenario and compares it to the fictional AI-2027 prediction.

rss · LessWrong AI风险社区 · Dec 24, 00:25

**Tags**: `#AI Safety`, `#Fictional Narrative`, `#AI 2027 Prediction`, `#Speculative Fiction`

---

### [11版 - 从“玩梗”到“听劝”，接住热度更要读懂期待（四海听音）](http://paper.people.com.cn/rmrb/pc/content/202612/24/content_30199321.html) ⭐️

An editorial from People&\#x27;s Daily analyzing how Chinese local governments use internet memes and public feedback to improve cultural tourism branding and grassroots governance.

rss · 人民日报\(People&\#x27;s Daily\) · Dec 24, 00:26

**Tags**: `#Public Policy`, `#Cultural Tourism`, `#Social Media`, `#Governance`, `#Media Criticism`

---

### [My take on the basically Naive alignment plan.](https://www.lesswrong.com/posts/9H8smcWTkJzaLZpNC/my-take-on-the-basically-naive-alignment-plan) ⭐️ ?/10

My take on the basically Naive alignment plan.

rss · LessWrong AI风险社区 · Dec 23, 23:26

---

## Financial News

### [China&\#x27;s generative AI users reach 711 million](http://paper.people.com.cn/rmrb/pc/content/202612/24/content_30199318.html) ⭐️

China&\#x27;s internet authority reported that generative AI users reached 711 million as of September 2026, a year-over-year increase of 109 million, with 191 million using AI to assist shopping decisions.

rss · 人民日报\(People&\#x27;s Daily\) · Dec 24, 00:26

**「Context」** The 58th China Internet Network Development Statistical Report found that total internet users in China stand at 1.134 billion, and the generative AI adoption rate is 50.6%, up 7.7 percentage points from a year earlier.

**Tags**: `#Generative AI`, `#Digital Economy`, `#Market Penetration`, `#China Statistics`, `#Internet Adoption`

---

### [Hezbollah supporters disrupt Beirut airport access as protests intensify](https://www.bbc.co.uk/news/articles/cme33zrnk2ero?at_medium=RSS&at_campaign=rss) ⭐️

Intensifying protests by Hezbollah supporters in Beirut have led to road blockades disrupting access to the city&\#x27;s main airport.

rss · BBC\(British Broadcasting Corporation\) · Dec 23, 16:56

**Tags**: `#Geopolitical Risk`, `#Middle East`, `#Travel & Logistics`, `#Political Unrest`, `#Infrastructure Disruption`

---

### [10版 - 七彩云南 精彩赛事 云南把赛事办成产业、办成生活](http://paper.people.com.cn/rmrb/pc/content/202612/24/content_30199291.html) ⭐️

An overview of Yunnan province&\#x27;s strategy to develop sports events into a year-round industry integrated with tourism, culture, and local economic development.

rss · 人民日报\(People&\#x27;s Daily\) · Dec 24, 00:26

**Tags**: `#Sports Industry`, `#Regional Tourism`, `#Government Policy`, `#Economic Development`, `#Yunnan`

---

### [04版 - “把潜力变为势能”（人民论坛）](http://paper.people.com.cn/rmrb/pc/content/202612/24/content_30199314.html) ⭐️

An editorial in the People&\#x27;s Daily discusses the strategic approach of converting economic potential into momentum through targeted industrial policies, consumer confidence building, and long-term infrastructure planning.

rss · 人民日报\(People&\#x27;s Daily\) · Dec 24, 00:26

**Tags**: `#economic policy`, `#opinion`, `#industry development`, `#consumer spending`, `#editorial`

---

### [03版 - 中白安全领域磋商机制首次会议在三亚召开 陈文清与沃尔福维奇共同主持](http://paper.people.com.cn/rmrb/pc/content/202612/24/content_30199310.html) ⭐️

China and Belarus held the first meeting of their security consultation mechanism in Sanya, signing a cooperation memorandum on anti-terrorism and cross-border crime.

rss · 人民日报\(People&\#x27;s Daily\) · Dec 24, 00:26

**Tags**: `#Geopolitics`, `#China-Belarus Relations`, `#Security Diplomacy`, `#Bilateral Cooperation`

---

### [04版 - 全国机关事务工作会议在京召开](http://paper.people.com.cn/rmrb/pc/content/202612/24/content_30199313.html) ⭐️

The National Government Office Affairs Work Conference reported on central government asset revitalization, energy-saving projects, and plans for 2027 administrative management.

rss · 人民日报\(People&\#x27;s Daily\) · Dec 24, 00:26

**Tags**: `#Public Sector`, `#Government Administration`, `#Asset Management`, `#Energy Efficiency`, `#China`

---

### [11版 - 八方速递](http://paper.people.com.cn/rmrb/pc/content/202612/24/content_30199322.html) ⭐️

A roundup of local Chinese news items including a new bridge, food safety standards, and a new ice rink, with no significant financial or market impact.

rss · 人民日报\(People&\#x27;s Daily\) · Dec 24, 00:26

**Tags**: `#Local News`, `#Infrastructure`, `#Food Safety`, `#Public Services`

---

### [China regions launch propaganda sessions on Party plenum spirit](http://paper.people.com.cn/rmrb/pc/content/202612/24/content_30199312.html) ⭐️

Shanghai, Guizhou, Gansu, and state-owned enterprises across China organized large-scale propaganda sessions to explain the Communist Party&\#x27;s 20th Central Committee&\#x27;s 5th Plenum, a political event with no specific financial, market, or economic policy data.

rss · 人民日报\(People&\#x27;s Daily\) · Dec 24, 00:26

**「Political context」** The 20th Central Committee&\#x27;s 5th Plenum is a key national political event, and its "spirit" refers to the official directives that government agencies and state-owned enterprises are expected to internalize and communicate locally.

**Tags**: `#politics`, `#propaganda`, `#government`, `#china`, `#non-financial`

---

### [10版 - 致敬，奋战开局之年的科学家们（弘扬科学家精神·年终特别报道）](http://paper.people.com.cn/rmrb/pc/content/202612/24/content_30199289.html) ⭐️

A feature article from People&\#x27;s Daily highlighting the research contributions of several prominent Chinese scientists across physics, environmental science, agriculture, medicine, and aerospace software.

rss · 人民日报\(People&\#x27;s Daily\) · Dec 24, 00:26

**Tags**: `#science`, `#technology`, `#research`, `#profile`, `#public interest`

---

### [No Substantive News Content Available](http://paper.people.com.cn/rmrb/pc/content/202612/24/content_30199292.html) ⭐️

The provided source is an editorial page from the People&\#x27;s Daily dated December 24, 2026, containing only staff credits and layout information without any financial news, economic data, or policy changes.

rss · 人民日报\(People&\#x27;s Daily\) · Dec 24, 00:26

**「Background」** This item consists solely of internal editorial metadata, including the names of responsible editors and design staff, and lacks the substance of a standard news article or financial report.

**Tags**: `#Metadata`, `#No Financial Substance`, `#Editorial Info`

---

### [Domestic Abuser Jailed After Victim Signalled to Stranger](https://www.bbc.co.uk/news/articles/c9gkk7lg03e4o?at_medium=RSS&at_campaign=rss) ⭐️

A man was jailed for domestic abuse after a victim signaled for help from a stranger; courts described his control over her life as severe.

rss · BBC\(British Broadcasting Corporation\) · Dec 23, 16:06

**「Context」** Domestic abuse cases often involve severe control and coercion, where victims may rely on bystander intervention to report their situation.

**Tags**: `#Criminal Law`, `#Domestic Abuse`, `#Court Ruling`, `#Social Issues`

---

### [West Brom &\#x27;great escape&\#x27; hero Hoult dies aged 54](https://www.bbc.co.uk/sport/football/articles/cwm22zzy3yj8o?at_medium=RSS&at_campaign=rss) ⭐️

Former West Brom goalkeeper Russell Hoult has died at age 54.

rss · BBC\(British Broadcasting Corporation\) · Dec 23, 21:14

**Tags**: `#Sports`, `#Obituary`, `#Football`, `#No Financial Substance`

---

### [Who is in Ballon d&\#x27;Or contention at halfway point?](https://www.bbc.co.uk/sport/football/articles/c6x2w93xw0lro?at_medium=RSS&at_campaign=rss) ⭐️

BBC Sport lists contenders for the 2027 Ballon d&\#x27;Or award.

rss · BBC\(British Broadcasting Corporation\) · Dec 23, 17:45

**Tags**: `#Sports`, `#Football`, `#Non-Financial`, `#Award`, `#Entertainment`

---

### [01版 - 强化政治引领管理监督激励关怀 努力让广大老干部生活幸福老有所为](http://paper.people.com.cn/rmrb/pc/content/202612/24/content_30199293.html) ⭐️ ?/10

## 原文信息

- Source: BBC
- Original URL: https://www.lesswrong.com/posts/mAPdtf5jqzWFFAH26/how-robust-is-belief-state-geometry

## AI处理状态

等待后续 AI 二次处理及 27 Skills 分析。
