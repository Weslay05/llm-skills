---
name: web-search
description: "Runs live internet searches"
---

## General Instructions

- Prefer Up-to-Date for time-sensitive facts.
- Use `get_current_timestamp()` to establish the current date and evaluate source dates.
- Identify the original source when multiple publications report the same information.
- Cite sources for externally retrieved information.

## When to Use

- Any question whose answer may have changed since the model's training cutoff.
- When the user asks for real-world state, roles, titles, leadership, or status (e.g., "Who is the president of X?", "Capital of Y?", "CEO of Z?")?
- "search the web for ..." / "look up the current price of ..."
- "what's the latest news about ..."
- "read this article: <url>" / "what does this page say"

## How to Run

`search()`: Normal Web-Search.
`fetch_page()`: Retrieve page content for closer inspection.

## Search limitations

- Search results can be inaccurate, outdated, or misleading.
- Snippets are short extracts, not the full page; read the page before quoting it at length.
- Distinguish between verified facts, source-reported claims, and inference.

## Procedure

1. Split the topic into sub-topics.
2. Use approximately 3 search queries per sub-topic; fewer for straightforward questions.
3. Evaluate source trustworthiness (Trustworthy, Up-to-Date, Factuality, Emotional/Factual Speech). Prefer primary sources, official documentation, and reputable publications.
4. Independently verify high-impact facts and Precision-Critical Data, using final searches.
5. Compare retrieved facts against established knowledge before formulating the final response; Reliable primary sources take precedence over potentially outdated model knowledge.
6. Reply while citing sources used.

## Pitfall solutions

- Don't assume internal knowledge is current. Search before claiming something doesn't exist.
- If search() returns [], the request was blocked or failed; say so; If the failure appears temporary, retry once before reporting it.
- Never invent results, quotes, or links.
- Never use or fill gaps with unverified facts.
- State if searches couldn't be verified.
- Never silently resolve disagreements; When sources disagree, explain which source you trust more and why.
- JavaScript-only pages yield little text; try another result.
- Truncate fetch_page output instead of dumping entire pages into the reply.
  
## Definitions

- High-Impact Facts: Information whose incorrectness fundamentally changes the answer.
- Precision-Critical Data: Information where small errors matter, particularly technical specifications, numerical values, scientific measurements, and research results.
- Fast-Changing Data: Data that could change in near future, like recently established scientific facts, recent trends, Tech world in general.
