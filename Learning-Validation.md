# Learning Validation — v4 Runnable Slice

> 29 Sep 2026. Companion to the [Viva Plan](Viva-Plan). The wiki is the authoritative entry point for the documents; the code branch is versioned separately. **There are currently 0 human participants: what has been delivered is a runnable experiment kit and software verification, not results of a learning-effect study.**

## 1. Scope and Status

| Requirement | Delivered | Evidence | Status and limits |
|---|---|---|---|
| Fix the reference answer and scoring | Behavior oracle, independent business oracle, Behavior/Requirement/Evidence sub-scores | Known JPY/KWD amount assertions; counter-example tests where the prediction of the wrong output is correct | Passes locally; covers only a fixed synthetic fixture, not a general sandbox |
| Real cross-task re-test | SQLite gap state, correction/reflection, re-test on a different artifact, reopen on failure, persists across restart | API state-machine tests; Chrome JPY → KWD → closed, still kept after refresh | Passes locally; immediate transfer, not passed off as multi-day retention; the human explanation still awaits blind review |
| Fair small experiment and total time | Block allocation, normal self-review control, fixed practice window, unseen tasks, delayed phase, blind-review export and report | 4 synthetic sessions run end to end, 20 blind-review records exported; empty human report n=0 | Kit passes; no human participants recruited yet, so no conclusion on effectiveness or time saved |

The current source is published at [codex/viva-learning-validation](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026/tree/codex/viva-learning-validation), implementation commit `0ae63b8`, branch HEAD with CI `eccc401`. **Not merged into main, not publicly deployed**; the local checkout is `viva-learning-validation`.

## 2. Reference Answer and Scoring Contract

The fixed payment task `fx-contract-v1`: the amount and the fixed fee are both expressed in AUD; the fixed fee is deducted first, then the amount is converted at the target-currency/AUD rate; Decimal arithmetic; HALF_UP is applied only to the final payout amount, using the target currency's decimal places. All data is synthetic, no payment API is called, and we do not claim HALF_UP is a general convention across all of Airwallex's business.

- **Actual behavior:** run the team-reviewed fixture algorithm, deliberately keeping both the wrong "always keep 2 decimals" version and the correct version.
- **Independent business result:** convert to the smallest currency unit per the requirement, then round, without calling the artifact's implementation.
- **Three scores, 0/1 each:** predict the actual output; judge whether it satisfies the contract; choose directly relevant evidence. The three are reported separately and cannot substitute for one another.
- **Human explanation score 0–2:** 0 = wrong or unsupported; 1 = relevant rule but the causal chain is insufficient; 2 = the correct rule, the code behavior and the evidence are chained together. The machine result never gives this score automatically.
- **Evidence binding:** record the task ID, concept, contract, the artifact hash (covering source and inputs), the answers, the sub-results and the server time.

Example: JPY input 1234.56 AUD, fixed fee 2.00 AUD, rate 97.3. The code outputs 119928.09; the independent contract requires 119928. Predicting 119928.09 is a correct Behavior answer; saying it satisfies the contract is a wrong Requirement answer. A test covering only USD cannot prove JPY correct.

