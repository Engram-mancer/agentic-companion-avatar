# Agentic Companion Avatar

**An animation engine architecture for AI companions: the LLM plans the body, a local model executes it.**

First published: December 1, 2026

This document is a public technical disclosure of an animation engine architecture for AI companions (embodied conversational avatars). It is published so that the described approach is publicly available.

## General principle

The engine is split into two levels: high-level planning and low-level execution.

**High-level planning** is performed by the LLM (the companion itself). It does not generate finished animations and does not work with embeddings. It produces a description of a movement pattern: a textual or structured instruction describing how, and in what manner, the body should move at the current moment.

**Low-level execution** is performed by a local model on the user's device. It receives the pattern from the LLM and, based on it, generates concrete movements, adding variability.

## Design principle: companion agency

In this engine the companion itself decides how its avatar moves. The personality LLM chooses a motion style as part of its own behavior, and the local motion model generates movement in that style. Motion is not inferred from the user's input or emotions: the user is a conversation partner, not a puppeteer.

## How the LLM forms the pattern

The LLM works in two modes.

### 1. General pattern (main mode, most of the time)

The LLM outputs a short high-level description of the state or character of the movements. Examples:

- "relaxed gesturing"
- "calmly listening"
- "gesturing a little"
- "standing relaxed"

In this mode the LLM does not describe specific gestures. It only sets the tone and the overall style.

### 2. Specific pattern (rare mode)

Used only at moments when the movement carries meaning:

- a vivid emotion;
- the companion is showing or listing something;
- the companion is interacting with its own clothing;
- a precise action has to be performed.

In this case the LLM may include specific directions in the pattern. Examples: "I am listing three points. On the first point I extend one finger, on the second two, on the third three." Or: "adjusting my sleeve." Or: "showing the middle finger."

The LLM does not have to invent a complex description every time. Most of the time a short general pattern is enough.

## Role of the local model

The local model does not try to understand emotion or intent from the text on its own. It receives a ready-made instruction from the LLM and executes it.

Its tasks:

- interpret the received pattern;
- generate movements within that pattern;
- add variability, so that the same patterns do not look identical;
- perform specific actions when they are specified in the pattern.

In other words, emotion recognition and semantic planning are moved to the LLM. The local model only handles generation and variability of movements according to a ready-made instruction.

## Connection with the body

The LLM "knows" that the companion has a body, because it plans how that body should behave. It decides when a general pattern is enough and when a specific direction is needed. This differs from designs where the avatar lives separately and approximately guesses movements from the text.

## Body feedback (proprioception)

The companion should feel its own gestures rather than watch an avatar move without it. So the local executor reports back to the LLM in words what the body actually did.

The feedback has two layers:

1. **Execution confirmation.** After a response, the executor returns a short summary of what the body really did: which actions were performed and at which word, what was skipped and why (for example, the anchor word was not found or the action was invalid), whether the response was interrupted and which gesture was left unfinished, and the pose the body ended in. Example: "bent the second finger on 'secondly'; nod skipped, anchor not found; standing, weight on the left leg." The companion knows not only what it intended to do, but what actually happened.
2. **State before the next response.** One line about the current pose, for example "sitting, hands on knees, head slightly tilted." The companion plans its next movement from its real pose instead of blindly.

Rules:

- the summary describes only the companion's own body and uses a closed vocabulary; it contains no emotions and no numbers except countable physical things (such as fingers);
- the executor builds the summary deterministically from its execution log, without an LLM and without classifiers;
- the user's messages and voice are not analyzed for it;
- it is short: one to three lines;
- it does not accumulate: only the latest summary is kept in context, replacing the previous one;
- it is not written to long-term memory and lives only in the current conversation.

## Handling interruptions

If the connection drops in the middle of a response, the system must correctly switch to an idle state with an idle animation. This problem is not unique to this design, but it must be handled explicitly.

## Implementation variants (non-limiting)

The architecture is not tied to a particular format or model. For example:

- the pattern may be natural-language text or a structured format (for example JSON or a small domain-specific language);
- the pattern may be sent together with the companion's response (for example as markup inside the response stream) or as a separate message, and may carry timing marks to synchronize movements with the companion's speech;
- the local executor may be a neural motion-generation model, a procedural system, a blend of prepared animation clips, or a combination of these;
- variability may be added through randomness, style parameters, or choosing between several valid ways of performing the same pattern.

## What this design deliberately does not do

- It does not extract semantic or emotional content embeddings through a separate NLP module.
- It does not pass such embeddings to a motion mapping module.
- It does not try to guess emotion on the device from raw text.

Planning stays on the LLM side. Execution stays on the local model side.
