# Get channels#

Lists your account's connected WhatsApp and WABA channels.

## Request

```
GET https://dev.flowsell.me/wazzup/v3/channels
```

No parameters. Requires `Authorization: Bearer <token>` — see [Authentication](../authentication.md).

```bash
curl https://dev.flowsell.me/wazzup/v3/channels \
  -H "Authorization: Bearer <token>"
```

## Response

### Response parameters#

The response is a bare JSON array — never wrapped in an object. An account with no connected channels
gets a `200` with an empty array, not an error.

|  **Parameter**  |  **Type**  |                                            **Description**                                            |
|:----------------:|:----------:|:-------------------------------------------------------------------------------------------------------:|
|   `channelId`    | **string** |            Stable channel id — use this value in `POST /message` and you'll see it in webhooks.            |
|   `transport`    | **string** |                                `whatsapp` for a classic channel, `wapi` for a WABA channel.                                |
|    `plainId`     | **string** |                                     Phone number or messenger id for this channel.                                     |
|     `state`      | **string** |                                     Channel state — see the table below.                                     |

### Channel states#

|      **State**      |                                    **Meaning**                                     |
|:--------------------:|:-----------------------------------------------------------------------------------:|
|       `active`       |                            Connected and ready to send/receive.                            |
|        `init`        |            Classic WhatsApp channel only — still connecting/pairing.            |
|    `unauthorized`    |         Classic WhatsApp channel only — the paired device session was lost.         |
|       `blocked`      |             Classic WhatsApp channel only — the number was blocked.             |
|   `notEnoughMoney`   | Channel is connected, but your account has no active subscription covering it. |
|      `disabled`      |                                  Not connected.                                  |

A channel only disappears from the list entirely when its state can't be determined at all (for
example, the underlying provider is temporarily unreachable) — never to hide a known inactive state.

### Response body example#

```
HTTP/1.1 200 OK
```

```json
[
  {
    "channelId": "b3f1c9de-3a2e-4b7a-9c1a-6e2f9d4a1b20",
    "transport": "whatsapp",
    "plainId": "77001234567",
    "state": "active"
  },
  {
    "channelId": "f2a7e5c1-9b3d-4a6e-8f2c-1d5b7a3e9c40",
    "transport": "wapi",
    "plainId": "77007654321",
    "state": "active"
  }
]
```
