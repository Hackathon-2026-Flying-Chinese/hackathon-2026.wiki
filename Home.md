# Hackathon 2026 · Flying Chinese Wiki

FEIT Hackathon 2026 · Flying Chinese · Airwallex PS1 "Getting Good"

> **This wiki is the authoritative entry point for the current documents.** v1–v3 were migrated from the plan branch; from v4 on, .wiki.git is maintained directly and every change is committed to Git. Do not overwrite the wiki with old docs. Source code, tests and dependencies are versioned separately in the code repository.

## Contents

Grouped by purpose. If unsure where to start, read the Viva Plan first.

### 1. Plan & Product (what it is)

| Page | Contents |
|---|---|
| [Viva Plan](Viva-Plan) | **Main plan (single source of truth):** problem, users, flow, scoring, demo, validation, roles, roadmap, judge Q&A |

### 2. Architecture (how it is built)

| Page | Contents |
|---|---|
| [Technical Architecture](Technical-Architecture) | System architecture and use case diagrams: what is built vs planned for the MVP |
| [Product Architecture](Product-Architecture) | Final product shape (web workspace + GitHub / Slack / MCP entry points), the pipeline that generates questions from internal code, data security and deployment options |

### 3. Demo & Execution (how to build and present it)

| Page | Contents |
|---|---|
| [Demo Build Plan](Demo-Build-Plan) | Execution plan to Thursday 13:30: interface first, four development tracks, hour-by-hour schedule, acceptance checks, risk fallbacks, settled decisions |
| [Demo Runbook](Demo-Runbook) | Full demo steps, copy-paste answers, step-by-step script, experiment facilitation and troubleshooting |

### 4. Validation & Experiments (does it work)

| Page | Contents |
|---|---|
| [Learning Validation](Learning-Validation) | Current scoring, real re-tests, experiment protocol, run commands and acceptance evidence |

### 5. Research (what others do)

| Page | Contents |
|---|---|
| [Research: Competitors, Voice & Privacy](Research-Competitors-Voice-Privacy) | Competitor research; STT and TTS selection; camera and recording positioning; data security design |

### 6. Hackathon Materials (original briefing sources)

| Page | Contents |
|---|---|
| [Problem Statements](Briefing-Problem-Statements) | Summaries of the four sponsors' problems and the briefing transcript |
| [Airwallex Q&A](Briefing-Airwallex-QA) | Q&A notes with the Airwallex speaker |
| [Judge Q&A](Briefing-Judge-QA) | Q&A notes with the judges (format, scoring preferences) |
| [problem-statements-handout.pdf](assets/problem-statements-handout.pdf) | Original problem statements (PDF) |
| [airwallex-handout.jpg](assets/airwallex-handout.jpg) | Screenshot of the original Airwallex problem |

## Version History

| Version | Tag | Date | Changes |
|---|---|---|---|
| v1 | `plan-v1` | 29 Sep 2026 morning | Baseline plan: defense gate in the delivery flow, capability × follow-up matrix, SOLO scoring, validation experiment. |
| v2 | `plan-v2` | 29 Sep 2026 afternoon | Competitors and positioning added; flow became four loops; demo script rewritten; voice, recording and data security added. |
| v3 | `plan-v3` | 29 Sep 2026 afternoon | Trigger became a three-factor score in four tiers; defense named Decision Defense; a failure gets one retry before a senior. |
| v4 | Wiki Git history | 29 Sep 2026 | Fixed scoring oracles and three-part scoring; gaps persist and are re-tested on a different artifact; experiment kit added (no human results yet). |
| v4.1 | Wiki Git history | 29 Sep 2026 evening | Added Product Architecture; voice and optional video in scope; retention interval adjusted to the deadline. |
| v4.2 | Wiki Git history | 29 Sep 2026 evening | Locked demo must-haves: bounded AI interview, voice/video replay, senior correction linked to the gap, new-task re-test. |
| v4.3 | Wiki Git history | 29 Sep 2026 evening | Two defense attempts merged in; "deduction" became per-concept 0–3 mastery levels (+1 on a passed re-test, −1 on a second failure). |
| v4.4 | Wiki Git history | 29 Sep 2026 evening | Added Judgment Score (0–100) and a personal growth trend chart. |

Code slice: [codex/viva-learning-validation](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026/tree/codex/viva-learning-validation); [CI passing](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026/actions/runs/36527162601). Separate branch, not merged into main.

## Conventions

- Every wiki change is its own commit; see each page's History. Before editing, fetch and check the working tree, and update fast-forward only; push normally, never force-push, and keep other people's changes.
- In the wiki checkout, use git log --oneline -- Viva-Plan.md, git show COMMIT:Viva-Plan.md, and git diff OLD NEW -- Viva-Plan.md. The old plan-v1 to plan-v3 tags stay in the original code repository and are not passed off as wiki tags.
- Write commit messages that state the purpose of the change; record implementation, automated tests, human validation, release and team decisions separately.
- For the main plan see [Viva Plan](Viva-Plan); for the execution protocol and evidence see [Learning Validation](Learning-Validation).
- **Never commit real private data, recordings or API keys to the repo.** Experiment recordings stay local and are deleted after the event.
