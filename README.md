# github-actions-pinning-test

Test fixtures for validating a GitHub Actions dependency scanner and SHA-pinning migration tool.

## Scenarios

| File | Reference type | Dependency kind |
| --- | --- | --- |
| `.github/workflows/step-actions-sha.yml` | Full 40-character commit SHA | Step-level actions |
| `.github/workflows/step-actions-version.yml` | Version tag (major and specific) | Step-level actions |
| `.github/workflows/step-actions-branch.yml` | Branch | Step-level actions |
| `.github/workflows/reusable-workflows-sha.yml` | Full 40-character commit SHA | Job-level reusable workflows |
| `.github/workflows/reusable-workflows-version.yml` | Version tag | Job-level reusable workflows |
| `.github/workflows/reusable-workflows-branch.yml` | Branch | Job-level reusable workflows |

All six workflows are triggered manually (`workflow_dispatch`) and are not meant to run as part of normal CI.

## External dependencies referenced

- `actions/checkout`
- `actions/setup-node`
- `actions/setup-python`
- `actions/upload-artifact`
- `google/osv-scanner` (`osv-scanner-reusable.yml`, `osv-scanner-reusable-pr.yml`)
- `slsa-framework/slsa-github-generator` (`generator_generic_slsa3.yml`)
