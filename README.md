# Orbit Quiz

Orbit Quiz is a small, dependency-free space trivia game. Answer ten multiple-choice questions, track your score and progress, and replay the quiz when you finish. The interface supports light and dark color schemes and respects reduced-motion preferences.

## Run locally

No build tools or server are required. Open `index.html` in a web browser.

To change the quiz, edit the `questions` array in `index.html`. Each question has a category, question text, four answers, and a zero-based `correct` answer index.

## GitHub Pages

The GitHub Actions workflow publishes the static site to GitHub Pages when a commit reaches the `main` branch. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.
