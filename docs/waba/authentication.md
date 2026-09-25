# Authentication

Unlike the [Wazzup-compatible API](../wazzup/authentication.md), this API doesn't use an
`Authorization` header. Your credentials are embedded directly in the URL path of every request:

```
POST https://waba-api.flowsell.me/api/v1/wabaInstance{{idInstance}}/sendMessageByTemplate/{{apiTokenInstance}}
```

- `idInstance` - your WABA account's numeric id
- `apiTokenInstance` - the account's API token

## Getting your credentials

1. Log in to your Flow cabinet and go to **Accounts → WABA** (`https://cabinet.flowsell.me/accounts/waba`).
2. On your account's card, click **API credentials**.
3. A modal shows `idInstance` and `apiTokenInstance` — click to copy either value.

To find a template id, go to **Accounts → WABA → Templates**
(`https://cabinet.flowsell.me/accounts/waba/templates`) — each template card shows its `id`. You can
also look templates up via [Get templates](templates/get-templates.md).

## Errors

Every request — regardless of endpoint — is checked before it reaches your target action:

| **HTTP status** |                                      **Meaning**                                       |
|:----------------:|:----------------------------------------------------------------------------------------:|
|       `404`      |                 No WABA account matches this `idInstance`/`apiTokenInstance` pair.                 |
|       `403`      | The account has no active WABA Pro or WABA Premium subscription. |

See [Errors](errors.md) for the full response shape and the status codes individual endpoints can
also return.
