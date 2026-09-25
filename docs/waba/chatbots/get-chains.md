# Get conversation chains#

Lists the conversation chains (multi-step chatbot flows) available on your account. Flow's cabinet
calls this feature **Chatbots** — a "conversation chain" here is the same thing as a chatbot flow
there.

## Request

```
GET https://waba-api.flowsell.me/api/v1/wabaInstance{{idInstance}}/getConversationChains/{{apiTokenInstance}}
```

- `idInstance` - your WABA account's numeric id
- `apiTokenInstance` - the account's API token

No other parameters.

```bash
curl "https://waba-api.flowsell.me/api/v1/wabaInstance12345/getConversationChains/your-token"
```

## Response

### Response parameters#

| **Parameter** |  **Type**  |                                                **Description**                                                |
|:-------------:|:----------:|:-------------------------------------------------------------------------------------------------------------:|
|      `id`     |   **int**  |                        Chain id — pass to [Start conversation chain](start-chain.md).                        |
|     `name`    | **string** |                                             Display name of the chain.                                             |
|  `stepCount`  |   **int**  |                                          Number of steps in the chain.                                          |
|    `status`   | **string** | Approval status of the chain's first-step template: `APPROVED`, `PENDING`, `REJECTED`, `FAILED`, `QUEUED`, or `NONE`. |

> A chain can only be started once `status` is `APPROVED`.

### Response body example#

```
HTTP/1.1 200 OK
```

```json
[
  {
    "id": 42,
    "name": "Appointment follow-up",
    "stepCount": 3,
    "status": "APPROVED"
  }
]
```

### Errors#

See [Errors](../errors.md) for the full list.
