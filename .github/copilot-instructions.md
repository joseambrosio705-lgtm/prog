<!--
Guidance for AI coding agents working on this repository.
Keep this file short (20-50 lines) and strictly focused on patterns discoverable in the codebase.
-->
# AI assistant instructions — Notes Sencillas (single-file SPA)

Repository snapshot
- Single-page, static web app: `index.html` is the entire app (UI, CSS, JS).
- Uses Bootstrap v5 CDN for layout and styling.
- Data is stored in browser `localStorage` under the key `notes` as a JSON array of objects.

Key code locations and elements
- `index.html` — primary file. The script block at the bottom contains all app logic.
- Important DOM IDs: `note-form`, `title`, `content`, `notes-container`, `clear-all`.
- Data shape: array of objects like `{ titulo: string, texto: string }` (note: Spanish property names).

What AI agents should know and preserve
- This is a static, client-only app. There is no backend, build, or bundler.
  - Avoid introducing server-only patterns unless you add a migration plan.
- The `localStorage` key `notes` and the object shape (`titulo`, `texto`) are relied on
  by existing code. If you rename the key or fields, include a migration step that reads
  both old and new formats and migrates data.
- UI copy and variable names use Spanish — follow the same naming/labels for consistency
  unless the user explicitly requests internationalization.

Common patterns to follow when editing
- DOM-first imperative updates: new features should follow the existing pattern of
  creating elements and wiring events in `renderNotes()` and attaching listeners after
  elements are inserted into the DOM.
- Form handling: `handleFormSubmit(event)` prevents default and performs validation.
  Keep the same validation style (simple required checks and alert messages) unless
  you centralize validation with clear tests.

Developer workflows (no build system)
- Open `index.html` directly in a browser for quick testing. For a local server (recommended):

```powershell
# from repository root
# python -m http.server 8000
# or, if you have VS Code: use Live Server extension to serve and auto-reload
```

Debugging tips
- Use browser DevTools → Application → Local Storage to inspect `notes` and the JSON shape.
- Console logs are acceptable for quick debugging; if adding persistent debug code, gate it
  behind a clearly named flag (e.g., `DEBUG = true`) and remove before final PR.

Small refactor guidance
- Keep logic that touches `localStorage` centralized: `loadNotesFromStorage()` and
  `saveNotesToStorage()` are the canonical points. If you introduce helpers, update all call sites.
- When changing UI structure, update the selectors in `renderNotes()` and the event wiring.

Examples from the codebase
- Data load: `const storedNotes = localStorage.getItem('notes');` then `JSON.parse(storedNotes)`
- Data write: `localStorage.setItem('notes', JSON.stringify(notes));`
- Edit flow: `isEditing`, `editIndex` control edit mode; submit button text is changed
  via `document.querySelector('button[type="submit"]').textContent`.

If unsure, ask the user which direction they want (i18n, backend, tests) before large changes.

---
Please review — I can update examples or expand migration instructions if you plan to change
the data model or add build tooling.
