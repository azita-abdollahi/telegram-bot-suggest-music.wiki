```markdown
# Commands

| Command                     | Description                                    |
|-----------------------------|------------------------------------------------|
| `suggest` or `/suggest`     | Suggest a random new song from a random singer |
| `/singers`                  | Show the current list of singers               |
| `/suggested_list`           | Show songs that have already been suggested    |
| `/add_singer Artist Name`   | Add a new singer to the list                   |
| `/reset_suggested`          | Clear the suggested-songs history              |
| `/start` or `/help`         | Show the help message                          |

### Notes

- Commands are case-insensitive.
- `/add_singer` rejects duplicates (case-insensitive).
- Suggestion history is capped at the last 300 entries to keep KV values small.