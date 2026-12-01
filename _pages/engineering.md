---
layout: page
permalink: /engineering/
title: engineering
description: Production and open-source systems work — guardrails, evaluation pipelines, and infrastructure.
nav: true
nav_order: 4
---

### Streaming output guardrails for KAITO RAGEngine

<p class="text-muted">Microsoft · Azure Kubernetes Service (AI workloads) · Nov 2025 – present · <a href="https://github.com/kaito-project/kaito">kaito-project/kaito</a></p>

- Designed and implemented **policy-driven output guardrails** for the open-source KAITO RAGEngine on AKS: ConfigMap policies with atomic hot reload, configurable blocking/redaction, enforcement metrics, and native scanners replacing the llm-guard dependency.
- Built **streaming-safe enforcement** for OpenAI-compatible SSE responses: cross-event holdback, boundary-aware detection, offset-safe redaction, and fail-closed handling for malformed streams.
- Evaluated on **380 prompts across three models** plus isolated scanner benchmarks: all 12 streaming correctness checks passed with zero detected-content leakage, at **8 ms** (blocking) and **52 ms** (redaction + blocking) isolated processing cost on 2K-token outputs.
- Compared output scanners on detection scope, latency, and dependency cost; now building an **Envoy ext_proc** service for gateway-level inspection.

### Evaluation pipeline for an AKS troubleshooting agent

<p class="text-muted">Microsoft · KAITO</p>

- Built the evaluation and deployment pipeline for a Kubernetes domain-expert model behind an LLM-based AKS troubleshooting agent: prediction and scoring code, benchmark data, a GitHub Actions evaluation pipeline, GGUF quantization, and KAITO deployment manifests for a function-calling **Qwen3** model.

### Approval gates for multi-cluster upgrades

<p class="text-muted">Microsoft · Azure Kubernetes Fleet Manager · Feb 2025 – Oct 2025</p>

- Designed and implemented **pre- and post-upgrade approval gates**, enabling approval-controlled multi-cluster upgrades in production; built the APIs, validation, and workflow integration, with end-to-end tests.

### Livestream safety classification

<p class="text-muted">TikTok · Machine Learning Engineer Intern · Oct 2024 – Jan 2025</p>

- Fine-tuned **XLM-R** and **LLaMA** for livestream safety classification; accuracy rose from 68.53% to **85.82%** (child safety) and from 60.63% to **67.43%** (hate speech).

### Scalable graph indexing

<p class="text-muted">UNSW Ph.D. · 2021 – 2025 · <a href="https://github.com/xiaoqi-7/knn">knn</a> · <a href="https://github.com/xiaoqi-7/spc">spc</a></p>

- Implemented compact kNN and shortest-path-counting indexes in **C++**: up to **100×** faster queries and **98%** smaller indexes (PVLDB), and a **52×** speedup with 60-thread parallel construction on billion-scale graphs (ICDE).

---

**Skills.** Python, Go, C++, SQL · PyTorch, LLM fine-tuning, LLM evaluation, benchmark design, RAG, streaming guardrails, agent memory · Azure, Kubernetes, AKS, Envoy, Linux, CI/CD
