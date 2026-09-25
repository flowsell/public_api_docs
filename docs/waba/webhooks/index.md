# Webhooks - overview#

Register a URL on your own server, and Flow delivers incoming messages, echoes of outbound sends, send
errors, and delivery statuses to it as they happen.

- [Get webhook config](get-config.md) - Read the URL you currently have registered.
- [Set webhook config](set-config.md) - Register or change the URL Flow delivers events to.
- [Incoming webhook format](incoming-format.md) - The payload shape delivered to your URL.

## How delivery works

- Flow sends a `POST` request with a JSON body to your registered URL for each event.
- Respond with any `2xx` status as quickly as possible — the body of your response isn't read.
- A slow or non-2xx response may be retried; make your handler idempotent using each message's
  `messageId` (see [Incoming webhook format](incoming-format.md)).

This webhook config is scoped to the WABA API specifically — it's independent of any webhook you've
registered through the [Wazzup-compatible API](../../wazzup/webhooks/index.md) for the same account.
Registering one doesn't affect the other, and you can have both configured at once.
