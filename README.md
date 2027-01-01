# blood-pdf-write

[![BloodPkg](https://bloodpkg.org/badge/tedin7/blood-pdf-write.svg)](https://bloodpkg.org/pkg/tedin7/blood-pdf-write/)

[![CI](https://github.com/tedin7/blood-pdf-write/actions/workflows/ci.yml/badge.svg)](https://github.com/tedin7/blood-pdf-write/actions/workflows/ci.yml) &nbsp; [Roadmap](docs/ROADMAP.md) · [Join with an agent](JOIN.md) · [Contributing](CONTRIBUTING.md) · [llms.txt](llms.txt)

Pure-Blood PDF 1.7 vector generator, lossless `MediaBox`/`CropBox` cropper, metadata/XMP stripper, and `/ToUnicode` CMap decoder.

**Pure core:** `caps: []` · zero `unsafe` · zero FFI · deterministic byte-for-byte output.

An optional WebAssembly/C-ABI wrapper package lives under [`wasm/`](wasm/) (`wasm_pdf_write`, `ffi: Ffi { symbols: ["pdf_*"] }`, `caps: []`).

> **Note:** `blood-pdf-write` is an independent project, not part of Blood.

## Install

```sh
blood pkg add github:tedin7/blood-pdf-write@v0.2.0 --name pdf_write
```

Or in `package.blood`:

```blood
Package {
    name: "app"
    deps: [
        Dep { name: "pdf_write", source: .Git { url: "https://github.com/tedin7/blood-pdf-write", tag: "v0.2.0" } }
    ]
}
```

`pdf_write` declares `caps: []` and requires no grants or FFI permissions.

## Features

- **Vector PDF 1.7 generation (`PdfDoc`)**
  - Multi-page documents: A4 (`595.28 x 841.89 pt`), A6 / 100×150 mm thermal label (`283.46 x 425.20 pt`), or custom width/height in points.
  - Standard Type1 fonts (`/Helvetica`, `/Helvetica-Bold`, `/Courier`) with `/Encoding /WinAnsiEncoding` and UTF-8 → WinAnsi byte mapping (including Italian accents `àèéìòùÀÈÉÌÒÙ`, `°`, `€`, `«»`, `—`, `–`, and Windows-1252 punctuation).
  - Drawing primitives: `draw_text`, `draw_text_color`, `draw_rect`, `draw_rect_color`, `fill_rect`, `draw_line`, `draw_line_color`, `draw_table`, `embed_jpeg` (passthrough `/DCTDecode` XObject), `embed_rgb_image` (24-bit `/DeviceRGB` XObject), `image_count`, `draw_image_ref` (reuse an embedded XObject without duplicating its stream), `save_state`, `restore_state`.
  - Optional `/Info` metadata setters (`set_title`, `set_author`, `set_subject`, `set_creator`); omitted by default.
  - Deterministic PDF 1.7 serialization with exact 20-byte classic `xref` table, `/Root`, `/Pages`, and `%%EOF`.
- **Lossless page cropping & rotation (`crop_pdf_mediabox_lossless`, `crop_pdf_mediabox_with_options`)**
  - Sets `/MediaBox` and `/CropBox` on every uncompressed `/Type /Page` object without rasterizing vector graphics, fonts, or barcodes (ideal for A4 → 10×15 cm shipping labels).
  - `crop_pdf_mediabox_with_options(pdf_bytes, x0, y0, x1, y1, rotate_deg, drop_last_page_if_multi)` additionally supports optional `/Rotate` (`90`, `180`, or `270`; `0` leaves `/Rotate` unchanged) and dropping a trailing receipt page on multi-page PDFs (including nested `/Pages` trees).
  - Regenerates an exact classic `xref` table and flattens incremental updates.
- **Metadata & XMP stripping (`strip_pdf_metadata`)**
  - Removes `/Author`, `/Creator`, `/Producer`, `/Title`, `/Subject`, and `/Keywords` from `/Info` (dropping `/Info` entirely if empty).
  - Removes `/Metadata` references and XMP XML objects (`/Type /Metadata`, `/Subtype /XML`, or streams containing `<?xpacket`/`xmpmeta`).
- **`/ToUnicode` CMap parsing & decoding (`parse_tounicode_cmap`)**
  - Parses `begincodespacerange`/`endcodespacerange`, `beginbfchar`/`endbfchar`, and both scalar and array forms of `beginbfrange`/`endbfrange`.
  - Decodes UTF-16BE targets including multi-codepoint ligatures and surrogate pairs, and decodes hex text strings via `decode_hex_string` or raw byte sequences via `decode_bytes`.

## Quick start

```blood
fn make_invoice() -> Vec<u8> fails { pdf_write.Error } {
    let doc = pdf_write.PdfDoc.new()
    pdf_write.add_a4_page(mut doc)?
    pdf_write.draw_text(mut doc, 40.0, 790.0, 14.0, .HelveticaBold, "Fattura — € 120,00")?
    let col_w: [f64; 2] = [240.0, 100.0]
    let headers: [str; 2] = ["Descrizione", "Prezzo"]
    let cells: [str; 2] = ["Caffè espresso", "€ 3,00"]
    pdf_write.draw_table(mut doc, 40.0, 760.0, col_w, headers, cells, 20.0, 10.0)?
    pdf_write.to_bytes(doc)?
}
```

## Limits & safety bounds

- Built-in bounds in `src/types.blood`: `MAX_PDF_BYTES` (128 MiB), `MAX_PAGES` (10,000), `MAX_OBJECTS` (500,000), `MAX_DEPTH` (64), `MAX_IMAGE_BYTES` (64 MiB), `MAX_IMAGE_DIM` (32,768 px), `MAX_TABLE_CELLS` (50,000), `MAX_CMAP_BYTES` (4 MiB), `MAX_CMAP_ENTRIES` (65,536).
- **No encryption/password support:** PDFs containing `/Encrypt` are rejected with `Error.InvalidPdf`.
- **No `/ObjStm` unpacking:** `crop_pdf_mediabox_lossless` modifies uncompressed `/Type /Page` objects directly (for reading/splitting compressed PDFs, see Blood's official `pkg/pdf`).
- **Fonts:** Only the three built-in Standard 14 Type1 fonts with `WinAnsiEncoding` are emitted; no TrueType/CID font subsetting or Unicode shaping. Unmapped characters become `?` (`0x3F`).
- **Images:** Raw `/DeviceRGB` RGB images are embedded uncompressed; JPEG images are passed through as `/DCTDecode` without validating full Huffman/SOF scan payloads.
- **No file I/O:** Operates strictly on in-memory byte slices (`caps: []`).
- **HashDoS-resistant internal maps:** Object-index and CMap lookup tables use `std.SecureMap` keyed deterministically with domain-separated SipHash (`std.crypto.SipKey.from_bytes`) while keeping `caps: []`.
- **No rasterization, PDF/A validation, or digital signatures.**

## WebAssembly build

```sh
blood build wasm_pdf_write --target wasm32-unknown-unknown --emit cdylib --release -o dist/pdf_write.wasm
```

Exported C-ABI symbols (caller-owned output buffer, returning byte count or negative error code):
- `pdf_abi_version() -> u32`
- `pdf_utf8_to_winansi(utf8_bytes, mut out) -> i64`
- `pdf_write_sample_label(title_utf8, body_utf8, mut out) -> i64`
- `pdf_crop_mediabox(pdf_bytes, x0, y0, x1, y1, mut out) -> i64`
- `pdf_strip_metadata(pdf_bytes, mut out) -> i64`
- `pdf_tounicode_decode_hex(cmap_bytes, hex_bytes, mut out) -> i64`

Error codes: `-1` invalid input/PDF, `-2` output buffer too small, `-3` limit exceeded.

## Development

```sh
blood check --all-errors
blood test --dev
blood test --release
blood lint
```

## License

MIT — see [LICENSE](LICENSE).

## AI assistance

Parts of this library's code, tests, and documentation were written with AI coding assistance and verified with the Blood compiler, unit tests, and external PDF tooling (`pdfinfo`, `pdftotext`).
