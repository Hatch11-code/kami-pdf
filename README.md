# Kami PDF

English · [日本語](README.ja.md)

A single-HTML app that runs in your phone's browser: turn photos and documents into a PDF with four-corner perspective correction. It also supports Japanese and English OCR and loading and merging existing PDFs.

**Live version:** https://hatch11-code.github.io/kami-pdf/

## Usage

Open the [live version](https://hatch11-code.github.io/kami-pdf/) in your phone's browser, choose photos or take them with the camera, reorder the pages, and then create the PDF. You can check the finished PDF in a preview, then save or share it, or tap "Open" to pick a PDF app to open it in. OCR results are embedded in the PDF as a searchable text layer.

## Publication

This app is published on GitHub Pages. Anyone who knows the URL can open and use it; no login is required.

## Privacy

Photos, PDFs and OCR results are all processed on the device and are not sent to any external server. This does not change when you open the public URL. Only the first time you use existing-PDF loading (PDF.js) and OCR (Tesseract.js), the program and language data are fetched from a CDN (jsDelivr). Draft auto-save is also stored only on the device (in the browser's storage).

## Notes

- Up to 30 pages and 50 MB per file.
- Existing PDFs are imported as images, so their original text searchability is not carried over. Password-protected PDFs are not supported.
- Direct camera capture requires a secure connection such as HTTPS. When opened via the GitHub Pages URL (HTTPS), the camera starts directly.
