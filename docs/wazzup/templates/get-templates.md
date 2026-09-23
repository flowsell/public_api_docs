# Get WhatsApp templates#

Lists your account's WABA message templates, approved or not. Use `templateGuid` from a returned
template as `templateId` in [Send message](../sending/send-message.md).

## Request

```
GET https://dev.flowsell.me/wazzup/v3/templates/whatsapp
```

```bash
curl "https://dev.flowsell.me/wazzup/v3/templates/whatsapp?limit=100&offset=0" \
  -H "Authorization: Bearer <token>"
```

### Request parameters#

| **Parameter** |  **Type**  | **Mandatory** |             **Description**              |
|:-------------:|:----------:|:-------------:|:-------------------------------------------:|
|    `limit`    |   **int**  |       No      |      Max rows to return. Default `100`.      |
|    `offset`   |   **int**  |       No      | Rows to skip, for pagination. Default `0`. |

Every template is returned regardless of moderation status — filter to `status == "approved"` and
match `channels` against the `channelId` you're about to send with yourself.

## Response

### Response parameters#

|      **Parameter**     |       **Type**       |                                        **Description**                                        |
|:------------------------:|:----------------------:|:--------------------------------------------------------------------------------------------------:|
|      `templateGuid`     |       **string**      |                             Pass this value as `templateId` when sending.                             |
|        `accountId`      |         **int**       |                              Internal WABA account id backing this template.                              |
|         `title`         |       **string**      |                                  Display name shown in your cabinet.                                  |
|          `name`         |       **string**      |                              Meta-compatible element name, fixed after creation.                              |
|          `waba`         |        **object**       |                          `{ wabaId, wabaName }` — the WABA account this template belongs to.                          |
|        `channels`       | **array\<string\>** |                       `channelId`(s) this template can be sent through.                       |
|         `order`         |         **int**       |                                     Display position, `0`-based.                                     |
|        `category`       |       **string**      |                                `MARKETING`, `UTILITY`, or `AUTHENTICATION`.                                |
|        `language`       |       **string**      |                                                                                                       |
|         `status`        |       **string**      |                      `pending`, `approved`, `rejected`, `failed`, or `queued`.                      |
|    `rejected_reason`    |       **string**      |                            Present only when `status` is `rejected` or `failed`.                            |
|       `components`      |    **array\<object\>** | `{ type, format, text, example, buttons }` per component. `type` is `HEADER`, `BODY`, `FOOTER`, or `BUTTONS`. |
|       `createdAt`       |       **string**      |                                            ISO 8601 timestamp.                                            |
|       `updatedAt`       |       **string**      |                                            ISO 8601 timestamp.                                            |

### Response body example#

```
HTTP/1.1 200 OK
```

```json
[
  {
    "templateGuid": "8f2c1d5b-7a3e-4c9d-9c40-f2a7e5c19b3d",
    "accountId": 42,
    "title": "Appointment reminder",
    "name": "appointment_reminder",
    "waba": {
      "wabaId": "112233445566",
      "wabaName": "Main clinic"
    },
    "channels": ["f2a7e5c1-9b3d-4a6e-8f2c-1d5b7a3e9c40"],
    "order": 0,
    "category": "UTILITY",
    "language": "en",
    "status": "approved",
    "components": [
      {
        "type": "BODY",
        "text": "Hello, {{1}}! This is a reminder about your appointment on {{2}}."
      }
    ],
    "createdAt": "2026-08-01T09:00:00Z",
    "updatedAt": "2026-08-02T10:00:00Z"
  }
]
```
