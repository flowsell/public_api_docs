# Get user#

Looks up one previously synced employee by your own id.

## Request

```
GET https://dev.flowsell.me/wazzup/v3/users/{crmUserId}
```

- `crmUserId` - your own employee id, as previously sent via [Upsert users](upsert-users.md).

```bash
curl https://dev.flowsell.me/wazzup/v3/users/123 \
  -H "Authorization: Bearer <token>"
```

## Response

### Response parameters — success (`200`)#

| **Parameter** |  **Type**  |          **Description**          |
|:-------------:|:----------:|:-------------------------------------:|
|      `id`     | **string** |         Your own employee id.         |
|    `name`     | **string** |               Employee's display name.               |
|    `phone`    | **string** | Employee's phone, if one was saved. |

```
HTTP/1.1 200 OK
```

```json
{
  "id": "123",
  "name": "Ivan Petrov",
  "phone": "77001234567"
}
```

### Errors#

| **HTTP status** |                  **Meaning**                  |
|:----------------:|:------------------------------------------------:|
|       `404`      | No employee with this id has been synced yet. |
