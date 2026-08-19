# Security

This repository intentionally excludes private credentials and environment-specific identifiers.

## Removed or replaced

- Groq credential references
- Google Sheets credential references
- Gmail credential references
- Telegram credential references
- Telegram Chat ID
- Google Sheet document ID and URLs
- n8n workflow / instance identifiers
- webhook-generated IDs that are not required for the public template

## Before importing

After importing `workflow.json` into n8n, configure your own credentials and destination IDs.

Never commit:

- API keys
- OAuth client secrets
- access tokens
- refresh tokens
- private email credentials
- Telegram bot tokens
- private customer data
