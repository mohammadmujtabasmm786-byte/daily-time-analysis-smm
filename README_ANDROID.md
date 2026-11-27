# DAILY TIME ANALYSIS. ~ SMM — Android setup

## What this version provides
- Installable mobile PWA; phone-first interface in Islamic green and white.
- IndexedDB phone storage; routine and tracker records remain available offline after first load.
- Google Sheets API OAuth connection and timestamp-based basic two-way snapshot sync with a `SMM_Data` tab.
- Daily tasks, editable routine, Hifz minutes (240-minute goal), Salah tracker, habits, English journal, reading log, monthly goals, skills roadmap and JSON backup/restore.

## Important limitations
- This is a PWA, not an APK. No Node server runs on your phone.
- Sync stores the full app snapshot in one cell in `SMM_Data`. When syncing, the app compares timestamps and uses the newer whole snapshot (last-write-wins). This is not field-by-field merging. Avoid editing the JSON cell manually and avoid editing on two devices at once; the newest snapshot can replace the older one.
- Sync is manual. Reconnect/sign in when the Google access token expires.
- PWA notifications are best-effort and are not guaranteed to ring at exact times with the app closed. Use Android Clock / Google Calendar recurring alarms for important timings.
- Keep the Google Sheet private. Never publish OAuth client secrets or private keys.

## 1. Publish from your Android phone using GitHub Pages
1. Open Chrome, sign in to GitHub, create a public repository named `daily-time-analysis-smm`.
2. Extract this ZIP using the Android Files app. In GitHub Chrome, enable Desktop site and upload the project files and folders into the repository root (do not upload only the ZIP).
3. GitHub repository → Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
4. Wait for publication. Open `https://YOUR-USERNAME.github.io/daily-time-analysis-smm/` in Chrome.
5. Open once while online. Chrome menu ⋮ → Install app / Add to Home screen.

## 2. Create your private Google Sheet
1. In Google Drive, create a blank spreadsheet named `DAILY TIME ANALYSIS SMM`.
2. Copy the spreadsheet ID from its URL (between `/d/` and `/edit`). Keep the sheet private.

## 3. Enable Google Sheets API and create OAuth client
1. Visit https://console.cloud.google.com/ in Chrome and create a project.
2. APIs & Services → Library → Google Sheets API → Enable.
3. Configure Google Auth Platform / OAuth consent screen. For a personal test app, select External if prompted and add your own Google account as a test user.
4. Create OAuth Client ID → Web application.
5. Add your GitHub Pages origin to Authorised JavaScript origins, e.g. `https://YOUR-USERNAME.github.io` (no path, no trailing slash).
6. Copy the Client ID. This app uses the browser OAuth token flow; do not add a client secret to the app.

## 4. Connect from the installed app
1. Open DAILY TIME ANALYSIS. ~ SMM → Settings.
2. Paste OAuth Web Client ID and Spreadsheet ID → Save settings.
3. Tap Connect Sheets, sign in with the Google account that can edit the sheet, and approve Sheets access.
4. Tap Sync now whenever you want to upload the latest phone snapshot.

## 5. Everyday use
- Today: add tasks and write a reflection.
- Routine: edit times; keep actual local Salah times, travel, meals and rest in mind.
- Trackers: enter Hifz minutes; target 240 minutes total including Madrasa and 45 minutes home revision; track Salah, habits, English and reading.
- Goals: add monthly goals and update skill progress.
- Settings: export a JSON backup regularly. Import it if changing phone or restoring data.

## 6. Offline and reminders
- Open the app online at least once after installing so the app shell can be cached.
- Phone data is stored locally and can be entered offline. Sync after internet returns.
- Allow Chrome/app notifications in Android settings, but use Clock or Calendar recurring alarms for reliable reminders while the app is closed.

## Troubleshooting
- Install missing: use Chrome, not an in-app browser; open the HTTPS Pages URL and refresh.
- Origin error: OAuth JavaScript origin must match `https://YOUR-USERNAME.github.io` exactly.
- Access denied: add your Google account as a test user on OAuth consent screen; confirm Sheets API enabled.
- Sync error: verify spreadsheet ID and that the signed-in account has edit permission.
