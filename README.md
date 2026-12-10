# Abujlmbo Plugins for Valenced

A small collection of plugins for **Valenced**, the plugin loader for the Discord mobile app.

| Plugin | ID | What it does |
| --- | --- | --- |
| **Per Profile** | `abujlmbo.per-profile` | Save, apply, share and back up server profiles. |
| **SKU ID** *(experimental)* | `abujlmbo.sku-id` | Lists the SKU IDs of the items in your Discord wishlist. |

> These plugins are unofficial and are not affiliated with or endorsed by Discord. They use Discord's internal client APIs, which can change without notice.

---

## Installation

1. Open Valenced and go to the plugin sources / repositories screen.
2. Add this repository's index URL:

   ```
   https://abujlmbo.github.io/save-profaile/index.json
   ```

3. Search for **Per Profile** (or **SKU ID**) and tap **Install**.
4. Open any server and type `/` to see the new commands.

Requirements: `valenced.api` version `>=1 <2` and the Discord app.

---

## Per Profile

Per Profile lets you capture how your profile looks in a server and re-apply it anywhere, any time. Think of it as "outfits" for your server profile.

### What gets saved

For each saved profile, the plugin stores:

- Avatar and banner (stored on the device as images)
- Display name (server nickname)
- Bio and pronouns
- Theme colors and accent color
- Profile effect
- Avatar decoration
- Display name style (font, effect and colors)
- Nameplate
- Profile frame

Items such as effects, decorations, nameplates and frames must be owned by your account. If Discord refuses one of them when applying, the plugin tells you which one failed and still applies everything else.

### Commands

| Command | Options | Description |
| --- | --- | --- |
| `/save_pr` | `name` | Save your current profile in the current server under a name. |
| `/set_pr` | `name` *(optional)* | Apply a saved profile to the current server. Without a name it opens the profile list. |
| `/show_per` | – | Show all your saved profiles as preview cards, with apply, edit, delete and favorite buttons. |
| `/edit_per` | `name`, `new_name`, `display_name` | Rename a saved profile or change its saved display name. Use `-` as the display name to clear it. With no extra options it opens the editor. |
| `/rename_pr` | `name`, `new_name` | Rename a saved profile. |
| `/delete_pr` | `name` | Delete a saved profile. |
| `/stole_per` | `user`, `name` *(optional)*, `apply` *(optional)* | Copy another member's profile in the current server and save it. Optionally apply it right away. |
| `/key_per` | `action` (`take key` / `Insert the key`), `key`, `name` | Share profiles with a text key. `take key` creates a key for one profile or all of them; `Insert the key` imports a key someone sent you. |
| `/fav_per` | `name` | Add or remove a profile from your favorites. |
| `/folder_per` | `name`, `folder` | Put a profile in a folder. Use `-` to remove it from its folder. |
| `/backup_per` | `action` (`create` / `restore latest` / `list`) | Create, list or restore backups of your saved profiles. |
| `/random_per` | – | Apply a random profile from your saved ones. |
| `/newserver_per` | `mode` (`on` / `off`) | When on, a profile is applied automatically each time you join a new server. |

Most commands reply with a message that only you can see.

### Applying a profile

When you apply a profile, the plugin updates the current server's profile through Discord's own endpoints, then re-reads your profile to check that each part actually changed. If something did not apply (for example the avatar rate limit or an item you do not own), you get a short note next to the result instead of a silent failure.

Notes:

- Discord limits how often you can change your server avatar. If you hit that limit, wait 10–15 minutes and try again.
- Per-server avatar, banner and bio generally require Nitro.
- Collectibles (effects, decorations, nameplates, frames) are sent together in one request. If Discord rejects the combined request, the plugin retries each item on its own.

### Folders and favorites

- Mark profiles as favorites with `/fav_per` or the star button in `/show_per`.
- Group profiles with `/folder_per`. Folders and favorites appear as filters at the top of `/show_per`.

### Sharing with keys

`/key_per` turns profiles into text keys that you can send to a friend, who imports them with `Insert the key`. Large profiles are split into several parts; paste every part, one after the other. Keys are an easy way to move your profiles to another device when device storage is not available for backups.

### Backups

The plugin includes a **Backup Manager** in its settings page:

- **Automatic backup** saves your profiles to a file on the device after every change, and restores them automatically if the plugin comes back empty (for example after reinstalling).
- **Create backup now** makes a manual backup.
- **Restore** replaces all current profiles with the backup. **Merge** only adds the profiles that are missing.
- If device storage is not available, backups cannot be saved; use keys to export your profiles instead.

You can also use `/backup_per` from chat.

### New server profile

Turn on `/newserver_per on` and the plugin applies a profile when you join a server. In the plugin settings you choose which profiles it may pick from; if nothing is selected, it picks from all of your profiles.

### Settings

Open the plugin's settings page to:

- Switch the language between **English** and **العربية**
- Create and manage backups
- Choose the profiles used for new servers
- Manage saved profiles

---

## SKU ID (experimental)

`/sku_id` lists the SKU IDs of the items in your Discord wishlist, with the item name when it can be found.

This plugin depends on undocumented parts of the Discord client. It may return an empty list, an error message that lists what it tried, or stop working after a Discord update. If it fails, the error text contains the details needed to adjust it.

---

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Commands do not show up | Reopen the chat, or restart Discord after installing or updating. |
| "Failed to download" when installing | The `url` in `index.json` must match the uploaded file name exactly, and GitHub Pages can take a minute or two after a push. Open the URL in a browser to confirm it downloads. |
| An item was not applied | You may not own it, or the server may not allow it. The note after the command tells you which part failed. |
| Avatar was not applied | Discord's avatar rate limit. Wait 10–15 minutes. |
| Profiles disappeared after reinstalling | Make sure Automatic backup is on, then restore from the Backup Manager, or import a key. |

---

## Repository layout and releases

```
index.json                         # plugin index read by Valenced
abujlmbo.per-profile@<version>.zip # Per Profile releases
abujlmbo.sku-id@<version>.zip      # SKU ID releases
```

Each release zip contains two files:

```
manifest.json
index.js
```

### Publishing a new version

1. Bump `version` in the plugin's `manifest.json`.
2. Zip `manifest.json` and `index.js` and name the file `<plugin-id>@<version>.zip`.
3. Compute the checksum and size:

   ```sh
   sha256sum abujlmbo.per-profile@1.1.1.zip
   stat -c %s abujlmbo.per-profile@1.1.1.zip
   ```

4. Upload the zip next to `index.json`.
5. Add the version to `index.json` with its `url`, `sha256`, `size` and `dependencies`, and update `channels.latest`.

Example entry:

```json
"abujlmbo.per-profile": {
  "name": "Per Profile",
  "description": "Save and apply server profiles",
  "author": "Abujlmbo",
  "icon": "ic_profile_24px",
  "channels": { "latest": "1.1.1" },
  "versions": {
    "1.1.1": {
      "url": "https://abujlmbo.github.io/save-profaile/abujlmbo.per-profile@1.1.1.zip",
      "sha256": "<sha256 of the zip>",
      "size": 0,
      "dependencies": {
        "valenced.api": { "version": ">=1 <2" },
        "discord": { "version": "*" }
      }
    }
  }
}
```

Keep older versions in `versions` if you want users to be able to roll back. Any change to the zip, even re-zipping, changes the checksum, so recompute it every time.

---

## Author

Made by **Abujlmbo**.
