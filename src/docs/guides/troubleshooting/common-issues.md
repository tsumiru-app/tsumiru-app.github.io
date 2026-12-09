---
title: Common issues
titleTemplate: Troubleshooting - Guides
description: Fix common connection, content, download, and update problems in Tsumiru.
---

# Common issues

## Connection issues

### Tsumiru can't connect to my server

Tsumiru needs a reachable Suwayomi server for online features.
If you see a connection error, work through these checks:

* **Check the server URL.** Go to **Settings → Connection** and verify the whole address, including the port and the `http` or `https` scheme.
  The port is part of the **Server URL**, not a separate field.
  A common mistake is using `https://` when the server only listens on plain `http://`.
* **Check which address is in use.** If you've also set an **Internal / LAN URL**, the **Active connection** row says whether Tsumiru is **Using LAN** or **Using remote**.
  A LAN address won't answer when you're away from home, and a remote one may not resolve on your own network.
* **Check that the server is running.** Open the server's web UI in a browser on the same device.
  If the browser can't load it either, the server is not running or not reachable.
* **Check your network.** If the server is on your local network, make sure your device is on that network and not on mobile data.
  For remote access, check your reverse proxy or port forwarding setup.
* **Check authentication.** If your Suwayomi server requires a login, make sure the credentials in **Settings → Connection** are correct.
* **Read offline in the meantime.** If you keep chapters on your device, a **View offline** button appears on the library's loading screen while it can't reach the server.
  Tap it to open your downloaded library without waiting.
  See [Offline reading](/docs/guides/offline-reading).

### "Test connection" couldn't confirm it's Suwayomi

In the setup wizard, **Test connection** probes the address you typed and reports success only when it gets a Suwayomi response.
If you see *"Reached …, but it didn't respond as a Suwayomi server"*, check these:

* **Check the port.** Tsumiru tries Suwayomi's default **4567** first, then the bare port (`:80` or `:443`).
  If your server runs on a different port, type it, such as `192.168.1.10:4568`.
  The message shows the exact address and port that answered.
* **You probably reached something else.** A bare LAN IP on `:80` is often a router's admin page or another app.
  Point Tsumiru at the host and port where Suwayomi is listening.
* **Confirm Suwayomi is running** and reachable from this device by opening its web UI in a browser first.
* **Use your reverse proxy's domain.** If the server sits behind a reverse proxy, enter its `https://` domain instead of the LAN IP.
  See Suwayomi's [server configuration docs](https://github.com/Suwayomi/Suwayomi-Server) for port and base-URL settings.

### My server needs a login

