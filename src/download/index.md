---
title: Download
description: Get the latest Tsumiru release for Android, iOS, Windows, macOS, Linux, and the web.
lastUpdated: false
editLink: false
prev: false
next: false
---

<script setup>
import DownloadButtons from "@theme/components/DownloadButtons.vue";
import IosSources from "@theme/components/IosSources.vue";
import ReleaseDate from "@theme/components/ReleaseDate.vue";
import Changelog from "@theme/components/Changelog.vue";
</script>

# Download

The latest version of **Tsumiru** was released **<ReleaseDate type="stable" />**.
Pick your platform below.
Tsumiru runs on **Android, iOS ([sideloaded](/docs/guides/install-ios)), Windows, macOS, Linux, and the web**.

Tsumiru is a client for a [Suwayomi server](/docs/guides/getting-started), so you need one running to read.
If you're new to it, start with [Getting started](/docs/guides/getting-started).

<DownloadButtons />

::: tip Stay up to date on Android
Android builds from GitHub can install new releases from inside the app.
See [Updating Tsumiru](/docs/guides/updating).
You can also track Tsumiru with [Obtainium](https://github.com/ImranR98/Obtainium).
<a href="obtainium://app/%7B%22id%22%3A%22io.github.aaronbamblett.tsumiru%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FSuwayomi%2FSuwayomi-Tsumiru%22%2C%22author%22%3A%22Suwayomi%22%2C%22name%22%3A%22Tsumiru%22%7D"><img src="/img/badge_obtainium.png" alt="Get it on Obtainium" width="161" height="48"></a>
:::

## On Linux

The Flatpak is the recommended way to run Tsumiru on Linux.
It's on Flathub as `app.tsumiru.Tsumiru`, and it **auto-updates** through `flatpak update` or your software center:

```sh
flatpak install flathub app.tsumiru.Tsumiru
```

[View Tsumiru on Flathub](https://flathub.org/apps/app.tsumiru.Tsumiru).
Flathub can lag a GitHub release by a few days.

You can also install from the Tsumiru Flatpak repo, which publishes new releases directly:

```sh
flatpak remote-add --if-not-exists tsumiru https://flatpak.tsumiru.app/index.flatpakrepo
flatpak install tsumiru app.tsumiru.Tsumiru
```

> If you added the `tsumiru` remote before, update its URL with `flatpak remote-modify --url=https://flatpak.tsumiru.app tsumiru`.
> Existing `io.github.aaronbamblett.tsumiru` installations keep receiving updates, with no reinstall needed.

Then launch it from your app menu, or with `flatpak run app.tsumiru.Tsumiru`.
Updates arrive with `flatpak update`, or automatically through your software center.

For a portable single file, download the **Linux (AppImage)** above.
Run `chmod +x` on it, then run it.
It needs no repo and no install step.
The AppImage updates from inside the app, as described in [Updating Tsumiru](/docs/guides/updating).

## On iOS

The iOS build is **unsigned** and requires **iOS 14 or later**.
iOS only runs apps signed to an Apple account, so you can't install it by opening the file.
Sideload it with SideStore, AltStore, Feather, or TrollStore.
The [installing on iOS](/docs/guides/install-ios) guide covers each tool.

<IosSources />

The source URL, for any tool that reads AltStore sources, is `https://tsumiru.app/apps.json`.

<Changelog type="stable" />
