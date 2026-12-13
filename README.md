# Genea

**Open the editor: <https://lucasnogm.github.io/Genea/>**

A family tree editor for the browser. You add people, link relatives, keep
photos and notes, and export the tree as an image or as a browsable page.
It is one static file, with no build step and no server.

## Run locally (optional)

You do not need this if you use the link above. To run the code on your own
machine, clone the repository and open `index.html` in a browser. The file
works without a server. If you prefer a local server:

```sh
git clone https://github.com/LucasNogM/Genea.git
cd Genea
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Features

- **People.** Name, gender, birth and death (full date or year only),
  places, residence, a card color and a short biography.
- **Relations.** Father, mother, son, daughter, spouse, ex-spouse,
  boyfriend/girlfriend, fiancé(e), stepchild and other. Each link reads in
  both directions: the same edge shows "Father" on one side and "Son" on the
  other. The types offered depend on the person's gender.
- **Photos.** Each person has several photos, each with a year. The photo
  with the newest year appears on the card. Photos are stored inside the
  saved file, so the tree travels whole.
- **Free canvas.** Drag people, zoom with the wheel or the buttons, and pan
  by dragging the background. The Arrange button rebuilds the layout, and
  Fit frames the whole tree.
- **Project notes.** One field for sources and remarks about the tree.
- **Search.** Filter the people list by name.
- **Save and open.** Save writes a `.genea.json` file with people,
  relations, notes and photos. Open loads that file back.
- **Export.** A PNG image of the tree, or an interactive HTML page with
  zoom, pan and person details.

The project lives in the browser tab memory. Nothing goes to a server and
nothing is stored automatically in the browser, so use Save (or Ctrl+S) to
keep the file. The only thing kept in the browser is the language choice.

## Controls

| Action | How |
|---|---|
| Add a person | `+ Person` button |
| Select | Select tool, or the `V` key |
| Connect two people | Connect tool, or the `C` key |
| Edit a person | Click the card and use the right panel |
| Move a person | Drag the card |
| Pan | Drag the canvas background |
| Zoom | Mouse wheel, the buttons, or `+` and `-` |
| Fit the tree | Fit button, or the `F` key |
| Arrange the layout | Arrange button |
| Delete a person | `Delete` key with the person selected |
| Close a window | `Esc` key |
| Save the file | Save button, or `Ctrl+S` |

## Files

| File | Role |
|---|---|
| `index.html` | The whole page: structure, style and code |
| `assets/logo.png` | The leaf logo, 256 px, used in the header |
| `assets/logo-64.png` | The same logo at 64 px, used as the tab icon |
| `.gitmessage` | Commit message template |

There is no package manager and no build step. The HTML, the CSS and the
JavaScript all live in `index.html`.

## Deploy

This repository is published with GitHub Pages from the `main` branch, root
folder, at <https://lucasnogm.github.io/Genea/>. A push to `main` updates the
live site. The folder is a plain static site, so any other static host also
works.

## Notes

- Exported images use the Fraunces, DM Sans and DM Mono fonts from Google
  Fonts. The saved file keeps photos as text (data URL), so files with many
  photos get large.
- The theme is dark and fixed.
- The interface comes in English, Portuguese and Spanish. English is the
  default; on the first visit the page follows the browser language. The
  language button (top right, next to `+ Person`) switches it, and the choice
  stays in the browser (`localStorage`, key `genea.lang`). `?lang=en`, `?lang=pt`
  or `?lang=es` in the address also sets it. Exported pages use the language
  that is selected at export time.
