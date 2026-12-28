# Menu Manager

## 2026.12.28

- The Plugins page now shows the plugin as Menu Manager instead of menumanager.

## 2026.12.19

- **The package no longer touches system folders.** Earlier releases also stored entries for `/usr`, `/usr/local`, `/usr/local/emhttp` and `/usr/local/emhttp/plugins`, owned by the build machine's user, so installing one changed who owns those folders on the server. The package now holds only the plugin's own folder, owned by root, and the build refuses to produce one that holds anything else. If an earlier version changed them on your server they stay that way until the next reboot, or run `chown root:root /usr /usr/local /usr/local/emhttp /usr/local/emhttp/plugins` once.

## 2026.09.25

- Security: the settings endpoint now only accepts changes sent as a POST (which carries Unraid's CSRF token). Before, a plain link opened while you were logged in to the Unraid web interface could reset your layout or switch off the unified page. Loading the settings page is unchanged.
- Fixed uninstalling occasionally leaving the menu edits in place until the next reboot. The once-a-minute re-apply could run between the revert and the end of the uninstall and put them back. The schedule is now removed, and any run already in progress allowed to finish, before the revert.

## 2026.09.20

- The plugin now names the same update URL that its Community Apps listing uses (raw.githubusercontent.com), so Community Apps recognises an installed copy and shows it as installed. No other change.

## 2026.09.19f

- Fixed the once-a-minute re-apply not being scheduled after a first install. Unraid registers a plugin only after its install script has run, so the schedule is now built once that has happened, and again when the array starts.

## 2026.09.19e

- Fixed uninstalling then reinstalling the same version before a reboot doing nothing. The package is now removed from Unraid's installed list on uninstall.
- The package is checked with SHA-256 instead of MD5.

## 2026.09.19d

First release.

- Reorder tiles and categories on the Tools and Settings pages, and drag tiles between categories.
- Rename categories and tiles, and create your own categories.
- Move a tile or a whole category between Tools and Settings.
- Hide tiles or categories you never use.
- Optional unified page in the main menu that lists every category from Tools and Settings, with a filter box, and an option to hide the built-in Tools and Settings menus.
- Pages that pick their category from a setting (`Menu="/file KEY=default"` or `$var`) can be moved and hidden too; pages whose setting points nowhere appear under "Not in a category".
- The unified page has quick actions at the top: **Page Settings** (a link to Menu Manager) and **Disable this page**, which also brings back the built-in Tools and Settings menus if they were hidden.
- The unified page is labelled by its name in the main menu (it used to show its internal file name).
- Save & apply and Reset to defaults are repeated at the bottom of the settings page.
- Every change is reversible: original page headers are kept in the files and "Reset to defaults" (or `apply.php revert`) restores them exactly.
