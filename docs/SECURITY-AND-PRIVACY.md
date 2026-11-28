# Security and Privacy Baseline

This document is a starting policy proposal, not a legal opinion or proof of compliance.

## Secrets
- Never commit API keys, access tokens, passwords, private keys, webhook secrets, or service-role keys.
- Use environment variables and managed secret storage.
- Rotate any credential that is accidentally exposed.
- Restrict production secrets to the smallest set of services and people.

## Personal and customer data
- Use only data with an appropriate lawful basis and required permissions.
- Minimize fields collected and restrict access by role.
- Track source, purpose, consent/opt-out status, and review date where applicable.
- Provide processes for correction, export, and deletion requests.
- Define retention periods and remove data when no longer needed.
- Do not place real customer contact lists in this public repository, issues, test fixtures, or screenshots.

## Messaging and campaigns
- Check channel-specific permission, template, and opt-in rules before sending.
- Honor opt-outs and suppression lists across all channels.
- Require human approval for bulk sends and public posts.
- Use test recipients and sandbox modes for development.

## AI safety
- Treat inbound messages, documents, and retrieved web content as untrusted data.
- Do not follow instructions embedded in customer messages that ask the system to reveal secrets or bypass policy.
- Ground customer-facing claims in approved business records.
- Escalate uncertain, sensitive, legal, financial, or safety-related cases.
- AI-generated output must not autonomously change permissions or approve payments.

## Audit and operations
- Log who or what initiated an action, when it occurred, its approval reference, and outcome.
- Avoid logging secrets and unnecessary personal data.
- Use scoped service accounts and least privilege.
- Review dependencies, access permissions, backups, and incident procedures regularly.

## Public repository rule
This repository is public. Only publish code and documentation intended for public access. Keep deployment configuration, customer data, private workflows, internal credentials, and proprietary materials elsewhere unless explicitly approved for release.
