# Start conversation chain#

Starts a conversation chain for a contact: the chain's first step is sent as a template (which opens
the conversation), and later steps are delivered as the contact taps quick-reply buttons.

## Request

```
POST https://waba-api.flowsell.me/api/v1/wabaInstance{{idInstance}}/startConversationChain/{{apiTokenInstance}}
```

- `idInstance` - your WABA account's numeric id
- `apiTokenInstance` - the account's API token

### Request parameters#

|    **Parameter**   |     **Type**    | **Mandatory** |                                       **Description**                                       |
|:---------------------:|:------------------:|:-------------:|:-------------------------------------------------------------------------------------------------:|
|     `phoneNumber`     |     **string**     |      Yes      |                     Recipient phone number, digits only, with country code.                     |
|    `chatbotFlowId`    |       **int**      |      Yes      |             Id of the chain to start — see [Get conversation chains](get-chains.md).             |
|      `variables`      | **array\<string\>** |       No      | Values for the `{{1}}`, `{{2}}`, ... placeholders used across the chain's step messages, in order — the same values apply to every step. |

### Request body example#

```json
{
  "phoneNumber": "77001234567",
  "chatbotFlowId": 42,
  "variables": ["Ivan"]
}
```

```bash
curl -X POST "https://waba-api.flowsell.me/api/v1/wabaInstance12345/startConversationChain/your-token" \
  -H "Content-Type: application/json" \
  -d '{"phoneNumber":"77001234567","chatbotFlowId":42,"variables":["Ivan"]}'
```

## Response

### Response parameters#

| **Parameter** |  **Type**   |                              **Description**                              |
|:-------------:|:-----------:|:------------------------------------------------------------------------------:|
|   `started`   | **boolean** | `true` when the first message was delivered and a session was created. |
|   `message`   |  **string** |                             Human-readable outcome.                             |

```
HTTP/1.1 200 OK
```

```json
{
  "started": true,
  "message": "Conversation chain started."
}
```

### Errors#

See [Errors](../errors.md) for the full list. Endpoint-specific cases:

|  **Status**  |                                        **Meaning**                                        |
|:------------:|:--------------------------------------------------------------------------------------------:|
|     `400`    |                `phoneNumber` is missing, or `chatbotFlowId` isn't a positive number.                |
|     `404`    |                       `chatbotFlowId` doesn't match a chain on this account.                       |
|     `409`    |                        The chain has no steps, or its first-step template isn't APPROVED yet.                        |
