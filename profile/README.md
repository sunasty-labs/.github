# Sunasty Labs

Zero-dependency TypeScript/ESM engines, parsers, CLIs, and browser extensions powering [sunasty.com](https://sunasty.com/).

Sunasty Labs maintains standalone open-source building blocks extracted from production browser utilities so developers can audit, embed, and run the core logic anywhere without server round-trips or third-party bloat.

## Architecture Guarantees

- **Zero runtime dependencies** in core libraries (audit once, ship safely).
- **Pure ESM + TypeScript types (`.d.ts`)** out of the box.
- **Zero network, telemetry, or DOM assumptions** in core parsers and validators.
- **Universal runtime support**: Node.js 18+, Deno, Bun, Web Workers, and modern browsers.
- **MIT licensed** across all Sunasty Labs repositories.

## Open-Source Ecosystem

### Core Libraries & CLIs (`sunasty-labs`)

| Package | Focus | Live Browser Demo | Release |
| :--- | :--- | :--- | :--- |
| [`en16931-parser`](https://github.com/sunasty-labs/en16931-parser) | Factur-X / EN 16931 / ZUGFeRD / XRechnung CII & UBL XML parser, XXE guard, and arithmetic validator | [sunasty.com/einvoice-viewer/](https://sunasty.com/einvoice-viewer/) | `v1.0.0` |
| [`pii-scrub`](https://github.com/sunasty-labs/pii-scrub) | Reversible PII redactor (IBAN, Luhn cards, IPv4, emails, phones, regional national IDs) and CSV/JSON scrubber | [sunasty.com/pii-redactor/](https://sunasty.com/pii-redactor/) | `v1.0.0` |
| [`email-header-forensics`](https://github.com/sunasty-labs/email-header-forensics) | RFC 5322/2047 email header forensics, hop-by-hop `Received` latency waterfall, and SPF/DKIM/DMARC analyzer | [sunasty.com/email-header-analyzer/](https://sunasty.com/email-header-analyzer/) | `v1.0.0` |
| [`asn1-pki`](https://github.com/sunasty-labs/asn1-pki) | Zero-dependency ASN.1/DER parser, X.509 & CSR inspector, CA/B Forum linter, and WebCrypto CSR builder | [sunasty.com/csr-decoder/](https://sunasty.com/csr-decoder/) | `v1.0.0` |

### Existing Standalone Libraries & Extensions (`bsulyan` / `@sunasty` / `sunasty.com`)

| Library / Extension | Registries / Stores | Live Tool |
| :--- | :--- | :--- |
| `oklch-wcag` / `color-math` | [npm](https://www.npmjs.com/package/oklch-wcag) · [JSR](https://jsr.io/@sunasty/color-math) · [PyPI](https://pypi.org/project/sunasty-color-math/) · [crates.io](https://crates.io/crates/sunasty-color-math) · [pub.dev](https://pub.dev/publishers/sunasty.com/packages) · [Packagist](https://packagist.org/packages/sunasty/color-math) · [pkg.go.dev](https://pkg.go.dev/github.com/bsulyan/sunasty-color-math-go) | [Color & Contrast Tools](https://sunasty.com/contrast-checker/) |
| `har-clean` | [npm](https://www.npmjs.com/package/har-clean) · [JSR](https://jsr.io/@sunasty/har-sanitizer) · [GitHub](https://github.com/bsulyan/sunasty-har-sanitizer) | [HAR Sanitizer](https://sunasty.com/har-sanitizer/) |
| `qr-payload-parser` | [npm](https://www.npmjs.com/package/qr-payload-parser) · [JSR](https://jsr.io/@sunasty/qr-payload) · [GitHub](https://github.com/bsulyan/sunasty-qr-payload) | [QR Code Tools](https://sunasty.com/qr/) |
| `swiss-math` | [npm](https://www.npmjs.com/package/swiss-math) · [JSR](https://jsr.io/@sunasty/tournament-math) · [GitHub](https://github.com/bsulyan/sunasty-tournament-math) | [Swiss Tournament Generator](https://sunasty.com/swiss-tournament-generator/) |
| `barcode128-svg` | [npm](https://www.npmjs.com/package/barcode128-svg) · [JSR](https://jsr.io/@sunasty/code128-svg) · [GitHub](https://github.com/bsulyan/sunasty-code128-svg) | [Barcode Generator](https://sunasty.com/barcode-generator/) |
| Browser Extensions | [Chrome Web Store](https://chromewebstore.google.com/detail/sunasty-qr-code-scanner-g/fbiighpklpogdbnhdapbiijcadhlijcb) · [Firefox AMO](https://addons.mozilla.org/en-US/firefox/addon/sunasty-qr-code-scanner-genera/) · [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/npbppaegpbeefpfaffjgphjecmgbngab) | [sunasty.com](https://sunasty.com/) |

## Contributing & Governance

- [Contributing Guide](https://github.com/sunasty-labs/.github/blob/main/CONTRIBUTING.md)
- [Security Policy](https://github.com/sunasty-labs/.github/blob/main/SECURITY.md)
- [Code of Conduct](https://github.com/sunasty-labs/.github/blob/main/CODE_OF_CONDUCT.md)
- [Support](https://github.com/sunasty-labs/.github/blob/main/SUPPORT.md)
