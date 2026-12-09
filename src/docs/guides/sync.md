---
title: Sync your library and progress
titleTemplate: Guides
description: Keep your library and reading progress in sync with SyncYomi or KOReader Sync, and what syncs through your Suwayomi server.
---

# Sync your library and progress

Tsumiru can sync through two extra services.
**SyncYomi** syncs your library and reading progress through a SyncYomi server.
**KOReader Sync** syncs reading progress with KOReader.
Both are set up in **Settings → Sync**.

Some settings also sync across your devices through your Suwayomi server, without SyncYomi.
See [Settings that sync through your server](#settings-that-sync-through-your-server).

## SyncYomi

Open **Settings → Sync**.

* **Sync with SyncYomi** turns syncing on.
* **Host** is your SyncYomi server address.
  It must start with `http://` or `https://`.
* **API key** is hidden, and the screen only shows whether one is set.
* **Sync interval** sets how often Tsumiru syncs, from manual only to weekly.
* **Sync data** chooses what a sync carries: **Library entries**, **Chapters**, **Categories**, **History**, and **Tracking**.
* **Sync now** starts a sync right away.

The status line shows the current step while a sync runs.
Afterwards, it shows when the last sync finished or why it failed.
On servers with accounts, these settings are saved per account.
On older servers without accounts, they are saved globally.

While **Sync with SyncYomi** is on, Library and Updates show a sync button in the top bar.
It turns into a spinner during a sync, and the list refreshes when the sync finishes.

If your server does not support SyncYomi, the screen says so.
Update Suwayomi to use it.

## KOReader Sync

The **KOReader Sync** section sits below SyncYomi on the same **Settings → Sync** page.

* **Sync status** shows who is connected and to which server.
  Tap it to connect or disconnect.
  A wrong password keeps the dialog open with the error, and what you typed stays.
* **Sync to a newer state** and **Sync to an older state** decide what happens when your progress and the server disagree.
  Each one can be **Prompt**, **Keep local**, **Keep remote**, or **Disabled**.
* **Document matching method** decides how books are matched, either **Binary** or **Filename**.
* **Percentage tolerance** accepts a value from 0 to 1.
  Progress differences smaller than this value don't trigger a sync.

Like SyncYomi, these settings are saved per account on servers with accounts, and globally on older servers.
If your server does not support KOReader Sync, the screen says so.

With KOReader Sync connected, reader and chapter actions offer **Push progress to KOReader** and **Pull progress from KOReader**.
Both ask for confirmation.
Pushing replaces the progress stored in KOReader.
Pulling replaces the chapter's local and server progress.

## Settings that sync through your server

Two settings are stored on your Suwayomi server, so every device connected to that server sees them.
They don't need SyncYomi.

* **Updates badge.** The new-chapters count on the **Updates** tab is stored on the server.
  When you open **Updates** on one device, the badge clears on the others.
  To hide the count, turn off **Show unread count on Updates icon** under **Settings → Library**.
* **Default category.** Each source can have its own **Default category** for new series added from it.
  It's set on the source's own settings screen, opened from the source's menu in **Browse**.
  The choice applies to single adds and bulk adds, and it follows the source to every device on the server.
