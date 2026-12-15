---
name: verify-goodnotes
description: Verify a Goodnotes CLI change, reproduce a regression, check an installed build or interpret a verification receipt using generated fixtures.
---

# Verify Goodnotes CLI

Identify the observable result and the defect that would disprove it. Start with the [feature map](../../../features/verification.md). Reuse CI evidence when the revision, target and assertions match the claim.

## Run one scenario

From the checkout, use [setup](../../../CONTRIBUTING.md#setup) if needed. If the build is in doubt, compare `uv run --locked goodnotes --version` with the build in `uv run --locked goodnotes schema`. Neither command needs a Library. If the default uv cache is blocked, set `export UV_CACHE_DIR=$(mktemp -d)`. In a prepared environment you can add `--no-sync` after `--locked` for offline use. That skips dependency validation.

For a rotation issue, for example, run the mapped selector and retain the test results.

```sh
proof=$(mktemp -d)
uv run --locked python -m pytest -q -rs --junitxml="$proof/case.xml" \
  tests/journeys/test_study_journeys.py::test_native_bundle_and_export_align_ink_with_crop_and_rotation
```

Check the case count, assertions and skips. Use only generated data for this drive. Each [study journey](../../../tests/journeys/test_study_journeys.py) starts in a temporary caller directory with separate cache and scratch. Use the `study_cli` fixture for new executable scenarios. Its `sync` takes the generated source explicitly. Never run a bare sync, open a live database or drive Goodnotes.

For a bug, replay the same case on the broken and fixed versions. Require the expected assertion to fail first. A setup error or timeout proves nothing about the bug. To challenge a journey with a deliberately broken, disposable build, set `GOODNOTES_VERIFY_CLI` to that absolute executable for the single pytest command. Check the same selector against a clean build. Only the full runner validates installation identity. For visual changes check the actual PNG and rasterized PDF against independently chosen coordinates or [reference regions](../../../docs/verification.md#private-manifest-and-comparison-rules). Check each small mark with an omission control. Preserve the [meaning of warnings and unknowns](../../../docs/agent-guide.md#interpret-page-evidence).

## Verify a build

```sh
proof=$(mktemp -d)
uv run --locked python scripts/verify.py --report "$proof/report.json"
```

Use a distinct report per run. For an installed claim, [install outside the checkout](../../../docs/verification.md#installed-build-and-snapshot-provenance) and pass its absolute executable with `--cli`. For an explicitly requested private comparison, follow the [private manifest rules](../../../docs/verification.md#private-manifest-and-comparison-rules) with an existing external copy. Keep only the redacted report. See [device limits](../../../docs/verification.md#device-evidence) for iPad or phone questions.

Check the process exit and [receipt](../../../docs/verification.md#receipt-status-and-provenance), including both integrity checks, target and every selected suite. Required skips block acceptance. Verify the saved report survives fixture cleanup. Return the command, commit, fingerprint, target, observed result, evidence location and remaining gaps. Keep focused checks distinct from [full CI](../../../CONTRIBUTING.md#changes-and-checks).
