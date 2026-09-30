# Demo Build Plan — Execution Plan from Now to Thursday 13:30

> Tuesday 29 Sep 2026, early evening. Decided: interview model Sonnet 5.5; the live demo runs with the camera on; the reviewer link is shown via `?presenter=1` (section 9). Based on: [Viva Plan](Viva-Plan) v4.4, sections 4–7 of [Product Architecture](Product-Architecture), and section 9 of the [Demo Runbook](Demo-Runbook) (spec and acceptance checks 1–22). Code baseline: `codex/viva-learning-validation` @ `eccc401` (14 tests passing).
> This page only answers "**how to build it in the time available, who does it, and what counts as done**". Feature specs are not repeated here; Runbook section 9 is authoritative, and where the two conflict, follow the Runbook and come back to fix this page.
> The old repo's `docs/plan/viva-plan.md` is still v3 (trigger cards, AML, manager dashboard) and has been **superseded by wiki v4.x**; do not schedule the demo from it.

## 0. Conclusions First

| Item | Decision |
|---|---|
| Main line of the final demo | Runbook 9.5 (about 3 min 30 s): JPY lock the answer → AI interview (voice + camera on) → reveal, gap open → senior replays and corrects → learner sees the correction → KWD new task → gap closed, mastery 1 → 2, projected tier 12 (standard tier) → still there after refresh |
| Fallbacks (in order) | ① Model unavailable: template questions (marked in the UI, flow not interrupted) ② Microphone/camera problem: text answers ③ The whole new feature unavailable: the existing text main line in Runbook section 2 ④ Computer problem: backup video B embedded in the slides |
| Must-have scope | Runbook 9.2 AI interview, 9.3 audio/video, 9.4 senior review, 9.8 mastery levels, 9.9 Judgment Score trend chart; acceptance 9.6, 22 checks in all |
| Not doing | Real PR / GitHub App / Slack / MCP / SSO / risk engine / AML / manager dashboard (the slides cover these as roadmap per Product Architecture) |
| Experiment mode | **Protocol unchanged;** no interview and no audio/video added (acceptance checks 9, 18, 22). Only a `--overnight` parameter is needed (section 5) |
| Hard deadlines | Wednesday 12:30 pre-screening slides; **Thursday 11:00 code freeze;** Thursday 12:00 final submission; Thursday 13:30 presentation |

## 1. What We Already Have (checked on this machine, evening of 29 Sep)

| Item | Status |
|---|---|
| Text demo (JPY → KWD → BHD, gap persistence), experiment kit, CI | Done, 14 tests |
| `faster-whisper-base` model | Already in this machine's HuggingFace cache; `small` is not downloaded (download tonight if needed) |
| ffmpeg | Installed (`/opt/homebrew/bin/ffmpeg`); not strictly required when PyAV decodes webm |
| Anthropic API key | Set in this machine's environment variables; **not committed to the repo,** goes in `.env` (already gitignored) |
| Frontend | A single file `viva/static/app.js` (about 12 KB, all pages inside) → three tracks editing at once will conflict, see section 2.3 |

## 2. Fix the Interfaces First, Then Work in Parallel (first thing tonight)

All three tracks need to change `app.py`'s state machine, the database and `app.js`. **Working in parallel without fixed interfaces will certainly blow up when integrating on Wednesday night.** So tonight the integration owner first delivers a "skeleton commit", and the others fill in implementations on top of it.

### 2.1 Demo state machine (changes demo mode only)

```
demo ──submit (lock the three answers; server scores but does not send them down)──▶ interview
interview ──turn 1 Q&A ──▶ (needs_follow_up and turn<2) ──▶ turn 2 Q&A ──▶ feedback (reveal)
feedback ──(tier=full and not passed, or re-test still fails)──▶ also enters the review queue (does not block the learner)
feedback ──reflection──▶ next demo task / complete
```

- `submit` in demo mode: the `grade()` result is stored in `s["pending_result"]`, `stage="interview"`; during the interview stage `view()` **must not** return `last_result`, `actual_output` or `required_output`.
- Only at the reveal is `pending_result` moved to `last_result`, and the existing gap logic plus the new level / score logic runs.
- Calling `submit` after locking → 409 (acceptance check 5 requires objective scores to be identical to the no-interview case: not one line of `grade()` changes).
- Study mode takes the original path and never enters interview (acceptance check 9).

### 2.2 New database tables (add them all at once in `store.initialize`; each track only fills in data)

