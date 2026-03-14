# Bennington Area Robotics

Monorepo for Bennington Area Makers (BAMVT) robotics programs — two Jekyll websites and FTC robot code.

## Websites

- **`bennington-area-robotics.github.io/`** — Team site at `robotics.bamvt.com`. Jekyll + GitHub Pages.
- **`bamvt.com/`** — Main org site at `dev.bamvt.com`. Jekyll + GitHub Pages.

Both sites use kramdown markdown and the `jekyll-redirect-from` plugin. No local build tooling — Jekyll builds run on GitHub Pages on push.

## Robot Code

- **`sdk/`** — Android Studio (Gradle) projects for FTC teams 18650 and 32473, across multiple seasons. Uses FTC SDK, Road Runner, and AprilTag vision.
- **`onbot/`** — OnBot Java and Blocks code for direct Control Hub programming.

## Teams

- **Team 18650** — Cookie Clickers
- **Team 32473** — Bennington Bolts and Biscuits

## Conventions

- Website content is authored in Markdown (`.md`) with YAML front matter.
- Layouts use inline HTML/CSS — no CSS framework.
- Robot code follows standard FTC SDK project structure.
