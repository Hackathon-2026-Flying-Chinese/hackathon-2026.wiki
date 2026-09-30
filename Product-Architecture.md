# Product Architecture — Product Shape, AI Interview Flow and Data Security

> v4.2 (29 Sep 2026). Companion to sections 8 and 12 of the [Viva Plan](Viva-Plan). This page describes the **complete product**; the must-have scope of this demo is in section 9 of the [Demo Runbook](Demo-Runbook), and what is already implemented is in section 7 at the end. Everything else is roadmap and is not claimed as implemented.

## 1. In One Sentence

**The core of Viva is a web application (an interview and review workspace). GitHub, Slack and MCP are only entry points, not channels for answering.**

- All formal answering happens in the Web app: objective questions, the AI interview, voice and video, the reveal.
- The senior's replay and correction also happen in the Web app.
- GitHub and Slack receive only **the necessary status and controlled links**; they never receive question answers, transcripts or media content.

## 2. Why the Core Is a Web Application

| What has to be done | Can PR comments / Slack carry it | Conclusion |
|---|---|---|
| Lock the answer first, then interview, then reveal; server-side timing | No: the comment thread would expose answers and cannot control the phases | Web |
| AI interview and follow-ups, voice, video, timestamped replay | No | Web |
| A senior replays and leaves a correction linked to the learning record | Very awkward | Web |
| Check tenant, repo and PR permissions on every access; access log | Would get out of control if scattered across tools | Web |

## 3. Entry Points

```mermaid
flowchart LR
  subgraph Employee's existing workflow
    GH[GitHub PR]
    SL[Slack]
    AG[AI coding tools<br/>Claude Code / Cursor / Copilot]
  end
  subgraph Customer's own infrastructure
    CI[CI Runner<br/>viva-generate job]
  end
  subgraph Viva
    WEB[Web workspace<br/>answer · AI interview · audio/video · review]
    API[Viva API + event log]
  end
  GH -- webhook: repo / PR / head SHA --> API
  API -- trigger --> CI
  CI -- question pack (permitted, verified) --> API
  API -- check status + controlled link --> GH
  API -- notification + controlled link --> SL
  AG -- MCP: query gaps, request practice --> API
  GH & SL & AG -- deep link --> WEB
  WEB --> API
```

| Entry point | What it does | What it does not do | Phase |
|---|---|---|---|
| **GitHub App** (primary entry) | After a PR is opened or updated, computes the trigger tier; attaches a check ("Viva practice available / required") and a controlled link; after completion writes back the status and a one-line result summary | Does not pose questions or take answers in PR comments; does not write back transcripts or media; does not block merging by default, and a team can set it to required for high-risk directories | Phase 1 |
| **Slack App** | DM reminders (including the light tier); pushes the review queue to seniors; weekly reminders about gaps awaiting re-test. Every message is an entry link into the Web app | **Does not take answers in Slack.** If answering inside Slack is ever supported, it must be a separately designed exception with a fresh threat analysis | Phase 1–2 |
| **MCP server** | The employee's AI coding tool can read "which gaps you still have open in this module", and can request practice for the current PR and return the link | **Provides no tool for answering or viewing answers,** otherwise it would let an AI answer for the person | Phase 2 |

## 4. How One AI Interview Is Generated and Run

Principle: **the model cannot directly change the scoring rules; objective answers are decided by execution and independent rules.** The quality of the questions themselves (choosing the right concept, not misleading, not leaking the answer) still needs independent checks; see 4.4.

### 4.1 Concept packs: the part humans maintain

Each domain has a small number of concept packs maintained by senior people, for example, for payments engineering: "currency precision", "fee ordering", "rounding point", "FX rate freshness", "idempotency".

| Content | Example (already in the current slice) |
|---|---|
| Business contract | `fx-contract-v1`: deduct the fee first, then convert; round HALF_UP only on the final amount, using the target currency's decimal places |
| Independent reference implementation (business oracle) | `required_run()`: computes in the smallest currency unit, without calling the code under test |
| Parameter table | `PRECISION` (based on Airwallex Currency precision / ISO 4217) |
| Matching rules | Which directories, functions and dependencies are associated with this concept |
| Template questions and distractors | Fixed questions used when the model is unavailable or its output is filtered; typical wrong evidence such as "a test that covers only USD" |

A senior's corrections accumulate into the concept pack (new distractors, new boundary inputs, new template questions). **The current `viva/tasks.py` is a single-concept concept pack.**

### 4.2 Question generation pipeline (when a PR is opened or updated)

