---
title: Tracking
titleTemplate: Guides
description: Connect AniList, MyAnimeList, and other trackers your Suwayomi server supports, and keep them updated as you read.
---

# Tracking

Tsumiru can update your reading trackers as you read.
Connect the trackers your Suwayomi server supports, bind one to a series, and Tsumiru keeps its chapter count in step with what you read.

The trackers themselves are configured on your server.
Tsumiru signs in to them through the server and works from the series page, so any tracker your server supports, such as AniList or MyAnimeList, is available here.

## Sign in to a tracker

Open **Settings → Tracking** and tap the tracker under **Trackers**.
Each one opens its own login in your browser.
Approve it, and Tsumiru reconnects with the tracker linked.

You sign in once per tracker.
A connected tracker stays available for any series in your library.

## Bind a tracker to a series

On a series page, tap **Tracking**.
Search for the matching entry and tap **Track** to bind it.
Tap **Track privately** to bind it as a private entry.
You can bind more than one tracker to the same series.

Once bound, the tracking panel shows the record and lets you edit it:

* **Status**: your status on the tracker, using the options it offers.
* **Score**: your rating, on the tracker's scale.
* **Chapters read**: your progress, shown against the tracker's total when it has one.
  Tap it to set the count by hand.
* **Start date** and **Finish date**.

Use **Change entry** to bind a different entry, or **Remove tracking** to unbind.
Removing offers to delete the entry from the tracker too.

## Progress updates as you read

Two toggles under **Settings → Tracking** control when Tsumiru pushes your progress:

* **Update progress after reading** sends the chapter count when you finish reading a chapter.
* **Update progress when marking as read** sends it when you mark a chapter read yourself.
  It does not apply to bulk mark as read, from the library or the updates list.

Chapters you read with no connection are sent to your trackers the next time you reconnect to the server.

## Migrating a series

Tracker links move to the new entry only when **Migrate tracking** is on in the **Data to migrate** options.
It is off by default.
See [Migrate manga between sources](/docs/guides/source-migration#data-to-migrate).
