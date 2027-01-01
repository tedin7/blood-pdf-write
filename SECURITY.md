# Security Policy

`torchio` (`pdf_write`) is a pure-Blood, zero-capability (`caps: []`), zero-`unsafe`, zero-FFI PDF 1.7 library.

## Scope & Guarantees

- **Strict input bounds (`src/types.blood`):** `MAX_PDF_BYTES` (128 MiB), `MAX_PAGES` (10,000), `MAX_OBJECTS` (500,000), `MAX_DEPTH` (64), `MAX_IMAGE_BYTES` (64 MiB), `MAX_IMAGE_DIM` (32,768 px), `MAX_TABLE_CELLS` (50,000), `MAX_CMAP_BYTES` (4 MiB), `MAX_CMAP_ENTRIES` (65,536).
- **HashDoS resistance:** Internal object-index and CMap tables use `std.SecureMap` keyed deterministically with domain-separated SipHash (`std.crypto.SipKey.from_bytes`) while keeping `caps: []`.
- **Encrypted PDFs rejected:** PDFs containing `/Encrypt` return `Error.InvalidPdf`.
- **No file I/O:** Strictly operates on in-memory byte slices.

## Reporting a Vulnerability

Please report security issues privately via GitHub Security Advisories at:
https://github.com/tedin7/torchio/security/advisories/new
