# 킹세종 한글서당 · King Sejong Hangeul Seodang

> 2026-Fall Open-Source Software Project (CSC4004-01), Dongguk University — Team C

**Practice Korean handwriting with the K-pop lyrics and K-drama lines you love.**

Watch a short clip, copy the line onto a manuscript grid (*wongoji*) with Apple Pencil, and King Sejong checks your **spelling, spacing, and stroke order**, one after another. Most handwriting apps only check whether the final shape looks right. We grade the writing process itself: which stroke you drew first, and in which direction.

**Try it:** [hangeul-seodang.netlify.app](https://hangeul-seodang.netlify.app) (iPad + Apple Pencil in Safari recommended)

![Learner flow: get started, choose content, write on the grid, get graded, compare, track growth](assets/service-flow.png)

## Why

International students in Korea now number over 300,000, and many of them start Hangeul from zero. Korean is the tool they study with, yet learners practicing alone run into three walls:

1. Even when a character *looks* right, they can't tell whether the stroke order, direction, and balance are correct.
2. They can't see which strokes or jamo they keep getting wrong.
3. Repeating jamo drills is boring, so practice doesn't last.

## Key features

- **Learn with what you like.** Choose K-pop, K-drama, or basic practice, then write a line from a clip of 30 seconds or less.
- **Manuscript grid.** One character per cell, and an empty cell for each space.
- **Three-step grading.** Spelling first, then spacing, then stroke order for the characters you got right.
- **Three levels.** Beginner traces a guide, intermediate copies without one, and advanced writes from dictation.
- **Compare and replay.** Your writing sits next to the answer, and the correct stroke order is animated stroke by stroke.
- **King Sejong as your teacher.** Feedback in Korean or English, EXP, levels, daily streaks, and a jamo collection.

## How grading works

The correction engine receives every stroke as points `[x, y, time, pressure]` and runs this pipeline:

| Step | What it does |
| --- | --- |
| 1. Validate | Checks the sentence, cell count for the level, and field names |
| 2. Recognize | Compares each cell with reference strokes; ambiguous cells get a second read from Gemini |
| 3. Align | Matches the written cells to the target sentence to find character and spacing errors |
| 4. Judge strokes | For correctly written Hangeul cells, checks stroke order, direction, and balance |
| 5. Summarize | Colors each cell and marks each word as right or wrong |
| 6. Explain | Writes short "how to fix it" notes and King Sejong's speech bubble |

Steps 2 and 4 use our reference stroke dictionary of **11,223 characters** (all 11,172 syllables plus 51 jamo).

## Results

| Test | Result |
| --- | --- |
| Correctly written cells accepted (handwriting pad, 151 cells) | 143 cells (94.7%) |
| Fake glyphs accepted (72 jittered/tilted samples) | 0 |
| Stroke errors detected (order, direction, missing, extra; 136,336 samples) | 97.3% on average |
| Full API QA | 81 / 81 checks passed |
| Field test with international students (Nov 18) | English support and the side-by-side stroke replay were the most liked; missed pen touches were fixed by accepting only Apple Pencil input on iPad |

## Architecture

![System architecture](assets/architecture.png)

- **Client:** a React 19 + TypeScript SPA on Netlify collects Apple Pencil strokes in iPad Safari and plays official YouTube clips through the IFrame API.
- **Server:** one Oracle Cloud Ampere A1 instance runs Docker Compose. Only Caddy 2 (TLS, reverse proxy) is exposed. Spring Boot 3.5 (Java 21, JWT) handles login, content, writing records (PostgreSQL 16, jsonb), and rewards.
- **Correction engine:** a stateless FastAPI service (Python 3.12) loads the stroke dictionary and grades each submission. It calls the Gemini API (flash-lite) only for ambiguous cells and for King Sejong's feedback.
- **CI/CD:** Netlify deploys the frontend on every merge. GitHub Actions deploys the server over SSH when CI passes, and the engine on a manual run; `update.sh` keeps the previous image and rolls back automatically if the health check fails.

## Repositories

| Repository | What it is | Stack | License |
| --- | --- | --- | --- |
| [kingsejong-frontend](https://github.com/kingsejong-hangeul-seodang/kingsejong-frontend) | iPad web app | React, TypeScript, Vite | — |
| [kingsejong-server](https://github.com/kingsejong-hangeul-seodang/kingsejong-server) | API, database, engine integration, deployment (237 tests) | Java 21, Spring Boot 3.5, PostgreSQL | — |
| [Python-correction-engine](https://github.com/kingsejong-hangeul-seodang/Python-correction-engine) | Handwriting correction engine (148 tests) | Python 3.12, FastAPI | MIT |
| [kingsejong-hangeul-stroke](https://github.com/kingsejong-hangeul-seodang/kingsejong-hangeul-stroke) | Stroke order, direction, and coordinates for 11,223 characters, built from Noto Sans KR | JSON | SIL OFL 1.1 |

Each repository's README explains how to run it locally. The [server README](https://github.com/kingsejong-hangeul-seodang/kingsejong-server#readme) shows how to run all three together.

## Team

| Name | Role | Main work |
| --- | --- | --- |
| 이동건 (Lee Donggeon) | Team lead · Frontend · Backend · Deployment | Planning, feature and API specs, React and Spring Boot development, single free-tier server design with Docker, Caddy, and Oracle Cloud, CI/CD with automatic rollback, concurrency and failure handling, DB backups, presentation |
| 이승원 (Lee Seungwon) | Frontend | Manuscript grid and pen input, result, answer-comparison, and stroke-order screens, Figma design tokens, server integration |
| 권혁윤 (Kwon Hyeokyun) | Correction engine | Character recognition with Gemini second read, spacing alignment, result summary, feedback and speech-bubble generation, engine API, report draft |
| 유정진 (Yoo Jeongjin) | Correction engine · Data | Reference stroke dataset (extraction, composition, editor), stroke order, direction, and balance judgment, engine experiments, presentation draft |

Advisor: Prof. 윤승현
