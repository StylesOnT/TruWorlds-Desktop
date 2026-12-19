# TruWorlds Desktop (Unofficial)

> **This is an unofficial, community-made app.** It is not made, endorsed, or supported by TruWorlds or its owners, Gameverse Interactive. I am a player, not a TruWorlds developer.

TruWorlds Desktop is a small [Electron](https://www.electronjs.org/) app that opens the real TruWorlds website (https://truworlds.com/home) in its own fullscreen window, for people who prefer a desktop app to a browser tab. Games still run in the official TruWorlds launcher.

## Screenshots

| Where | Link |
|---|---|
| Website | https://www.eclipseinteractives.com/downloads/releases/truworlds-desktop-v1.0.0-win-64-zip.com/screenshots.html |
| Google Drive folder | https://drive.google.com/drive/folders/14Ef_uQJqrH3I4LMZzFkQymUTCKhzTaSU?usp=sharing |

## Documentation

| Where | Link |
|---|---|
| Google Docs | https://docs.google.com/document/d/1g1xVp_xa6cCskXisE2ppoqxDAwTKjY5rngcgjyfUgCo/edit?usp=sharing |

## Download

**Windows 10 or 11 (64-bit). Version 1.0.0.**

| Where | Link |
|---|---|
| Download page (recommended) | https://eclipseinteractives.com/downloads/releases/truworlds-desktop-v1.0.0-win-64-zip.com |
| Google Drive folder | https://drive.google.com/drive/folders/17otQ2MI5M6yAyRCCiP4MKLDuOAC3UvZU?usp=sharing |

Both give you the same file: `TruWorlds-Desktop-v1.0.0-win-x64.zip`.

The built app isn't stored in this repository. This repository contains the source code only, so you can read exactly what the app does.

### How to download from Google Drive

1. Open the Drive link above and click the zip file.
2. Click the download icon (or **Download**) at the top of the page.
3. If Drive says it can't scan the file for viruses, choose **Download anyway**. Drive shows this message for large files.

### Check your download

The SHA-256 hash of `TruWorlds-Desktop-v1.0.0-win-x64.zip` is:

```
FILL IN SHA-256 HASH
```

To see the hash of your copy, open PowerShell in the folder where you saved the zip and run:

```powershell
Get-FileHash .\TruWorlds-Desktop-v1.0.0-win-x64.zip -Algorithm SHA256
```

If the two hashes don't match, delete the file and download it again.

## Install

1. **Install the TruWorlds launcher first.** On truworlds.com, press Play on any world and choose **Download for Windows** if asked. Make sure games start from your normal browser.
2. **Extract the zip.** Right-click it and choose **Extract All**. Don't run the app from inside the zip.
3. **Open `TruWorlds Desktop.exe`.** Keep the whole extracted folder together, and keep the file name as it is.
4. **If Windows shows "Windows protected your PC",** choose **More info**, then **Run anyway**. This appears because the app isn't signed with a paid code-signing certificate.
5. **Sign in** on the TruWorlds page, the same way you would in a browser.

To remove the app, delete the folder. Your login session is stored separately (see [Privacy and safety](#privacy-and-safety)).

## Requirements

- Windows 10 or 11, 64-bit
- The official TruWorlds launcher, installed from the TruWorlds website
- An internet connection

Mac and Linux versions are not available.

## What it does

- Opens TruWorlds in a dedicated window that starts fullscreen
- Passes the Play button to the official TruWorlds launcher, so games start the same way as in your browser
- Opens links to other websites in your default browser
- Shows a Retry page if you're offline

## What it doesn't do

- It does not run games. The launcher does.
- It does not make games faster or use less memory. Only the website part runs inside this app.
- It has no auto-update. Check the download page for new versions.

## Controls

| Key | Action |
|---|---|
| `F11` | Switch between fullscreen and windowed |
| `F5` or `Ctrl+R` | Reload the page |
| `Alt+F4` | Quit |

## Privacy and safety

- You sign in on the real truworlds.com page inside the app window. Your password goes straight to TruWorlds over HTTPS.
- The app's code does not read, store, or send your password. It has no analytics or tracking.
- Like any browser, the app keeps your login session (cookies) on your PC, in its own folder under `%AppData%`. It is separate from Chrome and Edge, so you sign in separately. Log out to end the session.
- The app only loads pages on truworlds.com. Links to other sites open in your default browser.
- It only hands `truworlds://` links to Windows, and only when they come from a truworlds.com page, so the launcher can start your game.
- The full source is in this repository. [`main.js`](main.js) is the whole app, about 150 lines.

## Troubleshooting

**"Download TruWorlds before you can play" appears.** The launcher isn't installed or needs reinstalling. Install it from the TruWorlds website, confirm games start in your normal browser, then try the app again.

**The app closes when a game starts.** Keep the file name `TruWorlds Desktop.exe`. A copy named `TruWorlds.exe` can conflict with the launcher.

**Play does nothing.** Close every copy of the app (check Task Manager too), then open it once and try again. The app only allows one window at a time.

**Windows blocks the app with no "Run anyway" option.** Smart App Control, if turned on, can block unsigned apps completely. Turning it off is permanent and is your decision, so only do it if you're comfortable with that. Otherwise, use TruWorlds in your browser.

**Problems with a game, your account, or the launcher.** Contact TruWorlds support. This app can't fix those. For problems with the app itself, [open an issue](https://github.com/MurphySheppard/truworlds-desktop/issues).

## Build it yourself

You don't need to do this to use the app. It's here so you can check that the download matches the source.

1. Install [Node.js](https://nodejs.org) (LTS).
2. Get the code with **Code → Download ZIP** on this page and extract it, or run `git clone https://github.com/StylesOnT/truworlds-desktop.git`.
3. In a terminal in the project folder:

```bash
npm install
npm start          # run the app from source
npm run dist       # build the Windows app
```

The built app appears at `release/win-unpacked/TruWorlds Desktop.exe`.

To keep other domains inside the app window (for example, a sign-in provider), edit `ALLOWED_HOSTS` at the top of `main.js`. To start windowed instead of fullscreen, set `fullscreen: false`.

On Windows without admin rights, `npm run dist` may fail with a "symbolic link" error or an `EBUSY` error. Close any running copy of the app, delete the `release` folder, and try again. `npm start` works either way.

## License

[MIT](LICENSE). This covers the code in this repository, not TruWorlds' website, launcher, names, or artwork.

## Disclaimer

TruWorlds Desktop is not affiliated with, endorsed by, or sponsored by TruWorlds or Gameverse Interactive. TruWorlds and related names, logos, and content belong to their respective owners. Use at your own risk.
