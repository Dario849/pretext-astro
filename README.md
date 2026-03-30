# Astro + pretext playground

This repository is an Astro-powered web page for trying and validating the
[@chenglou/pretext](https://github.com/chenglou/pretext) JavaScript library.
The goal is to experiment with multiline text measurement and layout behavior
in a simple browser environment.

## Purpose

- Provide a minimal Astro app to integrate and exercise pretext.
- Offer a quick sandbox for visual checks and layout experiments.
- Keep setup lightweight for iteration and learning.

## Getting started

```bash
git clone https://github.com/Dario849/pretext-astro.git
cd pretext-astro
pnpm install
```

Run the local dev server:

```bash
pnpm run dev
```

Open the app at `http://localhost:4321`.

## Available scripts

```bash
pnpm run dev      # Start Astro dev server
pnpm run build    # Build production output
pnpm run preview  # Preview production build locally
```

## Project structure

- `src/pages/index.astro` - Main page used to test pretext integration.
- `public/` - Static assets served by Astro.

## Notes

pretext is a text measurement and layout library, not a test runner. This
project uses Astro to host a page where that layout behavior can be explored.

## Acknowledgements

- [Astro](https://astro.build/) - Web framework for content-driven sites.
- [pretext](https://github.com/chenglou/pretext) - JavaScript/TypeScript library for multiline text measurement and layout.
