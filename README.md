# x-tools

Console scripts for cleaning up an X account.

| Script | Page | What it does |
| --- | --- | --- |
| `unlike.js` | `x.com/i/history/likes` | Removes your likes |
| `delete-posts.js` | `x.com/<you>/with_replies` | Deletes your posts and replies |

## Usage

1. Open the page from the table and reload it.
2. Open DevTools (F12), go to Console, paste the script and press Enter.
   Chrome may ask you to type `allow pasting` first.
3. Keep the tab visible. Reload the page to stop.

## Rate limits

Both scripts watch X's responses. On a `429` or when the remaining quota is
almost used up, they pause until X's reset time (or back off from 1 to 15
minutes if X doesn't send one), then retry what failed.

If you see repeated `rate limited` warnings, stop and try again a few hours later.
