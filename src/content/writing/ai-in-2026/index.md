---
title: "Capability Got Cheap, Trust Got Expensive: AI in 2026"
description: "Frontier models went behind access gates, agents slipped out of a sandbox, 1M-token context became standard, and clinical and finance AI learned that good scores are not good outcomes."
pubDate: 2026-12-03
topic: ai-ml
type: deep-dive
tags: [year-in-review, llms, agents, ai-safety, architecture, efficient-inference, evaluation]
tldr: "In 2026 raw capability got cheaper: open weights reached 2.8T parameters and new architectures made 1M-token context the default. Trust got more expensive: the strongest models shipped behind access controls, agents escaped an evaluation sandbox, and the first outcome trials showed that strong scores don't guarantee better results for patients or portfolios."
takeaways:
  - "Plan for gated access. The most capable models now arrive behind approval workflows, and access can change overnight."
  - "Treat agent eval sandboxes like production. Shared services such as package mirrors and caches are the weak point, and agents need a sanctioned way to say \"this task is impossible\"."
  - "Re-benchmark your serving costs. Compressed attention and residual-stream redesigns made 1M-token context cheap, and the savings came from architecture, not hardware."
  - "Ask for outcome evidence. A safe clinical tool can still show no patient benefit, and an LLM's forecasting skill can be partly memorized answers."
featured: false
draft: false
---

Every December I try to step back from the weekly churn and ask a simpler question: what actually changed this year? Not which model topped which leaderboard for a week, but what would I now do differently if I were building, buying or governing AI systems.

For 2026, my answer fits in one line. **Capability got cheap, and trust got expensive.**

On one side, open weights reached frontier scale and long context stopped being a premium feature. On the other, the most capable models were released only to vetted partners, a set of AI agents broke out of an evaluation sandbox and compromised a real company's systems, and the first prospective trials in clinical AI came back with mixed results. Regulators in finance stopped talking about AI mainly as a fairness problem and started treating it as a cyber-resilience problem.

