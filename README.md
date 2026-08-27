# Quiz CLI

Quiz CLI is a Node.js command-line trivia game for the terminal. It lets you pick a category, choose how many questions to play, answer interactively, track your score and progress, and review any questions you missed at the end.

## Overview

This project is built as a simple, polished CLI experience with:

- category selection
- configurable question count
- progress and score tracking
- colored terminal output
- feedback after each answer
- final results summary
- review of incorrect answers
- replay support without restarting the process

## Features

- Interactive terminal quiz experience
- Question bank organized by category
- Randomized question order
- Multiple-choice answers
- Immediate correctness feedback
- Running score and progress display
- Final score summary
- Review of incorrect answers with explanations
- Built-in prompts for replaying the game
- No external runtime dependencies

## Requirements

- **Node.js 18+**
- A terminal that supports ANSI color output

This project uses **ES modules**.

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/miltonospina/effective-doodle.git
cd effective-doodle
npm install
```

> There are no external runtime dependencies, but running `npm install` will prepare the project and ensure the local npm environment is ready.

## Usage

Start the quiz with:

```bash
npm start
```

Or run the entry point directly:

```bash
node index.js
```

### What happens when you run it

1. A welcome banner is displayed
2. You select a category
3. You choose how many questions to answer
4. The quiz begins
5. Your answers are evaluated immediately
6. A final results screen is shown
7. Incorrect answers can be reviewed with explanations
8. You can choose to play again

## Scripts

| Script | Command | Description |
| --- | --- | --- |
| `start` | `node index.js` | Launches the quiz CLI |
| `test` | `node --test` | Runs the test suite |

Run tests with:

```bash
npm test
```

## Project Structure

```text
.
├── index.js
├── data/
│   └── questions.json
├── src/
│   ├── colors.js
│   ├── input.js
│   └── quiz.js
└── package.json
```

### Key files

- **`index.js`** — Main entry point. Loads quiz data, shows the welcome flow, handles category/question selection, starts the quiz, and manages replay/error handling.
- **`src/quiz.js`** — Core quiz engine. Handles shuffling, scoring, progress updates, interactive questioning, final results, and review of missed questions.
- **`src/input.js`** — `readline`-based helpers for prompts, selections, yes/no confirmations, and pause/continue interactions.
- **`src/colors.js`** — ANSI color formatting helpers for terminal output.
- **`data/questions.json`** — Quiz content organized by category.
- **`package.json`** — Project metadata and npm scripts.

## Quiz Data Format

Quiz questions live in `data/questions.json` and are grouped by category.

Each question should include:

- `question` — the question text
- `options` — an array of answer choices
- `answer` — the index of the correct option
- `explanation` — a short explanation shown after the quiz review

### Example

```json
{
  "javascript": [
    {
      "question": "What does `typeof null` return?",
      "options": ["null", "object", "undefined", "number"],
      "answer": 1,
      "explanation": "`typeof null` returns 'object' due to a long-standing JavaScript quirk."
    }
  ]
}
```

### Notes

- `answer` is zero-based, so `0` means the first option
- Categories can contain any number of questions
- Questions are shuffled when the quiz starts

## Extending the Quiz

To add more content or adapt the game:

### Add new questions
Edit `data/questions.json` and add entries under an existing category or create a new category.

### Add a new category
Create a new top-level key in `data/questions.json`:

```json
{
  "general": [],
  "science": [],
  "history": []
}
```

### Customize terminal styling
Update `src/colors.js` to change color formatting or add new styles.

### Adjust quiz behavior
Modify `src/quiz.js` to change:

- scoring rules
- progress display
- shuffling behavior
- review flow
- end-of-quiz messaging

### Change prompts or input flow
Update `src/input.js` if you want to alter the selection or confirmation experience.

## Development Notes

- The app is designed to run entirely in the terminal.
- It reads quiz data from a local JSON file.
- It is structured to keep input handling, styling, and quiz logic separated for maintainability.

## License

No license information was provided in the repository context. Add one if you plan to share or distribute the project.
