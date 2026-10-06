# Installation and Updates
## Requirements
Unraid **7.0.0+** is the supported platform. Docker inventory and saved-template access are part of ownership verification. ZFS actions additionally require working ZFS tools and exact dataset resolution. Bundled translations require no runtime translation service or additional PHP Intl extension.

## Install stable
Use Community Applications to find **Appdata Cleanup Plus**, or open **Plugins → Install Plugin** and paste this URL:
```text
https://raw.githubusercontent.com/alexphillips-dev/Appdata-Cleanup-Plus/main/plugins/appdata.cleanup.plus.plg
```

Alternatively, run this in the Unraid terminal:
```sh
plugin install https://raw.githubusercontent.com/alexphillips-dev/Appdata-Cleanup-Plus/main/plugins/appdata.cleanup.plus.plg
```

The webGUI field takes the URL; the terminal takes the complete command. Open **Settings → Appdata Cleanup Plus** after installation.

## Install development
Use this URL in Install Plugin:
```text
https://raw.githubusercontent.com/alexphillips-dev/Appdata-Cleanup-Plus/dev/plugins/appdata.cleanup.plus.plg
```

Or run:
```sh
plugin install https://raw.githubusercontent.com/alexphillips-dev/Appdata-Cleanup-Plus/dev/plugins/appdata.cleanup.plus.plg
```

Dev contains changes awaiting stable promotion. See [[Release Channels]].

## Update or switch channels
Use Unraid's plugin update controls for the installed channel. Community Applications lists the stable `main` manifest; manually installing that same URL installs the same plugin, with no separate CA configuration migration. A dev/test installation keeps its dev update URL until a stable installation succeeds.

Compare the selected manifest with the installed version. If the selected version is newer, install normally using the URL or terminal command above. A dev/test version may be newer than stable, so returning to stable can be a downgrade; an update notification will not automatically switch channels.

Without a forced installation, Unraid prints `plugin: not installing older version` for an older manifest or `plugin: not reinstalling same version` for an equal version. Both refusals leave the installed manifest and update channel unchanged. The popup's Finished heading means the operation ended, not that stable was installed.

Hard-refresh after JavaScript/CSS changes. Close old dialogs, reopen the plugin and rescan. Returning to older code does not undo cleanup or automatically reverse state-format changes; consult release notes before downgrading.

The registered stable and dev URLs use `/main/` and `/dev/`. Equivalent-looking `/refs/heads/` URLs are not the Community Applications identity and should not replace them.

### Install a same or older version

Use these steps for an intentional channel switch or reinstall. If stable is older, review the intervening release notes: newer fixes may be absent and older code may not understand newer saved state. You can remain on dev until a suitable newer stable release is available instead.

1. Keep a full off-server copy of `/boot/config/plugins/appdata.cleanup.plus`, including settings, quarantine tracking, history, and saved-template backups. A sanitized diagnostics export is a support artifact, not a configuration backup. Independently preserve quarantined data you need; copying the plugin directory does not copy folders in separate quarantine directories.
2. On **Unraid 7.2 or newer**, open **Plugins → Install Plugin**, paste the stable URL from above, select **Force Install**, and install. Paste only the URL into the webGUI field. The checkbox permits the same or an older plugin version.
3. If the checkbox is unavailable, run this in the Unraid terminal. The final `force` argument is required to bypass the plugin version check:

   ```sh
   plugin install https://raw.githubusercontent.com/alexphillips-dev/Appdata-Cleanup-Plus/main/plugins/appdata.cleanup.plus.plg force
   ```

4. Wait for successful installation, then verify the installed version and update URL with these read-only terminal commands:

   ```sh
   plugin version /boot/config/plugins/appdata.cleanup.plus.plg
   plugin pluginURL /boot/config/plugins/appdata.cleanup.plus.plg
   ```

   For stable tracking, the URL must be `https://raw.githubusercontent.com/alexphillips-dev/Appdata-Cleanup-Plus/main/plugins/appdata.cleanup.plus.plg`. Compare the version with the selected manifest; a version or description alone does not confirm the update channel.
5. Refresh Apps/Plugins and hard-refresh the webGUI with `Ctrl+F5`. Open **Settings → Appdata Cleanup Plus**, close old dialogs, and rescan. Check settings, quarantine entries and schedules, History, and saved-template backups before any cleanup or purge. Rerun any CA/Fix Common Problems check that originally reported a warning. If installation is refused or fails, preserve its exact output, installed version/channel, and Unraid version for support.

The forced installation uses the plugin installation path and does not run its uninstall action. **Do not uninstall or edit version files to switch channels.** Removal deletes plugin configuration, tracking, history, and saved-template backups. Force Install permits installation; it does not guarantee older code can read newer state or reverse earlier cleanup.

Unraid documents the webGUI control in its [7.2.0 release notes](https://docs.unraid.net/unraid-os/release-notes/7.2.0/). The [plugin-manager source](https://github.com/unraid/webgui/blob/master/emhttp/plugins/dynamix.plugin.manager/scripts/plugin) documents forced installation and installed-manifest attribute queries.

## Uninstall
Use Unraid's plugin removal control. The removal script deletes deployed plugin files, its scheduled-purge cron entry and **`/boot/config/plugins/appdata.cleanup.plus`**, including settings, tracking, history and saved-template backups.

Quarantined folders live in separate appdata quarantine directories; the removal script does not explicitly delete those directories. Restore or intentionally purge entries before removal where practical, and independently preserve needed template backups. Reinstall recovery of valid quarantine markers/layouts is not a substitute for preserving tracking and backups.

The installer also removes the legacy `ca.cleanup.appdata` webGUI plugin directory to avoid a conflicting old page. This is not a migration of every legacy plugin setting.

See [[Settings and Storage]] for file locations.
