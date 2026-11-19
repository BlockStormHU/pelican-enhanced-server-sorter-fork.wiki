# Enhanced Server Sorter

Enhanced Server Sorter is a plugin for [Pelican Panel](https://pelican.dev). It lets every panel user put their
servers into folders and choose the order of the folders and of the servers in them. The server list is grouped by
these folders, and the server switcher follows the same order. Administrators can define default folders that every
user gets, and lock them so users cannot change them.

This is BlockStorm's fork of
[pelican-plugins-community/enhanced-server-sorter](https://github.com/pelican-plugins-community/enhanced-server-sorter).
The plugin was created by Olivier D. (olivierdti) and is maintained upstream by the Pelican Plugins Community. The
fork is used on the BlockStorm network and is released under the same license, the
[GNU GPL v3.0](https://github.com/BlockStormHU/pelican-enhanced-server-sorter-fork/blob/main/LICENSE).

## What this fork changes

Compared with upstream at [`953a50c`](https://github.com/pelican-plugins-community/enhanced-server-sorter/tree/953a50cb1c2befd6c1d076fd60be576a3b2d5e50)
(version 1.3.1):

- **Pelican 1.0.** The plugin was reworked for Pelican 1.0 (Filament 5).
- **PostgreSQL.** The grouped server list also works on PostgreSQL. Before, sorting the list failed there.
- **Server switcher.** The server switcher (the menu for jumping between servers while you are on a server's
  pages) is sorted by your folders too: folder order, then the server order inside each folder, then servers that
  are in no folder, by name.
- **Default folders keep the administrator's order.** For every user, default folders stay in the order the
  administrator set. A user's own folders can be placed anywhere between them. A new default folder is inserted next
  to the default folders around it.
- **Unlocked default folders belong to the user.** An unlocked default folder is filled with the administrator's
  servers only when it is first created for a user; after that the user's changes are kept. Upstream reset every
  default folder to the administrator's servers on each sync.
- **Locked folders win.** A locked default folder is reset to the administrator's server list on each sync, and its
  servers are taken out of the user's other folders.
- **Changes reach every user.** Besides syncing when the settings are saved and when a user opens the folder window
  (as upstream does), the fork syncs new users when their account is created, and re-syncs a user on their next
  server list or server switcher load after the default folders change.
- **Unique folder names.** Two folders with the same name (case-insensitive) are refused, both for users and for
  the administrator's default folders.
- **Database.** A new migration makes sure a server is in at most one of a user's folders (and removes old
  duplicates), and adds an index. A column type was fixed so the foreign keys are accepted on MySQL and MariaDB.
- **Releases and in-panel updates.** This fork publishes its own release zips and update feed. `plugin.json` points
  the panel at this repository's `update.json` (upstream leaves `update_url` empty), so Pelican can offer updates,
  and the feed includes each zip's SHA-256, which Pelican checks.

## Pages

- [Installation](Installation): requirements, which release to use, installing, updating and uninstalling
- [Using Folders](Using-Folders): managing your folders, the server list and the server switcher
- [Default Folders](Default-Folders): folders the administrator gives to every user, and locking them
- [Original README](Original-README): the upstream project's README, unchanged