| Table | Fields | Owner |
|---|---|---|
| `interview_turns` | session_id, attempt_id, turn, question_type, question, source(`model`/`template`), model, prompt_version, input_hash, raw_output, filter_reason, answer_text, media_id, created | Track A |
| `media` | id, session_id, attempt_id, turn, kind(`audio`/`video`), path, duration, transcript, segments(JSON), created | Track B |
| `access_log` | session_id, actor(`learner`/`reviewer:<first 6 chars of token>`), action(`sign`/`play`/`open_review`), media_id, at | Track B + C |
| `reviewer_tokens` | token, session_id, created | Track C |
| `corrections` | session_id, concept, attempt_id, media_ts, text, created | Track C |
| `concept_levels` / `level_events` | see Runbook 9.8 | Track D |
| `score_points` | see Runbook 9.9 | Track D |

### 2.3 File split (to reduce merge conflicts)

| File | Contents | Owner |
|---|---|---|
| `viva/app.py` | Only the state machine and mounting each module's routes | Integration owner |
| `viva/interview.py` | Build the input, call the model, filter, template fallback, record | Track A |
| `viva/media.py` | Upload, transcription, HMAC signed links, playback, deletion | Track B |
| `viva/review.py` | Reviewer token, review data, corrections | Track C |
| `viva/progress.py` | Mastery levels, projected tier, Judgment Score | Track D |
| `viva/tasks.py` | Add `tier` and `risk` to each task; add `TEMPLATES` (template questions for the three question types) | Track A (integration owner reviews) |
| `viva/demo/synthetic_history.json` | Synthetic history, not stored in the database | Track D |
| `viva/static/interview.js` / `media.js` / `review.html` + `review.js` / `progress.js` | Each track's frontend; `app.js` only calls `window.Viva*.render(...)` at the matching stage | Each track |

Each module exposes `router = APIRouter()`, and `create_app(db_path, clock, llm=None, transcriber=None)` accepts an injectable model client and transcriber, **so tests use fakes and CI needs neither an API key nor a model download.**

### 2.4 Interfaces (return 501 in the skeleton; each track implements its own)

| Method and path | Request | Response | Track |
|---|---|---|---|
| `POST /api/sessions/{sid}/interview/next` | `{version}` | `{turn, question_type, question, source}`; 409 if turn>2 or already finished | A |
| `POST /api/sessions/{sid}/interview/answer` | `{version, turn, text?, media_id?}` | The next question or `{done: true}` | A |
| `POST /api/sessions/{sid}/interview/finish` | `{version}` | The view after the reveal | A (integration) |
| `POST /api/sessions/{sid}/media` | multipart: file, turn, kind | `{media_id, transcript, segments:[{start,end,text}]}` | B |
| `POST /api/media/{media_id}/link` | Header carries the session id or `X-Reviewer-Token` | `{url}` (expires in 5 minutes) | B |
| `GET /api/media/{media_id}?exp=&sig=` | — | File stream; writes access_log | B |
| `GET /review/{token}` / `GET /api/review/{token}` | — | Review page / review data (no Judgment Score) | C |
| `POST /api/sessions/{sid}/corrections` | `X-Reviewer-Token` header + `{concept, attempt_id, media_ts, text}` | The correction record; `role` in the body is ignored | C |
| `GET /api/sessions/{sid}/access-log` | — | The learner sees their own access log | C |

## 3. Four Development Tracks: Task List and Definition of Done

For each track, "done" = the matching acceptance items have automated tests + one manual run-through in Chrome.

### Track A: Bounded AI interview (about half a day)

1. Build the input for the first question and the follow-up strictly per the Runbook 9.2 table: **no** actual_output, required_output or correct evidence id.
2. Call Claude **Sonnet 5.5** (`claude-sonnet-5-5`, decided; the model name goes in the environment variable `VIVA_MODEL`, only as an emergency switch), requiring JSON output `{question_type, question, targets, needs_follow_up}`; 8-second timeout.
3. The filter (a pure function, easy to test): question type not one of the three, the output contains the actual output / business-required value / meets / violates / the correct evidence text, the number of question marks is not 1, or it contains "and list / as well as" → discard, use a template question, and record `filter_reason`.
4. The follow-up count is enforced by the server (turn ≤ 2), not by the prompt.
5. Write `interview_turns` every turn (model name, prompt version, input hash, raw output).
6. Frontend: show the question + local TTS (only voices with `localService === true`; if none, do not read aloud); text box / record button (calls the Track B component); a "template question" label.
7. Acceptance 13: prepare 10 different (task × three choices) inputs, paste the generated questions into the PR description, and check them one by one by hand.

