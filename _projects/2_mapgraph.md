---
layout: page
title: MAP-Graph
description: Provenance-aware shared memory for multi-agent workflows, with permission filtering and risk-gated actions.
importance: 2
category: provenance and governance
---

**Paper:** [MAP-Graph](https://arxiv.org/abs/2608.10509) (preprint) · **Code & data:** [xiaoqi-7/MAP-Graph](https://github.com/xiaoqi-7/MAP-Graph)

#### Problem

When agents share memory, summaries can conceal private, poisoned, untrusted, or revoked sources — enabling unauthorized reads or unsafe actions downstream.

#### Method

MAP-Graph is a typed execution graph that excludes permission-ineligible records, reranks memories by semantic similarity and path trust, and gates actions by risk.

#### Evidence

- **94.96%** task success and **72.70%** exact decision accuracy on 2,700 tasks per method across three domains.
- Ablations isolate each component; gains transfer to two further backbones.

{% bibliography --query @*[key=wang2026mapgraph]* %}
