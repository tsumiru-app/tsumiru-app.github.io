---
title: Notifications
titleTemplate: Guides
description: Get notified when your followed series get new chapters, when offline downloads finish or fail, and when an app or extension update is available.
---

# Notifications

On Android, Tsumiru can check for new chapters and post alerts while the app is closed.
Notification controls are under **Settings → Notifications**.

## New chapters

**New chapter notifications** tell you when series in your library get new unread chapters.
Tsumiru checks on a schedule and groups the results by series, so ten new chapters across three series produce three notifications.

A new chapter is one that the server fetched since the last check.
Tsumiru doesn't notify you again about a chapter it has already reported.
Chapters from scanlator groups that your series' chapter list hides are skipped, so you aren't notified about groups you have filtered out.

Each notification has three actions: **Mark as read**, **View chapters**, and **Download**.
**Download** queues the chapters for offline reading.

Turn off **New chapter notifications** if you'd rather check for updates yourself.
When it's off, the checking controls below are hidden.

## Downloads, updates, and errors

The other alerts each have their own switch:

* **Download notifications**: a **Downloads complete** notification when an offline batch finishes, and a **Download failed** notification if some chapters couldn't be downloaded.
* **App update notifications**: when a newer Tsumiru release is available.
  This switch isn't shown on builds from Google Play.
* **Extension update notifications**: when your installed extensions have updates waiting.

## Tuning the checks

The checks use these settings, which appear while **New chapter notifications** is on:

* **Check interval**: how often Tsumiru looks for new chapters: 1, 2, 3, 6, 12, or 24 hours.
  The default is 6 hours.
  The same setting appears under **Settings → Downloads → On device**, nested under **Download new chapters in the background**, so changing it in either place changes both.
* **Only on Wi-Fi**: skip the check on mobile data.
* **Only while charging**: skip the check unless the device is plugged in.
* **Check now**: run a check immediately instead of waiting for the interval.
* **Hide notification content**: show only a count, not titles or covers, on your lock screen.

::: tip Timing
Checks run periodically, not instantly.
Some devices restrict background updates to save battery.
If notifications seem late or missing, exempt Tsumiru from battery optimization in your system settings.
:::
