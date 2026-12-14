# SMP+

An all-in-one Minecraft plugin for SMP servers with over 100+ Features.
(Every Feature is Off by default)

## Features

in-game menu command: `/menu`.

### Server and world
- **Single sleep**
- **Creeper, enderman and ghast guard**
- **No gravity**
- **Anti fire spread**
- **Block decay**
- **Anti crop trampling**
- **Silk touch spawners**
- **Auto replant**

### Items and crafting
- **Tree miner and vein miner**
- **Easy recipes**
- **Anvil fix**
- **Instant brewing**
- **Stack potions**
- **String duper**
- **Book size limit**
- **Reopenable vaults / disable vaults**
- **Apple drops**

### Combat and PvP
- **Cooldowns**
- **Disable PvP**
- **Damage limiters**
- **Shield fixes**
- **Ban breach swapping**
- **Mace settings**
- **Totem effects**
- **Anti pearl stasis**
- **Natural regen**
- **Health modifier**
- **Combat log**

### Bans and limits
- **Ban explosives, netherite, tipped arrows, draining**
- **Potion ban and item ban**
- **Mob disabler**
- **Dimension ban**
- **Death ban**
- **Block mechanics**
- **Void protection**
- **Anti VPN**

### Anti cheat and anti xray
- **Anti xray**
- **Anti seed cracking**
- **Anti HP and anti durability**
- **Mod detector**
- **Chat filter**
- **No chat reports**

### Players and admin
- **Locator bar**
- **Player tracker**
- **Maintenance mode**
- **Setting notifier**
- **Clumps**
- **Infinite restock**
- **Pickup villagers**
- **Render distance**
- And many much more!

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

Every command except /menu and /smpplus is off by default and can be turned on in the menu
## Permissions

- `smpplus.admin` – all admin commands.
- `smpplus.staff` – ban, mute, freeze, heal, rtp, broadcast, reports, back and home. 
- `smpplus.notify` – receives setting change messages. 
- `smpplus.chatfilter.bypass` – ignores the chat filter. 
- `smpplus.report` – can review and see reports

## Requirements

- Paper 1.21.6 or newer.
- Java 21.

Soft Dependencies:

- **PacketEvents** – needed for Anti HP, Anti Durability, Anti Seed Cracking and Mod Detector.
- **WorldEdit** or **FastAsyncWorldEdit** – needed for Arena Repair.

## Install

1. Drop `SMPPlus-1.0.jar` into your server's `plugins` folder.
2. Start the server. 
3. Join and run `/menu`. 

## Notes

- Anti xray and shield fixes change Paper's own config files
- 
