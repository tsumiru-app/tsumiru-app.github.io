---
title: Migrate manga between sources
titleTemplate: Guides
description: Move a series, or a whole source's worth of series, to a different source when one dies or breaks, carrying your read chapters, categories, and more.
---

# Migrate manga between sources

Migration moves a series in your library from one source to another, for example when a site shuts down, an extension breaks, or another source has better scans.
Your place in the series comes with it.
The new entry takes over the reading progress, categories, and reader settings.

Moving one series and clearing out a dead source follow the same flow.
Pick where the series should go, review the matches, then migrate or copy.

## Start a migration

There are three ways in:

* One series: open it and tap **Migrate**.
  On a phone, it's in the ⋮ menu.
  On a tablet or desktop, it's the swap-arrows button.
* A selection: select several series in your library and choose **Migrate**.
* A whole source: open **Browse → Migrate** and choose a source, then select its series.
  Use **Show obsolete only** to find sources whose extensions are gone.
  On desktop, sources and series appear side by side.
  Select the series and tap **Migrate {count} series**, with the count of series you selected.

## Choose the target source

On a phone, the **Select sources** screen opens first.
On desktop, the **Sources and options** panel comes before **Review matches**.
Original sources are excluded from the destinations.

Move the sources you want to search from **Available** into **Selected**.
The **Select pinned**, **Select enabled**, **Select all**, and **Select none** shortcuts speed this up.
Tsumiru searches the selected sources in the order you picked them, looking for a match to each series.
Tap **Continue**.

The search step has these options:

* **Extra search query** adds text to every title before searching.
* **Advanced search mode** breaks each title into keywords for a wider search.
* **Hide entries with no match** and **Hide entries without new chapters** trim the list to what's worth moving.

## Review the matches

The list shows each series next to the match Tsumiru found, with that match's **Latest chapter**.
Where nothing matched, the entry reads **No match found**.
Tap that entry to **Search manually**, or to **Skip** it.

Run the whole list from the toolbar with **Migrate** or **Copy**.
Handle one entry at a time from its menu with **Migrate now** or **Copy now**.

* **Copy** adds each series on the new source and keeps the original.
* **Migrate** moves each series to the new source and removes the original.

Copy first if you want to check the new source before you drop the old one.

::: warning No undo
**Migrate** removes the original entry, and Tsumiru can't undo that.
Double-check the target, or use **Copy** and remove the old entry yourself once you're happy with the new one.
:::

## Data to migrate

The gear on the migration list opens **Data to migrate**.
It decides what moves with each series.

* **Migrate chapters** is on by default.
  It carries your read status, last-read page, and bookmarks, matched to the chapters on the new source.
* **Migrate categories** is on by default.
  The new entry joins the old entry's categories.
* **Migrate tracking** is off by default.
  It moves your tracker links (AniList, MyAnimeList, and others) to the new entry.
* **Reader settings** is on by default.
  It carries the series' per-series reader overrides.
* **Keep-offline rule** is on by default.
  It carries the series' offline download rule.
* **Migrate downloads** is off by default.
  It carries downloaded files on this device over to the new entry where they match.
  Leave it off to download fresh copies from the new source.
* **Delete downloads of current entry after migration** is off by default.
  Turn it on to delete the old entry's downloads once its migration finishes.

Notes on a series carry over with it.

If your reading progress has no match on the new source, Tsumiru stops that series and shows why.
Chapters with progress must match before a migration can remove the original.
The same applies when the new source returns no chapters or can't load them.
Use **Retry** after fixing the cause, or use **Copy** to keep both entries.
