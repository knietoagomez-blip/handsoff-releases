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

[Release notes and SHA-256 checksum](https://github.com/knietoagomez-blip/handsoff-releases/releases/tag/beta)
