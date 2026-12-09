---
title: Getting started
titleTemplate: Guides
description: Connect Tsumiru to your Suwayomi server and start reading.
---

# Getting started

Tsumiru is a client for [Suwayomi](https://suwayomi.org/) (also known as Tachidesk).
Your sources, extensions, server downloads, and library live on your Suwayomi server.
Tsumiru connects Android, desktop, iOS, and web clients to it.

## 1. Set up a Suwayomi server

If you don't already have one, install Suwayomi-Server first.
It's free and open source.
Follow its README to install the server and add your source extensions:

* **Suwayomi-Server:** [github.com/Suwayomi/Suwayomi-Server](https://github.com/Suwayomi/Suwayomi-Server)

> You install and update extensions from Tsumiru itself.
> **Browse → Extensions** puts them on the server, and every connected client can then use them.
> See [Browse: sources & extensions](/docs/guides/browse-and-extensions).

## 2. Download Tsumiru

Visit the [download page](/download/) and get the build for your platform:

* **Android:** install the `.apk`.
  Use the universal APK if you're unsure.
* **Windows, macOS, and Linux:** download and extract the desktop build.
  On Linux, the Flatpak is the recommended install.
* **iOS:** sideload the unsigned `.ipa`.
  See [Install on iOS](/docs/guides/install-ios).
* **Web:** serve the web build, or open it where your server hosts it.
  See [Using Tsumiru in a browser](/docs/guides/web-browser) for the web build and sign-in.

Android, Windows, and Linux AppImage builds can update from inside the app.
See [Updating Tsumiru](/docs/guides/updating) for every platform.

## 3. Connect to your server

The first time you open Tsumiru, a short setup wizard walks you through it.

1. Pick an appearance.
   Choose **System**, **Light**, or **Dark**, then pick a theme.
   New installs start in **Dark**.
   You can change both later under [Settings → Appearance](/docs/faq/settings#how-do-i-change-the-theme).
2. On **Connect your server**, enter your server address or use one of the connection helpers.
   * **Search my network** scans your local network on ports 4567 to 4570 and fills in a Suwayomi server.
     If it finds several servers, you pick the one to use.
   * **Test connection** checks an address you type.
     You can enter only the host, such as `192.168.1.10` or `suwayomi.mydomain.com`.
     Tsumiru tries the likely scheme and Suwayomi's default port, 4567.
     Include a custom port when needed, such as `192.168.1.10:4568`.
     The result says whether Tsumiru connected, needs a login, could not reach the address, or reached something other than Suwayomi.
3. If a gateway or reverse proxy requires extra headers, add them under **Custom HTTP headers** before you test the connection.
   Tap **Add header**, then enter the **Header name** and **Header value**.
   See [Reaching your server from anywhere](/docs/guides/remote-access) if you want to read away from home.
4. If your server needs a sign-in, **Test connection** shows the login form and suggests the matching sign-in method.
   Choose **Basic auth**, **Simple login**, or **UI login** yourself if the suggestion looks wrong.
   Enter your username and password, then tap **Sign in**.
5. Finish setup, and your library loads.

To set things up later, tap **Skip**.
Open **Settings** from the desktop sidebar, or **More → Settings** on phones.
You can change the address, sign-in, and headers at any time under **Settings → Connection**.

> **Tip:** Start with a local-network address such as `http://192.168.1.10:4567`.
> To read away from home too, put your server behind a reverse proxy with HTTPS.
> Enter that domain as the **Server URL**, then add your local address as the **Internal / LAN URL**.
> Tsumiru uses whichever address can reach the server.

## 4. Browse sources and build your library

Sources live on the server, so anything you enabled in Suwayomi shows up in Tsumiru.

1. Open the **Browse** tab to see the sources on your server.
2. Pick a source, then use **Popular** or **Latest**, or search for a title.
3. Open a series and tap **Add to library**.
   It appears on every device connected to your server.

Use **Pin source** to keep the sources you use most at the top of the Browse list.
When you search across sources, you can narrow that search to the sources you care about.

### Finding a specific series

* Check your spelling, and try the romanized title, because some sources index by it.
  > Example: **Boku no Hero Academia** instead of **My Hero Academia**.
* Some sources use slightly different spellings.
  > Example: **3-gatsu no Lion** instead of **Sangatsu no Lion**.

## 5. Read

Open any series and tap a chapter to start reading.
The continuous reader scrolls vertically, which suits webtoon strips.
See [Reader settings](/docs/guides/reader-settings) to change how you read.
