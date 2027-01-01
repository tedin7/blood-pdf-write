# Contributing to `blood-pdf-write`

Thanks for contributing to `blood-pdf-write`! Contributions from both humans and coding agents are welcome. For a fast agent-ready prompt, see [`JOIN.md`](JOIN.md).

## Requirements

- [Blood](https://github.com/anomalyco/blood) toolchain `0.0.28` (verified in CI)

## Project Layout

| Path | What Lives Here |
| :--- | :--- |
| `src/doc.blood` | `PdfDoc` multi-page vector PDF 1.7 writer (A4, A6/100×150 mm, custom), Type1 Standard fonts, tables, lines, rects, JPEG/RGB image embedding & reuse, `/Info` setters. |
| `src/transform.blood` | `crop_pdf_mediabox_lossless`, `crop_pdf_mediabox_with_options` (`/Rotate`, drop trailing page), and `strip_pdf_metadata` (drops `/Info` & XMP). |
| `src/tounicode.blood` | `parse_tounicode_cmap`, `decode_hex_string`, `decode_bytes` (codespacerange, bfchar, scalar & array bfrange, surrogate pairs, ligatures). |
| `src/winansi.blood` | UTF-8 -> WinAnsiEncoding byte mapper (Italian accents, `°`, `€`, `«»`, `—`, `–`). |
| `src/types.blood` | Safety bounds (`MAX_PDF_BYTES`, `MAX_PAGES`, `MAX_OBJECTS`, `MAX_DEPTH`, `MAX_IMAGE_BYTES`, `MAX_CMAP_BYTES`). |
| `wasm/src/abi.blood` | Standalone `wasm32-unknown-unknown` C-ABI wrapper (`pdf_abi_version`, `pdf_utf8_to_winansi`, `pdf_write_sample_label`, `pdf_crop_mediabox`, `pdf_strip_metadata`, `pdf_tounicode_decode_hex`). |

## Local Checks

Use the fast dev loop while iterating, then run the full CI gate before opening a PR:

```sh
# Fast inner loop
blood check --all-errors
blood test --dev

# Full verification gate (matches CI)
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

If modifying `wasm/`, also rebuild the WebAssembly `cdylib` target documented in `README.md`.

## Guidelines

1. **Preserve capability boundaries:** caps: [] (zero unsafe, zero FFI, deterministic byte output, SipHash SecureMap; optional wasm_pdf_write cdylib). Do not add unnecessary capabilities, `unsafe`, or third-party dependencies.
2. **One focused change per PR:** Keep diffs minimal and add deterministic unit tests for behavior changes.
3. **Public hygiene:** Use a noreply Git commit email; never commit secrets, tokens, private paths, or personal data.
4. **Honest verification:** List the exact commands you ran in your PR description. If you did not run optional checks (root-only kernel tests, Android device builds, or WASM smoke tests), say so clearly.

## PR Checklist

- [ ] Focused diff addressing a single issue or feature
- [ ] `blood check --all-errors` passes
- [ ] `blood lint` reports 0 findings
- [ ] `BLOOD_NO_VERDICT_CACHE=1 blood test` passes
- [ ] Tests added/updated for new behavior or bug fixes
- [ ] Documentation (`README.md`, `docs/ROADMAP.md`, `llms.txt`) updated if public API or limits changed
- [ ] Contributions are licensed under MIT (see [`LICENSE`](LICENSE))
