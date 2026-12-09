---
title: E-ink mode
titleTemplate: Guides
description: What E-ink mode changes on Android e-ink readers, how Tsumiru detects an e-ink screen, and how paged lists and Go to page work in Library, Browse, and Updates.
---

# E-ink mode

E-ink mode adapts Tsumiru for e-ink screens.
Turn it on with the **E-ink mode** tile at the top of **Settings → Appearance**.

## What it changes

Turning on **E-ink mode** shows a confirmation.
It changes your theme, page transitions, reader background, and page flash.
Turning it off puts those settings back the way they were before.

While E-ink mode is on:

* The app uses a flat black and white light theme with no theme animations.
  The theme, color, and pure black options are hidden in **Settings → Appearance**, along with the series page backdrop option.
* **Animate page transitions** is off.
* The reader background is set to **White**.
* **Flash on page change** is on, and the screen flashes every 6 pages.
* Library, Browse, and Updates show paged lists instead of endless scrolling.

You can change the flash settings in **Settings → Reader**, under the **E-Ink** heading, and in the reader's settings sheet.

## Screen refreshes

E-ink screens ghost when they're left to draw many pages without a full refresh.
The page flash clears that ghosting every few pages.

On devices Tsumiru recognizes as having a built-in refresh, the flash is a full screen refresh of the device.
On these devices **Flash duration** and **Flash with** are hidden, because the device controls the flash.
On other e-ink screens, the flash draws a short black or white overlay.
Use **Flash duration** to set how long it lasts, and **Flash with** to choose **Black**, **White**, or **White and Black**.

## Automatic detection

Detection runs on Android only.
Tsumiru reads the device's brand, model, and hardware, and compares them with a built-in list of known e-ink devices.

* If you haven't finished onboarding and haven't set up a server, Tsumiru turns on **E-ink mode** by itself.
* Otherwise, Tsumiru checks once and, if it finds an e-ink screen, asks **Turn on E-ink mode?** with a **Turn on** button.
  If you decline, E-ink mode stays off.
* If Tsumiru later runs on a different device, it turns **E-ink mode** off and restores your previous settings.

You can turn **E-ink mode** on or off yourself in **Settings → Appearance**.

On Boox devices, turn off freezing for Tsumiru in the Apps screen's Freeze settings, so library updates can run in the background.

## Paged lists and Go to page

With E-ink mode on, the lists in **Library**, **Browse**, and **Updates** show one page at a time.
Use the page controls at the bottom to move between pages.
Tap the page number to open **Go to page**, type a page number, and tap **Go**.
Tap **Cancel** to close it without moving.

The **Library** category tabs don't swipe while E-ink mode is on.
Use the **Refresh** button in **Library** and **Browse** to reload the list.