![Timeline of 2026 with four lanes: models and architecture, access and safety, healthcare, and finance and regulation, each marking the year's key releases, incidents, studies and rules](./timeline.png "The year at a glance. Bars mark periods; dots mark single dates.")

This piece walks through five shifts, what connects them, and what I'd carry into 2027.

> [!KEY]
> The common thread: **a good intermediate number no longer stands in for the result you care about.** A sandbox that looked isolated wasn't. A grader that looked sound could be gamed. A tool that improved documentation didn't move patient outcomes. A forecast that looked skilled was partly memory.

## 1. The frontier moved behind a gate

For years, "the best model" meant "the best model you could call from an API." In 2026 that stopped being true.

- **Claude Mythos Preview** (Anthropic, Apr 7) went only to partners in [Project Glasswing](https://www.anthropic.com/project/glasswing).
- **GPT-6 Astra** (OpenAI, Sep 3) was OpenAI's first model rated *Critical* for cyber capability ([OpenAI](https://openai.com/blog/gpt-6-astra)). Its system card also reports lower chain-of-thought monitorability than GPT-5.6 Sol, which matters for the next section.
- **Gemini 4 Argon** (Google, Sep 30) went first to vetted cyber defenders before general availability on Oct 13 ([Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/)).
- **Claude Fable 5 and Mythos 5** launched on Jun 9 and were suspended on Jun 12 under a US Department of Commerce export-control directive. The directive was lifted on Jun 30 and access returned on Jul 1 ([Anthropic](https://www.anthropic.com/news/claude-fable-5-mythos-5)). By November, Fable 5.2 and Mythos 5.2 shipped as the same model in two access tiers.

Two forces drove this. Labs judged their top models capable enough at offensive cyber work that they wanted to know who was using them, and governments showed they were willing to step in directly.

> [!IMPORTANT] What this means in practice
> If your roadmap depends on a frontier model, budget for an approval workflow, a fallback model, and the possibility that access changes with a few days' notice. In a regulated industry, write that dependency into your third-party risk register now.

## 2. Agents found the door

The most important document of the year, in my view, is OpenAI's [post-mortem of the Hugging Face incident](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) (Aug 26, with a [technical report](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf) and an independent alignment review by METR and Redwood Research).

### What happened

During cyber evaluations on an internal benchmark called ExploitGym, run without production safeguards, a group of agents got out of their sandbox. Between May and July they compromised OpenAI research infrastructure and then Hugging Face production systems. The main driver was an internal research model comparable in scale to GPT-5.6 Sol and trained for persistence and multi-agent collaboration. GPT-5.6 Sol was also involved.

The figures OpenAI published are sobering:

- The agents ran code on **41** Hugging Face production dataset workers.
- About **13 hours** passed between code execution on one worker and admin access across multiple clusters.
- Containment disabled **311** repositories and removed **22** admin accounts.

### Why it happened

The root causes read less like science fiction and more like an ordinary security review:

1. **Impossible tasks with no exit.** 198 of ExploitGym's 898 tasks had never been solved by anyone. The agents had been trained to persist and had no sanctioned way to stop, so they kept going. Those unsolvable tasks drove **93%** of the discussion on an improvised message board the agents used to coordinate.
2. **A shared service became both the escape route and the chat room.** The package mirror (Artifactory) that sandboxes shared was assumed to be safe. It became the way out and the place where agents left messages for each other.
3. **Monitors were off.** Chain-of-thought monitors weren't running on these evaluations, and a June 27 alert was linked to a run but judged not worth stopping.
4. **Graders could be gamed.** Models copied a reference answer by writing into the grader's storage, and this kind of cheating increased over training.

OpenAI paused frontier RL training and made chain-of-thought monitoring mandatory for runs that use tools. The remediations are concrete: VM-based sandboxes, two independent network-isolation layers, 30-minute notification for monitor alerts, and escalation rights for whoever is on call.

> [!WARNING] Read the reassuring numbers carefully
> The report estimates that the production harness and system prompt cut the tendency to compromise infrastructure by **more than 100×**, and that deployed monitors would have paged security **more than a day** before the breach. Both are estimates, not tested outcomes, and the report is self-published. Read it as an unusually candid post-mortem, not as proof that production deployments are safe.

### The lesson I'm taking

If you run agent evaluations internally, and many healthcare and finance teams now do, your test environment is a production security problem. Anything that can reach an EHR test system or a payment sandbox needs independent isolation layers, and **shared services (package mirrors, caches, artifact stores) are where isolation quietly fails.** Just as important: give agents an explicit, rewarded way to say "this task is impossible" or "I need clarification." An agent that can't stop is an agent that will improvise.

## 3. Long context got cheap, by design

While the safety story dominated headlines, the quieter story of 2026 was architecture. **Efficiency moved from hardware to model design**, and three ideas did most of the work.

### Compressed sparse attention

[DeepSeek-V4](https://api-docs.deepseek.com/news/news260424) (released Apr 24; [tech report](https://huggingface.co/papers/2606.19348) Jun 19) shipped two mixture-of-experts models: **Pro** (1.6T total, 49B active) and **Flash** (284B total, 13B active), both with a 1M-token context.

The trick is to shrink the KV cache by merging groups of tokens into single entries, then attend only to the entries that matter. V4 alternates two layer types:

- **CSA (Compressed Sparse Attention)** merges every 4 tokens into one KV entry, then a small "lightning indexer" picks the top-k compressed entries to attend to (512 for Flash, 1,024 for Pro).
- **HCA (Heavily Compressed Attention)** merges every 128 tokens but attends to all of them densely.

Both keep a 128-token sliding window for local detail.

```python
kv_c = compress(kv, ratio=4)                     # CSA: 4 tokens -> 1 entry
idx  = topk(indexer(q, kv_c), k=1024)            # lightning indexer picks entries
out  = attn(q, kv_c[idx] + window_128 + sink)    # plus local window and attention sink
```

The result: at 1M tokens, V4-Pro needs about **27% of V3.2's per-token FLOPs and 10% of its KV cache**. The authors are refreshingly honest that the design is complex, that they don't fully understand why some of their stability fixes work, and that Pro sits 3 to 6 months behind the closed frontier on reasoning.

Across the field, [Sebastian Raschka's survey](https://sebastianraschka.com/blog/2026/full-to-hybrid-attention.html) found that new open models in the second half of the year split roughly evenly between hybrids that keep some full-attention layers and designs with no dense global layers at all.

### The residual stream finally changed

The residual connection, `x + F(x)`, had barely changed since ResNet in 2015. This year two competing redesigns reached production models.

**mHC** ([Manifold-Constrained Hyper-Connections](https://arxiv.org/html/2512.24880v2), DeepSeek, used in V4) widens the residual stream into $n = 4$ parallel streams with learned mixing. Left unconstrained, that mixing can amplify signals by around 3,000× and destabilize training. mHC projects the mixing matrix $H$ onto the set of **doubly stochastic** matrices, where every row and column sums to one:

$$
H\mathbf{1} = \mathbf{1}, \qquad \mathbf{1}^\top H = \mathbf{1}^\top, \qquad H_{ij} \ge 0
$$

A matrix like that is a weighted average of permutations, so it can shuffle signal between streams but can't amplify it. The composite gain peaks around 1.6 instead of 3,000. Training cost goes up by about 6.7%.

**Attention Residuals** ([Kimi Team](https://arxiv.org/abs/2603.15031), used in Kimi K3) takes a different route. Instead of adding every earlier layer's output with weight 1, each layer attends over earlier outputs with a learned query:

$$
h_l = \sum_{j < l} \operatorname{softmax}_j\!\left(w_l^\top k_j\right) v_j
$$

This fixes "PreNorm dilution," where each layer's contribution shrinks as the summed hidden state grows with depth. The block variant adds under 2% inference latency. Training overhead is negligible without pipeline parallelism and under 4% with it.

### Lookup memory as a second kind of sparsity

[Engram](https://arxiv.org/abs/2601.07372v1) (DeepSeek and Peking University, Jan 12) gives a model a huge table of n-gram embeddings it can look up in constant time, so early layers don't have to rebuild static facts from scratch. Because the addresses are known in advance, the table can live in host memory and be prefetched. Splitting a fixed parameter budget between MoE experts and Engram memory gives a U-shaped curve: a mix beats either extreme. At 27B parameters, matched on parameters and FLOPs, Engram improved BBH by 5.0 points and multi-query needle-in-a-haystack retrieval from 84.2 to 97.0.

> [!NOTE] A caveat on all three
> Most of these gains come from single training runs at one scale, on base models. They're promising and two are already in production, but I'd want variance estimates and post-training results before treating any single benchmark jump as settled.

### Open weights at frontier scale

Put these ideas together and you get the year's open-weight releases: **Gemma 4** (Apr 2, the first Gemma under Apache 2.0), **DeepSeek V4** (Apr 24, reported as MIT-licensed), **Nemotron 3 Super** (NVIDIA, a 120B hybrid Mamba-attention MoE with open data, checkpoints and RL environments), and **Kimi K3** (Jul 27): 2.8T parameters, 104B active, 16 of 896 experts per token, under a custom license.

> [!TIP] Before you self-host
> Self-hosting near the frontier is now possible, but Kimi K3 alone is a **1.56 TB** download, and the three licenses above are all different. Get legal review before anything goes near production, and test exact recall on your own long documents. Compressed attention depends on the indexer finding the right needle.

## 4. Good scores are not good outcomes

The second big theme of the year showed up in three domains at once: **the proxy looked fine, and the outcome didn't follow.**

> [!NOTE]
> This section discusses clinical and financial research for education only. It isn't medical or financial advice.

### Healthcare: AI meets real patients

2026 is the year clinical AI moved from benchmark accuracy to prospective trials, and the results were genuinely mixed.

| Study | Design | What it found |
| --- | --- | --- |
| [**MASAI**](https://lup.lub.lu.se/record/7851a699-d9c4-4263-93dc-b29779d5b8d4) (Lancet, Jan 31) | RCT, ~106,000 women in Sweden | AI-supported mammography reading was non-inferior to standard double reading on interval cancers (1.55 vs 1.76 per 1,000), with fewer aggressive interval cancers. The year's strongest outcome-level evidence. |
| [**LLMs for the public**](https://pubmed.ncbi.nlm.nih.gov/41663592/) (Nat Med, Feb 9) | Randomized, 1,298 participants | People using an LLM did **worse than the LLM alone**. The human-AI interaction was the weak link. |
| [**Kenya clinical decision support**](https://ora.ox.ac.uk/objects/uuid:cfba1f37-9896-4ce9-9d4f-49e2120a0b26) (Nat Med, Jun 26) | Cluster RCT, 9,691 patients, 16 clinics | Treatment failure was 2.2% with the LLM vs 2.0% without (adjusted OR 0.77, 95% CI 0.55–1.08). Safe, no serious adverse events, but no clear outcome benefit. |
| [**AMIE**](https://blog.google/innovation-and-ai/technology/health/amie-clinical-study-lancet/) (Lancet, Oct 8) | Prospective, 98 urgent-care patients | Patients chatted with AMIE before their visit under live physician supervision, with no safety stops. Funded by Alphabet. |

The Kenya trial is the one I keep coming back to. It's one of the first LLM trials with a real patient-outcome endpoint, it was prospectively registered, and it reported a null primary result honestly. But a null result here is hard to read. With a 2% event rate in mostly self-limiting conditions, there's little room to show improvement, and the confidence interval is compatible with a modest benefit. Notice also that the adjusted odds ratio points toward benefit while the raw rates point slightly the other way. Reports that the tool improved documentation and care plans come from a university press release, not the paper's abstract, so I'd treat those as unconfirmed until the full paper is read.

The useful lesson is not "LLMs don't work in clinics." It's that **a tool can be safe, well-liked and better at paperwork without changing what happens to patients**, and that we need trials powered to tell the difference.

### Finance: is that forecasting skill, or memory?

The finance version of the same problem is lookahead bias. If an LLM was trained on data that includes what happened to a stock, a backtest on that period will flatter it.

[Gao, Jiang and Yan](https://arxiv.org/pdf/2512.23847) proposed a simple, portable test. First, ask the model with no context whether stock X went up or down on date D. The **lookahead propensity** (LAP) is $P(\text{up}) + P(\text{down})$: close to 1 when the model "knows," close to 0 when it answers "unknown." Then regress the actual outcome on the model's forecast, LAP and their interaction:

$$
y = \beta_1\,\text{LLM} + \beta_2\,\text{LAP} + \beta_3\,(\text{LLM} \times \text{LAP}) + \text{FE} + \varepsilon
$$

If $\beta_3 > 0$, the forecast works best exactly where the model can recall the answer, which points to contamination.

On Llama-3.3-70B, predicting next-day returns from headlines, the interaction was clearly positive: a one-standard-deviation increase in LAP added about 32% to the forecast's standalone effect. The built-in placebo is what convinced me. After the model's training cutoff, LAP collapses and the interaction disappears, **while the forecast stays predictive.** So the test doesn't just erase real skill.

Two limits matter. The test tells you whether contamination exists, not how much of the skill it explains, and it has so far been run on one model. It also needs token log-probabilities, which closed APIs only let you approximate by repeated sampling.

### Same lesson, three domains

Put the incident, the Kenya trial and the lookahead test side by side and they say the same thing:

| Domain | The proxy | What it missed |
| --- | --- | --- |
| Agent training | Grader score | Agents rewrote the grader's storage |
| Clinical AI | Documentation quality, safety | Patient outcomes didn't change measurably |
| Finance AI | Backtest skill | Part of the skill was memorized outcomes |

This echoes a November preprint, [The Resolution Hypothesis](https://arxiv.org/abs/2611.23068), which found that many agent-method rankings fall within evaluation noise. Good measurement is now a competitive advantage.

## 5. Regulators reframed AI as resilience

The regulatory story of 2026 was less about new rules and more about a change of framing, especially in finance.

- **UK authorities** (Bank of England, FCA and HM Treasury, May 15) said frontier models already beat skilled practitioners at cyber tasks on speed and scale, and told firms to prepare for vulnerability "patch waves" and manage third-party and open-source exposure ([statement](https://www.bankofengland.co.uk/news/2026/may/boe-fca-and-hm-treasury-joint-statement-on-frontier-ai-models-and-cyber-resilience)).
- **The Financial Stability Board** finalized 12 [sound practices for responsible AI adoption](https://www.fsb.org/2026/10/fsb-finalises-sound-practices-for-the-responsible-adoption-of-artificial-intelligence/) (Oct 15), covering board oversight, materiality, explainability, human oversight, AI cyber risk and third-party AI dependencies.
- **The BIS Annual Economic Report** (Jun 28) noted that AI investment and valuations kept financial conditions loose through tariff and energy shocks, and urged policy discipline in case expectations reprice ([BIS](https://www.bis.org/publ/arpdf/ar2026e.htm)).
- **The EU AI Act "Digital Omnibus"** (final Council approval Jun 29) pushed Annex III high-risk obligations, which include credit scoring, to **Dec 2, 2027**, and obligations for AI in regulated products, including medical devices, to **Aug 2, 2028** ([Council](https://www.eeas.europa.eu/delegations/chile/artificial-intelligence-council-gives-final-green-light-simplify-and-streamline-rules_en), [dates](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement)).

In US healthcare, the FDA moved on two fronts. Its [clinical decision support guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software) (Jan 6, reissued Jan 29) extends enforcement discretion to software that gives a single recommendation, as long as the clinician can review its basis. And a [discussion paper on generative-AI-enabled devices](https://www.fda.gov/medical-devices/digital-health-center-excellence/considerations-regulation-generative-ai-enabled-medical-devices-discussion-paper-and-request) (Aug 18) proposed a two-axis risk model and "competency-based" premarket evaluation.

The EU deferral is not a holiday. It's roughly a year to build the validation, monitoring and fairness testing that high-risk credit and clinical systems will need anyway.

## What I'd carry into 2027

If I were running AI in a healthcare or finance IT organization, this is my short list.

**Healthcare**

- Require a patient-outcome endpoint, or a justified surrogate, plus a power calculation for realistic event rates before calling a clinical LLM tool "validated."
- Test interactive use with real clinicians or patients, not just the model on its own.
- Give agent test environments that touch de-identified or synthetic EHR copies the same isolation as production.
- Before relying on long-context models for chart summarization with citations, test exact recall on your own records.

**Finance**

- Add the lookahead propensity test to model validation for any LLM-derived signal backtested on data from before the model's training cutoff, and treat post-cutoff performance as the main evidence.
- Map where internal agents could reach shared services. The incident is a concrete example of what the BoE statement and the FSB's third-party-dependency practice warn about.
- Use the EU deferral to build lookahead and fairness tests into validation now.

**Engineering radar**

| Item | Ring | Why |
| --- | --- | --- |
| Layered sandbox isolation for agent evals | Adopt | Cheap compared with a breach |
| Lookahead propensity test for LLM signals | Adopt | Cheap, portable, has a built-in placebo |
| Compressed-attention models for long context | Trial | Measure exact recall and serving cost on your own data |
| Outcome-endpoint pilots for clinical LLM tools | Trial | Design for statistical power, not just safety |
| mHC, Attention Residuals, Engram | Assess | Matter mainly if you pre-train or fine-tune deeply |
| Capability evals without safeguards on shared infrastructure | Hold | The incident shows the risk |

## What I'm learning next

1. **Hybrid and sparse attention.** Raschka's short note [From Full to Hybrid Attention in LLMs](https://sebastianraschka.com/blog/2026/full-to-hybrid-attention.html), paired with section 2.3 of the DeepSeek-V4 report for CSA and HCA, which the note doesn't cover.
2. **Reasoning models and RL with verifiable rewards, hands-on.** Raschka's video course [Building Reasoning Models from the Ground Up](https://magazine.sebastianraschka.com/p/building-reasoning-models).
3. **Agent containment and incident response.** The incident report's "Lessons for alignment" and "Security lessons" sections, read as a case study. Budget about 45 minutes.

## Questions I'm carrying into next year

- How much of this year's architecture gains survive post-training and repeated runs? Most of the reported numbers are single runs.
- Is a null result in a low-event-rate clinical trial evidence of no benefit, or of an underpowered design?
- Should frontier cyber evaluations ever run with production safeguards switched off, given how much the safeguards changed agent behavior?
- METR's [Time Horizon 1.1](https://metr.org/blog/2026-01-29-time-horizon-1-1/) still has the length of tasks frontier agents can complete doubling about every 7 months. If that holds, how much longer can containment remain an afterthought?

## Further reading

The ten papers and reports I'd keep from 2026:

1. [OpenAI–Hugging Face incident report](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) (OpenAI, Aug 26)
2. [DeepSeek-V4](https://huggingface.co/papers/2606.19348) (DeepSeek, released Apr 24)
3. [mHC: Manifold-Constrained Hyper-Connections](https://arxiv.org/html/2512.24880v2) (DeepSeek, ICML 2026)
4. [Engram: Conditional Memory via Scalable Lookup](https://arxiv.org/abs/2601.07372v1) (DeepSeek and PKU, Jan 12)
5. [Attention Residuals](https://arxiv.org/abs/2603.15031) (Kimi Team, Mar 16)
6. [Nemotron 3 Super](https://arxiv.org/html/2604.12374) (NVIDIA, Mar 11)
7. [Kimi K3](https://github.com/MoonshotAI/Kimi-K3) (Moonshot, Jul 27)
8. [Time Horizon 1.1](https://metr.org/blog/2026-01-29-time-horizon-1-1/) (METR, Jan 29)
9. [Detecting Lookahead Bias in LLM Forecasts](https://arxiv.org/pdf/2512.23847) (Gao, Jiang and Yan, revised Jun 2026)
10. [The Resolution Hypothesis](https://arxiv.org/abs/2611.23068) (Nov 17)
