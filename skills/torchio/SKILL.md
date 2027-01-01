---
name: torchio
description: Pure-Blood PDF 1.7 vector generator (PdfDoc), lossless MediaBox/CropBox shipping-label cropper (A4 to 10x15 cm with optional rotation and receipt drop), metadata/XMP stripper, WinAnsi encoder, and /ToUnicode CMap decoder. Use when creating, cropping, sanitizing, or decoding PDFs in Blood with caps: [] or via wasm_pdf_write.
---

# torchio (`pdf_write`)

Zero-capability (`caps: []`), zero-`unsafe`, deterministic byte-for-byte PDF 1.7 library for Blood.

## Install

```sh
blood pkg add github:tedin7/torchio@v0.2.0 --name pdf_write
```

Inspect live signatures with:

```sh
blood map --sig
```

## Core API (`namespace pdf_write`)

| Task | Call |
| --- | --- |
| Create A4 or 10×15 cm document | `let doc = pdf_write.PdfDoc.new(); pdf_write.add_a4_page(mut doc)?;` / `add_a6_page(mut doc)?` |
| Draw text (WinAnsi UTF-8 mapping) | `pdf_write.draw_text(mut doc, x, y, size, .HelveticaBold, "Fattura — € 120,00")?` |
| Draw table / rect / line | `draw_table(...)`, `draw_rect(...)`, `fill_rect(...)`, `draw_line(...)` |
| Embed & reuse images | `embed_jpeg(...)`, `embed_rgb_image(...)`, `draw_image_ref(...)` |
| Set optional `/Info` metadata | `set_title`, `set_author`, `set_subject`, `set_creator` |
| Serialize deterministic PDF 1.7 | `pdf_write.to_bytes(doc)?` |
| Lossless MediaBox/CropBox crop | `pdf_write.crop_pdf_mediabox_lossless(pdf, x0, y0, x1, y1)?` |
| Crop with rotate & drop receipt | `pdf_write.crop_pdf_mediabox_with_options(pdf, x0, y0, x1, y1, rotate_deg, drop_last)?` |
| Strip `/Info` & XMP metadata | `pdf_write.strip_pdf_metadata(pdf)?` |
| Parse & decode `/ToUnicode` CMap | `let c = parse_tounicode_cmap(bytes)?; decode_hex_string(c, hex)?` |
| Convert UTF-8 to WinAnsi | `pdf_write.utf8_to_winansi(text)` |

## Safety Limits & Scope

- Does not unpack `/ObjStm` compressed object streams or decrypt `/Encrypt` PDFs.
- Built-in bounds: `MAX_PDF_BYTES` 128 MiB, `MAX_PAGES` 10,000, `MAX_OBJECTS` 500,000, `MAX_CMAP_BYTES` 4 MiB.
- Standard Type1 fonts only (`/Helvetica`, `/Helvetica-Bold`, `/Courier`) with `WinAnsiEncoding`.

## WebAssembly (`wasm_pdf_write`)

Exports `pdf_abi_version`, `pdf_utf8_to_winansi`, `pdf_write_sample_label`, `pdf_crop_mediabox`, `pdf_strip_metadata`, and `pdf_tounicode_decode_hex`.

## Verify Changes

```sh
blood check --all-errors
blood test --dev
blood test --release
blood lint
```
