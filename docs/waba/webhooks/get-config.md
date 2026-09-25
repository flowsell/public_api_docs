# Get webhook config#

Reads the webhook URL currently registered for this account.

## Request

```
GET https://waba-api.flowsell.me/api/v1/wabaInstance{{idInstance}}/getWebhookConfig/{{apiTokenInstance}}
```

- `idInstance` - your WABA account's numeric id
- `apiTokenInstance` - the account's API token

No other parameters.

```bash
curl "https://waba-api.flowsell.me/api/v1/wabaInstance12345/getWebhookConfig/your-token"
```

## Response

### Response parameters#

|          **Parameter**          |  **Type**   |                              **Description**                              |
|:----------------------------------:|:-----------:|:------------------------------------------------------------------------------:|
|            `webhookUrl`            |  **string** |      The saved webhook URL, or an empty string if nothing is saved yet.      |
| `messagesAndStatusesSubscribed` | **boolean** | Whether events are actually pushed to `webhookUrl`. |

If nothing has been saved yet, this returns `200` with an empty `webhookUrl` and
`messagesAndStatusesSubscribed: false` — not a `404`.

### Response body example#

```
HTTP/1.1 200 OK
```

```json
{
  "webhookUrl": "https://your-server.example.com/webhooks/waba",
  "messagesAndStatusesSubscribed": true
}
```

### Errors#

See [Errors](../errors.md) for the full list.
