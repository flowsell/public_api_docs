# Incoming webhook format#

This is the payload Flow `POST`s to the URL you registered via
[Set webhook config](set-config.md).

## Root structure

```json
{
  "messages": [],
  "statuses": []
}
```

`messages` and `statuses` are each independently optional — a single delivery today carries only one
populated array, but your handler should tolerate either or both being present.

## `messages[]`

One entry is an inbound message, an echo of a message sent manually from a connected device, or a send
error.

|  **Parameter** |  **Type**  |                                                       **Description**                                                       |
|:----------------:|:----------:|:--------------------------------------------------------------------------------------------------------------------------------:|
|    `messageId`   | **string** |                     Unique message id. Matches the `messageId` returned from [Send message](../sending/send-message.md) for an echo/status/error of your own send.                     |
|    `dateTime`    | **string** |                                                     ISO 8601 timestamp.                                                     |
|    `channelId`   | **string** |                        Matches a `channelId` from [Get channels](../channels/get-channels.md).                        |
|    `chatType`    | **string** |                                                Always `"whatsapp"` today.                                                |
|     `chatId`     | **string** |                                            Recipient/sender's phone number.                                            |
|       `type`     | **string** |                    `text`, `image`, `audio`, `document`, or `video`. Omitted for a bare error entry.                    |
|      `isEcho`    | **boolean**|            `true` when this entry echoes a message sent manually from the connected device, rather than via `POST /message`.            |
|     `contact`    |  **object**|                        `{ name, avatarUri }` of the other party. Omitted entirely when no display name is known. `avatarUri` isn't currently populated by Flow and won't appear in the object.                        |
|       `text`     | **string** |                                        Message text, or an empty string for pure media.                                        |
|   `contentUri`   | **string** |                                  Publicly accessible media URL — present only when `type` isn't `text`.                                  |
|      `status`    | **string** |              `inbound` for an incoming message, `error` for a send failure. Omitted for an echo of a manual send.              |
|    `authorName`  | **string** |                                                    Sender's display name.                                                    |
|      `error`     |  **object**|                                       `{ error, description }` — present only when `status` is `error`.                                       |

### Example — incoming text message#

```json
{
  "messages": [
    {
      "messageId": "3A641D1D383DA89DFF72C",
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

### Example — incoming media message#

```json
{
  "messages": [
    {
      "messageId": "3A641D1D383DA89DFF72D",
      "dateTime": "2026-08-24T10:06:00.000Z",
      "channelId": "b3f1c9de-3a2e-4b7a-9c1a-6e2f9d4a1b20",
      "chatType": "whatsapp",
      "chatId": "77001234567",
      "type": "image",
      "contact": {
        "name": "Ivan"
      },
      "text": "Caption for the image",
      "contentUri": "https://example.com/files/image.jpg",
      "status": "inbound"
    }
  ]
}
```

### Example — echo of a message sent manually from the connected device#

```json
{
  "messages": [
    {
      "messageId": "3A641D1D383DA89DFF72E",
      "dateTime": "2026-08-24T10:07:00.000Z",
      "channelId": "b3f1c9de-3a2e-4b7a-9c1a-6e2f9d4a1b20",
      "chatType": "whatsapp",
      "chatId": "77001234567",
      "type": "text",
      "isEcho": true,
      "contact": {
        "name": "Ivan"
      },
      "text": "Message sent from the connected phone",
      "authorName": "Front desk"
    }
  ]
}
```

### Example — send error#

```json
{
  "messages": [
    {
      "messageId": "3A641D1D383DA89DFF72F",
      "channelId": "b3f1c9de-3a2e-4b7a-9c1a-6e2f9d4a1b20",
      "chatType": "whatsapp",
      "chatId": "77001234567",
      "type": "text",
      "contact": {
        "name": "Ivan"
      },
      "text": "Original message text",
      "status": "error",
      "error": {
        "error": "RECIPIENT_UNAVAILABLE",
        "description": "Recipient is unavailable"
      }
    }
  ]
}
```

## `statuses[]`

One entry is a `sent` → `delivered` → `read` transition for a message you sent via
[Send message](../sending/send-message.md).

| **Parameter** |  **Type**  |                          **Description**                          |
|:-------------:|:----------:|:---------------------------------------------------------------------:|
|  `messageId`  | **string** | The `messageId` returned from [Send message](../sending/send-message.md). |
|  `timestamp`  | **string** |                          ISO 8601 timestamp.                          |
|    `status`   | **string** |             `sent`, `delivered`, or `read`. Ignore any other value.             |

### Example#

```json
{
  "statuses": [
    {
      "messageId": "3EB0C767D097B7C7C030",
      "timestamp": "2026-08-24T10:08:00.000Z",
      "status": "delivered"
    }
  ]
}
```
