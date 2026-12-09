---
title: Updating Tsumiru
titleTemplate: Guides
description: How to update Tsumiru on Android, Windows, Linux, macOS, iOS, and the web, and which builds can update from inside the app.
---

# Updating Tsumiru

Some builds update themselves from inside the app.
Other builds update through the app store, package manager, sideloading tool, or server they came from.

## Which builds update from inside the app

Tsumiru can install a new version from inside the app in these builds:

| Build | In-app update | Where the new version comes from |
| --- | --- | --- |
| Android, the universal or ABI-matched APK from GitHub | Yes | The release asset on GitHub |
| Windows, the portable `…-windows-x64.zip` | Yes, when the install folder is writable and is not a drive root | The release asset on GitHub |
| Linux, the `…-linux-x86_64.AppImage` | Yes, when the AppImage is in a folder Tsumiru can write to | The release asset on GitHub |
| Android, a Google Play build | No | Google Play |
| Linux, the Flatpak from Flathub or the Tsumiru repo | No | `flatpak update` or your software center |
| macOS | No | A new release from GitHub |
| iOS | No | The sideloading source or a new `.ipa` |
| Web, hosted by your Suwayomi server | No | The server, through its web interface settings |
| Web, served from your own static host | No | Replacing the files on that host |

Tsumiru checks the digest of each downloaded file before it installs it.
Android opens its own installer to finish the update.

## Update an Android APK

When a new version is out, Tsumiru shows **New update available** with **Download** and **Install**.
Tap **Install** to download the APK and open Android's installer.
If the download or install fails, the dialog shows **Couldn't get the update. Retry, or get it on GitHub.** with **Retry** and **GitHub** buttons.

Google Play builds never show this dialog.
Update those through Google Play.

## Update a Windows build

Use **Install** in the same dialog to update the portable Windows build.
Tsumiru replaces its files and relaunches.
If the folder is not writable, or the install is in a drive root, the dialog shows a **GitHub** button instead, and you download the new zip from the release page.

## Update a Linux build

The AppImage updates in place from the same dialog.
Tsumiru only offers this when it was started from an AppImage and the folder that holds it is writable.

The Flatpak does not update from inside the app.
Run `flatpak update`, or let your software center update it, whether you installed it from Flathub or from the Tsumiru repo.
See the [download page](/download/) for install steps.

## Check for updates

Open **About** to check for a new Tsumiru version by hand.
On phones, open **More** first.
On desktop, select the app name in the sidebar.

Under **Client**, tap **Check for updates**.
On a Google Play build this row is hidden.

## Update notifications

On Android, **Settings → Notifications → App update notifications** controls whether Tsumiru notifies you about new versions.

In the app-update dialog, check **Don't remind me about this version** to stop prompts for that release.

For a new Suwayomi server version, or a new Tsumiru web interface version, the prompt has a **Close** menu with **Remind later** and **Ignore**.
**Remind later** shows the prompt again at a later check.
**Ignore** stops prompts for that version.

## iOS

Tsumiru does not update itself on iOS.
If you added the Tsumiru source in SideStore, AltStore, or Feather, later releases appear there as updates.
Otherwise, install the new `.ipa` with the same tool.
TrollStore doesn't use sources, so install the new `.ipa` by hand.
See [Install on iOS (sideloading)](/docs/guides/install-ios) for details.

## Web

If your Suwayomi server installed Tsumiru as its web interface, the server updates it.
Turn on **Automatic updates** under **Settings → Server → Web interface**, or tap **Check for update** and then **Install**.
Pick **Stable** or **Preview** under **Update channel** to choose which releases you get.

If you placed a copy of the web build with the **Custom** interface, or on your own static host, it changes only when you replace its files with a newer release.
See [Using Tsumiru in a browser](/docs/guides/web-browser).
