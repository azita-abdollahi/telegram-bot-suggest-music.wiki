# How it Works

1. User sends `suggest` or `/suggest`.
2. Bot loads the singers list from KV (`singers` key). If missing, it seeds a default list.
3. Bot loads the list of already-suggested song keys from KV (`suggested` key).
4. It randomly picks a singer and queries Deezer:
   - `GET /search/artist?q={singer}&limit=5` → takes the first match
   - `GET /artist/{id}/top?limit=50` → top tracks
5. Filters out any track whose key (`artist - title` lowercased) is already in the suggested list.
6. Picks a random remaining track (up to 8 different singers tried).
7. Saves the new song key to KV and replies with:
   - Artist
   - Title
   - Album
   - Deezer link
   - 30-second preview (when available)

### Data stored in KV

| Key | Value | Notes |
|-----|-------|-------|
| `singers` | JSON array of strings | Artist names |
| `suggested` | JSON array of strings | `"artist - title"` keys (max ~300) |

No user data or chat history is stored.