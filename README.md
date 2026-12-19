**This is an unofficial, community-made app. It is not made, endorsed, or supported by TruWorlds or its owners.** I am not a TruWorlds developer, just a player who prefers a desktop app to a browser tab. TruWorlds is owned by [Gameverse Interactive — confirm exact name].

## What is it?
A small app built with Electron that shows the real website (https://truworlds.com/home) in its own window. Electron is an open-source framework used to turn websites into desktop apps, and many well-known apps are built with it. Everything you see is the real TruWorlds site. This app doesn't change it.

## What it does
- Opens TruWorlds in a dedicated window that starts fullscreen
- Hands game launches to the official TruWorlds launcher when you press Play
- Opens links to other websites in your default browser
- Shows a Retry page if you're offline
- Shortcuts: **F11** toggles fullscreen, **F5 / Ctrl+R** reloads, **Alt+F4** quits

## What it does NOT do
- It does not run games. Games still run in the official launcher.
- It will not make games faster or use less memory. Only the website portion runs inside this app.
- It has no auto-update. You'll need to download new versions yourself.

## Requirements
- Windows 10 or 11 (64-bit)
- The **TruWorlds launcher**, installed from the "Download for Windows" button on the website. Check that you can launch a game from your normal browser first.

## How to use it
1. Download and unzip the folder anywhere you like. Don't run it from inside the zip.
2. Open **TruWorlds Desktop.exe**.
3. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**. This warning appears because the app isn't signed with a paid code-signing certificate, which is common for small community projects.
4. Log in on the TruWorlds page, the same way you would in a browser.

## Privacy and safety
- You log in on the real TruWorlds website, inside the app window. Your password goes directly to truworlds.com over HTTPS.
- The app's code never reads, stores, or sends your password. It contains no analytics or tracking, and it only loads truworlds.com.
- Like any browser, the app keeps your login session (cookies) on your PC, in its own data folder under %AppData%. It's separate from Chrome or Edge, so you'll log in separately. Log out, or delete that folder, to remove it.
- Source code: [link to your source, so people can check for themselves]
- To verify your download, compare its SHA-256 hash with this one: [hash]. You can generate one with `Get-FileHash .\TruWorldsDesktop.zip` in PowerShell.

## Troubleshooting
- **"Download TruWorlds before you can play" popup:** the launcher isn't installed, or needs reinstalling. Test it from your normal browser first.
- **Games don't start:** close any other copies of the app, then try again.
- **App closes when a game launches:** keep the file name **TruWorlds Desktop.exe**. Renaming it to "TruWorlds.exe" conflicts with the launcher.
- **Problems with the game itself:** contact TruWorlds support, not me.

## Platforms
- **Windows:** tested and working.
- **macOS / Linux:** not available yet. The app has to be built on each platform, and it depends on TruWorlds offering a launcher for those systems.

## Disclaimer
Not affiliated with, endorsed by, or sponsored by TruWorlds or its owners. "TruWorlds" and related names, logos, and content belong to their respective owners. Use at your own risk. Questions or bugs: sheppardmurphy@gmail.com.

*This documentation was generated with Artificial intelligence to go more in depth, because my former README.txt was not very detailed.
