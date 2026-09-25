# Get templates#

Lists the WABA templates available on your account, regardless of approval status.

## Request

```
GET https://waba-api.flowsell.me/api/v1/wabaInstance{{idInstance}}/getTemplates/{{apiTokenInstance}}
```

- `idInstance` - your WABA account's numeric id
- `apiTokenInstance` - the account's API token

No other parameters.

```bash
curl "https://waba-api.flowsell.me/api/v1/wabaInstance12345/getTemplates/your-token"
```

## Response

Only templates with `status` = `APPROVED` can be sent — filter client-side before showing them to
your users.

### Response parameters#

|  **Parameter**  |  **Type**  |                        **Description**                        |
|:------------------:|:----------:|:------------------------------------------------------------------:|
|    `templateId`    | **string** |         Unique id — pass as `templateId` when sending.         |
|        `name`       | **string** |                    Template name (element name).                    |
|       `status`      | **string** |     `PENDING`, `APPROVED`, `REJECTED`, `FAILED`, or `QUEUED`.     |
|      `category`     | **string** |          `MARKETING`, `UTILITY`, or `AUTHENTICATION`.          |
|    `languageCode`   | **string** |                        Template's language code.                        |
|    `templateType`   | **string** |          `TEXT`, `IMAGE`, `VIDEO`, or `DOCUMENT`.          |
|       `content`     | **string** | Body text — may contain `{{1}}`, `{{2}}`, ... placeholders. |
|       `header`      | **string** |         Header text, if the template has one.         |
|       `footer`      | **string** |         Footer text, if the template has one.         |

### Response body example#

```
HTTP/1.1 200 OK
```

```json
[
  {
    "templateId": "dd57a883-5e98-44f5-9379-f6179011a186",
    "name": "order_confirmation",
    "status": "APPROVED",
    "category": "UTILITY",
    "languageCode": "ru",
    "templateType": "TEXT",
    "content": "Hello {{1}}, your order {{2}} has been confirmed.",
    "header": null,
    "footer": null
  }
]
```

### Errors#

See [Errors](../errors.md) for the full list. This endpoint can also return `503` if the upstream
WhatsApp API is unavailable.
