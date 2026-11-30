# HandsOff for macOS

Download the **universal beta installer** for Apple silicon and Intel Macs:

[Download HandsOff-macos-universal.dmg](https://github.com/knietoagomez-blip/handsoff-releases/releases/download/beta/HandsOff-macos-universal.dmg)

## Install

1. Open the downloaded disk image.
2. Drag **HandsOff** into **Applications**.
3. Open it. On first launch it prepares its private Python and browser runtime; this needs an internet connection and can take a few minutes.
4. If macOS blocks the app, open **System Settings → Privacy & Security**, scroll to **Security**, click **Open Anyway** next to HandsOff, then confirm. If that button is not shown, Control-click HandsOff in Applications and choose **Open**.

Create your first profile in the dashboard. Profiles, resumes, tracker files and credentials are stored under `~/Library/Application Support/HandsOff/data`, outside the app bundle. The app checks for updated beta source when it opens.

This is an unsigned beta, so macOS may show the unidentified developer warning. A future signed and notarized release can remove that step. No paid Apple Developer membership is required for this beta. Downloading and installing the app is free; optional third-party job-search or AI services may have their own costs.

## Used HandsOff before from Terminal? Move your old data into the app

If you used to start HandsOff from a folder (for example `~/Desktop/autoapply` with `start.command`), the new app won't see that data at first. The app keeps its data in `~/Library/Application Support/HandsOff/data`; the old version kept it in the folder itself. Nothing is lost.

**The easy way:** quit the old Terminal version first (close its Terminal window), then open the HandsOff app and use the **Import old HandsOff data** card on the Welcome or Overview screen. It copies the profiles you pick and leaves the old folder untouched. If your old folder isn't found, you can scan another folder from that card.

### If the card doesn't show up or the import doesn't work

Use these manual steps instead. They take about five minutes.

**Open Terminal** (Cmd + Space, type `Terminal`, press Enter) and do every step in that **same window**. Paste each block, press Enter, and wait for it to finish.

1. **Quit HandsOff** (HandsOff menu > Quit, or Cmd + Q). Then stop the old version if it's still running:
   ```
   lsof -nP -iTCP:8765 -iTCP:8766 -sTCP:LISTEN
   ```
   If that prints anything, note each number under `PID` and run `kill 12345` (your number instead of 12345). If it prints nothing, you're fine. You can also just close the old Terminal window that runs `start.command`. This matters: an old copy that's still running keeps saving to the old folder.

2. **Tell Terminal where both folders are.** If your old folder isn't on the Desktop, change the first line (or type `OLD=`, drag the folder into the window, and press Enter).
   ```
   OLD=~/Desktop/autoapply
   NEW="$HOME/Library/Application Support/HandsOff/data"
   mkdir -p "$NEW"
   ```

3. **Back up both folders** to your Desktop first, just in case:
   ```
   tar -czf ~/Desktop/handsoff-old-backup.tgz --exclude venv -C "$(dirname "$OLD")" "$(basename "$OLD")"
   tar -czf ~/Desktop/handsoff-app-backup.tgz -C "$NEW/.." data
   ```

4. **Find the profile the app made.** When you open the new app it usually makes its own blank profile and reads that one first, so your old files go inside it:
   ```
   ls "$NEW/profiles"
   ls "$OLD/profiles"
   ```
   - **Most people:** the first line shows a name (for example `kenny`) and the second says `No such file`. Put that name in place of `NAME` and run:
     ```
     DEST="$NEW/profiles/NAME"
     ```
   - **Both say `No such file`:** run
     ```
     DEST="$NEW"
     ```
   - **The second line shows names** (you had several profiles in the old folder): run the line below, then skip to step 5.
     ```
     cp -Rp "$OLD/profiles" "$NEW/"
     ```

   Unless you skipped ahead, copy your files into that profile:
   ```
   cd "$OLD"
   for f in profile.yaml secrets.env tracker.csv accounts.json status_history.json firms.yaml email_oauth.json email_suggestions.json email_events.json learn_pending.json browser-profile; do
     [ -e "$f" ] && cp -Rp "$f" "$DEST/" && echo "copied $f"
   done
   find . -maxdepth 1 \( -name '*.pdf' -o -name '*.docx' \) -exec cp -p {} "$DEST/" \; -print
   ```

5. **For everyone**, copy the shared keys, search settings and Programs list:
   ```
   for f in secrets.env firms.yaml data; do [ -e "$OLD/$f" ] && cp -Rp "$OLD/$f" "$NEW/" && echo "copied $f"; done
   ```

6. **Open HandsOff** again (if it was open, quit it with Cmd + Q first). Your profile, tracker, answers and sign-ins should be back.

Nothing is deleted. Your old folder stays exactly as it was, as a backup. From now on, open only the **HandsOff app** and not `start.command`, so you don't end up with two copies that drift apart.

**If something looks wrong** (still empty, an error, the wrong profile), don't try to fix it by hand. Quit HandsOff and send a screenshot of the Terminal window to whoever set up HandsOff for you. Both backups are on your Desktop.

[Release notes and SHA-256 checksum](https://github.com/knietoagomez-blip/handsoff-releases/releases/tag/beta)
