# PNR Billing – Android app

Quotation and bill maker for PNR Duct Fabricators.
GitHub builds the APK for you. Nothing to install on a computer.

## Steps
1. Make a free account at github.com and tap **New repository**. Name it `pnr-billing`, keep it **Private**, tap **Create**.
2. Upload every file and folder from this project into the repository
   (**Add file > Upload files**). Keep the folder names exactly as they are:
   `www`, `assets`, `.github/workflows`, `package.json`, `capacitor.config.json`, `.gitignore`.
   If your phone will not upload the hidden `.github` folder, tap **Add file > Create new file**, type
   `.github/workflows/build-apk.yml` as the name and paste the contents of that file.
3. Tap **Commit changes**. This starts the build.
4. Open the **Actions** tab. Wait about 6 to 10 minutes for a green tick.
5. Open the **Releases** section (right side of the repository page). Download **app-debug.apk**.
6. Open the APK on the phone. Allow "Install unknown apps" if Android asks.

## Updating the app later
Replace `www/index.html` with the new version and commit. A new APK is built automatically.

## Notes
- Saved quotations and bills stay on the phone. Uninstalling the app or clearing its data deletes them.
- "Download PDF" opens the share sheet. Choose Save to device, WhatsApp, Drive and so on.
- This is a debug-signed APK for your own use. Play Store publishing needs a release key.
