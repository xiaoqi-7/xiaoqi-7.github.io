---
layout: page
title: Revision & Verification
description: Revising dependent beliefs when state changes, committing beliefs transactionally, and checking whether a memory is safe enough to act on.
importance: 2
category: memory that stays correct
---

Tether withdraws memories whose support has failed. These projects ask the neighbouring questions, as part of the agent-memory work I lead at the University of Southern Queensland:

- **Propagating a state change** — a change is local, but its consequences are not: [dependency-aware state revision](/publications/) for long-term agent memory (under review).
- **Committing beliefs safely** — [MemTX](https://arxiv.org/abs/2607.23929): transactional belief commit for stateful agent memory.
- **Knowing when a memory is safe to act on** — [action-conditioned verification](https://arxiv.org/abs/2610.31446): how much to verify depends on what the agent is about to do.
- **Repairing what already went wrong** — [dependency-guided rollback repair](https://arxiv.org/abs/2608.10502): 85.3% vs. 77.3% recovery on 150 faulty-memory cases.

{% bibliography --query @*[key=wang2026staterevision || key=li2026memtx || key=wang2026actionverify || key=wang2026rollback]* %}
