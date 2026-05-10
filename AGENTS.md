# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only repository** (the "LLM Course" by Maxime Labonne). It contains a single large `README.md` with educational content about Large Language Models, plus supporting images in `img/`.

There is **no source code, no package manager, no build system, no automated tests, and no runnable services**.

### Linting

- **Markdown lint**: `markdownlint README.md` (installed globally via `npm install -g markdownlint-cli`).
  - The README uses extensive inline HTML for GitHub rendering (badges, images, layout). Expect many MD033 (no-inline-html) and MD013 (line-length) warnings; these are intentional and not bugs.

### Previewing

- Serve the repository with any static HTTP server (e.g. `python3 -m http.server 8080 --directory /workspace`) to view raw markdown/images.
- For a rendered HTML preview, convert `README.md` to HTML using the Python `markdown` library and serve the output.

### Key notes

- All referenced Colab notebooks are hosted externally on Google Colab, not in this repo.
- Edits to the repo are limited to `README.md`, `img/` assets, and `LICENSE`.
