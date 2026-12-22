[README.md](https://github.com/user-attachments/files/36732164/README.md)
# Tether

Manage an Android phone over USB debugging from your PC: browse and uninstall apps, install apps by pasting a link (or dropping an `.apk`/`.xapk` file), and open apps with voice commands.

## How to run

Double-click **`Start Tether.bat`**, or run:

```bash
npm start
```

Then open `http://127.0.0.1:4173` (Chrome or Edge recommended for microphone voice commands).

No `npm install` is needed — Tether uses built-in Node.js modules only.

## Phone setup

1. On your Android phone, open **Settings → About phone** and tap **Build number** 7 times to unlock Developer options.
2. Open **Settings → System → Developer options** and turn on **USB debugging**.
   - On Xiaomi/Redmi/Poco phones, also enable **Install via USB** if you want to install APKs from links.
3. Plug your phone into this PC with a data USB cable.
4. Unlock your phone and tap **Allow** on the USB debugging popup (optionally check *Always allow from this computer*).

Tether automatically detects `adb.exe` from `PATH` or `%LOCALAPPDATA%\Android\Sdk\platform-tools\adb.exe`. You can override the path in **Settings**.

## Features

- **Install from link:** Paste a direct `.apk` URL, a GitHub Releases page link, an F-Droid app page link, or a Google Play Store link (opens Play Store directly on your phone). You can also drag and drop local `.apk`, `.xapk`, or `.apks` files.
- **Uninstall apps:** Search and filter User or System apps, click **Uninstall**, and optionally keep app data (`-k`). System apps are only removed for the current user (`pm uninstall --user 0`).
- **Voice & text commands:** Click the microphone button (or press `Ctrl+K` to type) and say things like:
  - `"open Spotify"` / `"launch YouTube"` / `"otwórz Spotify"`
  - `"close Instagram"` / `"force stop TikTok"`
  - `"uninstall TikTok"` (opens confirmation dialog for safety)
  - `"screenshot"`, `"home"`, `"back"`, `"lock"`, `"volume up"`, `"settings"`
  - Paste any `https://...` APK link straight into the command box to install it.
- **Voice nicknames:** Click the mic icon on any app row to add custom nicknames like `"music"` or `"chat"`.
- **Sample preview:** No phone handy? Click **Try sample phone** to test the interface and command matching right away.
