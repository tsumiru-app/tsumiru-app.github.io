---
title: Install on iOS (sideloading)
titleTemplate: Guides
description: Install Tsumiru on iPhone or iPad by sideloading the unsigned .ipa with SideStore, AltStore, Feather, or TrollStore, and how updates and re-signing work.
---

<script setup>
import IosSources from "@theme/components/IosSources.vue";
</script>

# Install on iOS (sideloading)

There is no App Store build of Tsumiru.
Every release ships an **unsigned `.ipa`**.
iOS only runs apps signed to an Apple account, so you install the `.ipa` with a sideloading tool that signs it for you.

Tsumiru requires **iOS 14 or later**.

## 1. Download the .ipa

Download the file ending in **`-ios.ipa`** from the [latest release](https://github.com/Suwayomi/Suwayomi-Tsumiru/releases/latest).

## 2. Pick a sideloading tool

All of these tools sign the `.ipa` and install it.
They differ in how much upkeep they need.

### SideStore (best for most people)

[sidestore.io](https://sidestore.io/)

SideStore signs and refreshes apps on the device itself.
After the one-time setup, you don't need a computer.
Follow the setup guide at [docs.sidestore.io](https://docs.sidestore.io/).

### AltStore (needs a computer nearby)

[altstore.io](https://altstore.io/)

AltStore re-signs apps through AltServer, a companion app that runs on a Windows PC or Mac.
Refreshes happen only while that computer is on and on the same Wi-Fi as your phone.
If your computer is often off or you travel a lot, expect the app to expire until you're back home to refresh it.

### TrollStore (permanent, older iOS only)

[TrollStore on GitHub](https://github.com/opa334/TrollStore) · [install guide](https://ios.cfw.guide/installing-trollstore/)

TrollStore installs apps permanently, with no signing expiry and no refreshing.
It only works on certain iOS versions: roughly iOS 14.0 to 16.6.1, plus 16.7 RC and 17.0.
Newer versions are not supported.
Check the install guide to see whether your device qualifies.

### Feather (for developer certificates)

[Feather on GitHub](https://github.com/khcrysalis/Feather)

Feather signs and installs apps on the device itself.
It is meant for developer certificates, so it suits people with an Apple Developer Program certificate rather than a free Apple ID.
It reads AltStore sources, so the Tsumiru source works in it.

## Expiry and account limits

* With a **free** Apple account, sideloaded apps expire after **7 days**.
  You can have at most **3 sideloaded apps** installed at once.
  SideStore and AltStore both refresh the signing automatically.
  An expired app won't open until it's refreshed, but your reading data is kept.
* A **paid** Apple Developer Program account ($99 a year) extends signing to a year and lifts the 3-app cap.
  You only need it if the 7-day refresh or the 3-app cap gets in your way.
* **TrollStore** skips both limits, on the iOS versions where it works.

## Add the Tsumiru source

Tsumiru publishes a source that SideStore, AltStore, and Feather can read.
New releases then show up in the app, so you don't have to check the releases page.

```text
https://tsumiru.app/apps.json
```

<IosSources />

To add it by hand in SideStore or AltStore, open **Browse**, tap **Sources**, tap **+**, and paste the URL.
Tsumiru then shows an **Install** button, and later releases show an **Update** button.

TrollStore doesn't use sources.
Install the `.ipa` by hand with TrollStore.

## Updating Tsumiru

A refresh only re-signs the version you already have.
It doesn't update the app.
With the source added, tap **Update** when a new release appears.
Otherwise, download the new `.ipa` and install it through the same tool.
Either way, it replaces the old version and keeps your settings.
See [Updating Tsumiru](/docs/guides/updating) for every platform.