**Definition of done:** acceptance 3, 4, 5, 13; with the network cut or the key removed, the whole flow runs to the end on template questions.

### Track B: Voice, video, transcription, replay (about half a day)

1. **Do a spike tonight (conclusion within 1 hour):** record a webm with video using Chrome `MediaRecorder` → transcribe with `faster-whisper` base int8 on CPU → check the segment timestamps and time taken. If decoding webm with video is a problem, use two separate recorders for audio and video (audio on its own track for transcription).
2. Frontend: the camera switch is off by default; turning it on shows a preview; a single segment ≤ 60 seconds; while recording the footer shows "Recording on · demo · stored on this machine".
3. Backend: store in `data/media/{sid}/`; add JPY, KWD, BHD, ISO 4217, contract, HALF_UP to `initial_prompt`; load the model once at process start (the first load is slow, **do not do the first load during the demo**).
4. HMAC signed links (key in `data/secret`, generated on first start), 5-minute expiry; both issuing and playback write to `access_log`.
5. Delete the media directory on Leave session / session deletion.
6. `uv add faster-whisper` and update `uv.lock`; CI uses a fake transcriber and does not download the model.

**Definition of done:** acceptance 1, 2, 8 (the media deletion part); after unplugging the network, recording → transcription still works.

### Track C: Senior review and correction (about half a day)

1. On the first failure with `tier == "full"` (the JPY task), generate a reviewer token. The learner page **does not show** this link by default; only when the URL carries `?presenter=1` does a "Presenter: open reviewer view" link appear at the bottom of the page (decided). On the server side too, the reviewer link is put into the view only when the request carries `presenter=1`, and only in demo mode; study mode never returns it. Add one acceptance check: without `?presenter=1`, or in experiment mode, neither the page nor the API response contains a reviewer token.
2. Review page: the three objective results, each round's AI question and transcript; click a transcript segment → the player jumps to `segment.start`; the header says "demo reviewer role — not SSO"; show only the level of the relevant concept.
3. Correction: read the token from the header, and the server checks the sid bound to the token; the learner's sid or a token from another session always gets 403; the correction is written to `corrections` and attached to the gap's `corrections[]`, kept separate from the learner's reflection.
4. The learner's next question shows a "Senior correction" card at the top (visually distinct from "Your reflection").
5. The learner page shows the access log (who opened which media segment, and when).

**Definition of done:** acceptance 6, 7, 10, 11, 12.

### Track D: Mastery levels + Judgment Score + `--overnight` (2–3 hours each, taken by whoever finishes first, or a 4th developer)

1. `--overnight` (**do it tonight, the Wednesday afternoon experiment needs it**): `init-study --overnight` allows `delay_seconds ≥ 57600`, and the report states the actual interval; it does not affect the `--synthetic` marker.
2. Level rules per Runbook 9.8; the result page shows "currency precision x / 3 level + reason" and "projected tier for the next change of this kind R3 × N2 × G = S" (level 0 means at least the standard tier).
3. Judgment Score per Runbook 9.9: count only first attempts on new tasks, weighted by R, latest 10, show "insufficient evidence (n/5)" when <5; the share of confident wrong answers is listed separately.
4. Trend chart: inline SVG, synthetic history as a grey dashed line + "SYNTHETIC — illustration, not a real learner", real answers as solid dots; no CDN at all.
5. Neither the reviewer view nor experiment mode shows the score; synthetic history is not stored in the database and does not appear in the CLI report.

**Definition of done:** acceptance 15–22.

## 4. Schedule

> Now: Tuesday 29 Sep, about 17:00. Times are targets, not promises; if a checkpoint is missed, fall back per section 7.

