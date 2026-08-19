# AI Support Ticket Triage with n8n

![n8n](https://img.shields.io/badge/n8n-Automation-EA4B71?logo=n8n&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-LLM-F55036)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Integration-34A853?logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-Automation-EA4335?logo=gmail&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Alerts-26A5E4?logo=telegram&logoColor=white)
![AI Automation](https://img.shields.io/badge/AI-Automation-blueviolet)

An AI-powered customer support automation workflow built in **n8n**.

The workflow receives support tickets through a webhook, analyzes them with an LLM, returns structured classification data, routes tickets by priority, stores results in Google Sheets, sends automated email responses, and alerts a support manager in Telegram for high-priority cases.

## Workflow Overview

![AI Support Ticket Triage n8n Workflow](assets/workflow-ai-overview.png)

## What this project does

- Receives customer support tickets via **Webhook**
- Uses a **Groq-hosted LLM** to analyze each request
- Produces structured fields:
  - `category`
  - `priority`
  - `sentiment`
  - `summary`
  - `suggestedResponse`
- Validates the AI response with **Structured Output Parser**
- Routes tickets with an n8n **Switch** node:
  - `high`
  - `medium`
  - `low`
- Stores tickets and AI analysis in **Google Sheets**
- Sends an automated response to the customer with **Gmail**
- Sends a **Telegram alert** for high-priority tickets

## Workflow architecture

```text
Support Ticket
      |
      v
   Webhook
      |
      v
Basic LLM Chain
   |        |
   |        +--> Structured Output Parser
   |
   +--> Groq Chat Model
      |
      v
    Switch
   /  |   \
  /   |    \
HIGH MEDIUM LOW
 |      |    |
 |      |    +--> Google Sheets --> Gmail
 |      +-------> Google Sheets --> Gmail
 |
 +--> Google Sheets
 +--> Gmail
 +--> Telegram Alert
```

## AI classification

The LLM is instructed to return actual analyzed values and follow a structured schema.

Example output:

```json
{
  "category": "Billing",
  "priority": "high",
  "sentiment": "negative",
  "summary": "Customer reports duplicate charges and requests an urgent refund.",
  "suggestedResponse": "Dear customer, we are investigating the duplicate charge and will help resolve the refund as soon as possible."
}
```

## Example webhook payload

```json
{
  "ticketId": "TCK-4001",
  "name": "Anna",
  "email": "anna@example.com",
  "message": "My account was accessed by someone else and I cannot log in anymore. Please help immediately.",
  "source": "website"
}
```

More examples are available in the [`examples/`](examples/) folder.

## Tech stack

- n8n
- Webhooks / JSON
- Groq API
- Qwen 3.6 27B
- Structured Output Parser
- Google Sheets
- Gmail
- Telegram

## Setup

1. Import `workflow.json` into n8n.
2. Configure your own credentials for:
   - Groq
   - Google Sheets
   - Gmail
   - Telegram
3. In the Google Sheets nodes, select your spreadsheet and worksheet.
4. In the Telegram node, replace `YOUR_TELEGRAM_CHAT_ID`.
5. Confirm the webhook path and activate the workflow.
6. Send a POST request using one of the sample payloads from `examples/`.

Suggested Google Sheets columns:

```text
Ticket ID
Name
Email
Message
Source
Category
Priority
Sentiment
Summary
Suggested Response
```

## Routing logic

| Priority | Google Sheets | Gmail response | Telegram alert |
|---|---:|---:|---:|
| High | Yes | Yes | Yes |
| Medium | Yes | Yes | No |
| Low | Yes | Yes | No |

## Skills demonstrated

This project demonstrates practical experience with:

- AI workflow orchestration
- LLM prompt design
- Structured AI output
- Conditional routing
- Webhooks and JSON payloads
- API credentials and OAuth integrations
- Multi-service automation
- AI-generated customer responses
- End-to-end workflow testing

## Security

This repository contains a **sanitized workflow export**.

API keys, OAuth credentials, Telegram chat IDs, Google Sheet IDs, and n8n instance identifiers are not included. Configure your own credentials after importing the workflow.

See [`SECURITY.md`](SECURITY.md) for details.

## Notes

The project is designed as a portfolio/demo automation. Before production use, additional safeguards should be added, such as input validation, retries, error handling, rate-limit handling, logging, and human approval rules for sensitive customer-support actions.
