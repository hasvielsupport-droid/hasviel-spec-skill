---
name: hasviel-spec-skill
description: Spec-first workflow for AI-assisted building. Use before generating code for any new app, feature, page, or automation, especially when the request is vague, the scope is unclear, or previous attempts drifted. Produces a written spec with problem, users, scope, non-goals, acceptance criteria, risks, and small verifiable tasks.
---

# Hasviel Spec Skill

## Purpose

Turn a vague idea into a written specification before any code exists. AI coding tools are fast at producing code and equally fast at producing the wrong code when the target is fuzzy. This skill slows down the first ten minutes so the next ten hours go in one direction.

## When to use this skill

Use it when:

- Starting a new app, website, feature, or automation.
- The request is one sentence long ("make a booking app", "add payments").
- A previous AI build drifted, grew features nobody asked for, or cannot be called finished.
- Several people (or several AI sessions) will build parts of the same thing.
- The work touches money, accounts, personal data, or anything hard to undo.

Skip it when the change is tiny and unambiguous: fixing a typo, renaming a label, adjusting one colour. Specs are for decisions, not for keystrokes.

## Core rule

**No code until the spec exists.** If a section cannot be filled, write `Unknown — needs answer` and ask. An explicit unknown is useful; a silent guess is a bug that has not happened yet.

## Workflow

Work through the seven sections in order. Use [`templates/spec-template.md`](templates/spec-template.md) as the document skeleton.

### 1. Problem

State the problem in one or two sentences, without naming a solution.

- Weak: "We need a dashboard with charts."
- Strong: "Shop owners cannot tell which products stopped selling this week, so dead stock sits unnoticed."

If you cannot state the problem without naming the solution, interview the user until you can.

### 2. Users

Name the primary user precisely: who they are, what device they are on, how often they come, and what they already use today. "Everyone" is not a user. If there are two genuinely different users (for example buyer and seller), write both, and say which one version one serves first.

### 3. Scope

List what version one includes. Prefer the smallest version that fully solves the stated problem for the primary user. Each scope item should be a capability a user can see or do, not an implementation detail.

- Capability: "User can export this month's orders as a CSV file."
- Implementation detail: "Use a background job queue." (That belongs in tasks, if at all.)

### 4. Non-goals

List what this version deliberately will not do. This section prevents scope creep more than any other. Include tempting adjacent features by name: accounts, sync, notifications, admin panels, multi-language support — whatever a reader might assume is included. Excluding something now is not rejecting it forever; it is sequencing it honestly.

### 5. Acceptance criteria

Write testable statements that define "done". Each criterion must be checkable by a person, without reading code, in under a minute.

Format: `Given <situation>, when <action>, then <observable result>.`

- "Given a habit was logged yesterday and not today, when the user opens the app, then the streak shows yesterday's count and today is unmarked."
- "Given the network is off, when the user saves a note, then the note is stored on the device and a 'saved on this device' message appears."

Avoid unmeasurable words: fast, beautiful, intuitive, robust. Replace them with numbers or observable behaviour, or move them to a design note.

### 6. Risks

Name what could go wrong before it does. Cover at least:

- **Data:** What personal or sensitive data is stored? Where? Who can see it?
- **Money:** What costs money per use (APIs, storage, messages)? What happens at 100x usage?
- **Access:** Who must NOT be able to do each action? What if they try?
- **Failure:** What happens offline, on a slow connection, or when a third-party service is down?
- **Reversal:** Which decisions are expensive to undo (data model, public URLs, pricing)?

Each risk gets one line: the risk, its impact, and the mitigation or the decision to accept it.

### 7. Tasks

Break the approved spec into small, ordered tasks using [`templates/task-breakdown-template.md`](templates/task-breakdown-template.md). A good task:

- Produces one visible or verifiable result.
- States how it will be checked ("open the page on a phone, submit the form, see the confirmation").
- Names its dependencies ("needs Task 2's data model").
- Fits in one focused AI session. If a task needs the word "and" twice, split it.

Order tasks so the riskiest unknown is tested first, not last.

## How the assistant should behave

1. Interview before writing. Ask about the problem and users first; do not fill sections from imagination.
2. Draft the spec, then read it back and ask what is wrong. Corrections at spec stage are nearly free.
3. Flag contradictions plainly: if scope and non-goals fight each other, say so.
4. Once the user approves the spec, build task by task, verifying each acceptance criterion as you go.
5. If building reveals the spec was wrong, stop, update the spec, get approval for the change, then continue. Never silently diverge.

## Anti-patterns

- **Solution-first spec:** a feature list with no problem. You will build all of it and solve nothing.
- **Everything scope:** version one includes accounts, payments, chat, and analytics. Nothing ships.
- **Vague done:** "works well on mobile." Nobody can verify this, so nobody can finish.
- **Spec as decoration:** writing the document, then ignoring it during the build. The spec is the contract; update it or obey it.
- **Copying another product's spec:** their users and constraints are not yours. Write your own.

## Output

A finished run of this skill produces:

1. A completed spec document (from the template) the user has approved.
2. A task breakdown with verification steps.
3. A short list of open unknowns, each with an owner and a way to answer it.

Only then does code generation begin.
