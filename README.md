# Markdown Previewer

A lightweight, browser-based Markdown editor with live preview, syntax highlighting, and export tools. It runs directly in the browser and requires no build step.

## Features

- Real-time GitHub-flavored Markdown preview
- Split, editor, preview, and raw HTML view modes
- Light and dark themes
- Autosave using browser local storage
- Markdown toolbar for headings, emphasis, links, lists, tables, quotes, code, and task lists
- Open or drag-and-drop `.md`, `.markdown`, or `.txt` files
- Word, character, and estimated reading-time statistics
- Scroll synchronization between the editor and preview
- XSS protection through DOMPurify
- Export or copy content as Markdown, standalone HTML, PDF, Word, or plain text

## Use

Open `index.html` in a modern browser, or serve the project locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl/Cmd + B` | Bold |
| `Ctrl/Cmd + I` | Italic |
| `Ctrl/Cmd + K` | Insert link |
| `Ctrl/Cmd + S` | Export Markdown |
| `Tab` | Insert two spaces |

## Dependencies

The app loads these libraries from CDNs:

- [marked](https://marked.js.org/) for Markdown parsing
- [DOMPurify](https://github.com/cure53/DOMPurify) for HTML sanitization
- [highlight.js](https://highlightjs.org/) for code syntax highlighting

An internet connection is required for the preview libraries to load.

## License

No license has been specified for this repository.