| Time | Development (R1 / R2 / R3 + Track D) | Pitch and experiment (R4 / R5) |
|---|---|---|
| **Tue 18:00–18:30** | 15-minute team stand-up: confirm this page, claim the four tracks, settle the name (the pre-screening needs it) | Same |
| 18:30–20:30 | Integration owner: skeleton commit (2.1–2.4, including fake llm / transcriber injection, all new tables, 501 stubs), pushed to `codex/viva-learning-validation`. Track A: prompt draft + JSON schema + filter unit tests. Track B: audio/video spike. Track C: review page wireframe | R5: first draft of the 3-page pre-screening slides (Slide 2 Tech & Progress lists "done / Day 3 MVP"). R4: record **backup video A** (30–60 seconds, the current text version JPY → KWD → gap closed → refresh) |
| 20:30–23:00 | Each track develops on the skeleton, on its own branch `feat/interview`, `feat/media`, `feat/review`, `feat/progress`; Track D delivers `--overnight` first and merges it | R4: recruiting message (8 or 12 people, two windows: Wed 15:00–18:00 + Thu 07:00–10:00), informed consent form, pick the mentor for blind review. R5: second draft of the slides |
| 23:00 | **Checkpoint 1:** skeleton merged; spike conclusion in (can webm be transcribed directly); `--overnight` merged | Video A embedded in the slides |
| **Wed 08:00–12:30** | Keep developing. Each track merges "API + unit tests" before 12:00 (the UI may not be finished) | R5 + one developer: finalize and submit the pre-screening slides on time (12:30) |
| 13:30–15:00 | Frontend wiring; the integration owner merges the tracks and runs all tests on every merge | R4: start the service from the **frozen experiment checkout** (see section 5) and rehearse the experiment flow once |
| 15:00–18:00 | Keep developing (**do not touch the experiment checkout or database**) | R4: first round of the human experiment (baseline → practice → transfer) |
| 18:00 | **Checkpoint 2:** all four tracks merged; the main line runs from start to finish (even with a rough UI) | Record the number who completed the first round |
| 18:00–21:00 | Fix bugs, add tests, polish the UI | R5: final slides (7-minute structure, section 8) |
| 21:00–23:00 | **Accept items 1–22 one by one in Chrome per Runbook 9.6,** and write the results into Runbook section 8 | Watch the acceptance, note script points |
| 23:00–24:00 | Rehearse the 9.5 main line ×2, timed | Same |
| **Thu 07:00–10:00** | Fix blocking bugs only | R4: retention test (at the actual interval, stated in the report, not called 24 hours) |
| 08:00–09:30 | Record **backup video B** (full 3 min 30 s main line, with narration); update the main line in Runbook section 2 | Embed video B in the slides, click to play, and really test playback |
| 10:00–11:00 | Tag `demo-final`, CI passing | R4: export the blind-review CSV → mentor scores → `report`; R5: put the real n and results (or the honest n=0 wording) into the slides |
| **11:00** | **Code freeze** | — |
| 11:00–12:00 | Presentation laptop: fresh database, warm up whisper, pre-authorize microphone / camera, test once offline | Finalize the slides, **submit at 12:00** |
| 12:00–13:30 | Whole-team rehearsal ×2 (full 7 minutes + 3 minutes of Q&A) | Same |
| 13:30 | Presentation | |

## 5. Keeping the Experiment and Development Out of Each Other's Way

- The first round of the experiment and the next day's retention test must use the **same code and the same database.** Development will keep changing `app.py`, so the experiment uses a **frozen checkout:**
  ```sh
  git worktree add ../viva-pilot <commit after --overnight is merged>
  cd ../viva-pilot && uv sync --frozen
  VIVA_DB=data/pilot.sqlite3 uv run uvicorn viva.app:app --host 127.0.0.1 --port 8766
  uv run python -m viva.cli init-study --participants 8 --overnight --delay-seconds 57600
  ```
- Development uses port 8765 and the experiment uses 8766; they do not share a database.
- The service listens on this machine only: participants take turns answering on this computer (Runbook section 5). Development happens on each person's own computer, and this machine pulls code only for integration.
- The experiment proves only the "predict → feedback → transfer" mechanism; it **cannot** be used to prove that the AI interview, video or senior correction works (Plan section 10).

## 6. Testing and Acceptance

| Acceptance item (Runbook 9.6) | Automated test | Manual check in Chrome | Track |
|---|---|---|---|
| 1 Camera off by default; audio only can also finish | — | ✓ | B |
| 2 Local transcription, works offline | Fake transcriber unit test | ✓ (unplug the network) | B |
| 3 Questions do not leak; ≤1 follow-up | ✓ filter + count | ✓ | A |
| 4 Model unavailable falls back to template | ✓ (fake llm raises timeout) | ✓ (remove key) | A |
| 5 Objective score matches the no-interview case | ✓ | — | Integration |
| 6 Reviewer link permissions, signature expiry, access log | ✓ (clock injection tests expiry) | ✓ | B + C |
| 7 Correction attached to gap, visible on the next question, separate from reflection | ✓ | ✓ | C |
| 8 Gap closing rule, still there after restart, media deleted after Leave | ✓ | ✓ (restart the service) | Integration + B |
| 9 Experiment mode has no camera / interview / media | ✓ | ✓ | Integration |
| 10–11 Token privilege escalation | ✓ | — | C |
| 12 `tier` decides whether the first failure enters review | ✓ | — | C |
| 13 Manual check of 10 interview samples | — | ✓ | A |
| 14 The original 14 tests keep passing | ✓ | — | Everyone |
| 15–18 Mastery levels | ✓ | ✓ | D |
| 19–22 Judgment Score, synthetic data isolation | ✓ | ✓ (view the chart offline) | D |

