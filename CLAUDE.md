# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A standalone Pomodoro timer application built with vanilla HTML, CSS, and JavaScript. No build tools, dependencies, or bundler — single-file architecture.

## Development

Open `tomato-clock.html` directly in a browser. No build or install steps required.

To preview changes, refresh the browser tab. Use `xdg-open tomato-clock.html` (Linux) to launch.

## Architecture

- **Single file**: `tomato-clock.html` contains all markup, styles, and logic inline
- **No external dependencies**: pure HTML/CSS/JS, no frameworks or CDN imports
- **Timer modes**: Work (25m), Short Break (5m), Long Break (15m) — auto-cycles after 4 work sessions
- **Notifications**: Uses browser Notification API; requests permission on load

## Code Style

- CSS uses BEM-like naming (`.progress-ring .fg`, `.btn-start`)
- JavaScript uses `const`/`let`, arrow functions, and vanilla DOM APIs
- Keep all code inline in the single HTML file — do not split into separate files
