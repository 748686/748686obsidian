---
title: "[People&\\\\#x27;s Daily Features Young Female Vet in Ningxia Overcoming Bias](#item-ai-creator-5) ⭐️ ?/10"
date: 2026-12-24
type: "news"
source: "www.lesswrong.com"
source_url: "https://www.lesswrong.com/posts/mAPdtf5jqzWFFAH26/how-robust-is-belief-state-geometry"
language: "en"
horizon_score: 0.0
source_status: "fetched"
content_status: "full"
search_method: "direct_url"
match_score: 1.0
ai_status: "pending"
original_title: "How Robust is Belief State Geometry? — LessWrong"
author: ""
---

# [People&\\#x27;s Daily Features Young Female Vet in Ningxia Overcoming Bias](#item-ai-creator-5) ⭐️ ?/10

## Horizon 摘要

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

## 原文信息

- Source: www.lesswrong.com
- Original URL: https://www.lesswrong.com/posts/mAPdtf5jqzWFFAH26/how-robust-is-belief-state-geometry
- Original Title: How Robust is Belief State Geometry? — LessWrong
- Description: Introduction In NeurIPS 2024, Shai et al. present evidence that transformers build computational structures inside their internal representations whe…

## 原文正文

How Robust is Belief State Geometry? — LessWrong

x

LESSWRONG

LW

Login

AI

Frontpage

7

How Robust is Belief State

Geometry?

by

Manjot Singh

24th Dec 2026

17

min read

0

7

Introduction

In NeurIPS 2024,

Shai et al.

present evidence that transformers build computational structures inside their internal representations when trained on simple next-token prediction tasks. They call this class of structures "Belief State", a probabilistic distribution on what state the data generating process is currently in. In their work, training data is generated by an edge-emitting hidden Markov Model (HMM). They demonstrate that transformers trained on these processes represent belief state geometry

linearly

inside their residual stream. In this post, I plan to inspect to what degree their theory holds true. We will see how architectural changes, pre-trained LLMs, intervention techniquesimpact these computational structures. In a future post, I will also tackle the task of extending this framework to see how it behaves on predicting physics driven by HMMs.

First, we need to specify exactly what questions we will be tackling in this post:

How well do pre-trained LLMs represent belief state geometry with and without fine-tuning on HMMs?

What architectural changes (such as residual stream size, attention heads, number of layers) have a substantial impact on quality of the geometry?

Does the framework transfer to non-ergodic processes

[1]

?

Do other architectures with a residual stream carry linear belief state geometry as claimed in the original paper?

When we do find a linear subspace containing the belief state geometry, does the model actually use it causally to make predictions?

While answering these questions I found many intriguing results such as the fact that pre-trained LLMs have an innate ability to track belief state in-context but fall short when multiple belief-states collapse down to same next-token probabilities (called degenerate states) unless fine-tuned on these processes. The residual stream capacity

has the greatest impact on linearity and quality of belief state geometry while shallow depth transformers have high representational bottlenecks.

For pre-trained LLMs, I used Pythia 2.8b model and a Mamba 370m SSM model. I also analyzed non-transformer architectures such as Residual GRU, Hybrid Mamba-Attention, Gated Deltanet, RoPE transformers. This breadth addresses key gaps in the original paper which focus solely on simple toy transformers and draws conclusions from it.

Understanding Belief State Geometry

Before diving into the experiments, we should first understand the basic terminology used in this domain. The core setup is that there is a black box machine which emits some symbols (our HMM) and an observer (our trained model) tries to predict what will be the next symbol to be emitted. An optimal observer is the theoretically best machine which can predict the next outcome. It updates its belief over what is the current state of the emitting process given a finite observation of tokens.

Theoretical Framework

Hidden Markov Models:

An edge-emitting Hidden Markov Model (HMM) is a tuple

where X is the token vocabulary which means the symbols which will be emitted.

is the set of hidden states the process can be in.

where each

is the state transition matrix for each symbol

. When we create a visual diagram of this process, an arrow of the form

shows the probability

of moving from state

to state

and emitting a token

. The prior distribution of the starting state is given by

. For example

