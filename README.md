# Obsidian Lite

A lightweight, browser-based markdown note app inspired by Obsidian. Write in markdown, drag files in, stay light.

## Features

- **Drag-and-drop import** — Drop `.md`, `.txt`, and image files from your desktop
- **Markdown editor** — CodeMirror 6 with syntax highlighting
- **Live preview** — Edit, preview, or split view
- **File tree sidebar** — Browse, create, rename, and delete notes
- **Quick open** — `Ctrl/Cmd + P` fuzzy search across notes
- **Wiki links** — `[[note-name]]` links resolve to notes in your vault
- **Themes** — Light, dark, or system
- **Local-first storage** — IndexedDB fallback, or open a folder on disk (Chrome/Edge)
- **PWA** — Works offline after first load

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) and drag markdown files onto the page to get started.

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl/Cmd + P` | Quick open / search |
| `Ctrl/Cmd + S` | Save current note |
| `Ctrl/Cmd + N` | New note |
| `Ctrl/Cmd + \` | Toggle sidebar |

## Build

```bash
npm run build
npm run preview
```

## Tech Stack

- React 19 + TypeScript + Vite
- Tailwind CSS 4
- CodeMirror 6
- marked (markdown preview)
- IndexedDB + File System Access API
- vite-plugin-pwa

See [docs/PRD.md](docs/PRD.md) for the full product requirements document.
