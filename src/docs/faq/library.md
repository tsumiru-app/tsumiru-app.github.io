---
title: Library
titleTemplate: Frequently Asked Questions
description: Sorting, filtering, searching, and updating your Tsumiru library, plus History, Updates, duplicates, and covers.
---

# Library

## How do I sort, filter, and change the layout?

Tap the organizer icon in the Library toolbar.
It has five tabs.

* **Filter**: **Downloaded**, **Started**, **Bookmarked**, **Completed**, **Lewd**, and **Duplicate chapters** use **Any**, **Yes**, or **No**.
  **Storage** uses **Any**, **On device**, or **Remote**, and **Read status** uses **Any**, **Unread**, or **Read**.
  Below these rows, set a **Minimum rating**, or include and exclude **Categories**, **Tags**, **Status**, and **Source**.
  **Tracked** filters by connected tracking services.
* **Sort**: **Alphabetical**, **Rating**, **Total chapters**, **Last read** (the default), **Last update**, **Unread**, **Latest chapter**, **Chapter fetch date**, **Date added**, **Tracker score**, or **Random**.
  Each sort runs in ascending or descending order.
* **Display**: pick a layout from **List**, **Descriptive list**, **Compact grid**, **Comfortable grid**, or **Cover-only grid**.
  The grid layouts have column-count sliders for portrait and landscape, and a **Grid style** row.
  **Uniform** crops every cover to the same cell.
  **Non-uniform** keeps each cover's shape with the rows still aligned.
  **Staggered** packs each column independently.
  The list layouts have a **List size** slider instead.
  The tab also has **Limit titles to 2 lines** and **Outline on covers** toggles.
* **Badges**: set the **Unread badge** style to **Show count**, **Show plain badge** (a badge with no number), or **Hide**.
  Turn the **Downloaded**, **On device**, **Read progress bar**, **Continue reading button**, **Source icon**, and **Language** badges on or off.
  Drag badges in **Badge layout** to reorder them, and tap the arrow to move one to the other corner of the cover.
* **Group**: keep the **Default** category tabs, group **By tag**, **By source**, **By status**, **By track status**, or **By language**, or pick **Ungrouped** for one flat tab.
  **Group display** shows groups as **Tabs** or as **Section headers** in one continuous scroll.
  The tab options are here too, including **Show All tab** and the item counts.

**Open random entry** picks a series from the current category or group, using your current search and filters.

