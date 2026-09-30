> Source: `plan` branch, `docs/research/viva-competitors-voice-privacy.md` (commit 8a7422f). This is a record of where the page was migrated from; from now on, this wiki's Git history is authoritative.

# Viva: Competitors, Voice & Camera, Data Security (supplement to the Viva Plan)

> **v4 correction:** SlopBlock has low-risk exemptions and risk strictness, Gater has understanding tracking and configurable scope, and Reviewsaur has explanations and learning feedback. The claim "they block every PR and only check, never teach" does not hold. No recording experiment has been run so far; for the text-only kit see [Learning Validation](Learning-Validation).
>
> Researched 29 Sep 2026. Use together with the [Viva Plan](Viva-Plan). Competitor information comes from each vendor's public website; we did not try the products.

---

## 1. Competitors

### 1.1 The closest competitors: pre-merge "comprehension quizzes" for PRs (developer-facing)

| Product | Problem it solves | For whom | Data source | Form |
|---|---|---|---|---|
| **SlopBlock** (slopblock.pro) | Stops AI code nobody understood from being rubber-stamped | Individual developers, dev teams; tests the **PR author** | PR diff (changed lines) | GitHub App + status check; **multiple choice**; skips renames and doc-only changes |
| **Gater** (usegater.app) | "Code written by AI must still be owned by the team" | Teams on GitHub | PR diff, commits, discussion | GitHub App + Chrome extension; short-answer questions; free for individuals |
| **Reviewsaur** (reviewsaur.com) | Explains the PR in plain language first, then makes the **reviewer** pass a quiz before approving | Reviewers and engineering teams | Reads only the changes and title, does not copy the whole codebase; deleted after generation, not used for training | Optional "I don't know"; Pro is US$11 per seat per month |
| **Commit Comprehension Gate** (open source, dev.to) | Same | Dev teams | PR diff sent to the Claude API | GitHub Action, 3 multiple-choice questions; no database, answers hidden in PR comments; about US$0.05–0.10 per PR |
| **PR Quiz** (github.com/dkamm/pr-quiz) | Same | Dev teams | PR diff sent to OpenAI | GitHub Action. Main HN criticisms: privacy of sending code out; an AI can answer for you; the LLM writes wrong questions |

**Conclusion: "block the merge with a quiz after an AI-generated PR" already has 4–5 ready-made products and can no longer be presented as our innovation.**

### 1.2 Education-facing: AI oral exams

| Product | Problem it solves | For whom | Data source | Voice, camera |
|---|---|---|---|---|
| **Viva** (vivaproof.com) ⚠️ **same name** | After students submit work, an adaptive voice oral exam verifies whether they really understand and wrote it themselves | Schools and universities (pilots on three continents) | Submitted work: essays, lab reports, code, slides, spreadsheets | Voice; voiceprint identity verification; optional camera and tab-switch detection for high-stakes exams; recordings auto-deleted after 30 days; single-tenant private deployment available |
| **Viva Vocina** (New Zealand) | Structured oral exam based on submitted work | Schools, vocational training, corporate training | Student work | Voice only; gives teachers a recording, transcript and "understanding score" |
| **Integrevise** (UK team) | Written work plus a short adaptive oral exam to find understanding gaps | Universities | Written work | Voice oral exam |
| Rocketproof, Cadmus, OralExam.AI, FeedbackFruits, etc. | Generate defense questions from assignments, recorded oral exams, LMS integration | Universities | Assignments and course materials | Mostly voice |

**Research evidence (NYU, arXiv 2603.18221):** 36 undergraduates took an AI voice oral exam at a cost of about US$0.42 per person; after a "panel" of three models deliberated, agreement was α=0.86 (only 0.52 before deliberation). But 83% of students found it more stressful than a written exam and only 13% preferred the AI oral exam; international students reported difficulty expressing themselves under time limits; asking several questions at once overloaded people; the cloned professor voice was seen as "aggressive". The authors' lesson: "constraints on LLM behavior must be guaranteed by the architecture, not by the prompt alone."

**Integrevise pilot:** of 7 interviewed students only 1 felt the oral exam made them think more deeply, which shows that communicating "why we are doing this" and embedding it in the course matter more than the technology.

