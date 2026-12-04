# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is the GitHub profile README repo for `cakazies`. The repo name matches the username, so GitHub renders `README.md` on the profile page. There is no application code, build, lint, or test suite. The work here is editing `README.md` and the one GitHub Actions workflow.

## Structure

- `README.md`: the profile page. It is plain Markdown with inline HTML (`<div>`, `<p align="center">`, `<img width/height>`), because GitHub's Markdown renderer has no layout of its own. All images load from external URLs, so the repo holds no local assets:
  - Tech icons come from the devicons CDN (`cdn.jsdelivr.net/gh/devicons/devicon/icons/<name>/<name>-<variant>.svg`), each rendered at `width="24"`. CI tools that devicons lacks use shields.io badges at `height="20"`.
  - The Activity charts are WakaTime share SVGs.
  - The "Random" section shows the snake SVG plus live random images (cataas.com, random-d.uk). These change on every load by design.
- `.github/workflows/snake.yml`: uses `Platane/snk/svg-only@v3` to build `dist/snake.svg` (palette `github-dark`) from the contribution graph, then pushes it to the **`output` branch** with `crazy-max/ghaction-github-pages`. The README loads it from `raw.githubusercontent.com/cakazies/cakazies/output/snake.svg`. Do not commit `dist/` or the SVG to `master`.

## Workflow notes

- The default branch is `master`, not `main`. The workflow's `push` trigger targets `master`, so every push to `master` regenerates the snake.
- To preview a change, push it, or paste the README into a GitHub Markdown preview. GitHub strips most inline styles and scripts, so stick to the HTML attributes the README already uses.
- Commit messages follow conventional commits (`fix: ...`, as in the existing history).
