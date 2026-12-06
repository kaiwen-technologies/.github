# Public / Private Content Boundary

This document explains what content belongs in the public `kaiwen-technologies/.github` repository and what must remain strictly outside it.

## 1. What Belongs in `.github` (Public)

Only content intentionally prepared for public consumption may be stored in this repository:

- **Organization Profile:** Public overview in `profile/README.md`.
- **Community Health Defaults:** Public contribution guidelines, code of conduct, security vulnerability disclosure instructions, support guidance, and issue/PR templates (introduced in later phases).
- **Public Brand Assets:** Explicitly approved public logo files and usage summaries (introduced in later phases).
- **Public Starter Workflow Templates:** Generic, secret-free GitHub Actions starter workflows that contain no internal URLs, private repository references, or proprietary logic (introduced in later phases).
- **Public Engineering Information:** High-level, non-confidential documentation intended for external readers and contributors.

## 2. What MUST NOT Appear in `.github`

The following categories are strictly prohibited in this repository, including in commit messages, pull requests, issues, workflow logs, and build artifacts:

- Internal corporate policies, operating procedures, or private governance documents.
- Private repository inventories, internal project roadmaps, or unpublished product details.
- Source code, architecture diagrams, or operational records from private repositories.
- Secrets, API keys, tokens, private keys, local absolute machine paths, internal email addresses not cleared for public contact, or infrastructure endpoints.
- Personal data, partner data, or unverified legal/commercial claims.
- Unapproved brand assets, generated logos, or unofficial visual identity standards.

## 3. Workflow and Automation Safety

Any GitHub Actions workflow or template placed in this public repository must be designed so that:

- It does not attempt to access private organization repositories or private secrets.
- It does not print sensitive environment variables or internal metadata to public logs.
- It does not upload internal files or private repository artifacts to public workflow runs.

Automated scanning assists with catching common mistakes, but it cannot detect every form of sensitive disclosure; public changes always require human review before publication.

## 4. Reporting Boundary Issues

If confidential or internal information is accidentally introduced into this repository, treat it as a security incident: notify the Organization Owner immediately rather than attempting to mask it silently.
