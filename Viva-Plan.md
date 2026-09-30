> **Version history (this page's view, oldest first; the full table is in [Home](Home))**
>
> | Version | Note | Changes |
> |---|---|---|
> | **v2** | Changes relative to v1 | Added competitors and positioning at the end of section 1; the flow changed from a straight line to four loops (4.1, 4.5–4.7); the demo script was rewritten around "predict first, then reveal" and "senior correction" (section 9); added voice, recording and data security (4.2 ④, 8, 13); added open decisions (14). Detailed research is in [Research: Competitors, Voice & Privacy](Research-Competitors-Voice-Privacy). |
> | **v3** | Changes relative to v2 | Adopted the team's main flow (risk × novelty × proficiency decides whether a defense is needed, the defense focuses on decisions, and passing reduces human review); the trigger became a three-factor score plus hard rules, in four tiers (4.3); the defense is named **Decision Defense**, 2–3 questions each: explain the decision, choose evidence, handle a changed condition (4.2 ③④); a failure lets the author retry once before the specific risk goes to a senior (4.4); demo, data model and judge Q&A updated to match. |
> | **v3.1** | Edit (wiki) | At most **two attempts** per defense: a first failure costs nothing, the author gets a gap report and studies, then makes a second attempt; **a second failure deducts** and hands the specific risk to a senior (3, 4.1, 4.4, 14). |
> | **v4** | Scope of this version | Fixed the behavior/business oracles and three-part scoring; gaps are really persisted and re-tested on a different artifact; a runnable experiment kit covers grouping, timing, blind-review export and reports. No human participants recruited yet, so no learning effect has been measured. Implementation and acceptance are in [Learning Validation](Learning-Validation). |
> | **v4.1** | Addendum (29 Sep evening) | Added [Product Architecture](Product-Architecture) (final product shape, generating questions from internal code, data security); voice answers and optional video are in Wednesday's scope (spec in section 9 of the [Demo Runbook](Demo-Runbook)), and experiment mode keeps transcription only; the retention-test interval is adjusted to the Thursday 12:00 deadline (section 11); several descriptions that disagreed with the current implementation were made consistent. |
> | **v4.2** | Scope locked (29 Sep evening) | This demo's **must-haves:** ① a bounded AI interview (after the objective answers are locked, ask 1 question from the task context and at most 1 follow-up based on the answer; the model does not score); ② voice, video and timestamped replay (the learner chooses whether to turn the camera on, but the recording capability must be implemented); ③ a senior replays in the review view and submits a correction linked to the gap; ④ a new-task re-test closes the gap. Spec and acceptance are in section 9 of the [Demo Runbook](Demo-Runbook). All formal answering happens on the Web, with GitHub and Slack only as entry points. Data-egress permission, data location under the three deployment modes, PR version binding and access control are in [Product Architecture](Product-Architecture). The experiment-mode protocol is unchanged (no AI interview or audio/video). |
> | **v4.3** | (29 Sep evening) | v3.1's "deduction" becomes **per-concept 0–3 mastery levels:** a first failure changes nothing, a pass on a new task of the same concept is +1, a re-test that still fails (the second failure) is −1 and goes to a senior; the level directly decides G and the next tier; the person and the assigned reviewer can see the relevant concept's level, managers see aggregates only, and it is not used for performance review (4.4). This demo implements the full logic. |
> | **v4.4** | (29 Sep evening) | Added the **Judgment Score** (0–100): the three objective results of first attempts on new tasks, risk-weighted, latest 10; each person sees their own growth trend, managers see team aggregates only, and it is not used for performance review (4.4). The demo shows the real session's per-attempt results plus a history trend chart clearly marked SYNTHETIC. |
>
> **This wiki is the authoritative entry point for the current documents.** v1–v3 were migrated from the plan branch; from v4 on, changes are committed directly to the standalone .wiki.git repository and old docs are no longer used to overwrite it.

# Viva — Detailed Plan (Airwallex PS1 "Getting Good")

> Status: **Main plan v4 — learning-validation slice** (29 Sep 2026 afternoon). This file is the single source of truth for the plan; slides and the demo follow it. Version history is in [Home](Home).
> One-line pitch: **"AI took the reps. Viva gives them back — inside the work you already do."**
> Subtitle: **"AI can do the work. Only you can defend it."**
> Positioning: turn completed work into verifiable practice: predict code behavior, check it against an independent business rule, choose evidence, record the correction, then re-test the same concept on a different task. Immediate transfer and delayed retention are reported separately.
> Differentiation hypothesis: cross-task concept re-testing and traceable evidence of ability. Competitors already have risk triggers and learning feedback, so we do not claim they only check and never teach.

---

## 1. The Problem

**The official written problem (verbatim):** "Every expert got good the same way: doing small, low-stakes work badly, over and over, with someone correcting them. Those are precisely the tasks that are being automated first… Design how a person becomes genuinely good at something when the beginner version of their work is already solved."

**How we frame the problem:**
- Entry-level work (small bug fixes, first drafts, hand-built models) used to be where "judgment got installed" in people (briefing: "it was where judgment got installed"). Once AI takes it over, new hires **deliver more and understand less,** which is the briefing's "You've shipped something you didn't fully understand".
- The risk five years out: something AI wrote goes wrong (the speaker's example: a bug costing millions a day), and nobody on the team can explain why it works the way it does, where it is wrong, or how to fix it.
- This kind of "shipped output that nobody can explain" has been called **comprehension debt** by others in the industry (Addy Osmani, O'Reilly Radar; cite the source when quoting, and do not say we coined it). Like technical debt it accumulates, and it only shows itself when something breaks.
- Hiring-side corroboration: the Stanford Digital Economy Lab (August 2026 update, US ADP payroll data) shows that employment of 22–25-year-olds in highly AI-exposed occupations is **about 19% lower** than the trend of peers in less-exposed occupations (Nov 2022–Jun 2026), mainly through **hiring fewer young people** rather than layoffs. The authors stress that this is a descriptive result, not a causal conclusion.
- The gym analogy (endorsed by the Airwallex speaker): AI lifts the weights for you, the task is done, and the muscle does not grow.

**Why existing approaches are not enough:**
- Courses and mentors: explicitly not wanted by the problem, and detached from real work.
- Using AI less, or banning AI: explicitly not wanted by the problem, and it also goes against a company's efficiency motive.
- Code review: it reviews the code, not whether the person understood; AI makes the number of PRs explode and reviewers can only skim.
- University written exams: can equally be written by AI.

### Competitors and positioning (added in v2)

PR comprehension quizzes already exist: SlopBlock, Gater, Reviewsaur. Checked against their websites on 29 Sep: SlopBlock skips low-risk changes and supports different strictness levels; Gater supports configurable scope and understanding tracking; Reviewsaur provides explanations and learning feedback. So we no longer use the comparison "competitors block every PR and only check, never teach".

Our differentiation hypothesis is: map errors to concepts → keep the correction → re-collect evidence on a different task → measure transfer and total cost together. Public material is not enough to confirm all competitors' internals; we do not treat "not disclosed" as "does not exist".
vivaproof already has a product called Viva; the naming is for the team to decide. The hackathon focuses on payment engineering, with AML and a university edition kept on the roadmap.

The detailed competitor table is in [Research: Competitors, Voice & Privacy](Research-Competitors-Voice-Privacy).

---

## 2. Target Users

| Role | Who | What they want |
|---|---|---|
| **User (primary)** | A junior payments engineer who uses AI in daily work (the current slice) | Keep using AI to move faster, while really getting stronger and not being exposed the first time something breaks |
| **Buyer** | Engineering manager, compliance or operations lead | Deliverable speed; controlled risk; proof that "human in the loop" is real |
| **Beachhead** | Fintech payment engineering: currency precision and rounding; AML stays on the roadmap | For changes that touch money, "someone really understands" matters, otherwise an incident is very costly |
| **Secondary market** | Universities (oral-exam-style assessment) | Confirming that students really learned in the AI era |

**Persona (for the demo):** Mia, a graduate engineer four months into a payments company. With AI she ships more PRs in a day than her seniors did in a week back then, but the first time she is on call and hits an FX rounding incident, she cannot say what went wrong.

---

## 3. How the Plan Meets the Problem's Hard Constraints

| Problem constraint | v4 approach and evidence boundary |
|---|---|
| Learning has a time cost | Measure the whole flow's wall time, retries, interruptions and human review time; do not substitute "a single defense ≤ 5 minutes" for a total-cost proof |
| Friction must not become a filter that screens out weaker people | Allow safe mistakes and specific feedback; do not treat a mandatory gate as value in itself, and do not automatically reduce code review because practice was passed |
| Not another course or tutor | Practice and correction happen in short tasks tied to real work, with no extra classes |
| Not using less AI | Both groups may use AI in work and practice; the short assessments give the same references and a calculator and no live AI, used only to observe individual performance, and protocol deviations are recorded honestly |
| Shortcuts should have a perceivable cost | Whether understanding reduces later debugging/review cost is a hypothesis to validate; we do not yet claim time saved |
| Getting it wrong and being corrected | Actual execution corrects the behavior prediction; the independent business rule corrects the requirement judgment. A first failure does not downgrade: the person gets a gap report, studies, then makes a second defense on a new task of the same concept; a second failure lowers that concept's mastery by 1 level, makes practice more frequent, and goes to a senior (v4.3, see 4.4). The learner's reflection is not passed off as a senior's human review |
| Repeated practice | Gaps are really saved and close only when a re-test on a different artifact passes; the demo's immediate transfer is not passed off as multi-day retention |

---

## 4. How the Product Works

### 4.1 Full product flow (roadmap; the runnable scope for this round is in 4.6 and Learning Validation)

v3 adopted the team's main flow (a "risk × novelty × proficiency" score decides whether a defense is needed, the defense focuses on decisions, a pass updates the understanding evidence while normal review remains, and a failure hands the specific risk to a senior) and added two things: **trigger tiers** (4.3) and **two defense attempts** (4.4: a first failure leaves the level unchanged, the person gets a report and studies, then defends again on a new task of the same concept; a second failure lowers that concept's mastery by 1 level, v3.1 / v4.3). v2's four loops remain in the background.

```
Employee finishes the task using any AI
        ↓
System reads: ticket, output (diff / decision), test results, change scope (optional: AI conversation log)
        ↓
Check high-risk hard rules first, then low-risk exemptions such as pure formatting; dependency/lock files are not auto-exempt
        ↓
Trigger score S = risk R × novelty N × proficiency gap G (1–3 each) + hard rules
and tell the employee "why it triggered and how far from a lower tier"
        ↓
 ┌────────────┬──────────────┬─────────────────────┬──────────────────────────┐
No defense S≤3   Light 4–8       Standard 9–17          Full 18–27
Submit normally  1 question     Decision Defense       Decision Defense
(5% random       quick answer   2–3 questions,         + senior must view the
 spot check)     on the Web     2–5 minutes             review summary
                 └──────────────┴──────────┬──────────┘
                                           ↓
               Decision Defense: ① explain the decision ② choose evidence ③ handle a changed condition
               (③ predict first, then tests / sandbox reveal)
                                           ↓
               System runs the tests and produces a review summary (= PR description / decision record)
                                           ↓
              ┌────────────────────────────┴────────────────────────────┐
            Pass                                              First failure (level unchanged)
              │                                                         │
   Keep normal review and provide evidence (see 4.4)          Gap report → person studies → second defense
   Update that ability record → likely lower tier next time      │ pass → same as left   │ second failure still
                                                                                        ↓
                                            That concept's mastery −1 level (practice more frequent)
                                            The specific risk (question, exact words, code line, recording clip) goes to a senior
                                            Senior: writes a one-line correction (back to the person's ability record)
                                                    + decides pair-fix / vouch and release / send back

Background loops: spaced re-test (due concepts are added to the next defense) · ability profile · comprehension-debt map · incident replay (roadmap)
```

### 4.2 Details of Each Stage

**① Ingest**
- The output itself: code diff, decision document, spreadsheet or model.
- Context: the ticket or requirement description.
- Optional: the conversation log with the AI, used to judge which parts were written by AI and to focus the follow-ups.

**② Capability profile**
- A task can belong to several capability types at once, with weights, for example "build 0.6 + decision 0.4".
- The classification decides how many questions each capability type gets.

**③ Question planner**
- Each question carries three attributes: the capability type it tests, the follow-up move, and the anchor (which line or conclusion of the output it corresponds to).
- **Executable outputs:** keep a behavior oracle (the code's actual output) and a business oracle (an independent requirement/reference implementation) separately. A mismatch between the two is a business defect, and does not directly mean the predictor did not understand. This round executes only reviewed fixed functions, and does not execute uploaded or model-generated code.
- Non-executable outputs (decisions, writing): scored with the logic-closure checklist and rubrics (see section 5).
- The number of questions is set by tier (v3): light 1 question; standard and full 2–3 questions, kept within 2–5 minutes. At most 1 follow-up per question.

**④ Defense: Decision Defense (Interview agent)**
- **Three question types (v3):** every task is defended as a set of decisions, code tasks included (for example "why round at this step").
  1. **Explain the decision** (always): "Why did you handle X this way?" The employee answers in their own words.
  2. **Choose evidence** (always): the system lists 4–6 candidate pieces of evidence (test cases, logs, code lines, documents or regulatory clauses), mixed with irrelevant ones or ones that do not support the conclusion. The employee picks the 1–2 that support their conclusion and says in one sentence why. Benefits: it does not depend on eloquence or English; it has a reference answer and can be scored automatically; it also shows whether the person really looked at the tests.
  3. **Handle a changed condition** (always in the standard and full tiers): the condition changes (for example the currency becomes JPY); **write the prediction and confidence first, then tests or the sandbox reveal the result.**
  - The light tier asks only 1 question: for executable outputs, type 3 first, otherwise type 2.
- **Predict first, then reveal (the core v2 interaction):** prediction and counterfactual questions are always "you state the result first (plus a confidence value), then click run". After the sandbox produces the real result, it is shown side by side with your prediction. This judges only the behavior prediction; the independent business contract is checked next. A run result is not the business ground truth.
- **Bounded AI interview (v4.2, must-have for this demo):** after the three objective answers are locked and before the reveal, the model asks 1 explanatory question based on this task's context and the learner's choices, and at most 1 follow-up based on the answer. One question at a time, the follow-up cap, the answer-leak filter and fallback to template questions on failure are all enforced in server code; the model does not score and does not change the scoring rules. Spec in [Demo Runbook](Demo-Runbook) 9.2.
- Text, voice and voice plus video are all valid ways to answer, on equal footing. **Status (v4.2): voice, video and timestamped replay are must-haves for this demo; the camera is off by default and turned on by the learner.** Demo mode keeps audio/video for a senior to replay; the experiment-mode protocol is unchanged and adds no audio/video. Design points:
  - STT (speech to text): push-to-talk → browser `MediaRecorder` records → backend **local** faster-whisper transcribes (audio is not handed to a third party; `initial_prompt` hints terms such as JPY, KWD, ISO 4217). Chrome's default Web Speech is not used because it sends audio to the cloud.
  - TTS (text to speech): use only the browser's **local voices** (`SpeechSynthesisVoice.localService`) or a customer-approved TTS; otherwise do not read aloud. The browser's remote voices send the question text to a third party, and the question text itself is sensitive data. **The question text is always shown on screen.**
  - **One question at a time, checked in code,** not just by the prompt (the lesson from the NYU voice-oral study).
- **Adaptive:** if the answer is too shallow, dig one level deeper (from v3 at most 1 follow-up per question, keeping it within 2–5 minutes); if the answer is already deep, skip to the next question.
- Give specific feedback during practice; during assessment both sides get no reveal. The confidence value is recorded separately and does not replace correctness scoring.
- Ask the answerer to state a confidence value (low/medium/high) on each question, used for calibration.

**⑤ Grader**
- **The three objective items (Behavior / Requirement / Evidence) are scored by deterministic code,** not by a model.
- The explanation part (Reasoning) is currently scored by human reviewers who do not know the grouping. If a model is later used to **assist** in drafting a Reasoning review, its prompt is separate from the interview model, every comment must cite the original answer and be labeled "AI draft", and a person confirms it; the model does not decide the score alone.
- Specific rules are in section 5.

**⑥ Output**
- **For the individual:** a comprehension-gap report (what was not understood, pointing at a specific place in the output), plus changes in the ability profile and a list of gaps awaiting re-test.
- **For the senior:** the segments needing review (with recording timestamps), see 4.5.
- **For the team (roadmap):** a review summary. AI can already write PR descriptions, so the value here is not "saving the writing of a description" but that the summary carries the answerer's own judgment, the evidence they chose and the three scores.
- **For the organization:** a comprehension-debt map showing which modules and decisions currently have nobody who can explain them, plus the team-level distribution of ability.

### 4.3 Trigger Policy (roadmap, not in the current slice; ability thresholds still need calibration)

The team's original idea: if the task is simple, the risk low and the employee proficient, skip the defense; if the task is large and complex, the risk high and the employee not proficient, trigger a defense. v3 turns this into a rule set that **can be computed automatically and explained to the employee.**

**Step 0: exemptions (not scored)**
Check high-risk hard rules first, then decide on exemptions; lock files, dependency upgrades or documentation suffixes cannot bypass risk. This rule engine belongs to the later full product and is not implemented in the current slice.

**Step 1: three factors, 1–3 points each, computed automatically with reasons attached**

| Factor | 1 point | 2 points | 3 points | Data source |
|---|---|---|---|---|
| **Risk R:** how costly is a mistake | Internal tools, copy text; a feature flag can switch it off at any time | Ordinary business logic; public API changes; spans several modules | **Money flows** (FX, fees, clearing and settlement, ledger); authentication and permissions; personal information; compliance rules; irreversible data migrations | A team-configured **risk map** (directory or file → level, written like CODEOWNERS); change scope; whether the changed lines are covered by tests |
| **Novelty N:** how new this is to this person and this code | This person has changed this module and similar changes have passed a defense | Familiar module with a new way of changing it, or the reverse | First time touching this module; introducing a new dependency, new external interface or new style | git history; ability record |
| **Proficiency gap G:** proficiency inverted | The concept is at mastery level 3 (see 4.4) | The concept is at mastery level 2 | The concept is at mastery level 0 or 1 (no record, recently not passed, or after a second failure) | Defense records. **Computed per domain;** a long time without new records automatically lowers it by one level |

Why G is per domain: a veteran front-end engineer touching clearing and settlement code for the first time is still treated as a beginner in the payments domain.

**Step 2: score S = R × N × G (1–27), in four tiers**

| S | Tier | What happens | Time |
|---|---|---|---|
| 1–3 | **No defense** | Submit normally; about 5% get a random light question (to prevent gaming and to calibrate scoring) | 0 |
| 4–8 | **Light** | 1 question; enter the Web app from the PR check or a Slack reminder link (answers are not given in comments or Slack) | About 1 minute |
| 9–17 | **Standard** | Decision Defense, 2–3 questions | 2–5 minutes |
| 18–27 | **Full** | Standard + a senior looks at the review summary **whether or not it passes** | 2–5 minutes, plus 1–2 minutes for the senior |

Multiplication rather than addition: any one very low factor pulls the score down (a proficient employee making a familiar low-risk change is almost never bothered); when all three are high the score rises sharply.

| Example | R × N × G | S | Tier |
|---|---|---|---|
| A proficient employee edits internal tool copy | 1 × 1 × 1 | 1 | No defense |
| A proficient employee edits fee logic they know well | 3 × 1 × 1 | 3 | The score says no defense, but the hard rule requires at least **light** (see below) |
| A moderately proficient employee changes ordinary business logic in a new way | 2 × 2 × 2 | 8 | Light |
| A veteran front-end engineer's first change to clearing and settlement | 3 × 3 × 3 | 27 | Full |
| Mia (4 months in) first change to the fee function | 3 × 3 × 3 | 27 | Full |

**Step 3: hard rules (override the score)**
- **R = 3** (money flow, security, irreversible): at least light. It is both a check and audit evidence.
- **A spaced-review concept is due:** add 1 question to this defense; when this change has no defense, push 1 separate light question.
- **Manually designated by the team:** for example on the eve of a release, some changes always get a defense.
- **Anti-splitting:** breaking a large change into many small PRs to push the score down? R and N are computed from this person's **cumulative changes** in the same module over the last few days.

**Step 4: transparency to the employee**
When a defense triggers, tell the employee why and how far they are from a lower tier. For example: "This trigger: settlement/ is a high-risk path (R3); this is your first change to this module (N3); you have no record yet in 'build · payments' (G3). You will need to add transfer evidence on an independent task later; when the tier drops must be calibrated by a pilot." This makes "understanding = faster" visible, and makes the cost of shortcuts visible too.

**Deliberately left out of the formula: how much AI wrote.** Detection is unreliable and would encourage employees to hide that they used AI; the problem also explicitly does not want "use less AI". We look only at risk, novelty and whether the person has already proved they understand.

**Non-code tasks (for example an AML alert) apply equally:** R looks at the amount, the customer risk level and whether a reporting deadline is involved; N looks at whether the person has handled this typology; G looks at their record in "review · compliance".

### 4.4 Handling Results (v3)

**Pass: update this round's evidence, keep normal code review**
- Passing a comprehension question does not prove the whole PR is correct; none of R1–R3 automatically cancels review because of it.
- Whether the summary saves reviewer time has to be validated by a pilot.
- A light question updates only the dimension it directly tested and does not infer a whole L3/L4 ability.

**Failure: two defense attempts (v3.1)**
1. **First failure: level unchanged.** The person gets a gap report (which question, which sentence of the answer, which line of code), goes to study and understand (reading docs, asking an AI or a colleague are all fine), then makes the second defense on a **new task of the same concept** (redoing the original question does not count).
2. **Second attempt passes:** handled per the "pass" rules above, and that concept's mastery goes up by 1 level.
3. **Second attempt still fails: that concept's mastery drops by 1 level** (rules in "Concept mastery levels" below), so similar changes are more likely to trigger next time and at a higher tier. The **specific risk points** also go to a senior, including the question, the exact words of the answer, the code line and the recording clip (4.5). The senior does two things:
   - writes a one-line correction that goes back into the person's gap report and ability record, forming the learning loop;
   - decides the next step: pair-fix, vouch and release, or send back.
4. The full tier has one more rule: whether it passes or not, a senior looks at the review summary (4.3).
5. The answerer may appeal the scoring (including a downgrade), and a person reviews it.

**Why two attempts, with the downgrade only on the second:** the first failure is exactly the "botch it and get corrected" the problem asks for and should not be penalized, otherwise employees will avoid difficult tasks; if they still do not understand after getting the report, it is not necessarily a shortcut, it may be a knowledge gap, which shows **more practice or human support is needed:** so a second failure makes that concept's practice more frequent and hands it to a senior. Nor does a single failure go straight to a senior, otherwise the senior becomes a bottleneck and the employee skips the "work it out yourself" step.

**Concept mastery levels (v4.3, must-have for this demo)**

v3.1's "deduction" is made concrete as **a 0–3 mastery level per concept.** There is no total score and no ranking across concepts.

| Level | Meaning | Maps to G | Extra effect |
|---|---|---|---|
| 0 | Needs more practice or human support (after a second failure) | G3 | Similar changes get **at least the standard tier;** re-test is scheduled earlier (e.g. within 2 days in the product; in the demo the next question appears immediately) |
| 1 | Not yet shown (the starting point for a new concept) | G3 | — |
| 2 | One piece of transfer evidence on a new task | G2 | — |
| 3 | Several pieces of transfer evidence, and recent | G1 | A long time without new evidence drops it back to level 2 (reusing 4.3's expiry downgrade) |

| Event | Level change |
|---|---|
| First failure | **Unchanged** (no penalty) |
| Passing a re-test on a **new task of the same concept** | +1, maximum 3 |
| Re-test still fails, i.e. the "second failure" | **−1**, minimum 0; also goes to a senior |
| Redoing the original question | Unchanged, and cannot close the gap |
| Appeal upheld | A person cancels this downgrade |

- The "second defense" is the **re-test on a new task of the same concept,** reusing v4's gap mechanism.
- **Visibility:** the person sees each concept's level and the reason for each change; **the reviewer or senior assigned to that PR** can see, during review, the level and reason for change of the **concept relevant to this review,** and no other concepts. Managers see team aggregates only, such as the distribution of people across levels, and no individual's level. **Not used for performance ranking,** consistent with section 5.3 of [Product Architecture](Product-Architecture).
- **Projected tier for the next change of this kind** = R × N × G (at the current level), shown on the result page to make "understanding = faster" visible.

**Judgment Score (v4.4): measuring "when working with AI, is your own judgment getting stronger"**

After AI finishes the work, what a person contributes is judgment: seeing what it is doing (Behavior), judging whether it meets the business rule (Requirement), and providing evidence (Evidence). The Judgment Score aggregates performance on these three items on **tasks the person has not seen** into a single 0–100 reading.

| Design point | Rule |
|---|---|
| Scoring unit | Count only the **first attempt on a new task.** Retries, replays of the original question and experiment-mode answers do not count |
| Single-attempt score | Number of the three items answered correctly ÷ 3 |
| Weighting | Weighted by the task's risk R (1–3) |
| Aggregation | Weighted average of the latest 10 qualifying attempts × 100; with fewer than 5 attempts, show "insufficient evidence (n/5)" |
| Confidence calibration | Separately show the share of the latest 10 that were "high confidence but wrong", not mixed into the total score |
| Trend | One point recorded after each qualifying attempt, drawn as the person's own growth curve; the comparison on the home page is "you 4 weeks ago", not other people |
| Difficulty adjustment | Roadmap: adjust by question difficulty once there is enough data (like chess ratings: a correct answer on a hard question adds more). Not in the hackathon version |

- **Division of labor with mastery levels:** mastery levels are per concept and decide what to practice next and how often; the Judgment Score is the overall reading, used only to see the trend, and **triggers nothing.**
- **Visibility:** each person can see only **their own** score and trend chart. The assigned reviewer sees the relevant concept's level, not the score. Managers see team aggregates only, such as changes and distribution of the team median, and no individual's score or curve. **Not used for performance ranking;** if the roadmap's Understanding Passport uses it, the employee decides whether to share it.
- **The score itself needs validation:** its agreement with human blind review has to be checked in the pilot; its relationship with rework and incident rates needs long-term data and is not claimed for now. The experiment's primary metric, "objective score 0–6 on the two transfer questions", is this score at group level, so the human experiment can also check its discriminating power on a small scale.


### 4.5 Loop A: Senior Correction (v4.2: this demo builds a minimal version; "30 seconds" remains a target to be measured)

- The gap report is also pushed to the designated senior. On each gap the AI marks the **original answer and the recording timestamp,** and the senior clicks once to jump to that segment (Whisper provides segment timestamps).
- The senior writes a one-line correction or addition, for example "rounding digits must be looked up by currency in ISO 4217, not hard-coded". This sentence:
  - goes into the answerer's gap report and ability profile;
  - accumulates in that domain's question bank so the Planner can use it next time it generates questions.
- This fills in the "someone correcting them" of the problem statement. How much senior time it actually takes still needs timing, and cannot be treated as a confirmed saving.
- **Positioning of audio and video:** evidence for humans only, never part of AI scoring. A senior can open it in only four cases: a retry still failing, the full tier, an appeal by the answerer, and random sampling for scoring calibration. Every view is logged and the answerer can see it. Video is off by default (see the privacy row in section 8).

### 4.6 Loop B: Real Cross-Task Re-test (v4 local slice)

- Gap states: open → awaiting_transfer → closed. Saves the concept, the original task and artifact hash, the wrong dimension, the correction, the time and the new-task evidence.
- Data is persisted to SQLite and kept across refresh/restart; redoing the original question cannot close a gap.
- After the correction is recorded, all three objective dimensions must be correct on the same concept and a different artifact; on failure it stays or reopens.
- The current demo is immediate transfer JPY → KWD → BHD; it is not disguised as days having passed. The correction record here is the learner's reflection, not a senior's evaluation.
- The human experiment separately sets a retention assessment at least 24 hours later, with the server checking the due time; immediate assessment and retention are reported separately.
- Running, evidence and limits are in [Learning Validation](Learning-Validation).

### 4.7 Loop D: Incident Replay (roadmap, not built at the hackathon)

- When something breaks in production, pull up the defense records of the related change: who answered what at the time, what was answered correctly, and what was never asked.
- The incident itself becomes a defense question pushed to everyone on the team who has touched the module.

---

## 5. Capability × Follow-up Matrix and Scoring

### 5.1 Follow-up Moves (general)

| Move | Example phrasing |
|---|---|
| Walkthrough | Explain it end to end, from input to output |
| Justify | Why did you do it this way? What is the basis? |
| Counterfactual | If X changed, what would the result be? |
| Ablation | If this section were deleted, what would happen? |
| Predict | Given this new input, what is the output? (can be verified by execution) |
| Challenge | The AI takes the opposing side: "I think option B is better because…" How do you respond? |
| Transfer | Does it still hold in another scenario (another currency, another kind of customer)? |

### 5.2 Follow-up Focus by Capability Type

| Capability | Core test | Typical follow-ups |
|---|---|---|
| **Decision** | Basis for judgment + logical closure | What are the goal and constraints? Which options did you consider and why did you rule them out? What evidence would change your mind? Where would a mistake show up first? How do you roll back or stop the loss? |
| **Build/implement** | End-to-end understanding | How does the data flow? What if line X were deleted? For this input, what is the output? Where are the boundary conditions? |
| **Debug/diagnose** | Root cause vs symptom | Is this the root cause or a symptom? How would you verify your hypothesis? If the log looked different, what would you check next? |
| **Analyze/model** | Assumptions and sensitivity | What is the most critical assumption? Which input changing by 10% matters most? Is this order of magnitude reasonable? |
| **Review/compliance** | Risk identification | Why release or block? Which risk signal did you see? What information is still missing? |
| **Write/communicate** | Core argument | State the conclusion in one sentence. Who is the audience? Which paragraph costs least if deleted? What is the other side's strongest rebuttal? |

### 5.3 Three-Part Objective Scoring and Independent Human Scoring (v4)

| Dimension | Question judged | Source of the reference answer | Score |
|---|---|---|---|
| Behavior | What does the current code actually output? | Real computation on a trusted fixture | 0/1 |
| Requirement | Does the output meet the explicit business rule? | The independent contract and the reference result from a different algorithm implementation | 0/1 |
| Evidence | Which test directly supports the conclusion? | The pre-reviewed correspondence between evidence and target scenario | 0/1 |
| Reasoning | How do the rule and the evidence lead to the conclusion? | A mentor who does not know the grouping or machine scores | 0–2, reported separately |

JPY example: the code outputs 119928.09, the business requires 119928. Predicting the former earns the Behavior point; still believing it meets the rule earns no Requirement point. Predicting the business-expected value does not mean the wrong implementation was understood.
The line that closes a gap is all three objective items correct on a different artifact, which indicates only immediate-transfer evidence for that concept. Human explanation is still marked human_review_pending; it is not converted into expert ability or permission to merge into production.

Synthetic contract v1: the fixed fee is in AUD, deducted first and then converted; Decimal arithmetic; only the final amount is rounded HALF_UP to the target decimal places. This is not a statement about all real Airwallex business rules.

### 5.4 Logic-Closure Checklist for Decisions (7 items)

1. Goal
2. Constraints
3. Alternatives
4. Reasons for the trade-off
5. Evidence
6. Falsification condition (under what circumstances I would change my mind)
7. Rollback or stop-loss

The grader judges item by item whether each is present and checks whether the items chain together: the conclusion must follow from the evidence, and the falsification condition must correspond to the evidence.

### 5.5 Other Signals
- **Consistency:** whether earlier and later answers contradict each other.
- **Confidence calibration:** high confidence with a wrong answer is flagged separately. These people are the most dangerous and most need correcting.
- **What we do not score (v2):** we do not infer "confidence, nervousness, or lying" from expression, tone or speaking speed, and we do not score accent or fluency. Only content is scored. Reason: EU AI Act Article 5(1)(f) already prohibits using AI to infer emotions from the face or voice in workplaces and education; and scoring on performance would favor people who are eloquent and good at English, going against the promise in section 3.

---

## 6. AI Use and the Limits of Measurement

The current slice does not claim to prevent answering by proxy. Anchoring on the output, counterfactuals and re-tests add measurement information, but none can guarantee that an answer was produced independently by the person.

In the human protocol both groups may use AI during practice; the short assessments uniformly disallow live AI use but allow looking up the same business rules, using a calculator, or running locally. The facilitator explains that this measures individual transfer and is not advocacy for using less AI at work. Participants may tick protocol deviations; the report keeps these records and the researcher interprets them.

The fixed tasks in the current public repository suit a small facilitated trial and do not suit high-stakes exams; anonymous scores are not used to rank people or to make decisions about releasing real PRs.

---

## 7. Learning-Science Basis

- **Self-explanation effect:** having learners explain to themselves or to others markedly improves understanding (Chi et al., 1989).
- **Retrieval practice or testing effect:** being questioned and having to recall actively consolidates memory better than rereading (Roediger & Karpicke, 2006).
- **SOLO taxonomy:** from recitation to transfer, used to grade the depth of understanding (Biggs & Collis, 1982).
- **Spacing effect (v2):** for the same amount of practice, spreading it over different times is remembered better than concentrating it in one sitting (Cepeda et al., 2006 meta-analysis). Corresponds to Loop B.
- **Hypercorrection effect (v2):** content answered wrongly with high confidence and then corrected is actually remembered better (Butterfield & Metcalfe, 2001). Corresponds to "report confidence first, predict first, then reveal".
- **Feasibility and pitfalls of AI voice oral exams (v2):** an NYU study gave 36 undergraduates an AI voice oral exam at about US$0.42 per person; after three models deliberated, scoring agreement was α=0.86. But 83% of students found it more stressful than a written exam, international students reported difficulty expressing themselves under time limits, and asking several questions at once overloaded people (Ipeirotis & Rizakos, 2026). So we put text and voice on equal footing and ask one question at a time.
- **Universities are already moving toward oral exams:** the University of Sydney's "two-lane approach" lists supervised assessments such as oral exams as the secure lane; TEQSA's *Assessment reform for the age of artificial intelligence* (2023) also recommends assessments at the course level that can confirm "the student really learned".
- Viva in effect moves what universities are adopting into the workplace's day-to-day delivery flow.

---

## 8. Technical Architecture (v4 current implementation)

| Layer | Current implementation | Boundary |
|---|---|---|
| Frontend | Static HTML/CSS/JavaScript | Text-only demo, experiment, feedback, re-test, resume/delete session |
| Service | FastAPI / Uvicorn | Local 127.0.0.1; submission, server-side timing and phase control |
| Scoring | Python Decimal, two independent algorithms | No LLM calls; behavior, business and evidence scored separately |
| Storage | SQLite | studies, sessions, attempts, events; gap persistence |
| Experiment tooling | CLI | Balanced random allocation, blind-review CSV, anonymous result report; no public admin API |
| Verification | unittest + Chrome / Playwright | Oracle, state machine, timing, isolation, persistence and browser flow |

No real GitHub PRs are connected, no untrusted code is run, and no customer data is collected. **Wednesday must-haves (not yet implemented):** the bounded AI interview, voice and video with timestamped replay, and the senior review view and correction (see section 9 of the [Demo Runbook](Demo-Runbook)). Generating questions from real PRs, a general sandbox, the risk engine, the GitHub App, SSO and multi-domain scoring are later product scope.

For the **complete product shape and data flow** see [Product Architecture](Product-Architecture): the core is a Web workspace, with the GitHub App, Slack and an MCP server as entry points; when generating questions the LLM only proposes, and the behavior oracle and business oracle are verified in the customer's own CI runner; the current `viva/tasks.py` is a single-concept "concept pack".

---

## 9. Demo Script (about 3 minutes, inside the full 7-minute presentation)

> v4.2: below is the text-only main line that the **current code** can run. Once the AI interview, audio/video and senior correction are implemented and pass acceptance, the main line switches to [Demo Runbook](Demo-Runbook) 9.5 (about 3 min 30 s); this version remains as the fallback.

1. Make the JPY ticket's amount, fixed fee, rate, target decimal places and rounding rule explicit.
2. Predict the actual output 119928.09, but wrongly judge that it meets the rule and choose a test that covers only USD.
3. Show the real output and the independent business requirement 119928; Behavior is correct, the other two need review, and the gap is open.
4. After saving the correction/reflection, move to the new KWD task; the gap is awaiting_transfer.
5. Answer all three correctly on the new artifact and the gap closes; the record is still there after refresh.
6. Show the entry to the fair experiment: normal self-review control, same materials/same time, unseen tasks, return after 24 hours, blind review and the full time cost.

Neither the functional demo nor the automatic simulation can be treated as human learning effect. AML and a simulated ability-growth dashboard are not part of the current main line.

---

## 10. Fair Small Experiment (kit ready, human data awaiting recruitment)

The full protocol and run commands are in [Learning Validation](Learning-Validation).

**Evidence scope (v4.2):** the experiment includes no AI interview and no audio/video, so it validates the "predict → feedback → transfer" learning mechanism and cannot directly prove that the AI interview, video or senior correction itself works. Report it within that scope.

- 8 or 12 consenting participants; blocks of 4 balance A/B and the two task forms. The control group is not asked to be deliberately careless.
- A: normal AI-assisted self-review, freely looking at the same code, contract, tests and reference explanation, and writing an ordinary review note.
- B: same materials and time; commit to a prediction first, then see feedback and write a reflection.
- After the baseline there is the same 6-minute practice window, then two unseen transfer tasks; both correct and wrong implementations appear, to avoid always choosing the bug.
- Each assessment task has a 4-minute cap; references, a calculator and local execution are allowed, but no live AI. Protocol deviations, interruptions and timeouts are recorded, and data is not silently deleted.
- After at least 24 hours, new retention tasks; assessment feedback is delayed equally for both groups.
- Primary metric: objective score 0–6 on the two transfer questions; also report baseline 0–3, the standardized change and per-person data. Blind-reviewed Reasoning is reported separately.
- Cost: wall time from the first question to the completion of the immediate assessment, including practice, feedback, waiting and retries; human review_seconds is listed separately, and person-hours are summed when complete. Timeouts, missing data and withdrawals are reported honestly.
- With n=0 the mean is null; synthetic QA is labeled SYNTHETIC and no learning effect is derived. A small sample is only exploratory, and we do not claim long-term professional ability, fewer incidents or commercial ROI.

---

## 11. Timeline and Roles (corrected per the official briefing)

| Deadline/time | Work |
|---|---|
| Wednesday 30 Sep 12:30 | Pre-screen: Slide 1 overview; Slide 2 Tech & Progress (technology, what is done, Day 3 MVP); Slide 3 optional flow/UI. A competitor chart must not crowd out required items |
| Wednesday development/validation time allowed | Core features, recruitment and consent, first-round baseline/practice/transfer |
| Thursday 1 Oct morning | Necessary re-tests, blind review, retention tests that are due, code freeze |
| **Retention-test interval (v4.1)** | The default 24-hour interval requires the first round to finish **before Wednesday 11:00** to make the Thursday 12:00 deadline, which clashes with the pre-screening. If the first round is on Wednesday afternoon, use a 16-hour interval: for example, Wednesday 15:00–18:00 first round → Thursday 07:00–10:00 retention test → report out by 11:30. **The code needs to change first:** `viva/cli.py` enforces `delay_seconds ≥ 86400` for human studies, so an explicit parameter must be added (for example `--overnight`, allowing ≥ 57600 seconds and writing the actual interval into the report); it cannot be bypassed with `--synthetic`, otherwise human data would be labeled synthetic. State the actual interval in the report, and do not call it "24-hour retention" |
| **Thursday 1 Oct 12:00** | **Final submission;** do not schedule development or putting results into the slides for the afternoon |
| Thursday 13:30 onward | 7-minute presentation + 3 minutes of Q&A |

The briefing's pre-screening text mistakenly writes 30 Sep as Tuesday; the date and schedule correspond to Wednesday. If the organizers issue a formal update, follow the latest notice.
Priority: scoring contract → real gap re-test (done) → **three parallel tracks on Wednesday: AI interview / audio-video and replay / senior review and correction** (accepted on Wednesday night per Runbook 9.6) → experiment and blind review → record backup videos, code freeze. AML, the manager dashboard and the Passport stay on the roadmap.
Suggested roles: implementation and verification, reference-answer review, experiment facilitator, blind-review mentor, pitch; there are no records yet of human recruitment or mentor scoring.

---

## 12. Scale and Vision (responding to "can it leave Melbourne")

- **Not dependent on location:** pure software connecting to globally common development and work tools (GitHub, Jira, Slack); supports multilingual defenses, suited to multinational teams and teams with many immigrant employees.
- **Product shape (v4.1):** Web workspace + GitHub App (primary entry) + Slack + an MCP server (lets employees view gaps and request practice inside the AI coding tools they use, but provides no channel for answering). The three deployment modes (regional SaaS, customer's own cloud, fully private) are in [Product Architecture](Product-Architecture).
- **Domain packs:** the capability × follow-up matrix can be extended by industry, for example payment engineering, compliance operations, data analysis, legal drafting, consulting models. Crossing industries requires rebuilding the business oracle, domain content and scoring calibration; it is not just a matter of changing the prompt.
- **Roadmap:**
  - Phase 0 (hackathon): one payment concept, several different tasks, real re-tests and the experiment kit.
  - Phase 1: build the GitHub App and pilot with one team, as a PR status check.
  - Phase 2: domain packs + manager dashboard + exportable audit evidence (for regulated industries) + **incident replay** (Loop D).
  - Phase 3: **Understanding Passport.** Defense records accumulate into verifiable, portable proof of ability, so employers dare to hire junior people again, answering the problem's "companies save on wages by not hiring graduates" link.
  - In parallel: a university edition, as an oral-exam-style assessment tool.
- **The five-year logic:** the more AI does, the more output nobody understands, and the more comprehension debt piles up. Viva's value **rises** as AI gets stronger, just as the more complex the finances, the more important the audit.
- **Business model:** per-seat SaaS for teams; a compliance edition (exporting audit evidence); university licensing.

---

## 13. Judge Q&A (v4 wording)

1. **Does it improve learning?** — We have a runnable controlled pilot, not completed human results. Normal self-review is compared with structured prediction and feedback, followed by unseen-task transfer and delayed retention.
2. **Why trust grading?** — Actual behavior and the independent business contract are separate. Predicting buggy output correctly earns behavior credit; judgment and evidence are scored separately. Reasoning awaits blinded human review.
3. **More friction?** — We measure participant wall time, retries, interruptions and reviewer time. Net time savings are not yet established.
4. **Can people use AI?** — Both arms may use AI during work and practice. Short assessments use the same references without live AI; deviations are disclosed. This is measurement, not a general AI ban or cheat-proof claim.
5. **What is new?** — Competitors already have risk-based quizzes and feedback. We test persistent concept gaps, new-artifact retesting and transfer evidence against the time cost.
6. **What is implemented?** — Deterministic three-dimensional grading, independent oracle fixtures, persistent gaps, different-task review, allocation/timing, blinded exports and reports. No generic sandbox, PR gate or LLM grader is claimed.
7. **Does passing replace review?** — No. Bounded understanding evidence does not establish production correctness.
8. **What is simulated?** — Payment tasks are synthetic. Automated participants are software QA. Demo transfer is immediate; retention needs a genuinely delayed session.
9. **Why buy it?** — Better onboarding judgment at acceptable cost is a hypothesis requiring user interviews and a team pilot.
10. **Where is the AI?** (v4.2) — The model runs the interview: after the objective answers are locked, it asks a question grounded in the task and the learner's choices, and follows up once based on what they said. In the product it also drafts practice from the real diff. It cannot change how answers are graded — behaviour comes from running the code, the requirement from an independent reference. Question quality still needs checking, so we filter leaks, fall back to template questions, and let learners flag bad questions.
11. **Does our code leave our infrastructure?** (v4.2) — Only if you allow it. Extraction and execution run in your own CI runner, and a per-repository egress policy decides whether a snippet may go to an external model at all; redaction is an extra layer, not the permission. With the customer-cloud or fully private deployment, the model, database, transcripts and recordings all stay in your environment. The GitHub App doesn't request repository contents access and doesn't call the diff endpoints, though its pull-request permission could technically read diffs — you can verify its calls in GitHub's audit log.
12. **How do you know someone is actually getting better?** (v4.4) — The Judgment Score: on tasks they have never seen, how often they correctly read what the AI-built code does, judge it against the business rule, and pick the evidence — risk-weighted, first attempts only, trended against their own past. It's for the learner, not for ranking. Whether it tracks real-world outcomes is something a team pilot has to show; today we can only check it against blinded human review.

---

## 14. Decisions and To-dos

- [x] Later documents are updated directly in the wiki and managed by .wiki.git commits/history; the old plan branch is kept as history.
- [x] This round delivered three-part scoring, cross-task re-testing and a runnable experiment kit; acceptance is in [Learning Validation](Learning-Validation).
- [x] Confirmed with the user that there are no participants yet: deliver the kit first and do not fabricate human learning results.
- [ ] Recruit 8 or 12 people and a blind-review mentor, and schedule the first round and the return at least 24 hours later.
- [ ] **Naming: must be decided before the pre-screening** (tomorrow's 12:30 slides need it). Whether to rename because of the same-name Viva.
- [x] **v4.2 locked:** voice, video (the camera is turned on at the learner's choice), timestamped replay, the bounded AI interview, and senior correction linked to the gap are all must-haves for this demo; acceptance follows [Demo Runbook](Demo-Runbook) 9.6.
- [x] All formal answering is on the Web; GitHub, Slack and MCP are only entry points (section 3 of [Product Architecture](Product-Architecture)).
- [ ] Owners of the three development tracks: AI interview / audio-video and replay / senior review and correction.
- [x] **Judgment Score (decided in v4.4):** the name is Judgment Score (not "ability score", because it measures only judgment of AI output, not overall ability); each person sees their own trend chart; the demo adds a history trend chart marked SYNTHETIC ([Demo Runbook](Demo-Runbook) 9.9).
- [x] **Deduction rule for a second failure (decided in v4.3):** per-concept 0–3 mastery levels, a second failure is −1, a pass on a new-task re-test is +1, and this directly decides G; the person and the assigned reviewer can see the relevant concept's level, managers see aggregates only, and it is not used for performance review; the "second defense" = a new-task re-test of the same concept; the demo implements the full logic (4.4, [Demo Runbook](Demo-Runbook) 9.8).
- [ ] Retention-test interval: can the first round finish before Wednesday 11:00? If not, switch to 16 hours per section 11.
- [ ] Later multi-domain support, risk triggers and GitHub integration are for the team to decide; the product shape follows [Product Architecture](Product-Architecture).

## References
- Stanford Digital Economy Lab, *Canaries in the Coal Mine?* August 2026 update — https://digitaleconomy.stanford.edu/news/canariesaug26/
- University of Sydney, two-lane approach — https://educational-innovation.sydney.edu.au/teaching@sydney/frequently-asked-questions-about-the-two-lane-approach-to-assessment-in-the-age-of-ai/
- TEQSA, *Assessment reform for the age of artificial intelligence* (2023) — https://www.teqsa.gov.au/guides-resources/resources/corporate-publications/assessment-reform-age-artificial-intelligence
- Chi, M. T. H. et al. (1989). Self-explanations: How students study and use examples in learning to solve problems. *Cognitive Science*.
- Roediger, H. L. & Karpicke, J. D. (2006). Test-enhanced learning. *Psychological Science*.
- Biggs, J. & Collis, K. (1982). *Evaluating the Quality of Learning: The SOLO Taxonomy*.
- Cepeda, N. J. et al. (2006). Distributed practice in verbal recall tasks: A review and quantitative synthesis. *Psychological Bulletin*.
- Butterfield, B. & Metcalfe, J. (2001). Errors committed with high confidence are hypercorrected. *Journal of Experimental Psychology: Learning, Memory, and Cognition*.
- Ipeirotis, P. & Rizakos, K. (2026). Scalable and Personalized Oral Assessments Using Voice AI — https://arxiv.org/abs/2603.18221
- Addy Osmani, *Comprehension Debt: The Hidden Cost of AI-Generated Code* — https://addyosmani.com/blog/comprehension-debt/
- Research on competitors, voice and privacy: [Research: Competitors, Voice & Privacy](Research-Competitors-Voice-Privacy)
- Project documents: [Problem Statements](Briefing-Problem-Statements), [Airwallex Q&A](Briefing-Airwallex-QA), [Judge Q&A](Briefing-Judge-QA)
