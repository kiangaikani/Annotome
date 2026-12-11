# Changelog

All notable changes to Annotome are listed here. Versions follow [Semantic Versioning](https://semver.org).

## [0.1.0] 2026-12-10

First beta release. It includes all the changes made during the first day of testing.

### Library
- Folders, an Unsorted section, and an Archive
- Search by title, rename, move between folders, and delete
- Upload by button or by drag and drop
- Reading progress and last-opened time for each paper

### Reader
- Continuous scroll, zoom, fit to width, and page number box
- Page thumbnails in a resizable sidebar
- Search inside the paper
- Reopens at the last page read, on any device
- Dark and light themes

### Annotations
- Highlight, underline, and strike-through
- Comments attached to highlighted text, shown on hover and edited with a double-click
- Comment icons anywhere on the page
- Text boxes, freehand pen, boxes, circles, and arrows
- Signatures from an uploaded image or drawn by hand, saved for reuse
- Colour picker with presets and recent colours, per-tool colours
- Undo, redo, and delete
- Notes sync across devices

### Export
- Annotated PDF download, with comments saved as real PDF comments
- Finish button that downloads and archives a paper
- Fallback for publisher-locked PDFs that rebuilds pages from images

### Fixed during testing
- A comment could disappear after adding another one, when an older saved copy came back from the database
- Comment icons were not clearly linked to their text
- The icon inside the empty-library Upload button was drawn far too large
