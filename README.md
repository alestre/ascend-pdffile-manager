# PDFfile Manager

Merge, split, convert and password-protect PDF files - 100% in your browser, no upload, works offline.

Everything runs locally via the Web Crypto API and pdf-lib. No upload, no server, no tracking, no ads. Works fully offline once loaded.

## Features

- **Merge** - combine multiple PDFs into one, reorder by drag or filename
- **Split** - extract every page as a separate PDF, or define a custom page range
- **Convert** - turn plain text (.txt) or Markdown (.md) into a PDF
- **Security** - set, change or remove a password (AES-256, PDF standard V5/R6), optionally leaving metadata (title, author, etc.) readable without the password; sign PDFs with a self-generated or uploaded RSA-2048 key pair (.p12)

## Usage

Download [`pdffile-manager.html`](./pdffile-manager.html) and open it in any modern browser. No install, no build step, no internet connection required.

## Online version

A hosted version with additional languages is available at [ascend-digital.net/tools/pdffile](https://ascend-digital.net/tools/pdffile/).

## Third-party libraries

| Library | Version | License |
|---------|---------|---------|
| [pdf-lib](https://github.com/Hopding/pdf-lib) | 1.17.1 | MIT |
| TypeScript runtime helpers (bundled in pdf-lib) | - | Apache 2.0 |
| [marked](https://github.com/markedjs/marked) | 18.0.6 | MIT |
| [node-forge](https://github.com/digitalbazaar/forge) | 1.4.0 | BSD 3-Clause |
| [pdf-encrypt-lib](https://codeberg.org/alestre/pdf-encrypt-lib) | 0.1.10 | MIT |

Full license texts are in [NOTICES](./NOTICES).

## License

GPL-3.0 - see [LICENSE](./LICENSE).
