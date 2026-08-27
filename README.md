# quiz-cli

An interactive command-line quiz game for learning JavaScript and general programming concepts.

## Features

- Interactive terminal-based quiz experience
- Category selection
- Configurable number of questions per round
- Multiple-choice questions with explanations
- Score tracking and progress display
- Review of incorrect answers at the end
- Replay support for multiple rounds
- Colorized terminal output for a better CLI experience

## Requirements

- **Node.js 18+**
- **npm** (bundled with Node.js)

## Installation

Clone the repository and install dependencies:

```bash
npm install
```

## Usage

Start the quiz:

```bash
npm start
```

This will launch the main CLI flow, where you can:

1. Choose a quiz category
2. Select how many questions to answer
3. Answer questions interactively
4. Review your results
5. Play again if you want

## Testing

Run the test suite with:

```bash
npm test
```

## Project Structure

```text
.
├── index.js
├── package.json
├── data/
│   └── questions.json
└── src/
    ├── colors.js
    ├── input.js
    └── quiz.js
```

### Key files

- **`index.js`** — CLI entry point and main quiz flow
- **`src/quiz.js`** — Quiz logic, scoring, progress, and results
- **`src/input.js`** — Readline-based input helpers
- **`src/colors.js`** — ANSI color utilities for terminal output
- **`data/questions.json`** — Question bank and categories

## Question Bank

The quiz includes three categories:

- JavaScript Basics
- Node.js Fundamentals
- General Programming

Each question includes:

- a prompt
- multiple options
- the correct answer index
- an explanation

## Notes

- The project uses **ES modules**
- The app shuffles questions before each quiz round
- Incorrect answers are shown at the end for review

## Repository Artifacts

Some macOS archive artifacts may be present in the repository, such as:

- `.DS_Store`
- `__MACOSX/`

These are not part of the application itself.