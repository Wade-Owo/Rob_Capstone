# AGENTS.md

Cross-tool context for the repository. Other AI instruction files should point here, not duplicate it.

## Read first
- `README.md`: quickstart and repository layout.
- `docs/requirements.md`: requirements, constraints, acceptance criteria and metrics.
- `docs/design.md`: actual architecture, planned interfaces, deployment and open decisions.
- `docs/risks.md`: single risk register and prerequisites.
- `CONTRIBUTING.md`: branch, review, test and contribution conventions.
- `docs/rfcs/`: proposed and accepted architecture decisions.

## Current state
The main implementation is a Python world-state scaffold with a known-result pytest test. Simulation, ROS 2, perception and mapping work must be distinguished from the verified main code; see `docs/design.md` for details. Do not claim that the full research pipeline is deployed or that a proposed RFC is accepted.

## Conventions
Follow `CONTRIBUTING.md`. Work on a branch, run `python -m pytest`, use reviewed PRs, require passing CI, and update affected living docs. Add tests for meaningful behavior. Use a small sample before HPC and document rollback paths. Do not silently finalize interfaces, the environment, perception model, graph representation or metric thresholds; record decisions and evidence first.

## Confidentiality boundary
Never put credentials, partner-confidential material or unapproved partner assets (including derived datasets) into the public repository or external AI tools. Ask the team/AI coordinator when unsure. Use approved external data access and do not fabricate results, approvals or review history.
