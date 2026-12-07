# Contributing

## Getting started
Clone and follow `README.md`. Create a branch before changes, run relevant tests locally, and open a PR with the purpose, linked task and test evidence.

## Branching and workflow
Use descriptive branches such as `feature/world-state`, `fix/data-loading`, or `docs/checkpoint-2`. Never force-push main. Existing direct commits are historical and must not be rewritten. Use reviewed PRs going forward, including for documentation. Keep noisy intermediate commits off main by squashing where appropriate.

## Pull requests and reviews
At least one other team member reviews a PR before merge; normally respond within two weekdays. Review functionality, appropriate tests, documented interfaces and setup, confidentiality, and failure behavior. Schema, interface, dependency and deployment changes require explicit review of migration/compatibility and rollback implications. Required CI must pass before merge. Record specific requested changes and their resolution.

## Testing and CI
```bash
python -m pip install -r requirements-dev.txt
python -m pytest
```
CI runs on PRs and pushes to main. The current known-result test verifies the supplied-ID state update only. Add component tests and an end-to-end sample-data test as implementation grows; do not label scaffold checks as deployment evidence. Exercise changes on sample data before the HPC target.

## Definition of Done
- Change works as expected; relevant tests and required CI pass.
- At least one teammate reviews and the PR is merged, or non-code work is accepted in its documented location.
- Update affected living docs, setup instructions and interface contracts.
- Link evidence and owner in the sprint board; no credentials or unapproved partner material.

## Contribution norm
Each team member owns at least one meaningful accepted contribution each sprint. Code and repository documentation live in GitHub; other approved work may live in the team/partner workspace with a traceable link or ID. Sprint tasks and statuses live on the project board. Pairing is allowed, but ownership and review remain attributable. Agree a small weekly deliverable with completion evidence and raise blockers early.

## Documentation
Maintain `docs/requirements.md`, `docs/design.md`, `docs/risks.md`, `README.md`, `CONTRIBUTING.md` and `AGENTS.md`. Use `docs/rfcs/` for architecture proposals and decisions. Keep the risk register in `docs/risks.md` only; keep team documents in the team workspace.

## Security and partner assets
Do not commit secrets, dependency folders, generated build products or restricted data. Do not publish the PNNL digital twin or derived archives unless redistribution is explicitly approved. Use approved external storage for datasets and large binaries; use Git LFS for approved large files when appropriate. If credentials leak, revoke or rotate and document remediation. Ask before sharing uncertain material with external tools.

## Communication and help
Raise blockers promptly in the team channel. For partner questions, include the relevant owners and provide concrete context, logs and proposed next steps.