On desktop, the library tab strip also has a cover size slider.
The default cover size is set in **Settings → Appearance → Manga grid size**.
See [Settings](/docs/faq/settings#how-do-i-change-the-theme).

## What is the All tab?

When you have more than one category, the **All** tab combines every visible category into one view.
Turn off **Show All tab** in the organizer's **Group** options to hide it.

While you search or filter, Tsumiru hides category tabs that have no matching series.
Turn on **Show empty categories during search/filtering** in **Settings → Library** to keep those tabs visible.

## How do I search my library?

The library search box accepts field filters as well as plain text.
Type `key:value` to filter by a field, and combine as many filters as you like:

* `tag:seinen` matches a source tag or one of your own tags, exactly.
* `genre:action` matches a source genre.
* `author:oda` matches the author, and `artist:` matches the artist.
* `status:ongoing` also accepts `completed`, `hiatus`, or `cancelled`.
* `source:mangadex` matches the source name.
* `tracked:true` matches any tracked series, and `tracked:anilist` matches one tracker.
* `rating:>=4` matches your own rating.
  You can also use `<=`, `>`, `<`, or `=`.
* `unread:true` and `downloaded:true` match series with unread or downloaded chapters.

Wrap multi-word values in quotes, such as `tag:"slice of life"`.
Put a leading minus sign before a term to exclude it, such as `-tag:dropped`.
Use a group to match either of two terms, such as `{genre:action|genre:romance}`.
Plain words without a `key:` still search titles, authors, genres, and tags.
The question mark beside the search box opens the same tips in the app.

Under **Settings → Library**, **Fuzzy search** allows approximate text matches.
**Ignore filters when searching** lets a search find entries that your active library filters would otherwise hide.

To keep the search box in view, turn on **Persistent search bar** in **Settings → General**.
It sits below the app bar and stays at the top as you scroll, instead of hiding behind the search icon.

## Where do I see what I've read?

The **History** tab lists your recently read chapters, grouped by day with the newest first.
Use its search box to find something you read a while ago.
A history entry's menu offers **View manga** to jump back to the series.

On tablets and desktop, **History** sits in the main navigation between **Updates** and **Browse**.
On phones, **History** sits under **More**, unless you turn on **Show History in navigation bar** under **Settings → Appearance**.
While [incognito mode](/docs/faq/settings#does-tsumiru-have-an-incognito-mode) is on, nothing is added to History.

History covers everything you've read on the server, including series you have since removed from your library.
The filter icon narrows the list with the same chip rows as the library.
The rows are **Series** (**Unfinished** or **Finished**), **Read status** (**Unread** or **Read**), and **Library** (**In library** or **Not in library**).

## Can library entries jump to my next chapter?

Turn on the **Continue reading button** in the organizer's **Badges** tab.
It is off by default.
Each entry then gets a button that opens your next unread chapter, without going through the series page first.

## What happens when a source site is down?

If a source can't be reached but your server is up, Tsumiru shows the chapters already stored on your server instead of an empty list.
You can keep reading what is there.

Opening a series also checks the source for new chapters by default.
That check can be slow when a source is struggling.
To make opens faster, turn off **Refresh chapters from source** in **Settings → Library**.
Tsumiru then shows the chapter list from your server, and checks the source only when you refresh by hand.

## How do I update my library?

From the Library or Updates overflow menu, choose **Global update** to refresh everything, or **Category update** to refresh only the category you are viewing.
Updating runs as a job on your server, and Tsumiru starts it and shows the progress.

You can also turn on **Automatic updates** in **Settings → Library** to refresh on an interval.
Turn on **Automatically refresh metadata** to pull new covers and details during updates.

## Why is the update skipping some entries?

In **Settings → Library → Skip updating entries**, you can skip entries:

* **With completed status**
* **That haven't been started**
* **With unread chapter(s)**

Skipping cuts down on unnecessary requests.

## Where can I find failed library updates?

From the Library or Updates overflow menu, open **Library update errors**.
The count stays visible even when it is zero.
The screen lists each series that failed during the latest library update.
Open a series to inspect it, or tap **Migrate** if its source has stopped working.
Pull down to refresh the list after the server state changes.

This screen does not retry the update.
Run **Global update** or **Category update** again after you fix the source or the connection.

## Where do I see recently updated chapters?

The **Updates** tab lists newly fetched chapters, grouped by date with the newest first.
Select chapters there to run bulk actions.
On desktop, choose a cover grid or a list grouped by day, with chapters grouped by series.

On phones, the organizer sheet has **Filter** and **Display** tabs.
Desktop has separate Filter and Display controls.
**Chapter grouping** is under **Display**.
**Disabled** lists every chapter separately, **Collapsed** folds each series group shut, and **Expanded** folds them open.
The default is **Collapsed**.

The filters are **Downloaded**, **Started**, and **Bookmarked**, each set to **Any**, **Yes**, or **No**, and **Read status**, set to **Any**, **Unread**, or **Read**.
A **Categories** filter limits the list to the categories you pick.

Chapters from groups hidden in a series' chapter list do not appear in **Updates**.
Chapters that a series already had when you added it to your library do not appear either.

When you have new chapters, a badge on the **Updates** tab shows the count.
The badge syncs across your devices and clears when you open the tab.
To hide it, turn off **Show unread count on Updates icon** in **Settings → Library**.

## What is Upcoming?

Open **Upcoming** from **Updates** to see predicted next-release dates for your library.
Predictions use each series' recent update pattern, so they are estimates rather than guarantees.
Completed series are excluded.

On desktop, switch between **Week** and **Month** views, and use **Show past releases** to include earlier releases.
If no predictions appear yet, your library may need more chapter history.

## Can each series sort its chapters its own way?

Yes.
On a series page, open the chapter organizer and switch to the **Sort** tab.
Pick **By source**, **By chapter number**, **By upload date**, **By fetched date**, or **Alphabetically**, and choose the direction.
The choice is saved on the server, so it follows the series to your other devices and to the Suwayomi web interface.
**Alphabetically** is the only order that the web interface does not share.

## How do I select every chapter below one chapter?

On a series page, long-press a chapter and choose **Select below**.
Tsumiru extends the selection through every chapter below it in the current sort order.
You can then apply a bulk action, such as marking the selection as read.

## Can I sync between devices?

Your library, read progress, bookmarks, categories, per-series reader settings, and server download state live on your Suwayomi server.
On servers with accounts, library state is shared between devices signed in to the same account.
Servers without accounts use the shared server state.
Sort, filter, and display choices stay on each device.

## How do I handle duplicate chapters from the same series?

When several scanlation groups post the same chapters, open the series' **Filter** and set **Preferred groups**.
Check the groups you trust, in the order you prefer them.
Tsumiru shows one copy of each chapter from your top-ranked group, and falls back to the next group for chapters your top pick did not release.

Leave **Preferred groups** on **No preference** to see every copy.
Turn on **Show all versions** to bring back every group's copy.

Finishing a chapter also marks its copies from other groups as read.

## Does Tsumiru catch duplicate series?

When you add a series whose name closely matches one already in your library, a **Possible duplicates** dialog appears first.
You can open the existing entry, [migrate](/docs/guides/source-migration) the new one into it, or add it anyway.
When a tracker confirms that it is the same title, the match is labeled Same AniList entry, or the label for another tracker, so you know the two are the same series.

### Batch adds from Browse

Adding a batch works the same way, but pauses on each likely duplicate with **Allow all**, **Skip it**, and **Skip all**.
It finishes with a summary of how many series were added and how many were skipped.

### Duplicates already in your library

Open **Scan for duplicates** from the library overflow menu, or go to **Settings → Library → Duplicated entries**.
Turn on **Check description** to also match on the synopsis.
Select the entries you want to remove, then remove them.
Offline, the scan can only match by title.

::: warning
Removing an entry here removes it from your library and deletes its downloaded chapters on this device.
:::

## Can Tsumiru suggest similar titles?

A series' details page shows a **Suggestions** row of similar titles.
**See Recommendations** opens a full screen of them.
The suggestions come from public manga databases: AniList, MyAnimeList, MangaDex, MangaUpdates, and Comick.
Tsumiru queries them directly with the series' title.
See the [privacy policy](/privacy/) for what is shared.

The browser version uses AniList only.
Native apps can query all the listed providers.

The row is on by default.
Turn off **Show recommendations** in **Settings → Appearance** to hide it.
Turn on **Recommendations in overflow** to move the row into the overflow menu instead.

## Can I change a series cover?

Open the cover on a series page and choose **Edit cover**.
Search your sources, or choose a cover from AniList, MyAnimeList, Kitsu, or MangaUpdates where they are available.
You can also paste an image link into **Thumbnail url**, select the image, and tap **Save**.
Browser builds offer AniList and Kitsu alongside the source results.

The cover viewer offers **Share** and **Save** on Android and iOS.
**Delete** removes a custom cover and returns the series to its server cover.
To reset every series, use **Remove custom covers** under **Settings → Advanced**.

Custom covers show in Tsumiru on all your devices.
They do not change covers in other Suwayomi clients.

## Why were some chapters marked unread again?

If a source changes a chapter's URL, the server treats it as a new chapter, so it can reappear as unread.
This is expected when a source reorganizes its content.
