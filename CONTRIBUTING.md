# Contributing to Sunasty Labs

Thank you for your interest in contributing to Sunasty Labs packages. These libraries extract and harden the core client-side engines behind [sunasty.com](https://sunasty.com/).

## Engineering Principles

Every repository in `sunasty-labs` follows strict design invariants:

1. **Zero runtime dependencies**: Core libraries must not add entries to `dependencies` in `package.json`. Standard library APIs and Web/ECMAScript primitives only.
2. **No network, filesystem, or DOM coupling in core**: Parsers, redactors, and encoders must accept strings or `Uint8Array` and run identically in Node.js, Deno, Bun, Web Workers, and browsers. (CLI binaries isolate `node:fs` and `process` usage under `bin/`.)
3. **Deterministic, bounded execution**: Reject malformed, oversized, or hostile inputs cleanly without throwing unhandled crashes, catastrophic regex backtracking (ReDoS), or external XML entity resolution (XXE).
4. **Type safety**: Maintain accurate TypeScript definitions (`index.d.ts` or generated `.d.ts` exports) matching the public ESM API.
5. **100% testability**: Every bug fix or feature must ship with automated tests runnable locally via `node --test`.

## Before You Start

- **Bugs**: Check existing issues first, then open a bug report with a minimal reproducible input and expected vs actual output.
- **New features or breaking changes**: Open an issue before writing code to align on scope and API surface. Large unsolicited rewrites or dependency additions will be declined.

## Development Workflow

1. Fork the target repository and create a topic branch from `main`:
   ```bash
   git checkout -b fix/short-descriptive-name
   ```
2. Keep changes tightly scoped to one problem or feature.
3. Add or update unit tests covering:
   - valid standard inputs,
   - edge cases and boundary sizes,
   - malformed or adversarial inputs (e.g. `<!DOCTYPE>`/`<!ENTITY>` XML bombs, ReDoS patterns, truncated ASN.1 lengths, bad IBAN/Luhn checksums, folded headers).
4. Verify locally before opening a PR:
   ```bash
   npm test
   ```
   Also run the repository's `typecheck` or `lint` script if defined in `package.json`.

## Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` new public capability or parser field
- `fix:` bug fix, edge-case fix, or security hardening
- `docs:` documentation and README updates
- `test:` additional tests without production code changes
- `refactor:` internal restructuring preserving existing public behavior
- `chore:` CI, build, or repository maintenance

## AI-Assisted Contributions

Contributions drafted with AI tools are welcome when held to the same engineering bar as human-written code:

- Disclose substantial AI assistance in the pull request template.
- Understand every line you submit, including edge cases and security implications.
- Run and verify all tests and typechecks locally.
- Drive-by, unverified, or mass-generated pull requests will be closed without review.

## Code of Conduct & Licensing

- All participants agree to abide by our [Code of Conduct](https://github.com/sunasty-labs/.github/blob/main/CODE_OF_CONDUCT.md).
- By submitting a pull request, you agree that your contributions will be licensed under the repository's MIT License.
