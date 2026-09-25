# WABA API

This section documents Flow's public API for WhatsApp Business API (WABA) accounts: sending approved
message templates, running multi-step chatbot flows, and registering a webhook for incoming events.

This is a **separate API from [API documents](../api/index.md) and [Wazzup-compatible API](../wazzup/index.md)** —
it has its own base URL, its own credentials, and only covers WABA accounts (not classic/ChatApi
WhatsApp channels).

- **Base URL:** `https://waba-api.flowsell.me`
- **Auth:** credentials are embedded in the URL path — see [Authentication](authentication.md)
- Requires an active **WABA Pro** or **WABA Premium** subscription on the account

## Endpoints

- ## Sending
    - [Send message by template](sending/send-message.md) - Send an approved WABA template to a phone number.
- ## Templates
    - [Get templates](templates/get-templates.md) - List the WABA templates available on your account.
- ## Chatbots
    - [Get conversation chains](chatbots/get-chains.md) - List the multi-step chatbot flows on your account.
    - [Start conversation chain](chatbots/start-chain.md) - Start a chatbot flow for a contact.
- ## Webhooks
    - [Webhooks - overview](webhooks/index.md) - How Flow delivers events to your server.
    - [Get webhook config](webhooks/get-config.md) - Read your currently registered webhook URL.
    - [Set webhook config](webhooks/set-config.md) - Register the URL Flow delivers events to.
    - [Incoming webhook format](webhooks/incoming-format.md) - The payload shape delivered to your webhook URL.
- [Errors](errors.md) - The common error response shape and status codes used across this API.
