# Cangjie and Chisel: Two Governance Layers for an Agent Context System

> **Lammmmmm1987 · Technical Note 001**  
> An implementation-oriented note for AI agent builders.  
> Version: 2026-06-18  
> This article discusses principles, module boundaries, and implementation conditions. It does not include core code.

**Author**: Lammmmmm1987  
**Canonical source**: This repository. Please keep attribution and the original link when reposting.  
**License**: CC BY 4.0

---

## 0. The Short Version

When people build agents, the first instinct is often to:

- stuff more context into the model;
- build a bigger memory;
- connect more tools;
- compress all history into the prompt;
- rely on a stronger model to clean up the mess.

After running long tasks, development tasks, and multi-tool tasks, the real bottleneck becomes clear:

> **The context seen by the model in each turn is not governed.**

Without context governance, several common problems appear:

1. stable information is injected repeatedly, wasting tokens;
2. tool outputs arrive as huge blobs and pollute attention;
3. the current task delta is buried under historical noise;
4. the prompt prefix drifts frequently, reducing cache hit rates;
5. failure logs, paths, and filenames are over-compressed, breaking later diagnosis;
6. every agent turn feels like a fresh reboot, with poor workline continuity.

So we built two layers:

| System | Role | What it solves |
|---|---|---|
| **Cangjie** | Context Assembly layer | Decides what the model should see in this turn, how information is layered, reused, referenced, and cached |
| **Chisel** | Tool Output Shaper | Shapes tool output into a form that is diagnostic enough, compact enough, and safe for the evidence chain |

In one sentence:

> **Cangjie governs the assembly order before context enters the model; Chisel governs the shape of tool results before they enter context.**

---

## 1. Why Memory Alone Is Not Enough

Many agent systems reduce the problem to memory: long-term memory, short-term memory, vector stores, summaries, or RAG.

These are useful, but they are not the whole system.

A single model call does not only see memory. It sees a mixed bundle:

```text
system prompt
+ identity / policy / behavior rules
+ project context
+ recent conversation
+ tool results
+ attachments
+ retrieved documents
+ current user message
+ runtime metadata
```

If this bundle is not assembled with discipline, even strong memory can be washed away by noise.

The first principle of Cangjie is not “remember more.” It is:

> **Before every model call, decide again which content should remain stable, which should only be referenced, which should become delta, and which should be summarized.**

That is Context Assembly.

---

## 2. Cangjie’s Core Layers

Cangjie roughly divides context into four categories.

### 2.1 Stable Context

Stable context contains information that should not change in most turns, such as:

- agent identity;
- safety boundaries;
- workspace rules;
- project skeleton;
- tool-use discipline;
- long-lived system constraints.

The key is not to make stable context large, but to make it stable.

Modern models and APIs often support prompt caching. Once the stable prefix changes frequently, cache benefits collapse.

Cangjie therefore emphasizes:

> **Put stable content in stable positions and reduce meaningless drift.**

### 2.2 Delta Context

Delta is the genuinely new information in the current turn, for example:

- the user’s latest instruction;
- key file differences just read;
- the newest tool result;
- the current decision point;
- a newly discovered blocker.

Delta tells the model:

```text
What was already true before, and what exactly changed now?
```

Without delta discipline, the model has to guess the focus from a pile of historical material.

### 2.3 Raw Ref: Reference Instead of Full Injection

Some materials are important, but they do not need to be injected in full every turn.

Examples:

- large design documents;
- acceptance reports;
- historical logs;
- long files;
- source-of-truth paths that can be read on demand.

Cangjie turns them into raw references:

```text
this material exists;
what it is;
when it should be read;
where it lives;
whether the full text has already been read in this run.
```

The critical boundary is:

> **A raw_ref does not mean “the model has read the full content.” It means “the model knows the source exists and should read it when needed.”**

Many agent systems confuse a path reference with actual knowledge. That creates hallucinations.

### 2.4 Tool Summary

Tool output is one of the worst sources of context pollution.

A single `find`, `grep`, test log, or build log can produce huge text.

But the model usually needs only:

- what command was run;
- whether it succeeded;
- key paths;
- key errors;
- how much was truncated;
- whether the raw result is traceable.

