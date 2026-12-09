---
name: spec-mece
description: Write a MECE spec for a feature or bug from what the conversation and codebase already establish, so a developer can implement or fix it without guessing.
disable-model-invocation: true
argument-hint: [feature or bug]
allowed-tools: AskUserQuestion, Read, Glob, Grep, Write, Edit
model: opus
---

# Spec MECE

Write a spec for $ARGUMENTS from everything this conversation and the codebase already establish, so a developer can implement the feature, or reproduce and fix the bug, without guessing. If $ARGUMENTS is empty, the subject is what the conversation has been working on; with no such subject, ask the user what it is.

Build the spec as a Minto pyramid that is MECE at every level: the governing thought on top, sections beneath it that are mutually exclusive (each fact lives in exactly one section) and collectively exhaustive (together they answer every question the developer will have).

## 1. Gather

Collect what the conversation settled: decisions and their reasons, constraints, rejected alternatives, file paths, error messages, logs. Read the code the change touches to verify each claim and pin exact locations (`path:line`, class, function). Where the conversation and the code disagree, the code wins and the conflict goes into Open questions.

Classify the subject as a feature or a bug; ask the user with AskUserQuestion when it could be either.

Done when every fact is verified against the code or marked as an assumption.

## 2. Draft

Use the sections for the subject's type, in this order:

| Feature                                                    | Bug                                                                                     |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| **Summary**: the governing thought, one sentence           | **Summary**: the governing thought, one sentence                                        |
| **Context**: the problem, who has it, current behaviour    | **Environment**: version, branch or commit, configuration                               |
| **Requirements**: numbered, each one testable              | **Reproduction**: numbered steps from a clean state                                     |
| **Design**: code locations, approach, data and API changes | **Expected vs actual**: actual output quoted verbatim                                   |
|                                                            | **Root cause**: code location, labelled confirmed or hypothesis                         |
|                                                            | **Fix**: code locations and approach                                                    |
| **Acceptance criteria**: each traces to a requirement      | **Acceptance criteria**: a regression test that goes red before the fix and green after |
| **Out of Scope**                                           | **Out of Scope**                                                                        |
| **Open questions**                                         | **Open questions**                                                                      |

**Out of Scope** fences the developer's change. List the concrete neighbours of the touched code a developer would be tempted to change (files, classes, public APIs, behaviours, adjacent refactors, related bugs) and the ideas the conversation deferred, each with a one-line reason. Derive the neighbours from the code you read in step 1.

When a gap would block the developer, ask the user with AskUserQuestion, one question per call. Record every other gap in Open questions.

## 3. Check MECE

- **Mutually exclusive**: each fact appears in exactly one section. When two sections state the same thing, keep it in the section it belongs to and delete the other.
- **Collectively exhaustive**: walk the implementation or the fix step by step as the developer would; every question they would ask is answered in a section or listed in Open questions.
- **Traceable**: every requirement maps to an acceptance criterion and every acceptance criterion to a requirement (for a bug, to the expected behaviour).
- **Fenced**: every Out of Scope item names a concrete file, API, or behaviour.

Done when all four hold.

## 4. Write

1. Suggest a path that follows the repository's existing spec location and naming; with none, suggest `docs/specs/<subject-slug>.md`. Let the user confirm or change it with AskUserQuestion.
2. Write the spec.
3. Tell the user the path and the open questions that remain.