states that the system always starts from

.

Belief State:

The belief state

is defined as the posterior distribution over the states of the HMM, whose

-th entry

means the probability of being in state

after

tokens have been emitted. Assuming the size of the state space

is

, belief state can be written as a

row vector. The update rule to find the belief state is

where

is a column vector of ones of length

and

is the optimal initial belief state. I want to highlight how it is equivalent to Bayes rule. Notice that

is the posterior,

is the prior and

is the new evidence. When number of states is finite (say

),

can be plotted on the

dimensional subspace

called the

probability simplex

.

Data Generating Processes

MESS family:

The MESS process uses N symbols

and consists of N generative states

. The state transitions are symmetric and each state has same transition structure. The process is parameterized by two hyper-parameters

and

.

denotes the probability of moving to a different state (so

is probability of staying at same state) and

denotes the probability of emitting same symbol

when transitioning to state

. For MESS-3

process, this setup produces beautiful fractal geometries. at

matches Shai et al.'s per edge

.

(A)

The 5-state edge-emitting RRXOR HMM.

(B)

transition diagram on how the optimal observer moves from one belief state to another based on the prefix (reproduced from

Riechers & Crutchfield

, 2017).

(C)

Those exact 36 belief state projected onto 2D principal components (PC0 and PC2).

RRXOR:

The Random-Random-XOR process is generated by a 5-state HMM. Its belief state geometry contains 36 discrete points in a 4-d simplex. The original authors choose RRXOR because of the presence of degenerate belief states, where multiple belief states lead to the same next-token prediction.

m-RRXOR:

The above two processes are ergodic in nature. I also add a modified version of RRXOR process which aligns more closely with natural language behavior to test the framework on non-ergodicity. The formal construction of this process can be defined intuitively as first creating an ordered vocabulary pair

sampled without replacement from a large, global alphabet

. Next a sequence

with

is generated from RRXOR process with

and this process is repeated

[2]

.

Experiments

Experimental Setup

For pre-trained models, HMM symbols are tokenized as uppercase ASCII (

" A"

,

" B"

, ...) without any prompt framing. All probes use a sequence level 60-20-20 train-val-test splits. The token history baselines with

are simple linear ridge probes fitted on concatenated one-hot vectors of last k tokens. Full training and probing code is available on

GitHub

.

Performance of pre-trained models

A frozen Pythia model linearly encodes the belief state structure of MESS-N in its early layers. However, the pretrained model only resolves accurate belief states in case of RRXOR after fine-tuning. I tested this by applying ridge regression probes on residual streams of different layers and projecting them to the true belief simplex.

(A)

Ground truth belief states are projected down to 2-D onto regular N-gon vertices for MESS-3, MESS-4 and MESS-5 processes.

(B)

Linear regression reconstructions from best layer of frozen Pythia.

(C)

shows that the representation is maintained above an 8-token history baseline

(D)

Even after extending N till 20, the model maintains its state accurately.

While quite minute, it is generally seen that in pretrained models the early layers build a richer and more linear belief state representation than the last layers, particularly the final layer. This can be seen in both Mess3 plots above and RRXOR plots below.

(A)

Probes trained on concatenation of all residual streams fail to capture the geometry.

(B)

Structure begins to emerge as the model is fine-tuned.

(C)

Training is halted at Normalized Loss

1.01

[3]

(D)

layer-wise linear

probes for base and fine-tuned Pythia. C stands for concatenation.

Notice that in the presence of degenerate belief states, the pre-trained model only focuses on dominant clusters of belief-states without differentiation. The base model fails to predict RRXOR behaviour and scores a normalized loss of 1.68 (which is worse than uniform coin toss guessing). Under simple fine-tuning, these clusterings are resolved quickly and normalized loss steadily decreases till 1.007. The base model's poor RRXOR goemetry reflects its failure to predict the XOR parity rule even though a smooth system like Mess3 is tracked without any fine-tuning.

This same pattern also holds in pre-trained state-space model like Mamba which also got perfect accuracy on Mess-N (around

for Mess-3) but struggling similarly on RRXOR with

and normalized loss of 1.564.

Ablations over architectural changes

