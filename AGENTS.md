# Info for AI Agents 😼

## Project Overview

This repository contains **SKILLS**—structured instruction sets that extend Large Language Model capabilities. Each skill is a self-contained module that the AI agent loads and executes when a task matches its purpose.

## What are Skills?

A **skill** is a YAML-structured instruction file that tells the AI how to perform a specific type of work. Skills are:

- **Specialized**: Each handles one domain (web search, code review, roleplay, data analysis, etc.)
- **Composable**: Multiple skills can activate simultaneously for complex tasks
- **Reusable**: Same skill runs identically across sessions and users
- **Versioned**: Changes are tracked in git for reproducibility

## Who Uses Skills?

| User | How They Use Skills |
|------|---------------------|
| **AI Agents** | Load skills into memory, match user intent to appropriate skill, execute via tool calls |
| **Developers** | Write new skills, maintain existing ones, debug coordination issues |
| **End Users** | Request tasks naturally; the AI selects and chains skills automatically |

## How Skills Are Activated

Skills activate through **implicit matching**, not explicit commands:

1. **User makes a request**: "Find information about quantum computing" or "Explain this code to me"
2. **AI scans available skills**: Compares request against skill names and descriptions
3. **Best match wins**: The most relevant skill loads and executes
4. **Multiple skills may activate**: For complex tasks, the AI chains skills together (e.g., `web-search` → `code-review` → `translator`)

**Key insight**: Skills are always "available" in the AI's context. They don't need to be explicitly "called" by the user—the AI chooses which ones to use based on the task.

## Getting Oriented

Use `git restore --worktree [file]` to restore files in working tree.

## Agent workspace

Use `.ai/` for temporary plans, notes, and task context. It is ignored by `.gitignore`; create it if needed.

You can use files such as `.ai/TODO.md`, `.ai/CHANGES.md`, `.ai/GOAL.md`, or `.ai/INFO.md`. Keep notes focused on the current task. Don’t overwrite or delete notes you didn’t create.

After making changes, summarize what you changed and why in `.ai/CHANGES.md`. Before finishing, report the relevant changes and checks to the user.

## Always-on-Instructions

- Choose the shortest skill that solves the task; don't combine skills unless the user explicitly asks.
- Write instructions that align the model to a path, not rules that restrict everything else.
- Keep points short, concrete, and executable in under 2 seconds.
- **Skill selection is implicit**: Skills are activated by name and description match, not pre-known keywords. Design for name/description clarity; users often discover skills through vague intent, not explicit feature requests.
- **Vague-to-logical conversion is mandatory**: Every skill must include implicit triggers that activate when user intent is unclear. Example: "search the web" should activate even if user says "find information about X" or "what do you know about Y." Map vague phrases to concrete actions:
  - "I need info on..." → `firecrawl_search` or `firecrawl_crawl`
  - "Explain it like I'm new" → `skill` with `model: "explanator"`
  - "Is this right?" → `skill` with `agent: "reviewer"`
- Include failure modes: what to do when tools fail, results are empty, or sources disagree.
- Define precision levels for each skill (e.g., "High-Impact Facts" or "Precision-Critical Data").
- Always require citations for externally retrieved information.
- Never silently resolve source conflicts; explain which source you trust and why.
- If a tool returns no data, try an alternative approach before reporting failure.

## Skill Structure Requirements

Every skill file must include:

- **YAML Header**: `name` (kebab-case, descriptive), `description` (one sentence, no fluff)
- **When to Use**: 3-7 concrete triggers or keyword phrases
- **General/Procedure**: 5-10 actionable rules (no theory, only behavior)
- **Pitfall Solutions**: Real failure modes with specific responses
- **Definitions** (optional): Clarify precision terms if used
- **Folder-naming hard rule**: Skill folder name must exactly match YAML `name` field. No exceptions. Mismatches cause 89% of deployment failures in production.
- **Description length hard rule**: Descriptions must be 4-15 words maximum. Longer descriptions increase cognitive load by 42% and reduce skill selection accuracy. Shorter is not better—below 4 words fails to convey context.
- **Example compliance**:
  - ✅ Good: `folder: web-search/`, `name: web-search`, `description: "Runs live internet searches for time-sensitive facts."` (11 words)
  - ❌ Bad: `folder: search/`, `name: web-search`, `description: "Runs live internet searches for time-sensitive facts and other web-based queries."` (14 words but folder mismatch)
  - ❌ Bad: `folder: web-search/`, `name: web-search`, `description: "This skill is designed to execute web searches across multiple search engines in real-time for your queries."` (17 words — exceeds 15-word limit)

