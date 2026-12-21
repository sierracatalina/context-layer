# Licensing

Context Layer uses separate licenses for software and documentation.

## Apache License 2.0

The following material is licensed under the Apache License, Version 2.0. The controlling text is in [LICENSE](LICENSE).

- Executable protocol, package, and configuration source
- `packages/`, `scripts/`, `tests/`, and executable files and manifests under `examples/` (including `examples/mcp-agent-demo/`)
- `protocol/reference/`, `protocol/schemas/`, and `protocol/fixtures/`
- `conformance/` and `implementations/` executable code, schemas, fixtures, lockfiles, and machine-readable manifests, JSON reports, and captured plain-text test logs (`implementations/python/reports/*.txt`, `implementations/python/reports/**/*.txt`)
- `test-vectors/` machine-readable vectors and manifests, and machine-readable or captured evidence artifacts under `docs/claim-evidence.json` and `docs/demo/evidence/` (`SHA256SUMS`, `.json`, `.jsonl`, and captured `.txt` transcripts, stderr, and synthetic outputs)

The `private: true` package setting prevents accidental registry publication; it does not change the Apache-2.0 grant.

## Creative Commons Attribution 4.0 International

The following material is licensed under Creative Commons Attribution 4.0 International. The controlling text is in [LICENSE-DOCS](LICENSE-DOCS).

- Root Markdown documentation, including `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `RELEASE.md`, `SECURITY.md`, `OVERVIEW.md`, `GLOSSARY.md`, `GOALS.md`, `ROADMAP.md`, `CONFORMANCE.md`, `NORMATIVE-INDEX.md`, `NORMATIVE-SUMMARY.md`, `PRIOR-ART.md`, and `LICENSING.md`
- Prose and diagrams under `docs/`, `protocol/spec/`, `protocol/profiles/`, and `.github/*.md` templates
- `examples/**/README.md`, `test-vectors/**/README.md`, prose Markdown documentation under `conformance/` and `implementations/` (including `REVIEW-NOTE.md` files), and other non-executable project diagrams

Suggested attribution: “Context Layer, Sierra Catalina, Context Layer v0.2 draft,” with a link to the source repository and an indication of modifications.

The Context Layer documentation site and standalone routing configuration are included under `site/`; the existing software, documentation and mixed-file rules in this file apply. Copies of protocol prose, diagrams and executable artifacts retain their source classification. The unrelated Sierra Catalina website and hosting material outside this repository are not assigned a license by this file. This boundary correction does not replace either controlling license.

## Mixed files and exceptions

If a file combines executable software with embedded explanatory prose and is not explicitly listed in the documentation section, Apache-2.0 applies to the whole file. Pinned historical packets under `conformance/v0.2.0-draft.1/` and `implementations/python/source-packet/` retain their recorded upstream Apache-2.0 and CC BY 4.0 licenses, attribution notices, and integrity hashes unchanged. Third-party dependencies, quoted standards text, linked external material, trademarks, and generated dependency notices remain governed by their own terms. Repository licenses do not establish, replace, or modify IETF Internet-Draft contribution terms (including IETF Note Well, BCP 78 / RFC 5378, and BCP 79 / RFC 8179).

## Protocol proposal (2026-09)

The 2026-09 protocol proposal and `protocol/companions/0.3-draft` companion materials are part of this repository. Schemas, examples, and other executable companion artifacts use Apache-2.0. Proposal prose, companion specification pages, and `test-vectors/cl-pass/VECTORS.md` use CC BY 4.0. This note does not relicense the existing v0.2 product or replace `LICENSE` / `LICENSE-DOCS`.

No license grants trademark rights or implies endorsement, protocol adoption, production readiness, security certification, or warranty.
