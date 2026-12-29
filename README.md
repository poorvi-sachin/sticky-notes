# Sticky Notes

A lightweight sticky notes app built with plain HTML, CSS and JavaScript. Notes are saved in your browser, with no account, server or build step.

**Live demo:** https://poorvi-sachin.github.io/sticky-notes/

## Features

- Create notes in yellow, pink, blue or green
- Edit directly on the note; changes save as you type
- Delete a note, with a 6-second **Undo** for the most recent deletion
- Last-edited date on each note
- Newest notes appear first
- Responsive grid for desktop and mobile
- Light and dark themes that follow your system setting
- A warning if the browser blocks saving

## Tech stack

| Layer | Used |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 (Grid, Flexbox, custom properties) |
| Logic | Vanilla JavaScript |
| Storage | `localStorage` |
| Font | Atkinson Hyperlegible (Google Fonts) |

## Getting started

```bash
git clone https://github.com/poorvi-sachin/sticky-notes.git
cd sticky-notes
open index.html   # macOS
```

On other systems, open `index.html` in any modern browser.

## Usage

1. Click a colored **+** button to add a note.
2. Type in the note.
3. Click **Delete** to remove it, or **Undo** to bring it back.

## Project structure

```
sticky-notes/
├── index.html   # markup, styles and script
└── README.md
```

## How it works

Notes are kept in an array and stored as JSON under the `sticky-notes` key:

```json
[{ "text": "Buy milk", "color": "yellow", "updated": 1798517236000 }]
```

- `render()` rebuilds the grid from the array.
- `addNote(color)` adds a note to the start and focuses it.
- `removeNote(note)` deletes it and remembers its position for Undo.
- `save()` writes the array to `localStorage`.

Note text is set through `textarea.value`, so it is never interpreted as HTML.

## Deployment

In the repository, go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

## Limitations

- Notes stay in one browser and do not sync across devices.
- Clearing site data deletes all notes.
- No search, reordering or export.

## Possible improvements

- Search and filter by color
- Drag-and-drop ordering
- Export and import as JSON
