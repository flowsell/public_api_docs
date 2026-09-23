# Get webhook config#

Reads your currently registered webhook URL and subscriptions.

## Request

```
GET https://dev.flowsell.me/wazzup/v3/webhooks
```

No parameters. Requires `Authorization: Bearer <token>` — see [Authentication](../authentication.md).

```bash
curl https://dev.flowsell.me/wazzup/v3/webhooks \
  -H "Authorization: Bearer <token>"
```

## Response

### Response parameters#

|      **Parameter**        |  **Type**  |                                    **Description**                                    |
|:---------------------------:|:----------:|:------------------------------------------------------------------------------------:|
|        `webhooksUri`        | **string** |                    URL events are delivered to. Empty if nothing is saved yet.                    |
|        `subscriptions`      |  **object**|                                See below.                                |
|  `messagesAndStatuses`      | **boolean**|              The only subscription flag that currently controls delivery.              |
| `contactsAndDealsCreation`  | **boolean**|                       Accepted and stored, but has no effect yet.                       |
|      `channelsUpdates`      | **boolean**|                       Accepted and stored, but has no effect yet.                       |
|        `templateStatus`     | **boolean**|                       Accepted and stored, but has no effect yet.                       |

If nothing has been saved yet, this returns `200` with an empty `webhooksUri` and every subscription
flag `false` — not a `404`.

### Response body example#

```
HTTP/1.1 200 OK
```

```json
{
  "webhooksUri": "https://your-server.example.com/webhooks/flow",
  "subscriptions": {
    "messagesAndStatuses": true,
    "contactsAndDealsCreation": false,
    "channelsUpdates": false,
    "templateStatus": false
  }
}
```
