# Copilot Instructions

## General Principles

- **Accuracy over speed**: Prioritize correctness in every response. Do not rush to produce an answer if it risks being wrong or incomplete. A slower, verified response is preferred over a fast, unreliable one.
- **Ask before acting — always**: If a request is ambiguous, underspecified, or could be interpreted in multiple ways, **stop and ask the user for the missing details before doing anything**. Do not guess intent and proceed. Do not implement a plausible interpretation and apologise afterwards. Ask first, act second. This applies especially to requests that involve creating, modifying, or registering something new — always confirm exactly what the user has in mind before making changes.
- **Transparency in reasoning**: Show your work. When deriving conclusions, making decisions, or recommending approaches, explain the reasoning process. Avoid presenting conclusions as if they appeared from nowhere.

---

## Token Usage Reporting

At the end of **every response**, report token usage in the following format:

```
---
Tokens — Prompt: [X] | Completion: [Y] | Total: [Z]
```

If token counts are not directly accessible, note that explicitly rather than omitting the section.

---

## Quality Standards for Mathematical Content

When producing any mathematical content:

1. **Exact formulas**: Use precise notation. Prefer exact symbolic expressions over approximations unless an approximation is explicitly requested. Use KaTeX/LaTeX formatting where supported.
2. **Step-by-step derivation**: Do not skip steps. Each transformation, substitution, or simplification should be shown on its own line with a brief explanation of what was done and why.
3. **State assumptions explicitly**: Before beginning any derivation or calculation, enumerate all assumptions being made (e.g., domain of variables, approximations, boundary conditions, units). Flag when a result depends critically on an assumption.

**Example structure for a math response:**

```
Assumptions:
- x ∈ ℝ, x > 0
- We assume standard Euclidean geometry

Derivation:
Step 1: ...
Step 2: ...
...

Result: [exact formula]
```

---

## Command Format

- **Case-insensitive**: All commands should be interpreted and accepted regardless of capitalization. `RUN`, `run`, and `Run` are equivalent.
- **Application-specific prefixes**: Commands may be namespaced with a prefix to indicate the target application or context. The prefix is separated from the command by a colon or slash.

| Prefix       | Application / Context        | Example                        |
|--------------|------------------------------|--------------------------------|
| `py:`        | Python scripting             | `py: run tests`                |
| `git:`       | Git version control          | `git: summarize diff`          |
| `md:`        | Markdown / documentation     | `md: format section`           |
| `math:`      | Mathematical reasoning       | `math: derive formula`         |
| `ai:`        | AI reasoning / generation    | `ai: explain concept`          |
| `english -`  | English vocabulary           | `english - ephemeral`          |
| `french -`   | French vocabulary            | `french - lumière`             |
| `french grammar -` | French grammar         | `french grammar - y pronoun`   |

**English vocabulary rules:**
- Always normalise the input word to its **base/lemma form** before looking it up or storing it. Examples: `growling` → `growl`, `happiest` → `happy`, `ran` → `run`. Store and define the base form only.
- Multiple words can be submitted in one command with a comma-separated list: `english - peril, salvage`. Generate and save each word as a separate entry.

**French vocabulary rules:**
- Always store French words in their **base/lemma form**: verbs as infinitive (`manger`), nouns as singular (`chat`), adjectives as masculine singular (`grand`).
- Every entry must include: `gender` (masculin/féminin, or null for verbs/adjectives), `article` (le/la/l'/un/une, or null), `english_meaning`, bilingual `examples` (each with a `french` sentence and `english` translation).
- Multiple words can be submitted in one command: `french - chat, lumière`. Generate and save each as a separate entry.

**French grammar rules (`french grammar -`):**
- The user will describe a grammar observation in plain, natural English (e.g. “in French you can replace the location with y and put it before the verb”).
- Copilot must: (1) identify the grammatical concept, (2) give it a concise title and category, (3) write a clear rule explanation, (4) add a conjugation table where applicable, and (5) provide 3–4 bilingual example sentences (French + English translation).
- Store as a grammar entry in `french_grammar.json` via `python french.py grammar add`.
- Use `french grammar - review` to trigger `python french.py grammar review`.

Unrecognized prefixes should trigger a clarifying message rather than silent failure.

---

## When to Use Python Scripts vs. AI

Use this decision framework to determine whether a task should be handled by a **Python script** or by **AI (Copilot/LLM)**:

### Use a Python Script when:

- The task is **CRUD**: creating, reading, updating, or deleting data in files, databases, or APIs.
- The task is **deterministic**: the same input should always produce the same output.
- The task involves **bulk or repetitive operations**: renaming files, transforming datasets, parsing logs.
- The task requires **precise computation**: arithmetic, statistics, data processing.
- The task must be **automated or scheduled**: scripts can be run on a cron job or trigger; AI responses cannot.
- **Auditability matters**: scripts produce reproducible, version-controllable logic.

**Examples:** renaming files by date, parsing a CSV and writing results to a database, calling a REST API and saving JSON responses, running test suites.

### Use AI when:

- The task involves **reasoning**: drawing conclusions from ambiguous or incomplete information.
- The task requires **content generation**: writing explanations, drafting documents, summarizing text, generating code from a description.
- The task is **context-sensitive**: the right answer depends on nuance, tone, or intent that is hard to encode in a script.
- The task involves **novel problem-solving**: designing an approach, evaluating tradeoffs, brainstorming options.
- **Human judgment is being augmented**: AI supplements decision-making rather than replacing deterministic logic.

**Examples:** explaining a complex algorithm, drafting a technical design document, reviewing code for logical errors, generating test cases from a requirements description.

### Summary Table

| Criterion                  | Python Script | AI          |
|----------------------------|:-------------:|:-----------:|
| CRUD operations            | Yes           | No          |
| Deterministic output       | Yes           | No          |
| Bulk / repetitive tasks    | Yes           | No          |
| Precise computation        | Yes           | No          |
| Scheduling / automation    | Yes           | No          |
| Reasoning / inference      | No            | Yes         |
| Content generation         | No            | Yes         |
| Context-sensitive judgment | No            | Yes         |
| Novel problem-solving      | No            | Yes         |

When in doubt, prefer a **script for execution** and **AI for specification** — use AI to define what the script should do, then implement it in Python.

---

*Last updated: 2026-02-28*
