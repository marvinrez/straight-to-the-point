# Contributing to Straight to the Point

Thank you for helping make this skill better. This guide covers four contribution types: **frameworks**, **playbooks**, **test cases**, and **vocabulary**.

---

## Ground Rules

1. **Teach by doing.** Every addition must include at least one concrete example with a before/after rewrite.
2. **Two versions always.** Any playbook entry must have a Direct and a Diplomatic version.
3. **12–18 words per sentence.** If your example sentences are longer, revise them.
4. **No theory without practice.** Don't add a framework without a micro-practice task and at least one challenge prompt.
5. **Use the test suite.** Any new framework or significant change should have at least 2 new test cases in `evals/test-cases.json`.

---

## How to Contribute

### 1. Fork and clone

```bash
git clone https://github.com/YOUR_USERNAME/straight-to-the-point.git
cd straight-to-the-point
git checkout -b feature/your-feature-name
```

### 2. Make your change

Follow the patterns in [What You Can Contribute](#what-you-can-contribute) below.

### 3. Test it

Run your new/modified content against the skill manually:
- Paste a test prompt into Claude with the updated SKILL.md
- Confirm the output follows the expected protocol (Sections 2A–2F)
- If adding a framework, add 2+ test cases to `evals/test-cases.json`

### 4. Submit a pull request

Use the PR template. Include:
- What changed and why
- Before/after example
- Which section(s) of SKILL.md are affected

---

## What You Can Contribute

### A. New Framework

**Requirements:**
- Must serve a distinct communication need not covered by existing frameworks
- Must include: description, structure block, worked example (before → after), usage note, recommended verbs
- Must add an entry to Section 13 (when-to-use table)
- Must add the framework to `references/frameworks-quick-ref.md`

**Template:**

```markdown
## 3.X Framework Name

Brief description of what it does and why it works.

```
Step 1 → description
Step 2 → description
Step 3 → description
```

**Example applied:**
> *Original:* "…"
>
> *Rewrite:*
> - Step 1: …
> - Step 2: …
> - Step 3: …

**Uso:** [specific situations]
**Regra:** [one hard rule for this framework]
```

---

### B. New Playbook Entry

Add to Section 4 in `SKILL.md` and to `references/playbooks.md`.

**Requirements:**
- Real workplace situation (not hypothetical)
- Direct version + Diplomatic version
- Optional: Rule 10 or P-A-R-A variant if applicable

**Template:**

```markdown
## 4.X Situation name
- **Direct:** "…"
- **Diplomatic:** "…"
- **Rule 10:** "Given … Then … Therefore …" *(optional)*
```

---

### C. New Test Case

Add to `evals/test-cases.json`. Follow the existing schema:

```json
{
  "id": "tc-XXX",
  "description": "One-line description of what is being tested",
  "input": "The raw user message, as they would write it",
  "expected_behaviors": [
    "corrected version is grammatically accurate",
    "framework X is applied",
    "response includes micro-practice task",
    "response includes challenge prompt"
  ],
  "framework_target": "rule-10",
  "mode_target": "upgrade",
  "tags": ["escalation", "executive", "email"]
}
```

**Rules:**
- `input` must be realistic — something an actual professional would write
- `expected_behaviors` must be verifiable (observable in the output, not subjective)
- At least 1 test per new framework
- Tags must use kebab-case

---

### D. New Vocabulary (Verbs / Phrasal Verbs)

Add to `references/verbs-and-phrasal.md` and to Section 6 in `SKILL.md`.

**Requirements:**
- Must belong to an existing cluster (or propose a new cluster with ≥5 items)
- Must include a usage example in a workplace sentence
- Phrasal verbs must be natural in professional British/American English

---

## What Not to Submit

- Frameworks that duplicate existing ones (e.g., another version of BLUF)
- Examples longer than 6 sentences without clear justification
- Theory-only additions (no before/after, no practice task)
- Vocabulary without example sentences
- Changes to Section 0 (Master Principle) or Section 10 (Interaction Rules) without opening an issue first

---

## File Ownership

| File | Owner | Change requires |
|------|-------|----------------|
| `SKILL.md` Sections 0, 1, 10 | Core maintainer | Issue discussion first |
| `SKILL.md` Sections 3–9 | Open | PR with test cases |
| `references/*.md` | Open | PR |
| `evals/test-cases.json` | Open | PR |
| `README.md` | Core maintainer | PR |

---

## Code of Conduct

Be direct. Be constructive. Be specific. No feedback without a proposed alternative.

If you find a bug, open an issue. If you have a fix, open a PR.
