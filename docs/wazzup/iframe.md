# Chat iframe#

Returns a one-time, logged-in URL to your account's chat inbox, meant to be embedded directly in your
own interface.

## Request

```
POST https://dev.flowsell.me/wazzup/v3/iframe
```

### Request parameters#

| **Parameter** |  **Type**  | **Mandatory** |                                     **Description**                                     |
|:-------------:|:----------:|:-------------:|:-------------------------------------------------------------------------------------------:|
|    `user`     |  **object**|       No      |                `{ id, name }` of the person viewing the widget. Accepted, but doesn't affect who is logged in.                |
|    `scope`    | **string** |       No      |                `"global"` or `"card"`. Accepted, but doesn't currently affect what the URL opens.                |
|   `filter`    | **array**  |       No      | `[{ chatType, chatId }]`, relevant when `scope` is `"card"`. Accepted, but doesn't currently affect what the URL opens. |
|  `activeChat` |  **object**|       No      |               `{ chatType, chatId }`. Accepted, but doesn't currently affect what the URL opens.               |

> The URL always opens your account's general chat inbox — it doesn't currently deep-link to a
> specific conversation, regardless of `scope`/`filter`/`activeChat`.

### Request body example#

```json
{
  "user": {
    "id": "123",
    "name": "Ivan Petrov"
  },
  "scope": "global"
}
```

```bash
curl -X POST https://dev.flowsell.me/wazzup/v3/iframe \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"user":{"id":"123","name":"Ivan Petrov"},"scope":"global"}'
```

## Response

### Response parameters — success (`200`)#

| **Parameter** |  **Type**  |                                 **Description**                                 |
|:-------------:|:----------:|:-----------------------------------------------------------------------------------:|
|     `url`     | **string** | One-time login URL. Embed directly, e.g. `<iframe src="url" allow="microphone *; clipboard-write *">`. |

```
HTTP/1.1 200 OK
```

```json
{
  "url": "https://chat.example.com/sso/one-time-token"
}
```

### Errors (`500`)#

| **Parameter** |  **Type**  |         **Description**         |
|:-------------:|:----------:|:-----------------------------------:|
|    `error`    | **string** | No chat inbox has been provisioned for your account yet. |
