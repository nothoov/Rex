# Rex

A compact Windows x64 browser with a native Rust interface and a bundled Chromium engine. Rex runs independently of other browsers and WebView2.

**[Download Rex 0.23.11 for Windows x64](https://github.com/nothoov/Rex/releases/download/v0.23.11/RexSetup-0.23.11-Windows-x64.exe)** · [Release notes and checksums](https://github.com/nothoov/Rex/releases/tag/v0.23.10) · [Report an issue](https://github.com/nothoov/Rex/issues)

![Rex new tab with the T. rex wallpaper, search field and Shields totals](images/new-tab.png)

## What's new in 0.23.11

**Raven-inspired interface typography.** Rex uses the bundled Inter typeface for native browser controls, menus, Settings, downloads, tooltips and dialogs. The charcoal and red Rex palette stays in place, and website fonts are unaffected. Inter is licensed under the SIL Open Font License 1.1; its license text ships with Rex.

Installer SHA-256: c8ac11cf3201dedbd38406a7369ed64cb069cee76cd1722c1a6786ee9b413a73
## Earlier changes in 0.23.10

**Downloads stay within reach.** Click the toolbar arrow to see recent files, sizes and progress. The red underline stays visible after a download finishes until you check the list. Show the file in its folder, open it or remove the history entry. Removing an entry keeps the file on disk. Press **Ctrl+J** for the full list.

![Recent download history with actions for a completed ZIP](images/downloads.png)

Rex remembers up to 200 completed local downloads from regular tabs when history is enabled. It saves the file paths and sizes in your profile. Private downloads stay out of this saved list.

**A more compact menu.** Bookmarks, History, Downloads and Extensions share the top row. Web pages get zoom and page tools. Settings, Send to tray and Quit stay within reach on shorter screens. The toolbar, tabs and Settings share Rex's charcoal and red palette. The new T. rex icon has ten sizes for Windows.

![Rex menu on a web page](images/menu.png)

**Favorites and bookmarks.** Choose **Favorites → Edit** to add, move, rename or remove shortcuts. Removing a favorite keeps the underlying bookmark. Rex saves site icons locally and can fill in missing ones when you visit imported bookmarks in a regular tab. Press **Ctrl+Shift+B** to show or hide the bookmarks bar.

**Opening links from other apps.** Rex checks that the running window received the link. If a crash interrupts startup, Rex can open a safe new tab so you can recover your pages individually. The browser-managed FedCM sign-in prompt is disabled to avoid an engine crash. Use the site's own sign-in form or redirect when available.

**YouTube playback.** Rex limits extra player processing during navigation and reloads. Shields shows when ad blocking is off for a site. If YouTube refuses playback, Rex leaves your sign-in and blocking settings alone. Some videos can still show a warning.

## Install or update

### First installation

1. [Download the Windows installer](https://github.com/nothoov/Rex/releases/download/v0.23.11/RexSetup-0.23.11-Windows-x64.exe) and run **RexSetup-0.23.11-Windows-x64.exe**. The ZIP and JSON assets on GitHub are for the updater.
2. Choose **Typical** to install for your Windows account or **Custom** to choose the folder, shortcuts and web link registration. Use a fresh folder if you previously ran a portable copy.
3. Choose **Set as default** in Rex to open Windows Settings and confirm your choice. If you dismissed the prompt, open **Settings → Get started**.

Allow about 1 GiB of free disk space. Setup uses Windows `tar.exe` and downloads about 174 MiB from [Anomaly CEF](https://github.com/anomalyco/cef-builds/releases/tag/158.0.7%2Bg8900448%2Bchromium-158.0.8127.108) when the matching engine is missing. It checks both the archive and engine against their expected SHA-256 values.

Installer SHA-256 for 0.23.10

```text
5d96ec7943eb11d5bd0f7a16c9de12eacb92a409cc6e34f9593de0954a0f10e5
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
| Open download history | **Ctrl+J** |
| Toggle the bookmarks bar | **Ctrl+Shift+B** |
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

Rex 0.23.11 uses Chromium 158.0.8127.108 through CEF. The Windows installer and executables lack Authenticode signatures, so Windows may show an unknown publisher warning. Browser updates use a separate publisher signature.

Rex supports a subset of Manifest V3. Some extensions and sign-ins may be unavailable. No commercial DRM module is bundled. Check **Settings → About Rex → Playback formats and DRM** for local capabilities. Keep a maintained fallback browser for sensitive accounts and services you depend on.

Filter updates contact EasyList. Extension installs and optional store updates contact Google. Folder sync uses an encrypted folder you choose for bookmarks, appearance and optionally open tabs. Passwords, cookies and browsing history stay out of sync. Treat password CSV exports as sensitive and remove them after importing.

This repository hosts downloads, documentation and screenshots. GitHub's automatic source archives contain only the public documentation and screenshots. Third-party notices ship in `LICENSES` and `CREDITS.html` with the application.

When reporting an issue, include your Rex version, Windows version and steps to reproduce the problem. Remove personal information from screenshots. Never attach a profile, password export, sync code or sign-in link.
