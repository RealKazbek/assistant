# Security Policy

## Supported versions

Security reports are accepted for the current default branch. Older commits and experimental branches may not receive fixes.

## Reporting a vulnerability

Please do not publish exploitable details in a public issue.

Use GitHub's **Report a vulnerability** feature in this repository's Security tab to submit a private report. Include:

- The affected component and a concise impact description.
- Reproduction steps or a proof of concept, with secrets and personal data removed.
- The affected commit or version.
- Any suggested mitigation, if known.

Do not send real Telegram bot tokens, DeepSeek API keys, owner IDs, private chat exports, SQLite databases, or unredacted logs in a public report.

## Sensitive data considerations

This application can process private Telegram conversations and store conversation history and lead-related information in a local SQLite database. A security report should identify any unauthorized access, unintended disclosure, authentication or authorization bypass, unsafe logging, or exposure of credentials.

When sharing diagnostic material, use synthetic examples and redact identifiers and message content.

## Response expectations

Reports will be reviewed as capacity allows. The maintainer may request additional details and will aim to coordinate remediation before public disclosure. No fixed response-time or service-level commitment is provided.
