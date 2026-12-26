# Setup Guide

## Prerequisites
- A working n8n instance
- Gmail OAuth2 credentials
- Google Gemini API credentials

## Import and configure
1. Import `workflow/ai-email-assistant.json` into n8n.
2. Open each Gmail node and select your Gmail OAuth2 credential.
3. Open both Gemini model nodes and select your Google Gemini credential.
4. In **Business Profile & Settings**, replace placeholders with your own verified details, approved facts, services, policies, signature and email address.
5. Configure this workflow as its own Error Workflow in Workflow Settings.
6. Run **Manual Trigger - Test Mode** and inspect the result in Gmail Drafts.
7. Once validated, enable the Gmail trigger.

The workflow creates drafts only; it does not automatically send emails.
