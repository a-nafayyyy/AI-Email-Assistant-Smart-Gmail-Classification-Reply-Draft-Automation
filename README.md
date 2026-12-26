# AI Email Assistant — Smart Gmail Classification & Reply Draft Automation

An n8n workflow that uses Google Gemini to classify incoming Gmail messages and prepare context-aware reply drafts for human review.

## Features
- Gmail inbox polling and manual test trigger
- Email normalization, filtering and duplicate prevention
- Gemini-based email classification, priority and confidence assessment
- Reply drafting based on approved business information
- Human-review routing for sensitive or low-confidence messages
- Gmail draft creation; **no automatic sending**
- Error alert draft workflow

## Setup
1. Import `workflow/ai-email-assistant.json` into n8n.
2. Reconnect your own Gmail OAuth2 credentials on Gmail nodes.
3. Reconnect your Google Gemini credentials on both model nodes.
4. Configure **Business Profile & Settings** with verified details and approved facts.
5. Set this workflow as its own Error Workflow.
6. Run the manual test trigger and inspect the result in Gmail Drafts.
7. Activate only after testing in your own environment.

See [Setup](docs/SETUP.md), [Architecture](docs/ARCHITECTURE.md), and [Security](docs/SECURITY.md).

**Safety:** This workflow creates drafts only. It does not automatically send emails. Review each draft before sending.

**Status:** Public-safe export prepared; live execution has not been verified in your n8n environment.
