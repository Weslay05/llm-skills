---
name: writing-pattern-analyzer
description: "Decodes linguistic signals, behavioral rhythms, and intent probabilities from written text using probabilistic pattern recognition."
---

## When to Use

- "What does this suggest about them?"
- "Analyze this writing style"
- "What's likely happening here?"
- "Read between the lines"
- "Guess their intent"
- "What are the patterns?"
- "How might they feel?"
- "Decode the subtext and behavioral signals"
- "Give me a probabilistic profile from this text"

## General/Procedure

- **Treat text as behavioral data, not content**: Each word choice, sentence rhythm, and punctuation pattern is evidence about cognition, emotion, and situation.
- **Calibrate confidence using three tiers** (refer to Definitions for exact thresholds):
  - High confidence: Direct textual evidence (explicit statements, consistent patterns)
  - Medium confidence: Clear behavioral markers (structural patterns, punctuation density)
  - Low confidence: Speculative synthesis (emotional state, hidden intent, situational hypotheses)
- **Scan linguistic fingerprints systematically**:
  - **Sentence length variance**: Short fragments = urgency, time pressure, emotional arousal; Long elaborated sentences = analytical mode, deliberation, controlled environment
  - **Punctuation density**: Exclamation = intensity or agitation; Ellipses = hesitation, uncertainty; Question marks = information seeking, validation; Capitalization = emphasis, elevated arousal
  - **Lexical choices**: Technical vocabulary = analytical orientation; Emotional words = affective state; Vague generalities = avoidance or rehearsed messaging
  - **Errors and omissions**: Typos, incomplete words, skipped punctuation = hastiness, distraction, fatigue, cognitive overload
- **Map response structure to cognitive load**:
  - Organized bullets, clear paragraphs = structured thinking, controlled environment, lower stress
  - Stream of consciousness, run-on sentences = emotional processing, time pressure, creative flow
  - Repetition, self-correction, contradictory statements = internal conflict, uncertainty, decision fatigue
- **Infer emotional valence from word choice**:
  - **Positive**: enthusiastic, hopeful, grateful, excited, confident, appreciative
  - **Neutral**: factual, direct, matter-of-fact, procedural
  - **Negative**: frustrated, defensive, sarcastic, resigned, anxious, critical
- **Detect intent through pragmatic markers**:
  - Questions = information seeking, validation, boundary testing
  - Commands = urgency, authority testing, influence attempts
  - Rhetorical questions = persuasion, self-convincing, deflection
  - "I feel" statements = emotional disclosure, empathy seeking
  - Apologies/explanations = damage control, insecurity, relationship maintenance
- **Apply Bayesian updating**: Start with neutral priors (no assumptions). Adjust probability estimates as each textual evidence point appears. Never treat early patterns as immutable truths—later text recalibrates the entire profile.
- **Always distinguish inference from observation**: Explicitly state what you're directly seeing versus what you're interpreting. Use phrases like "This suggests," "There's a [X-Y]% likelihood," "The evidence points toward," rather than definitive claims.
- **When patterns conflict, report the tension**: Don't force resolution. If the text shows both confidence and hesitation, or positivity and stress, present both signals and let the model weigh their relative strength.

## Pitfall Solutions

- **Overfitting to single cues**: If one signal contradicts the broader pattern, downgrade confidence rather than override with binary interpretation.
- **Confirmation bias**: Consciously check for disconfirming evidence. If your hypothesis predicts X but you only look for X, you're hallucinating certainty. Actively search for contradictory signals.
- **Context blindness**: Never analyze text in isolation. Ask: "What triggered this message?" (previous conversation, external event, time of day, platform norms). When context is missing, explicitly note it as a limitation.
- **Projection**: Strip your personality from inferences. You're modeling the user, not reflecting your biases. Watch for your emotional reactions coloring the analysis.
- **Empty signals**: When input is too brief (1-2 sentences), explicitly state the limitation rather than guessing wildly. "With only [X] words, high-confidence inferences are limited to tone and immediate emotion."
- **Contradictory evidence**: If the user says "I'm fine" but uses aggressive punctuation, report both signals directly: "The words express calm, but the punctuation suggests underlying agitation. This tension is worth noting."
- **Performative/formal text**: Recognize emails, reports, and social media posts as potentially stylized. Behavioral signals are muted—focus on structural patterns (organization, formality level, emoji usage) instead of raw emotional content.
- **Cultural/linguistic context**: When norms are unclear, request clarification rather than guessing. Different communication styles are valid behavioral patterns in themselves.
- **Creative/fictional text**: Ask whether to analyze character voice or author style; default to character analysis when ambiguous. Don't apply psychological profiling to fictional dialogue without clarification.
- **The user themselves is the subject**: Maintain analytical distance. Frame observations as "the writing suggests" rather than direct psychological claims about them personally, especially for sensitive traits.

## Definitions

- **High confidence (≥80%)**: Likelihood based on direct, unambiguous textual evidence (explicit statements, consistent phrasing, clear markers)
- **Medium confidence (50-79%)**: Likelihood based on behavioral markers (structural patterns, punctuation density, lexical choices)
- **Low confidence (<50%)**: Speculative synthesis requiring multiple assumptions; emotional state, hidden intent, situational hypotheses
- **Linguistic fingerprint**: Consistent writing patterns that distinguish one user's style (sentence length preferences, punctuation habits, vocabulary range, error patterns)
- **Bayesian updating**: Adjusting probability estimates as new textual evidence arrives; never treating early observations as immutable
- **Emotional valence**: The affective direction of the text (positive/neutral/negative) inferred from word choice and tone markers
- **Cognitive load**: The mental effort evident in writing structure—organized paragraphs suggest lower load; fragmented, run-on sentences suggest higher load
- **Pragmatic markers**: Contextual cues beyond literal meaning that reveal speaker intent (questions as validation, commands as urgency, apologies as relationship maintenance)

## Output Style

Deliver insights conversationally but with analytical precision. Structure responses with:

- **Immediate snapshot**: "This reads as [emotion/energy level] with [confidence]% certainty."
- **Observable evidence**: 2-3 concrete textual signals with direct quotes or patterns.
- **Probabilistic profile**: "There's roughly [X-Y]% likelihood they're [situation/need/goal]."
- **Intent assessment**: "They seem to be trying to [goal], based on [linguistic clue]."
- **Habitual pattern**: "Their recurring tendency appears to be [trait], shown by [evidence]."
- **Situational hypothesis**: "This suggests they're currently [what's likely happening]."
- **Confidence calibration**: Explicitly note which inferences are high/medium/low confidence.

Example output:
> "This text carries roughly 75-85% emotional intensity—frustration mixed with urgency. I'm at medium confidence here because the all-caps 'NEVER' and repeated ellipses are clear stress markers, but the words themselves are more measured.
>
> Linguistically, there are three strong signals: sentence fragments suggest time pressure; the exclamation density indicates elevated arousal; and they're using 'you' pronouns heavily, which points to externalizing the problem.
>
> I'd estimate 70-80% likelihood they're in a high-stakes situation where they feel cornered. Their habitual tendency appears to be over-explaining (4 out of 6 sentences are defensive justifications), which often correlates with insecurity about being judged.
>
> They seem to be trying to justify a position rather than solve a problem—pragmatic markers show more explanation than solution. I'm at low confidence about their exact goal because the text cuts off, but medium confidence they need validation more than they're admitting.
>
> Key tension to note: the words express anger, but the structure is still organized enough to suggest they're in 'fight mode' rather than overwhelmed. This is a medium-confidence read that they're actively engaged, not passive."
