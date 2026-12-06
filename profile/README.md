# Sunasty Labs

Zero-dependency TypeScript/ESM engines, parsers, CLIs, multi-language libraries, and browser extensions powering [sunasty.com](https://sunasty.com/).

Sunasty Labs maintains standalone open-source building blocks extracted from production browser utilities so developers can audit, embed, and run the core logic anywhere without server round-trips or third-party bloat.

## Architecture Guarantees

- **Zero runtime dependencies** in core libraries (audit once, ship safely).
- **Pure ESM + TypeScript types (`.d.ts`)** out of the box.
- **Zero network, telemetry, or DOM assumptions** in core parsers and validators.
- **Universal runtime support**: Node.js 18+, Deno, Bun, Web Workers, and modern browsers.
- **MIT licensed** across all Sunasty Labs repositories.

## Open-Source Ecosystem

### TypeScript / JavaScript Core Libraries & CLIs (`sunasty-labs`)

| Repository | Focus | Registries | Live Browser Demo |
| :--- | :--- | :--- | :--- |
| [`en16931-parser`](https://github.com/sunasty-labs/en16931-parser) | Factur-X / EN 16931 / ZUGFeRD / XRechnung CII & UBL XML parser, XXE guard, and arithmetic validator | [npm](https://www.npmjs.com/package/en16931-parser) · [JSR](https://jsr.io/@sunasty/einvoice-parser) | [einvoice-viewer](https://sunasty.com/einvoice-viewer/) |
| [`pii-scrub`](https://github.com/sunasty-labs/pii-scrub) | Reversible PII redactor (IBAN, Luhn cards, IPv4, emails, phones, regional IDs) and CSV/JSON scrubber | [npm](https://www.npmjs.com/package/pii-scrub) · [JSR](https://jsr.io/@sunasty/pii-redactor) | [pii-redactor](https://sunasty.com/pii-redactor/) |
| [`email-header-forensics`](https://github.com/sunasty-labs/email-header-forensics) | RFC 5322/2047 email header forensics, `Received` latency waterfall, and SPF/DKIM/DMARC analyzer | [npm](https://www.npmjs.com/package/email-header-forensics) · [JSR](https://jsr.io/@sunasty/email-headers) | [email-header-analyzer](https://sunasty.com/email-header-analyzer/) |
| [`asn1-pki`](https://github.com/sunasty-labs/asn1-pki) | Zero-dependency ASN.1/DER parser, X.509 & CSR inspector, CA/B Forum linter, and WebCrypto CSR builder | [npm](https://www.npmjs.com/package/asn1-pki) · [JSR](https://jsr.io/@sunasty/asn1-pki) | [csr-decoder](https://sunasty.com/csr-decoder/) |
| [`color-math`](https://github.com/sunasty-labs/color-math) | sRGB, HSL, and OKLCH color conversion + WCAG 2.1 contrast math | [npm](https://www.npmjs.com/package/oklch-wcag) · [JSR](https://jsr.io/@sunasty/color-math) | [contrast-checker](https://sunasty.com/contrast-checker/) |
| [`har-sanitizer`](https://github.com/sunasty-labs/har-sanitizer) | Whitelist HAR 1.2 privacy sanitizer, waterfall analyzer, and cURL generator with CLI | [npm](https://www.npmjs.com/package/har-clean) · [JSR](https://jsr.io/@sunasty/har-sanitizer) | [har-sanitizer](https://sunasty.com/har-sanitizer/) |
| [`qr-payload`](https://github.com/sunasty-labs/qr-payload) | Wi-Fi, vCard, and RFC 6238 TOTP QR payload parser | [npm](https://www.npmjs.com/package/qr-payload-parser) · [JSR](https://jsr.io/@sunasty/qr-payload) | [qr-scan](https://sunasty.com/qr-scan/) · [qr-code](https://sunasty.com/qr-code/) |
| [`tournament-math`](https://github.com/sunasty-labs/tournament-math) | Swiss tournament rounds, TCG cut presets, and Monte-Carlo tiebreak simulator | [npm](https://www.npmjs.com/package/swiss-math) · [JSR](https://jsr.io/@sunasty/tournament-math) | [tournament-calculator](https://sunasty.com/tournament-calculator/) |
| [`code128-svg`](https://github.com/sunasty-labs/code128-svg) | 1D barcode encoder and vector SVG generator (Code 128, EAN-13, UPC-A, Code 39, ITF-14) | [npm](https://www.npmjs.com/package/barcode128-svg) · [JSR](https://jsr.io/@sunasty/code128-svg) | [barcode-generator](https://sunasty.com/barcode-generator/) |

### Multi-Language Color Math Ports, Browser Extensions & Docs

| Repository | Ecosystem / Store | Live Link |
| :--- | :--- | :--- |
| [`color-math-rs`](https://github.com/sunasty-labs/color-math-rs) | Rust (`crates.io/crates/sunasty-color-math`) | [crates.io](https://crates.io/crates/sunasty-color-math) |
| [`color-math-dart`](https://github.com/sunasty-labs/color-math-dart) | Dart / Flutter (`pub.dev/publishers/sunasty.com`) | [pub.dev](https://pub.dev/packages/sunasty_color_math) |
| [`color-math-php`](https://github.com/sunasty-labs/color-math-php) | PHP Composer (`packagist.org/packages/sunasty/color-math`) | [Packagist](https://packagist.org/packages/sunasty/color-math) |
| [`color-math-go`](https://github.com/sunasty-labs/color-math-go) | Go (`github.com/sunasty-labs/color-math-go`) | [pkg.go.dev](https://pkg.go.dev/github.com/sunasty-labs/color-math-go) |
| [`sunasty-color-math` (PyPI)](https://pypi.org/project/sunasty-color-math/) | Python (`pypi.org/project/sunasty-color-math/`) | [PyPI](https://pypi.org/project/sunasty-color-math/) |
| [`qr-scanner`](https://github.com/sunasty-labs/qr-scanner) | Manifest V3 Offline QR Extension | [Chrome](https://chromewebstore.google.com/detail/sunasty-qr-code-scanner-g/fbiighpklpogdbnhdapbiijcadhlijcb) · [Firefox](https://addons.mozilla.org/en-US/firefox/addon/sunasty-qr-code-scanner-genera/) · [Edge](https://microsoftedge.microsoft.com/addons/detail/npbppaegpbeefpfaffjgphjecmgbngab) |
| [`color-picker`](https://github.com/sunasty-labs/color-picker) | Manifest V3 OKLCH Eyedropper & WCAG Extension | [Firefox](https://addons.mozilla.org/en-US/firefox/addon/sunasty-color-picker/) · [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/jcjfhbbmbnehefadhmhhegoccbdcfkgm) |
| [com.sunasty.app](https://sunasty.com/) | Android TWA Offline File Suite (246 tools) | [Google Play](https://play.google.com/store/apps/details?id=com.sunasty.app) |
| [docs](https://github.com/sunasty-labs/docs) | Developer Documentation | [sunasty-docs.readthedocs.io](https://sunasty-docs.readthedocs.io/en/latest/) |

## Documentation & Agent Tooling

- **Developer Documentation**: [sunasty-docs.readthedocs.io](https://sunasty-docs.readthedocs.io/en/latest/)
- **Machine-Readable Doc Indexes**: [`llms.txt`](https://sunasty-docs.readthedocs.io/en/latest/llms.txt) · [`llms-full.txt`](https://sunasty-docs.readthedocs.io/en/latest/llms-full.txt)
- **Declarative Agent Skills (`agentskills.io`)**: [`sunasty-labs/skills`](https://github.com/sunasty-labs/skills) (`npx skills add sunasty-labs/skills`)

## Contributing & Governance

- [Contributing Guide](https://github.com/sunasty-labs/.github/blob/main/CONTRIBUTING.md)
- [Security Policy](https://github.com/sunasty-labs/.github/blob/main/SECURITY.md)
- [Code of Conduct](https://github.com/sunasty-labs/.github/blob/main/CODE_OF_CONDUCT.md)
- [Support](https://github.com/sunasty-labs/.github/blob/main/SUPPORT.md)
