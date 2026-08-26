# Quiz CLI

## Quick Start

```bash
npm install
npm start
```

Follow the prompts to choose a category, select how many questions to answer, and enter the number for each answer.

## High-Level Description

Quiz CLI is an interactive terminal quiz game built with Node.js and ES modules.

It helps users practice JavaScript, Node.js, and general programming fundamentals in a fast, browser-free format. The project is aimed at:

- Beginners learning programming basics
- Developers who want quick terminal-based practice
- Contributors exploring a small Node.js CLI application

## Features

- Interactive command-line quiz flow with numbered answer selection
- Multiple categories:
  - JavaScript Basics
  - Node.js Fundamentals
  - General Programming
- Optional question count selection per run
- Immediate correctness feedback after each answer
- Explanations for each question
- Final score summary with performance messaging
- Review of incorrect answers at the end
- Built with native Node.js APIs and no runtime dependencies

## Project Structure

- `index.js` - Main entry point; loads questions, starts the quiz loop, and coordinates user flow
- `src/quiz.js` - Quiz class, scoring, progress tracking, and results rendering
- `src/input.js` - Readline helpers for prompts, selection, confirmation, and pause handling
- `src/colors.js` - ANSI color helpers for terminal styling
- `data/questions.json` - Quiz questions organized by category
- `package.json` - Project metadata, scripts, and Node.js engine requirement

## Getting Started

### Prerequisites

- Node.js 18 or newer
- A terminal that supports ANSI escape codes

### Setup

1. Clone the repository.
2. Install dependencies:

   ```bash
   npm install
   ```

   The project currently has no external dependencies, but this command keeps the local environment aligned with the package setup.

### Run the application

```bash
npm start
```

### Test

```bash
npm test
```

### Basic Usage

1. Start the app.
2. Choose a category.
3. Choose how many questions to answer.
4. Enter the number of your selected answer.
5. Review your score and incorrect answers.
6. Choose whether to play again.

### Question Data

To customize the quiz, edit `data/questions.json`.

Each question should include:

- `question`
- `options`
- `answer` as the zero-based index of the correct option
- `explanation` for feedback shown after answering

### Notes

- Questions are shuffled each time a quiz starts.
- Scores are not persisted between runs.
- Add this section if you want to document future categories, contribution guidelines, or release notes.