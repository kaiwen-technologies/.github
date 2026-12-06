# Contributing to Kaiwen Technologies

Thank you for your interest in contributing to projects hosted under **Kaiwen Technologies** (`kaiwen-technologies`).

This guide provides default contribution standards across organization repositories. **Repository-specific `CONTRIBUTING.md`, `README.md`, and license terms always take precedence** over this general guide where they exist.

> **Important:** Public repository visibility does not automatically mean a repository is open-source or open to external pull requests. Always check the target repository's `LICENSE` file and `README.md` before contributing.

## 1. Contribution Philosophy

Kaiwen values clarity, reliability, maintainability, security, and evidence-based engineering. Contributions should be proportional to the size of the change—small improvements do not require heavy process, while major changes should be aligned early.

## 2. Supported Types of Contributions

Depending on the target repository, helpful contributions include:

- Bug reports with clear reproduction steps
- Bug fixes and regression tests
- Well-scoped feature implementations
- Documentation improvements, examples, and typo fixes
- Performance improvements backed by reproducible measurements
- Usability, accessibility, and developer-experience improvements

## 3. Before You Start

1. **Read project-specific documentation first:** Review the target repository's `README.md`, `LICENSE`, and any local contribution or architecture notes.
2. **Search existing issues and pull requests:** Check whether the bug, question, or proposal has already been reported or discussed.
3. **Discuss substantial changes first:** For major architectural changes, new public APIs, or large refactors, open an issue to align on scope and design before investing significant implementation effort.

## 4. Development & Pull Request Guidelines

- **Keep changes small and well-scoped:** Focus each pull request on a single logical problem or improvement.
- **Use feature branches and atomic commits:** Develop on a dedicated branch off the repository's default branch with clear, descriptive commit messages.
- **Write clear pull request descriptions:** Explain *what* changed, *why* it changed, how it was verified, and any known limitations using the pull request template.
- **Testing and verification:** Run the relevant test suite or verification steps for your change and report real results accurately (`PASS`, `FAIL`, `NOT_RUN`, or `NOT_APPLICABLE`). Do not claim untested code was verified.
- **Documentation:** Update relevant documentation, usage examples, or comments whenever behavior, configuration, or public interfaces change.
- **Breaking changes and backward compatibility:** Call out breaking changes explicitly in the pull request description, explain the rationale, and document migration steps when applicable.
- **Evidence-based performance claims:** Any claim of speed, memory, or efficiency improvement should include reproducible methodology, hardware/environment context, and before/after measurements.

## 5. Dependencies and Licensing

- Avoid introducing unnecessary third-party dependencies.
- When adding a dependency, ensure its license is compatible with the target repository's license.
- Follow the target repository's `LICENSE` and contribution terms. Kaiwen does not impose a blanket organization-wide software license, Contributor License Agreement (CLA), or copyright assignment through this default guide.

## 6. Security and Privacy Responsibilities

- **Never commit secrets:** Do not include API keys, tokens, passwords, private keys, `.env` files, or credentials in code, tests, logs, or pull requests.
- **Protect personal and confidential data:** Use synthetic or properly sanitized data in examples, test fixtures, and issue logs.
- **Do not report security vulnerabilities in public issues or pull requests:** Follow [SECURITY.md](https://github.com/kaiwen-technologies/.github/blob/main/SECURITY.md) instead.

## 7. Responsible AI-Assisted Contributions

AI coding assistants may be used to help draft code or documentation, provided the human contributor:

- Understands, reviews, and takes full responsibility for every line submitted.
- Verifies behavior, tests, and license compliance rather than submitting unreviewed generated output.
- Does not submit confidential data, third-party proprietary code, or fabricated test/benchmark results.

Contributors are **not** required to disclose private prompts or confidential AI conversation histories.

## 8. Review Process and Respectful Collaboration

- All contributions are subject to maintainer review and merge discretion. Kaiwen Technologies is currently an early-stage independent organization, so review turnaround times are best-effort.
- All participants are expected to uphold respectful, constructive collaboration as described in [CODE_OF_CONDUCT.md](https://github.com/kaiwen-technologies/.github/blob/main/CODE_OF_CONDUCT.md).

## 9. Documentation License

This contribution guide is licensed under **CC BY 4.0**; see [license-docs.md](https://github.com/kaiwen-technologies/.github/blob/main/license-docs.md) for scope and exclusions.