So Cangjie requires tool results to enter context through a tool summary rather than being blindly dumped in full.

---

## 3. Cangjie Is Not Just a Token Saver

From the outside, Cangjie may look like a token optimizer.

That is inaccurate.

Token savings are a side effect. Cangjie mainly governs:

| Goal | Meaning |
|---|---|
| Context order | Each turn has layers and boundaries |
| Cache hygiene | The stable prefix does not drift randomly |
| Workline continuity | Long tasks do not rely on the user repeating context |
| Evidence traceability | Summaries do not swallow paths, errors, line numbers, or exit codes |
| Noise reduction | Tool output and history do not bury the current task |
| Safe rollback | The context engine can fall back to legacy behavior when needed |

The hard part is not writing a summary function. The hard part is building the discipline:

> **What may be compressed, what must never be compressed; what may be referenced, what must be read; what belongs in the stable prefix, and what only belongs in this turn’s delta.**

---

## 4. Key Modules of Cangjie

A practical Cangjie-like system needs at least the following modules.

### 4.1 Context Classifier

Classifies input material as:

```text
stable / delta / raw_ref / tool_summary / discard_candidate
```

It does not need to be intelligent at first. Early versions can be rule-based:

- identity, rules, project skeleton → stable;
- current user request, newly read file differences → delta;
- large documents and historical reports → raw_ref;
- command output → tool_summary;
- repeated success logs and low-information noise → discard_candidate.

The important thing is that the classification step exists.

### 4.2 Stable Prefix Manager

Keeps stable context from drifting.

It should care about:

- the order of stable blocks;
- the version of stable blocks;
- which dynamic content must never enter the stable prefix;
- which summaries should stay after the cache boundary.

The implementation does not have to be complex, but the engineering discipline matters a lot.

### 4.3 Delta Builder

Organizes what is truly new in the current turn.

A good delta answers:

```text
What does the user want in this turn?
What stage is the task in?
What just changed?
What evidence do we have?
What is the next smallest action?
```

Its goal is not literary summarization. Its goal is to give the model a clean operational surface.

### 4.4 Raw Reference Registry

Manages materials that can be referenced instead of injected in full.

Each raw_ref should include at least:

| Field | Meaning |
|---|---|
| id | Reference id |
| path / uri | Source location |
| title | Material title |
| type | design / receipt / log / spec / source, etc. |
| status | unread / partially_read / read |
| when_to_read | Conditions that trigger reading |
| summary | Very short description |

This solves one problem:

> The agent does not need to carry every full text in every turn, but it must not forget where the source of truth lives.

### 4.5 Tool Summary Pipeline

Transforms tool call results into structured summaries.

A mature tool summary should preserve:

- command;
- exit code;
- whether stdout/stderr was truncated;
- key errors;
- key paths;
- raw output reference;
- whether further reading is needed.

A summary is not a whitewash.

Failure details, line numbers, paths, filenames, and exit codes are diagnostic evidence. They should not be casually removed.

### 4.6 Telemetry & Receipt

Without telemetry, you do not know whether context governance is helping.

At minimum, record:

- context size per turn;
- stable / delta / tool summary ratio;
- cache read / cache write signals;
- tool output size before and after shaping;
- rollback counts;
- abnormal cases.

A practical lesson from Cangjie:

> Do not claim percentage savings too early. First prove that nothing is broken, then observe the gains.

---

## 5. What Is Chisel?

If Cangjie is the context assembly layer, Chisel is the entry shaper for tool output.

When an agent calls tools, the output is often rough:

- `cat` reads thousands of lines;
- `grep` returns hundreds of matches;
- `git diff` prints a massive patch;
- `npm test` floods the context with success logs;
- `cargo test` buries the real error under compilation output;
- `ls/tree` prints large amounts of irrelevant structure.

Dumping this directly into context causes two kinds of loss:

1. token waste;
2. attention pollution.

Chisel’s goal is not simple compression. It is:

> **Shape tool output into something the agent can digest, without breaking the evidence chain.**

---

## 6. Chisel’s Five Constitutional Rules

For Chisel, the bottom lines matter more than compression ratio.

We gave it five hard constraints:

