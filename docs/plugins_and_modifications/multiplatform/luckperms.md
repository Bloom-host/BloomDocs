---
id: luckperms
title: LuckPerms
slug: /multiplatform/luckperms
hide_table_of_contents: false
sidebar_label: LuckPerms
description: Install LuckPerms and set up groups and permissions for your staff and players, step by step.
keywords:
  - LuckPerms
  - Permissions
  - Groups
  - Ranks
  - Spigot
  - Paper
  - Fabric
  - Forge
  - NeoForge
  - Velocity
  - BungeeCord
  - Minecraft
---

## What does it do?

LuckPerms decides who can use which commands and features on your server. Instead of making everyone an operator, you put players into groups, like `mod` or `admin`, and give each group only the permissions it needs.

LuckPerms works on Paper, Spigot, Purpur, Forge, NeoForge, Fabric, Velocity, BungeeCord and more.

### Key terms

| Term | What it means |
| --- | --- |
| Permission | The name for one thing a player can do, like `minecraft.command.ban` for the `/ban` command. Plugins list theirs in their guides. |
| Group | A set of permissions you can give to many players at once. |
| `default` group | Every player is in this group automatically. Give it the permissions all players should have. |
| Parent | A group a player or another group belongs to. A group gets all permissions of its parents (this is also called inheriting). If `admin` has `mod` as a parent, admins get every mod permission too. |
| `true` / `false` | `true` gives a permission. `false` takes it away, even if a parent group gives it. Most of the time you only need `true`, and `unset` (see [Step 4](#step-4-give-your-groups-permissions)) to remove one you added by mistake. |

---

## Installation

### Paper, Spigot, Purpur and other forks

1. [Download LuckPerms](https://luckperms.net/download) for **Bukkit**. This one works on Paper, Spigot, Purpur and other forks.
2. Open your server's **Console** in the Bloom panel and click **Stop**.
3. Open the **File Manager** and [upload](/file-manager-controls#uploading-files-without-sftp) the `.jar` file to your server's `plugins` folder.
4. Start your server. When it has finished starting, type `plugins` in the console. `LuckPerms` should be in the list, in green.

If you need more help, see our [plugin installation guide](/installing-plugins).

The Bukkit version works on most Minecraft versions. For a very old server, the download page also has **Bukkit Legacy**. If you need an older LuckPerms release, you can find it in the [version history on SpigotMC](https://www.spigotmc.org/resources/luckperms.28140/history).

### Forge, NeoForge and Fabric

1. [Download LuckPerms](https://luckperms.net/download) for Forge, NeoForge or Fabric, matching your server's mod loader. The download page only has builds for the newest Minecraft version. If your server runs an older Minecraft version, go to the [LuckPerms versions page on Modrinth](https://modrinth.com/plugin/luckperms/versions) and filter by your Minecraft version and mod loader.
2. Open your server's **Console** in the Bloom panel and click **Stop**.
3. Open the **File Manager** and [upload](/file-manager-controls#uploading-files-without-sftp) the `.jar` file to your server's `mods` folder.
4. On Fabric only, also upload [Fabric API](https://modrinth.com/mod/fabric-api) for your Minecraft version to the `mods` folder. LuckPerms needs it, and your server will not start without it.
5. Start your server. As it starts, the console should show a line saying LuckPerms was successfully enabled.

If you need more help, see our [server mod installation guide](/mods-install).

### Network installs

If you run a network with a proxy like Velocity or BungeeCord, all your servers need to share one database, such as a [MySQL database](/databases) from the panel. Follow the [LuckPerms network installation guide](https://luckperms.net/wiki/Network-Installation).

On the proxy, the command is different: type `lpv` instead of `lp` on Velocity, and `lpb` on BungeeCord. On your other servers, it stays `lp`.

### Other platforms

See the [LuckPerms installation guide](https://luckperms.net/wiki/Installation) for other platforms.

---

## Getting started

This walks you through a simple setup with a `mod` and an `admin` group. Change the group names to whatever suits your server.

Do Step 1 in your server's **Console** in the Bloom panel. After that, you can type the commands in the console or in-game. In-game, add a `/` in front, for example `/lp listgroups`. Type each command on its own and press `Enter`.

Prefer clicking? Do Step 1, then go to [Using the web editor](#using-the-web-editor).

:::important
LuckPerms only knows players who have joined your server at least once. Join your server once yourself before Step 1, and make sure your staff have joined once before you add them in Step 5.
:::

### Step 1. Give yourself access

On Paper, Spigot and Purpur, operators can already use LuckPerms commands, so if you are an operator you can skip this step. On Forge, NeoForge and Fabric, nobody can use them at first, not even operators.

To give yourself full access, type this in the **console**, using your exact Minecraft name instead of `Steve`. Copy the whole line:

```text
lp user Steve permission set luckperms.* true
```

This gives full control over LuckPerms, so only give it to yourself, the server owner. LuckPerms replies that it has set `luckperms.*` to `true` for you.

To test it, join your server and type `/lp`. If LuckPerms answers instead of saying you don't have permission, it worked.

If the console says `A user for Steve could not be found`, you haven't joined the server yet, or the name is spelled differently. Join once, then try again.

### Step 2. Create your groups

Already have groups? Run `lp listgroups` to see them, and skip this step.

```text
lp creategroup mod
lp creategroup admin
```

LuckPerms replies `mod was successfully created.` Made a typo in a name? Remove that group with `lp deletegroup` and the name, for example `lp deletegroup mdo`.

### Step 3. Make admin include everything mod has

```text
lp group admin parent add mod
```

LuckPerms replies `admin now inherits permissions from mod`. Now anything you give to `mod` also works for `admin`, so you only have to set it once.

This only works one way: admins get every mod permission, but mods don't get admin permissions.

### Step 4. Give your groups permissions

Give a permission to a group with `permission set`. For example, to let mods view players' inventories with [InvSee++](/plugins/invsee):

```text
lp group mod permission set invseeplusplus.view true
```

You can use any plugin's permission here. InvSee++ is just an example. You can find a plugin's permissions in its guide on our docs, or in the plugin's own documentation. Can't find them? See [Finding the right permission](#finding-the-right-permission).

To take a permission away again, use `permission unset`:

```text
lp group mod permission unset invseeplusplus.view
```

### Step 5. Add players to a group

Replace `Steve` with the player's name. They need to have joined your server at least once.

```text
lp user Steve parent add mod
```

The player stays in the `default` group as well. To take them out of a group, use `lp user Steve parent remove mod`.

:::caution
Operators get most permissions automatically, whatever groups they are in. If this player is an operator, type `deop Steve` in the console, or your groups won't limit them. You can stay an operator yourself.
:::

### Step 6. Check that it worked

```text
lp user Steve permission check invseeplusplus.view
```

Look for the line `Result: true`. If it says `Result: undefined` or `Result: false`, check Step 5 and the spelling of the permission.

To see all the groups a player is in, run `lp user Steve info` and look under `Parent Groups`.

### Finding the right permission

You can see the permissions your server already knows about with `lp tree`. It gives you a link to view them as a tree in your browser. To see only one plugin's permissions, add the first part of its permissions (the bit before the first dot), for example `lp tree invseeplusplus`. Plugins add to this list as their permissions get used, so a permission may only show up after someone has used that feature once.

To find out which permission a command needs:

1. Type `lp verbose on` in the console.
2. Have a player run the command.
3. Watch the console for the permissions LuckPerms checks.
4. Type `lp verbose off` when you're done.

For more ways to use it, see [Verbose](https://luckperms.net/wiki/Verbose) on the LuckPerms wiki.

### Next steps

Want a tag like `[Admin]` in front of names in chat? That's called a prefix. LuckPerms stores it, but you also need a chat plugin and [Vault](/plugins/vault) to show it. See [Prefixes, Suffixes & Meta](https://luckperms.net/wiki/Prefixes,-Suffixes-&-Meta) on the LuckPerms wiki.

---

## Using the web editor

If you'd rather click than type commands, LuckPerms has a web editor where you can create groups, add permissions and add players in your browser. You need to have done [Step 1](#step-1-give-yourself-access) first.

1. Type `lp editor` in the console, or `/lp editor` in-game.
2. Click the link it gives you to open the editor in your browser.
3. The first time, the editor asks you to run a `/lp trusteditor` command. Your code will be different from the one in the picture. Run it in-game, or in the console without the `/`. This lets the editor send changes straight to your server. You only need to do this once for each browser.

   ![The Editor Connection message asking you to run the lp trusteditor command](/plugins_and_modifications/luckperms/editor_trust.png)

4. Under **Groups** on the left, click the group you want to change. At the bottom, type a permission into **Add nodes**, press `Enter`, then click **Add**. To make the group include another group, click the **+** next to **Parent groups**.
5. Click **Apply** at the top right. Your changes go straight to your server.

   ![The LuckPerms web editor with the mod group open, a permission typed into Add nodes, and the Add and Apply buttons](/plugins_and_modifications/luckperms/editor_add_permission.png)

If you skipped the trust step, the button at the top right says **Save** instead of **Apply**. After you click it, the editor shows a command. Click the command to copy it, then run it to apply your changes.

---

## Troubleshooting

**LuckPerms commands don't work for you.** If you are not an operator, or your server runs Forge, NeoForge or Fabric, you need to do [Step 1](#step-1-give-yourself-access) from the console first.

**The console says "A user for ... could not be found".** That player hasn't joined your server yet, or the name is spelled differently. Ask them to join once, then try again.

**Staff can still use everything.** They are probably operators. Type `deop` and their name in the console, for example `deop Steve`. Also check the `default` group doesn't give the permission to everyone: `lp group default info`.

**A player still can't use a command.** Check that the permission is spelled exactly right, and that the player is in the right group with `lp user <name> info`. Then check the permission itself with `lp user <name> permission check <permission>`. If it still doesn't work, the command may need a different permission. See [Finding the right permission](#finding-the-right-permission).

**Changes from the web editor didn't apply.** If the button said **Save**, you need to run the command the editor showed you. To skip that next time, do the trust step in [Using the web editor](#using-the-web-editor).

**A Bedrock player can't be found.** Bedrock players who join through Geyser and Floodgate have a `.` in front of their name by default, for example `lp user .Steve info`. See [username prefixes](/multiplatform/floodgate#username-prefixes) in our Floodgate guide.

**`lp` doesn't work on your proxy.** On Velocity, use `lpv`. On BungeeCord, use `lpb`.

**Permissions behave strangely.** Make sure LuckPerms is the only permissions plugin on your server. Remove old ones like PermissionsEx or GroupManager.

---

## Info

- [Website and downloads](https://luckperms.net/)
- [LuckPerms wiki](https://luckperms.net/wiki/Home), including the full [usage guide](https://luckperms.net/wiki/Usage)
- [GitHub](https://github.com/LuckPerms/LuckPerms)
- [LuckPerms Discord](https://discord.com/invite/luckperms)
