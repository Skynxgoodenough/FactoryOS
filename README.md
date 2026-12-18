# FactoryOS v4.2 - Android app via GitHub

## Build the APK
1. Create a new GitHub repo and upload EVERYTHING in this folder (including the hidden `.github` folder).
2. Open the repo's **Actions** tab. The build runs on every push (or: Build Android APK > Run workflow).
3. After about 5 minutes open the finished run and download **FactoryOS-debug-apk** from Artifacts.
4. Unzip it and install `app-debug.apk` on your Android phone (allow "install unknown apps").

## Updating the app
Edit `www/index.html`, commit, and push. A new APK is built automatically.

## Important
- Data is stored on the phone. Uninstalling the app or clearing its storage deletes it, so use
  Settings > Excel backup regularly. In the app, backup opens the share sheet so you can save it to Drive/Files.
- Keep all extra files (JS, CSS, images) inside `www/` and use relative paths.
- App name/ID: `capacitor.config.json`.
