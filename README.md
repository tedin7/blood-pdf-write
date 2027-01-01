<p align="center">
  <a href="https://tedin7.github.io/torchio/">
    <img src="site/headline.png" alt="torchio — Letterpress &amp; Precision PDF 1.7 Press" width="838">
  </a>
</p>

<p align="center">
  <a href="https://github.com/tedin7/torchio/actions/workflows/ci.yml"><img src="https://github.com/tedin7/torchio/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://bloodpkg.org/pkg/tedin7/torchio/"><img src="https://bloodpkg.org/badge/tedin7/torchio.svg" alt="BloodPkg"></a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/torchio/"><strong>Live PDF Press</strong></a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="JOIN.md">Join with an agent</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="SECURITY.md">Security</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

Pure-Blood PDF 1.7 vector generator, lossless `MediaBox`/`CropBox` cropper, metadata/XMP stripper, and `/ToUnicode` CMap decoder.

<p align="center">
  <a href="https://tedin7.github.io/torchio/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="torchio live demo preview">
    </picture>
  </a>
</p>

**Pure core:** `caps: []` · zero `unsafe` · zero FFI · deterministic byte-for-byte output.

An optional WebAssembly/C-ABI wrapper package lives under [`wasm/`](wasm/) (`wasm_pdf_write`, `ffi: Ffi { symbols: ["pdf_*"] }`, `caps: []`).

> **Note:** `torchio` is an independent project, not part of Blood.

## Install

```sh
blood pkg add github:tedin7/torchio@v0.2.0 --name pdf_write
```

Agent skill:

```sh
npx skills add tedin7/torchio
```

Or in `package.blood`:

```blood
Package {
    name: "app"
    deps: [
        Dep { name: "pdf_write", source: .Git { url: "https://github.com/tedin7/torchio", tag: "v0.2.0" } }
    ]
}
```

## You need | You write

| You need | You write |
| --- | --- |
| Create A4 or 10×15 cm thermal PDF | `let d = pdf_write.PdfDoc.new(); pdf_write.add_a6_page(mut d)?;` |
| Draw WinAnsi UTF-8 text (`€`, accents) | `pdf_write.draw_text(mut d, 40.0, 790.0, 14.0, .HelveticaBold, "Fattura — € 120")?` |
| Lossless A4 → 10×15 cm label crop | `pdf_write.crop_pdf_mediabox_lossless(pdf, x0, y0, x1, y1)?` |
| Rotate 90° & drop trailing receipt page | `pdf_write.crop_pdf_mediabox_with_options(pdf, x0, y0, x1, y1, 90, true)?` |
| Strip `/Info` & XMP XML streams | `pdf_write.strip_pdf_metadata(pdf)?` |
| Decode `/ToUnicode` CMap hex text | `let c = pdf_write.parse_tounicode_cmap(b)?; pdf_write.decode_hex_string(c, hex)?` |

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

## Help build it

```text
Clone https://github.com/tedin7/torchio and read JOIN.md, AGENTS.md, and docs/ROADMAP.md.
Pick an open issue on GitHub, keep src/ caps: [] and zero unsafe,
verify with blood check && blood test --release && blood lint, and open a PR.
```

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
