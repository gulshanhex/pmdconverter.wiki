# CLI and local browser workflows

Choose **CLI** for scripts, **local web** for preview and Word/Studio, or **[Native Python](Native-Python)** for PDF/image conversion without Node. Run `pmd-converter --help` to see the options supported by your installed version.

```sh
pmdconverter convert photo.jpg --output photo.pmd
pmdconverter convert book.pdf --pages 1-3,5 --out-dir pages
pmdconverter convert a.png b.jpg --output images.zip
pmdconverter templates a4-portrait --output blank.pmd
pmdconverter inspect photo.pmd
pmdconverter web --no-open
pmdconverter studio --no-open
```

Both `pmdconverter` and `pmd-converter` launch the same toolbox. Existing outputs need `--force`; use `--json` for machine-readable results. Encrypted PDF passwords can be provided through `PMD_PASSWORD` or the dashboard's masked prompt.

## Python

```sh
python -m pmd_converter photo.png --output photo.pmd
python -m pmd_converter book.pdf --output pages.zip
```

The Python API preserves `convert_image`; see [API examples](https://github.com/gulshanhex/pmdconverter/blob/main/python/README.md) for current options and PDF page selection.

## Word and browser tools

Preview the actual page layout before exporting. For DOC files that can only be read as plain text, save as DOCX or export a PDF from Word to preserve the layout.

Open the installed workspace and choose Word to PMD. DOC/DOCX renders locally to PDF, then shares the PDF preview, page selection and PMD/ZIP pipeline. Check fonts and pagination before export. The hosted version downloads fixed app assets but does not upload document contents.

## Studio

Start from one of 50 editable starter designs or a blank preset. Edit placeholder copy before print. Add text/images/shapes, import fonts, lock/hide layers and duplicate pages. Save a project backup; it includes editable data and assets. Each export produces one flattened image per PMD page. In PageMaker, a successfully opened export is meant to be moved or resized as a whole graphic; new text and shapes can be added as separate objects. To edit existing pieces of a Studio design, reopen the draft or its backup. See [what you can edit after export](PageMaker-verification#what-you-can-edit-after-export).

[Troubleshooting](Troubleshooting) · [Browser tutorials](https://pmdconverter-site.joanyadams3.workers.dev/tutorials/)

## Page setup and precise placement

Choose **Custom page size** on Studio home or **Page setup** in a draft. Set width/height in mm, inches or points, switch orientation and choose whether to scale artwork. The change applies to every side/page and supports undo, autosave and backup recovery. Turn on **Snap** for a 1, 5 or 10 pt grid; Alt temporarily bypasses snapping. Guides and grid do not appear in exported PMDs.

## Navigation and phone layout

The current section has a colored navigation pill. The sun/moon icon switches theme and keeps the preference on this device. Breadcrumbs appear above the page content. On phones the right-side menu uses 75% of the screen width and scrolls when needed. Template cards have separate Design and Download buttons; precise specifications stay on the detail page. Conversion options are collapsed on narrow layouts so the file picker appears first.

## Right-click and touch quick actions

Right-click a canvas element, layer or page tab, or use the Quick actions toolbar button on a phone. Copy/cut/paste layers between pages of the same draft; duplicate, lock/hide, reorder, insert elements, adjust pages, undo/redo, fit, preview/export and save an editable backup. Shift+F10 opens the canvas menu, arrow keys navigate, and Escape or Close dismisses it. Text inputs retain the browser editing menu. Photos and fonts are preserved through saves and backups, including older Blob-based drafts.

## Word from the terminal toolbox

Choose **Word → PMD (DOC / DOCX)** or run `pmd-converter word`. This launches the bundled local Word browser page for DOC/DOCX rendering, preview, page selection and PMD/ZIP export. It works offline after installation. It is not a native command-line Word renderer; native Python continues to handle image/PDF conversion independently.
