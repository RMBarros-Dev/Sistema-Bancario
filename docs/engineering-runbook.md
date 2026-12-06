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

## Metrics publishing and recovery
Language metrics sort by descending byte count, with language name as the tie-breaker. Changes are staged only for the bilingual README and generated SVG. The publisher derives a candidate branch from the checked-out base commit and generated tree, leaving the default branch untouched.

When `gh pr create` fails, the workflow checks for an open PR for that exact head. If the PR cannot be verified, the candidate branch is kept and the run fails visibly. Rerun against the same base and generated contents to reuse its verified commit; do not force-push or delete the candidate based only on a failed lookup. If the base or output changed, inspect the old candidate and the Actions evidence before any cleanup. Review the final PR manually.

Validate failure recovery with `python -m unittest discover -s tests -p 'test_metrics_publish.py' -v`. This uses a local bare Git remote and a simulated GitHub CLI; it does not test or require live GitHub App credentials.
