---
title: General
titleTemplate: Frequently Asked Questions
description: What Tsumiru is, how it connects to your server, updates, extensions, tracking, and translations.
---

# General

## What is Tsumiru?

Tsumiru is a multiplatform client app for a Suwayomi server, also known as Tachidesk.
It runs on Android, iOS (through [sideloading](/docs/guides/install-ios)), Windows, macOS, Linux, and the web.
You run your own Suwayomi server, and Tsumiru connects to it so you can browse, read, and manage your library on all your devices.

## How do I connect Tsumiru to my server?

Use the first-run setup wizard.
On the same Wi-Fi, tap **Search my network**.
It scans ports 4567 to 4570, and if it finds several servers, you pick one.

Otherwise, type the address.
The host is enough, such as `192.168.1.10` or `suwayomi.mydomain.com`.
Then tap **Test connection**.
Tsumiru works out the scheme and port, tries Suwayomi's default port, 4567, first, and detects whether the server needs a sign-in.
Add a port if you use a custom one, such as `192.168.1.10:4568`.

If Tsumiru says it reached something but could not confirm that it is Suwayomi, you have likely hit the wrong port.
See [Common issues](/docs/guides/troubleshooting/common-issues).
The full walkthrough is in the [getting started guide](/docs/guides/getting-started).

## Can I use Tsumiru in a browser through my server?

Yes.
When your Suwayomi server serves Tsumiru as its web interface, Tsumiru opens its own login page for that server.

## How do I update Tsumiru?

On Android APK builds, Windows, and Linux AppImage builds, Tsumiru can install updates from GitHub releases.
See [Updating](/docs/guides/updating).

## Where do sources and extensions come from?

Extensions live on your Suwayomi server, but you manage them from Tsumiru.
Use **Browse → Extensions** to install, update, and uninstall extensions.
They install onto the server, so every connected client gets them.
Extension stores are managed under **Settings → Browse → Extension stores**.
See the [Browse guide](/docs/guides/browse-and-extensions) for details.

## Can I track my reading with AniList or MyAnimeList?

Connect the trackers your Suwayomi server supports, then bind one to a series.
Tsumiru keeps its progress updated as you read, including chapters you read offline.
See [Tracking](/docs/guides/tracking).

## Can I help translate Tsumiru?

Yes.
Translations are done on [Hosted Weblate](https://hosted.weblate.org/projects/suwayomi/suwayomi-tsumiru/).
Pick your language and suggest or fix strings, with no coding needed.
New translations reach the app in the next release.

## Can I read light novels?

No.
Tsumiru reads images only, so it does not support light novels.

## Can I stream anime?

No.
Tsumiru does not stream anime.

## What's a fork?

A fork is a copy of an open-source app that develops in its own direction.
Tsumiru began as a fork of [Tachidesk-Sorayomi](https://github.com/Suwayomi/Tachidesk-Sorayomi) and has since added its own features, such as offline reading, the webtoon reader, and the library organizer.
