---
title: Settings
titleTemplate: Frequently Asked Questions
description: Where Tsumiru's settings live and how to change the server connection, sign-in, theme, navigation bar, start screen, and incognito mode.
---

# Settings

Settings are grouped into **App**, **Library**, and **Suwayomi**, with **Advanced** at the bottom of the page.
Open **Settings** from the desktop sidebar, or from **More → Settings** on phones.

**App** covers the app itself:

* **General**: **Start screen**, **Lock to portrait** (Android and iOS only), **Hide status bar in portrait** (tablets and unfolded phones), **Persistent search bar**, and **Quick search**.
* **Appearance**: the theme, **App language**, **Manga grid size**, and the series page options.
  On phones, the **Navigation bar** group holds the tab options.
* **Reader**: global reader defaults for every series.
  See [Reader settings](/docs/guides/reader-settings).
* **Keyboard shortcuts**: the shortcut reference, shown on desktop and in the browser.
  See [Keyboard shortcuts](/docs/guides/keyboard-shortcuts).
* **Notifications**: new-chapter checks and alerts.
  Android only.
  See [Notifications](/docs/guides/notifications).

**Library** covers your collection:

* **Library**: **Fuzzy search**, **Ignore filters when searching**, **Categories**, **Global update** with automatic updates and skip rules, and **Behavior** such as chapter swipe actions and **Refresh chapters from source**.
* **Downloads**: server downloads and auto-download on the **Server** tab, and offline storage on the **On device** tab.
  See [Offline reading](/docs/guides/offline-reading).
* **Tracking**: tracker accounts such as AniList.
  See [Tracking](/docs/guides/tracking).
* **Browse**: sources, extensions, extension stores, and the NSFW toggle.
* **Backup and restore**: manual and scheduled server backups.
  See [Backups](/docs/guides/backups).

**Suwayomi** covers the server connection:

* **Connection**: server address, sign-in and authentication type, custom headers, and timeouts.
* **Sync**: **SyncYomi** and **KOReader Sync**.
  See [Sync your library and progress](/docs/guides/sync).
* **Server**: the server's own admin settings, across the **Users**, **Sign-in**, **Network**, **Web interface**, **OPDS**, **Images**, **Database**, and **Logs** pages.
  Available controls depend on server capabilities and your permissions.
  See [Server administration](/docs/guides/server-administration).

**Advanced** holds **Clear cache**, **Remove custom covers**, **Copy debug log**, **Verbose logging** (not on the web), and **Clear debug log**.

## How do I connect to my server?

Open **Settings → Connection**.
Under **Server**, set the **Server URL** to the full address of your server, with the port included, such as `http://192.168.1.10:4567`.
There is no separate port field, because the port is part of the URL.

## Can I have one address at home and another away?

Yes, and Tsumiru switches between them automatically.
Under **Settings → Connection**, tap **Add a local network address** and fill in the **Internal / LAN URL**, such as `http://192.168.1.100:4567`.
The **Server URL** stays as the address you use from anywhere else.

Once both are set, an **Active connection** row shows which one Tsumiru is using, either **Using LAN** or **Using remote**.

## My server needs a login: how do I authenticate?

Under **Settings → Connection → Authentication**, pick an **Authentication type**:

* **None**: no authentication.
* **Basic Auth**: HTTP basic authentication with a username and password, for example when your server sits behind a reverse proxy.
* **Simple Login**: the server's older username and password sign-in.
* **UI Login (recommended)**: the sign-in that the server's own web interface uses.
  Tsumiru signs in once and stays signed in.

Enter your **Username** and **Password** for the chosen type.
Tap **Sign out** to clear the stored credentials.
Credentials are kept in your device's secure storage.

If your sign-in expires while you use Tsumiru, a banner asks you to sign in again.
Sign in from the banner to carry on where you left off.
After a device restore or a reinstall, sign in again, because stored credentials do not move to the new device.

## My server sits behind a gateway that needs extra headers: how do I add them?

Under **Settings → Connection**, find **Custom HTTP headers**, tap **Add header**, then enter the **Header name** and **Header value**.
Tsumiru sends each header with every request it makes to your server.
You need them only when the server sits behind an authentication gateway, a Zero Trust guard, or a reverse proxy that expects extra headers.
For remote setups, see [Reaching your server from anywhere](/docs/guides/remote-access).

## What about proxy or advanced connection settings?

