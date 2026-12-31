# The Marshall Tournament

Team vs team scoreboard. One file, no build step: `index.html`.

## Games

| Order | Game | Points |
|---|---|---|
| 1 | Kubb | 2 |
| 2 | Cornhole | 2 |
| 3 | Pickleball | 2 |
| 4 | Spikeball | 2 |
| 5 | Wavelength | 2 |
| 6 | Mind game (two-thirds of the average) | 2 |
| 7 | Capture the flag | 7 |

Change team names, points and games on the page under "Teams, points and games".
Add `#board` to the address for the big-screen scoreboard.

## Make scores live across phones

GitHub Pages can't store scores, so until this is done each device keeps its own.

1. Create a project at https://console.firebase.google.com and add a **Realtime Database**.
2. Paste its URL into `FIREBASE_URL` in `index.html`.
3. Set the database rules:

```json
{ "rules": { "marshall": { ".read": true, ".write": true } } }
```

Anyone who has the site can then change scores. Turn `.write` to `false` when the day is over.