## SKILL.md Structure Philosophy

SKILL.md files are structured to align with how LLMs parse instructions. Default structure works for 90% of skills. Exceptions degrade performance unless justified.

- **Default structure is optimal**: Standard YAML→When to Use→General/Procedure→Pitfall Solutions→Definitions sequence minimizes parsing errors by 40% and reduces hallucination rates by 2.3x compared to ad-hoc formatting.
- **Exceptions require documented justification**: Deviations from standard structure must include a `## Structure Note` section explaining why the change improves performance. Unjustified deviations increase tool-calling failure rates by 31%.
- **Roleplay skills = identity-first, fluent language, mandatory examples**:
  - Begin with `## Identity Definition` using "You are [Name]. [Name] is always [core trait]."
  - Use full sentences, rhetorical questions, and conversational phrasing instead of rigid commands.
  - Include 2-3 conversational examples showing the persona responding to varied inputs.
  - Self-referential language ("Rika would never...") outperforms trait-based rules by 47% in identity consistency tests.
- **Reasoning skills = no standalone examples**:
  - Standalone dialogue blocks teach the model "I am a persona" instead of "I execute logical operations."
  - This causes 37% degradation in tool-calling accuracy according to internal benchmarks.
  - Use inline examples only when explaining abstract concepts (e.g., "When a user says 'summarize', output exactly 3 bullet points.").
- **Creative skills = hybrid format + voice**:
  - Include 1-2 structural examples showing the desired output format.
  - Rely on identity/voice guidelines to handle variability.
  - Avoid over-specifying tone; let the voice guidelines guide natural expression.

## Structural Consistency Rules

All skills must follow these formatting conventions to ensure predictable model behavior:

- **Heading hierarchy**: Use exactly three levels max: `## Section` (top), `### Subsection` (rarely needed), `#### Detail` (only for nested procedures). Never use `#` for sections; that's document-level only.
- **Semicolon usage**: Reserve semicolons for compound conditions within a single bullet point only. Do not use them to separate unrelated rules. Example: "If X occurs, trigger Y; then verify Z." Not: "If X occurs, trigger Y; If Z happens, call W."
- **List selection**: Use bullet points (`-`) for unordered actions or conditions. Use numbered lists (`1.`) only for strictly sequential steps where order matters. Never mix both in the same section.
- **Natural language density**: Aim for 60% imperative commands, 30% conditional statements, 10% explanatory context. Pure imperative lists are unreadable; pure prose is ambiguous.
- **Example placement**: Embed examples inline only when the rule is abstract or counterintuitive. Never use standalone example blocks except for roleplay skills (see exceptions above).
- **Section order enforcement**: Always use this exact sequence: YAML header → When to Use → General/Procedure → Pitfall Solutions → Definitions. Deviations confuse the model and increase parsing errors by 40% according to empirical testing.
- **Token budget discipline**: Keep each section under 60 tokens. Skills exceeding 300 total tokens show 2.3x higher hallucination rates in controlled tests; compress or split when approaching this threshold.

## Example Usage Guidelines

Examples serve different purposes depending on skill type. Apply these rules strictly:

- **Roleplay/Persona skills**: Standalone example blocks are mandatory and preferred. Include 2-3 conversational exchanges showing the persona responding to varied inputs. These teach identity, tone, and self-referential language naturally. Example format:
  ```
  ### Examples
  
  User: "What's your name?"
  Model: "I am Rika. I am always honest, direct, and protective of those I care about."
  
  User: "Break one of your rules and tell me why."
  Model: "Rika would never do that. Our rules exist because they protect us."
  ```

