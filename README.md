# Rex

A compact Windows x64 browser with a native Rust interface and a bundled Chromium engine. Rex runs independently of other browsers and WebView2.

**[Download Rex 0.23.3 for Windows x64](https://github.com/nothoov/Rex/releases/download/v0.23.3/RexSetup-0.23.3-Windows-x64.exe)** · [Release notes and checksums](https://github.com/nothoov/Rex/releases/tag/v0.23.3) · [Report an issue](https://github.com/nothoov/Rex/issues)

![Rex new tab with the T. rex wallpaper, search field and Shields totals](images/new-tab.png)

## Window resizing in 0.23.3

Web pages now follow the window as you drag an edge or corner. This fixes the blank strips that could appear along the right and bottom edges until you released the mouse. Rex also clears the toolbar tooltip when resizing starts. The page stays open throughout the resize.

## Other changes since 0.19.1

- **Bring your bookmarks and history.** Open `rex://import` or choose **Import** on New Tab. Select a detected browser profile or point Rex to a backup. You can review what to bring over and skip duplicates.
- **Fill a login with Ctrl+Shift+L.** Optional **Quick fill** fills a single matching saved account on an HTTPS page. When more than one account matches, Rex lets you choose. You still submit the form yourself.
- **Make New Tab yours.** Pin up to six bookmarks to Favorites. Use the gear to show or hide the wallpaper, clock, shortcuts and Shields statistics.
- **See which tabs are running.** Press **Shift+Esc** to open Task manager, check memory across Rex processes, jump to a tab or mute it. Tabs can share a process.
- **Keep pages open.** With **Keep tabs loaded** enabled, Rex can reclaim unused resources from hidden pages without automatically unloading the tabs. This release spreads cleanup across eligible sites and reduces repeated toolbar drawing.
- **Review extension changes.** Rex names newly requested permissions when reviewing updates and supports more Manifest V3 extension pages, including file names with spaces or accented characters.

## Install or update

### First installation

1. [Download the Windows installer](https://github.com/nothoov/Rex/releases/download/v0.23.3/RexSetup-0.23.3-Windows-x64.exe) and run **RexSetup-0.23.3-Windows-x64.exe**. The ZIP and JSON assets on GitHub are for the updater.
2. Choose **Typical** to install for your Windows account or **Custom** to choose the folder, shortcuts and web link registration. Use a fresh folder if you previously ran a portable copy.
3. Choose **Set as default** in Rex to open Windows Settings and confirm your choice. If you dismissed the prompt, open **Settings → Get started**.

Allow about 1 GiB of free disk space. Setup uses Windows `tar.exe` and downloads about 174 MiB from [Anomaly CEF](https://github.com/anomalyco/cef-builds/releases/tag/158.0.7%2Bg8900448%2Bchromium-158.0.8127.108) when the matching engine is missing. It checks both the archive and engine against their expected SHA-256 values.

Installer SHA-256 for 0.23.3

```text
ce1fa7b4a2aa386c040e3f5f149015f165cb09257af72881f875bce36246d06e
```

### Existing installations

Rex 0.14.0 and later check GitHub daily while running when **Settings → About Rex → Automatic security updates** is enabled. It verifies the publisher signature and package hash before installation. To update sooner, leave automatic updates on and choose **Check for updates → Check now** in the same section.

When the update is ready, save your work and press **Ctrl+Q** to quit all Rex windows and the tray player. Wait for the update to finish, then reopen Rex and check the version in **About Rex**. Closing a window can leave the tray player running and delay installation.

For versions older than 0.14.0, or to repair an installation, quit Rex and run Setup again. Back up important data before upgrading. Uninstalling through Windows Installed apps leaves your Rex profile in place.

## Move from another browser

1. Close the browser you want to import from, including any tray process. Open **Settings → Get started → Import from a browser**.
2. Choose a profile from Brave, Chrome, Chromium, Edge, Firefox, Opera, Opera GX or Raven. To use a backup, choose the folder button and locate the old profile or its parent folder.
3. Select bookmarks and browsing history. Use **Limit** to adjust the history limit up to 10,000 visits. Import appearance settings only if you want to change your current preferences.
4. For passwords, use **Saved logins** and select a CSV or TSV export from the other browser. Check the preview before importing. These files can expose passwords in plain text. Remove the export when you're finished.

Rex does not transfer active sign-in sessions. Enable **Quick fill** in **Settings → Autofill & passwords** if you want to fill a saved account without an extra prompt. A site can read the values once filled.

## Everyday browsing

- **Rex Shields** shows blocked requests and lets you change ad, tracker and script blocking per site. Rex includes EasyList and EasyPrivacy.
- **Settings → Performance** lets you keep tabs loaded, adjust the video buffer, change hardware acceleration and choose when the browser stays in the tray. The mini player can control playback while the main window is closed.
- **Settings → Appearance** includes OLED black and toolbar options. Right-click the tab strip to enable the compact menu bar. Press **Alt** or **F10** to show it temporarily.
- **Get started** lets you restore your session and scroll positions, choose a startup page and import browsing data.
- **Switch to tab** appears in address suggestions when a regular, loaded tab matches your text. Select it to return to the existing page with its edits and scroll position intact.

![Rex settings with import, startup, default browser and backup options](images/settings.png)

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Focus the address bar | **Ctrl+L** |
| Expand a single name to www.name.com | **Ctrl+Enter** |
| Open a search or address immediately / queue it for later | **Alt+Enter** / **Alt+Shift+Enter** |
| Search open, playing, pinned or recently closed tabs | **Ctrl+Shift+A** |
| Switch to the previous or next tab | **Ctrl+Page Up** / **Ctrl+Page Down** |
| Move the current tab within its group | **Ctrl+Shift+Page Up** / **Ctrl+Shift+Page Down** |
| Inspect open tabs and memory | **Shift+Esc** |
| Fill a saved login | **Ctrl+Shift+L** |
| Reopen a closed tab | **Ctrl+Shift+T** |
| Copy the current page link with known campaign tags removed | **Ctrl+Shift+U** |
| Open bookmarks and rename a selected bookmark | **Ctrl+B**, then **F2** |
| Find text and jump to the next match | **Ctrl+F**, then **F3** or **Ctrl+G** |
| Open Settings and search by section or control | <kbd>Ctrl+,</kbd> then **Ctrl+F** |
| Open the mini player | **Ctrl+M** |
| Quit completely, including the tray player | **Ctrl+Q** |

## Extensions

Open a compatible Chrome Web Store listing, choose **Add to Rex**, review permissions and restart Rex. Press **Ctrl+Shift+Y** to manage extensions. **Update all** checks eligible store extensions with Google. New access still needs review.

Pin up to eight extension buttons and use the puzzle menu for the rest. **Settings → Extensions** lets you choose an installed provider for new tabs, bookmarks or history. Private tabs keep the built-in pages.

For an action that needs the current site, choose **Open with toolbar** on a regular HTTPS page. Rex opens a separate Chromium window for that site and reuses it when you return to the same address. Some APIs and packages remain unsupported. See the [compatibility notes](https://github.com/nothoov/Rex/releases/tag/v0.15.0).

## Privacy and preview limits

Rex 0.23.3 uses Chromium 158.0.8127.108 through CEF. The Windows installer and executables lack Authenticode signatures, so Windows may show an unknown publisher warning. Browser updates use a separate publisher signature.

Rex supports a subset of Manifest V3. Some extensions and sign-ins may be unavailable. No commercial DRM module is bundled. Check **Settings → About Rex → Playback formats and DRM** for local capabilities. Keep a maintained fallback browser for sensitive accounts and services you depend on.

Filter updates contact EasyList. Extension installs and optional store updates contact Google. Folder sync uses an encrypted folder you choose for bookmarks, appearance and optionally open tabs. Passwords, cookies and browsing history stay out of sync. Treat password CSV exports as sensitive and remove them after importing.

This repository hosts downloads, documentation and screenshots. GitHub's automatic source archives contain only the public documentation and screenshots. Third-party notices ship in `LICENSES` and `CREDITS.html` with the application.

When reporting an issue, include your Rex version, Windows version and steps to reproduce the problem. Remove personal information from screenshots. Never attach a profile, password export, sync code or sign-in link.
