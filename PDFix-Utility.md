# PDFix Utility Guide

PDFix is a document preparation utility designed to repair broken PDF files and extract high-resolution page images for processing in Paleographer.

---

## Features

- **High-Resolution Page Extraction**: Converts PDF pages into uncompressed `.jpg` or `.png` images suitable for OCR and vision-based AI transcription.
- **Corrupted PDF Recovery**: Fixes broken xref tables, linearized streams, and missing EOF markers commonly found in legacy archival scans.
- **Batch Splitting**: Splits multi-hundred-page PDF volumes into single-page assets organized by page number.

---

## Usage

1. Open the **PDFix** tab in Antiquarian.
2. Select an input PDF file or a folder of PDFs.
3. Choose the target output directory and image format (`JPG` at 300 DPI recommended).
4. Click **Extract Images**.
