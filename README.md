# Persistent AI World Models for Robot Workspaces

CS 461 research capstone with PNNL.

## Current status
The main branch contains a minimal Python world-state scaffold and known-result test, plus design RFCs. The team has generated simulated data on HPC and received a ZED 2i camera. ROS 2 package skeletons are in draft PR #10; SAM 2, RTAB-Map, 3D localization and full-pipeline deployment are not yet integrated on main. See `docs/design.md` for the current and planned architecture.

## Quickstart
This runs the current tested scaffold, not a complete RGB-D pipeline. Requirements: Python 3.11 or newer and pip.

```bash
git clone https://github.com/Wade-Owo/Rob_Capstone.git
cd Rob_Capstone
python -m venv .venv
```

Windows PowerShell:
```powershell
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:
```bash
source .venv/bin/activate
```

```bash
python -m pip install -r requirements-dev.txt
python -m pytest
```

The test checks that a supplied object ID is reused and its stored position updated. A pass does not establish sensor processing or deployment.

## Repository layout
- `src/` - current scaffold
- `tests/` - automated tests
- `docs/requirements.md` - requirements and acceptance criteria
- `docs/design.md` - actual architecture, planned interfaces and deployment target
- `docs/risks.md` - single risk register and external prerequisites
- `docs/rfcs/` - proposed and accepted design decisions
- `CONTRIBUTING.md` - contribution and review process
- `AGENTS.md` - AI context

## CI and safety net
GitHub Actions runs `python -m pytest` on pull requests and pushes to main. Test on sample inputs before HPC; review schema, interface and dependency changes. Revert a merged PR to recover the previous version; do not rewrite main history. The full research pipeline test is still pending.

## Data and research deployment
The planned target is OSU HPC. Team-reported data includes initial labeled images, training images and continuous sequences from the digital twin. Dataset archives and partner assets remain outside the public repository unless PNNL explicitly permits redistribution. Request approved access from the team; record input manifest and software versions for reproducibility. The full-pipeline command, approved sample and HPC run log will be documented once validated.
