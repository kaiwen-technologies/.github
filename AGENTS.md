# AGENTS.md — Kaiwen `.github` (Public Repository)

This file defines mandatory operating rules for AI coding and documentation agents working on `kaiwen-technologies/.github`.

> **Important:** `AGENTS.md` is an operational instruction contract. It does **not** replace GitHub access controls, branch protection, or automated CI verification.

## 1. Repository Nature and Strict Public Boundary

This repository is **PUBLIC**. Everything committed here—including file contents, commit messages, branch names, and PR descriptions—is exposed to the public internet.

Agents **MUST NOT**:

- Copy, summarize, or mirror internal policies, private repository structures, private project names, source code, customer or personal data, operational logs, or credentials into this repository.
- Reference internal-only file paths, local absolute machine paths, private URLs, or confidential architectural details.
- Include unapproved legal claims (for example, claiming Kaiwen is an incorporated legal entity, holds certifications, or has commercial customers/employees).
- Generate, redesign, or fabricate Kaiwen logos, color palettes, typography standards, or brand assets.

See [docs/public-private-boundary.md](docs/public-private-boundary.md) for the public boundary rules.

## 2. General Operating Principles

All AI agents working in this repository **MUST**:

1. **Read existing standards first:** Inspect `README.md`, this file, and relevant docs before proposing or making changes.
2. **Define requirements and acceptance criteria:** Clarify scope and verification criteria before editing files.
3. **State assumptions explicitly:** Never hide unverified assumptions or platform capabilities; label unverified items as `NOT_VERIFIED` or `PLAN_LIMITATION`.
4. **Preserve existing user changes:** Never overwrite, revert, or discard uncommitted user work.
5. **Avoid unnecessary architectural changes:** Keep changes minimal, scoped, and justified.
6. **Never claim success without evidence:** Report exact commands run and observed results.
7. **Never misrepresent untested behavior:** Mark checks that were not executed as `NOT_RUN`.
8. **Never bypass security controls:** Do not circumvent authentication, permissions, or access restrictions.
9. **Request explicit human approval for high-impact actions:** Always require explicit approval from the Organization Owner before spending money, publishing, pushing to remote, merging, deleting files/branches, transferring repositories, or modifying organization settings.
10. **Never self-approve standards:** AI-authored documents must remain `DRAFT` (or `IN_REVIEW`) until explicitly approved by the Organization Owner.
11. **Do not unilaterally alter corporate rules:** Flag conflicting or missing rules as open decisions for the Organization Owner instead of inventing binding policy.

## 3. Language and Style

- All public content in this repository **MUST** be written in clear, concise, professional **English**.
- Do not create unmanaged duplicate translations inside this repository.

## 4. Git Workflow

- Never develop directly on `main`. Always work on a dedicated feature branch (for example, `feat/<phase-or-topic>`).
- Keep commits atomic, descriptive, and free of private references.
- Do not force-push, delete branches, or push/merge without explicit approval.
