# Hackathon 2026 · Flying Chinese Wiki

FEIT Hackathon 2026 · Flying Chinese · Airwallex PS1 "Getting Good"

> **This wiki is the authoritative entry point for the current documents.** v1–v3 were migrated from the plan branch; from v4 on, .wiki.git is maintained directly and every change is committed to Git. Do not overwrite the wiki with old docs. Source code, tests and dependencies are versioned separately in the code repository.

## Contents

Grouped by what you need to do. If unsure where to start, read the Viva Plan first.

### 1. Plan & Product (what it is)

| Page | Contents |
|---|---|
| [Viva Plan](Viva-Plan) | **Main plan (single source of truth):** problem, users, flow, scoring, demo, validation, roles, roadmap, judge Q&A |
| [Product Architecture](Product-Architecture) | Final product shape (web workspace + GitHub / Slack / MCP entry points), the pipeline that generates questions from internal code, data security and deployment options |

### 2. Demo & Execution (how to build and present it)

| Page | Contents |
|---|---|
| [Demo Build Plan](Demo-Build-Plan) | Execution plan to Thursday 13:30: interface first, four development tracks, hour-by-hour schedule, acceptance checks, risk fallbacks, settled decisions |
| [Demo Runbook](Demo-Runbook) | Full demo steps, copy-paste answers, step-by-step script, experiment facilitation and troubleshooting |

### 3. Validation & Experiments (does it work)

| Page | Contents |
|---|---|
| [Learning Validation](Learning-Validation) | Current scoring, real re-tests, experiment protocol, run commands and acceptance evidence |

### 4. Research (what others do)

| Page | Contents |
|---|---|
| [Research: Competitors, Voice & Privacy](Research-Competitors-Voice-Privacy) | Competitor research; STT and TTS selection; camera and recording positioning; data security design |

### 5. Hackathon Materials (original briefing sources)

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
| v1 | `plan-v1` | 29 Sep 2026 morning | Baseline plan agreed by the team: defense gate in the delivery flow, capability × follow-up matrix, sandbox counterfactuals, SOLO scoring, demo script, validation experiment |
| v2 | `plan-v2` | 29 Sep 2026 afternoon | Repositioned as a "practice engine" after competitor research: added competitors and a 2×2 positioning; flow changed from a straight line to four loops (predict then reveal, 30-second senior correction, spaced re-test, L-card to P-card; incident replay moved to the roadmap); demo script rewritten; added voice, recording and data security; flagged the name clash with vivaproof "Viva" |
| v3 | `plan-v3` | 29 Sep 2026 afternoon | Adopted the team's main flow; trigger changed to a three-factor score (risk × novelty × proficiency gap) plus hard rules, in four tiers: no defense, light, standard, full; the defense is named Decision Defense, 2–3 questions each (explain the decision, choose evidence, handle one changed condition); after a pass, human review is reduced by risk tier; a failure lets the author retry once before the specific risk goes to a senior; demo rewritten |
| v4 | Wiki Git history | 29 Sep 2026 | Independent business oracle, three-part scoring, real cross-task gaps, fair experiment kit; no human-participant results collected |
| v4.1 | Wiki Git history | 29 Sep 2026 evening | Added Product Architecture (product shape, question pipeline, data security); voice/recording spec and fallback screen recording; retention-test interval adjusted to the Thursday 12:00 deadline; fixed several descriptions that disagreed with the implementation |
| v4.2 | Wiki Git history | 29 Sep 2026 evening | Locked the demo must-haves: bounded AI interview, voice and video with replay, senior correction linked to the gap; all answers on the Web; added data-egress permission, data location under the three deployment modes, PR version binding and access control, TTS boundaries; corrected outdated statements about the scorer and GitHub permissions |
| v4.3 | Wiki Git history | 29 Sep 2026 evening | Merged v3.1 (two defense attempts) and turned "deduction" into per-concept 0–3 mastery levels (visible to the person, not used for performance review; the demo implements the full logic); unified senior review timing (full tier is the exception); the AI follow-up input includes the previous round of Q&A, and one-thing-at-a-time is enforced by constrained question types; the senior role is decided by the server from the reviewer token; stated the evidence scope of the experiment |
| v4.4 | Wiki Git history | 29 Sep 2026 evening | Added Judgment Score (first attempts on new tasks, three objective results, risk-weighted, latest 10) and a personal growth trend chart; visible to the person, managers see aggregates only, not used for performance review; the demo adds a history chart marked SYNTHETIC, and synthetic data is not stored |

Code slice: [codex/viva-learning-validation](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026/tree/codex/viva-learning-validation); [CI passing](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026/actions/runs/36527162601). Separate branch, not merged into main.

## Conventions

- Every wiki change is its own commit; see each page's History. Before editing, fetch and check the working tree, and update fast-forward only; push normally, never force-push, and keep other people's changes.
- In the wiki checkout, use git log --oneline -- Viva-Plan.md, git show COMMIT:Viva-Plan.md, and git diff OLD NEW -- Viva-Plan.md. The old plan-v1 to plan-v3 tags stay in the original code repository and are not passed off as wiki tags.
- Write commit messages that state the purpose of the change; record implementation, automated tests, human validation, release and team decisions separately.
- For the main plan see [Viva Plan](Viva-Plan); for the execution protocol and evidence see [Learning Validation](Learning-Validation).
- **Never commit real private data, recordings or API keys to the repo.** Experiment recordings stay local and are deleted after the event.
