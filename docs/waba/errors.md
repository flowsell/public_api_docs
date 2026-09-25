# Errors

Every error response across this API uses the same shape:

| **Parameter** |  **Type**  |            **Description**            |
|:-------------:|:----------:|:-----------------------------------------:|
|     `code`    |   **int**  |         Same value as the HTTP status.         |
| `description` | **string** | Human-readable description of what went wrong. |

```json
{
  "code": 404,
  "description": "WABA account not found. Check your idInstance and apiTokenInstance."
}
```

A `500` is the one exception — it's a bare [ProblemDetails](https://www.rfc-editor.org/rfc/rfc7807)
object, not the shape above.

## Status codes

|  **Status**  |                                              **Meaning**                                              |                   **Where**                    |
|:------------:|:--------------------------------------------------------------------------------------------------------:|:-------------------------------------------------:|
|     `400`    |              Request validation failed (e.g. a required field was missing).              |         [Start conversation chain](chatbots/start-chain.md), [Set webhook config](webhooks/set-config.md)         |
|     `403`    |                    No active WABA Pro or WABA Premium subscription on the account.                    |                   Every endpoint                   |
|     `404`    | `idInstance`/`apiTokenInstance` don't match an account, or a referenced resource (template, chain) wasn't found. |                   Every endpoint                   |
|     `409`    |                 The requested action conflicts with the resource's current state.                 |         [Start conversation chain](chatbots/start-chain.md)         |
|     `429`    |                              The account's daily WABA send limit was reached.                              |         [Send message by template](sending/send-message.md)         |
|     `503`    |                                   The upstream WhatsApp API is unavailable.                                   | [Send message by template](sending/send-message.md), [Get templates](templates/get-templates.md) |
|     `500`    |                                            Unexpected server error.                                            |                   Every endpoint                   |

The `403`/`404` checks run before any endpoint-specific logic — an invalid or unsubscribed account
never reaches an endpoint's own validation.
