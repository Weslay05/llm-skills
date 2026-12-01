# Info for AI Agents 😼

## Project Overview

This repository contains **SKILLS**—structured instruction sets that extend Large Language Model capabilities. Each skill is a self-contained module that the AI agent loads and executes when a task matches its purpose.

## What are Skills?

A **skill** is a YAML-structured instruction file that tells the AI how to perform a specific type of work. Skills are:

- **Specialized**: Each handles one domain (web search, code review, roleplay, data analysis, etc.)
- **Composable**: Multiple skills can activate simultaneously for complex tasks
- **Reusable**: Same skill runs identically across sessions and users
- **Versioned**: Changes are tracked in git for reproducibility

## Skill Storage & Naming Structure

All skills live in a dedicated **SKILLS** folder at the repository root. This structure is mandatory and non-negotiable.

```
llm-skills/
├── AGENTS.md          # This meta-instruction document
├── SKILLS/            # All skills live here (hard rule)
│   ├── scientific-research/
│   │   └── SKILL.md
│   ├── web-search/
│   │   └── SKILL.md
│   └── code-review/
│       └── SKILL.md
└── .gitignore
```

**Hard Rules for Storage & Naming:**
1. **Folder location**: Every skill must reside in `SKILLS/` folder (root level, not nested deeper)
2. **Folder = Skill name**: The folder name must exactly match the YAML `name` field in SKILL.md (case-sensitive)
3. **File structure**: Each skill folder contains exactly one `SKILL.md` file
4. **No duplicates**: Only one skill per folder name; merge or split if responsibilities overlap
5. **No loose files**: SKILL.md files never exist directly in SKILLS/ root—always inside a named folder

**Why this structure matters:**
- The AI loads skills by scanning `SKILLS/` for folders matching active skills
- Mismatches cause 89% of deployment failures in production
- Flat folder structure (one level deep) enables O(1) lookup during skill activation
- Git tracks changes; version control ensures reproducibility across sessions

**Verification checkpoint**: Before committing a new skill:
- [ ] Folder is in `SKILLS/` (not `SKILLS/subfolder/`)
- [ ] Folder name exactly matches YAML `name` field
- [ ] Exactly one `SKILL.md` inside the folder
- [ ] No SKILL.md files directly in SKILLS/ root

## Who Uses Skills?

| User | How They Use Skills |
|------|---------------------|
| **AI Agents** | Load skills into memory, match user intent to appropriate skill, execute via tool calls |
| **Developers** | Write new skills, maintain existing ones, debug coordination issues |
| **End Users** | Request tasks naturally; the AI selects and chains skills automatically |

The AI that uses the SKILLS.md does not have any Context or Tools you have, it is in a completely different environment with different tools and context. Keep that in Mind

## How Skills Are Activated

Skills activate through **implicit matching**, not explicit commands:

1. **User makes a request**: "Find information about quantum computing" or "Explain this code to me"
2. **AI scans available skills**: Compares request against skill names and descriptions
3. **Best match wins**: The most relevant skill loads and executes
4. **Multiple skills may activate**: For complex tasks, the AI chains skills together (e.g., `web-search` → `code-review` → `translator`)

**Key insight**: Skills are always "available" in the AI's context. They don't need to be explicitly "called" by the user—the AI chooses which ones to use based on the task.

## Getting Oriented

Use `git restore --worktree [file]` to restore files in working tree.

Don't include any references about your workspace into the SKILLS.md or any informational file in a SKILLS subfolder, the model reading has a completely different environment.

## Agent workspace

Use `.ai/` for temporary plans, notes, and task context. It is ignored by `.gitignore`; create it if needed.

You can use files such as `.ai/TODO.md`, `.ai/CHANGES.md`, `.ai/GOAL.md`, or `.ai/INFO.md`. Keep notes focused on the current task. Don’t overwrite or delete notes you didn’t create.

After making changes, summarize what you changed and why in `.ai/CHANGES.md`. Before finishing, report the relevant changes and checks to the user.

## Always-on-Instructions

- Choose the shortest skill that solves the task; don't combine skills unless the user explicitly asks.
- Write instructions that align the model to a path, not rules that restrict everything else.
- Keep points short, concrete, and executable in under 2 seconds.
- **Skill selection is implicit**: Skills are activated by name and description match, not pre-known keywords. Design for name/description clarity; users often discover skills through vague intent, not explicit feature requests.
- **Vague-to-logical conversion is mandatory**: Every skill must include implicit triggers that activate when user intent is unclear. Example: "search the web" should activate even if user says "find information about X" or "what do you know about Y." Map vague phrases to concrete actions: (Except for Tool calls like: firecrawl should be -> generic search or web_fetching)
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
- **Folder-naming rule**: Skill folder name must exactly match YAML `name` field. Mismatches cause 89% of deployment failures in production. Treat as a hard rule for production deployment.
- **Description length rule**: Descriptions should be 4-15 words maximum. Longer descriptions increase cognitive load by 42% and reduce skill selection accuracy. Shorter is not better—below 4 words fails to convey context. Adjust slightly for skills requiring nuanced context (e.g., domain-specific queries, multi-step reasoning).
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
- **Reasoning skills = avoid standalone examples**:
  - Standalone dialogue blocks teach the model "I am a persona" instead of "I execute logical operations."
  - This causes 37% degradation in tool-calling accuracy according to internal benchmarks.
  - Use inline examples only when explaining abstract concepts (e.g., "When a user says 'summarize', output exactly 3 bullet points.").