```text
1. Do not alter filenames, especially non-English filenames.
2. Do not alter paths, because search, audit, and rollback depend on them.
3. Preserve error information completely, especially line numbers, stack traces, panics, and failed cases.
4. Preserve exit codes completely, because CI and hooks depend on them.
5. Activation must be explicit opt-in; it must not silently rewrite tool output by default.
```

These rules look simple, but they are critical.

Many output compressors save tokens by destroying diagnostic evidence.

For example, they may:

- escape or distort non-English paths;
- merge error messages;
- keep only “failed” without where it failed;
- hide exit codes;
- intercept all commands automatically, making it unclear who changed the output.

Chisel would rather save fewer tokens than damage the evidence chain.

---

## 7. Command-Aware Shaping

Chisel is not a universal compressor. It uses command-aware rules.

Typical categories:

| Command type | Strategy |
|---|---|
| `cat` | head + omission marker + tail, preserving file opening and path clues |
| `ls/tree` | limit lines, sort by recent modification, hide low-value noise, preserve original path names |
| `git status` | keep as-is, because path and status are the core information |
| `git log` | limit entries, one-line format, preserve hash/date/author/ref |
| `git diff` | fold by hunk, preserve filename, hunk header, and key context |
| `grep/rg` | limit matches, preserve matched lines, append truncation notice |
| `npm/pnpm test` | fold success logs, expand failures completely |
| `cargo test` | fold successes, preserve failures, panics, and line numbers completely |
| `find` | handle carefully; often keep as-is because it can be the source map itself |

The key idea:

> **Different commands have different information density. They should not share one generic summary template.**

A successful test log can be heavily folded.  
`git status` should not be randomly folded.  
A `find` result may be the task target itself.  
A diff can fold hunks, but not filenames or locations.

---

## 8. How Cangjie and Chisel Work Together

A typical flow looks like this:

```text
User request
  ↓
WorldTree / recovery chain determines identity, task, and SOP state
  ↓
Cangjie decides the context assembly strategy for this turn
  ↓
Agent calls tools
  ↓
Chisel shapes tool output by command type
  ↓
Cangjie places the shaped result into tool_summary / delta
  ↓
The model continues reasoning with cleaner context
  ↓
Telemetry records effects and anomalies
```

Chisel does not replace Cangjie.

Chisel only handles the tool-output segment. Cangjie handles the overall context assembly.

Their relationship is like:

```text
Chisel: trims raw materials into usable components
Cangjie: decides how those components enter the building
```

---

## 9. Implementation Conditions: Code Alone Is Not Enough

The hard part of this kind of system is not one function, but the overall engineering condition.

### 9.1 You Need a Pluggable Context Assembly Point

If your agent framework cannot control how prompt/context is assembled for each model call, Cangjie is hard to implement.

At minimum, you need access to:

- system prompt;
- project context;
- recent messages;
- tool results;
- retrieved documents;
- current user message;
- the final context structure sent to the model.

Without an assembly point, you can only do peripheral summarization. The effect is weaker.

### 9.2 You Need Stable Prefix Awareness

If the system prompt changes randomly every turn, prompt caching will be unstable.

To implement Cangjie, you must distinguish:

```text
What is long-term stable?
What changes every turn?
What should live after the cache boundary?
```

### 9.3 You Need a Tool Output Lifecycle

For Chisel to work cleanly, it needs to know:

- what command was run;
- what the raw output was;
- what the exit code was;
- how stdout and stderr are separated;
- who consumes the shaped output;
- how the raw output can be traced.

If your tool system only returns a single string without metadata, clean shaping becomes difficult.

### 9.4 You Need a Rollback Path

Once a context governance system enters the main chain, its risk is higher than an ordinary tool.

You need fallbacks:

```text
cangjie → legacy
chisel shaped output → raw output
summary → raw_ref fallback
```

Without rollback, do not put it into production.

### 9.5 You Need Acceptance Tests

Do not rely on the feeling that “it is cheaper now.”

At least test:

- whether identity is preserved;
- whether tool calls still work;
- whether error diagnosis gets worse;
- whether long tasks become more continuous;
- whether cache read/write signals appear;
- whether truncated output remains traceable.

---

## 10. Common Misconceptions

### Misconception 1: Context governance is just a summarize function

