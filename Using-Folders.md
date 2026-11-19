# Using Folders

This page is for every panel user. Folders are personal: your folders and their order do not change what other
users see.

## Managing your folders

On your server list, click **Manage folders** at the top of the page. A window opens with your folders, one entry per
folder (collapsed; click one to open it). For each folder you set:

- **Name**: the folder's name (required). Two folders cannot have the same name; upper and lower case count as the
  same.
- **Servers**: the servers in the folder. You can search the list. Only servers you have access to are listed.

Use **Add folder** to add a folder, the arrow buttons to move a folder up or down, and the delete button to remove
one. Click **Save** to apply your changes, or **Cancel** to discard them.

Rules:

- A server can be in only one folder. A server that is already selected in one folder cannot be picked in another.
  If the same server still ends up in two folders, saving is refused with a message, and the window stays open with
  your changes.
- The folder order in the window is the order on the server list. Inside a folder, servers keep the order in which
  you selected them.
- Servers that are in no folder are listed last, under **Unassigned**.

## The server list

The server list is grouped by your folders: first the folders in your order, each with its servers in your order,
then the **Unassigned** servers sorted by name. Each folder group can be collapsed.

## The server switcher

When you are on one of your servers' pages, the server switcher (the menu for jumping to another server) uses the
same order as the server list: folders first, then servers in no folder, by name. The server you are on is shown in
the menu but cannot be clicked.

## Folders from the administrator

The administrator can give every user [default folders](Default-Folders). They appear in your folder list
automatically.

- **Default folders keep the administrator's order.** You can move your own folders anywhere between them, but the
  default folders stay in the administrator's order relative to each other. When there are default folders, the
  window shows a note about this.
- **Locked folders** cannot be renamed, changed or removed. The window shows "This folder is locked and cannot be
  modified". Their servers always match the administrator's list, and those servers cannot be added to your other
  folders.
- **Unlocked default folders** start with the administrator's servers, and after that they are yours to change.
  Default folders are recognized by their exact name, so if you rename or remove one, a folder with the default name
  is created again the next time your folders are synced (for example, when you open **Manage folders**).

If the plugin's database tables have not been created yet, the window says "Migration Required". Ask your
administrator to install the plugin (see [Installation](Installation)).