Rule: **before every merge to the main branch, run `uv run python -m unittest discover -s tests -v` and `node --check`;** CI is already configured, and nothing merges while it is red.

## 7. Risks and Fallbacks

| Risk | Early signal | Fallback |
|---|---|---|
| webm (with video) transcription fails or is too slow | Tonight's spike | Record audio on its own track; if still slow use `base` instead of `small`; if still not, run transcription in the background and show "transcribing" first |
| Model latency > 8 seconds / poor network on site | Measure P90 during Wednesday integration | Template questions as the safety net (marked in the UI); use a phone hotspot when presenting; if still not, change `VIVA_MODEL` at the last minute and say so honestly in the script |
| A track is not merged at the Wednesday 18:00 checkpoint | Checkpoint 2 | Priority: interview > senior correction > audio/video > levels > score chart. Whatever is cut is labeled "roadmap" on the slides, **and not claimed as implemented** |
| Merge conflicts | Tracks editing the same place in `app.py` / `app.js` | Split the files per 2.3; only the integration owner changes the state machine |
| Cannot recruit enough people for the experiment | Sign-up count at Wednesday 12:00 | Report the real n; show the kit and the synthetic QA, clearly marked SYNTHETIC |
| Microphone / camera permission popup on site | Rehearsal | Pre-authorize `127.0.0.1:8765` in Chrome before presenting; text answers as the safety net |
| whisper stalls on first load during the demo | Rehearsal | Run one warm-up transcription after the service starts |
| The whole live demo fails | — | Play video B in the slides directly |

## 8. Final 7 Minutes + Demo Script Skeleton

| Time | Content |
|---|---|
| 0:00–0:40 | The PS1 problem: AI took the reps; new hires deliver more and understand less |
| 0:40–1:10 | The mechanism in one sentence: lock the answer → AI interview → reality reveal → senior correction → new-task re-test |
| 1:10–4:40 | **Live demo (the seven steps of Runbook 9.5)** |
| 4:40–5:30 | Experiment: how the fair control works, the real n and results (if there are none, say so) |
| 5:30–6:20 | Product shape and data security (one diagram from Product Architecture sections 3 and 5); "we give objective answers to code and rules, not to a model" |
| 6:20–7:00 | Boundaries, next-step team pilot, closing line |

Live demo roles: one person operates the learner window (URL with `?presenter=1`, camera on), one operates the reviewer window (after the JPY reveal, click the presenter link and open it in another Chrome window), one speaks. Copyable text (the fallback text version of the learner's spoken answer, the senior's correction verbatim) is kept ready in the clipboard manager:

- Learner's answer to the first question (deliberately wrong): "Two decimal places is the standard for money, so rounding JPY to two decimals should be fine."
- Senior correction: "Use destination-currency precision (ISO 4217); a USD test can't prove JPY."
- The KWD and BHD answers follow Runbook sections 2 and 3.

Script no-go areas (Plan 5.5, Runbook 9.5): do not say "the AI judges understanding from tone or facial expression"; do not say "the model scores"; do not say the senior's time "takes only 30 seconds" (not measured yet); do not present the synthetic trend as real growth.

## 9. Decisions and To-dos

- [x] **Interview model:** Sonnet 5.5 (`claude-sonnet-5-5`).
- [x] **Camera on for the live demo,** and also in backup video B. Spec unchanged: the camera is off by default and turned on by the learner; video is for humans only and does not take part in scoring.
- [x] **Reviewer link:** the page gets a `?presenter=1` switch, valid in demo mode only (Track C item 1).
- [ ] **Owners of the four tracks,** and who the integration owner is (suggestion: R2, backend, doubling up).
- [ ] **Name:** the pre-screening slides need it (Plan 14).
- [ ] **Retention-test interval:** if the first round is on Wednesday afternoon → use `--overnight` with 16 hours (Plan 11).