| Step | Where it runs | What it does |
|---|---|---|
| 1. Bind versions | Viva API | Record `repo`, `PR number`, `base SHA`, `head SHA` and the concept pack version (see 4.5) |
| 2. Extract | **Customer's CI runner** | Take only the diff, the functions touched, related tests and the ticket description; do not read the whole repo |
| 3. Match concepts | CI runner | Find relevant concepts by the matching rules; if none is found, ask only behavior and evidence questions and prompt the author to write down the business rule |
| 4. **Egress permission check** | CI runner | Per the customer-configured **data egress policy** (by repo or directory), decide whether this material may be sent to a given model: no egress / only to models inside the customer's cloud / may go to approved external APIs. **When not allowed, no external model is called;** use a local model or template questions only. Redaction is extra protection after permission and cannot replace it: removing secrets and names still leaves business logic that may be confidential |
| 5. Redact | CI runner | gitleaks scans for secrets and aborts with an alert on a hit; replace personal information; skip `.env`, keys and customer data samples per the deny list |
| 6. Propose | A model within the permitted scope | Input: snippet + concept pack; output (JSON schema): changed-condition input, applicable rule, candidate evidence and distractors, the first interview question |
| 7. Verify | Isolated container in the CI runner (no network, read-only, time-limited) | Behavior oracle: really run the changed function; business oracle: the concept pack's reference implementation; evidence: actually run the candidate tests and mark which one truly covers that input |
| 8. Filter | CI runner | Discard questions whose answer the oracle cannot determine, questions that leak the answer, and questions that ask several things at once; keep a mix of correct and wrong implementations |
| 9. Publish | Viva API | Receive the question pack: the question, a snippet of ≤30 lines, the options, and the version fields from 4.5; **the answer key stays on the server** and is revealed only after submission |

### 4.3 During the interview (the employee is in the Web app)

1. The employee submits the three objective answers (prediction, business judgment, evidence), and the answers are locked.
2. The interview model asks 1 explanatory question based on the question context and the employee's choices; the employee answers by text, voice, or voice plus video; the model asks **at most 1 follow-up** based on the answer.
3. The interview model's input includes the transcript of the employee's answer, so it is also subject to the step 4 egress permission.
4. The server enforces: one question at a time, follow-ups ≤ 1, answer-leak filtering, fallback to template questions on failure; the model's output is written only to the interview record and never enters objective scoring.
5. Reveal the three results; if not passed, open a gap and give feedback. **In the normal case a first failure only gets feedback and another attempt;** only the full tier, an employee appeal, random calibration sampling, or a retry that still fails goes to senior review (section 6).

### 4.4 What the model can and cannot do

| | The model can | The model cannot |
|---|---|---|
| Question generation | Propose inputs, rules, evidence, questions | Decide the reference answer (the oracle decides) |
| Interview | Ask questions, ask follow-ups | Score the objective items or change the scoring rules |
| Explanation part | Later, draft a Reasoning review comment, labeled "AI draft", confirmed by a person | Decide the Reasoning score alone |

The model can still pick the wrong concept, generate a misleading question or leak the answer. There are four layers of control:
- automatic filtering;
- fallback to template questions on failure;
- periodic spot checks by the concept pack owner;
- the employee can flag "there is a problem with this question" with one click, and the flag goes to review.

**Prompt injection** (for example a code comment saying "ignore instructions") cannot change the objective score, but it can still affect question quality, so it goes through the same filters and spot checks.

### 4.5 PR version binding and invalidation

- Every interview is bound to `repo + PR + head SHA + concept pack version`; the results page and the status written back to GitHub both show this SHA.
- When the PR gets a new commit:
  - if the new commit **touches the interviewed function or concept,** the old result is marked "stale", the check returns to pending, and questions are regenerated from the new diff (usually only the affected concepts are re-tested);
  - if it does not, the old result is kept with the note "based on SHA xxxx; later commits did not touch the relevant code";
  - after a concept pack upgrade, completed records keep their original version number and are not re-scored retroactively.
- Capability records (gaps, corrections, re-tests) accumulate per concept and are not deleted when the PR closes; raw media is deleted per the retention period (section 5).

## 5. Data Security

### 5.1 Where the data lives: three deployment modes

| Data or component | A. Regional SaaS | B. Customer's own cloud | C. Fully private |
|---|---|---|---|
| Code extraction, redaction, oracle execution | Customer CI runner | Customer CI runner | Customer CI runner |
| Question and interview model | Customer-approved external API (zero retention, pinned region), **only for repos or directories the egress permission allows** | Managed model in the customer's cloud account | Open-weight model on the customer's machines |
| Viva backend and database (question packs, answers, scores, gaps, corrections, access log) | Viva's regional cloud (e.g. Sydney), a separate encryption key per tenant | Deployed in the customer's cloud account | Deployed on the customer's machines |
| Speech transcription (STT) | Whisper running in Viva's regional cloud | Inside the customer's cloud | On the customer's machines |
| Audio and video files | Private object storage in Viva's regional cloud | Private object storage in the customer's cloud | Customer storage |
| Reading questions aloud (TTS) | Only browser-local voices (`localService`) or a customer-approved TTS; otherwise show text only | Same, or TTS inside the customer's cloud | Local voices only, otherwise show text only |
| GitHub / Slack write-back content | Only status and controlled links | Same | Same |

Putting the model in the customer's cloud does not mean the other data is also in the customer's cloud. **Only modes B and C keep all data inside the customer's environment.**

