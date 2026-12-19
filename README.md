# API Contract Change Lab

[![Tests](https://github.com/efanntyo/api-contract-change-lab/actions/workflows/tests.yml/badge.svg)](https://github.com/efanntyo/api-contract-change-lab/actions/workflows/tests.yml)

Inspect how required-field changes can break an existing API caller. This Python lab compares two explicit normalized manifests, reports directional changes and explains each modeled failure with a field-presence counterexample.

## Quickstart

Python 3.11+ and Git are sufficient. There are no third-party packages, API keys or services.

```sh
git clone https://github.com/efanntyo/api-contract-change-lab.git
cd api-contract-change-lab
python demo.py
python demo_witnesses.py
python demo_scope.py
python finite_domain.py
python -m unittest discover -s . -v
```

The first three commands exercise real CLIs from temporary working directories and verify complete saved outputs. The fourth recomputes 4,225 synthetic contract pairs and checks 6,208 breaking witnesses against enumerated field-presence semantics. Every command fails nonzero on a mismatch. CI runs the tests and compares all four outputs on Python 3.11–3.13.

## Compare your manifests

```sh
python contract_diff.py fixtures/old.json fixtures/breaking.json
python explain.py fixtures/old.json fixtures/breaking.json
```

Both exit 2 with JSON reports: the synthetic ticket example removes an operation, adds a request requirement and removes a response guarantee. Replace the second input with `fixtures/additive.json` for exit 0. Invalid input exits 1 with stderr and no report stdout; argparse usage errors may also exit 2, so inspect the report as well as the code. Inputs are never rewritten.

[Sample inputs](fixtures/old.json) · [Complete sample output](demo-output.json) · [Witness output](witness-demo-output.json) · [Evaluation evidence](finite-domain-output.json).

| Change | Modeled finding |
| --- | --- |
| Remove an operation | Breaking |
| Add a required request field | Breaking |
| Remove a guaranteed response field | Breaking |
| Add an operation, relax a request requirement, add a response guarantee | Informational |

This policy assumes flat field-presence rules and consumers allowing additional response fields. Unknown features fail closed. See the [exact format](PROFILE_README.md), [witness semantics](WITNESSES.md), [scope controls](SCOPE.md) and [finite-domain protocol](FINITE_DOMAIN.md).

## Limits and contribution

This consumes our own normalized format, not OpenAPI or JSON Schema. Types, enums, status codes, headers, auth, closed objects, nested schemas and runtime behavior are unsupported. Zero modeled findings never approves a real API release. The finite evaluation is exhaustive only within its documented three-field, single-operation universe and is authored with the implementation, not independent external certification.

Original Efanntyo implementation, synthetic data and MIT license. The contribution is the directional checker, fail-closed format validation, deterministic reports, counterexample verifier, subprocess walkthroughs and finite-domain evaluation. Primary engineering activity informed the problem choice; no upstream implementation or private client material is copied. [Sources and rights](SOURCES.md) · [Source provenance](DELIVERY.md).

For changes, run all quickstart checks and add a behavioral regression including a failing case where appropriate. Retain the explicit supported-format boundary. Future work: separately specify any schema adapter, reject unsupported constraints, and add multi-operation evaluation before expanding compatibility claims.