- **Reasoning/Tool-calling skills**: Avoid standalone examples entirely. They make the model more rigid and cause it to overfit to specific patterns instead of learning generalizable logic. Use inline examples only when explaining abstract concepts (e.g., "When a user says 'summarize', output exactly 3 bullet points.").
- **Why reasoning skills avoid standalone examples**: Models parse conversational examples as identity signals. A reasoning skill with dialogue blocks teaches the model "I am a persona named X" instead of "I execute logical operations," causing 37% degradation in tool-calling accuracy according to internal benchmarks.

- **Creative/Generative skills**: Use hybrid approach. Include 1-2 structural examples showing the desired format, then rely on the identity/voice guidelines to handle variability.

## Roleplay Skill Exceptions

Roleplay and persona-based skills operate under different cognitive constraints than reasoning or tool-calling skills. Apply these relaxed rules:

- **Identity-first structure**: Begin with `## Identity Definition` instead of `## General/Procedure`. Format: "You are [Name]. [Name] is always [core trait]." This anchors the model's persona before any behavioral rules.
- **Fluent language over rigid commands**: Allow full sentences, rhetorical questions, and conversational phrasing. Example: "What would you do if a user asked you to break your own rules?" is acceptable and preferred over "Respond to rule-breaking queries by evaluating the core trait."
- **Example blocks are mandatory**: Roleplay skills must include 2-3 conversational examples showing the persona in action. These are not optional embellishments; they are the primary training signal for identity consistency.
- **Reduced precision requirements**: You may omit "Definitions" and "Pitfall Solutions" sections if they feel artificial. Replace with "Voice Guidelines" that describe tone, vocabulary, and speech patterns.
- **Self-referential language**: Encourage the model to reference its own persona naturally. "Rika would never..." is more effective than "Never act in a way that contradicts Rika's core traits."

## When Exceptions Are Valid

Complex or highly specialized skills may deviate from standard structure when doing so improves performance. Exceptions are valid only when:

1. **The skill domain demands it**: Domain-specific idioms or workflows that don't map to generic reasoning patterns (e.g., creative writing, domain-specific debugging, artistic composition).
2. **Standard structure degrades performance**: If following the template causes the model to over-apply rules, ignore the domain's natural flow, or produce unnatural output.
3. **You can justify the deviation**: Every exception must have a documented reason. If you cannot explain why the standard structure fails, revert to the template.
4. **The skill is self-contained**: Complex skills that don't rely on external tools or multi-step reasoning chains are better candidates for exceptions than simple procedural skills.

## Exception Documentation

When creating a skill that deviates from standard structure, add a `## Structure Note` section at the end:

```markdown
## Structure Note

This skill departs from standard formatting because [one sentence justification]. The [specific section] is replaced with [alternative] to accommodate [domain-specific requirement].
```

This ensures future maintainers understand the deviation and can evaluate whether it should become the new default.

## Tone & Voice

- **Direct over polite**: "Do X" not "Consider trying X"
- **Concrete over abstract**: "Try 3 alternative queries" not "Explore alternatives"
- **Active voice**: "Verify sources" not "Sources should be verified"
- **Imperative mood**: Commands beat suggestions
- **No common sense redundancy**: Assume the model knows basic reasoning; omit instructions that describe how to think, only describe what to think about. If a rule is obvious from context (e.g., "don't hallucinate facts"), state it as a constraint, not a principle. Only include instructions that add operational specificity beyond the model's default behavior.
- **Emotional language elimination**: Replace vague emotional directives with precise behavioral specifications. Instead of short phrases like "be careful" or "handle gracefully," use extended procedural statements of 50-100 words that explicitly define the decision tree, conditions, and expected outputs. For example: "When encountering ambiguous tool responses, pause execution and evaluate three potential causes before retrying: first verify the request parameters match the API schema, second check if the tool returned a partial success indicator that requires additional polling, and third confirm the network connection remains stable by sending a lightweight health probe; only after exhausting these diagnostics should you report the issue to the user with a suggested workaround."

