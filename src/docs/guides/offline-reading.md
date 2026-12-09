---
title: Offline reading
titleTemplate: Guides
description: Download chapters to your device and keep reading with no server and no connection.
---

# Offline reading

Tsumiru can keep chapters on your device so you can read them with no connection to your Suwayomi server.
The sources still come from Suwayomi.
Offline reading stores the pages on your device, so the app doesn't need to reach the server while you read.

This is separate from [server-side downloads](/docs/faq/downloads).
A server download tells your Suwayomi server to fetch a chapter and keep it on the server.
An offline download copies that chapter onto this device.
A chapter has to be downloaded on the server before it can be saved to your device.
If it isn't, Tsumiru queues the server download for you.

::: tip Where it works
Offline reading is available on the Android, iOS, Windows, macOS, and Linux apps.
It is not available on the web app, which always reads from the server.
:::

## Getting chapters onto your device

There are two ways to save chapters offline.

### Keep a whole series offline

On a series page, tap **Offline** to choose a keep rule.
Tsumiru keeps the matching chapters on your device and checks for new matches after each library update.

* **Keep next 5 unread**, **Keep next 10 unread**, or **Keep next 25 unread**: download the next unread chapters after your furthest-read position.
  Unread chapters already on the device stay there, even if they fall outside that window.
* **Keep all unread**: every unread chapter.
* **Keep all chapters**: every chapter in the series.

To stop keeping a series offline, open the same sheet and choose **Remove downloads**.
That clears the rule and deletes the series' chapters from the device.
To drop the rule but keep the files, open **Downloads → On device**.
Each series there offers **Stop keeping** or **Stop keeping & delete files**.
Your server library is untouched either way.

### Save individual chapters

Each chapter that is downloaded on the server has a save button on the chapter list.
Tap it to save that chapter to your device.
Tap the filled checkmark to remove the device copy.

Manual saves are pinned.
Keep rules, storage limits, and age cleanup don't remove pinned chapters.
They stay until you remove them yourself, or until you use a command that deletes device downloads.

## Reading the chapter list

A chapter row shows its device state with one of these icons:

| Icon | Meaning |
| --- | --- |
| Arrow circle | Not on this device. Tap to save it offline. |
| Progress indicator | Queued or downloading to this device. Tap to cancel. |
| Filled checkmark | Saved on this device. Tap to remove the device copy. |
| Error icon | The save failed. Tap to retry. |

## Reading when the server is offline

When Tsumiru can't reach your server, it falls back to what's stored on the device:

* Opening a saved chapter reads the pages straight from the device, with no network needed.
* Your reading progress is saved locally and sent to the server when you reconnect.

If the library is still trying to connect, a **View offline** button appears when there are downloads to show.
Tap it to go straight to your downloaded library.
While you stay in the offline view, a banner keeps a **Go online** action in reach.

Chapters you haven't saved offline aren't available until the server is reachable again.

To see only what you can read offline, open the library **Filter** and turn on **On device**.

## Managing storage

The **Downloads** screen has two tabs.
**Server** shows what your Suwayomi server is downloading, and **On device** shows what's stored locally.
The **On device** tab shows **Storage used** and a row for each series with its chapter count and size.
Select a series to see its chapters, split into **Downloading / queued**, **Downloaded**, and **Failed**.
Each chapter has a **Remove from device** button, and a failed chapter has a **Retry** button.
You can **Pause** and **Resume** the on-device download queue from the same screen.

To configure offline storage, go to **Settings → Downloads** and open the **On device** tab:

* **Storage used**: how much space your offline chapters take up.
* **Remove all downloads**: clears every offline chapter from this device, including chapters saved manually.
  Your server library and server downloads are untouched.
* **Simultaneous downloads**: how many chapters download at once, from 1 to 8.
  The default is 2.
  Lower it on a slow or metered connection.
* **Download over Wi-Fi only**: on by default, so downloads don't use mobile data.
  Turn it off to allow downloads on any connection.
* **Download new chapters in the background** (Android only): fetch new chapters for series you keep offline without opening the app.
  Turning it on shows two more settings:
  * **Check interval**: how often the background check runs: 1, 2, 3, 6, 12, or 24 hours.
    The default is 6 hours.
    It's the same schedule as the new-chapter check in [Notifications](/docs/guides/notifications), so changing it in either place changes both.
  * **Download files in the background**: when off, background checks only find and queue new chapters.
    Files download the next time you open the app.

### Keeping storage in check

Three optional settings keep offline storage from growing without limit.
All three are off by default, and none of them removes chapters you've pinned by hand.

* **Delete finished chapters while reading**: remove an auto-kept chapter once you finish it.
  The delete waits until you close the reader, so a chapter never disappears mid-session.
  The setting names how far back to keep, from **Last read chapter** through **Fifth to last read chapter**.
  Choose **Second to last read chapter** or further back, and a **Keep recently-read chapters downloaded** toggle appears.
  Turn it on to re-download any of those chapters that go missing from the device.
* **Limit offline storage**: set a ceiling, 2000 MB by default.
  When you go over it, the oldest auto-kept chapters are removed first.
* **Auto-remove old downloads**: delete auto-kept chapters older than a set age, with **Keep downloads for** set to 30 days by default.

## Downloading in the background

On Android, offline downloads keep running when Tsumiru is in the background or closed.
A notification titled Downloading chapters shows progress.
It clears itself when the batch finishes, and a **Downloads complete** notification tells you the batch is done.
Turn download notifications on or off under **Settings → Notifications**, with **Download notifications**.

If your connection drops mid-batch, downloading pauses and resumes when you're back online.
When Android won't let a download run, the **On device** tab shows a banner with the reason.
Two banners you may see are **Waiting for Wi-Fi.** and **No connection. They'll resume when it's back.**
Tap **Retry** on the banner to start the queue again.

The first time you download in the background, Android may ask you to exempt Tsumiru from battery optimization, so it doesn't pause long batches.
