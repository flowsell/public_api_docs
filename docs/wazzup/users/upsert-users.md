# Upsert users#

Creates or updates entries in your CRM's employee list, used to attribute sent messages to a specific
employee via `crmUserId` in [Send message](../sending/send-message.md).

## Request

```
POST https://dev.flowsell.me/wazzup/v3/users
```

The body is always a bare JSON array, even for a single employee. Calling this again with an existing
`id` updates that entry.

### Request parameters#

| **Parameter** |  **Type**  | **Mandatory** |                **Description**                |
|:-------------:|:----------:|:-------------:|:-------------------------------------------------:|
|     `id`      | **string** |      Yes      |                Your own employee id.                |
|    `name`     | **string** |      Yes      |     Display name. Capped at 150 characters.     |
|    `phone`    | **string** |       No      |                     Employee's phone.                     |

### Request body example#

```json
[
  {
    "id": "123",
    "name": "Ivan Petrov",
    "phone": "77001234567"
  }
]
```

```bash
curl -X POST https://dev.flowsell.me/wazzup/v3/users \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '[{"id":"123","name":"Ivan Petrov","phone":"77001234567"}]'
```

## Response

Success is `HTTP/1.1 200 OK` with no meaningful response body.

### Errors (`400`)#

Uses the same error envelope as [Send message](../sending/send-message.md):

|      **`error`**    |                                  **Meaning**                                  |
|:----------------------:|:----------------------------------------------------------------------------:|
| (validation failure)   | An entry is missing `id`/`name`, or `name` exceeds 150 characters. |
|   `BALANCE_IS_EMPTY`   |                    Your account has no active subscription.                    |