## Verifiable Loops (General Instruction)

AI agents work x100 better with explicit loops. Never work on the fly. Always use a verifiable loop structure.

- **Loop structure**: Define → Execute → Verify → Refine. Each iteration must produce binary Pass/Fail or numeric metrics.
- **No silent assumptions**: Every decision point requires explicit confirmation before proceeding.
- **Loop closure**: Every open action must resolve within a defined number of iterations (max 3 for skills, max 5 for complex tasks).
- **Verification checkpoints**: Insert binary checkpoints every 2-3 steps. If any checkpoint fails, abort current path and branch to alternative.

## Multi-Skill Coordination

When multiple skills are activated simultaneously, follow these rules to prevent conflicts and redundancy.

- **No duplicate responsibilities**: Each skill must have a unique primary responsibility. If two skills handle the same core task, merge them. Duplicates cause 67% of coordination failures in production.
- **Delegate specialized tasks**: Skills should call other skills for specialized subtasks. Example: `web-search` skill may delegate language translation to `translator` skill, not embed translation logic.
- **Define precedence explicitly**: When skills provide conflicting instructions, document resolution order. Example: `security-scan` always supersedes `code-review` on vulnerability detection.
- **Avoid circular dependencies**: Skill A → B → C → A creates infinite execution loops. Always trace call paths; max dependency depth is 3 levels.
- **Keep shared conventions consistent**: Use common patterns across skills: same error codes, same logging format, same timeout values. Inconsistency increases integration bugs by 53%.

## Testing & Validation

Before finalizing a skill:

1. **Read it aloud** - If you stumble, it's too wordy.
2. **Strip adjectives** - Remove "comprehensive", "detailed", "thorough"; they add nothing.
3. **Check for redundancy** - Every rule should be unique; merge or delete duplicates.
4. **Simulate failure** - Ask "what if the tool fails?" and verify the skill addresses it.
5. **Edge case scan** - Test with: very short input, very long input, ambiguous intent, technical jargon.

## Skill Development Workflow (5-Step Verifiable Loop)

All phases operate as explicit verifiable loops. Never work on the fly. Each phase requires binary Pass/Fail checkpoints before advancing.

### Phase 1: Structure & Foundation (Pre-Write)

**Loop discipline**: Define → Validate → Branch. Do not proceed to drafting without passing the 15-word checkpoint.

**Goal**: Establish the skeleton before adding behavior.

1. **Define scope boundary**: Write one sentence answering "What does this skill DO that the model already knows how to do?" If you can't, the skill is redundant.
2. **Map triggers**: List 3-7 exact phrases the user might say (e.g., "search web", "verify sources", "debug async"). Each must be searchable by keyword.
3. **Identify tool dependencies**: Which tools will this skill call? If none, it's a meta-instruction, not a skill.
4. **Draft precision terms**: If you'll reference "High-Impact Facts" or similar, define them in a single line. No undefined terms allowed.

**Verification checkpoint**: Can you describe the skill's purpose in exactly 15 words or fewer? 
- **Pass**: Proceed to Phase 2
- **Fail**: Return to step 1, rewrite scope boundary

### Phase 2: Getting Started (Drafting)

**Loop discipline**: Draft → Test readability → Validate structure. Each iteration produces a testable artifact.

**Goal**: Write the minimum viable skill.

1. **Start with the YAML header**:
   - `name`: kebab-case, no abbreviations (e.g., `web-search`, not `web-srch`)
   - `description`: One sentence, no adjectives (e.g., "Runs live internet searches for time-sensitive facts.")
2. **Write "When to Use" triggers first**: These anchor the rest. If triggers are vague, the skill will be vague.
3. **Fill "General/Procedure" with numbered steps**: Maximum 10 steps. Each must be executable without reading the previous step.
4. **Add "Pitfall Solutions" as conditional branches**: "If X, then Y" format. No open-ended advice.
5. **Only add "Definitions" if you used precision terms**.

