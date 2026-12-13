# x-tools

Console scripts for cleaning up an X account. Works in any X language.

| Script | Page | What it does |
| --- | --- | --- |
| [`unlike.js`](https://raw.githubusercontent.com/dumbovita/x-tools/main/unlike.js) | `x.com/i/history/likes` | Removes your likes |
| [`delete-posts.js`](https://raw.githubusercontent.com/dumbovita/x-tools/main/delete-posts.js) | `x.com/<you>/with_replies` | Deletes your posts and replies |
| [`unbookmark.js`](https://raw.githubusercontent.com/dumbovita/x-tools/main/unbookmark.js) | `x.com/i/bookmarks` | Removes your bookmarks |

Click a script name to open it raw, then copy it.

## Usage

1. Open the page from the table and reload it.
2. Open DevTools (F12), go to Console, paste the script and press Enter.
   Chrome may ask you to type `allow pasting` first.
3. Progress shows in the tab title. Keep the tab visible.
4. Reload the page to stop.

## Rate limits

The scripts do one action at a time and wait for X's answer before the next.
X often reports a limit as a normal response with an error inside, not a
`429`; both are caught. On a limit they pause until X's reset time (or 1 to 15
minutes), show `paused until ...` in the tab title, and retry what failed.
