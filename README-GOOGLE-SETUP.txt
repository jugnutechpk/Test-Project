JUGNU Mineral Water v16 - Google sign-in + Google Drive backup
================================================================

ONE-TIME SETUP (about 5 minutes, free)

1. Open https://console.cloud.google.com and create a project (e.g. "JUGNU Water").
2. APIs & Services > Library > enable "Google Drive API".
3. APIs & Services > OAuth consent screen:
   - User type: External
   - App name: JUGNU Mineral Water, add your support email
   - Scopes: openid, email, profile, ../auth/drive.file  (all are non-sensitive)
   - Click "Publish app" so any Gmail account can sign in
     (while in "Testing" only the test users you list can sign in).
4. APIs & Services > Credentials > Create credentials > OAuth client ID:
   - Application type: Web application
   - Authorized JavaScript origins:  https://jugnutechpk.github.io
     (origin only - no path, no trailing slash)
5. Copy the Client ID (ends with .apps.googleusercontent.com).
6. In index.html find this line and paste the Client ID:

     const GCID='YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com';

7. Upload all files to GitHub as usual. Open the app once online.

HOW IT WORKS
- First start: "Continue with Google" opens the Google account chooser (the Gmail
  accounts on the device). Choosing one signs in; a new Gmail is signed up automatically.
- The session is remembered, so the app still opens offline.
- Every change is copied to the signed-in user's Google Drive folder
  "JUGNU Water Backup": Jugnu-Water-Backup-latest.json plus one file per day
  (last 30 days kept). Settings > Backup shows the status and a "Backup to Drive now" button.
- The app can only see files it created itself (drive.file scope), never the rest of Drive.
- If Google asks to re-allow access (about every hour on a quiet device), tap anywhere
  once; the card in Settings shows a warning until then.
- Restore: Settings > Restore from Backup, pick the file downloaded from Drive.