Next, we tackle the question of what component of a transformer architecture has the greatest impact on belief state geometry, particularly in the case of RRXOR.

All models have been trained to converge to normalized loss

across 3 seeds. The error bars are too short to be represented.

Varying layers and attention heads has very little impact against simply raising residual stream capacity. These results show that the width of the residual stream directly determines the quality of belief state reconstruction, while depth and multi-head attention only refine it. A follow-up paper from Piotrowski et al. on

"Constrained Belief Updates"

explains the reason more clearly. Since attention mechanism is an inherently parallel process over the context, it cannot perform exact recurrent belief state updates. Instead, it performs a parallelized constrained approximation which is refined in next few MLP layers. As shown in

(C),

deeper layers provide only marginal reductions in layerwise probe MSE loss.

The authors in the original paper note that Belief state geometry can be spread across layers of the residual stream and they show this by performing regression on concatenation of all layers. However, I believe that this is an artifact of architectural bottleneck. As shown in

(A, C)

, increasing

increasingly concentrates belief state geometry back into individual layers. Also, to rule out any probe over-fitting confounds at larger widths, I project all probe dimensions to 64 and the held out

climbs monotonically from 0.57 (

= 64) to 0.62 to 0.75 to 0.78 (

= 768) for layer 4 activations.

Non-Ergodicity and Unseen-Token Transfer

Simple HMM processes work on a fixed token vocabulary, but in real-life same behaviors are present across multiple contexts. As stated by Shai et al., when a model needs to perform prediction it first needs to resolve what generative process is being followed and then decide what state that generating process is currently in. To test if belief state geometry is robust beyond a single fixed alphabet or whether the model can simply memorize token specific look-up circuits, I created a new modified version of RRXOR (m-RRXOR) as described in detail above.

Fine-tuned LLM:

I fine-tuned Pythia-2.8b with LoRA (r=16) on vocabulary sizes {2, 4, 8, 16} and kept the last 10 letter (Q-Z) unseen in all cases. After fine-tuning, all four models converge to normalized loss 1.006-1.009 and have linear

on their in-distribution tokens at around 0.84-0.87

[4]

.

(A)

uses concat. of all layers projected through a fixed orthonormal matrix to 512 dimensions.

(B)

Uses individual activations per layer. Dashed lines correspond to base Pythia model which is not fine-tuned.

(C)

also uses 512 dim concat. projection of all layers.

All 5 models behave similarly for first 5 layers before fanning out in clearly separate and monotonically increasing accuracy in representation. This showcases that as the models are trained on more variations of token pairs, they might be building an abstract belief-state mechanism which is token-agnostic and transferable. I also test if old probes can be simply rotated without scaling to align with refitted probes for Q-Z belief state mappings using Procrustes alignment

[5]

. As can be seen, the refitted probes are simply orthogonal rotations of the original A-P probes. The mean principal-angle cosine overlap with the A-P and Q-Z probe rises from 0.10 to 0.3 to 0.5 to 0.63 for each vocab size while the random 512 dimensional null value is 0.071. The increase in zero-shot transfer of the frozen A-P probe also shows that as we increase the training alphabet we converge toward a shared subspace across vocabulary.

Other Architectures

So far, we have only tested architectural variations within transformers. The authors claim that their framework extends any architecture containing a residual stream. This turns it into a more interesting question on whether belief state geometry is a property of transformers or a more general property of sequence models trained on next-token prediction. I experimented with several models that differ in the way they process and retain information from previous tokens.

Transformers:

Single-head and four-head transformers with absolute positional embeddings (555K and 802K params) as well as a transformer with Rotary Positional Embedding (RoPE). (794K params)

S4D:

A state space model (SSM) which uses linear time-invariant state transitions. (438K params)

Mamba:

A selective SSM with input-dependent state transitions. (470K params)

minGRU:

A recurrent architecture with diagonal, input-dependent gated recurrence.(662K params)

Residual GRU:

A GRU with dense non-linear recurrence incorporated into a residual stream.(926K params)

Gated DeltaNet:

A recurrent architecture that maintains a matrix-valued state and performs input-dependent delta updates. (703K params)

