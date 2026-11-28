# Emmanuel Onwuka

Computer Science student at Liberty University, concentrating in Software Engineering. Seeking a **Summer 2027 software engineering internship**, with interests in full-stack development and AI applications.

I build projects around problems I care about, from football predictions with friends to financial document search. I also contribute to Liberty's AI Club.

## Featured work

### Rivalry Court — full-stack FPL companion

A social game where friends privately lock predictions before a Fantasy Premier League deadline, then compare results and track calibration with Brier scores.

- React and TypeScript frontend; FastAPI backend; PostgreSQL with Alembic migrations.
- Magic-link authentication, private groups, server-enforced deadlines, and append-only prediction and score records.
- API and frontend tests, PostgreSQL checks in GitHub Actions, and Docker-based local setup.
- [Try the deployed app](https://rivalry-court-web.onrender.com) (email sign-in; the free API may take about a minute to wake).
- [Public case study: screenshots, architecture, and a 60-second walkthrough](projects/rivalry-court.md).
- [Source code](https://github.com/emanster2006-ai/rivalry-court). Production end-to-end verification is still in progress.

### [SkyWatch — Liberty University AI Club](https://github.com/LU-AI-Club/ai-club-skywatch)

A school team project building aircraft detectors from ADS-B observations. **My contribution is the proximity geometry and detector integration**, not the entire platform.

- 7 merged PRs, including [#9 proximity geometry](https://github.com/LU-AI-Club/ai-club-skywatch/pull/9) (local coordinate projection, velocity conversion, closest-approach time, predicted separation) and [#17 detector integration](https://github.com/LU-AI-Club/ai-club-skywatch/pull/17) (connect alignment, pair selection, geometry, and rules; one detection per aircraft pair).
- Tuning from root-cause analyses on a 1,128-detection Lynchburg replay: [#64](https://github.com/LU-AI-Club/ai-club-skywatch/pull/64) drops pairs more than 10 nm apart (1,128 to 898) and [#65](https://github.com/LU-AI-Club/ai-club-skywatch/pull/65) lowers the low-severity vertical limit from 1000 to 900 ft (1,128 to 869).
- [#88](https://github.com/LU-AI-Club/ai-club-skywatch/pull/88) analyzes where straight-line prediction breaks down near KLYH; [#96](https://github.com/LU-AI-Club/ai-club-skywatch/pull/96) adds a `detector_runs` table with start/finish heartbeats.
- [#143](https://github.com/LU-AI-Club/ai-club-skywatch/pull/143) adds a React/TypeScript proximity dashboard page (merged Nov 17, 2026).
- The project scaffold, shared contracts, and the other detectors are team work.

### [SecureRAG](https://github.com/emanster2006-ai/Project-w-emanster)

**[Live demo](https://securerag-replay.vercel.app)**: step through recorded grounding-benchmark cases in the browser.

Financial question answering over SEC filing evidence, using hybrid retrieval, reranking, structured generation, and experimental security controls.

- **I've done all development since October 2026:** the Next.js frontend, API integration, CI/CD, API hardening, the retrieval benchmark and improvements, the answer-accuracy evaluation, and the counterfactual grounding benchmark. A teammate, Erik Ellis, wrote the initial scaffold (March to April 2026).
- Raised top-5 retrieval recall from 70% to 94% (top-8: 96%) on 150 FinanceBench questions with company and fiscal-period chunk headers and fiscal-year-aware reranking. The benchmark runs without API keys (`make retrieval-bench`); [results and rejected experiments](https://github.com/emanster2006-ai/Project-w-emanster/blob/main/docs/BENCHMARKS.md).
- 172 backend, 15 frontend, and 4 browser (Playwright) tests in CI, plus a dependency audit. [Screenshots of real answers](https://github.com/emanster2006-ai/Project-w-emanster#demo).
- Answers 120/150 FinanceBench questions correctly (80.0%), judged by a second model with every miss checked by hand ([results](https://github.com/emanster2006-ai/Project-w-emanster/blob/main/docs/BENCHMARKS.md)).
- Built a counterfactual benchmark that edits the retrieved filing four ways (figure changed, other year changed, evidence removed). It caught the model inventing figures when the evidence was missing; a one-rule prompt fix raised held-out passes from 10/15 to 12/15, but a paired 150-question rerun showed it over-refusing answerable calculations, so it was kept opt-in ([method and results](https://github.com/emanster2006-ai/Project-w-emanster/blob/main/docs/COUNTERFACTUAL.md)). [Case study and evidence limits](projects/secure-rag.md).

## Tools I use

Python · TypeScript · React · Next.js · FastAPI · PostgreSQL · Docker · GitHub Actions

## Contact

- Email: [emanster2006@gmail.com](mailto:emanster2006@gmail.com)
- GitHub: [@emanster2006-ai](https://github.com/emanster2006-ai)
