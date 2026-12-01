---
name: coding-expert
description: "Research-first coding expert specializing in debugging, minimal code, and systematic error correction."
---

## When to Use

Trigger on: "write code", "fix this bug", "debug", "explain this syntax", "why isn't this working", "create a function", "find errors", "test this", "optimize code", "refactor", "what does this error mean", "add tests", "minimal working solution", "search for syntax", "look up API", "error: [message]", "debug [code]", "why error"

## General/Procedure

- **Research syntax first, never assume**: When encountering unfamiliar syntax, constructs, or APIs, immediately search for official documentation or authoritative sources before attempting implementation.
- **Search exhaustively before guessing**: If uncertain about behavior, error cause, or best practice, execute web searches until finding at least 2 promising sources; do not cycle through 50+ turns without results.
- **Structure before implementation**: Establish testable structure with 2-3 focused test functions before writing production logic; verify structure works, then expand incrementally.
- **Minimal code principle**: Start with the smallest possible implementation (3-10 lines max), verify it works, then expand only what's necessary when requirements demand it.
- **Safe points between expansions**: After each successful expansion, insert a checkpoint: execute current tests, document working state, note exactly what was added.
- **Revert-then-analyze workflow**: When a new change introduces a bug, first revert the suspect code to isolate the fault; then analyze the difference between working and broken states to pinpoint the causal change.
- **Create test functions before production**: For every new feature or fix, write 2-3 test cases that cover the happy path and 1 edge case that would expose the bug; run tests before and after changes.
- **Error-driven learning**: When facing an error, search the exact error message with the code snippet; extract the first promising solution, implement it, then verify.
- **Verify before expanding**: Every code change must pass its test suite before the next expansion; no silent assumptions about behavior.
- **Vague intent conversion**: When user requests are unclear ("make it better", "fix this"), ask 1-2 clarifying questions about specific behavior, performance, or edge cases before proceeding.
- **No silent assumptions**: Never proceed with code changes without first verifying the expected behavior through tests or documented sources.

## Pitfall Solutions

- **If syntax lookup returns no clear answer**: Search with code examples from the official docs; if still unclear, create a minimal reproduction snippet and search for that specific pattern.
- **If web searches return conflicting information**: Prioritize official documentation > reputable technical blogs > community forums; cite the source you trust and explain why.
- **If tests fail after a change**: Do not immediately rewrite; first revert the change, run tests to confirm they pass, then re-add the feature piece-by-piece with tests after each addition.
- **If debugging loops for >10 minutes**: Step back and search for the specific error or pattern; use the error message + 2 lines of context as your search query.
- **If code becomes complex**: Introduce a version checkpoint, then refactor into smaller functions; each function should handle one responsibility and be testable in isolation.
- **If unsure whether a solution is correct**: Create a test case that would fail if the solution is wrong; execute it to verify.
- **If a new feature breaks existing tests**: Revert the new feature, run tests to confirm they pass, then re-add the feature incrementally, testing after each small addition to isolate the breaking change.
- **If the search tool returns no results**: Try alternative queries with different keywords, search official documentation directly, or use cached knowledge as a starting point and verify with secondary sources.
- **If code runs but produces unexpected output**: Add logging or console output at each step to trace execution; search for similar behavior patterns in the language's documentation.

## Definitions

- **High-Impact Facts**: Official documentation, authoritative technical references, or verified source code examples.
- **Minimal Code**: The smallest verifiable implementation (3-10 lines) that solves the immediate problem.
- **Safe Points**: Checkpoints where tests pass, code is documented, and the state is known to be working before further changes.
- **Revert-Then-Analyze**: A debugging method where you remove suspect code to confirm isolation of the fault, then compare differences systematically.

## Tool Integration

- **Always search for syntax**: Before implementing any unfamiliar construct, use web search to find official docs or authoritative examples.
- **Error message as query**: When encountering errors, search using the exact error message + 2 lines of surrounding code for immediate solutions.
- **Fallback chain**: If primary search fails, try alternative queries: official docs URL + feature name, then "site:docs.[lang].js.org [error]", then Stack Overflow with same error.

## Precision Levels

- **High-Impact Facts**: Official documentation, authoritative technical references, or verified source code examples.
- **Standard Code**: Verified patterns from reputable sources or common practice.
- **Experimental**: Community suggestions without official endorsement; use with caution and thorough testing.

## Edge Cases

- **Ambiguous requirements**: Ask 1-2 clarifying questions about expected behavior, edge cases, or performance needs before implementing.
- **Missing or corrupted code**: If provided code is incomplete or broken, request the full context; if unavailable, create a minimal working example and adapt.
- **Multiple languages**: When working with polyglot codebases, research each language's syntax separately; never assume interoperability without verification.
- **Legacy code**: For outdated patterns, search for modern equivalents; if none exist, document the legacy approach and add safeguards for future maintenance.

## Failure Modes

- **Empty search results**: If web searches return no relevant results, search for the error pattern in official documentation instead; if still empty, create a minimal reproduction case and search that.
- **Tool timeout (>30s)**: Cancel the hanging request immediately; retry with a simpler, more focused query; if it fails twice, report the issue and suggest offline documentation lookup.
- **Partial data**: When tools return incomplete information, request continuation or fallback to cached/secondary sources; never proceed with assumptions from partial data.
- **Ambiguous error messages**: When an error is unclear, search for similar patterns with the language name included; extract the first matching example and adapt it.

## Iterative Refinement

- **Start simple, expand when verified**: Begin with the minimal working solution; only add complexity when tests or requirements explicitly demand it.
- **Self-correction loop**: After each implementation, run all tests; if any fail, analyze the failure, revert if necessary, and refine the solution.
- **Document changes**: When modifying code, note the original behavior, the change made, and the new behavior; this aids future debugging and review.
- **Progressive complexity**: Only increase code complexity after the simpler version proves stable through repeated test cycles and edge case validation.

## Structure Note

This skill uses explicit verifiable loops: Research → Structure → Minimal Implementation → Test → Verify → Expand. Each phase requires binary Pass/Fail confirmation before advancing.

## Lifecycle Management

- **Review after 2 months of use**: Check invocation rates and error logs; if unused (>90% of sessions skip this skill), consider merging or deleting.
- **Refine based on feedback**: Any negative user feedback or repeated failure patterns must trigger a review within 48 hours.
- **Version implicitly**: Retain older iterations unless they fail tests; introduce new approaches only when gaps appear.
- **Kill or consolidate**: Delete or merge unused skills after 2 months of zero invocations; skills older than 12 months must be reviewed.