Hybrid Mamba-Attention:

I also tested a merged architecture of my own which alternates between a Mamba layer and an attention layer because why not! (632K params)

All of these models were trained on RRXOR with 4 layers and a residual stream dimension of 128 to ensure consistency. The belief state geometry is projected from the concatenation of residual stream. Marker area in

(A)

scales with nonlinear gap

while

(B)

uses uniform markers.

In recurrent and SSM models, temporal memory lives in the internal recurrent state rather than the residual stream alone. I also probed the final recurrent state directly confirming it also linearly encodes belief simplex (

in Residual GRU and 0.853 in Mamba)

Interestingly, all architectures are capable of representing belief state geometry linearly to a high degree. But the difference shows up clearly in the quality as well as the number of tokens needed to train. Recurrent architectures learn belief state geometry more efficiently than standard transformers. Residual GRU achieves almost perfect linear reconstruction (

) on just 3.55 million tokens. A possible explanation is simply the recurrent nature of belief updates. Transformers as discussed above are constrained by the parallel nature of attention heads while recurrent networks have an inductive bias to utilize belief state.

Within transformers family, replacing absolute positional embeddings for Rotary Positional Embeddings (RoPE) adds a big difference. For the same residual capacity and depth, RoPE transformers reduce training by roughly 6 times and increase belief state representation. I suspect this is due to the fact that RoPE aligns more with the shift-invariant nature of the task and attention doesn't need to relearn the offset lookups for every absolute position, making the calculations cleaner.

Along with this, to test how linearly these states are represented, I replaced linear regression with a 2 layer MLP trained on same activations. The difference in their reconstruction is given by

. A larger gap indicates additional belief state information can be recovered with non-linear regression. We should be careful to observe that near-optimal prediction doesn't require near-perfect linear representation. For example, Mamba and ResidualGRU achieve similar Normalized Loss but have different linear

.

Causal Ablations

So far, the results I have shown only tell that yes, there are some structures present cleanly inside these models which match computational mechanics theory. A skeptical reader could reasonably object that the belief simplex is just a passive byproduct of memorizing token histories, or an artifact that our linear regression can extract even if the layers of the model don't use it. To check whether these structures are simply

correlational or not

, we need to move from simply probing to

causal interventions

.

The core goal of causal intervention is to surgically shift the residual stream of the model towards a counterfactual target belief state

and checking if the model's downstream predictions shift towards values implied by

. When we intervene on the final layers, we check if the model's output distribution matches with the target belief state's implied token distribution. On the other hand, when we intervene on intermediate or early layers, we need to use techniques similar to

Tuned-lens

to see if the implied log-probability (log-NTP)

[6]

distribution is instilled in further layers or not.

A very recent paper was published in NeurIPS 2026 by

Balcells et al.

"Large Language Models Develop Belief State Geometry In-Context" while I was drafting this blog which directly targets this question in LLMs. Adapting their intervention framework (Section 6 and Appendix I) to other architectures, I tested whether the same results hold across all eight architectures we trained on RRXOR and Mess3.

[7]

For each model, I use two sets of sequences: 640 sequences for training the different linear probes (such as the regression probe, the log-NTP probe, belief to activation probe) and 256 held-out sequences to run the interventions. For each sequence, I pause the forward pass at a single layer

{1, 2, 3, 4}, edit the residual stream across the final k token positions

{1, 5, 10} (I focus on k = 10 below), and then continue the forward pass.

While testing, an important lesson which I got to know was that the technique used to inject a target activation matters a lot. Here I compare two of them:

Inverse Probe Based Steering:

Since we already have fitted linear probes

which predict belief state from activation

, the direct method is to invert this probe using the Moore-Penrose Inverse

and then apply the shortest shift in activation which causes the probe to change answer to

[8]

. This was my first intuition while working on the interventions.

Belief Embedding Steering:

Instead of inverting a probe, we fit a new belief to activation embedding probe, which denotes the best average activation for that layer for a particular belief state.

. When we need to steer, we apply the difference in the embeddings of the belief states. This is the technique Balcells et al. use in their work.

