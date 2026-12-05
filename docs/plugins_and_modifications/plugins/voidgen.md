---
id: voidgen
title: VoidGen
slug: /plugins/voidgen
hide_table_of_contents: false
sidebar_label: VoidGen
description: Generate empty void worlds for lobbies, skyblock islands and custom maps with the VoidGen plugin.
keywords:
  - VoidGen
  - Void world
  - Empty world
  - Skyblock
  - Lobby
  - Multiverse
  - Paper
  - Spigot
  - Minecraft
---

## What does it do?

VoidGen allows you to generate empty worlds without normal terrain. These worlds are useful for building lobbies, skyblock islands, or maps where you want to build everything yourself.

You can use it for your server's main world or create additional void worlds with Multiverse. [GitHub](https://github.com/NicoNekoDev/VoidGen)

## Installation

Download a [VoidGen release](https://github.com/NicoNekoDev/VoidGen/releases) compatible with your server version.

1. Open your server's **Console** in the Bloom panel and click **Stop**.
2. Open the **File Manager** and [upload](/file-manager-controls#uploading-files-without-sftp) the `.jar` file to your server's `plugins` folder.
3. Start your server. When it has finished starting, type `plugins` in the console. `VoidGen` should be in the list, in green.

If you need more help, check out our [plugin installation guide](/installing-plugins).

## Creating a void world

Choose the method below depending on whether you want an additional world or want to use VoidGen for your main world.

### Using Multiverse

Install [Multiverse-Core](/plugins/multiverse) alongside VoidGen, then run this command in-game to create a world named `voidworld`:

```text
/mv create voidworld normal --generator VoidGen --world-type flat
```

Replace `voidworld` with the name you want to use. Choose a new name that doesn't belong to an existing world.

These commands use the syntax from the [current Multiverse documentation](https://mvplugins.org/core/how-to/customise-world-creation/).

Switch to Creative mode before entering the world so you can fly while setting up your build:

```text
/gamemode creative
/mv tp voidworld
```

You'll need operator status or the appropriate permissions to run these commands. See the [Multiverse usage guide](https://mvplugins.org/core/fundamentals/basic-usage/) for more information.

### Using VoidGen for your main world

Stop your server, then open `server.properties` in the File Manager. Find the `level-name` setting:

```properties
level-name=world
```

Open `bukkit.yml` in the same directory and add the following:

```yaml
worlds:
  world:
    generator: VoidGen
```

Replace `world` with the name from `level-name`. Use spaces for indentation, not tabs.

If your file already has a `worlds:` section, add your world underneath it instead of creating a second one. For example, if it looks like this:

```yaml
worlds:
  lobby:
    generator: SomeOtherGenerator
```

Change it to this:

```yaml
worlds:
  lobby:
    generator: SomeOtherGenerator
  world:
    generator: VoidGen
```

Save your changes before starting the server.

:::important
VoidGen only affects newly generated chunks. Existing terrain will remain. If you want to replace an existing world completely, back it up and follow our [world reset guide](/world-reset) before starting the server.
:::

This example configures the Overworld only. See the [VoidGen setup guide](https://github.com/NicoNekoDev/VoidGen/blob/master/docs/tutorial.md) for additional worlds and generator options.

## Troubleshooting

If new chunks generate normal terrain, check that VoidGen loaded successfully in your server console. Also check that the world name in `bukkit.yml` matches your world exactly and that the indentation is correct.

Restart your server after changing the generator settings.

---

## Info

- [Downloads](https://github.com/NicoNekoDev/VoidGen/releases)
- [GitHub](https://github.com/NicoNekoDev/VoidGen)
- [Setup guide and generator options](https://github.com/NicoNekoDev/VoidGen/blob/master/docs/tutorial.md)
