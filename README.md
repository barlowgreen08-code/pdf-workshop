# PDF Workshop

Free, private PDF tools that run entirely in your browser. Merge, split, compress, rotate, convert and stamp PDFs. You don't need to sign up, there are no limits, and your files are never uploaded.

![PDF Workshop home page](screenshots/home.png)

## Features

| Tool | What it does |
| --- | --- |
| **Merge PDF** | Combines several PDFs into one file, in any order |
| **Split PDF** | Extracts a page range (e.g. `1-3, 5, 8-`) or saves every page as its own PDF (ZIP) |
| **Compress PDF** | Shrinks scanned and image-heavy PDFs, with three levels |
| **Rotate PDF** | Rotates all pages or selected ones by 90°, 180° or 270° |
| **Delete pages** | Removes the pages you don't need |
| **JPG to PDF** | Turns JPG, PNG, WebP and other images into one PDF (A4 or image size, optional margins) |
| **PDF to JPG** | Exports each page as a high-quality JPG (a ZIP for multi-page files) |
| **Add page numbers** | Numbers pages in 4 positions, as `3` or `3 / 10`, with a custom start and skippable cover pages |
| **Add watermark** | Adds diagonal semi-transparent text with adjustable size, opacity and color. Supports any characters, including Turkish (ş, ğ, İ) |

The interface is available in **Turkish, English and German**. The language is picked automatically from the visitor's browser, can be switched from the menu, and is remembered.

## Screenshots

| Merging files | Watermark settings |
| --- | --- |
| ![Merge PDF tool with two files and a finished result](screenshots/merge.png) | ![Add watermark tool with its settings panel](screenshots/watermark.png) |

<p align="center"><img src="screenshots/mobile.png" alt="PDF Workshop on a phone" width="300"></p>

## Privacy

All processing happens locally in the visitor's browser with JavaScript. No backend exists and no file is ever sent anywhere. The site is just one static HTML file.

## How it works

The site is one self-contained `index.html` file that uses these open-source libraries, loaded from the cdnjs CDN:

- [pdf-lib](https://pdf-lib.js.org/) 1.17.1: creates and edits PDFs (merge, split, rotate, delete, numbers, watermark, images to PDF)
- [PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174: renders pages to images (PDF to JPG, compression)
- [JSZip](https://stuk.github.io/jszip/) 3.10.1: bundles multi-file results into a ZIP

There is no build step and no dependencies to install.

## Deploy for free with GitHub Pages

1. Push this repository to GitHub as a **public** repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

The same folder also works as-is on Cloudflare Pages, Netlify or any static host. To use a custom domain, add it under **Settings → Pages → Custom domain**.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

An internet connection is needed the first time, to load the libraries and fonts from the CDN.

## Notes and limitations

- **Compression** renders each page to a JPEG image. This works well for scans and photo-heavy files, but the text in the result can no longer be selected or searched. If a file doesn't get smaller, the site says so, and you should keep the original.
- **Encrypted (password-protected) PDFs** are not supported.
- Very large files are limited only by the memory of the visitor's device.

## Adding a language

All interface text lives in the `L` object near the top of the script in `index.html` (`tr`, `en`, `de`). To add a language:

1. Copy one of the language blocks and translate the strings.
2. Add a matching `<option>` to the `#lang` menu in the header.
