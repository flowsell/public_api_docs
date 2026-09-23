# Error codes#

Machine-readable `error` codes returned by write endpoints, inside the `400` error envelope described
in [Send message](send-message.md). Switch on `error`, not on `description` — the description text may
change.

|            **Code**             |                                                **Meaning**                                                | **Where it can occur** |
|:---------------------------------:|:-------------------------------------------------------------------------------------------------------:|:-------------------------:|
|      `INVALID_MESSAGE_DATA`       |                            Malformed or missing required fields, or an unrecognized channel/chat shape.                            | Send message |
|       `CHANNEL_NOT_FOUND`        |                                       `channelId` doesn't match a channel on your account.                                       | Send message |
|         `WRONG_TRANSPORT`        |                              `chatType` doesn't match the channel's own transport.                              | Send message |
|    `REPEATED_CRM_MESSAGE_ID`     |                                  `crmMessageId` was already used for a previous send.                                  | Send message |
|        `BALANCE_IS_EMPTY`        | No active subscription/coverage for this channel — covers both an inactive subscription and an insufficient WABA wallet balance. | Send message, [Set webhook config](../webhooks/set-config.md), [Upsert users](../users/upsert-users.md) |
|       `TEMPLATE_REJECTED`        |                                     `templateId` doesn't resolve to an approved template.                                     | Send message |
| `MESSAGE_DOWNLOAD_CONTENT_ERROR` |                              `contentUri` (or a template's header media URL) couldn't be downloaded.                              | Send message |
|         `VALIDATION_ERROR`       |                                    Generic send failure not covered by a more specific code.                                    | Send message |
|      `DAILY_LIMIT_EXCEEDED`      |                                  The channel's daily WABA messaging-tier send limit was reached.                                  | Send message |
