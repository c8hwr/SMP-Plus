# SMP+

An all-in-one Minecraft plugin for SMP servers.
(Every Feature is Off by default)

## Features

in-game menu: `/menu`.

### Server and world
- **Single sleep** – one sleeping player skips the night.
- **Creeper, enderman and ghast guard** – stops these mobs from breaking blocks.
- **No gravity** – stops sand and gravel from falling.
- **Anti fire spread** – stops fire from spreading.
- **Block decay** – makes blocks such as cobweb decay after a set time.
- **Anti crop trampling** – keeps farmland from turning back to dirt.
- **Silk touch spawners** – lets players pick up spawners with a silk touch pickaxe.
- **Auto replant** – replants fully grown crops when a player breaks them.

### Items and crafting
- **Tree miner and vein miner** – break a whole tree or ore vein at once.
- **Easy recipes** – cheap crafts for cobweb, golden apple and experience bottle.
- **Anvil fix** – removes the anvil "too expensive" limit.
- **Instant brewing** – brewing stands finish at once.
- **Stack potions** – lets players stack potions.
- **String duper** – brings back the string duper glitch.
- **Book size limit** – caps the pages in a writable book.
- **Reopenable vaults / disable vaults** – controls trial vaults.
- **Apple drops** – boosts apple drops from leaves.

### Combat and PvP
- **Cooldowns** – cooldown limits for mace, spear, shield, pearl, wind charge, trident, golden apple and chorus fruit.
- **Disable PvP** – stops players from hurting each other.
- **Damage limiters** – caps damage from dripstone, mace, TNT, TNT minecart, crystals and arrows.
- **Shield fixes** – turns on shield stuns and attribute swapping.
- **Ban breach swapping** – stops breach swapping with the mace.
- **Mace settings** – heavy core drops, one time craft and shield breaker.
- **Totem effects** – keeps potion effects after a totem pops.
- **Anti pearl stasis** – breaks pearl chambers.
- **Natural regen** – stops natural health regeneration.
- **Health modifier** – changes the max health of all players.
- **Combat log** – tags players in combat. Blocks commands, elytra, chests and riptide while tagged.

### Bans and limits
- **Ban explosives, netherite, tipped arrows, draining** – blocks these items and actions.
- **Potion ban and item ban** – pick potions or items to ban.
- **Mob disabler** – stops the mobs you pick from spawning.
- **Dimension ban** – blocks the nether or the end.
- **Death ban** – bans a player when they die.
- **Block mechanics** – turns block placing and breaking on or off.
- **Void protection** – teleports a falling player back to land.
- **Anti VPN** – blocks VPNs and alt accounts.

### Anti cheat and anti xray
- **Anti xray** – needs a restart. Writes the setting into Paper's `paper-world-defaults.yml`.
- **Anti seed cracking** – hides the real seed. Needs PacketEvents.
- **Anti HP and anti durability** – hides health and durability from hacks and mods. Needs PacketEvents.
- **Mod detector** – kicks players who join with a flagged mod. Comes with a large preset list of known mods. Needs PacketEvents.
- **Chat filter** – blocks spam and bad words. You can edit the word list in game.
- **No chat reports** – makes chat impossible to report.

### Players and admin
- **Locator bar** – turns the vanilla locator bar off.
- **Player tracker** – tracks a player with a compass.
- **Maintenance mode** – kicks everyone but admins and adds a red line to the MOTD.
- **Setting notifier** – tells admins when a player changes a setting.
- **Clumps** – merges nearby XP orbs.
- **Infinite restock** – restocks villager trades on a timer.
- **Pickup villagers** – lets players pick villagers up.
- **Render distance** – forces a view and simulation distance limit.

Some features need a restart. The menu shows a warning on those items.

## Commands

| Command | What it does |
| --- | --- |
| `/menu` | Opens the main settings menu. |
| `/smpplus` (alias `/smp`) | Plugin admin commands. |
| `/invsee <player>` | Opens a player's inventory. |
| `/enderchestsee <player>` (alias `/ecsee`) | Opens a player's ender chest. |
| `/heal [player]` | Heals a player. |
| `/freeze <player>` | Freezes a player. |
| `/grace [minutes]` | Starts a PvP grace period. |
| `/ban <player> <reason>` / `/unban <player>` / `/banlist` | Ban management. |
| `/rtp [player]` | Random teleport. |
| `/rollback [player]` | Rolls back a player. |
| `/msg`, `/reply`, `/broadcast` | Chat commands. |
| `/discord`, `/store` | Shows your Discord and store links. |
| `/back`, `/home`, `/sethome` | Position commands. |
| `/enchant`, `/mute`, `/glow`, `/unbreakable` | Small admin tools. |
| `/kit <claim\|list\|save\|load\|give\|view\|delete\|icon\|desc\|perm\|cooldown> <name>` | Kit system. |
| `/arenarepair <wand\|create\|repair\|check\|remove\|list\|auto> <name>` | Arena repair. Needs WorldEdit or FastAsyncWorldEdit. |
| `/report [queue] <player> <text>` | Report system. |
| `/rituals` | Item rituals. |
| `/altar` | Item altars. |

Commands can be hidden per rank in the menu. The default state of every
command is off, so turn on the ones your server uses.

## Permissions

- `smpplus.admin` – all admin commands. Gives `smpplus.staff` too. Default: op.
- `smpplus.staff` – ban, mute, freeze, heal, rtp, broadcast, reports, back and home. Default: op.
- `smpplus.notify` – receives setting change messages. Default: op.
- `smpplus.chatfilter.bypass` – ignores the chat filter. Default: false.
- Every command also has its own node, such as `smpplus.ban` or `smpplus.kit`. Default: op.
- `smpplus.report` – files a report. Default: true.

## Requirements

- Paper 1.21.6 or newer (built against Paper 1.21.11).
- Java 21.

Optional plugins:

- **PacketEvents** – needed for anti HP, anti durability, anti seed cracking and mod detector. Without it, the server locks down while those features are on.
- **WorldEdit** or **FastAsyncWorldEdit** – needed for arena repair.

## Install

1. Drop `SMPPlus-1.0.jar` into your server's `plugins` folder.
2. Start the server. A `config.yml` is written on first start.
3. Join and run `/menu`. Turn on the features you want.
4. Set your links:
   ```yaml
   discord-link: "https://discord.gg/yourserver"
   store-link: "https://yourstore.com"
   ```

You can change most settings in the menu. You can also edit `config.yml`
by hand and run `/smpplus reload`.

The plugin never loses a config. If `config.yml` cannot be read, it keeps
the old file as `config.yml.broken` and writes a fresh one.

## License

Copyright (c) 2026 c8hwr. All rights reserved.

This plugin is closed source. You may download and use the released jar on
your own server. You may not:

- copy, change or share the code,
- decompile or reverse engineer the jar,
- sell the plugin or a changed copy of it,
- share the jar on other sites.

Ask the author for written permission before any other use.

## Notes

- Anti xray and shield fixes change Paper's own config files. They need a
  server restart to apply.
- The `/discord` and `/store` menus let you edit the links in game. The new
  link is saved to `config.yml`.

## Author

c8hwr
