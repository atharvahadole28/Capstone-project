# Contributing Guide

This repository uses a protected `main` branch and feature branches for each module.

## Branch Structure
- `main` — protected integration branch (merge via Pull Request only)
- `feature/risk-cab` — Risk & CAB module
- `feature/audit-platform` — Audit Platform module
- `feature/change-servicenow` — Change & ServiceNow module
- `feature/releases-deployments` — Releases & Deployments module

## Team Workflow
1. Clone the repository:
   ``bash
   git clone https://github.com/atharvahadole28/Capstone-project.git
   cd Capstone-project
   ``
2. Switch to your assigned feature branch:
   ``bash
   git checkout <your-feature-branch>
   ``
3. Make changes, commit clearly, and push to your branch:
   ``bash
   git add .
   git commit -m "feat(module): describe your change"
   git push origin <your-feature-branch>
   ``
4. Open a **Pull Request (PR)** on GitHub targeting `main` when ready to merge.
5. Regularly sync your branch with `main` to avoid merge conflicts:
   ``bash
   git fetch origin
   git merge origin/main
   ``
