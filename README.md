# IQ LAB

A responsive, browser-based self-study workspace built around *The Ultimate IQ Test Book* by Philip Carter and Ken Russell.

## Current collection

- Five digitized tests are available (Tests One–Five).
- Each test contains 40 questions, preserving the source sequence.
- Diagram-dependent questions remain visible in the sequence but are deferred until their original figures are attached.
- Timed practice, question navigation, answer review and explanations are available for playable questions.
- The dashboard summarizes completed sessions from browser-local records.
- Flashcards and topic guidance support independent study.

## Project structure

```text
ultimate-iq-lab/
├── index.html              # App shell and view structure
├── assets/
│   ├── css/app.css         # Design system, layout and responsive styles
│   └── js/app.js           # Navigation, test engine and local progress
├── data/
│   ├── test-01.json
│   ├── test-01-batch-01.json
│   ├── test-02.json
│   ├── test-03.json
│   ├── test-04.json
│   └── test-05.json
├── docs/
│   └── ARCHITECTURE.md     # Frontend structure and data conventions
├── BUILD_PLAN.md
└── README.md
```

## Run locally

Open the repository through a static web server (recommended), for example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`. The app loads question banks with `fetch()`, so opening the HTML file directly via `file://` may prevent data loading in some browsers.

## Deploy

The project is compatible with GitHub Pages. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.

## Progress and privacy

Progress is stored in the current browser using `localStorage`. It does not sync across devices and there is no account or backend service. Draft answers are saved during a session; completed results are saved per test.

## Current limitations

- The collection currently contains Tests One–Five, not all 25 tests in the source book.
- Diagram assets have intentionally been deferred; those questions are retained but excluded from scoring.
- Flashcards and topic guidance are fixed learning content, not a live AI tutor.
- The app is an independent study aid, not an official or validated IQ assessment and does not calculate a standardized IQ score.

## Source and attribution

The supplied book is the source of truth for transcribed questions, answers and explanations. Refer to the original publication for the complete material and diagrams. This app is an independent learning companion.