Both of these methods perform differently since it has been well noted in interpretability research that directions which are best for detecting a feature are not the same as the directions best for steering the feature.

Post-intervention KL divergence to target belief's implied token distribution (lower is better) for RRXOR and Mess3.

dotted gray

line marks unmodified baseline KL and

dashed gray

line on RRXOR marks uniform guessing (

nats).

Random belief

inserts a random belief instead of the target one.

Random norm

steers by a random vector with the same L-2 norm to the belief-embedding steering vector.

The results showcase that using belief embedding cleanly outperforms the controls on all architecture and reliably shifts the probability distributions. Belief embedding brings down the post-intervention KL below the

range in the middle to late layers shows high alignment with target belief. An exception is Transformer 4H which fails to beat random belief before recovering in layer 3 and 4. Also, the "

inv. probe

" method hardly moves the token distribution even though the probe at that layer directly states that the belief state has been injected. Now, these results only show how an interventions shifts the final output. We can also view how far an intervention actually propagates through the downstream layers before it is overwritten or read back.

Linear decodability of the target belief's implied log-NTP across intervention layers (rows) and probing layers (columns) under

belief emb.

steering. Upper-left cells are red since those layers encode the unmodified sequence while green cells on the right of the diagonal show steered log-NTP is injected.

[9]

While the results on Mess3 are quite clear, we can also recognize similar results on RRXOR that Balcells et al. got on pre-trained transformers where intervening on very early layers triggered self-repair which is known as the

Hydra Effect

. For example, Layer 1 edits in RRXOR are mostly overwritten by Layer 4 though the underlying mechanism may differ between architectures. For transformers, later attention layers can re-attend to the unedited prefix tokens and bring back that state. In recurrent models, intervening only the residual stream on final

positions leaves the downstream blocks to continue processing the unedited tokens for positions

and before.

One thing to note is that the choice of which process we are checking matters more than the architecture. As described in Piotrowski et al., the attention scores in transformers for Mess3 follow an exponential decay as we move further so nearest context values are more important.

When we match the probing results with the intervention heat-maps we can also see that high correlational linearity doesn't guarantee that the models will carry high causal steerability. For example, even though Residual GRU has the highest probe accuracy, its cross-layer intervention is quite weak with probes breaking down in intermediate layers. On the other hand S4D shows the best cross-layer propagation on RRXOR with lower probing results.

Because the optimal next-token distribution is just a linear projection of the belief state (

), standard steering could in principle be editing the next-token probability subspace directly rather than the full belief geometry. To check this, I also ran the NTP-preserving kernel intervention from Balcells et al. (Appendix I) on RRXOR by steering along the degenerate

direction that changes the belief state while keeping the immediate next-token distribution fixed.

Since

lies in the null space of the emission matrix M, next token prediction distribution only removes its presence for step

. The causal impact of these degenerate belief states requires multi-step auto-regressive rollout which is beyond the scope for this blog.

When tested empirically, steering along this axis barely moved the output distribution (ΔKL ≤ 0.0004 nats across all eight architectures) which confirms that the hidden shift direction lives orthogonal to the output logits. However, the cross-layer propagation test was inconclusive. The early-layer edits (L1/L2) were quickly overwritten across every architecture, and only four models (Hybrid M-A-M-A, RoPE Transformer, Gated DeltaNet, and Mamba) carried the invisible shift from Layer 3 to Layer 4 (R² = 0.33–0.73).

Conclusion

Across these experiments, I found the core claims of Shai et al. hold much more broadly than simply on toy transformers with ergodic HMMs. Pretrained LLMs already track non-degenerate belief-states in context and easily resolve degenerate states on light fine-tuning. The same geometric structures appear in all the different architectures which I tested and I found that RoPE based transformers and recurrent models are much more suited to embedding belief state than transformers with absolute positional embeddings. In non-ergodic setting as well, belief state geometry persists upto a factor of rigid rotation. Causal interventions also show that these subspaces actively steer the final results instead of being present passively in the residual stream.

