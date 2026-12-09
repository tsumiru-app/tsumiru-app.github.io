---
title: Storage
titleTemplate: Frequently Asked Questions
description: Where Tsumiru keeps downloads, backups, and settings.
---

# Storage

By default, Tsumiru stores almost nothing on your device.
Your library, downloads, and backups all live on your Suwayomi server.
The app keeps only small preferences on the device, such as the server address, sort, filter, and display choices, and global reader defaults.
Per-series reader settings live on the server with the series.

The exception is [offline reading](/docs/guides/offline-reading).
When you keep a series or save a chapter offline, Tsumiru copies those chapters onto the device so you can read them without the server.
You set how much space that may use under **Settings → Downloads**, on the **On device** tab.

## Where are my downloads kept?

On the server, in the folder set under **Settings → Downloads → Server → Download location**.
The app describes it as "Folder on the server where downloads are saved."
Turn on **Save as CBZ archive** to save downloads as CBZ files.
Server downloads are never written to your device.
Only [offline reading](/docs/guides/offline-reading) stores chapters on the device.

## Where are backups kept?

The server creates and stores backups too.
Automatic backups go to the folder set under **Settings → Backup and restore → Backup location**, which the app describes as "Folder on the server where automatic backups are saved."
When you create a backup by hand, the server generates the file and hands it to you to download.
See [Backups](/docs/guides/backups).

## Does Tsumiru use much space on my device?

By default, very little.
Pages you are reading are cached for a short time to keep the reader fast, and your preferences are stored locally.
The space a downloaded series takes up is managed on your server, not on your phone or computer.

That changes only if you use [offline reading](/docs/guides/offline-reading), which deliberately keeps chapters on the device.
The space those chapters use appears under **Settings → Downloads → On device → Storage used**.
There you can set a storage cap, and you can remove downloads automatically once they are older than a set number of days.
