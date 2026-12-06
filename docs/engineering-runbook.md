# Integration, rollback and release runbook

Draft only. Before activation verify check-run app IDs (15368 is a candidate), CodeQL alerts and feature availability, tags, squash settings and API acceptance. CodeQL blocks high/critical security alerts and error-level quality alerts; do not activate if analysis coverage is unavailable.

Metrics: install a dedicated GitHub App on selected repositories only, with Contents and Pull requests write and Metadata read. Set METRICS_APP_ID variable and METRICS_APP_PRIVATE_KEY secret separately after approval. Installation token is minted only for changed metrics, scoped to current repository; no bypass. Review generated PR manually. No real authentication test until configured.

Integration: record base and head SHA, review diff and alerts, require all checks on current head, obtain authorization, squash merge, record resulting SHA. Run post-merge CI, smoke tests and deployment health checks. Stop rollout on failure. Revert squash commit via reviewed PR; never force push. For database changes verify backups and restoration separately.

Release: list tags, check manifest and public contract, select SemVer, update Unreleased, verify final SHA and checks, obtain publication approval. Never overwrite a tag; revert or issue a new patch.

Required contexts:
- Restore, build and run xUnit tests
- Analyze csharp
- Dependency security audit
- Metrics runtime and publishing validation

## Smoke test
Run dotnet test; verify account operations using temporary JSON data. Back up existing data before deployment.
