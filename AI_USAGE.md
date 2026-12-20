# AI Usage Documentation

This document maintains a transparent record of AI-assisted development, documentation, and repository maintenance in this project.

## Overview

- **AI Tools & Models Used:** Google Antigravity (Gemini Carbon)
- **Purpose of AI Assistance:** Repository multi-lab restructuring, Git synchronization, and project documentation maintenance.
- **Human Contributions & Responsibilities:** Designed and executed the Lab 1 Fashion-MNIST experiments (`FashionMNIST.ipynb` and output artifacts), reorganized the workspace into `Lab1/`, `lab2/`, and `lab3/`, decided documentation structure, and approved Git operations.
- **Known Limitations & Unresolved Risks:**
  - Prior AI usage before `2026-12-20` (if any during initial Lab 1 notebook creation) was not tracked in version control and is marked as unverified/not recorded here.
  - Notebook execution was not re-run during the directory move; `Lab1/FashionMNIST.ipynb` outputs remain preserved from the committed run (`35d7deb`).

## AI-Assisted Task Log

| Date | AI Tool | Task | AI Contribution | Human Review | Validation Status |
|---|---|---|---|---|---|
| 2026-12-20 | Google Antigravity (Gemini Carbon) | Multi-lab repository restructuring & documentation | Synced remote `origin/main`, moved previous root `README.md` to `Lab1/README.md` with updated usage paths, added `.gitkeep` to `lab2/` and `lab3/`, created root `README.md` and `AI_USAGE.md`, and committed with Conventional Commits | User-directed structure & approved push | Verified and pushed to `origin/main` (`153e0f7`) |
| 2026-12-20 | Google Antigravity (Gemini Carbon) | Team contributing guidelines | Created `CONTRIBUTING.md` covering local setup, lab folder conventions, Jupyter Notebook reproducibility rules, branch/PR workflow, and pre-PR checklist; added Contributing summary section and link in `README.md` | User-approved content & push to `main` | Verified via `git status` and `git diff` |

## Generated or Modified Components

- `README.md` (created root multi-lab overview and added Contributing section)
- `CONTRIBUTING.md` (created team contribution and Git/Notebook workflow guide)
- `Lab1/README.md` (relocated from previous root `README.md` and updated relative run instructions)
- `AI_USAGE.md` (created and updated AI usage record)
- `lab2/.gitkeep`, `lab3/.gitkeep` (created directory placeholders)

## Verification Performed

- Verified Git remote divergence (`origin/main` commit `5bff92c`) and fast-forward merged cleanly before relocating `README.md`.
- Verified `.gitignore` continues excluding `Lab1/data/` (`git status --ignored`).
- Inspected staged diffs across all moved and newly created files prior to commit and push.
