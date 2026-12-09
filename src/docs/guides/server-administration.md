---
title: Server administration
titleTemplate: Guides
description: Manage server sign-in, users, OPDS, images, WebView, and logs from Tsumiru.
---

# Server administration

Open **Settings → Server** to manage your server.
The pages and controls you see depend on your server's capabilities and your account permissions.
**Manage server settings** is required for server administration settings.
**Manage users** is required for account administration.

## Sign-in

**Sign-in** controls the server's **Authentication mode**, which is one of **None**, **Basic authentication**, **Simple login**, or **UI login**.
Changes to sign-in settings ask for confirmation, because they affect everyone who uses the server.
Browser builds can't select Basic authentication or Simple login here.
To change how this device connects, use **Settings → Connection** instead.

## Users

On servers with accounts, open **Users** to manage accounts.
Tap **Create account** to add an account, or **Create registration code** to issue a code for someone to sign up with.
Each user row has an **Edit** button.

Review **Permissions** before you save a new account or code, if your server lets you choose them.
The permissions are:

* **Download chapters**
* **Install extensions**
* **Install extension files**
* **Uninstall extensions**
* **Manage extension stores**
* **Manage source preferences**
* **Manage server cache**
* **Manage server settings**
* **Manage users**

Older servers may not offer permission choices when you create an account.

## OPDS and Database

**OPDS** configures feeds for OPDS readers.
The settings include **Items per page** and the chapter sort order.
You can also filter the feed to unread or downloaded chapters.
Choose the controls your server supports.

**Database** offers **H2** and **PostgreSQL**, along with the connection details and connection pool settings.
Changes ask for confirmation, because they can disconnect the server or switch its database.

## Images

**Convert downloaded images** controls processing when images are downloaded.
**Convert served images** controls processing when images are sent to a reader.
Conversion rules can target an image format or a conversion URL.

**Clear cache** asks for confirmation, then clears cached images on the server and on this device.

## Network and WebView

Under **Network → WebView**, **WebView** turns on the server's Chromium-based browser.
**Clear cookies and cache** asks for confirmation, and it may sign you out of sources.

## Logs

**Logs** includes **Debug logs**, **Log file cleanup**, **Maximum log file size**, and **Maximum size of all log files** when your server supports them.
For the app's own log, use **Settings → Advanced → Copy debug log** instead.