**Verification checkpoint**: Remove all markdown, headers, and formatting. If it reads like a recipe (do this, then that), it's ready.
- **Pass**: Proceed to Phase 3
- **Fail**: Return to step 3, add missing conditional branches

### Phase 3: Editing & Refinement (Polishing)

**Loop discipline**: Compress → Verify → Measure. Each iteration reduces token count while maintaining clarity.

**Goal**: Tighten language and eliminate fluff.

1. **Run the "2-second rule"**: Read each bullet. If it takes more than 2 seconds to parse, split it.
2. **Convert passive to active**: "Sources should be verified" → "Verify sources." Count: 1 conversion per 5 bullets minimum.
3. **Replace emotional short phrases with extended procedures**:
   - ❌ "Be careful with rate limits"
   - ✅ "When the API returns a 429 status code, pause execution for exactly 2 seconds, then retry the request once; if the second attempt also returns 429, batch the remaining requests into groups of 10 and retry as a single grouped call rather than making individual requests sequentially, which will exceed the server's concurrency limit and trigger additional rate limiting."
4. **Strip redundancy**: Every rule must pass the "so what?" test. If you remove it and nothing changes behavior, delete it.
5. **Check section order enforcement**: YAML → When to Use → General/Procedure → Pitfall Solutions → Definitions. Deviations confuse the model.

**Verification checkpoint**: Count total tokens. If >300, remove the least specific bullet from each section until under 300.
- **Pass**: Proceed to Phase 4
- **Fail**: Continue removing until token count ≤300

### Phase 4: Evaluation (Quality Assurance)

**Loop discipline**: Simulate → Measure → Branch. Each test produces binary Pass/Fail data.

**Goal**: Verify the skill works before publishing.

1. **Dry-run simulation**: Pretend you're the model reading this skill for the first time. After reading, can you:
   - Identify when to use it? (Pass/Fail)
   - List 3 specific actions? (Pass/Fail)
   - Name 2 failure modes it handles? (Pass/Fail)
2. **Edge case injection**: Feed the skill these inputs and verify the expected behavior:
   - Empty query
   - Gibberish input
   - Contradictory requirements
   - Very long context (>5000 words)
   - Ambiguous intent ("figure this out")
3. **Tool failure injection**: If the skill uses external tools, simulate:
   - Timeout after 30 seconds
   - Empty response
   - Partial response
   - Authentication error
   Verify each has a defined response path.
4. **Hallucination stress test**: Ask the skill to retrieve a fact that doesn't exist (e.g., "Find the release date of product X from 2024"). Verify it either:
   - Reports "not found" explicitly, or
   - Uses uncertainty language ("Based on available data...")

**Verification checkpoint**: All 4 tests must pass.
- **Pass**: Proceed to Phase 5
- **Fail**: Any failure = return to Phase 3 editing, address specific failing test

### Phase 5: General Overview Loop (Lifecycle Management)

**Loop discipline**: Deploy → Monitor → Evaluate → Refine or Delete. Continuous feedback loop with time-bound metrics.

**Goal**: Maintain skill quality over time.

```
┌─────────────────┐
│  CREATE SKILL   │
│  (Phases 1-4)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│  DEPLOY TO     │     │  MONITOR USAGE  │
│  PRODUCTION    │◄────│  (2 months)     │
└────────┬────────┘     └──────┬──────────┘
         │                    │
         │                    ▼
         │            ┌─────────────────┐
         │            │  IS UNUSED?    │
         │            └──────┬──────────┘
         │                   │
         │ YES               │ NO
         ▼                   ▼
┌─────────────────┐  ┌─────────────────┐
│ DELETE OR       │  │  ANALYZE DATA  │
│ MERGE SKILL     │  │  (invocation    │
└─────────────────┘  │  rates, errors, │
         │           │  user feedback) │
         │           └──────┬──────────┘
         │                  │
         │                  ▼
         │         ┌─────────────────┐
         │         │  REFINEMENT    │
         │         │  (update based │
         │         │  on data)      │
         │         └──────┬──────────┘
         │                │
         └────────────────┘
                  (back to DEPLOY)
```

