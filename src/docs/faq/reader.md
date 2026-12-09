---
title: Reader
titleTemplate: Frequently Asked Questions
description: Reading modes, zoom, double pages, auto-scroll, fullscreen, filters, and per-series settings in the Tsumiru reader.
---

# Reader

## Which reading modes are there?

The modes are **Long strip**, **Long strip with gaps**, **Paged (left to right)**, **Paged (right to left)**, **Paged (vertical)**, Continuous horizontal (LTR, legacy), and Continuous horizontal (RTL, legacy).
The default is **Paged (right to left)**, which suits traditional manga.
Webtoon-style series open as a long strip automatically.
You can set a mode globally or per series.
See [Reader settings](/docs/guides/reader-settings).

## Why didn't a page load?

If the network is fine, the image may have failed to come through from the server.
Exiting and re-entering the reader usually fixes it.
If pages keep failing, check that your Suwayomi server is reachable.

The reader menu offers **Retry errored pages**, **Open in WebView** for the chapter on its source, and **Share chapter link** when a link is available.

## Can I pinch to zoom in the webtoon reader?

Pinch-to-zoom works in the long strip reader and in the paged modes.
**Double tap to zoom** is also on by default.
Double-tap to zoom in at the point you tapped, and double-tap again to zoom back out.
After you zoom out, double-tap resets the zoom.

The zoom settings are separate for the paged and long strip readers, so you can turn zoom off in one without changing the other.

On desktop and in the browser, hold `Ctrl` (or `⌘` on macOS) and scroll, or pinch on a trackpad, to zoom the continuous reader down to 20%.

## Can I see two pages at once?

In the paged modes, set **Page layout** to **Double pages**, or to **Automatic** to use two pages whenever the screen has room.
The settings next to it adjust the spread:

* **Split wide pages** cuts double-width scans into two pages.
* **Rotate wide pages to fit** turns them 90° instead.
* **Invert double pages** swaps the reading order.
* **Offset double spreads** shifts the pairing by one page, for spreads that start on an odd page.
  It is off by default.
* **Center margin type** adds a gutter down the middle of a spread.

Turn on **Dual page spread in landscape** to get a true spread when you rotate the device.
See [Reader settings](/docs/guides/reader-settings).

## Can I change the gap between pages in long strip?

Yes.
In **Long strip with gaps**, use the **Page gap** slider to set the space between pages.
The gap is saved per series and shared with the Suwayomi web interface.

## Can the reader scroll or turn pages by itself?

Pull down the handle at the top of the reader to open the auto-scroll bar.
In the long strip modes it is **Auto scroll**, which moves the page down on its own.
In the paged modes it is **Auto advance**, which turns one page at a time.
The − and + buttons set the pace in seconds.
On a keyboard, `Space` starts and stops auto-scroll in the long strip modes.
See [Reader settings](/docs/guides/reader-settings#auto-scroll-and-auto-advance).

## How do I save or share a page?

Long-press the page while reading.
With **Show actions on long tap** turned on, which is the default, a sheet offers **Copy**, **Open in browser**, **Share image**, and **Save to gallery**.

## Why does my screen turn off while I read?

The reader does not keep the screen on by default.
Turn on **Keep screen on** under **Settings → Reader** to stop the screen from timing out while you read.

## Can I use fullscreen?

On Windows and Linux, press `F11` to toggle fullscreen.
On macOS, press `Ctrl` + `⌘` + `F`.
You can also tap **Enter fullscreen** in the reader.
The **Toggle fullscreen** shortcut is listed under **Keyboard shortcuts**.

## Can I stop pages from preloading on mobile data?

Turn on **Load ahead only on Wi-Fi** under **Settings → Reader → Reading** to limit preloading to Wi-Fi.
This setting appears on Android and iOS only.

## Can I dim the page or read in grayscale?

Tap the gear in the reader's bottom bar to open the settings sheet, and switch to the **Custom filter** tab.
**Custom brightness** dims the reader separately from the system.
**Custom color filter** tints the page.
**Grayscale** and **Inverted** change how pages are rendered.
The sheet's backdrop turns transparent on this tab, so you see every change on the page itself.

## Can one series have its own reader settings?

The **For this series** block at the top of the in-reader settings sheet overrides the reading mode, rotation, tap zones, reader padding, and magnifier size for that series only.
The overrides are stored on your server, so they follow the series to your other devices.

## What do all the settings do?

See [Reader settings](/docs/guides/reader-settings).
