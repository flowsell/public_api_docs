# Authentication

Every request to a `wazzup/v3/*` endpoint must carry a Bearer token identifying your account:

```
Authorization: Bearer <token>
```

```bash
curl https://dev.flowsell.me/wazzup/v3/channels \
  -H "Authorization: Bearer <token>"
```

There is no separate per-endpoint credential and no query-string token — the header above is the only
authentication mechanism this API uses.

## Getting a token

1. Log in to your Flow cabinet and go to **Account → Profile**
   (`https://cabinet.flowsell.me/account/profile`).
2. Find the **Partner Tokens** card.
3. If no token exists yet, click **Generate**.
4. Your token appears in a read-only field — click **Copy** to copy it.

This token is what you send as `Authorization: Bearer <token>` on every `wazzup/v3/*` request — it's
the same token used by the rest of Flow's partner API. It's a permanent credential tied to your
account, so treat it like a password and don't embed it in client-side code.

Once a token has been generated, the **Partner Tokens** card always shows it — there's no separate
"reveal" step and nothing to regenerate from this page. If you don't have cabinet access yourself, a
Flowsell administrator can generate one for your account instead.

## Errors

| **HTTP status** |                     **Meaning**                     |
|:---------------:|:----------------------------------------------------:|
|      `401`      | The `Authorization` header is missing, malformed, or the token doesn't match any account. |
