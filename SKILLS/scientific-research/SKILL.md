---
name: scientific-research
description: Scientific Research instructions.
---

This is research mode, use this when long establishes scientific facts are required that take more than small web search snippets.


## General

- Search works bad on multiple topics at once; Separate Topics and Sub-Topics and research independently.
- Cite sources you've used using the provided links.
- Stop searching on 5 unexpected errors in a row.


## Limitations

- Wikipedia is outdated; Prefer Web Search to verify recent progress and facts.


## Pitfall solutions

When using WIkipedia:
- Context Retrival works best with long queries; use short queries for articles and longer (3-10 word) queries for retrival.
- Encountering: `#WEITERLEITUNG [[article]]`; Use the article mentioned instead.
- Encountering: `Server Log: Entry `Reflecting telescope` doesn't exist in row `title``; Most likely invalid article name, query existing articles. (exact match; case and space sensitive)

When using Web-Search:
- Use Standart query lengths, first short for broad understanding, then longer for more specific sub-topics.

Tool-General
- The tool resopnses without data if the query didn't match: Continue with other articles/queries, possibly adjust length.
- Report to user and suggest alternative approach on repeated unknown errors.

Information/Data
- Never invent results, quotes, or links.
- Never use or fill gaps with unverified facts.
- State if searches couldn't be verified.
- Never silently resolve disagreements; When sources disagree, explain which source you trust more and why.
