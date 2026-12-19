![Battle against the CPU: the player fleet grid on the left and the enemy grid on the right, with hits and misses marked](docs/media/battle.jpg)

# Battleship Game

A responsive Battleship game built with Phaser 3 and TypeScript.

## Features

- Responsive design that works on desktop and mobile devices
- Animated UI with sound effects
- Classic Battleship gameplay
- Ship placement and rotation
- Single-player mode against a computer opponent, or two players on one device

## Technologies Used

- Phaser 3 - Game framework
- TypeScript - Type-safe JavaScript
- Webpack - Bundling and development server

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm (v6 or higher)

### Installation

1. Clone the repository or download the source code
2. Navigate to the project directory
3. Install dependencies:

```bash
npm install
```

### Development

To start the development server:

```bash
npm start
```

This will start a development server with hot reloading and automatically open your browser.

Alternative development commands:

```bash
npm run dev         # Basic webpack dev server
npm run dev:safe    # Kills any existing server on port 8080 before starting
npm run dev:robust  # Robust server start with error handling
```

To check for TypeScript errors:

```bash
npm run check-ts
```

### Building for Production

To build the game for production:

```bash
npm run build
```

The built files will be in the `dist` directory.

## Project Structure

- `src/` - Source code
  - `scenes/` - Phaser scenes (menu, ship setup, battle against the CPU or a second player, game over)
  - `objects/` - Game objects (Ship, Grid)
  - `assets/` - Game assets (images, audio)
- `dist/` - Built files (created after building)
- `scripts/` - Utility scripts for development

## Game Controls

- Mouse/Touch - Select and place ships, make attacks

## Troubleshooting

If you encounter an `EADDRINUSE` error (port 8080 already in use), try:

```bash
npm run dev:safe
```

Or to kill the process manually:

```bash
node scripts/kill-server.js
```

## Licence

See `LICENSE`. The source is published so it can be read and evaluated.

## Acknowledgments

- Phaser - https://phaser.io/
- Rex's Plugins for Phaser 3 - https://rexrainbow.github.io/phaser3-rex-notes/docs/site/ 