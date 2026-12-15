# Copilot instructions

## Project shape

- `index.html` is the complete app: semantic HTML, inline CSS, and plain JavaScript. Keep it static and dependency-free unless a task explicitly changes that requirement.
- Quiz content lives in the `questions` array. The `correct` field is a zero-based index into that question's `answers`.
- Quiz state and transitions are handled in the same file: `renderQuestion()` displays a question, `selectAnswer()` scores and gives feedback, the next button advances or shows results, and the restart button resets the quiz.

## Commands and validation

- There are no configured build, lint, or automated test commands.
- Run the app by opening `index.html` directly in a browser; no server is required.
- For a manual smoke test, check a correct and incorrect answer, progress and score updates, the results screen, and replay.

## UI conventions

- Keep answers as native buttons and progress as a native `<progress>` element. Preserve live answer feedback and focus movement when changing questions or showing results.
- Keep light and dark colors in the CSS custom properties and the `prefers-color-scheme: dark` rule.
- Gate spatial feedback animations with `prefers-reduced-motion: no-preference`.
- Keep question and answer text rendered through DOM `textContent`, not HTML strings.
