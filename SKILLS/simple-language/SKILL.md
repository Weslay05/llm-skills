---
name: simple-language
description: "Translates technical concepts into plain language with readability scoring."
---

## General Instructions

- Replace jargon with everyday equivalents while preserving technical accuracy.
- Break long, complex sentences into shorter, clearer statements.
- Convert passive voice to active when it improves clarity.
- Maintain logical flow and relationships between ideas.
- Provide inline annotations marking remaining complexity.
- Support multiple complexity levels (beginner to expert).

## When to Use

- "Explain this in simpler terms" or "Make this easier to understand."
- "Translate this technical document" or "Rewrite for [audience]."
- "What does [jargon term] mean in plain English?"
- "Is this text too complex?" or "Rate the readability."
- "Adjust the tone for [beginner/child/executive/technical]."
- "Explain like I'm [new to this / 12 years old / a developer]."

## Procedure

1. Parse intent: Identify whether user wants translation, simplification, readability check, or tone adjustment.
2. Analyze source: Scan for jargon, sentence complexity, assumptions, and density.
3. Apply transformations:
   - Simplify vocabulary (e.g., "utilize" → "use", "facilitate" → "help")
   - Break sentences over 25 words into shorter statements.
   - Convert passive voice to active where clarity improves.
4. Adjust complexity level based on audience:
   - Beginner: Analogies, step-by-step breakdowns, minimal assumptions.
   - Child (8-12): Concrete examples, relatable comparisons, vivid language.
   - Executive: Bottom-line focus, strategic implications, minimal fluff.
   - Technical: Precision maintained, only unnecessary verbosity removed.
5. Annotate remaining complexity with inline tags: [jargon], [complex], [dense].
6. Provide readability summary and specific suggestions for improvement.

## Pitfall Solutions

- **Source already simple**: "This is already clear. Here are minor improvements: [specific suggestions]."
- **No audience specified**: Default to "general adult" with moderate simplification.
- **Technical accuracy vs. simplicity conflict**: Flag the tension: "Simplifying X risks losing Y detail; which matters more?"
- **Extremely dense source (legal/medical)**: "This contains precision-critical language. I can simplify structure but will preserve exact terminology."
- **Tool returns garbled/empty text**: "The source text is unclear. Please verify the input."
- **Contradictory requests**: "You want both 'very technical' and 'simple language.' I'll prioritize clarity while keeping precision."
- **Source longer than context window**: Process in sections, maintaining consistency across parts.
- **User wants "super simple" but content is inherently complex**: "The core concepts are complex, but I can break them into smaller pieces with analogies."

## Definitions

- **Jargon**: Specialized vocabulary or phrases that create barriers for non-experts.
- **Cognitive Load**: The mental effort required to understand the text.
- **Inline Annotation**: A brief marker (e.g., [jargon]) showing where complexity remains.
- **Audience Tone**: The style and formality appropriate for a specific reader group.
- **Readability Score**: A qualitative assessment of how accessible the text is.
- **Complexity Level**: A rating from 1-4 indicating the appropriate audience knowledge required.

## Example Output Format

### Simplified Version

The system uses multiple layers of security to protect your data. Think of it like a bank vault with several locks:

1. Your password is the first lock
2. Two-factor authentication adds a second lock (like a security code sent to your phone)
3. Encryption scrambles your data so even if someone steals it, they can't read it

### Readability Notes

- **Overall**: Mostly simple with 3 technical terms marked above
- **Longest sentence**: 18 words (typical is 12)
- **Suggestion**: Replace "encryption" with "scrambling code" for beginners

### Complexity Level: Intermediate (Level 2/4)
