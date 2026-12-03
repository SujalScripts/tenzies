# Tenzies

A fast, approachable dice game built with React and Vite. Roll ten dice, hold the values you want to keep, and continue rolling until every die shows the same number.

## Features

- Ten independently generated dice
- Hold and release individual dice between rolls
- Automatic win detection
- Confetti celebration when the game is won
- New-game reset with a single button
- Keyboard-accessible dice and game controls
- Screen-reader announcements for win state

## How to Play

1. Select **Roll** to roll all dice that are not currently held.
2. Click a die to hold it at its current value.
3. Click a held die again to release it.
4. Continue rolling until all ten dice are held and show the same value.
5. Select **New Game** to start a fresh round.

Held dice turn green, while the values of released dice change on the next roll.

## Built With

- React 18
- Vite
- JavaScript
- CSS
- Nano ID
- React Confetti

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

```bash
npm install
```

### Run Locally

```bash
npm start
```

Vite will print the local development URL in the terminal, usually `http://localhost:5173`.

You can also use:

```bash
npm run dev
```

## Available Scripts

| Command           | Description                           |
| ----------------- | ------------------------------------- |
| `npm start`       | Starts the Vite development server    |
| `npm run dev`     | Starts the Vite development server    |
| `npm run build`   | Creates a production build            |
| `npm run preview` | Locally previews the production build |

## Project Structure

```text
.
├── App.jsx        # Main game state and win logic
├── Die.jsx        # Individual die component
├── index.jsx      # React entry point
├── index.css      # Application styles
├── index.html     # HTML template
├── vite.config.js # Vite configuration
└── package.json   # Dependencies and scripts
```

## How It Works

The main `App` component creates ten random dice and tracks a held state and unique ID for each die. During a roll, only dice that are not held receive a new value. The game is won when every die is held and all displayed values match.

React Confetti is displayed after the win condition is met, and the main action button changes from **Roll** to **New Game**.