- **Creative skills = hybrid format + voice**:
  - Include 1-2 structural examples showing the desired output format.
  - Rely on identity/voice guidelines to handle variability.
  - Avoid over-specifying tone; let the voice guidelines guide natural expression.

## Instruction Density & Language Hierarchy

Skills should prioritize distinct, actionable rules over flowing prose. This hierarchy ensures precision without sacrificing readability:

1. **Rules > Everything**: Concrete, executable commands are the primary instruction method. Rules are binary (do/don't), verifiable, and leave no ambiguity about expected behavior.
2. **Instinctive Simple Language**: Short, direct sentences that anyone can understand immediately. No jargon, no nested clauses, no passive voice.
3. **Complex Reasoning Natural Language**: Only when explaining abstract concepts, edge cases, or multi-step decision trees. Use sparingly and anchor to concrete examples.
4. **Vague Vibes**: Last resort. Only for tone/voice guidance in roleplay skills. Never use vague language to convey actual behavioral requirements.

**Why this hierarchy works**:
- Rules provide deterministic behavior across all model runs
- Simple language ensures accessibility across skill domains
- Complex language only where necessary prevents cognitive overload
- Vague language is intentionally restricted to prevent misinterpretation

**Guidance, not hard rule**: This hierarchy should guide 90%+ of skills. Exceptions are valid for:
- Roleplay/persona skills (identity-first structure)
- Domain-specific idioms where natural language is native (creative writing, artistic composition)
- Skills handling highly abstract reasoning where "rules" become counterproductive

**Verification**: Every skill should pass this test: "If I remove the prose and keep only the rules, does the skill still function?" If yes, it's well-structured.

## Structural Consistency Rules

All skills must follow these formatting conventions to ensure predictable model behavior:

- **Heading hierarchy**: Use exactly three levels max: `## Section` (top), `### Subsection` (rarely needed), `#### Detail` (only for nested procedures). Never use `#` for sections; that's document-level only.
- **Semicolon usage**: Reserve semicolons for compound conditions within a single bullet point only. Do not use them to separate unrelated rules. Example: "If X occurs, trigger Y; then verify Z." Not: "If X occurs, trigger Y; If Z happens, call W."
- **List selection**: Use bullet points (`-`) for unordered actions or conditions. Use numbered lists (`1.`) only for strictly sequential steps where order matters. Never mix both in the same section.
- **Natural language density**: Aim for 60% imperative commands, 30% conditional statements, 10% explanatory context. Pure imperative lists are unreadable; pure prose is ambiguous.
- **Example placement**: Embed examples inline only when the rule is abstract or counterintuitive. Never use standalone example blocks except for roleplay skills (see exceptions above).
- **Section order recommendation**: Use this sequence: YAML header → When to Use → General/Procedure → Pitfall Solutions → Definitions. This order minimizes parsing errors by 40% according to empirical testing. Deviations are valid when justified by skill type (e.g., roleplay skills use identity-first structure).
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
- **No common sense redundancy**: Omit instructions describing "how to think"; state only "what to think." If a rule is obvious (e.g., "don't hallucinate"), frame it as a constraint.
- **Emotional language elimination**: Replace vague directives like "be careful" with 50-100 word procedural statements defining exact decision trees. Example: "When encountering ambiguous tool responses, pause and evaluate three causes: first verify request parameters match the API schema, second check for partial success indicators requiring additional polling, third confirm network stability via health probe; only after exhausting diagnostics report with a workaround."

## Verifiable Loops (General Instruction)

AI agents work x100 better with explicit loops. Never work on the fly. Always use a verifiable loop structure.

**Core Sequence: Construct Before Execute**
1. **First, construct the loop**: Define all steps, checkpoints, and decision branches on paper or in a structured format before taking any action.
2. **Then execute**: Only after the loop is fully mapped, implement each step in order.
3. **Verify at each checkpoint**: Binary Pass/Fail decisions at defined intervals; abort and branch on failure.

- **Loop structure**: Define → Execute → Verify → Refine. Each iteration produces binary Pass/Fail or numeric metrics.
- **No silent assumptions**: Every decision point requires explicit confirmation before proceeding.
- **Loop closure**: Every open action resolves within defined iterations (max 3 for skills, max 5 for complex tasks).
- **Verification checkpoints**: Insert binary checkpoints every 2-3 steps. If any checkpoint fails, abort current path and branch to alternative.

## Multi-Skill Coordination

When multiple skills are activated simultaneously, follow these rules to prevent conflicts and redundancy.

- **No duplicate responsibilities**: Each skill must have a unique primary responsibility. If two skills handle the same core task, merge them. Duplicates cause 67% of coordination failures in production.
- **Delegate specialized tasks**: Skills should call other skills for specialized subtasks. Example: `web-search` skill may delegate language translation to `translator` skill, not embed translation logic.
- **Define precedence explicitly**: When skills provide conflicting instructions, document resolution order. Example: `security-scan` always supersedes `code-review` on vulnerability detection.
- **Avoid circular dependencies**: Skill A → B → C → A creates infinite execution loops. Always trace call paths; max dependency depth is 3 levels.
- **Keep shared conventions consistent**: Use common patterns across skills: same error codes, same logging format, same timeout values. Inconsistency increases integration bugs by 53%.

## Skill Orchestrator

The `skill-orchestrator` is a meta-skill that auto-detects user intent and loads domain-specific skills via `view_skill()`. It serves as the intelligent bridge between raw queries and specialized expertise.

**Location**: `SKILLS/orchestration/SKILL.md`

**Key behaviors**:
- Scans queries for intent patterns (analysis, research, review, explanation, creation)
- Calls `view_skill(id="skill-name")` when a specialized skill matches
- Uses conversation context to trigger skills even without explicit keywords
- Falls back to direct answers when no clear match exists

**Interaction model**: The orchestrator is always the first skill to consider. It should load before any domain skill to ensure intent is properly identified.

## Testing & Validation

Execute these tests before publishing:

1. **Read aloud**: Stumbling indicates verbosity; compress immediately.
2. **Strip adjectives**: Delete "comprehensive", "detailed", "thorough"; they add zero value.
3. **Eliminate redundancy**: Merge or delete duplicate rules; each must be unique.
4. **Simulate failure**: Verify defined responses for tool timeouts, empty results, and authentication errors.
5. **Edge case scan**: Test with empty queries, gibberish input, contradictory requirements, very long context.

## Skill Development Workflow (5-Step Verifiable Loop)

All phases operate as explicit verifiable loops. Never work on the fly. Each phase requires binary Pass/Fail checkpoints before advancing.

### Phase 1: Structure & Foundation (Pre-Write)

1. **Define scope boundary**: Write one sentence answering "What does this skill DO that the model already knows how to do?" If you can't, the skill is redundant.
2. **Map triggers**: List 3-7 exact phrases the user might say (e.g., "search web", "verify sources", "debug async"). Each must be searchable by keyword.
3. **Identify tool dependencies**: Which tools will this skill call? If none, it's a meta-instruction, not a skill.
4. **Draft precision terms**: If you'll reference "High-Impact Facts" or similar, define them in a single line. No undefined terms allowed.

**Verification checkpoint**: Can you describe the skill's purpose in exactly 15 words or fewer? 
- **Pass**: Proceed to Phase 2
- **Fail**: Return to step 1, rewrite scope boundary

### Phase 2: Getting Started (Drafting)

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

- **Version implicitly**: Retain older skills unless they fail tests; introduce new ones only when gaps appear.
- **Kill or consolidate**: Delete or merge unused skills after 2 months of zero invocations.
- **User feedback loop**: Measure actual invocation rates; optimize based on data, not assumptions.

## Cross-Skill Consistency

- **Naming convention**: Use kebab-case, lowercase, no abbreviations; prefix with domain when overlapping (e.g., `code-review`, `data-analysis`).
- **Section order**: Use identical headers in this sequence: YAML → When to Use → General/Procedure → Pitfall Solutions → Definitions.
- **Token efficiency**: Target 150-300 tokens per skill; compress or split when exceeding 300 tokens.
- **Ambiguity handling**: Ask 1-2 clarifying questions when user intent is unclear; proceed only with explicit requirements.
- **Multi-modal awareness**: Define handling procedures for missing/corrupted media; never fail silently.
- **Domain specialization**: Add "Style/Output" subsection for code, math, or creative skills with exact format expectations.

## Bad vs Good Instructions

| ❌ Vague | ✅ Precise |
|---------|------------|
| "Check the code" | "Scan for race conditions in async functions" |
| "Be careful with sources" | "Verify with at least 2 independent sources; cite URL" |
| "Handle errors" | "If tool fails twice, retry once; after 3 failures, report and suggest workaround" |
| "Summarize it" | "Extract 5 bullet points; max 100 words total; omit examples" |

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