Proxy, Cloudflare, and binding options are set on the server under **Settings → Server → Network**.
Tsumiru shows whatever settings your server exposes, and the server applies them.
**Custom HTTP headers** is the exception.
It is stored on this device under **Settings → Connection**, because it controls how Tsumiru reaches the server.

## Why are some requests timing out?

The **Timeouts** section under **Settings → Connection** holds **Server request timeout**, **Auto-refresh on timeout**, and **Auto-refresh retry delay**.
Raise the timeout and turn on **Auto-refresh on timeout** if your connection is slow or your server is busy.

## How do I change the theme?

**Settings → Appearance** controls how the app looks.

* **Theme mode** (in the theme group): **System**, **Light**, or **Dark**.
* **Pure black (AMOLED)**: uses true black backgrounds to save power on OLED screens.
  It appears when the theme mode is not **Light**.
* **Theme**: pick a built-in theme.
  The default is Indigo Night.
  The other choices are Carbon, Plum, Regression, Ember, Synthwave, Terminal, Catppuccin Mocha, Nord, Gruvbox, Dracula, Monochrome, Royal, and Custom.
* **Custom color**: appears when **Theme** is set to Custom, and sets your accent color.
* **Manga grid size**: sets how large the covers are in the library grid.
  The default is 160 px on desktop and tablet layouts and 128 px on phones, until you change it.

## Where do I turn on the series rating and recommendations?

Both are under **Settings → Appearance**, in the series page group.

* **Show rating**: shows the star rating on series pages.
* **Show recommendations**: shows a row of similar titles on a series' details page.
  It is on by default.
  See [reading suggestions](/docs/faq/library#can-tsumiru-suggest-similar-titles).
* **Recommendations in overflow**: moves that row into the overflow menu.
  It appears only when **Show recommendations** is on.

## How do I change the navigation bar on my phone?

Under **Settings → Appearance → Navigation bar**, choose which tabs appear in the bottom bar.
The options are **Show Updates in navigation bar**, **Show Downloads in navigation bar**, and **Show History in navigation bar**.
Tabs you hide move into **More**, and the bar stays at five tabs or fewer.

**Always show navigation labels** shows the labels on every tab.
Turn it off to show the label only on the active tab.

**Navigation side** places the navigation rail or sidebar on the left or the right.
It appears on Android and iOS only.

## How do I change the screen Tsumiru opens to?

Under **Settings → General**, set **Start screen** to **Library**, **Updates**, **History**, **Browse**, or **Downloads**.
Tsumiru opens to that screen each time the app starts.

## What is Quick search?

**Quick search** is an overlay you open with `Ctrl` + `F` or `Ctrl` + `P`.
See [Keyboard shortcuts](/docs/guides/keyboard-shortcuts).
It searches your library, offers **Go to** jumps to screens, settings, and categories, and can pass your text to a full source search across your extensions.
It uses the same search operators as the library search box, described in [the library search FAQ](/docs/faq/library#how-do-i-search-my-library).

Turn it on or off with **Quick search** in **Settings → General**.
Because it opens with a keyboard shortcut, it is hidden on phones and tablets.

## Can I search settings?

Yes.
Tap the search button at the top of **Settings** and type to filter the pages.
On desktop and in the browser, Settings opens as a separate window over the app, with its own search field.

## Does Tsumiru have an incognito mode?

On phones, tap **More → Incognito mode**.
On desktop, use **Incognito** in the sidebar.

While incognito is on, Tsumiru does not record reading history or last-read progress.
Reading in incognito does not add entries to your history or move series up your library.
An app-wide banner shows that incognito is on.
Tap the banner to turn it off.

Incognito is session-only, so it also turns off when you restart the app.

To keep a shelf out of view as well, use hideable categories, described in [Categories](/docs/guides/categories).

## How do I hide adult content?

Turn off **Show NSFW extensions and sources** in **Settings → Browse**.
This hides adult sources entirely, rather than only adult extensions, so their entries stay out of browse and search.

## Is there an app lock or biometric lock?

No.
Tsumiru has no app lock and no screenshot blocking.
It does have [incognito mode](#does-tsumiru-have-an-incognito-mode).
If an app lock matters to you, [open an issue](https://github.com/Suwayomi/Suwayomi-Tsumiru/issues).

## Where do I turn on verbose logging?

Under **Settings → Advanced**, turn on **Verbose logging**.
It adds extra timings and traces to the debug log.
It is not available on the web.
Use **Copy debug log** to copy the log when you report a problem.
