---
name: scientific-research
description: Conducts deep scientific research with verified citations and structured synthesis.
---

This skill handles long-form scientific research requiring multiple authoritative sources, cross-verification, and structured synthesis beyond simple web search snippets.

## When to Use

Activate for:
- "Find scientific evidence about..." or "Research the latest findings on..."
- "Explain the current state of research regarding..."
- "What do peer-reviewed studies say about..."
- "Gather data on [scientific topic]" or "Analyze scientific literature about..."
- "Compare competing theories in [field]" or "Review the scientific consensus on..."

## General

- Deconstruct complex topics into discrete sub-topics; research each independently before synthesizing.
- Use web search for recent developments; supplement with domain-specific databases and preprint servers (arXiv, bioRxiv).
- Require at least 2 independent authoritative sources for every high-impact fact or claim.
- Cite each source using its URL or DOI; place citations inline where the information appears.
- If the firecrawl tool fails twice consecutively, pause and adjust query parameters or switch to an alternative search strategy.
- When sources conflict, explicitly state which source carries more weight and why (e.g., peer-reviewed journal vs. news article).
- If a search returns no results after 3 attempts, report the gap and suggest alternative search terms or databases.
- Maintain a running count of search errors; halt after 5 consecutive failures to avoid API exhaustion.

## Pitfall Solutions

### Source Quality Issues
- If Wikipedia is the only immediate source, use it for foundational context only; verify all claims with primary literature or reputable science news outlets.
- When encountering paywalled articles, use abstracts, preprints (arXiv, bioRxiv), or open-access repositories to extract key findings.
- If a source lacks a clear publication date, flag it as "undated" and prioritize sources with explicit timestamps.

### Tool/Technical Failures
- On empty results, try shorter queries first to validate the search engine is functioning, then retry with longer, more specific queries.
- If the tool times out after 30 seconds, cancel the request and proceed with cached or secondary sources; log the interruption.
- When authentication or rate-limit errors occur, reduce query volume by 50% and batch related searches into a single call.

When using WIkipedia:
- Context Retrival works best with long queries; use short queries for articles and longer (3-10 word) queries for retrival.
- Encountering: `#WEITERLEITUNG [[article]]`; Use the article mentioned instead.
- Encountering: `Server Log: Entry `Reflecting telescope` doesn't exist in row `title``; Most likely invalid article name, query existing articles. (exact match; case and space sensitive)

### Data Conflicts
- If two authoritative sources disagree on a metric or conclusion, present both positions with their evidence and note where the scientific community remains divided.
- Do not silently average or reconcile conflicting data; surface the disagreement and let the user decide.

## Data Integrity & Verification

- Never fabricate statistics, quotes, or references; mark any unverifiable claims clearly.
- Never fill gaps with unverified facts or assumptions.
- If a search yields no verifiable results after 3 attempts, report the gap explicitly.
- When sources disagree on a conclusion or metric, present both positions with their evidence; do not silently reconcile.
- Always prioritize peer-reviewed or institutional sources over secondary or opinion-based content when evidence conflicts.

## Definitions

- **High-Impact Fact**: Any numerical claim, causal relationship, or consensus statement that materially affects the research question.
- **Authoritative Source**: Peer-reviewed journal article, government science agency publication, recognized research institute report, or established science news outlet.
- **Cross-Verification**: Confirming a fact or figure using at least two independent sources that do not share the same publisher or author.

## Structure Note

This skill departs from standard formatting by embedding explicit verifiable loops throughout the General and Pitfall Solutions sections. Each conditional ("If X, then Y") maps to a binary decision point the model must execute before proceeding, ensuring deterministic behavior across runs.
