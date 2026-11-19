# Default Folders

Default folders are folders that the administrator sets up once and that every user gets in their own folder list.
A default folder can be **locked**, so that it is the same for every user.

## Where to set them up

In the admin area, open **Plugins**, find Enhanced Server Sorter and click **Settings** (shown while the plugin is
enabled; you need permission to change plugins). The settings list the default folders. For each folder:

| Field | What it does |
|---|---|
| **Name** | The folder's name, as users will see it. Required. |
| **Servers** | The servers that go into this folder. All servers on the panel are listed. A server can be in only one default folder. |
| **Lock folder** | Off by default. When on, users cannot change or remove the folder or its servers. |

Use **Add Default Folder** to add one and the arrow buttons to change the order. Default folder names must be unique
(upper and lower case count as the same); if two are the same, saving is refused with a message.

Saving replaces the whole default folder setup and applies it to every user right away.

## What users get

Default folders are matched to a user's folders by **exact name**.

- **Unlocked folder**: created for each user who does not have a folder with that name yet, filled with your servers
  (leaving out servers that the user already has in another folder). After that the folder belongs to the user: they
  can change its servers, and later changes to the folder's server list here do not change existing copies. If a
  user renames or removes it, it is created again on the next sync.
- **Locked folder**: created like an unlocked one, but on every sync its servers are reset to your list, and those
  servers are taken out of the user's other folders. Users cannot rename, change or remove it.

Users only see servers they have access to. A default folder that holds only servers a user cannot access is still
created for that user, but it looks empty to them.

## Order

Your order wins. For every user, the default folders stay in the order you set here. Users can put their own folders
anywhere between them. When you add a new default folder, each user gets it right after the default folder that comes
before it in your list (or before the next one, if it is the first).

## When the sync runs

Default folders are copied to users:

- when you save the settings (all users at once),
- when a new user account is created,
- when a user opens **Manage folders**,
- on a user's first server list or server switcher load after the default folders have changed.

## Renaming a default folder

Because folders are matched by name, renaming a default folder here creates a new folder with the new name for every
user. The folder with the old name stays in each user's list as an ordinary folder of their own. If the folder is
locked, its servers move into the new locked folder. Users can delete the old folder themselves.

Removing a default folder works the same way: users keep their copy as an ordinary folder of their own.
