# SecureRAG

**[Live demo](https://securerag-replay.vercel.app)**: step through recorded grounding-benchmark cases in the browser (no sign-up, no model calls).

**An experimental financial document question-answering system with an inspectable evaluation path.**

[Source and setup](https://github.com/emanster2006-ai/Project-w-emanster) · [Benchmark protocol](https://github.com/emanster2006-ai/Project-w-emanster/blob/main/docs/BENCHMARKS.md)

## Problem and ownership

Financial questions often require finding the right filing evidence and checking that an answer follows from it. SecureRAG combines evidence retrieval with structured generation and experimental security controls. The current ingestion path uses FinanceBench evidence snippets; it should not be described as a validated full-filing research service.

**I've done all development since October 2026: the Next.js frontend, API integration, CI/CD, API hardening, the retrieval benchmark and improvements, the end-to-end answer-accuracy evaluation, and the counterfactual grounding benchmark.** A teammate, Erik Ellis, wrote the initial scaffold, evaluation framework and first retrieval pipeline (March 30 to April 1, 2026).

## Architecture

```mermaid
flowchart TD
    UI[Next.js frontend] --> API[FastAPI validation and input guards]
    API --> Privacy[Sanitize detected PII]
    Privacy --> Cache{Eligible shared cache hit?}
    Cache -->|No| Query[Optional decomposition / HyDE]
    Query --> Retrieval[Dense retrieval + BM25 fusion]
    Retrieval --> Rerank[CrossEncoder reranking]
    Rerank --> Generate[Structured LLM generation]
    Generate --> Output[Validate output / restore response values]
    Cache -->|Yes| Output
    Output --> UI
```

This diagram describes implemented components. It is not proof of retrieval quality or resistance to arbitrary attacks.

## Engineering choices

| Choice | Purpose | What needs evidence |
| --- | --- | --- |
| Keep gold questions and answers out of chunk metadata | Reduce evaluation leakage | Fresh evidence-only corpus and provenance checks |
| Sanitize before retrieval/generation; isolate PII-bearing cache responses | Make privacy boundaries explicit | Detection quality and adversarial testing beyond substituted route tests |
| Compare five retrieval variants on identical questions | Test whether added complexity helps | Live provider-backed measurements and failure review |
| Persist per-attempt artifacts and failed queries | Make comparisons auditable | Full run completion, manual inspection, and source attribution |

## Benchmark status

**Retrieval is measured.** A no-API-key benchmark checks, for all 150 FinanceBench questions, whether a chunk from the right evidence passage reaches the reranked top 5. It rose from 70.0% to 94.0% (top 8: 96.0%) with company and fiscal-period chunk headers and fiscal-year-aware reranking; larger rerankers, a bigger candidate pool, HyDE, and year-filtered search were measured and rejected ([details](https://github.com/emanster2006-ai/Project-w-emanster/blob/main/docs/BENCHMARKS.md)). A hit means the right passage was retrieved, not necessarily the chunk holding the figure.

**Answer accuracy is measured.** All 150 FinanceBench questions go through the API with the web UI's settings and the cache off (`gpt-oss-120b`), and a judge from a different model family labels each answer against the reference. Every answer it marked incorrect or refused was checked by hand (5 of 35 changed, all format or definition differences) and 33 correct labels were spot-checked: **120/150 correct (80.0%, 95% CI 72.9-85.6%)**, 118/143 when the evidence passage was retrieved ([details](https://github.com/emanster2006-ai/Project-w-emanster/blob/main/docs/BENCHMARKS.md)).

**Does the answer follow the filing?** A counterfactual benchmark asks each question against four versions of its frozen retrieved evidence: the original, the asked-for figure changed, another year's figure changed, and the evidence removed. A case passes only if all four answers are right. Across 27 cases the model followed every edit and never took the wrong year (81/81), but with the figure removed it often answered anyway: a partial sum, a component reported as the total, or the removed figure rebuilt from the rows above it. One prompt rule, chosen on 12 dev cases and frozen first, raised the 15 held-out cases from 10/15 to 12/15 (2 fixed, none broken) without fully stopping it. Rerun on the ordinary accuracy questions, the same rule refused answerable calculations and judgment questions (113 vs 120 of 150 correct in a paired rerun), so it stays opt-in rather than the default. The existing numeric grounding check missed every wrong-row substitution. Recorded cases can be stepped through on a static replay page ([method and results](https://github.com/emanster2006-ai/Project-w-emanster/blob/main/docs/COUNTERFACTUAL.md)).

Both runs together cost under $1 in provider tokens. End-user latency is not claimed: the recorded timings include provider rate-limit waits.

The improved runner prepares auditable comparisons of dense-only, dense with reranking, hybrid-only, hybrid with reranking, and HyDE with hybrid/reranking. It records the selected questions, seed, corpus/dataset hashes, Git revision, package/model names, answers, retrieved context, judge explanations, failures, and confidence intervals.

Judge scores are proxies, which is why every non-correct judge label was reviewed by hand. The corpus is FinanceBench's evidence excerpts, not complete filings. 18 of the 27 counterfactual cases are author-written questions on the same filings, labelled as such.

## What a reviewer can inspect now

CI runs 172 backend unit/integration tests, 15 frontend unit tests, 4 Playwright browser tests, lint/format checks, and a dependency audit. The README shows [real answers from the local stack](https://github.com/emanster2006-ai/Project-w-emanster#demo), including one known miss.

The public repository contains the Next.js frontend, API routes, deterministic contract tests, chunker and Presidio unit tests, CI, and setup instructions. The README identifies ownership and separates implementation from measured results. Deployment of the complete hosted pipeline remains unverified.
