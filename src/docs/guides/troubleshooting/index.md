---
title: Troubleshooting
titleTemplate: Guides
description: Check your server connection and sign-in, and collect logs for a bug report.
---

# Troubleshooting

Most Tsumiru problems are connection problems.
The app can't reach your Suwayomi server, or it reaches something else.
Start here, then check the [FAQ](/docs/faq/general).

## Server connection

### Verifying your server URL

1. In Tsumiru, open **Settings → Connection**.
1. Confirm the server URL matches the address and port your Suwayomi server runs on, such as `http://192.168.1.100:4567`.
1. Check that the URL starts with the scheme your server uses, `http://` or `https://`.
   Mixing them up is a common cause of connection errors.

### Checking that the server is reachable

* Confirm the Suwayomi server is running.
* On the same device, open the server URL in a browser.
  If the web UI loads, the server is up and reachable.
* Make sure your device and the server are on the same network, or that the server is exposed for remote access if you are away from home.

### Authentication errors

If your Suwayomi server has authentication enabled:

1. Open **Settings → Connection** in Tsumiru.
1. Enter the correct username and password.
1. Save and try reconnecting.

## General

### Obtaining crash/error logs

To get a log for a bug report, use **Settings → Advanced → Copy debug log**, which copies the newest part of the app log to your clipboard.
The copy starts with a header naming your Tsumiru version and build, your server version, and your platform.
If Tsumiru fails to start, the error screen has its own copy button, so you can still get the log when the app does not open.
For more log history and extra detail, see [Diagnosis](/docs/guides/troubleshooting/diagnosis).

### Obtaining more logs

To diagnose unusual app behavior on Android, record device logs with [Logcat Reader](https://github.com/darshanparajuli/LogcatReader/releases).
