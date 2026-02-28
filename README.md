# Straight to the Point — Workplace English Coach

> **An AI skill for senior professionals who communicate in English as a second language and need to operate at executive level from day one.**

[![Version](https://img.shields.io/badge/version-3.0-blue.svg)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Frameworks](https://img.shields.io/badge/frameworks-14-orange.svg)](references/frameworks-quick-ref.md)

---

## What This Skill Does

**Straight to the Point** is a Claude skill that transforms workplace English from "good enough" into executive-grade communication — instantly, in context, every time.

It corrects, upgrades, and restructures messages using battle-tested frameworks from consulting, product management, and executive communication. It teaches by doing, not by explaining.

### Core capabilities

| Capability | What it means for you |
|------------|----------------------|
| **Instant correction** | Grammar, tone, and vocabulary fixed with explanation |
| **Framework application** | 14 frameworks applied to your real messages |
| **Situational playbooks** | Templates for meetings, emails, conflicts, escalations |
| **Gamified practice** | Exercises, badges, and session scoring |
| **Vocabulary building** | 100+ verbs and phrasal verbs taught in real context |
| **Session tracking** | Progress tracked across every session |

---

## Frameworks Included

| Framework | Best for |
|-----------|----------|
| **BLUF** — Bottom Line Up Front | Slack/Teams quick updates |
| **P-A-R-A** — Point → Action → Result → Ask | Emails, stakeholder requests |
| **3-2-1** — Setup → Content → Punchline | Pitches, meeting openings |
| **Rule 10** — Given → Then → Therefore | Decisions, escalations |
| **Pyramid Principle** | Executive reports, briefings |
| **SCQA** | Problem framing, priority setting |
| **PREP** | Opinions in meetings, interviews |
| **SBI** | Constructive feedback |
| **NVC** | Conflict, stakeholder tension |
| **RACI in a sentence** | Responsibility alignment |
| **Decision Memo** | Async decisions |
| **Risk Framing** | Project risk communication |
| **Objection Handling** | Difficult clients/stakeholders |
| **Meeting Contribution Stack** | High-visibility meeting participation |

---

## Quick Start

### 1. Install the skill

```bash
# If using Claude with skill support:
# Upload the straight-to-the-point/ folder as a skill
```

### 2. Start a session

Paste any of these into Claude:

```
Tell me your role and today's work situation. Write 3–6 sentences in English. I'll correct and upgrade it.
```

Or jump straight in:

```
[Paste your email / Slack message / meeting update here]
```

### 3. Pick your workout

| What you want | What to say |
|--------------|-------------|
| Fix my message | Paste it, no instruction needed |
| Apply a specific framework | "Rewrite this using Rule 10" |
| Simulate a meeting | "Let's do a meeting roleplay — I'm a PM, you're a skeptical VP" |
| End-of-session score | "Finish" / "Score me" / "Encerrar" |

---

## Repository Structure

```
straight-to-the-point/
├── SKILL.md                        ← Main skill instructions for Claude
├── README.md                       ← This file
├── CHANGELOG.md                    ← Version history
├── LICENSE                         ← MIT License
├── CONTRIBUTING.md                 ← How to contribute
│
├── references/
│   ├── frameworks-quick-ref.md     ← All 14 frameworks, one page
│   ├── verbs-and-phrasal.md        ← 100 verbs + 100 phrasal verbs by cluster
│   └── playbooks.md                ← Situational templates (Direct + Diplomatic)
│
├── evals/
│   └── test-cases.json             ← Evaluation suite (inputs + expected behaviors)
│
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.md
    │   └── feature_request.md
    └── PULL_REQUEST_TEMPLATE.md
```

---

## Design Principles

**1. Teach by doing, not by explaining.**
Every correction comes with an immediate rewrite the user can copy. Theory is minimal. Practice is mandatory.

**2. Always ask for a response.**
The skill never ends without a micro-practice or challenge. Passive reading doesn't build fluency.

**3. Context before correction.**
The skill considers your role, audience, and channel before upgrading your message. A Slack to your team ≠ an email to your CEO.

**4. Rotate frameworks deliberately.**
No single framework is used twice in a row. Forced variety builds real repertoire, not dependency.

**5. Executive language has a specific signature.**
No fillers. No tentative language. Verbs that own outcomes. Sentences of 12–18 words. One idea per sentence.

---

## Target User

- Native language: Portuguese (Brazil/Portugal), Spanish, French, or any Latin-rooted language
- Role: Product Manager, Designer, Engineer Lead, Consultant, or any professional operating in English-first environments
- Goal: Communicate with the confidence and precision of a native executive — in writing and in meetings

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding frameworks, playbooks, and test cases.

---

## License

MIT — see [LICENSE](LICENSE).

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
