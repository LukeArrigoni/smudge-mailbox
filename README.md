# Smudge mailboxes

Each Smudge bookmark reads its own inbox file once a day:

```
https://raw.githubusercontent.com/LukeArrigoni/smudge-mailbox/main/<name>/inbox.txt
```

| Folder | Bookmark |
|---|---|
| `jenny/` | Jenny's Smudge |

## Add a bookmark

1. Copy `jenny/` to a new folder named for the person, for example `alex/`.
2. In `firmware/firmware.ino` in the `smudge` repository, set `FRIEND_NAME` and `MAILBOX_NAME`, then flash that bookmark.

## Send a message

Edit the person's `inbox.txt` on GitHub and commit. Each Smudge picks it up at its next daily check.

This repository is public, so anyone with the link can read the messages. Don't put anything private in an inbox.
