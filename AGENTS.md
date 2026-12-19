# AGENTS.md — Block-Wise development contract

Applies to all work in this repository. This file governs contributions to Block-Wise itself; the linked agent guides below describe using Block-Wise in other projects.

## Product scope

- Maintain a CLI-first tool for deterministic, reusable Python presets and blueprints with verifiable generation evidence.
- Prefer small, focused changes that improve correctness, security, release readiness, or demonstrated user value. Do not introduce hosted services, paid-pack infrastructure, new language targets, or unrelated features without explicit owner approval.
- Preserve the existing CLI command, data formats, and documented behavior unless a migration is explicitly approved. Maintain the existing Studio and MCP integrations; do not expand them as part of CLI release work.
- Start with the requested outcome, acceptance criteria, and the smallest useful change. Keep unrelated research separate.

## Development and SDLC

1. Inspect the relevant code, documentation, tests, and current Git state. Record the baseline and scope.
2. Describe the proposed change, failure mechanism or requirement, acceptance criteria, and any security consequences.
3. Work on a focused branch or isolated copy. Do not overwrite unrelated changes.
4. Add or update regression tests, including denial and failure cases for security controls.
5. Run the applicable checks below, record commands, versions, results, and reproducible evidence; distinguish PASS, FAIL, SKIP, and NOT RUN. Never report a skipped or unavailable check as passing.
6. Open a reviewable pull request describing the diff, evidence, limits, and remaining release risks. Obtain owner approval before merging or publishing.

Documentation-only changes may use proportionate validation (links, diff and consistency); do not misrepresent this as a full product test.

## Security and trust boundaries

- Treat external input, workspace paths, template parameters, and generated code as untrusted until validated. Keep all writes, including internal metadata and rollback, within the authorized destination. Test path and symlink boundary cases in disposable directories.
- Use the Secure Apply approval workflow for approved blueprints; never equate ordinary apply or structural conformance with security review.
- Do not weaken checks, update approval digests to silence a failure, bypass authorization, or broaden a security claim without documented evidence and owner review. Preserve deterministic output, receipt integrity, and fail-closed behavior.
- Only run security probes against authorized local fixtures. Do not transmit secrets or customer data, change credentials, or perform live security tests without authorization.
- Security-reviewed status requires the evidence specified in the [security bundle specification](docs/security-bundle-spec.md). Do not imply guarantees beyond that evidence. Keep details of unresolved sensitive findings in appropriate private review channels.

## Verification

Use a disposable virtual environment. Python 3.11+ is the declared requirement; the current CI workflow specifies the supported test matrix.

```sh
python -m pip install -e ".[dev]"
python -m pytest -q -ra
ruff check blockwise tests
python -m pip wheel --no-deps --wheel-dir dist .
```

- Run targeted security regressions and the repository's security-block review suites when security code or templates change. Verify successful and refused cases and that refused writes leave no unintended artifacts.
- Test the built wheel from a clean environment outside the source directory, including CLI discovery and relevant generation/verification flows. Check the package contents and supported Python/OS combinations.
- For Studio or MCP changes, run the relevant integration tests, including browser/transport checks as applicable. If browser tooling or CI is unavailable, explicitly record the limitation and do not claim full validation.
- Keep exported Studio preset data in sync when template definitions change.

## Release gates

A production release requires: all blocking security findings resolved and independently regression-tested; required CI/lint/test gates green; applicable integration checks completed; clean wheel installation and package metadata verified; a unique distribution namespace confirmed; changelog, support/security disclosure and rollback guidance recorded; and explicit owner approval.

Do not tag releases, publish packages, alter billing/CI settings, change licensing, merge to main, or deploy without specific authorization. Do not market token savings, security guarantees, or commercial readiness beyond reproducible evidence.

## Existing references

- [README and development workflow](README.md)
- [Using Block-Wise from a coding agent](docs/agents.md)
- [Downstream agent usage instructions](docs/agent-instructions.md)
- [Security bundle specification](docs/security-bundle-spec.md)
- [CI workflow](.github/workflows/tests.yml)
- [Package metadata](pyproject.toml) and [tests](tests/)
