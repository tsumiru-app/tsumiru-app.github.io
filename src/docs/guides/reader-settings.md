---
title: Reader settings
titleTemplate: Guides
description: Where each reader setting lives, its default, and what it does, covering reading modes, page layout, zoom, color filters, and per-series overrides.
---

# Reader settings

Reader settings live in two places.

* **Settings → Reader** holds the defaults that apply to every series.
* Inside the reader, the gear in the bottom bar opens a settings sheet with three tabs: **Reading mode**, **General**, and **Custom filter**.

Changes in the sheet apply as you make them.
The **For this series** block at the top of the **Reading mode** tab overrides settings for the series you are reading only.
Per-series overrides are stored on the server, so they follow the series to your other devices.

## Reading modes

Pick a mode from the **Reading mode** chips in the sheet:

* **Long strip**: continuous vertical scroll with no gaps, best for manhwa and webtoons.
* **Long strip with gaps**: continuous vertical scroll with a gap between pages.
* **Paged (left to right)**: one page at a time, turning left to right.
* **Paged (right to left)**: one page at a time, in traditional manga order.
* **Paged (vertical)**: one page at a time, turning vertically.
* **Default**: follow your global default (when set for a series).

The default is **Paged (right to left)**.
With **Auto reading mode** on, which is also the default, manhwa, manhua, and webtoons open in the long strip reader.
On the final chapter of a long strip, the end card reads **There's no next chapter**.

**Settings → Reader** also offers two legacy modes that don't appear as chips in the sheet: **Continuous horizontal (LTR, legacy)** and **Continuous horizontal (RTL, legacy)**.
Both scroll pages sideways in one continuous strip.
A series set to either shows a single **Continuous horizontal (legacy)** chip in the sheet until you pick another mode.

## Gaps between chapters

When chapters are missing from the source, the chapter list shows a row such as Missing 3 chapters.
When you read across one of these gaps, the reader warns that it is skipping chapters, which may be missing from the source or filtered out.
The warning counts only the chapters skipped in your direction of travel.

## For this series

The **For this series** block overrides the global default for the current series only:

* **Reading mode**: the chips above.
* **Rotation**: lock or free the screen orientation for this series: **Default**, **Free**, **Portrait**, **Landscape**, **Locked portrait**, **Locked landscape**, or **Reverse portrait**.
* **Tap zones**: the tap layout for paging: **Default**, **L shaped**, **Kindle-ish**, **Edge**, **Right and left**, or **Disabled**.
  **Default** uses **Right and left** for the horizontal paged and continuous modes, and **L shaped** for the others.
* **Invert tap zones**: flip the tap directions: **None**, **Horizontal**, **Vertical**, or **Both**.
  This row is hidden while tap zones are **Disabled**.
* **Reader padding**: side margins so pages aren't edge to edge.

Below that block, the tab shows the settings for the reader the current mode uses, under a **Paged** or **Long strip** heading.
These are the same settings as in **Settings → Reader**.

## Paged modes

The **Paged** group controls the paged modes:

* **Scale type**: how each page fits the screen: **Fit screen**, **Fit width**, **Fit height**, **Original size**, **Smart fit**, or **Stretch**.
* **Page layout**: **Single page**, **Double pages**, or **Automatic**, which shows two pages side by side when the screen has room.
* **Center margin type**: add a gutter down the middle of a spread: **None**, **Double pages**, **Wide pages**, or **Double and wide**.
* **Split wide pages**: cut a double-width scan into two screen-sized halves.
  **Invert split pages placement** swaps which half you see first.
* **Rotate wide pages to fit**: turn a wide page 90 degrees so it fills the screen.
  **Invert rotation of wide pages** rotates it the other way.
* **Invert double pages**: swap the left and right order of a double-page layout.
* **Offset double spreads**: start double spreads on an odd page.
  The `O` key toggles it.
* **Dual page spread in landscape**: show a true two-page spread when the device is in landscape.
* **Crop borders**: trim the empty margins around pages.
* **Smaller tap zones**: shrink the page-turn tap areas.
* **Animate page transitions**: animate page turns instead of snapping.
  On Android, the system Remove animations setting makes page turns and double-tap zoom instant whatever you choose here.
