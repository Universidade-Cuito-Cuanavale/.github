# Security Policy

## 1. Purpose

The Cuito Cuanavale University (UCC) GitHub organization is committed to maintaining the security and integrity of its open-source repositories and collaborative software projects.

This policy explains how to report security vulnerabilities, how reports are handled, and what is expected of individuals conducting security research involving UCC GitHub repositories.

This policy applies to repositories maintained under the UCC GitHub organization. Individual repositories may publish additional security requirements.

## 2. Supported Projects

Security support depends on the maintenance status of each repository.

A repository should identify whether it is actively maintained and, where appropriate, specify supported versions.

The presence of a repository under the UCC GitHub organization does not guarantee ongoing maintenance, security updates, or technical support.

## 3. Reporting a Vulnerability

**Do not report security vulnerabilities through public GitHub Issues, Discussions, or Pull Requests.**

Where GitHub Private Vulnerability Reporting is enabled for the affected repository, use that feature to submit a confidential report.

If private vulnerability reporting is unavailable, contact the relevant repository maintainer or an authorized organization administrator through an available private communication channel.

Do not publicly disclose vulnerability details, exploit code, credentials, or sensitive technical information before coordinating with the maintainers.

## 4. Information to Include

A useful security report should include, where possible:

- The affected repository and project name.
- The affected version, release, branch, or commit.
- A description of the vulnerability and its potential impact.
- Steps to reproduce the issue.
- Proof-of-concept material, if it can be provided safely.
- Any relevant logs or technical details, with secrets and personal information removed.
- A secure method for maintainers to contact the reporter.

Please provide enough information to help maintainers understand and assess the issue.

## 5. Credentials and Sensitive Information

Never commit passwords, API keys, access tokens, private keys, certificates, or other sensitive credentials to a repository.

If credentials are exposed:

1. Immediately revoke or rotate the affected credentials.
2. Notify the relevant repository maintainer or organization administrator through a private channel.
3. Identify potentially affected systems and services.
4. Remove exposed secrets from the repository where appropriate.
5. Review relevant access logs and take additional containment measures if necessary.

Removing a secret from Git history does not invalidate the exposed credential. Revocation or rotation remains necessary.

Repositories should use available security features, such as secret scanning and push protection, where supported.

## 6. Responsible Security Research

Security testing must be authorized and conducted in good faith.

Researchers should:

- Test only systems and resources they are authorized to assess.
- Avoid accessing, modifying, or disclosing other people's data.
- Avoid service disruption, destructive testing, and denial-of-service activities.
- Avoid persistence, privilege escalation beyond what is necessary to demonstrate an issue, and unauthorized lateral movement.
- Avoid social engineering or attacks against university personnel and third parties.
- Stop testing if sensitive information or unauthorized access is encountered.
- Report findings privately and provide reasonable details for verification.

The UCC GitHub organization does not grant permission to test university infrastructure, third-party services, or systems outside the scope of an explicitly authorized assessment.

## 7. Coordinated Vulnerability Disclosure

UCC repository maintainers aim to handle vulnerability reports responsibly and coordinate with reporters before public disclosure.

The process may include:

1. Acknowledging receipt of the report where possible.
2. Reviewing and validating the reported issue.
3. Assessing its potential impact and severity.
4. Developing and testing an appropriate mitigation or fix.
5. Coordinating disclosure and security advisories when appropriate.

Disclosure timing will depend on the nature and severity of the issue, the availability of a fix, and the circumstances of coordination.

No fixed response or remediation timeframe is guaranteed.

## 8. Security Updates

When appropriate, maintainers may:

- Release security patches or updated versions.
- Publish security advisories.
- Document affected and fixed versions.
- Recommend temporary mitigations.
- Notify affected users through available project communication channels.

The availability of security updates depends on project maintenance status and available resources.

## 9. Recognition and Rewards

Security researchers may be acknowledged for responsibly reported vulnerabilities, subject to their consent and applicable project practices.

The UCC GitHub organization does not currently promise monetary rewards, bug bounties, or other compensation for vulnerability reports.

## 10. Privacy and Confidentiality

Security reports should contain only the information necessary to investigate the reported issue.

Reporters should not include unnecessary personal information, private user data, passwords, or unrelated confidential material.

Maintainers should handle vulnerability reports responsibly and limit access to information to individuals involved in investigation and remediation.

## 11. Relationship with Institutional Policies

This policy governs security reporting and coordination for repositories within the UCC GitHub organization.

It does not replace applicable university policies, institutional incident response procedures, contractual obligations, or applicable laws and regulations.

This document does not independently authorize security testing of university systems or establish a formal institutional incident response service.

## 12. Disclaimer

The UCC GitHub organization makes reasonable efforts to encourage responsible security practices. However, it does not guarantee that every repository is free from vulnerabilities or that every report can be resolved.

Security reports are handled according to project scope, available resources, and applicable requirements.
