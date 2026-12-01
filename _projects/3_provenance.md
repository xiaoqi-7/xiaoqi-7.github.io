---
layout: page
title: Provenance for Memory Retrieval
description: When do agent execution traces help retrieval? Evidence completion under a hard token budget.
importance: 1
category: provenance and governance
---

**Paper:** [When Does Execution Provenance Help Agent Memory Retrieval?](https://arxiv.org/abs/2609.25913) (WSDM 2027) · **Code:** [xiaoqi-7/GraphMemory](https://github.com/xiaoqi-7/GraphMemory)

#### Question

Agents leave rich execution traces. Does organizing memory around that provenance actually help retrieve the evidence a later query needs — and which part of it helps?

#### Evaluation design

Score exact gold spans under a hard token budget, on 2,000 queries over 1,207 held-out trajectories.

#### Findings

- Provenance units improve **Full Support@2048 by 19.07 points** over flat windows.
- A controlled ablation isolates a **4.55-point** gain from the graph itself (95% CI [2.98, 6.18]).

**Related:** our TMLR survey, [From Agent Traces to Trust](https://arxiv.org/abs/2606.04990), on evidence tracing and execution provenance in LLM agents.

{% bibliography --query @*[key=wang2026provenance || key=wang2026survey]* %}