* **Auto advance interval**: the pace for hands-free page turning.
  See [auto-scroll and auto-advance](#auto-scroll-and-auto-advance).
* **Pan wide images**: pan across a page that's wider than the screen instead of shrinking it.

### Zoom

* **Double tap to zoom**: on by default.
  Double-tap to zoom in at the point you tapped, and double-tap again to zoom back out.
* **Pinch to zoom**: on by default.
* **Disable zoom in** and **Disable zoom out**: turn off zooming in that direction.
  The long strips offer only **Disable zoom out**.

On desktop and web, Ctrl + scroll, or ⌘ + scroll on macOS, zooms the long strip readers when **Pinch to zoom** is on.
The continuous readers can zoom out to 20% on desktop and web and to 50% on phones and tablets.

## Long strips

The **Long strip** group covers the continuous modes: **Long strip**, **Long strip with gaps**, and both legacy continuous horizontal modes.

* **Long strip scale**: how the strip fits the window: **Fit screen**, **4:3**, **3:2**, **16:9**, **20:9**, or **Original size**.
  **Original size** shows pages at their true size instead of stretching them to fit.
* **Maximum width**: cap how wide the strip can grow, as a percentage (**%**) of the window or a fixed width in pixels (**px**).
  The default is 100%.
  The option **Full width** removes the cap.
* **Page gap**: the space between pages in **Long strip with gaps**.
  The setting is saved per series and shared with the web interface.
* **Crop borders**: trim page margins.
* **Smaller tap zones**: shrink the page-turn tap areas.
* **Smooth Auto Scroll**: on by default.
  It makes auto-scroll a continuous glide.
  Turn it off for a fixed jump at each interval.
* **Auto scroll interval**: the pace for hands-free scrolling.
* **Scroll distance**: how far each key press scrolls: **Tiny**, **Small**, **Medium**, or **Large**.
  The default is **Large**.
* **Animate page transitions**: animate page jumps instead of snapping.
  On Android, the system Remove animations setting makes page jumps and taps instant whatever you choose here.

## Auto-scroll and auto-advance

Pull down the handle at the top of the reader to open the auto-scroll bar, then turn it on.

* In the long strip modes it's **Auto scroll**, and the page glides down on its own.
* In the paged modes it's **Auto advance**, and the page turns one step at a time.

The − and + buttons set the pace in seconds per step, from 1 to 30.
Long strips start at 3 seconds and paged modes at 5 seconds.
Each keeps its own pace, and the same values appear in the settings sheet as **Auto scroll interval** and **Auto advance interval**.
Auto-scroll stops when you scroll or swipe by hand, when you switch away from the app, and when there are no more pages.

On a keyboard, `Space` starts and stops auto-scroll in the long strip modes, and `=` and `−` change the pace.

## General tab

The sheet's **General** tab holds the display and behavior settings that also appear in **Settings → Reader**:

* **Background color**: **Black**, **Gray**, **White**, or **Auto**.
* **Show page number**: on by default.
  Overlay the current page number while you read.
* Seekbar: **Left-handed vertical seekbar** moves the vertical seekbar to the left.
  **Show vertical seekbar in landscape** keeps it vertical in landscape.
  **Force horizontal seekbar** makes it horizontal everywhere.
* **Fullscreen**: on by default.
  Hide the system bars while you read.
  **Show content in cutout area** lets pages extend into the camera cutout, and it appears only while **Fullscreen** is on.
* **Keep screen on**: off by default.
  Keeps the screen awake while you read.
* **Show actions on long tap**: on by default.
  Long-press a page for **Copy**, **Open in browser**, **Share image**, and **Save to gallery**.
* **Always show chapter transition**: on by default.
  Show the between-chapters transition page every time.
* **Flash on page change**: off by default.
  Flash the screen on page turns, which helps clear ghosting on e-ink screens.
  The default flash interval is every page.
  **Flash duration**, **Flash every** (1 to 10 pages), and **Flash with** (**Black**, **White**, or **White and Black**) tune it.
* **Auto reading mode**: on by default.
  Opens manhwa, manhua, and webtoons in the long strip reader.

## Custom filter tab

On the **Custom filter** tab the sheet becomes transparent so the page stays visible, and each change previews live:

* **Custom brightness**: a reader-only brightness level, independent of the system slider.
* **Custom color filter**: tint the page with the **Red**, **Green**, **Blue**, and **Alpha** sliders.
  Pick a **Color filter blend mode**: **Default**, **Multiply**, **Screen**, **Overlay**, **Dodge / Lighten**, or **Burn / Darken**.
* **Grayscale**: render pages in black and white.
* **Inverted**: invert page colors.

## Only in Settings → Reader

Some settings live only on the global screen:

* **Tap zones** and **Invert tap zones**: the global tap-zone defaults, set separately in the **Paged** and **Long strip** groups.
  The per-series versions are in the sheet.
* **Show tap zones overlay**: off by default.
  Briefly shows the tap layout when you open a chapter.
* **Swipe toggle**: swipe to change chapter.
  **Last page swipe** limits that swipe to the last page.
* **Volume keys**: turn pages with the volume keys, with **Invert volume keys** to reverse them.
  Android only.
* **Reader initial overlay**: off by default.
  Shows the title and quick settings when you open a chapter.
* **Reading feedback toasts**: on by default.
  Turn it off to hide messages such as "loading next chapter" and "no more chapters".
* **Ignore safe area**: on by default.
  Lets content extend into the notch and home indicator areas.
  Android and iOS only.
* **Load ahead only on Wi-Fi**: on by default.
  Loads only the pages near the one you are reading when you are on mobile data.
  Android and iOS only.
* **Mouse wheel scroll speed**: sets how far the mouse wheel scrolls in the reader.
  Desktop and web only.

The page number, chapter-skip buttons, bookmark toggle, and settings gear are in the reader's bottom bar.
Tap the page to show or hide the overlay.
