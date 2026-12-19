# KnoxForge Free Starter UI Icons — HD Minecraft Server Resource Pack (v1.1)

**8 crisp HD 256×256 Minecraft server UI icons, each in a badge style and a plain style (16 icon graphics total), free from [KnoxForge Studios](https://knoxforgemc.com).**

![KnoxForge Free Starter UI Icons — badge and plain styles](assets/gallery-icons-hd.png)

> **🎮 Live in-game preview:** Test and view these icons and every KnoxForge Studios pack live in-game on our reference server at **play.knoxlandia.com (Java & Bedrock)**.

## The 8 icons

| # | Icon | Badge style | Plain style |
|---|------|-------------|-------------|
| 1 | Admin Gear | `admin_gear.png` | `admin_gear_plain.png` |
| 2 | Auction House | `auction_house.png` | `auction_house_plain.png` |
| 3 | Bank Vault | `bank_vault.png` | `bank_vault_plain.png` |
| 4 | Crate Key | `crate_key.png` | `crate_key_plain.png` |
| 5 | Legendary Crate | `crate_legendary.png` | `crate_legendary_plain.png` |
| 6 | Daily Reward | `daily_reward.png` | `daily_reward_plain.png` |
| 7 | Diamond | `diamond.png` | `diamond_plain.png` |
| 8 | Events | `events.png` | `events_plain.png` |

- **Badge style:** the icon on a gold-rimmed badge, great for menus and GUIs.
- **Plain style:** the same symbol with no badge, great for chat, scoreboards, tab lists and tight spaces.
- Every icon is 256×256 pixels, 4× supersampled for clean edges, with a dark outline, soft shading and highlights. No watermarks or overlays.

## ⬇️ Download

- **Direct download (v1.1):** [KnoxForge-Free-Starter-UI-Icons-ResourcePack-v1.1.zip](https://github.com/MrFoxzer/knoxforge-free-starter-ui-icons/raw/main/downloads/KnoxForge-Free-Starter-UI-Icons-ResourcePack-v1.1.zip)
- **Releases:** [github.com/MrFoxzer/knoxforge-free-starter-ui-icons/releases](https://github.com/MrFoxzer/knoxforge-free-starter-ui-icons/releases)
- **Also free on the website:** [knoxforgemc.com/free-starter-pack](https://knoxforgemc.com/free-starter-pack)

### What's in the zip

| Path | Contents |
|------|----------|
| `pack.mcmeta`, `pack.png` | Pack info and KnoxForge logo |
| `assets/minecraft/font/default.json` | 16 bitmap glyphs (badge + plain); keeps normal vanilla text working |
| `assets/knoxforge_ui/textures/font/icons/` | 16 glyph textures, 256×256 (8 badge + 8 plain) |
| `assets/knoxforge_ui/textures/item/icons/` | 8 badge textures for icon items |
| `assets/knoxforge_ui/models/item/icons/`, `assets/knoxforge_ui/items/icons/` | Icon item models (Java 1.21.4+) |
| `Glyph-Map.csv` | Icon id, style and Unicode character |
| `Give-Commands.txt` | `/give` commands for the 8 icon items |
| `README.txt` | In-pack instructions |

## Installation

### Single player
1. Open Minecraft Java → **Options** → **Resource Packs** → **Open Pack Folder**.
2. Copy the zip into that folder (keep it zipped).
3. Move **KnoxForge Free Starter UI Icons** to the **Selected** list and click **Done**.

### Server (no plugin needed)
1. Host the zip online and set `resource-pack=<url>` and `resource-pack-sha1=<sha1>` in `server.properties`, or merge the `assets` folder into your existing server pack.
2. Players download it when they join.

### Using the icons
Type the icon character in any text (chat format, scoreboard, tab list, menu title, item name). The characters are listed in `Glyph-Map.csv` (private-use range):

| Icon | Badge | Plain |
|------|-------|-------|
| Admin Gear | U+E73F | U+E79F |
| Auction House | U+E72A | U+E78A |
| Bank Vault | U+E72E | U+E78E |
| Crate Key | U+E717 | U+E777 |
| Legendary Crate | U+E716 | U+E776 |
| Daily Reward | U+E727 | U+E787 |
| Diamond | U+E75F | U+E7BF |
| Events | U+E752 | U+E7B2 |

Icon items (Java 1.21.4+): use the commands in `Give-Commands.txt`. Each one gives a paper item that shows the badge icon.

**Merging with other packs:** `assets/minecraft/font/default.json` replaces the default font file of any pack below it. Ours already includes the vanilla providers, so normal text keeps working. If another pack (or ItemsAdder/Oraxen/Nexo) also writes `default.json`, copy our `bitmap` providers into that file instead of overwriting it.

## Compatibility

| Platform | Support |
|----------|---------|
| Minecraft Java Edition 1.21.4 – 26.x | ✅ Resource pack (pack_format 46, supported 46–99) |
| Vanilla resource packs | ✅ Works without plugins |
| ItemsAdder | ✅ Add the PNGs as font images / glyphs |
| Oraxen | ✅ Add the PNGs as font glyphs |
| Nexo | ✅ Add the PNGs as font glyphs |
| Bedrock via Geyser | ⚠️ Bedrock players joining through Geyser see custom glyphs only with a converted Bedrock pack |

## License

Free for personal and commercial Minecraft servers. You may not resell or redistribute it as a standalone asset pack. See [LICENSE](LICENSE).

## More from KnoxForge Studios

Buy direct at **[knoxforgemc.com](https://knoxforgemc.com)** and save up to $4 per pack compared with marketplaces.

| Product | Direct price |
|---------|-------------|
| UI & Game-Mode Icons Mega Pack (96+ HD icons) | $14.99 direct |
| Interactive 3D Plushies & Collectibles Pack (28 items + click-to-squish plugin & `/kfplushie` GUI) | $16.99 direct |
| Custom 3D Armor & Gear Sets Mega Pack (15 sets / 148 items) | $22.99 direct |
| Custom Winter Village Spawn & Modular Schematics Pack (Minecraft 26.3+ only) | $19.99 direct |
| Custom 1-on-1 Full Minecraft Servers & Custom Dev Commissions | $49 deposit (smaller work from $25) |
| Complete All-Access Bundle (Packs 1–4) | $69.99 direct |

Standalone plugins are not sold.

---

**🎮 Live in-game preview:** Join **play.knoxlandia.com (Java & Bedrock)** to test and view KnoxForge Studios assets live in-game.

KnoxForge Studios · [knoxforgemc.com](https://knoxforgemc.com)
