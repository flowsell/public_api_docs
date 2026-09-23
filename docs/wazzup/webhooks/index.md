# Webhooks - overview#

Register a URL on your own server, and Flow delivers inbound messages, echoes of outbound sends, send
errors, and delivery statuses to it as they happen.

- [Get webhook config](get-config.md) - Read the URL and subscriptions you currently have registered.
- [Set webhook config](set-config.md) - Register or change the URL Flow delivers events to.
- [Incoming webhook format](incoming-format.md) - The payload shape delivered to your URL.

## How delivery works

- Flow sends a `POST` request with a JSON body to your registered URL for each event.
- Respond with any `2xx` status as quickly as possible — the body of your response isn't read.
- A slow or non-2xx response may be retried; make your handler idempotent using each message's
  `messageId` (see [Incoming webhook format](incoming-format.md)).

## Restrictions

The same request-rate limits apply to `wazzup/v3/*` calls as the rest of the API — see
[Rate limiter](../../api/rate-limiter.md). Delivery to your own webhook URL isn't rate-limited on
Flow's side, but your server should still respond quickly to avoid a backlog.
