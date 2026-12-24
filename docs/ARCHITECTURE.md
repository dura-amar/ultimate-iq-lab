# Frontend architecture

## Runtime model

IQ LAB is a static, client-side application. There is no build step, server API, authentication or cloud database. GitHub Pages can serve the repository directly.

## Application layers

- `index.html`: semantic app shell, navigation and view containers.
- `assets/css/app.css`: shared visual tokens, responsive layout, dashboard, question workspace and result styles.
- `assets/js/app.js`: view navigation, test loading, answer capture, timer, grading, results and browser-local persistence.
- `data/test-NN.json`: one source-aligned test bank per test.

## Test-bank conventions

Each bank includes a test title, question count, source references and a `questions` array. Each question uses its source question number (`n`), category, prompt, answer and explanation. Optional `options` provide multiple-choice responses. A truthy `visual` field marks a question as dependent on an original figure; these questions remain in the book sequence but are not currently playable or scored.

The current question banks contain some legacy type variations. The interface uses `options` to determine choice input and otherwise presents a text response. Multi-part string answers are entered as comma-separated values. The grading logic normalizes case and whitespace and supports slash-separated answer alternatives.

## Browser storage

- `iqlab-test-NN`: latest completed result for a test.
- `iqlab-draft-NN`: in-progress answers, current question index and remaining time.

Storage is local to the current browser profile. Clearing browser storage removes this progress.

## Extension points

1. Add a new `data/test-NN.json` bank and register its number in the `TESTS` list and `TEST_META` map in `assets/js/app.js`.
2. Add original diagram crops and accessible descriptions before enabling visual questions.
3. Add response-type renderers and matching graders when new question formats are introduced.
4. Introduce an authenticated backend only as a separate, explicitly scoped feature; do not assume local progress is cloud-synced.
