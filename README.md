# Rex

A compact web browser for Windows x64. Rex pairs a native Rust interface with Chromium. It runs independently of other browsers and WebView2.

**[Download Rex 0.18.0 for Windows](https://github.com/nothoov/Rex/releases/download/v0.18.0/RexSetup-0.18.0-Windows-x64.exe)** · [Release notes and checksums](https://github.com/nothoov/Rex/releases/latest) · [Report an issue](https://github.com/nothoov/Rex/issues)

![Rex new tab with the T. rex wallpaper, search field and Shields totals](images/new-tab.png)

## What you can do

- **Control each site.** Open the red shield to see blocked requests, turn off scripts, or make an exception. Rex includes EasyList and EasyPrivacy.
- **Pick up where you left off.** Restore your tabs and scroll positions at startup. Press **Ctrl+Shift+T** to reopen a closed tab.
- **Keep listening.** Press **Ctrl+M** for the mini player. Under **Settings → Performance**, choose when closing the window should send Rex to the tray. **Ctrl+Q** exits completely.
- **Keep tabs loaded.** Let eligible background tabs pause while you work. Playing media stays active. Adjust the video buffer and hardware acceleration in Performance.
- **Make it yours.** Choose OLED black, enable the menu bar, customize the new tab page or import bookmarks and saved logins from export files. Sync bookmarks, appearance and optionally open tabs through an encrypted shared folder.

![Rex settings with import, startup, default browser and backup options](images/settings.png)

## Find a setting, tab or bookmark

Press **Ctrl+,** to open Settings and **Ctrl+F** to search. Results are grouped by section. Choose **Go to section** for related options or adjust a control right in the results.

**Ctrl+Shift+A** searches open tabs by title and address. Use **Playing**, **Pinned** or **Closed** to narrow the list. Press **Enter** to open a match. On a webpage, **Ctrl+F** shows your position among the matches and **F3** advances to the next one.

In **Bookmarks** (**Ctrl+B**), choose the pencil or focus a bookmark and press **F2**. Press **Enter** to save the new name or **Esc** to cancel.

## Switch to an open tab

Type part of the title or address, then choose **Switch to tab**. Rex focuses the existing document with your scroll position and edits intact. Only regular, loaded pages appear in these matches.

## Extensions

Pin up to eight extension buttons. Use the puzzle menu to reach the rest when space is tight. Press **Ctrl+Shift+Y** and choose **Update all** to check eligible store extensions with Google. New access still needs review. Reopening an extension page returns to the existing tab.

Install compatible Manifest V3 packages from a Chrome Web Store listing using **Extensions → Add to Rex**. Review the permissions and restart Rex. Under **Settings → Extensions**, you can choose an installed provider for new tabs, bookmarks or history. Private tabs keep the built-in pages.

For an action that needs the current site, use **Open with toolbar** on a regular HTTPS page. Rex opens a separate Chromium window for that site and reuses it when you return to the same address. Some APIs and packages remain unsupported. See the [0.15.0 compatibility notes](https://github.com/nothoov/Rex/releases/tag/v0.15.0).

## Default browser

If another browser opens your web links, Rex asks once at startup. **Set as default** opens Windows Settings for confirmation. **Not now** dismisses the prompt for this session. **Don’t ask again** turns it off. You can enable the check again in **Settings → Get started**.

## Install or upgrade

1. Close all Rex windows and tray players with **Ctrl+Q**. Back up important data before trying a preview.
2. Run **RexSetup-0.18.0-Windows-x64.exe**. Choose **Typical** to install for your Windows account or **Custom** to select a folder, shortcuts and web link registration. You choose the default browser in Windows.
3. Allow about 1 GiB of free disk space. Setup uses Windows `tar.exe` and downloads about 174 MiB from [Anomaly CEF](https://github.com/anomalyco/cef-builds/releases/tag/158.0.7%2Bg8900448%2Bchromium-158.0.8127.108) when the matching engine is missing. It checks both the archive and engine against their expected SHA-256 values.

Use a fresh install folder if you previously ran a portable copy. For repair, run Setup again in the installed folder. Uninstalling through Windows Installed apps leaves your Rex profile in place.

## Updates and privacy

Automatic updates check this repository daily when enabled. Rex verifies a publisher signature and package hash before applying a new release on full exit. Use **Settings → About Rex** for a manual check. The ZIP and JSON in Releases are for the updater. Install with the EXE.

Filter updates contact EasyList. Extension installs and optional store updates contact Google. Folder sync uses a location you choose. Passwords, cookies and browsing history stay out of sync. Treat password CSV exports as sensitive and remove them after importing.

## Preview limits

Rex 0.18.0 ships with Chromium 158.0.8127.108 through CEF. The Windows installer and binaries have no Authenticode signature, so Windows may show an unknown publisher warning. The browser supports a subset of Manifest V3. Some extensions, account sign-ins and protected streaming services may be unavailable. No commercial DRM module is bundled. Keep a maintained fallback browser for sensitive accounts and services you depend on.

This repository contains downloads and documentation. GitHub's automatic source archives contain the documentation and screenshots only. Third-party notices ship in `LICENSES` and `CREDITS.html` with the application.

When reporting a problem, include your Rex version, Windows version and steps to reproduce it. Remove personal information from screenshots. Never attach a profile, password export, sync code or sign-in link.
