# snippets

A lightweight Markdown notepad for quick notes, drafts, and AI prompts. It supports word-based editing in Chinese.

<img src="assets/preview.png" alt="snippets showing a Markdown checklist and a draft in Chinese" width="480">

## Features

- **Chinese word segmentation** — Move the cursor, select text, or delete a word at a time in Chinese. Double-click to select a word.
- **Block selection** — Separate drafts with `---` on its own line. Press `Ctrl+A` to select the current block, then press it again to select the entire note.
- **Markdown editing** — Highlight Markdown syntax, continue lists automatically, and move lines with `Alt+↑` or `Alt+↓`.
- **Portable on Windows** — Run the executable without installing it. Notes are stored as plain `.md` files next to the executable.

## Development

Requires Node.js, Rust, and the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) for your platform.

```bash
npm install          # Install dependencies
npm run tauri dev    # Run in development mode
npm test             # Run tests
npm run tauri build  # Build the desktop app
npm run icon         # Regenerate app icons
```
