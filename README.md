# Quiz CLI

An interactive command-line quiz game built with Node.js. It lets you choose a category, answer multiple-choice questions, and review your results at the end.

## Features

- Interactive terminal UI using Node's built-in `readline` module
- Multiple quiz categories
- Configurable question count per round
- Randomized question order
- Immediate feedback after each answer
- Final score summary with review of incorrect answers
- ANSI color output with no external dependencies

## Requirements

- Node.js **18.0.0** or newer

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/miltonospina/effective-doodle.git
cd effective-doodle
npm install
```

> This project does not rely on third-party packages, but running `npm install` keeps the project ready for standard Node workflows.

## Run the quiz

Start the app with:

```bash
npm start
```

Or run the entry file directly:

```bash
node index.js
```

## How to play

1. Choose a category.
2. Select how many questions you want to answer.
3. Enter the number of your answer for each question.
4. Review your score and feedback at the end.
5. Choose whether to play again.

## Available categories

The quiz questions are stored in `data/questions.json` and currently include:

- JavaScript Basics
- Node.js Fundamentals
- General Programming

## Project structure

```text
.
├── index.js            # Application entry point
├── data/questions.json # Quiz questions and categories
├── src/colors.js       # ANSI color helpers
├── src/input.js        # Terminal input helpers
└── src/quiz.js         # Quiz game logic
```

## Testing

The project includes a Node test script:

```bash
npm test
```

If you add new tests, they will run with Node's built-in test runner (`node --test`).

## Customization

You can update or expand the quiz by editing `data/questions.json`.

Each question uses this shape:

```json
{
  "question": "Question text",
  "options": ["Option 1", "Option 2", "Option 3", "Option 4"],
  "answer": 0,
  "explanation": "Optional explanation shown after answering"
}
```

## Tech stack

- Node.js
- ES Modules
- Built-in `fs/promises`, `path`, `url`, and `readline` APIs

## License

MIT
