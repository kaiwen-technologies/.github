# Security Policy

> **Draft Notice — Private Vulnerability Reporting Status:** This is an organization-level default security policy draft. A default `SECURITY.md` file alone does **not** automatically enable GitHub Private Vulnerability Reporting on individual repositories. Where a repository does not have Private Vulnerability Reporting enabled and no repository-specific private security contact is listed, a verified private security intake route is **not yet active** for that repository.

## 1. Purpose

Kaiwen Technologies takes the security and privacy of our software and users seriously. This policy explains how to responsibly report security vulnerabilities without putting users or systems at unnecessary risk.

## 2. Supported Versions and Repository-Specific Policies

Because repositories under `kaiwen-technologies` span different maturity levels, languages, and lifecycles, **supported versions and security scope are defined by each individual repository**. Check the target repository's `README.md` or local `SECURITY.md` for version-support details.

## 3. How to Report a Vulnerability Privately

- **Do NOT disclose security vulnerabilities in public GitHub Issues, Pull Requests, or Discussions.**
- **GitHub Private Vulnerability Reporting (Preferred where enabled):**
  1. Navigate to the affected repository's **Security** tab.
  2. Click **Advisories** → **Report a vulnerability** (visible only on public repositories where Private Vulnerability Reporting has been explicitly enabled).
  3. Submit the report privately through the GitHub form.
- If the affected repository lists a specific private security reporting channel in its own `SECURITY.md`, follow that repository's instructions.
- If Private Vulnerability Reporting is **not** available on the affected repository and no verified private contact is listed, **do not open a public issue with vulnerability details**. Wait until a verified private reporting channel is published.

## 4. Information to Include in a Report

To help maintainers investigate and reproduce an issue safely, please include:

- Affected repository, component, and version / release / commit SHA
- Clear description of the vulnerability and its potential security or privacy impact
- Minimal, step-by-step reproduction instructions or a sanitized proof-of-concept
- Relevant environment details (OS, runtime version, configuration)
- Any known workarounds or suggested mitigations

## 5. Handling Sensitive Information

- Never include real user data, production credentials, private keys, or live secrets in a vulnerability report.
- Use minimal synthetic test data whenever demonstrating an issue.

## 6. Safe Testing Boundaries

When researching potential vulnerabilities:

- Test only against local installations or systems you own or have explicit authorization to test.
- Do not perform denial-of-service (DoS/DDoS), volumetric flooding, social engineering, phishing, or unauthorized data extraction.
- Stop testing immediately if you inadvertently encounter sensitive or third-party data, and report the finding responsibly.

## 7. Scope Exclusions

Unless a repository's local security policy states otherwise, the following are generally out of scope:

- Vulnerabilities in third-party services or dependencies outside Kaiwen's control (please report upstream)
- Findings requiring physical access, compromised user devices, or already-privileged administrative access
- Automated scanner output without a concrete, reproducible security impact
- Missing best-practice headers or theoretical issues without a realistic exploit path

## 8. Coordinated Disclosure and Maintainer Expectations

- Kaiwen Technologies is currently an early-stage independent organization. Maintainers review security reports on a **best-effort basis** and do **not** offer a guaranteed response or remediation SLA.
- **No Bug Bounty Program:** Kaiwen Technologies does not currently operate a paid bug bounty program.
- We ask reporters to allow reasonable time for investigation and remediation before public disclosure and to coordinate disclosure timing with maintainers.
