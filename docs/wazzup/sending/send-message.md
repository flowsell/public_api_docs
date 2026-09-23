# Send message#

Sends a text, media, or WABA template message on a WhatsApp channel. One endpoint handles all three —
which fields you fill in decide which kind of message gets sent.

## Request

```
POST https://dev.flowsell.me/wazzup/v3/message
```

```bash
curl -X POST https://dev.flowsell.me/wazzup/v3/message \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"channelId":"b3f1c9de-3a2e-4b7a-9c1a-6e2f9d4a1b20","chatType":"whatsapp","chatId":"77001234567","text":"Hello!"}'
```

### Request parameters#

|     **Parameter**    |     **Type**     | **Mandatory** |                                                      **Description**                                                       |
|:---------------------:|:-----------------:|:-------------:|:----------------------------------------------------------------------------------------------------------------------------:|
|      `channelId`      |     **string**    |      Yes      |                                     The channel to send from — see [Get channels](../channels/get-channels.md).                                     |
|       `chatType`      |     **string**    |      Yes      |                                                Only `"whatsapp"` is currently supported.                                                |
|        `chatId`       |     **string**    |      Yes      |                                                     Recipient's phone number.                                                     |
|         `text`        |     **string**    |       No      |                                       Message text. Omit or leave empty for a pure media or template send.                                       |
|      `contentUri`     |     **string**    |       No      |                        Publicly accessible media URL for an image/file send. Mutually exclusive with `templateId`.                        |
|      `templateId`     |     **string**    |       No      |                                    An approved WABA template's id — see [Get WhatsApp templates](../templates/get-templates.md).                                    |
|    `templateValues`   | **array\<string\>** |       No      | Template variables, in template order. For a media-header template, the first value is the header media URL. |
|     `crmMessageId`    |     **string**    |       No      |                Your own idempotency key. Resending the same value returns `REPEATED_CRM_MESSAGE_ID` instead of sending a duplicate.               |
|       `crmUserId`     |     **string**    |       No      |                                          Your own sender/employee id — see [Users](../users/get-user.md).                                          |

> `templateId` and `templateValues` are used together, in place of `text`/`contentUri`, to send an
> approved WABA template.

> A `crmMessageId` is remembered for 24 hours. Resending the same value within that window returns
> `REPEATED_CRM_MESSAGE_ID` instead of sending a duplicate; resending it after the window sends a new
> message.

### Request body example — text message#

```json
{
    "channelId": "b3f1c9de-3a2e-4b7a-9c1a-6e2f9d4a1b20",
    "chatType": "whatsapp",
    "chatId": "77001234567",
    "text": "Hello! This is a reminder about your appointment.",
    "crmMessageId": "dt1a2b3c4d5e",
    "crmUserId": "123"
}
```

### Request body example — media message#

```json
{
    "channelId": "b3f1c9de-3a2e-4b7a-9c1a-6e2f9d4a1b20",
    "chatType": "whatsapp",
    "chatId": "77001234567",
    "contentUri": "https://example.com/files/photo.jpg",
    "crmMessageId": "dt5e6f7a8b9c",
    "crmUserId": "123"
}
```

### Request body example — WABA template#

```json
{
    "channelId": "f2a7e5c1-9b3d-4a6e-8f2c-1d5b7a3e9c40",
    "chatType": "whatsapp",
    "chatId": "77001234567",
    "templateId": "8f2c1d5b-7a3e-4c9d-9c40-f2a7e5c19b3d",
    "templateValues": [
        "https://example.com/files/header.jpg",
        "Ivan",
        "August 25, 3:00 PM"
    ],
    "crmUserId": "123"
}
```

## Response

### Response parameters — success (`201`)#

|  **Parameter** |  **Type**  |                       **Description**                       |
|:--------------:|:----------:|:--------------------------------------------------------------:|
|   `messageId`  | **string** | Provider-assigned id for the sent message. Use it to correlate echoes/errors/statuses delivered to your webhook. |
|    `chatId`    | **string** |                        Echoes the request's `chatId`.                        |

```
HTTP/1.1 201 Created
```

```json
{
    "messageId": "3EB0C767D097B7C7C030",
    "chatId": "77001234567"
}
```

### Response parameters — error (`400`)#

Every failure — including a duplicate `crmMessageId` — uses the same envelope:

|   **Parameter** |  **Type**  |                    **Description**                    |
|:----------------:|:----------:|:---------------------------------------------------------:|
|     `status`     |   **int**  |                        Always `400`.                        |
|   `requestId`    | **string** |             Opaque id for this request, for support.             |
|      `error`     | **string** | Machine-readable code — see [Error codes](error-codes.md). |
|  `description`   | **string** |                     Human-readable message.                     |
|       `data`     |  **object**|            Extra context (e.g. the offending value), or `null`.            |

```
HTTP/1.1 400 Bad Request
```

```json
{
    "status": 400,
    "requestId": "0HN7F2A8B9C1D:00000001",
    "error": "CHANNEL_NOT_FOUND",
    "description": "Channel is not active",
    "data": null
}
```
