# Football Stats

A password-protected stats app for up to 3+ teams: rosters (CSV upload), schedule, live scoring, per-player game stats, season totals and leaders.

## Put it on GitHub Pages (about 5 minutes)

1. Sign in at github.com → **+** (top right) → **New repository**.
2. Name it, for example `football-stats`. Choose **Public** (free GitHub Pages needs a public repo; see Privacy below). Click **Create repository**.
3. On the new repo page click **uploading an existing file**, drag in `index.html`, `README.md` and `roster-template.csv`, then **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then **Save**.
5. Wait 1–2 minutes and refresh. Your site will be at `https://YOUR-USERNAME.github.io/football-stats/`.
6. Open it, name your program and 3 teams, and create your password.

To update the app later, upload a new `index.html` to the repo. Your data isn't affected.

## Privacy

- The repo only holds the app's code. **No rosters, names or stats are ever uploaded to GitHub.**
- All data is encrypted with your password (AES-256) on your device before it is saved or synced. Without the password nobody can read it, including GitHub.
- There's no password reset. If you forget it, erase the data on the device and import a backup you know the password for.
- The app locks itself after 20 minutes of no activity.

## Cloud sync (same data on every device)

Data is saved, encrypted with your app password, to the private repo `mikem-dotcom/football-stats-data` (file `data.json`).

**One-time setup:**
1. Create a GitHub token: profile picture → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
   - Repository access: **Only select repositories** → `football-stats-data`
   - Permissions → Repository permissions → **Contents: Read and write**
   - Copy the token (starts with `github_pat_`) and keep it in your password manager.
2. In the app on your main device: **Settings → Cloud sync** → paste the token → **Connect**.

**Each additional device (phone, laptop):** open the app → **Restore from cloud** → enter the repo, token, and app password.

How it works: every change syncs about 1.5 seconds later, and the app checks for newer data whenever you unlock it or switch back to it. If two devices both changed, the most recent save wins. The header shows ☁ Synced or ⚠ Not synced (tap it for details). If you're offline, changes stay on the device and sync when you're back online.

When the token expires, create a new one and reconnect in Settings.

## Manual backup

**Settings → Export backup** downloads an encrypted copy. **Import backup** restores it.

## Features

- **Dashboard:** each team's record, points for/against, last and next game, plus upcoming games and recent results across all teams.
- **Roster:** upload a CSV (Number, First, Last, Position, Grade; a single "Name" column also works). Re-uploading updates players by jersey number. Edit any player inline.
- **Games:** add games with date, time, opponent, home/away and location.
- **Live scoring:** pick the quarter and tap +6 / +1 / +2 / +3 for either side, with Undo. You can also type quarter scores directly. Set status to Final to count it in the record.
- **Copy score update:** one tap copies a text like `FINAL: Varsity 28, Tigers 14` with quarter scores, ready to text or post.
- **Play-by-play:** tap the play type, tap jersey numbers, enter yards, tap Log play. Score, player stats and season totals update instantly. Supports run, pass complete/incomplete, offensive fumble (lost or kept), INT thrown, 2-pt conversion, PAT (1 or 2 pts), field goal, tackles (multiple tacklers, for loss), sack, interception, fumble forced/recovered, pass defended, return TD and safety. Delete a play to reverse its stats and points.
- **Undo:** the ↶ Undo button next to Log play reverses the last play (stats, points, play counts).
- **Tackles:** one tackler = solo tackle; two or more = an assist for each (TFL split ½ each). Total = solo + assists.
- **Penalties:** log ours (optional flagged player) or theirs, with type and yards. Game shows penalty totals for both teams.
- **Play counts (minimum play rule):** set the Offense, Defense and Special teams lineups on the game page (save as team default to reuse). Every logged play counts for that unit plus anyone credited with a stat; use "+ Off/Def/ST play" for snaps with no stat. Set *Min plays per player* to highlight anyone short.
- **Player pages:** tap a name (or 📊 on the roster) for season totals, game-by-game stats, and plays per game.
- **Player stats:** filled in automatically from plays; type in the table to adjust.
- **Season stats:** totals, averages, leaders, and CSV export.
