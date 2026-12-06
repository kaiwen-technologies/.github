# Kaiwen Technologies — `.github` Repository

This is the public organization-level `.github` repository for **Kaiwen Technologies** (`kaiwen-technologies`).

## Purpose and Scope

This repository serves as the central home for Kaiwen's **public** GitHub presence and organization-wide community defaults:

- **Organization Profile:** Public overview rendered on the `kaiwen-technologies` GitHub organization page (`profile/README.md`).
- **Community Health Defaults (Planned — CF-01):** Organization-wide default `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, and `.github/` issue and pull request templates.
- **Starter Workflow Templates (Planned — CF-11):** Publicly safe GitHub Actions starter workflows under `workflow-templates/`.
- **Public Brand Assets (Planned — CF-07):** Approved public brand assets (such as official logos) once finalized and explicitly cleared for public distribution.
- **Public Engineering Information:** High-level, publicly shareable engineering and boundary documentation under `docs/`.

## Repository Structure

### Active in CF-00 (Foundation Bootstrap)

```text
.github/
├── README.md                          # Repository purpose, scope, and navigation
├── AGENTS.md                          # Operating rules for AI agents working in this repo
├── profile/
│   └── README.md                      # Public GitHub organization profile draft
└── docs/
    └── public-private-boundary.md     # Public/private content boundary overview
```

### Planned Additions (Subsequent Phases)

The following directories and GitHub-recognized default community health files are intentionally deferred to later phases and are not created as empty placeholders:

- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md` (CF-01)
- `.github/ISSUE_TEMPLATE/` and `.github/PULL_REQUEST_TEMPLATE.md` (CF-01)
- `assets/logos/` (CF-07, pending approved logo integration)
- `workflow-templates/` (CF-11, public-safe starter workflows only)

## Public/Private Information Boundary

Because this repository is **public**, every file, commit message, pull request, issue, workflow log, and artifact here is visible to anyone on the internet. Internal standards, private project details, credentials, and unpublished operational records do **not** belong in this repository.

See [Public/Private Content Boundary](docs/public-private-boundary.md) for the rules governing what may be published here.

## Current Status

This repository is in the **CF-00 (Foundation Architecture & Repository Bootstrap)** phase. Content is currently in `DRAFT` status pending founder review and approval.
