# Technical Architecture — What Is Built vs Planned

> 30 Sep 2026. Diagrams of the **current build and the MVP plan**. Solid = built; dashed = planned. For the complete product design (entry points, question pipeline, data security) see [Product Architecture](Product-Architecture); for the layer-by-layer table see section 8 of the [Viva Plan](Viva-Plan).

## 1. System Architecture

![Technical architecture: built vs planned components](assets/technical-architecture.png)

- **Built:** browser client (vanilla JS, MediaRecorder), FastAPI backend on Uvicorn with the learning loop, deterministic scorer, gap tracker and pilot toolkit, SQLite for persistent gap records, GitHub CI (14 tests passing).
- **Planned (dashed):** Claude Sonnet for the interview (asks only, no grading) and faster-whisper for local speech-to-text.

## 2. Use Cases

![Use case diagram: built vs planned MVP use cases](assets/use-case-diagram.png)

| Actor | Built | Planned (MVP) |
|---|---|---|
| Developer | Predict code behaviour; see the answer and gap; re-test on a new task | Answer AI follow-up (≤2 questions, via the Claude API); view mastery trend |
| Senior reviewer | — | Replay and add a correction |
| Pilot researcher | Run a randomised pilot; export blinded review | — |