The Android, iOS, and desktop apps support all of Suwayomi's authentication modes (**Basic auth**, **Simple login**, and **UI login**) as well as no auth.
Separately hosted browser builds work with **UI login** or no auth.
When Suwayomi serves Tsumiru at the same origin, browser or server **Basic auth** and **Simple login** can authenticate before Tsumiru loads.
See [Using Tsumiru in a browser](/docs/guides/web-browser#signing-in).

When a server is protected, the setup wizard detects it, prompts for your username and password, and picks the matching mode.
If it can't tell, choose the mode you configured on the server.
For how each mode works, see [Suwayomi-Server](https://github.com/Suwayomi/Suwayomi-Server) and its configuration docs.

### Connected but library is empty

Sources and extensions are managed on the Suwayomi server, not inside Tsumiru.
If your library appears empty:

* Open your Suwayomi server's web UI and confirm that sources and extensions are installed and that you have series in your library.
* If the server library is populated but Tsumiru shows nothing, try refreshing or re-syncing from the Tsumiru library screen.

## Content loading issues

### Images won't load

* Confirm Tsumiru is connected to the server in **Settings → Connection**.
* The server fetches images from the source on demand.
  If a source is slow or rate-limiting, images may fail to load.
  Try again after a moment.
* Check that the Suwayomi server has network access to the source.

### Reading is laggy

* High-resolution source images can cause lag.
  Check **Settings → Server → Images** for the processing options your server supports.
* On Android and other devices with limited memory, close other apps to free RAM.

### Slow loading

Loading speed depends on your Suwayomi server's connection to the source and your device's connection to the server.
Common causes of slow loading:

* The source being slow or applying rate limits.
* A slow network connection between your device and the server.
* The server being on hardware with limited resources.

## Download issues

### On-device downloads never start (Android)

Android decides when a background job may run, and it can refuse.
When it does, **Downloads → On device** shows a banner naming the reason: *"Android's background download limit was reached. Open Tsumiru to try again."*, *"Waiting for Wi-Fi."*, *"No connection. They'll resume when it's back."*, or *"Couldn't start downloads. Tap Retry in Downloads to try again."*

Tap **Retry** on the banner to start the queue again with the app open, which is when Android is most likely to allow it.
If it keeps happening, exempt Tsumiru from battery optimization in your system settings, and check **Download over Wi-Fi only** under **Settings → Downloads → On device** if you're on mobile data.
See [Offline reading](/docs/guides/offline-reading).

## Desktop issues

### Tsumiru crashes at random on Windows with NVIDIA graphics

If Tsumiru crashes at random on Windows with NVIDIA graphics, update to 1.7.0 or later.
Version 1.7.0 moved to Flutter 3.50.2, which includes the upstream fix.

### A second launch opens no new window (Windows)

This is expected behavior.
Launching Tsumiru while it is already running focuses the existing window instead of opening a second one.

## Update issues

### App updates won't install (Android)

On Android APK builds, version 1.7.0 and later can download and install updates from inside the app.
When installing an APK by hand, the signing certificate of the new APK must match the installed version.

* Update with an official APK from the same source and release channel as the installed app.
  Switching between debug, release, or differently signed builds causes a signature mismatch.
* Download the correct APK for your device's CPU architecture, or use the universal APK if unsure.

Uninstall only if you intend to change signing certificates.
Uninstalling removes Tsumiru's device-local settings, on-device downloads, and reading progress that has not synced to the server.
Before you uninstall, reconnect and let progress sync, note any settings you need, and make sure the server or source can replace your on-device downloads.
If it cannot, do not uninstall.

### A library update finished with errors

From the Library or Updates overflow menu, open **Library update errors** to see the series that failed.
Open one to check whether its source works, or tap **Migrate** if the source is gone.
The screen records failures without retrying them.
After fixing the source, server connection, or extension, run **Global update** or **Category update** again.

## HTTP errors from the server

These errors appear when Tsumiru receives an unexpected HTTP response from your Suwayomi server, or from a source through the server.

### `HTTP Error: 401` - Unauthorized

Your server credentials are incorrect or have expired.
Go to **Settings → Connection** and re-enter your username and password.

### `HTTP Error: 403` - Forbidden

The server or the source is refusing the request.
Check that your server credentials are correct.

If your server sits behind an authentication gateway, a Zero Trust guard, or a reverse proxy, the 403 likely comes from that gateway rather than from Suwayomi.
Add the headers it expects under **Settings → Connection → Custom HTTP headers** with **Add header**, a **Header name**, and a **Header value**.
See [Reaching your server from anywhere](/docs/guides/remote-access) for the full setup.

If the source is returning 403, it may be enforcing IP-based blocking or rate limits.
Investigate this in the Suwayomi server logs.

### `HTTP Error: 404` - Not Found

The requested resource does not exist.
The series or chapter may have been removed from the source.

### `HTTP Error: 429` - Too Many Requests

The source has temporarily rate-limited the server's IP.
Pause downloads on the server and wait before retrying.

### `HTTP Error: 5xx`

The Suwayomi server or the upstream source hit an error.
Check the server logs for details.

::: warning
For other errors, or if these steps don't fix the problem, see [Diagnosis](/docs/guides/troubleshooting/diagnosis) or open an issue at [github.com/Suwayomi/Suwayomi-Tsumiru](https://github.com/Suwayomi/Suwayomi-Tsumiru).
:::
