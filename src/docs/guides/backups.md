---
title: Backups
titleTemplate: Guides
description: Create, restore, and schedule Suwayomi server backups from Tsumiru, and what a backup covers.
---

# Backups

Your library (series, categories, and read history) lives on your Suwayomi server.
Tsumiru can create and restore the server's backups from **Settings → Backup and restore**.

A backup is a standard Suwayomi (Tachidesk) backup file, so any Suwayomi server can restore it.

## Create a backup

1. Go to **Settings → Backup and restore → Create backup**.
2. Choose what to include: **Library entries**, **Chapters**, **Tracking**, **History**, **Categories**, **Client data**, and **Server settings**.
   All are on by default.
   **User settings** appears only on servers that support it.
3. The server generates the file and hands it to you to download.
   Save it somewhere safe.

## Restore a backup

1. Go to **Settings → Backup and restore → Restore backup**.
2. Pick your backup file, which ends in `.gz` or `.tachibk`.
3. Tsumiru checks the file first.
   It lists any **Missing extensions**, which you should install on the server so everything resolves.
   It also warns about **Trackers not logged into**, so you can sign in to them before restoring.
4. Choose which contents to restore and confirm.
   Tsumiru uploads the file, and the server restores it while showing progress.

::: warning
Restoring merges into the library data on the server, and it can overwrite entries.
Create a fresh backup first if you're unsure.
:::

## Automatic backups

Under **Settings → Backup and restore → Automated backup**, the server can back up on a schedule:

* **Backup location**: a folder on the server where automatic backups are saved.
* **Backup time**: the time of day to run.
* **Backup interval**: how often to run, in days.
* **Backup data**: which content to include, with the same choices as a manual backup.
* **Backup cleanup**: how long to keep old backups before they're pruned.

## What a backup covers

The backup covers the server-side library, including per-series reader settings.

**Client data** holds settings that Tsumiru and the WebUI store on the server.
Examples include the tracking progress toggles, the page gap for long strip, and the new-chapter badge state.

Device-local preferences are not in a backup.
These include global reader defaults such as **Reading mode**, and the library's sort and display choices.
They are saved on each device.

A new device connected to the same server already sees your library and reading progress, without restoring a backup.

## Signing in after a restore

Your server sign-in is kept in your device's secure storage, not in the backup.
After a device restore or a reinstall, sign in again under **Settings → Connection**.