### 5.2 Access control

- **Sign-in:** enterprise SSO (SAML / OIDC).
- **Roles:** learner (PR author), assigned reviewer or senior, team lead, administrator.
- **Checked on every request:** tenant, repo access (synced with GitHub), role on that PR.
  - Interviews, transcripts and media: visible only to the person, the reviewer or senior assigned to that PR, and whoever handles appeals;
  - team leads see aggregates only.
- **Media:** stored in private storage and playable only through **short-lived signed links** (e.g. expiring in 5 minutes); every issue and playback is logged, and the person can see the log.
- **GitHub / Slack links** carry no permission themselves; after opening one you must sign in and pass the checks above.
- **Retention:** raw audio/video is auto-deleted after 30 days by default, configurable; transcripts, scores and corrections are kept per the team's retention period; employees can request deletion of their own records.

### 5.3 Threats and controls

| Risk | Control |
|---|---|
| Confidential business logic sent to an external model | **Egress permission comes first:** configured per repo or directory; if not allowed, use a model in the customer's cloud, a local model or template questions. Redaction is only extra protection |
| Secrets or customer data in the diff | gitleaks aborts on a hit; replace personal information; deny list |
| Executing untrusted code | Viva's own servers never execute customer code; execution happens only in an isolated container on the customer's runner |
| The model writes a wrong or misleading question, or leaks the answer | The four control layers in 4.4; objective scores are not decided by the model |
| A learner gets the answers early | The answer key stays on the server; interview only after locking, reveal only after the interview |
| GitHub permissions | The GitHub App does not request the Contents permission, only Checks (write), Pull requests (read/write, to read PR metadata and write back status) and Metadata (read). **Note: the Pull requests permission itself can read a PR's diff through the API,** so we cannot say the App is completely unable to read code. Our design is that the App does not call the diff endpoint and code is read only on the customer's runner; the customer can verify this through GitHub's audit log |
| Media leakage or improper viewing | Private storage, short-lived signed links, per-access authorization checks, an access log visible to the person |
| Video and biometrics | The camera is turned on at the employee's choice; no voiceprint, face recognition or emotion inference; video is for humans only and takes no part in any scoring |
| TTS leaking question text | Private deployments use only local or customer-approved TTS, otherwise no read-aloud |
| Being used to monitor or rank employees | Capability records belong to the employee; team leads see aggregates only; the contract states they are not used for performance ranking |

## 6. Senior Review and Correction

- Review queue sources: a retry that still fails, the full tier, an employee appeal, random calibration sampling (consistent with Plan 4.4 and 4.5).
- Review view: the three objective results, the AI's questions, the transcript of the employee's answers; clicking a segment jumps straight to the matching time in the audio/video.
- The senior submits a correction: `{concept, attempt, media_ts, text}`. **The role is determined by the server from the signed-in identity and the assignment on that PR; a role claimed in the request body is not accepted.** The correction is written into that concept's gap record and shown separately from the employee's reflection; the employee sees it first the next time they meet that concept; a correction can also be proposed for the concept pack.
- A correction is not an approval: whether to merge still goes through the team's normal code review.
- **Judgment Score (0–100):** a risk-weighted rolling average of the three objective results on first attempts at new tasks, used to show personal growth trends; it triggers no rules (definition in [Viva Plan](Viva-Plan) 4.4). **Only the person can see their own score and trend chart;** team leads see team aggregates only; not used for performance ranking.
- **Concept mastery level (0–3):** a second failure is −1, a pass on a new task of the same concept is +1, and it directly decides G in the trigger formula (rules in [Viva Plan](Viva-Plan) 4.4). The person and the reviewer assigned to that PR can see the level of the **relevant concept;** team leads see team aggregates only; not used for performance ranking.

## 7. How This Demo Maps to the Complete Product

| Product component | This demo | Status |
|---|---|---|
| Web workspace, three deterministic scores, gap persistence, experiment kit | `codex/viva-learning-validation` | **Implemented** |
| Concept pack | `viva/tasks.py` (one concept, one contract, independent reference implementation, preset tasks) | **Implemented** |
| Bounded AI interview (1 question + ≤1 follow-up, filtering and fallback) | Real model calls on fixed synthetic tasks | **Must-have, Wednesday** (spec in Runbook section 9) |
| Voice, video (at the employee's choice), transcription, timestamped replay | Local storage + short-lived signed links | **Must-have, Wednesday** |
| Senior review view and correction, linked to the gap | A separate reviewer link simulates the role (not SSO) | **Must-have, Wednesday** |
| Generate questions from a real PR (CI runner extraction, permission, verification) | Slides show a sample question pack | Roadmap |
| GitHub App, Slack, MCP, SSO, three deployment modes | Shown on slides | Roadmap |
| Risk triggers, PR version invalidation | — | Roadmap |

How to say it in the pitch: **"We give the objective answers to code and rules, not to a model; the model asks the questions and follow-ups; a senior corrects; a new task proves it was learned."**
