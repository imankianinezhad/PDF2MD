# PDF Toolkit: Markdown · Merge · Split · Compress

A single-file, browser-based PDF toolkit: PDF / image → Markdown, plus merge, split and compress for **English, Français and فارسی (Persian)**.
Everything runs locally in the browser: your files are never uploaded to a server.

Developed by [imankiani.com](https://imankiani.com/).

## Features

**Tools** (tabs at the top)
- **To Markdown**: see below
- **Merge**: combine several PDFs, reorder them, download one file
- **Split**: pick pages (`1-3, 5, 8-`), every N pages, or every page; multiple results can be downloaded as a ZIP
- **Compress**: Light (lossless, keeps text) or Balanced / Strong / Smallest (pages re-encoded as JPEG images, so text is no longer selectable). Any result can be sent straight to the Markdown tab

**To Markdown**

- Four ways to load a file: **drag & drop**, **choose a file** from your computer, **paste** an image from the clipboard (button or Ctrl/⌘+V anywhere), or load from a **link**
- Works with PDFs and images (PNG, JPG, WebP, BMP, GIF); scanned PDFs are OCR’d automatically
- OCR for English, Français and فارسی: Tesseract.js in the browser (standalone), or Claude Vision when hosted as a Claude artifact
- Detects headings, bold/italic, bulleted and numbered lists, tables and multi-column pages
- Removes repeated headers/footers and joins hyphenated words
- Right-to-left support for Persian/Arabic, including mixed Persian + Latin text; ZWNJ is preserved
- Optional Persian/Arabic character and digit normalization
- Editable output, live preview, copy to clipboard and save as `.md`
- Responsive UI for desktop and mobile, automatic light/dark theme

## Run locally

Just open `index.html` in a browser. Or serve the folder:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## Deploy on GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`.
4. Your site will be available at `https://<username>.github.io/<repo>/`.

## Notes and limitations

- **URL loading** only works when the remote server allows cross-origin requests (CORS). Otherwise download the PDF and upload it.
- **OCR accuracy** with Tesseract.js depends on image quality; Persian is the hardest of the three. The first OCR run downloads language data (needs internet). Use clear, high-resolution images.
- Pictures and math formulas inside a PDF are not extracted as images.
- Libraries are loaded from CDNs: [pdf.js](https://mozilla.github.io/pdf.js/) 3.11.174 and [marked](https://marked.js.org/) 4.3.0, [pdf-lib](https://pdf-lib.js.org/) 1.17.1 and [JSZip](https://stuk.github.io/jszip/) 3.10.1 (cdnjs), and fonts from Google Fonts. To work fully offline, download these files and update the `<script>` / `<link>` tags in `index.html`.

## License

MIT
