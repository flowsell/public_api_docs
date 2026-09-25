# Incoming webhook format#

This is the payload Flow `POST`s to the URL you registered via
[Set webhook config](set-config.md).

It's **exactly the same payload format** used by the
[Wazzup-compatible API's webhooks](../../wazzup/webhooks/incoming-format.md) — both APIs share the
same delivery pipeline, so there's one wire format to document. See that page for the full field
reference and examples (root `messages[]`/`statuses[]` structure, message types, `contact`, `error`
shape, and so on).

## Quick reference

```json
{
  "messages": [
    {
      "messageId": "wamid.HBgLNzcwMDEyMzQ1NjcVAgARGBI",
      "dateTime": "2026-08-24T10:05:00.003Z",
      "channelId": "b3f1c9de-3a2e-4b7a-9c1a-6e2f9d4a1b20",
      "chatType": "whatsapp",
      "chatId": "77001234567",
      "type": "text",
      "isEcho": false,
      "contact": {
        "name": "Ivan"
      },
      "text": "Hello",
      "status": "inbound",
      "authorName": "Ivan"
    }
  ]
}
```

```json
{
  "statuses": [
    {
      "messageId": "wamid.HBgLNzcwMDEyMzQ1NjcVAgARGBI",
      "timestamp": "2026-08-24T10:08:00.000Z",
      "status": "delivered"
    }
  ]
}
```

The `messageId` in these events is the same value returned from
[Send message by template](../sending/send-message.md)'s `idMessage`.
