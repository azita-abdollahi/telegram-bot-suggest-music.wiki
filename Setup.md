# Setup

## 1. Project creation

```bash
npm create cloudflare@latest music-suggest
# Select: Hello World example → Worker only → JavaScript → Yes (git) → No (deploy now)
cd music-suggest
npm install hono
```
## 2. Configure wrangler.toml
```toml
tomlname = "music-suggest-bot"
main = "src/index.js"
compatibility_date = "2024-09-23"

[[kv_namespaces]]
binding = "MUSIC_KV"
id = "your-kv-namespace-id"
# preview_id = "your-preview-kv-id"   
```
Create the namespace:
```bash
npx wrangler kv namespace create MUSIC_KV
Copy the returned ID into wrangler.toml.
```
## 3. Code

Replace src/index.js with the bot source.

## 4. Secrets & Deploy

```bash
npx wrangler secret put BOT_TOKEN   # paste token from @BotFather
npx wrangler deploy
```
## 5. Telegram Webhook

After deploy you receive a URL like https://music-suggest-bot.<subdomain>.workers.dev.
```bash
curl "https://api.telegram.org/bot<YOUR_BOT_TOKEN>/setWebhook?url=https://music-suggest-bot.<subdomain>.workers.dev"
```
Verify:
```bash
Bashcurl "https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getWebhookInfo"
```
The bot is now live. Send /start or /suggest in Telegram.