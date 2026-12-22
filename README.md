# Auto Battler

A browser-based character builder and auto-battler built with React, TypeScript, and Vite.

**Live app:** https://w2tong.github.io/auto-battler/

## Features

- Create and manage up to 10 characters across Fighter, Ranger, Rogue, Wizard, and Priest classes
- Customize character attributes, abilities, pets, and equipment
- Equip and organize inventory items with drag-and-drop controls
- Battle randomly generated encounters at levels 1–20
- Earn experience and loot after victories
- Save progress automatically in browser local storage
- Import or export individual characters and complete account data

## Getting Started

### Prerequisites

- Node.js 22 or later
- npm

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Vite will print the local development URL in the terminal.

### Build

```bash
npm run build
```

The production build is written to `dist/`.

### Preview

```bash
npm run preview
```

## Deployment

The main branch is automatically built and deployed to GitHub Pages by `.github/workflows/deploy.yml`.
