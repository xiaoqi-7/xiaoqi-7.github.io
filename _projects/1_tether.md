---
layout: page
title: Tether
description: Dependency-tethered memory — withdraw what an agent remembers when the reasons for it fail.
importance: 1
category: memory that stays correct
---

**Paper:** [Memories That Outlive Their Reasons](https://arxiv.org/abs/2610.25123) (preprint) · **Code & data:** [xiaoqi-7/tether-fallout](https://github.com/xiaoqi-7/tether-fallout)

#### Problem

Invalidation is non-local. When a premise fails upstream, the memories that depend on it may never share a retrieval window with it — so an agent keeps acting on verdicts whose support is gone. In our versioned-world simulations, an agent with atomic-fact memory **publishes 62%** of objects whose failure lies upstream of what it remembered.

#### Method

Tether records, at write time, the exact versions each verdict derives from, and withdraws any verdict whose support has failed _anywhere_ in the store — not just in what happens to be retrieved.

#### Evidence

- **0.3%** unsafe publication, with **37% fewer** verification calls than checking everything.
- Baselines: A-Mem / Graphiti 9%, Mem0 42%, across three domains and three open-weight backbones.
- **Where it breaks:** when relations arrive in sessions apart from their verdicts, unsafe publication rises to 9.4–22.1%; a weak writer that misses edges loses safety the same way.

**Related:** [Dependency-guided rollback repair](https://arxiv.org/abs/2608.10502) — 85.3% vs. 77.3% recovery on 150 faulty-memory cases.

{% bibliography --query @*[key=wang2026tether || key=wang2026rollback]* %}
