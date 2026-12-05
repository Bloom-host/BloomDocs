---
id: invsee
title: InvSee++
slug: /plugins/invsee
hide_table_of_contents: false
sidebar_label: InvSee++
description: View and edit players' inventories and ender chests, even when they are offline, with the InvSee++ plugin.
keywords:
  - InvSee++
  - Invsee
  - Endersee
  - Inventory
  - Ender chest
  - Moderation
  - Spigot
  - Paper
  - Minecraft
---

## What does it do?

InvSee++ lets you and your staff look inside a player's inventory and ender chest, and change what is in them. It also works when the player is offline, even if they have never joined your server.

This is useful for checking reports of stolen items, giving back items a player lost, or removing items that should not be there.

## Installation

Download `InvSee++.jar` from [Modrinth](https://modrinth.com/plugin/invsee-plus-plus), [SpigotMC](https://www.spigotmc.org/resources/invsee.82342/) or [GitHub](https://github.com/Jannyboy11/InvSee-plus-plus/releases).

InvSee++ works on Spigot, Paper, Purpur and other Bukkit-based server software, from Minecraft 1.8.8 to 26.3. It does not work on Folia. You can find the full list in the plugin's [supported server software table](https://github.com/Jannyboy11/InvSee-plus-plus#supported-server-software).

1. Open your server's **Console** in the Bloom panel and click **Stop**.
2. Open the **File Manager** and [upload](/file-manager-controls#uploading-files-without-sftp) `InvSee++.jar` to your server's `plugins` folder.
3. Start your server. When it has finished starting, type `plugins` in the console. `InvSeePlusPlus` should be in the list, in green.

If you need more help, see our [plugin installation guide](/installing-plugins).

## Usage

By default, only server operators can use InvSee++. If you are not an operator yet, type this in your server's console first, using your own Minecraft name instead of `Steve`. In the console, you don't type a `/`.

```text
op Steve
```

:::caution
Operators can view **and** edit straight away. Editing changes the player's real items, and anything you take out is removed from that player. Double-check before you move items, and [make a backup](/backups) first if you are about to make big changes.

If something goes wrong, you can roll back just that player. While they are offline, restore their file `world/playerdata/<UUID>.dat` from a backup with [Quick Restore](/backups#quick-restoring-backups). If your world has a different name, use that folder instead of `world`.
:::

Run these commands in-game, replacing `<player>` with the player's name:

```text
/invsee <player>
/endersee <player>
```

`/invsee` opens the player's inventory, and `/endersee` opens their ender chest. You can also use the shorter `/isee` and `/esee`.

If the player has changed their name, use their UUID instead. A UUID is a player's permanent ID, and it stays the same when they change their name. Your console shows it when they join, in a line that starts with `UUID of player`.

For staff who are not operators, you choose what they can do. With only the view permission, they can look but cannot move anything. To take, add or move items, they need the edit permission (see [Permissions](#permissions) below).

## Permissions

| Permission | Purpose |
| --- | --- |
| `invseeplusplus.invsee.view` | View inventories |
| `invseeplusplus.invsee.edit` | Edit inventories (includes view) |
| `invseeplusplus.endersee.view` | View ender chests |
| `invseeplusplus.endersee.edit` | Edit ender chests (includes view) |
| `invseeplusplus.view` | Both view permissions |
| `invseeplusplus.edit` | Both edit permissions |

You'll need a permissions plugin to give these out. The examples below use LuckPerms. If you run them in the panel console, leave out the `/`.

We recommend giving most staff view access only, and edit access only to staff you trust with players' items.

**Use your own groups.** To see the groups you already have, run `/lp listgroups`. Then give each group the access it needs, replacing `<group>` with the group's name.

For groups that should only look:

```text
/lp group <group> permission set invseeplusplus.view true
```

For groups that can also move items:

```text
/lp group <group> permission set invseeplusplus.edit true
```

If one group inherits from another (for example `admin` inherits from `mod`), it gets that group's permissions too, so you only need to set them once.

**Just one player?** Use `/lp user <name> permission set invseeplusplus.view true` instead. The player needs to have joined your server at least once.

**No staff groups yet?** Create one with `/lp creategroup <group>` first. Our [LuckPerms guide](/multiplatform/luckperms#getting-started) walks you through setting up groups.

**Prefer clicking?** Run `/lp editor` to manage groups in your browser. See [Using the web editor](/multiplatform/luckperms#using-the-web-editor).

### Protecting players

You can stop certain players' inventories from being viewed, for example your own. Nobody has these by default.

| Permission | What it does |
| --- | --- |
| `invseeplusplus.exempt.invsee` | This player's inventory cannot be viewed |
| `invseeplusplus.exempt.endersee` | This player's ender chest cannot be viewed |
| `invseeplusplus.bypass-exempt.invsee` | Can view inventories of protected players |
| `invseeplusplus.bypass-exempt.endersee` | Can view ender chests of protected players |

## Troubleshooting

**The command does not exist.** Check your server console during startup to see if InvSee++ loaded without errors. Also check that your server software and Minecraft version are supported, as listed under [Installation](#installation).

**You cannot open a player's inventory or ender chest.** If you are the server owner, check that you are an operator (see [Usage](#usage)). Otherwise, check that you have the view permission for that command. The player may also be protected. See [Protecting players](#protecting-players).

**You can see the items, but cannot change them.** You need the edit permission for that command: `invseeplusplus.invsee.edit` for inventories or `invseeplusplus.endersee.edit` for ender chests.

---

## Info

- Downloads: [Modrinth](https://modrinth.com/plugin/invsee-plus-plus), [SpigotMC](https://www.spigotmc.org/resources/invsee.82342/) and [GitHub](https://github.com/Jannyboy11/InvSee-plus-plus/releases)
- Optional add-ons on GitHub: `InvSee++_Give.jar`, `InvSee++_Clear.jar` and `InvSee++_Clone.jar`. You do not need these for this guide.
- [Documentation, commands and permissions](https://github.com/Jannyboy11/InvSee-plus-plus#readme)
- Support: [GitHub issues](https://github.com/Jannyboy11/InvSee-plus-plus/issues) and the [InvSee++ Discord](https://discord.gg/Z8WCDHHcdJ)
