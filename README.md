# x-tools

Console scripts for cleaning up an X account. Works in any X language.

| Script | Page | What it does |
| --- | --- | --- |
| `unlike.js` | `x.com/i/history/likes` | Removes your likes |
| `delete-posts.js` | `x.com/<you>/with_replies` | Deletes your posts and replies |

## Usage

1. Open the page from the table and reload it.
2. Open DevTools (F12), go to Console, paste the script and press Enter.
   Chrome may ask you to type `allow pasting` first.
3. Progress shows in the tab title. Keep the tab visible.
4. Reload the page to stop.

## Rate limits

The scripts pace themselves from X's responses. They run at full speed while
X reports plenty of actions left, and spread the last few until X's reset so
the limit is not hit. Otherwise they slow down after each `429` and speed back up while
things go well. If a limit is hit anyway, they pause until X's reset time
(or 1 to 15 minutes) and retry what failed.