No. Summary is only one link.

Real context governance includes classification, layering, references, stable prefix management, deltas, tool summaries, telemetry, and rollback.

### Misconception 2: Breaking the evidence chain is acceptable if it saves tokens

It is not.

That may make the agent look cleaner, but it weakens debugging.

A good system must be willing to preserve failure evidence.

### Misconception 3: raw_ref means full text has been read

It does not.

A raw_ref only means the source exists and can be read when needed.

### Misconception 4: All commands can be compressed in the same way

They cannot.

`git status`, `find`, test logs, and diffs have very different information structures.

### Misconception 5: Claim “70% savings” immediately after launch

Do not do that.

First prove safety, then prove gains. Real billing and cache-read signals require sustained observation.

---

## 11. Minimal Architecture Diagram

```text
┌──────────────────────────────────────────┐
│              Agent Runtime                │
└───────────────────┬──────────────────────┘
                    │
                    ▼
┌──────────────────────────────────────────┐
│       Cangjie Context Assembly Layer      │
│  stable / delta / raw_ref / tool_summary  │
└───────────────────┬──────────────────────┘
                    │
          tool call │
                    ▼
┌──────────────────────────────────────────┐
│          Tool Execution Layer             │
│       shell / fs / git / test / rg         │
└───────────────────┬──────────────────────┘
                    │ raw output + metadata
                    ▼
┌──────────────────────────────────────────┐
│              Chisel Shaper                │
│  command-aware shaping, evidence-safe     │
└───────────────────┬──────────────────────┘
                    │ shaped summary + raw_ref
                    ▼
┌──────────────────────────────────────────┐
│       Back to Cangjie Delta/Tool Summary  │
└───────────────────┬──────────────────────┘
                    ▼
             Model Invocation
```

---

## 12. How to Build a Minimal Version

If you want to build a simplified version, do not start by wiring it into the production chain.

A safer sequence:

### Phase 1: Side-channel Observation

Only record each turn’s context:

- what is stable;
- what is dynamic;
- how much space tool output takes;
- what repeatedly appears.

Do not change the prompt.

### Phase 2: Generate a Context Card

For each task, generate a context card:

```text
task goal
current stage
stable materials
this-turn delta
source references
tool summaries
risks
next step
```

Still do not automatically modify the main chain. Give the card to the agent as a reference.

### Phase 3: Dry-run Tool Output Shaping

Use historical tool outputs for compression experiments.

Check whether:

- errors were swallowed;
- paths were altered;
- non-English filenames were damaged;
- exit codes were preserved;
- troubleshooting remains possible after truncation.

### Phase 4: Small Canary

Enable only a few low-risk command strategies, such as:

- folding successful test logs;
- truncating very long `cat` output;
- limiting excessive grep matches.

Always preserve failure information in full.

### Phase 5: Connect to the Context Assembly Point

Only then consider wiring it into a context engine or prompt builder.

And there must be one-command rollback.

---

## 13. The Real Barrier

Cangjie and Chisel look like engineering modules, but they are closer to a “context constitution” inside an agent operating system.

They require the developer to understand:

- the practical limits of model attention;
- the stable-prefix logic behind prompt caching;
- the evidence value of tool output;
- long-task workline continuity;
- engineering details such as file paths, error line numbers, and exit codes;
- when to compress, and when never to compress.

So this is not something you can reproduce by copying a snippet.

The real value is the judgment behind it:

> **Let the agent read less noise, but not less evidence; make the context shorter, but not break the task line; make caching more stable, but not sacrifice the current delta.**

---

## 14. Closing

If a basic agent is “a model that can call tools,” Cangjie and Chisel address the next-layer question:

> **When an agent starts working continuously, over long tasks, across many tools, how does it manage its own attention?**

Cangjie answers:

```text
Layer the context, stabilize stable content, highlight deltas, and turn sources of truth into traceable references.
```

Chisel answers:

```text
Shape tool output into something useful: remove noise, preserve evidence.
```

Together, they are not just about saving tokens.

They build infrastructure for a more engineering-like agent mind.

Once this works, the agent is not merely cheaper.

It becomes more stable, more continuous, less forgetful, and more like a long-term engineering partner.