There are still clear limits to what Part 1 establishes. First, m-RRXOR only tests homogeneous, symbol-relabeled copies of an HMM rather than heterogeneous mixtures of structurally different grammars. For example on vocab selection we also toss a coin between RRXOR and MESS-3. Second, while belief-embedding steering reliably shifts immediate outputs, early-layer edits on RRXOR trigger Hydra-like self-repair, and my degenerate state intervention was inconclusive across layers. This means causal use of degenerate belief states may require multi-step rollout tests. Balcells et al. also note in their limitations that even if belief state information persists throughout the layers, it doesn't prove that this hidden information changes prediction at future steps (such as predicting 2-3 tokens ahead). For this, I extended the framework and tested it on physics based systems where the model needs to predict trajectories. These will be discussed in an upcoming Part 2 :)

References

Balcells, D., Lee, A. J., Rastogi, C., Riechers, P. M., Shai, A., & Poncini, X. (2026).

Large Language Models Develop Belief State Geometry In-Context

.

NeurIPS 202

6 (arXiv:2609.17376).

Belrose, N., Ostrovsky, I., McKinney, L., Furman, Z., Smith, L., Halawi, D., Biderman, S., & Steinhardt, J. (2023).

Eliciting Latent Predictions from Transformers with the Tuned Lens

. arXiv:2303.08112.

McGrath, T., Rahtz, M., Kramar, J., Mikulik, V., & Legg, S. (2023).

The Hydra Effect: Emergent Self-repair in Language Model Computations

. arXiv:2307.15771.

Piotrowski, M., Riechers, P. M., Filan, D., & Shai, A. S. (2025).

Constrained Belief Updates Explain Geometric Structures in Transformer Representations

.

ICML 2025

(arXiv:2502.01954).

Riechers, P. M., & Crutchfield, J. P. (2017).

Spectral Simplicity of Apparent Complexity, Part II: Exact Complexities and Complexity Spectra

. arXiv:1706.00883.

Shai, A. S., Marzen, S. E., Teixeira, L., Oldenziel, A. G., & Riechers, P. M. (2024).

Transformers Represent Belief State Geometry in their Residual Stream

.

NeurIPS 2024

(arXiv:2405.15943).

^

An ergodic process has a single connected set of hidden states that any eventually long sequence visits (the standard Mess family and RRXOR processes). Non-ergodic processes have multiple disconnected components that never transition to one another. For example, a multilingual user who first selects a language and then speaks using that language's grammar is modeled with a non-ergodic system.

^

This procedure is repeated for an arbitrarily large number of independent trials, generating an ensemble

of sequences operating over different vocabulary subsets. The process of interest is this sequence ensemble. Since any single realization

is permanently confined to its specific subset

, the time average of emissions for a single sequence does not equal the ensemble average across the global process. Thus, the process is strictly non-ergodic.

^

Normalized loss = validation CE loss / optimal-observer's expected CE-loss. By my testing, optimal cross entropy loss corresponds to 0.525 for RRXOR.

^

Because the model is never told which unseen letter represents

versus

, we use the marginalized belief state which sums the exact joint distribution over all ordered symbol-to-bit keys

still consistent with the observed prefix

:

giving the true optimal target a causal observer can infer without secret key information. For example, A B A B may correspond to either 0 1 0 1 or 1 0 1 0 since we don't know the mapping A -> 1 or A -> 0.

^

Given the probe weights

(fitted on

) and

(fitted on the

training split), orthogonal Procrustes finds an orthogonal matrix

^

Log-probabilities are used instead of raw probabilities because the final un-embedding maps the residual stream linearly to logits. Logits equal log-probabilities up to a normalizing constant before softmax exponentiation. Hence Log-probabilities are the closest representations of model predictions inside the residual stream.

^

excluding Transformer 1H since it had weak baseline

and Transformer 4H already covers the results.

^

I also tested projecting real donor–recipient activation differences onto the probe's top singular vectors, which follows the same probe-derived geometry and behaves similarly.

^

k = 10, past-inconsistent targets, following the terminology in Balcells et al.

0

Comments

0

AI

Frontpage

7

New Comment

Submit

Moderation Log

More from

Manjot Singh

View more

Curated and popular this week

## AI 处理状态

等待 27 Skills 进行后续处理。
