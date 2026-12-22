# Security Policy

## Public endpoint

The official endpoint is `https://imergea.com/mcp/`.

The MCP server is public and read-only. It does not require an API key and does not create bookings, applications, referrals, orders or payments.

## Sensitive information

Do not send card details, passwords, API keys, confidential documents, passport data or third-party personal information through the MCP server or an LLM conversation.

For strategic assessments, use anonymous scenarios and omit financial figures unless needed. Use synthetic examples in public issues. Never include a private signing key, publisher token or `.env` file in this repository.

Human handoffs, consent and secure Stripe Checkout occur only on `imergea.com`.

## Reporting a vulnerability

Report suspected vulnerabilities privately to `info@imergea.com`. Do not include live credentials, personal data or confidential client documents in the initial report.
