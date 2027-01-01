# Changelog

All notable changes to `torchio` are documented in this file.

## [Unreleased]

- Added GitHub Pages Letterpress site (`index.html`), looping demo video (`site/demo.mp4`), social/banner graphics, and agent skill (`skills/torchio/SKILL.md`).
- Added `AGENTS.md`, `SECURITY.md`, and `CHANGELOG.md`.

## [0.2.0]

- Pure-Blood PDF 1.7 vector generator (`PdfDoc`) with A4, A6/100×150 mm, and custom pages, WinAnsiEncoding Type1 fonts, tables, lines, rects, JPEG/RGB embedding & reuse, and optional `/Info` setters.
- Lossless `MediaBox`/`CropBox` cropper (`crop_pdf_mediabox_lossless`, `crop_pdf_mediabox_with_options` with `/Rotate` and trailing-page drop) and classic 20-byte `xref` table regeneration.
- Metadata/XMP stripper (`strip_pdf_metadata`) and `/ToUnicode` CMap parser/decoder.
- Optional `wasm_pdf_write` `cdylib` package under `wasm/`.
