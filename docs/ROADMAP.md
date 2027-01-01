# Roadmap — `blood-pdf-write`

> Pure-Blood PDF 1.7 vector generator, lossless MediaBox/CropBox cropper, metadata/XMP stripper, and /ToUnicode CMap decoder (plus WebAssembly cdylib).

## What It Does Today

- Zero-capability (`caps: []`), deterministic byte-for-byte PDF 1.7 generator with classic 20-byte `xref` tables.
- Lossless shipping-label cropping (A4 -> 10×15 cm) with rotation and optional trailing receipt drop.
- Metadata/XMP stripping, `/ToUnicode` CMap decoding, and standalone `wasm_pdf_write` `cdylib`.

**Capabilities & safety:** caps: [] (zero unsafe, zero FFI, deterministic byte output, SipHash SecureMap; optional wasm_pdf_write cdylib)

### Repository Layout

| Path | Responsibility |
| :--- | :--- |
| `src/doc.blood` | `PdfDoc` multi-page vector PDF 1.7 writer (A4, A6/100×150 mm, custom), Type1 Standard fonts, tables, lines, rects, JPEG/RGB image embedding & reuse, `/Info` setters. |
| `src/transform.blood` | `crop_pdf_mediabox_lossless`, `crop_pdf_mediabox_with_options` (`/Rotate`, drop trailing page), and `strip_pdf_metadata` (drops `/Info` & XMP). |
| `src/tounicode.blood` | `parse_tounicode_cmap`, `decode_hex_string`, `decode_bytes` (codespacerange, bfchar, scalar & array bfrange, surrogate pairs, ligatures). |
| `src/winansi.blood` | UTF-8 -> WinAnsiEncoding byte mapper (Italian accents, `°`, `€`, `«»`, `—`, `–`). |
| `src/types.blood` | Safety bounds (`MAX_PDF_BYTES`, `MAX_PAGES`, `MAX_OBJECTS`, `MAX_DEPTH`, `MAX_IMAGE_BYTES`, `MAX_CMAP_BYTES`). |
| `wasm/src/abi.blood` | Standalone `wasm32-unknown-unknown` C-ABI wrapper (`pdf_abi_version`, `pdf_utf8_to_winansi`, `pdf_write_sample_label`, `pdf_crop_mediabox`, `pdf_strip_metadata`, `pdf_tounicode_decode_hex`). |

## How We're Expanding It

### Text & Layout Ergonomics

- Add approximate Standard 14 font width measurement (`measure_text_width`) and word-wrapping helper for multi-line paragraphs and table cells.
- Support remaining Standard 14 fonts (e.g., `/Helvetica-Oblique`, `/Times-Roman`, `/Courier-Bold`).

### Expanded Vector Primitives

- Add dashed lines, rounded rectangles, and basic alpha/stroke-width control while keeping deterministic byte output.

### WASM & Interop

- Expose `crop_pdf_mediabox_with_options` (rotate + drop last page) in `wasm_pdf_write`.

## Contributing to This Roadmap

- Pick a scoped task from [open issues](https://github.com/tedin7/blood-pdf-write/issues) or start a thread in [Discussions](https://github.com/tedin7/blood-pdf-write/discussions).
- Coding agents can start immediately via [`JOIN.md`](../JOIN.md).
- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for local check, lint, and test steps.
