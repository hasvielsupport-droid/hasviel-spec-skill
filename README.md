![Hasviel Spec Skill banner](assets/banner.svg)

# Hasviel Spec Skill

A small, original spec-first skill for people who build apps and websites with AI coding tools. It forces one useful habit: write down what you are building, for whom, and how you will know it works — before any code is generated.

Most AI-built projects do not fail because the model cannot code. They fail because the request was vague, the scope kept growing mid-build, and nobody defined "done". This skill fixes the input, so the output has a chance.

## What is inside

| File | Purpose |
| --- | --- |
| [`SKILL.md`](SKILL.md) | The skill itself: when to use it, the workflow, and the rules an AI assistant should follow |
| [`templates/spec-template.md`](templates/spec-template.md) | A fill-in specification template |
| [`templates/task-breakdown-template.md`](templates/task-breakdown-template.md) | Turn an approved spec into small, ordered build tasks |
| [`examples/filled-spec-example.md`](examples/filled-spec-example.md) | A complete filled example for a fictional small app |

## The workflow in one screen

1. **Problem** — one or two sentences. What hurts, and for whom?
2. **Users** — who exactly will use this, and in what situation?
3. **Scope** — the smallest version that solves the problem.
4. **Non-goals** — what this version deliberately will not do.
5. **Acceptance criteria** — testable statements that define "done".
6. **Risks** — what could break, leak, cost money, or confuse users.
7. **Tasks** — small steps, each verifiable on its own.

If a step cannot be answered, that is the real task. Do not let the AI guess past it.

## Install / use

This is a plain-markdown skill. There is nothing to compile and no account to create.

**With an AI coding assistant that supports skills:** copy this folder into your project's skills directory, or point your assistant at [`SKILL.md`](SKILL.md) and ask it to follow the workflow for your next feature.

**With any chat-based AI tool:** paste the contents of [`templates/spec-template.md`](templates/spec-template.md), describe your idea in plain words, and ask the assistant to interview you section by section instead of jumping to code.

**By hand:** copy the template into your repo as `SPEC.md`, fill it in, and only then start building. The discipline works without any AI at all.

## Example

> "Build me a habit tracker" is a wish, not a spec.
>
> A spec says: *For one user on one phone, log a daily habit with a single tap, show the current streak, and keep data on the device. No accounts, no sync, no social features in version one. Done means: tapping today marks the habit, the streak survives an app restart, and a missed day resets the streak to zero.*

The second version can be built, tested, and finished. See the full worked example in [`examples/filled-spec-example.md`](examples/filled-spec-example.md).

## Rules this skill enforces

- No code before the spec sections are filled or explicitly marked unknown.
- Non-goals are mandatory. Scope you did not exclude will sneak back in.
- Every acceptance criterion must be checkable by a person in under a minute.
- One task, one verification step. "Build the dashboard" is not a task.
- When reality disagrees with the spec, update the spec first, then the code.

## Check the built result

A spec gets you a clear target; you still need to verify what was actually built. [Hasviel Studio](https://hasvielstudio.site) scans AI-built websites and apps across **11 engines** and **19 areas**, and generates **15 specialist prompts** you can hand back to your AI tool to fix what it finds. The Free plan includes **2 scans (lifetime)** so you can check a real project before paying for anything.

## License

MIT — see [`LICENSE`](LICENSE). Use it, fork it, adapt the templates to your own workflow. Contributions are welcome; see [`CONTRIBUTING.md`](CONTRIBUTING.md).
Open skills from Hasviel Studio: security audit, master prompt generator, AI-slop design, SEO/GEO audit and backlink kit are public now; spec skill and vibe-coder agents (6 agents) are prepared next. The site itself runs 11 engines, 19 areas, 15 specialist prompts and 58 guides.
