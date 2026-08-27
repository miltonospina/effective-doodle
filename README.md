# quiz-cli

An interactive command-line quiz game for learning JavaScript, built with Node.js and ES modules.

## Features

- Category-based quiz selection
- Configurable question count
- Shuffled questions for each run
- Score tracking and answer review
- Terminal-friendly prompts and colored output
- Replay support after finishing a quiz

## Prerequisites

- [Node.js](https://nodejs.org/) **v18.0.0 or later**

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/miltonospina/effective-doodle.git
cd effective-doodle
npm install
```

## Running the app

Start the quiz with:

```bash
npm start
```

This runs:

```bash
node index.js
```

## Testing

Run the test suite with:

```bash
npm test
```

This uses Node's built-in test runner:

```bash
node --test
```

## How it works

The app:

1. Loads quiz questions from `data/questions.json`
2. Shows a welcome banner
3. Lets the user choose a category and number of questions
4. Runs the quiz loop
5. Displays results and a review of incorrect answers
6. Offers the option to replay

## Question data format

Questions are stored in `data/questions.json` and grouped by category:

- `javascript` — JavaScript Basics
- `nodejs` — Node.js Fundamentals
- `general` — General Programming

Each question entry includes:

- `question`
- `options`
- `answer` — index of the correct option
- `explanation`

Example structure:

```json
{
  "javascript": [
    {
      "question": "What does `typeof []` return?",
      "options": ["array", "object", "undefined", "null"],
      "answer": 1,
      "explanation": "Arrays are objects in JavaScript, so typeof [] returns 'object'."
    }
  ]
}
```

## Project structure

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

## Key modules

### `index.js`
CLI entry point that loads questions, handles category and question count selection, and starts the quiz.

### `src/quiz.js`
Contains the `Quiz` class, which manages:

- current question index
- score
- answer history
- shuffled question order
- results and review output

### `src/input.js`
Terminal input helpers for:

- creating the readline interface
- prompting the user
- selecting from options
- confirmations
- press-enter pauses

### `src/colors.js`
ANSI color and style helpers for terminal output.

## Notes

- The project uses native ES modules (`"type": "module"`).
- The codebase is designed to be simple and easy to extend with more categories or questions.

## Adding more questions

To expand the quiz, add new question objects to `data/questions.json` using the same schema as the existing entries.