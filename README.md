# Mobile App PRD

Turns a vague app idea into a buildable, testable PRD with identified requirements and acceptance signals for Malaysian teams.

## What it does

A Malaysian business decides it needs "an app", and the build starts from a mood board and a vague feature list. Weeks later nobody agrees what "done" means, payment is an afterthought, and offline was never planned. This skill turns the idea into a **buildable, testable product requirements document**: the problem, users, jobs, scope, core flows, functional and non-functional requirements, data handling, and success measures.

## When to use

**Use when:**
- A business wants to commission a new app and needs a PRD before build.
- An existing app needs a defined scope for a major release.
- A developer or agency needs clear requirements and acceptance criteria.
- The team disagrees on scope and must settle it in writing.

**Do not use when:**
- The task is writing test cases. Use `qa-test-plan`.
- The task is the release gate. Use `launch-checklist`.
- The task is commercial scope and contract. Use `project-scope-and-sow`.
- The user wants technical architecture or code. This is requirements, not design.

Trigger phrases: "write a PRD for our app", "spec out our mobile app", "requirements for an iOS and Android app", "define the MVP scope".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/mobile-app-prd` | `.claude/skills/mobile-app-prd` |
| OpenAI Codex | `~/.agents/skills/mobile-app-prd` | `.agents/skills/mobile-app-prd` |
| OpenCode | `~/.config/opencode/skills/mobile-app-prd` | `.opencode/skills/mobile-app-prd` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/mobile-app-prd.git ~/.claude/skills/mobile-app-prd
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/mobile-app-prd.git ~/.agents/skills/mobile-app-prd
```

Older Codex builds read `~/.codex/skills/mobile-app-prd` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/mobile-app-prd.git ~/.config/opencode/skills/mobile-app-prd
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

```
## Problem & Goal | Users & Jobs
## Scope                 [in scope, out of scope, platforms]
## Core Flows            [steps, edge and failure states]
## Functional Requirements [ID | requirement | acceptance criteria]
## Non-Functional Requirements
## Data & Integrations   [data, storage, retention, third parties]
## Success Measures / Open Questions
```

Worked example (fictional): **WarungGo**, a fictional Malaysian food pre-order app. MVP: browse nearby stalls, order, pay, and track; out of scope: riders and loyalty.

| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-01 | Browse nearby stalls | List loads on mid-range Android at the agreed target |
| FR-02 | Place an order | Order is created and confirmed to the user |
| FR-03 | Pay via a local gateway | Success and failure states are clear |
| FR-04 | Track order status | Status updates without manual refresh |

This is illustrative for a fictional business. It contains no invented metrics or market data.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 94.9) on 2026-12-06.

## Regional notes

Malaysia-first. Design for a mobile-heavy audience on mid-range Android and variable networks, and support BM and English. Specify local payment options such as FPX, cards, and e-wallets, with success and failure states; do not assume fees or volumes. Decide where backend and data are hosted: abroad versus in-region affects latency and raises data-handling questions. Treat personal and payment data as sensitive: minimise collection, state retention, and reference PDPA-aware handling without legal advice.

Accessibility requirements reference **WCAG 2.2** and native guidelines, and are **not a legal certification**. Where the app embeds a web view, note **Core Web Vitals** **without promising a score**.

**Portability notes (SEA):** gateways, device mix, network quality, and privacy law differ by country. Keep the structure; swap the local references.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