### 1.3 Adjacent but different categories
- **AI code review** (CodeRabbit, Greptile, Graphite, etc.): checks the code, not the person.
- **Practice and coaching** (Yoodli, InStage, etc.): practices speaking; not a delivery gate.
- **AI tutors / learning modes:** explicitly excluded by the problem statement.

### 1.4 The differentiators we have left (the pitch must change its wording)

Do not say "we invented the PR defense gate"; say: **others answer "did you understand this one?", we answer "are you getting stronger?"** (which is exactly the PS1 question).

1. **The reference answer comes from execution, not from an LLM's judgment:** counterfactual questions really run in a sandbox. We cannot infer how all competitors score internally from what their websites do not disclose.
2. **Not just code:** decisions, compliance (AML) and analysis skills each have their own follow-up moves and a 7-item closed loop. Developer tools only handle code, and education tools only handle assignments.
3. **Open-ended answers with adaptive follow-ups and SOLO grading,** rather than multiple choice. Multiple choice can be guessed and can be answered by an agent (the original HN criticism).
4. **L-card → P-card:** once you prove you understand, the spot-check frequency drops, so understanding = faster. Competitors already have risk configuration and exemptions; adjustment driven by an individual's long-term ability needs a measured difference.
5. **The defense record is the PR description or audit note,** written in the author's own words, replacing documentation that would otherwise be handwritten.
6. **A learning loop:** gap report → understand → answer again → the ability profile rises over time.

**⚠️ Naming:** vivaproof.com's product is literally called "Viva — AI Oral Assessment", and a judge will find it with one search. We recommend renaming, or explaining the difference proactively in the pitch (it targets schools and verifies who wrote the work; we target the workplace, are embedded in the delivery flow, and build ability).

---

## 2. Voice: what STT and TTS are

- **STT (speech-to-text):** turns what the answerer says into text for the Interviewer and Grader. The LLM reads text only.
- **TTS (text-to-speech):** reads the AI's questions aloud.

| Option | What it is | Pros | Cons |
|---|---|---|---|
| **Whisper** (OpenAI open-source model) | Can run on our own machine (faster-whisper, whisper.cpp) or be called as an API | When run locally the audio never leaves the machine; good multilingual support, so answers in Chinese also transcribe; built-in segment timestamps; `initial_prompt` can hint domain terms (JPY, KWD, ISO 4217, convert_with_fee) | Not word-by-word live; you record a segment and then transcribe; large models are slow on CPU, so test on our own laptops first |
| **Web Speech API** (browser-native `SpeechRecognition`) | Built into the browser, free, live text | Zero setup | **Chrome sends audio to the cloud for recognition by default** (newer versions have a `processLocally` mode, but languages and browsers are limited); Firefox barely supports it; poor on accents and terminology |
| **Browser TTS** (`speechSynthesis`) | Browser-native read-aloud | Free, zero latency, zero setup | Voices sound robotic; some voices are remote services that send the question text out. Question text comes from internal code and business rules and is just as sensitive, so use only local voices (`localService`) or a customer-approved TTS (v4.2 correction) |

**Hackathon recommendation:** push-to-talk → browser `MediaRecorder` records → upload to the backend → local faster-whisper transcribes → the text goes to the Interviewer. **Show the question text on screen at the same time,** ask one question at a time, and enforce this in code (the NYU lesson). Text answers are always kept as an equal option.

---

## 3. Camera and video: how we recommend positioning it

**Can do:** audio recording (optional video) as **evidence for senior review.**
- Every score cites the original answer; using Whisper's timestamps, a senior clicks once to jump to that segment, so they **spend 30 seconds on the key part instead of watching 5 minutes of video.**
- A senior may open the recording only in these cases: two failed attempts that need senior sign-off, an appeal by the answerer, and random sampling for scoring calibration.

**Recommend not doing:** having AI judge "confidence, nervousness, or whether they are lying" from the picture or voice and counting it in the score.
1. **Legal:** since February 2025 EU AI Act Article 5(1)(f) prohibits using AI to infer emotions from biometric data (face, voice) in workplaces and education; stress detection is not covered by the medical or safety exceptions. Going global ("out of Melbourne") means we cannot avoid this.
2. **Conflicts with our own promise:** we say we "do not favor people who are eloquent or good at English", and scoring on performance favors exactly those people. In the NYU study international students already reported difficulty expressing themselves under time limits.
3. **Judge Q&A #8 (surveillance)** becomes harder to answer.

