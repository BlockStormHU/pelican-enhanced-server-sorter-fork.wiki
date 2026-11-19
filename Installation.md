# Installation

## Requirements

- **Pelican Panel 1.0** (Filament 5, Laravel 13, PHP 8.4). This fork is built for Pelican 1.0. It does not support
  older panel versions.
- **A database supported by Pelican**: SQLite, MySQL, MariaDB or PostgreSQL. The plugin creates its own tables.
- No extra Composer packages and no frontend build are needed.

`plugin.json` does not set a required panel version, so Pelican will not stop you from importing the plugin into an
older panel. Use a 1.0 panel anyway. The steps on this page follow Pelican `v1.0.0-rc.3`, the newest panel release
when this page was written (there is no final 1.0 release yet).

## Which release to use

Use **[v1.5.0-blockstorm](https://github.com/BlockStormHU/pelican-enhanced-server-sorter-fork/releases/tag/v1.5.0-blockstorm)**.
Download the release asset `enhanced-server-sorter.zip`. Its SHA-256 is
`186ef641ed754875d85a41d36ed5f787419ee639fba0ac6dd5153649042ce45e`.

> **Warning:** GitHub marks `v1.4.0-stormsolutions` as the "Latest" release, because `v1.5.0-blockstorm` is published as a
> pre-release. Do **not** use `v1.4.0-stormsolutions`: it contains a PHP parse error. Pick the `v1.5.0-blockstorm`
> release (or a newer one) from the [releases page](https://github.com/BlockStormHU/pelican-enhanced-server-sorter-fork/releases).

The zip contains one folder, `enhanced-server-sorter/`, with `plugin.json` inside it.

## Install from the admin area

1. In the Pelican admin area, open **Plugins**.
2. Import the plugin with one of the icon buttons at the top of the plugin list (hover over an icon to see its
   name):
   - **Import from File**: upload `enhanced-server-sorter.zip`.
   - **Import from URL**: paste the direct download link of the zip:
     `https://github.com/BlockStormHU/pelican-enhanced-server-sorter-fork/releases/download/v1.5.0-blockstorm/enhanced-server-sorter.zip`
3. Enhanced Server Sorter now shows up in the list as not installed. Open its actions menu and click **Install**.
   Pelican installs it in the background: it runs the plugin's database migrations and enables the plugin.
4. Optional: once the plugin is enabled, click **Settings** on it to set up [Default Folders](Default-Folders).

Every user then has a **Manage folders** button on their server list. See [Using Folders](Using-Folders).

## Install from the command line

1. Unzip the release into the panel's `plugins` directory, so that you have
   `plugins/enhanced-server-sorter/plugin.json`. Make sure the files belong to the user the panel runs as.
2. From the panel directory, run:

   ```sh
   php artisan p:plugin:install enhanced-server-sorter
   ```

   This runs the migrations and enables the plugin, like the **Install** button.

## Updating

`plugin.json` points the panel at
[`update.json`](https://github.com/BlockStormHU/pelican-enhanced-server-sorter-fork/blob/main/update.json) in this repository.
When a newer version is released there, the plugin's actions menu in **Plugins** shows **Update** (or run
`php artisan p:plugin:update enhanced-server-sorter`). Pelican downloads the new zip, checks its SHA-256 against
`update.json` and reinstalls the plugin.

You can also import a newer zip over the installed plugin with **Import from File** or **Import from URL**. Pelican
treats that as an update and reinstalls the plugin in the background.

Updating between releases of this fork keeps everyone's folders.

Switching from upstream's plugin to this fork (same plugin id, `enhanced-server-sorter`) has not been tested. If you
try it, back up the panel database first. The migration added in this fork removes duplicate entries where one
server was in two of a user's folders, keeping the oldest one.

## Disabling and uninstalling

- **Disable** turns the plugin off and keeps its data.
- **Uninstall** rolls back the plugin's migrations, which **drops its tables**. Every user's folders and all default
  folders are deleted. Install it again and you start empty.

## Building the zip yourself

The plugin has no build step. The release zip is the repository folder named `enhanced-server-sorter`, with
`plugin.json` at its top. The release workflow
([`.github/workflows/package.yml`](https://github.com/BlockStormHU/pelican-enhanced-server-sorter-fork/blob/main/.github/workflows/package.yml))
leaves out the Git, CI and editor files and sets the version in `plugin.json`.