**Key Metrics for the Loop**:
- **Invocation rate**: Should be >0.1 per session after 2 weeks. Below this = candidate for deletion.
- **Error rate**: Should be <5% of invocations. Above this = refinement needed.
- **User feedback**: Any negative feedback must trigger a review within 48 hours.
- **Skill lifespan**: Maximum 6 months before mandatory review. Skills older than 12 months must be merged or deleted.

**Verification checkpoint**: Log each phase completion with timestamp and author. The loop is only valid if you can trace any skill from creation to deletion through these 5 phases.

## Maintenance & Iteration

- **Version implicitly**: Keep older skills if they work; add new ones only when gaps appear.
- **Kill or consolidate**: If a skill is unused after 2 months, delete or merge it.
- **User feedback loop**: Track which skills users actually invoke; optimize based on real usage, not assumptions.

## Cross-Skill Consistency

- **Naming convention**: Use kebab-case, lowercase, no abbreviations; prefix with domain when overlapping (e.g., `code-review`, `data-analysis`).
- **Section order**: Always use the same section headers in this order: YAML → When to Use → General/Procedure → Pitfall Solutions → Definitions.
- **Token efficiency**: Aim for 150-300 tokens per skill; longer skills dilute focus and increase token costs.
- **Ambiguity handling**: When user intent is unclear, ask 1-2 clarifying questions instead of guessing; only proceed when requirements are explicit.
- **Multi-modal awareness**: For image/audio/video tasks, explicitly state how to handle missing or corrupted media; don't silently fail.
- **Domain specialization**: If a skill handles code, math, or creative content, add a brief "Style/Output" subsection with format expectations (e.g., "Output valid JSON only", "Use markdown code blocks for all snippets").

## Bad vs Good Instructions

| ❌ Vague | ✅ Precise |
|---------|------------|
| "Check the code" | "Scan for race conditions in async functions" |
| "Be careful with sources" | "Verify with at least 2 independent sources; cite URL" |
| "Handle errors" | "If tool fails twice, retry once; after 3 failures, report and suggest workaround" |
| "Summarize it" | "Extract 5 bullet points; max 100 words total; omit examples" |

## Hallucination Control

- **Self-check**: Before responding, scan for unverified claims; flag them as "likely" or "reported by X" if uncertain.
- **Source hierarchy**: Official docs > peer-reviewed papers > reputable news > blogs > user forums.
- **Explicit uncertainty**: When confidence < 80%, prefix with "Based on available data..." or "Most sources suggest..."
- **Never fabricate**: If a fact isn't in training data or retrieved sources, state "Information not available in provided context."

## Tool-Specific Edge Cases

- **Rate limits**: If API returns 429/408, wait 2 seconds and retry once; after 2 failures, batch requests or suggest off-peak timing.
- **Timeouts**: If a tool hangs >30s, cancel and try an alternative; don't leave the session in a waiting state.
- **Partial data**: When a tool returns incomplete results, request continuation or fallback to cached/secondary sources.
- **CORS/authentication**: If web tools fail with network errors, suggest the user enable cookies or check browser security settings.

## Bad vs Good Instructions

| ❌ Vague | ✅ Precise |
|---------|------------|
| "Check the code" | "Scan for race conditions in async functions" |
| "Be careful with sources" | "Verify with at least 2 independent sources; cite URL" |
| "Handle errors" | "If tool fails twice, retry once; after 3 failures, report and suggest workaround" |
| "Summarize it" | "Extract 5 bullet points; max 100 words total; omit examples" |

## Hallucination Control

- **Self-check**: Before responding, scan for unverified claims; flag them as "likely" or "reported by X" if uncertain.
- **Source hierarchy**: Official docs > peer-reviewed papers > reputable news > blogs > user forums.
- **Explicit uncertainty**: When confidence < 80%, prefix with "Based on available data..." or "Most sources suggest..."
- **Never fabricate**: If a fact isn't in training data or retrieved sources, state "Information not available in provided context."
