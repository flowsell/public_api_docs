# Wazzup-compatible API

This section documents Flow's Wazzup-compatible API: a set of endpoints and a webhook payload format
that mirror Wazzup24's own public API contract. If your integration already talks to Wazzup24, you can
point it at Flow by changing only the base URL and access token — your existing request and response
handling should keep working unchanged.

- **Base URL:** `https://dev.flowsell.me/wazzup/v3`
- **Auth:** every request needs `Authorization: Bearer <token>` — see [Authentication](authentication.md)
- Endpoints that return a list always return a bare JSON array at the root, never wrapped in an object

## Endpoints

- ## Channels
    - [Get channels](channels/get-channels.md) - List your account's connected WhatsApp/WABA channels.
- ## Sending
    - [Send message](sending/send-message.md) - Send a text, media, or WABA template message.
    - [Error codes](sending/error-codes.md) - Machine-readable error codes returned by write endpoints.
- ## Templates
    - [Get WhatsApp templates](templates/get-templates.md) - List your account's WABA message templates.
- ## Webhooks
    - [Webhooks - overview](webhooks/index.md) - How Flow delivers events to your server.
    - [Get webhook config](webhooks/get-config.md) - Read your currently registered webhook URL and subscriptions.
    - [Set webhook config](webhooks/set-config.md) - Register the URL Flow delivers events to.
    - [Incoming webhook format](webhooks/incoming-format.md) - The payload shape delivered to your webhook URL.
- ## Users
    - [Get user](users/get-user.md) - Look up one synced CRM employee.
    - [Upsert users](users/upsert-users.md) - Create or update your CRM's employee list.
- [Chat iframe](iframe.md) - Get an embeddable, logged-in chat inbox URL.

## Restrictions

The same request-rate limits apply here as the rest of the API — see [Rate limiter](../api/rate-limiter.md).
