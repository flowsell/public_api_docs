# Send message by template#

Sends an approved WABA template message to a phone number. The sent message is automatically
duplicated to the account's linked Chatwoot inbox.

## Request

```
POST https://waba-api.flowsell.me/api/v1/wabaInstance{{idInstance}}/sendMessageByTemplate/{{apiTokenInstance}}
```

- `idInstance` - your WABA account's numeric id
- `apiTokenInstance` - the account's API token

### Request parameters#

|   **Parameter**  |     **Type**    | **Mandatory** |                                                     **Description**                                                     |
|:-------------------:|:------------------:|:-------------:|:---------------------------------------------------------------------------------------------------------------------------:|
|    `phoneNumber`    |     **string**     |      Yes      |                                           Recipient phone number, digits only, with country code.                                           |
|     `templateId`    |     **string**     |      Yes      |                     Id of an **APPROVED** template — see [Get templates](../templates/get-templates.md).                     |
|     `variables`     | **array\<string\>** |       No      |                         Values for the template's `{{1}}`, `{{2}}`, ... placeholders, in order.                         |
|      `mediaUrl`     |     **string**     |       No      | Publicly accessible file URL — required for templates with an IMAGE, VIDEO, or DOCUMENT header. |
|      `filename`     |     **string**     |       No      |         Display filename for a DOCUMENT-header template. If omitted, it's extracted from `mediaUrl`.         |

> The media type (image/video/document) is inferred from the template itself — you don't specify it.
> A text-only template ignores `mediaUrl` even if you send one.

> If the template has no placeholders, omit `variables` or send an empty array. Extra values beyond
> the number of placeholders are ignored.

### Request body example — text template#

```json
{
  "phoneNumber": "77001234567",
  "templateId": "dd57a883-5e98-44f5-9379-f6179011a186",
  "variables": ["Ivan", "Order #42"]
}
```

### Request body example — media-header template#

```json
{
  "phoneNumber": "77001234567",
  "templateId": "dd57a883-5e98-44f5-9379-f6179011a186",
  "variables": ["Ivan"],
  "mediaUrl": "https://example.com/invoice.pdf",
  "filename": "invoice_march_2026.pdf"
}
```

```bash
curl -X POST "https://waba-api.flowsell.me/api/v1/wabaInstance12345/sendMessageByTemplate/your-token" \
  -H "Content-Type: application/json" \
  -d '{"phoneNumber":"77001234567","templateId":"dd57a883-5e98-44f5-9379-f6179011a186","variables":["Ivan"]}'
```

## Response

### Response parameters#

| **Parameter** |  **Type**  |      **Description**      |
|:-------------:|:----------:|:-----------------------------:|
|  `idMessage`  | **string** | Id of the sent message. |

```
HTTP/1.1 200 OK
```

```json
{
  "idMessage": "wamid.HBgLNzcwMDEyMzQ1NjcVAgARGBI"
}
```

### Errors#

See [Errors](../errors.md) for the full list. Endpoint-specific cases:

|  **Status**  |                          **Meaning**                          |
|:------------:|:-------------------------------------------------------------:|
|     `404`    |        `templateId` doesn't exist, or isn't APPROVED.        |
|     `429`    | The account's daily WABA send limit was reached. |
|     `503`    |            The upstream WhatsApp API is unavailable.            |
