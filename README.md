# Digital Activity Monitoring — app downloads

This repository holds **only** the downloadable monitoring apps (in
[Releases](../../releases)): no source code. Download from the **Connect a device** page of your
workspace, which links to these files and shows each one's SHA-256.

Monitoring is transparent and consent-based: after installing, the app asks for a pairing code, a
workspace owner approves the device, and the person using the device reads what is collected and
agrees on the device itself. Nothing is recorded before that. Pause (if allowed), withdraw consent
and disconnect are always available in the app.

## Check the file first

Each release lists the SHA-256 of every file (also in `SHA256SUMS.txt`). In PowerShell, in the
folder with the download:

```powershell
Get-FileHash .\<file name> -Algorithm SHA256
```

Use the file only if the value matches.

## Browser extension (Chrome or Edge 116+) — manual install

This is an **unsigned community build**: it is not published in the Chrome Web Store or Microsoft
Edge Add-ons, so it is installed in Developer mode and does not update by itself.

1. Download `dam-activity-extension-chrome-<version>.zip` (Chrome) or
   `dam-activity-extension-edge-<version>.zip` (Edge) — the same extension, one file per browser —
   and unzip it into a folder you will keep.
2. Open `chrome://extensions` (Chrome) or `edge://extensions` (Edge) and turn on **Developer mode**.
3. Choose **Load unpacked** and select the unzipped folder (the one containing `manifest.json`).
4. Pin the extension, click its icon and enter the pairing code.

The browser may remind you that a developer-mode extension is installed; keep it.

## Windows 10/11 (64-bit)

This installer is an **unsigned community build — Windows may show a security warning**.

1. Download `DigitalActivityMonitoring-Setup-<version>.exe` and check its SHA-256.
2. Open it. If SmartScreen says "Windows protected your PC" and the checksum matched, choose
   **More info → Run anyway** for this file. Do not turn off SmartScreen or antivirus.
3. Finish the setup (installs for your Windows account, no administrator rights needed).
4. In the app choose **I have a pairing code from the dashboard** and enter the code.

Uninstall from Settings → Apps. Uninstalling does not remove the device from the workspace:
disconnect it in the app first, or ask the workspace owner.

## Android 8.0+

The APK is **signed with the project's release key** and installed outside Google Play.

1. Download `dam-agent-<version>.apk` on the phone.
2. Open it. If Android says the browser is not allowed to install apps, choose Settings, turn on
   **Allow from this source**, and go back.
3. Choose **Install**. Google Play Protect may check the app first.
4. Open the app, enter the pairing code and tap **Connect**. After consent, Android asks you to
   allow Usage access for the app — only you can grant it.