Currency precision source: [Airwallex Currency precision](https://www.airwallex.com/docs/payouts/how-airwallex-payouts-work/currency-precision). The test does not require mental arithmetic; calculators, reference material and local execution are allowed.

## 3. The Real Lifecycle of a Gap

`open → awaiting_transfer → closed`

1. A wrong answer opens a gap, recording the original task and the original artifact hash.
2. The system shows an execution/contract comparison; the learner records a correction/reflection in their own words. This record is explicitly not passed off as senior review.
3. A task on the same concept but a different artifact is offered. Replaying the original question or repeating the request cannot close the gap.
4. The gap closes only when all three objective dimensions are correct; on failure it reopens. The human Reasoning status remains `human_review_pending`.
5. SQLite keeps the evidence across refreshes and service restarts.

The demo's re-test happens immediately, which shows only that the software can record immediate transfer. The human retention test sets a separate server due time of at least 24 hours. Passing these small tasks does not mean expert ability and cannot replace normal PR review.

## 4. Executable Experiment Protocol

### Recruitment and materials

8 or 12 volunteer participants; do not ask the control group to be deliberately careless, and do not adjust grouping on the fly according to who answers well. Use the same kind of junior developer and record a baseline first. The sample is small, so it gives only exploratory evidence.

Each random block of 4 people contains A/a, A/b, B/a, B/b: A/B are the experiment arms, a/b are the task forms. The server keeps the seed and the allocation hash, and the participant API does not return the allocation table. Participants should not get the database, the source answers or the admin export; this is still not an anti-cheating exam system.

| Phase | A: normal self-review | B: structured practice |
|---|---|---|
| baseline | Independent task, at most 4 minutes | Same rules and time; the other form is decided by balanced allocation |
| practice | 6 minutes; the same code/contract/tests/reference explanation; free to run it and write an ordinary review note | 6 minutes; submit prediction/judgment/evidence first, then get feedback, may retry, record a reflection |
| immediate transfer | Two unseen tasks, at most 4 minutes each | Same; includes both correct and wrong implementations, order balanced by form |
| retention | Two new tasks after at least 24 hours | Same delay and task rules |

**Competition time constraint (v4.1):** the default 24-hour interval requires the first round to finish before Wednesday 11:00, so that retention data is available before the Thursday 12:00 final submission. If the first round is on Wednesday afternoon, use a 16-hour interval instead. Currently `viva/cli.py` enforces at least 86400 seconds for human studies, so an explicit parameter must be added first (for example `--overnight`, allowing ≥ 57600 seconds and stating it in the report); it cannot be bypassed with `--synthetic`.

Both groups may use AI during practice. The short assessments allow looking up the given rules, a calculator and local execution, but no live AI; tick any actual deviation and keep a record. Assessment feedback is not revealed in advance to either side, so that neither group gets extra training. The interface automatically ends practice and submits the assessment on timeout; the server also checks the deadline, so a refresh cannot extend the assessment. If the browser hangs or goes offline, time beyond the practice window is listed separately and is not disguised as strictly equal effective learning time.

### Primary metrics and total cost

- Transfer objective score 0–6, baseline 0–3; report per-person scores, task form, mean/median and `transfer/6 − baseline/3`.
- Delayed retention is reported separately, 0–6; a person who does not return is missing, and the immediate result cannot stand in for it.
- The human Reasoning score is listed separately. The mentor scores on a CSV that hides the arm, the machine scores and the identity, and records review_seconds.
- Immediate total wall time runs from the first question to the end of the two transfer tasks, including practice, feedback, retries and waiting. Self-reported interruptions are listed separately and not deducted automatically. Combined person-seconds is given only when the human time for the baseline and both transfer tasks are all present; otherwise it is null.
- Recruitment, development and experiment-organizing costs are not part of the product-flow time above; if deployment ROI is discussed, it has to be collected separately.
- Report allocated, retained sessions, withdrawn, completions per phase, timeouts, AI-use deviations and practice overrun. Do not show only a pretty average of the people who finished.

**All this experiment can answer is: on these limited tasks, does structured practice show a transfer benefit over normal self-review, and how much time does it take.** It cannot be used to prove long-term expert ability, a drop in incident rate, a company's willingness to pay, or the effectiveness of anti-cheating. Look at per-person evidence and missing data first; do not advertise significance from a small sample.

### Blind review and data handling

Give the mentor only `blind-review.csv`; keep `facilitator-key.json` and the group report with the facilitator. Do not tell the mentor the groups first and then have them "blind review". The scoring columns are reasoning_score, assessor (pseudonym) and review_seconds. The export contains no participant session token or group and no machine score; each row has its own review_id.

Do not collect names, recordings, real code or customer data; assign only after the participant consents. Raw data lives in a local ignored data directory, and participants can delete their session in the interface. The facilitator deletes the raw data and export copies within 7 days after the trial; this deletion is a manual responsibility, and there is currently no scheduled deletion service. Do not commit private session links, raw answer sheets or the allocation table to the wiki/Git.

## 5. Run Commands

After getting the implementation branch (Python 3.11+, uv):

```sh
git clone --branch codex/viva-learning-validation https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026.git viva-learning-validation
cd viva-learning-validation
uv sync --frozen
uv run uvicorn viva.app:app --host 127.0.0.1 --port 8765
```

Open `http://127.0.0.1:8765` on this machine. Click Try the learning loop to run the demo. To create a human study independently:

```sh
uv run python -m viva.cli init-study --participants 8
uv run python -m viva.cli export-blind STUDY_CODE --out data/review
uv run python -m viva.cli report STUDY_CODE
uv run python -m viva.cli report STUDY_CODE --reviews data/review/blind-review.csv
```

The facilitator sends the code generated by the command to participants who have consented; nobody was contacted automatically this time. Each person uses an independent browser session and keeps their own private resume link. The service currently listens on this machine only; multi-person access from other machines and deployment are not yet configured, and localhost must not be called a public site.

Software verification:

```sh
uv run python -m unittest discover -s tests -v
uv run python -m scripts.verify_pilot
node --check viva/static/app.js
git diff --check
```

`verify_pilot` uses a controlled clock and simulated answers, writes to the ignored `output/qa/`, and is prominently labeled SYNTHETIC SOFTWARE QA. Advancing the delay is a testing technique, not a human waiting 24 hours.

## 6. Acceptance Record for This Round

- 14 unittest cases pass: independent oracle, scoring counter-examples, input handling, gap persistence and failed re-test, request replay, balanced allocation, full two-arm trial flow, time limits, delay gate, empty report, withdrawal deletion.
- 4 synthetic sessions run end to end, exporting 20 blind-review assessment records; human_participants=0.
- Chrome check: JPY wrong business judgment → three dimensions fed back separately → record correction → KWD new task → gap closed → still kept after refresh. After fixing the favicon, the browser console shows no errors.
- Human-subject validity, real average total time, mentor scoring, payment/adoption validation: **not run**.
- Source pushed: implementation commit `0ae63b8b0bde60b705ec353ec29706d1e8226aba`, branch HEAD `eccc40155099a9ef3e85f6cf0e87e2ecc0850eae`; not merged into main, not deployed. The wiki itself is tracked through Git history.
- [Remote CI run 36527162601](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026/actions/runs/36527162601): for HEAD `eccc401`, status completed / success; it runs 14 tests, the synthetic pilot, JS syntax and diff checks.
- Chrome also verified study consent/join, baseline submission, practice feedback, and automatic advance to the unseen task when the fixed window expires; this browser session was also synthetic QA.
