---
layout: about
title: about
permalink: /
subtitle: Research Fellow at <a href='https://www.unisq.edu.au/'>UniSQ</a> · Software Engineer at <a href='https://azure.microsoft.com/en-us/products/kubernetes-service'>Microsoft Azure</a> · Ph.D. <a href='https://www.unsw.edu.au/'>UNSW</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Sydney, Australia</p>
    <p>Open to US relocation</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

I build **reliable, stateful AI agents** — and the evaluations that tell us whether they actually are.

My research asks what it takes for an LLM agent's memory to stay _correct_ over time: memory that is withdrawn when the facts it rests on change, repaired when it turns out to be wrong, shared across agents without leaking what it shouldn't, and traced back to the evidence it came from. I design these methods together with the benchmarks that test them — controlled simulations, strong baselines, ablations, cost accounting, and an honest account of where each method breaks.

Currently I am a **Research Fellow (part-time) at the [University of Southern Queensland](https://www.unisq.edu.au/)**, where I lead a group of 10+ student researchers working on trustworthy, persistent, and proactive LLM agents. Before that I researched execution provenance and evidence tracing at Griffith University.

In industry, I am a **Software Engineer at Microsoft** on Azure Kubernetes Service, where I build streaming output guardrails and LLM evaluation pipelines for the open-source [KAITO](https://github.com/kaito-project/kaito) project. Earlier I built approval-gated multi-cluster upgrades for Azure Kubernetes Fleet Manager, and fine-tuned safety classifiers as an ML engineering intern at TikTok.

I received my Ph.D. in Computer Science and Engineering from **[UNSW Sydney](https://www.unsw.edu.au/)**, advised by [Prof. Wenjie Zhang](https://www.cse.unsw.edu.au/~zhangw/) and [Prof. Xuemin Lin](https://www.cse.unsw.edu.au/~lxue/), working on scalable graph indexing and query processing (ICDE, PVLDB).

**Research directions**

- **Memory that stays correct** — detecting, withdrawing, and repairing what an agent remembers when the facts behind it change: [Tether](https://arxiv.org/abs/2610.25123), [PACMI](https://arxiv.org/abs/2610.05732), [rollback repair](https://arxiv.org/abs/2608.10502), state revision, [action-conditioned verification](https://arxiv.org/abs/2610.31446), [MemTX](https://arxiv.org/abs/2607.23929).
- **Provenance and shared-memory governance** — recording where each memory came from, and using that to decide what may be retrieved, shared, or acted on: [provenance-aware retrieval](https://arxiv.org/abs/2609.25913) (WSDM 2027), [MAP-Graph](https://arxiv.org/abs/2608.10509), an [epistemic-admission benchmark](https://arxiv.org/abs/2609.30813) for shared memory, and surveys on [evidence tracing](https://arxiv.org/abs/2606.04990) (TMLR) and [multi-agent memory](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7432218).
- **Persistent and proactive agents** — agents that acquire the information they will need later and form their own agendas: [active preference acquisition](https://arxiv.org/abs/2610.31107), [CogniFold](https://arxiv.org/abs/2605.13438), proactive agenda formation (ongoing).

**Collaborations:** Sparse LLM inference with Moffett AI and Uploading Inc. (US).

**Academic service:** Reviewer for ACL Rolling Review (Oct 2026 cycle) · WWW 2027 · AAAI 2027 · ICASSP 2027.
