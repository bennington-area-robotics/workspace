# Bennington Area Robotics

A collection of independent Git repositories for Bennington Area Makers (BAMVT) robotics programs — two Jekyll websites, FTC robot code, and publications — managed together through a shared VS Code workspace (`bennington-area-robotics.code-workspace`).

This is not a monorepo. The parent `workspace` repository tracks only the shared workspace configuration and this file. The `.github/` folder and each project under `web/`, `sdk/`, `onbot/`, and `publications/` are separate Git repositories, ignored by the parent, each with its own history and configuration. They are not Git submodules. Run Git commands from inside the project you are changing, and follow that project's own `README.md`, `AGENTS.md`, or `CLAUDE.md` when it has one.

## Websites

- **`web/robotics.bamvt.com/`** — Team site at `robotics.bamvt.com`. Jekyll + GitHub Pages.
- **`web/bamvt.com/`** — Main org site at `www.bamvt.com`. Jekyll + GitHub Pages.

Both sites use kramdown markdown and the `jekyll-redirect-from` plugin. GitHub Pages builds and deploys them on push. Each site has a Gemfile for local Jekyll builds and previews; follow the commands in its `AGENTS.md`, and run `bundle exec jekyll build` to check a change before pushing.

## Robot Code

- **`sdk/`** — Android Studio (Gradle) projects for FTC teams 18650 and 32473, across multiple seasons. Uses the FTC SDK and AprilTag vision, with Road Runner in the Into the Deep code and Pedro Pathing in the Decode and BIOBUZZ code.
- **`onbot/`** — OnBot Java and Blocks code for direct Control Hub programming.

## Publications

- **`publications/`** — Documents written and published by the robotics program, kept with the sources that build them.
- **`publications/robotics-design-field-guides/`** — Robotics Design Field Guides for the FTC BIOBUZZ 2026–27 season: five illustrated PDF volumes on feeders, turret-mounted launchers, ground intakes, turret drive mechanisms, and robot localization. Python generators (Python 3.12, ReportLab) in `guides/` build volumes 02–05 into the ignored `dist/` folder through `build.py`. The volume 01 generator has not been located, so that volume survives only as PDFs. Released editions in `published/` are preserved as publication records and are not edited in place. Read its `README.md`, `AGENTS.md`, and style guide in `resources/` before making changes.

## Teams

- **Team 18650** — Cookie Clickers
- **Team 32473** — Bennington Bolts and Biscuits

## Conventions

- Website content is authored in Markdown (`.md`) with YAML front matter.
- Layouts use inline HTML/CSS — no CSS framework.
- Robot code follows standard FTC SDK project structure.
