# Quiz CLI

Quick start: run `npm start` to launch the interactive quiz in your terminal.

## High-Level Description

Quiz CLI is a terminal-based quiz game built with Node.js. It helps users practice JavaScript and general programming fundamentals through a simple interactive command-line experience.

It solves the problem of making quick, low-friction practice available without a browser or external services. The app is designed for:

- Developers learning JavaScript and Node.js
- Beginners who want lightweight practice in the terminal
- Contributors who want a small ES modules-based CLI example

## Features

- Interactive command-line quiz flow with numbered answer selection
- Multiple categories, including JavaScript Basics, Node.js Fundamentals, and General Programming
- Configurable quiz length: all questions, 3 questions, or 5 questions when available
- Immediate feedback after each answer
- Explanations shown for each question
- Final score summary with performance messaging
- Review of incorrect answers at the end
- Built using native Node.js APIs and no external dependencies

## Project Structure

- `index.js` — main entry point; loads questions, handles the app loop, and coordinates the quiz flow
- `src/quiz.js` — quiz logic, scoring, progress tracking, and results rendering
- `src/input.js` — readline helpers for prompts, selection, confirmation, and pause handling
- `src/colors.js` — ANSI color helpers for terminal styling
- `data/questions.json` — quiz content organized by category
- `package.json` — project metadata, scripts, and Node.js engine requirement

## Getting Started

### Prerequisites

- Node.js 18 or newer
- A terminal that supports ANSI colors

### Setup

1. Clone the repository.
2. Install dependencies:

   ```bash
   npm install
   ```

   The project currently has no runtime dependencies, but running `npm install` will prepare the local project environment and create a lockfile if needed.

### Run the app

```bash
npm start
```

### Test

```bash
npm test
```

### Basic Usage

When the app starts:

1. Choose a quiz category.
2. Choose how many questions to answer.
3. Enter the number of your selected answer.
4. Review your score and incorrect answers.
5. Decide whether to play again.

### Customizing Questions

Add or edit quiz content in `data/questions.json`.

Each question should include:

- `question`
- `options`
- `answer` as the zero-based index of the correct option
- `explanation` for feedback

### Notes

- The questions are shuffled each time a quiz starts.
- There is no persistent storage for scores or progress.
- Add this section if you want to document future categories, contribution guidelines, or release notes.