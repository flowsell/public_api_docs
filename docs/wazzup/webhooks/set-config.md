# Set webhook config#

Registers (or changes) the URL Flow delivers inbound messages, echoes, send errors, and delivery
statuses to.

## Request

```
PATCH https://dev.flowsell.me/wazzup/v3/webhooks
```

Before saving, Flow sends a validation request to `webhooksUri`:

```
POST <webhooksUri>
Content-Type: application/json

{"test":true}
```

Your endpoint must respond with a `2xx` status within 10 seconds, or the `PATCH` fails with a `400`
and nothing is saved. The body of your response to this validation request isn't checked.

```bash
curl -X PATCH https://dev.flowsell.me/wazzup/v3/webhooks \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"webhooksUri":"https://your-server.example.com/webhooks/flow","subscriptions":{"messagesAndStatuses":true,"contactsAndDealsCreation":false,"channelsUpdates":false,"templateStatus":false}}'
```

### Request parameters#

|         **Parameter**       |  **Type**  | **Mandatory** |                              **Description**                              |
|:------------------------------:|:----------:|:-------------:|:------------------------------------------------------------------------------:|
|          `webhooksUri`         | **string** |      Yes      |               URL events get delivered to. Must be an absolute `http(s)` URL.               |
|          `subscriptions`       |  **object**|      Yes      |                                        See below.                                        |
|    `messagesAndStatuses`       | **boolean**|      Yes      |               Set `true` to receive message/status events — this is the one flag that matters today.               |
|  `contactsAndDealsCreation`    | **boolean**|       No      |                          Accepted and stored, but has no effect yet.                          |
|        `channelsUpdates`       | **boolean**|       No      |                          Accepted and stored, but has no effect yet.                          |
|         `templateStatus`       | **boolean**|       No      |                          Accepted and stored, but has no effect yet.                          |

### Request body example#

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

## Response

On success, the response body is the **literal two-character text `OK`** — not JSON, not an empty
body. Parse it as plain text, not as a JSON document.

```
HTTP/1.1 200 OK
```

```
OK
```

### Errors (`400`)#

A validation failure (bad `webhooksUri`, or no `2xx` from the test POST above) returns a plain-text
error message, not the structured envelope other endpoints use:

```
HTTP/1.1 400 Bad Request
```

```
webhooksUri did not respond to the validation POST.
```

No active subscription uses the same structured error envelope as [Send message](../sending/send-message.md):

|     **`error`**    |                **Meaning**                |
|:---------------------:|:--------------------------------------------:|
|   `BALANCE_IS_EMPTY`  |   Your account has no active subscription.   |
