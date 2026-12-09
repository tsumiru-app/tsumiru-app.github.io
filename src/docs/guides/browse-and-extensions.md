---
title: "Browse: sources & extensions"
titleTemplate: Guides
description: Install manga source extensions on your Suwayomi server from Tsumiru, manage extension stores, pin sources, and search every source at once.
---

# Browse: sources & extensions

The **Browse** tab has three sections.
**Sources** lists what you can browse.
**Extensions** installs the extensions that provide those sources.
**Migrate** moves library entries away from a broken source.
See [Migrate manga between sources](/docs/guides/source-migration).

Extensions install onto your Suwayomi server, not into Tsumiru.
An extension you install from your phone also adds its sources to the desktop and web apps, because every client shares the server's set.

## The Extensions tab

Extensions appear in groups.
**Updates pending** comes first, then **Installed**, then everything available, grouped by language.
The search field at the top filters the list as you type.
Pull down the list to make the server check for updates.

* To install an extension, tap **Install** on its row.
* When an update is pending, the row shows **Update**, and **Uninstall** moves into the row's overflow menu.
* Without a pending update, an installed row shows **Uninstall**.
* To repair an extension that has no working sources, or one that keeps offering an update that never applies, use **Reinstall**.
  Without a pending update, it is the restart icon beside the row, with a **Reinstall** tooltip.
  With a pending update, it is in the overflow menu.
* **Obsolete** means the extension was removed from its store.
  Uninstall it when you no longer need it.

Tap **Update all** in the **Updates pending** group to install every pending update.
To see an extension's details, open its menu and choose **Extension info**.

Extensions with adult content are marked **18+**.

### Install from a file

To install an extension that isn't in any store, tap the **+** icon in the Extensions tab toolbar and choose an `.apk` file.
The file uploads to your server and installs like any other extension.

## Extension stores

The Extensions tab lists the extensions from the stores configured on your server.
If the tab shows **No extensions found**, no store is set or none of them offer extensions.

Add a store under **Settings → Browse → Extension stores**, or from the store icon in the Extensions tab toolbar.
Stores are a server setting, so a store you add applies to every client connected to your server.
See [Extension stores](/docs/guides/adding-sources) for how to add one.

## NSFW and language filters

Two controls decide what Browse shows you.

* **Settings → Browse → Show NSFW extensions and sources** hides 18+ extensions and their sources when turned off.
  The filter depends on each extension's adult-content flag, so an extension with a wrong flag can still show 18+ content.
* The translate icon in the Browse toolbar opens the language list.
  Only checked languages appear.
  The Sources and Extensions tabs keep separate language lists, so you can browse sources in two languages while still seeing every extension.

## The Sources tab

Every source from your installed extensions appears here.
**Pinned** and **Last Used** groups sit at the top, followed by sources grouped by language.
Tap a source to browse it.
The **Latest** button on a row opens that source's newest releases.
The toolbar has a **Global search** icon and a **Filter sources** icon.

Open a source's menu to use **Open in WebView**, **Extension info**, **Hide source**, or **Settings**.

### Pin your favorites

Tap the pin icon on a source's row to pin it.
Pinned sources appear in their own group at the top of the list.
Tap the pin again to unpin it.

### Filter the source list

The **Filter sources** icon opens a screen where you can hide a whole language or individual sources.
Hidden sources leave the Sources tab.
Your installed extensions stay installed.

### Browsing a source

Inside a source:

* The **Popular** and **Latest** chips switch between listings.
* **Filter** opens the source's own filtered browse.
* The search icon searches within this source.
* On the filtered browse, the **Filter** button opens the source's filters in a sheet.
* The **Display** icon switches between grid and list.
* The gear icon opens the source's **Settings**.
  Every source has one, including Local source.

**Saved searches** keeps a query and its filters for reuse.
Tap **Save current search** to name the current combination.

To add several series at once, long-press a cover to start selecting, then tap more covers.
Add the whole selection to your library in one go.
If any of them match something you already have, Tsumiru pauses to ask.
See [duplicate detection](/docs/faq/library#does-tsumiru-catch-duplicate-series).

To keep series you already have out of source results, turn on **Settings → Browse → Hide entries already in library**.

## Global search

To search every source at once, tap the **Global search** icon on the **Sources** tab, type a title, and submit.
Each source gets its own row of results.

Three chips control which sources are searched:

* **Pinned sources** searches only your pinned sources.
  It appears when you have any.
* **All** searches every source.
* **Has results** hides sources that found nothing.

Results already in your library appear darkened.

## The Migrate tab

The **Migrate** tab moves library entries away from one source in bulk.
Pick a source, and Tsumiru finds every series you have on it.
It then moves them with their read progress, categories, and the settings you choose.
See [Migrate manga between sources](/docs/guides/source-migration).
