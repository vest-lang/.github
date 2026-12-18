# Contributing to Verin repositories

Whether you're writing by hand or using an AI agent, keep issues, PRs, and comments short, concrete, and readable.

## Writing Style (No Slop, No Jargon)

- **Plain, direct English.** Write like you're explaining something to a teammate, not writing a consultant report or product review.
- **Concrete over clever.** Include exact commands, OS/runtime versions, file paths, and verbatim error output.
- **Skip LLM/PM fluff.** Do not include scorecards, letter grades (`B+`, `A-`), marketing buzzwords (*"above the fold"*, *"pin the world"*, *"first-class citizen"*, *"cold path"*, *"as the payoff"*), or filler sections like *"Non-goals"* or *"One-line summary"*.

## Classification (Required)

Use a Conventional Commit title prefix and apply the matching GitHub label:

- `fix:` → `bug`
- `feat:` → `enhancement`
- `docs:` → `documentation`
- `refactor:` → `refactor`
- `perf:` → `perf`
- `test:` → `test`
- `chore:` → `chore`
- `question:` → `question` *(issues only, not PRs)*

## Pull Requests

Use the PR template that pre-fills the description when you open a pull request (org default: [pull_request_template.md](https://github.com/verin-lang/.github/blob/main/pull_request_template.md)). It asks for:

1. **TL;DR** — 1–2 sentences summarizing the change.
2. **What** — Concrete list of what changed.
3. **Why** — The bug, problem, or user pain this solves (link issues).
4. **How** — Approach + **at least 1 Mermaid diagram** visually explaining the change.
5. **Details** — Key files touched, edge cases, trade-offs, and test results.
6. **How to reproduce** *(if applicable)* — Exact commands to reproduce and verify.

## Issues

Pick one of the issue templates (`Bug report`, `Feature request`, `Documentation`, or `Question`) and keep it concise.
