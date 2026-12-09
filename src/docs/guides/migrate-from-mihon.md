---
title: Coming from Mihon or Komikku
titleTemplate: Guides
description: "Switch from Mihon or Komikku to Tsumiru: restore your .tachibk backup on a Suwayomi server, reinstall your extensions, and keep your library and progress."
---

# Coming from Mihon or Komikku

Suwayomi restores Mihon's backup format directly.
Moving from Mihon or Komikku takes one backup file.
Create it there, then restore it here.

## What changes

In Mihon, sources and extensions run on your phone.
With Tsumiru, they run on your Suwayomi server, and Tsumiru is a client you point at it.
You can connect as many devices as you like.

The trade-off is running a server.
Connected clients share its library, categories, and reading progress, so your phone is no longer the only copy.
If you don't want to run a server, Tsumiru isn't the right app.

## 1. Set up a Suwayomi server

Skip this step if you already have one.
Suwayomi-Server is free and open source, and it runs on Windows, macOS, Linux, Docker, or a NAS or home server.

* Suwayomi-Server: [github.com/Suwayomi/Suwayomi-Server](https://github.com/Suwayomi/Suwayomi-Server).
  Follow its README to install it.

Then install Tsumiru from the [download page](/download/) and connect it to the server.
[Getting started](/docs/guides/getting-started) covers the setup wizard.

## 2. Create a backup in Mihon

In Mihon, go to More → Data and storage → Create backup, leave everything selected, and save the file.
You get a `.tachibk` file.
Komikku's backup uses the same format.

Menu names change between releases.
If yours looks different, look for a backup option under data or storage settings.

## 3. Restore the backup

The restore happens on the server, and Tsumiru can start it:

1. Go to **Settings → Backup and restore → Restore backup**.
2. Pick your `.tachibk` file.
3. Tsumiru checks the file and lists any **Missing extensions**.
   If some are missing, install them (the next step), then run the restore again so everything resolves.
4. Choose which backup contents to restore, and confirm.

You can also restore through the server's own WebUI.
The result is the same.

::: warning
A restore merges into whatever library the server already has.
On an existing server, create a server backup first.
A fresh server has nothing to overwrite.
:::

## 4. Install matching extensions

Extensions now live on the server, and you manage them from Tsumiru:

1. Add an extension store under **Settings → Browse → Extension stores**.
   See [Extension stores](/docs/guides/adding-sources).
2. Open **Browse → Extensions** and install the sources your library uses.
   Use the language filter to narrow the list.
   Install from a file for anything that isn't in a store.

Once installed on the server, the sources are available to every device you connect.

## What carries over, and what doesn't

Your library entries, categories, and read history carry over.
A restored `.tachibk` puts your series back in their categories, with chapters marked read.

Doesn't carry over:

* Downloaded chapter files.
  Mihon's backups don't include them.
  You download again on the server side.
  See the next section.
* Local series (Mihon's local source) travel as entries, not files.
  Copy the files into your server's local source folder if you use it.
* Mihon's app settings.
  Tsumiru is a different app, so you set reader and appearance preferences again.
* Custom covers.
  Mihon backups don't include them.

Tracker bindings are part of the Mihon backup format.
Check each series' bindings after the move, as described below.

## After the move

Two things replace habits you had in Mihon:

* Device downloads become [Offline reading](/docs/guides/offline-reading).
  Set a keep rule per series, or save individual chapters.
  The server fetches from sources, and each device stores only the chapters you choose to keep.
* Trackers move to [Tracking](/docs/guides/tracking).
  Sign in to AniList, MyAnimeList, and the rest under **Settings → Tracking**, then check each series' bindings.
