# Annotome

A private Portable Document Format (PDF) reader and annotator built for reading scientific papers.

Annotome keeps your papers in folders, opens each one where you stopped reading, and lets you highlight, underline, comment, write, draw, and sign. Your notes sync between devices, and when you finish a paper you can download a copy with every annotation built into the file.

![The Annotome reader in dark mode, showing highlighted text with a comment](docs/screenshot-reader.png)

**Version 0.1.0 (beta).** The app works and is in daily use, but features are still changing. See [CHANGELOG.md](CHANGELOG.md).

## Features

**Library**
- Folders, an Unsorted section, and an Archive for finished papers
- Search papers by title
- Upload by button or by dragging PDFs onto the page (up to 32 MB each)
- Each paper shows its page count, how far you have read, and when you last opened it

**Reading**
- Continuous scroll with sharp rendering on high-resolution screens
- Page thumbnails in a sidebar you can resize
- Zoom in, zoom out, and fit to width
- Search inside the paper, with every match marked on the page
- Reopens at the page where you stopped, on any device
- Dark and light themes for the app (the pages themselves stay white)

**Annotating**
- Highlight, underline, and strike-through, each with its own colour
- Comments on highlighted text that appear when you hover over it, like in Adobe Reader. Double-click the text to edit them.
- Comment icons that can be placed anywhere on the page
- Text boxes you click and type into directly, then move or resize
- Freehand pen, boxes, circles, and arrows
- Signatures from an uploaded image (with automatic white-background removal) or drawn by hand, saved for next time
- A full colour picker with presets and recent colours
- Undo, redo, and delete

**Exporting**
- Download an annotated copy of the PDF. Highlights, text, drawings, and signatures are drawn into the file. Comments become real PDF comments that Preview and Adobe Reader can open.
- "Finish" downloads the copy and moves the paper to Archive

## How it works

The whole app is a single file, `index.html`, with its HyperText Markup Language (HTML), Cascading Style Sheets (CSS), and JavaScript together. Nothing needs to be built or installed.

Two open-source libraries do the heavy lifting. They load from the cdnjs content delivery network (CDN).

| Library | Version | Role | Licence |
|---|---|---|---|
| [PDF.js](https://github.com/mozilla/pdf.js) | 3.11.174 | Draws the pages and the invisible text layer that makes text selectable | Apache-2.0 |
| [pdf-lib](https://github.com/Hopding/pdf-lib) | 1.17.1 | Writes annotations into the exported PDF (loaded only when you download) | MIT |

Each page on screen is a stack of layers. At the bottom is the page picture from PDF.js. Above it is the invisible text for selecting, then the highlights and drawings, then the text boxes and comment icons. The top layer catches clicks while a drawing tool is active. Annotations are stored in PDF points at 100% zoom, so they stay in place at any zoom level.

### Where data is stored

Annotome currently runs as an artifact inside [Claude](https://claude.ai). The page asks the Claude host for four services through `window.claude.use()`.

| Service | Used for |
|---|---|
| `db` | A small document database for the library, folders, and annotations |
| `assets` | Stored files, meaning the PDFs and signature images |
| `user` | The viewer's id, which keeps each person's data private |
| `downloads` | Saving the annotated PDF to the computer |

Everything sits inside the viewer's private folder in the database.

```
data/users/<id>/settings                       folders and saved signatures
data/users/<id>/lists/papers/<paperId>         one record per paper
data/users/<id>/lists/annots/<paperId>_<page>  all annotations on one page
```

Annotations are stored one document per page, so two devices working on different pages never overwrite each other. Each save is stamped with the time and the browser tab that made it, which lets the app ignore its own echoes and any copy older than what is on screen.

## Running it

**Inside Claude.** Publish `index.html` as an artifact and give it the `db`, `user`, `assets`, and `downloads` capabilities. This is how the current version is used.

**On its own.** Open `index.html` in a browser, or host it on any static site such as GitHub Pages. Without the Claude services the app starts in local mode. You can open a PDF from your computer and annotate it, but nothing is saved, and the Download button is hidden because downloading also goes through Claude for now. Making the app fully independent is the main item on the roadmap below.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Cmd/Ctrl + F | Search in the paper |
| Cmd/Ctrl + Z | Undo |
| Shift + Cmd/Ctrl + Z, or Ctrl + Y | Redo |
| Delete or Backspace | Delete the selected annotation |
| Escape | Back to the arrow tool, close menus |
| Shift while drawing a box or circle | Make it a square or a perfect circle |

## Known limitations

- Syncing and downloads only work inside Claude (see "Running it").
- Some publisher-locked PDFs cannot be edited directly. For those, the downloaded copy is rebuilt from page images, so its text cannot be selected.
- Text boxes use plain text in Helvetica. Characters Helvetica cannot show, such as Greek letters, are exported as an image of the text so they still look right.
- Annotations cannot be dragged from one page to another.
- Touch screens can read and select, but drawing and moving are designed for a mouse or trackpad.

## Roadmap

- Move storage and login to an independent service (such as Supabase or Firebase) so Annotome can run on its own website, with accounts for a few users
- Download directly through the browser when the Claude service is not available
- Export all highlights and comments of a paper as a text summary
- A list of all comments in a paper, with a click to jump to each one

## Versioning

Annotome follows [Semantic Versioning](https://semver.org). While the version starts with 0, the app is in beta and anything may change.

- Bug fixes raise the last number, for example 0.1.0 to 0.1.1
- New features raise the middle number, for example 0.1.1 to 0.2.0
- Version 1.0.0 will mark the first stable release, after storage moves to its own service

## Credits

Created by Kian Gaikani, with the code written with the help of Claude by Anthropic.

Uses PDF.js (Mozilla, Apache-2.0), pdf-lib (Andrew Dillon, MIT), and the Figtree typeface (SIL Open Font License).

## Licence

No licence has been chosen yet. Until a `LICENSE` file is added, all rights are reserved by the author.