**Compromise wording:** video is off by default; it is turned on only by the team for high-risk changes, and the answerer is told; video is for humans only and **does not enter AI scoring;** AI scores content only.

---

## 4. Private Data and Documents: How to Upload, How to Keep It Safe

### 4.1 Hackathon stage (do this now)
- **Use synthetic data throughout:** the fee function is our own; the AML alerts are invented. State "synthetic data only" on the slides.
- Keep the API key in `.env`, not committed to git.
- **If a recording experiment is added later:** before starting, have participants sign a simple informed consent (what is recorded, purpose, who can see it, deletion after the event); delete the raw recordings after the event and keep only anonymized scores.

### 4.2 Product design (to explain to the judges)

| Layer | Approach |
|---|---|
| **Take less data** | The GitHub App requests only the minimum permission to read PR diffs and tickets and does not clone the whole repo (Reviewsaur does the same). Before anything is sent to an LLM, scan for secrets and personal information and redact (e.g. gitleaks, Microsoft Presidio). Customer personal information in scenarios such as AML is redacted by default before processing |
| **Transport and storage** | TLS throughout; audio/video is uploaded by the browser straight to object storage (e.g. S3) via pre-signed URLs, encrypted with KMS, with a separate key per tenant; data stays in the customer's region (e.g. Sydney) |
| **LLM** | Anthropic commercial API: not used for training by default, conversation content not retained by default (except Fable/Mythos-class models, which need 30-day retention); Zero Data Retention can be requested; `inference_geo` can pin data residency; large customers can go through their own cloud account or a single-tenant private deployment |
| **Voice** | Whisper runs on our own server, or inside the customer's network, so audio is not handed to a third party; sensitive scenarios do not use Chrome's default cloud Web Speech |
| **Who can see** | The record belongs to the employee; a senior can open recordings only in the three cases above; every view is logged, and **the employee can see "who viewed my recording and when"** |
| **Retention** | Raw audio/video is auto-deleted after N days (configurable; vivaproof uses 30 days); only transcripts and scores are kept long term, as audit evidence |
| **Compliance** | Complies with the Australian Privacy Act, with prior notice and consent. **No voiceprint or face recognition:** biometric data used to identify people automatically is "sensitive information" with a higher bar. No emotion inference (see section 3) |

**One line for the judges (English):** "We collect the minimum (diff and ticket, not the repo), redact before any model sees it, keep voice transcription in-house, give recordings to humans only on appeal or failure with an access log the employee can see, and never score faces or emotions."

---

## References
- SlopBlock — https://slopblock.pro/
- Gater — https://usegater.app/
- Reviewsaur — https://www.reviewsaur.com/
- Commit Comprehension Gate — https://dev.to/islandbytes/i-built-a-merge-gate-that-quizzes-developers-on-their-own-code-changes-heres-why-and-how-5460
- PR Quiz (HN) — https://news.ycombinator.com/item?id=44726672
- Viva (vivaproof) — https://www.vivaproof.com/
- Viva Vocina — https://viva.vocina.ai/
- Integrevise pilot — https://www.mdpi.com/2813-4346/5/3/59
- 19 AI oral exam platforms compared — https://www.snapsdr.com/blog/ai-oral-exam-roleplay-platforms-universities-2026
- Ipeirotis & Rizakos, Scalable and Personalized Oral Assessments Using Voice AI — https://arxiv.org/abs/2603.18221
- Addy Osmani, Comprehension Debt — https://addyosmani.com/blog/comprehension-debt/
- Web Speech API on-device explainer — https://github.com/WebAudio/web-speech-api/blob/main/explainers/on-device-speech-recognition.md
- Claude API and data retention — https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
- FPF on EU AI Act Art. 5(1)(f) — https://fpf.org/blog/red-lines-under-eu-ai-act-unpacking-the-prohibition-of-emotion-recognition-in-the-workplace-and-education-institutions/
