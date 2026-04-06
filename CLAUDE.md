# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file static portfolio/application page for Vijay Satya Prakash, presenting a Chief of Staff application to United Global Supply LLC. No build tooling, bundlers, or dependencies — just `index.html`.

## Development

- **Run**: Open `index.html` directly in a browser, or use any static dev server (e.g. `npx serve`, `npx http-server`, or VS Code Live Server).
- **No build step**: The project is intentionally a plain HTML file with inline CSS and JavaScript. There are no npm scripts, package.json, linting, or test infrastructure.

## Architecture

Everything lives in `index.html`. The structure:

- **CSS** is fully inline (`<style>` block), using CSS custom properties for theming in `:root`, CSS animations (blob movements, fade-up reveals, bar-fill transitions), and utility-style inline styles for layout.
- **Layout**: 3-column CSS Grid (`1fr 1.55fr 1fr`) — Sender Identity (Col 1), Email Submission Card (Col 2), Impact Numbers (Col 3).
- **JavaScript** is minimal (~15 lines): mouse-following spotlight effect and progress bar animation trigger on load.
- **Fonts**: Fetched from Google Fonts (Archivo Black + DM Sans).

## Key Design Patterns

- Gradient mesh background via blurred div blobs with CSS animations
- `.grad-text` utility for gradient-colored headings
- `.bar-fill` with `--w` CSS variable for animated progress bars
- `.card`, `.pill` reusable CSS classes
- `.hover-card` for subtle hover transitions
- `.r1`–`.r8` classes for staggered `fadeUp` animations

If making changes, keep the page self-contained — avoid adding external dependencies unless necessary.
