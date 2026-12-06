# Security Policy

## 1. Purpose

Kaiwen Technologies takes the security and privacy of our software and users seriously. This policy explains how to responsibly report security vulnerabilities without putting users or systems at unnecessary risk.

## 2. Supported Versions and Repository-Specific Policies

Because repositories under `kaiwen-technologies` span different maturity levels, languages, and lifecycles, **supported versions and security scope are defined by each individual repository**. Check the target repository's `README.md` or local `SECURITY.md` for version-support details.

## 3. How to Report a Vulnerability Privately

- **Do NOT disclose security vulnerabilities in public GitHub Issues, Pull Requests, or Discussions.**
- **Preferred — GitHub Private Vulnerability Reporting (where enabled):**
  1. Navigate to the affected repository's **Security** tab.
  2. Click **Advisories** → **Report a vulnerability** (enabled on `kaiwen-technologies/.github` and evaluated per public repository).
  3. Submit the report privately through the GitHub form.
- **Private Email Alternative:** If Private Vulnerability Reporting is not enabled on the affected repository or you cannot use the GitHub form, send a private report to **`security@kaiwen.com.tr`**.
- If a repository defines its own local `SECURITY.md` with repository-specific instructions, follow that repository's policy.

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

## 9. Documentation License

This document is licensed under **CC BY 4.0**; see [license-docs.md](https://github.com/kaiwen-technologies/.github/blob/main/license-docs.md) for scope and exclusions.
