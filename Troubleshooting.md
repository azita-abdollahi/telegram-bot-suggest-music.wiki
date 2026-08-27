# Troubleshooting

### Bot doesn't reply

Check webhook:
```bash
curl "https://api.telegram.org/bot<TOKEN>/getWebhookInfo"
```
URL must match your Worker and last_error_message should be empty.

Confirm the Worker is healthy:
```bash
curl https://your-worker.workers.dev
```
Should return Music Suggest Bot is running 🎵.

Verify BOT_TOKEN secret is set:
```bash
npx wrangler secret list
```

### "Could not find any new songs"

Most songs for the current singers have already been suggested → run /reset_suggested.

Singer name is misspelled or not found on Deezer → try /add_singer with the correct spelling or a more popular name.

Temporary Deezer API issue → try again later.

### Wrong artist returned

Deezer search can be fuzzy. Prefer exact/common spellings (e.g. "Lana Del Rey" instead of "Lana Del Ray").

### KV errors / empty lists

Ensure the MUSIC_KV binding ID in wrangler.toml is correct and the namespace exists.

### Logs
```bash
npx wrangler tail
```
Watch real-time Worker logs while using the bot.