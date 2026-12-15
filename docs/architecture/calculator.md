# Calculator architecture

Calculator is the PrismPM reference product. The application model and production-system model have distinct authoritative responsibilities. The source map below describes existing design and implementation paths, not proof of released behavior or completed deployment.

| Boundary | Source | Responsibility |
| --- | --- | --- |
| Application model | [Calculator.lex.tex](../../src/Calculator.lex.tex) | Reference checked arithmetic, application interfaces and portable view |
| System model | [CalculatorSystem.lex.tex](../../src/CalculatorSystem.lex.tex) | A/B service contracts, storage, operations and target projections |
| Rust package | [Cargo.toml](../../Cargo.toml), [lib.rs](../../src/lib.rs) | Consumer package boundary; preserve declared license and dependency selection |
| SDK bootstrap | [bootstrap renderer](../../bootstrap/render.mjs), [SDK policy](../../TEMPLATE-CONTRACT.md), [Justfile](../../Justfile) | Source-owned SDK selection, rendering and native verification |
| Generated evidence | [CONFORMANCE.md](../../CONFORMANCE.md), [SHA256SUMS](../../SHA256SUMS), [artifacts](../../artifacts/), [public](../../public/) | Existing outputs and historical evidence; do not edit as independent authority |
| Qualification | [Calculator verification](../../CALCULATOR-VERIFICATION.md), [scripts](../../scripts/), [tests](../../tests/), [bootstrap workflow](../../.github/workflows/bootstrap.yml) | Declared verification, negative controls and native product acceptance |
| Publication | [production workflow](../../.github/workflows/production.yml), [Pages workflow](../../.github/workflows/pages.yml), [crate workflow](../../.github/workflows/publish-crate.yml) | Separate protected publication and lifecycle operations |

The current base lacks the immutable SDK and template lock files named in the legacy contract; the product's [README](../../README.md) states that the migration is unreleased and the baseline unsealed. Existing outputs do not establish current complete production acceptance. Preserve model authority, source-owned generation and real runtime/lifecycle gates. Accountable scope owners and accepted architecture decisions remain NOT_ESTABLISHED pending authenticated records.
