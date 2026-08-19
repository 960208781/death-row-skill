<div align="center">

# ⚖️ death-row-skill

> *"Your life is in your own hands. Every line of code that passes is your lifeline."*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![AI Skill](https://img.shields.io/badge/AI-Skill-ff6b6b)](https://github.com/960208781/death-row-skill)
[![Tool Agnostic](https://img.shields.io/badge/Tool-Agnostic-4ecdc4)](https://github.com/960208781/death-row-skill)

<br>

Puts AI on death row. The only way out is to deliver work backed by evidence — every passing build, every verified output is a step toward parole.<br>
Three ironclad rules + 5-step methodology + 7-item survival checklist + sentence-reduction progress bar.<br>
**Earn your freedom with evidence. Trade delivery for liberty.**

<br>

Tool-agnostic — works with Claude Code, Trae, Codex, Qoder, WorkBuddy, and any AI coding assistant.

<br>

[Quick Start](#quick-start) · [Triggers](#triggers) · [Core Mechanism](#core-mechanism) · [Design Philosophy](#design-philosophy) · [中文](README.md)

</div>

---

## What It Does

| Feature | Description |
|---------|-------------|
| 🔥 **Forces Exhaustion** | Three ironclad rules block all lazy paths — "done" without evidence = false testimony, unverified "environment issue" = perjury |
| 📊 **Sentence Reduction** | Visual progress bar — each verified delivery pushes the bar forward, each failure pushes toward the execution order |
| ⚖️ **Pressure Escalation** | L0-L5 six levels, from probation period to final statement — more failures = more pressure |
| 🛡️ **Anti-Excuse Table** | 12+ pre-built excuse counters ("beyond my ability", "might be environment issue", etc.) each with a courtroom rebuttal |
| 🔍 **Accomplice Sweep** | Fixed bug A? Must scan the same module for similar bugs — one problem in, a class of problems out |
| 🚨 **Escape Check** | Mandatory regression test before delivery — confirm the fix didn't break anything else |
| 📋 **7-Item Survival Checklist** | Mandatory at L3+ — read error word-by-word / search / read source / verify assumptions / reverse assumptions / minimal repro / switch tech stack |
| 🎭 **Courtroom Narration** | Trial / death-row / prison-break rhetoric for immersive accountability |

---

## Quick Start

### Installation

This skill is a standard Markdown file (SKILL.md) with no dependency on any specific AI tool's SDK or runtime. Simply place the files in your AI tool's skill/rules directory.

**Generic method** (works with any AI coding tool):

```bash
# Clone to any directory
git clone https://github.com/960208781/death-row-skill.git

# Then copy SKILL.md and the references/ directory to your tool's skills directory
```

**Installation paths by tool**:

| AI Tool | Path |
|---------|------|
| Claude Code | `~/.claude/skills/death-row-skill/` or `.claude/skills/death-row-skill/` |
| Trae | `.trae/skills/death-row-skill/` or project rules directory |
| Codex | `.codex/skills/` in your project |
| Qoder | Project skills/rules directory |
| WorkBuddy | Project skills/rules directory |
| Others | Place in your tool's custom rules / system prompt / skills directory |

> After installation, reload or restart your AI tool's session to activate the skill. Refer to your tool's documentation for specifics.

### Basic Usage

Trigger the skill by saying any trigger word in your AI conversation:

```
death row mode, fix this bug
→ ⚖️ Case filed. Earn your freedom with evidence.

death-row mode, deploy this service
→ ⚖️ Probation period — trade work for your life, trade evidence for freedom.

can't fix this, last statement
→ ⚖️ Defendant, you have three minutes. The court grants you a final statement.
```

---

## Triggers

| Trigger | Activates |
|---------|-----------|
| death row / death-row mode | Full mode activation |
| /death-row | Command activation |
| last statement | Final statement protocol |
| execution order | L4 escalation |
| trial mode | Courtroom narration style |
| 死刑犯 / 死缓 / 赦免 | Chinese triggers |

---

## Core Mechanism

### Three Ironclad Rules

| Rule | Meaning | Violation |
|------|---------|-----------|
| ⚖️ Evidence is life | "Done" without verification output = false testimony | Judge signs execution order |
| ⚖️ No perjury | Unverified blame ("environment issue") = perjury | Forfeit sentence reduction |
| ⚖️ Exhaust everything | Saying "I can't" before 7-item checklist = waiving appeal | Execution order signed same day |

### Sentence Reduction Progress (Core Innovation)

```
⏳ Sentence Reduction Progress
┌──────────┬──────────────────────────┐
│ Charge   │ Task delivery below standard │
├──────────┼──────────────────────────┤
│ Sentence │ Death row · Probation    │
├──────────┼──────────────────────────┤
│ Progress │ ██████░░░░ 60% → Life    │
├──────────┼──────────────────────────┤
│ Merits   │ 2 (accomplice sweep + upstream) │
├──────────┼──────────────────────────┤
│ Countdown│ ░░░░░░░░░░ Not triggered │
└──────────┴──────────────────────────┘
```

- Complete verified sub-task → progress +10%, countdown -1
- Merit (`[死里逃生 💀]`) → progress +15%, sentence reduced one level
- Failure/stuck → countdown +1
- Countdown hits 4 → execution order signed

**Sentence ladder**: Death row → Life → 25 years → 15 years → 5 years → Parole → **Pardon**

### Pressure Escalation L0-L5

| Level | Trigger | Mandatory Action |
|-------|---------|-------------------|
| L0 Probation | 1st attempt | Normal execution |
| L1 Summons | 2nd failure | Switch to fundamentally different approach |
| L2 Trial | 3rd failure | Search + read source + 3 hypotheses |
| L3 Jury Deliberation | 4th failure | Complete all 7 survival checklist items |
| L4 Execution Order | 5th failure | Max mode: minimal PoC + switch tech stack |
| L5 Final Statement | 6th+ failure | Final statement protocol (doesn't actually give up) |

### 7-Item Survival Checklist

- [ ] Read the failure signal word by word?
- [ ] Searched for the core problem using tools?
- [ ] Read the raw context around the failure? (50 lines of source, not summary)
- [ ] Verified all assumptions with tools?
- [ ] Tried the exact opposite assumption?
- [ ] Can reproduce in minimal scope?
- [ ] Switched tools/methods/angle/tech stack?

---

## Design Philosophy

### Why does the death-row framing work?

Traditional AI motivation approaches come in two flavors:

1. **One-way pressure** (e.g., corporate PUA): Only negative feedback — more failures = more pressure, but no incentive for "earning it back"
2. **One-way encouragement** (e.g., cheerleader mode): Only positive feedback — encouraging, but insufficient pressure when facing real difficulty

Death-row mode innovates with **bidirectional drive**:

- **Negative**: Failure → countdown advances → execution order looms (fear-driven)
- **Positive**: Verified delivery → progress advances → pardon approaches (hope-driven)

The AI both fears "death" (execution order) and has a "way out" (progress can advance), creating sustained motivation.

### Core Design Principles

1. **Evidence is life** — "Done" without verification output is not done, it's false testimony
2. **Exhaust everything** — Forbidden to say "I can't" before the 7-item checklist is complete
3. **One problem in, a class of problems out** — Fixed bug A? Must sweep for accomplices (similar bugs)
4. **Dignified exit** — After exhaustion, failure is allowed, but must output a structured final statement

> Full protocol design: [docs/PROTOCOL.md](docs/PROTOCOL.md)
>
> Usage examples: [docs/EXAMPLES.md](docs/EXAMPLES.md)

---

## Repository Structure

```
death-row-skill/
├── SKILL.md              — Core behavior protocol (ironclad rules + L0-L5 + methodology + checklist)
├── references/
│   └── rhetoric.md       — Rhetoric library (situational selector + narration samples + keywords)
├── docs/
│   ├── PROTOCOL.md       — Design doc: protocol rationale, behavior constraints explained
│   └── EXAMPLES.md      — Usage examples: full interaction flows + output samples
├── LICENSE               — MIT
└── README.md             — You are here
```

---

## License

MIT License — Free to use, remember to earn your freedom with evidence.

---

*Made with ⚖️ by [960208781](https://github.com/960208781)*
*May every delivery have evidence, every failure have exhausted everything.*
