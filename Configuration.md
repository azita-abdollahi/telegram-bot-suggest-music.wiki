# Configuration

## Environment / Secrets

| Name | Type | Description |
|------|------|-------------|
| `BOT_TOKEN` | Secret | Telegram bot token from [@BotFather](https://t.me/BotFather) |
| `MUSIC_KV` | KV binding | Cloudflare KV namespace for singers & history |

Set the secret:

```bash
npx wrangler secret put BOT_TOKEN
```
## Customizing the default singers

Option A – Telegram

```text
/add_singer The Beatles
```

Option B – Cloudflare Dashboard

Workers & Pages → your worker → KV → MUSIC_KV → edit key singers (JSON array).

Option C – Wrangler
```bash
npx wrangler kv key put --binding=MUSIC_KV singers '["Artist 1","Artist 2"]'
```

## Changing history limit
In src/index.js look for:
```JavaScript
const trimmed = list.slice(-300)
```
Adjust 300 as needed (KV values have a 25 MiB limit, but smaller is better for performance).