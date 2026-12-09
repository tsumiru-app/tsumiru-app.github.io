---
title: Downloads
titleTemplate: Frequently Asked Questions
description: How server downloads and the download queue work in Tsumiru.
---

# Downloads

Your Suwayomi server does the downloading, not Tsumiru.
When you download chapters, Tsumiru tells the server to fetch them.
The files are stored on the server and streamed to whichever device you read on.
A download you start on your phone is also available in the desktop and web apps.

::: tip Offline reading
This page covers server downloads.
To keep chapters on your device and read them without a connection to the server, see [Offline reading](/docs/guides/offline-reading).
:::

## How do I download chapters?

* A single chapter: tap the download icon on the chapter row.
  Tap it again while it's queued to cancel, or once it's downloaded to delete it.
* A batch from a series: on the series page, tap the download button in the toolbar and choose a preset: **Next chapter**, **Next 5 chapters**, **Next 10 chapters**, **Next 25 chapters**, **Unread**, or **All**.
  **Next chapter** and **Unread** follow your preferred scanlation groups for the series.
* Hand-picked chapters: long-press a chapter to enter selection mode, then pick the ones you want.
  **Select next 10**, **Select unread**, and **Select in between** speed up the selection.
  Tap the download icon in the bottom bar.
* Whole series from the library: long-press a cover in the library to start selecting, tap any others you want, then tap **Download to server** in the selection toolbar.
  It offers the same presets as a single series, and each preset applies to every selected series separately.
  Only the chapters your server doesn't already have are queued.

Queueing a large batch asks you to confirm first.

## Can I download multiple chapters or series at once?

Tsumiru sets no limit of its own.
Your Suwayomi server controls how many downloads run in parallel, and any throttling.

## How do I manage what's downloading?

The **Downloads** screen has two tabs.
**Server** holds the server queue, and **On device** holds chapters saving to this device.
See [Offline reading](/docs/guides/offline-reading).

On phones, the **Server** tab is a single list under a **Queue** header that shows how many chapters are waiting.
The chapter being fetched shows its page count, such as *24/25 pages*, above a thin progress bar.
On this tab you can:

* Reorder an item by long-pressing its row and dragging it, or by dragging the handle on the right.
  Its menu also offers **Move to top** and **Move to bottom**.
* **Cancel** an item from its menu, or use **Cancel all for this series** to remove that series from the queue.
  A row that errored gets a **Retry** entry in the same menu.
* **Pause** or **Resume** the whole queue with the floating button on phones, or with the toolbar controls on desktop.
* **Clear download queue** removes the entire queue after you confirm.
  It appears when there are queued chapters, and it needs download permission.

On desktop, queue entries are grouped by series, with selection, reordering, search, and context menus.

The queue lives on the server, but each account usually sees the entries for its own library.
Accounts with user-management access can also manage other entries.
These appear under **Not in your library** when **Only my downloads** is off.
The on-device queue belongs to each device, and you can pause and resume it too.

## Can Tsumiru download new chapters automatically?

In **Settings → Downloads → Server → Auto-download**, turn on **Download new chapters**.
Set **Chapter download limit** to cap how many new chapters are downloaded.

Turn on **Ignore automatic chapter downloads for entries with unread chapters** to skip series you are behind on.
Turn on **Ignore re-uploaded chapters** to ignore chapters that a source has uploaded again.

Under **Categories**, tap a category to cycle it through include and exclude.
Excluded categories take priority over included ones.

Tsumiru also tops up the series you keep on your device.
After every library update, it fetches new chapters for kept series and removes older chapters that the keep rule no longer covers.
See [Offline reading](/docs/guides/offline-reading).

## Can it download ahead while I read?

Under **Settings → Downloads → Server → Download ahead**, turn on **Auto download while reading** and set **Number of unread chapters to download**.
This fetches chapters to the server.
It is separate from the on-device keep rules used for [offline reading](/docs/guides/offline-reading).

## Why did a download stop or fail?

Downloads run on the server, so a failure usually means the server lost access to the source, or Tsumiru lost its connection to the server.
Confirm that your Suwayomi server is running and reachable, then tap **Retry** on the item in the Downloads screen.

## Where are downloaded files stored?

On the server, in the folder set under **Settings → Downloads → Server → Download location**.
Tsumiru shows your series and chapters from the server's metadata, so you have no local files to manage on your device.
