# quiz-cli

An interactive command-line quiz game for learning JavaScript, built with Node.js and ES modules.

## Features

- Interactive terminal-based quiz experience
- Category selection
- Configurable question count
- Multiple-choice answers
- Score tracking and final results
- Explanation review for incorrect answers
- Play-again flow
- Colorized terminal output for better readability

## Requirements

- Node.js **18 or later**

## Installation

Clone the repository and install dependencies:

```bash
npm install
```

## Running the quiz

Start the application with:

```bash
npm start
```

This runs:

```bash
node index.js
```

## Testing

Run the test suite with Node’s built-in test runner:

```bash
npm test
```

This runs:

```bash
node --test
```

## How it works

The app is organized into a few small modules:

- `index.js` — CLI entry point and game orchestration
- `src/quiz.js` — quiz logic, scoring, progress, and results
- `src/input.js` — terminal input helpers built on `readline`
- `src/colors.js` — ANSI color and style helpers
- `data/questions.json` — quiz question bank

When you start the app, you can:

1. Choose a category
2. Choose how many questions to answer
3. Answer the questions
4. View your results and explanations
5. Play again if you want

## Question categories

The question bank includes:

- **JavaScript Basics**
- **Node.js Fundamentals**
- **General Programming**

Each question contains:

- a question prompt
- multiple-choice options
- the correct answer index
- an optional explanation

## Project structure

```text
.
├── package.json
├── index.js
├── data/
│   └── questions.json
└── src/
    ├── colors.js
    ├── input.js
    └── quiz.js
```

> Note: the repository listing also contains `__MACOSX/` and `.DS_Store` artifacts, which are not part of the application.

## Development notes

- The project uses **ES Modules** (`"type": "module"` in `package.json`)
- The entry point is `index.js`
- Questions are loaded from `data/questions.json`
- Quiz questions are shuffled using the Fisher-Yates algorithm

## License

No license information was provided in the repository.
