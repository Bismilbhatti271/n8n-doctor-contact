# n8n – Doctor Contact Form Workflow

An [n8n](https://n8n.io) workflow that processes doctor contact form submissions.

## What it does

- Exposes a **Webhook** endpoint (`POST /doctor-contact`) to receive contact form data.
- Normalizes fields: full name, email, phone, subject, and message.
- Forwards the submission to **WhatsApp** and **Google Sheets**.

## How to Import

1. Open your n8n instance (self-hosted or [n8n Cloud](https://n8n.io)).
2. Go to **Workflows** → **Import from File**.
3. Select `workflow.json`.
4. Configure the WhatsApp and Google Sheets credentials and activate the workflow.

## Requirements

- n8n (v1.x or later)
- Google Sheets credentials
- WhatsApp Business API credentials
