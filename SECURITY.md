# Security Policy

## Scope

This policy covers the Nexo Analytics repository, including the JavaScript SDK, API services, dashboard, and deployment configuration.

## Reporting a vulnerability

Do not disclose exploitable vulnerability details in public issues, discussions, pull requests, or commits.

If GitHub **Private vulnerability reporting** is enabled for this repository, use the private reporting feature on the repository's **Security** tab. Otherwise, contact the repository maintainer privately through an established private channel before sharing technical details. Do not assume that a public issue is a private channel.

Include, when safe and relevant:
- affected component, version, or commit;
- impact and prerequisites;
- minimal reproduction steps using synthetic data;
- suggested mitigation, if known.

Do not include real analytics events, visitor identifiers, access tokens, customer data, production URLs containing secrets, or personal data.

## Security expectations

- Keep API keys, signing secrets, database credentials, and tokens out of source control and logs.
- Use synthetic data for tests and issue reports.
- Enforce authentication, authorization, validation, and rate limits on the server side.
- Apply least privilege to CI workflows and deployment credentials.
- Review dependency updates and security-sensitive changes before merging.
- If a secret is exposed, revoke or rotate it immediately; deleting it from a later commit does not make it safe.

## Response

No response time or remediation SLA is guaranteed. Coordinate disclosure privately with the maintainer and avoid public disclosure until the issue has been assessed and a fix or mitigation is available.
