# Set webhook config#

Registers or updates the URL Flow delivers incoming messages, echoes, send errors, and delivery
statuses to.

## Request

```
POST https://waba-api.flowsell.me/api/v1/wabaInstance{{idInstance}}/saveWebhookConfig/{{apiTokenInstance}}
```

- `idInstance` - your WABA account's numeric id
- `apiTokenInstance` - the account's API token

Before saving, Flow sends a validation request to `webhookUrl`:

```
POST <webhookUrl>
Content-Type: application/json

{"test":true}
```

Your endpoint must respond with a `2xx` status within 10 seconds, or the save fails with a `400` and
nothing is saved. The body of your response to this validation request isn't checked.

### Request parameters#

|            **Parameter**            |  **Type**   | **Mandatory** |                             **Description**                             |
|:--------------------------------------:|:-----------:|:-------------:|:-----------------------------------------------------------------------------:|
|              `webhookUrl`             |  **string** |      Yes      | URL events get delivered to. Must be an absolute `http(s)` URL. |
| `messagesAndStatusesSubscribed` | **boolean** |      Yes      |     Set `true` to actually receive events at `webhookUrl`.     |

### Request body example#

```json
{
  "webhookUrl": "https://your-server.example.com/webhooks/waba",
  "messagesAndStatusesSubscribed": true
}
```

```bash
curl -X POST "https://waba-api.flowsell.me/api/v1/wabaInstance12345/saveWebhookConfig/your-token" \
  -H "Content-Type: application/json" \
  -d '{"webhookUrl":"https://your-server.example.com/webhooks/waba","messagesAndStatusesSubscribed":true}'
```

## Response

The response echoes the saved config:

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

See [Errors](../errors.md) for the full list. Endpoint-specific cases:

|  **Status**  |                                       **Meaning**                                       |
|:------------:|:------------------------------------------------------------------------------------------:|
|     `400`    | `webhookUrl` is malformed, or didn't respond with a `2xx` to the validation POST above. |
