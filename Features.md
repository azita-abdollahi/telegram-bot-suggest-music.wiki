# Features

- **Random singer selection** — Picks from a list stored in Cloudflare KV.
- **Real track data** — Uses the free Deezer API (no API key required).
- **No repeats** — Tracks previously suggested songs and skips them.
- **Persistent storage** — Singers and suggestion history survive deploys (KV).
- **Simple commands** — Works with both `/suggest` and plain `suggest`.
- **Preview links** — Includes Deezer listen link + 30-second preview when available.
- **Easy management** — Add singers and reset history directly from Telegram.

### Default singers (first run)

The bot seeds a curated list of ~50 artists on first use (Lana Del Rey, Pink Floyd, Queen, Taylor Swift, etc.). You can fully customize it with `/add_singer` or by editing the KV key directly.