# Full Build Plan

## Source inventory

The supplied PDF is *The Ultimate IQ Test Book* by Philip Carter and Ken Russell (304 PDF pages). Its contents list 25 tests, Tests One through Twenty-Five, followed by Answers and Explanations. The introduction states that the book contains 1,000 practice questions and covers verbal, numerical, diagrammatic, logical reasoning, and lateral thinking. The introduction specifies a 90-minute time limit per test and one point per completely correct answer.

## Product scope

- All 25 tests, preserving the book's test/question order.
- Question formats: multiple choice, typed response, sequence completion, matching/analogy, and diagram/image-based questions as required by the source.
- Full answer key and explanations, linked to the matching question.
- Full-test timed mode (90 minutes) and untimed practice mode.
- Practice by test and reasoning category.
- Review queue for unanswered and missed questions.
- Progress dashboard with per-test and per-category results.
- Responsive, accessible interface.
- Browser-local progress initially; cloud accounts/sync are a separate future feature.

## Data model

Each question will have a stable ID, test number, question number, category, prompt, response type, options where applicable, correct answer, explanation, and source-page reference. Diagram questions will also have an associated cropped/cleaned image asset and alt text where the diagram can be meaningfully described.

## Build sequence

1. Inventory and extract the 25 test sections and answer/explanation section from the PDF.
2. Reconcile each question with its answer and explanation; flag ambiguous OCR/layout cases rather than guessing.
3. Capture and attach diagram assets for visual questions.
4. Load validated question data into the app and implement all interaction types.
5. Add timed test mode, scoring, review, and progress analytics.
6. Validate question counts, answer mappings, image rendering, keyboard/touch interaction, and mobile layouts.
7. Publish via GitHub Pages after repository content is complete.

## Accuracy and copyright handling

The uploaded PDF is the source of truth. Text, answers, and explanations will be checked against the source. The app will not invent missing answers or explanations. Questions with unclear diagrams or extraction errors will be marked for manual review. This is a personal study/learning conversion of the supplied source, not an official standardized IQ assessment.
