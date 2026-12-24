---
id: server-lists
title: How to Get Your Server on Server Lists
slug: /server-lists
hide_table_of_contents: false
sidebar_label: Server lists and voting
description: How to add your Minecraft server to server lists, receive their votes, reward players, and find out why a vote does not arrive.
keywords:
  - Server list
  - Voting
  - Vote sites
  - Votifier
  - VotifierPlus
  - NuVotifier
  - VotingPlugin
  - Test vote
  - Minecraft
---

## Overview

Server lists are websites where players look for a server to join and vote for the ones they like. This guide covers adding your server to a few of them, receiving their votes with VotifierPlus, rewarding players with VotingPlugin, and checking that a vote arrives. It covers a single Paper or Spigot server, not a proxy network.

**Related Pages:**
- [Installing plugins](/installing-plugins)
- [NuVotifier](/plugins/votifier)
- [Ports & Connections](/ports-and-connections)
- [How to change your MOTD](/motd)

---

## Prerequisites

Before following this guide, make sure you have:
- [ ] A Paper or Spigot server that is online and that players can join from outside your network
- [ ] Access to [DuckPanel](https://mc.bloom.host)
- [ ] [VotifierPlus](https://www.spigotmc.org/resources/votifierplus.74040/), which receives the votes
- [ ] [VotingPlugin](https://www.spigotmc.org/resources/votingplugin.15358/), or another plugin that rewards votes

### Important Definitions

| Term | Definition |
|------|------------|
| **Votifier** | The way a list tells your server that somebody voted. VotifierPlus and NuVotifier are plugins that listen for it. |
| **Token** | A secret in the plugin's configuration that newer lists use to sign votes (Votifier v2). |
| **Public key** | A longer text that older lists use instead (Votifier v1). |
| **Service name** | The name a list puts on its votes. Your reward plugin uses it to tell the lists apart. |

---

## How Server Lists Work

Most lists rank servers by the votes they received that month. A player opens your page on the list, types their Minecraft name and votes. The list then sends the vote to your server, and your reward plugin gives the player something in return.

Three or four lists are enough to start with. Players rarely vote on more than a handful each day, and every list is one more page to keep up to date.

These are some of the lists that send votes through Votifier, in alphabetical order:

| List | Service name |
|------|--------------|
| [Minecraft.Buzz](https://minecraft.buzz) | `Minecraft.Buzz` |
| [Minecraft-MP.com](https://minecraft-mp.com) | `Minecraft-MP.com` |
| [MinecraftServers.org](https://minecraftservers.org) | `MinecraftServers.org` |
| [minecraftserverslist.org](https://minecraftserverslist.org/add-server) | `minecraftserverslist.org` |
| [Planet Minecraft](https://www.planetminecraft.com/servers/) | `PlanetMinecraft.com` |
| [TopG](https://topg.org/minecraft-servers/) | `TopG.org` |

A list can change its service name. The name your console shows when a vote arrives is always the right one.

---

## Setting Up VotifierPlus

:::note Already using NuVotifier?
You can keep it: the lists work with both. Follow our [NuVotifier](/plugins/votifier) page for its setup, then continue from [Adding Your Server to a List](#adding-your-server-to-a-list). Do not install both plugins on the same server.
:::

1. Upload the VotifierPlus and VotingPlugin `.jar` files to your `plugins` folder, then restart the server. See [installing plugins](/installing-plugins) if you need help.
2. In DuckPanel, open the [Ports & Connections](/ports-and-connections) tab and open a port for votes, such as `8192`.
3. Open `plugins/VotifierPlus/config.yml` in the [File Manager](/file-manager-controls). VotifierPlus picks a random port the first time it starts, so change `port` to the one you opened. Set `TokenSupport` to `true` as well, so that lists can use a token:

   ```yaml
   port: 8192
   TokenSupport: true
   ```

4. Restart the server to open the port and apply the changes.

---

## Adding Your Server to a List

### Prepare Your Listing

Have these ready, so that you can use them on every list:

- **Address**: the name players type to join, such as `play.yourserver.tld` or your [free subdomain](/ports-and-connections#free-subdomains-for-players). Use a name instead of the IP address, so your listings keep working if the IP ever changes.
- **Description**: the gamemode, the version, and what makes your server different, in the first two lines.
- **Banner**: 468 × 60 pixels is the most common size.
- **MOTD and icon**: lists usually show both. See [How to change your MOTD](/motd) and [how to add an icon](/icon).

Some lists ask you to prove that the server is yours by adding a short code to your MOTD. You can remove it once the list has seen it.

### Connect the Votes

Each list has Votifier settings on your server's page there. Fill them in with:

| Setting | Where to find it |
|---|---|
| **Address** | Your server's address |
| **Port** | `port` in `plugins/VotifierPlus/config.yml` |
| **Token** | `default`, under `tokens`, in the same file |
| **Public key** | The whole text of `plugins/VotifierPlus/rsa/public.key` |

With NuVotifier, both files are in `plugins/Votifier` instead of `plugins/VotifierPlus`.

A list asks for either the token or the public key. If it accepts both, use the token.

:::caution Keep these private
Anyone who has your token can send fake votes to your server. Give it only to lists you use, and never share `private.key` with anyone.
:::

If the list cannot connect using your domain, use the IP address shown in the [Ports & Connections](/ports-and-connections) tab for Votifier. A domain that goes through a proxy usually passes on only the game port.

---

## Giving Players a Reward

Each list needs its own entry in `plugins/VotingPlugin/VoteSites.yml`. `ServiceSite` has to match the list's service name exactly:

```yaml
VoteSites:
  PlanetMinecraft:
    Enabled: true
    Name: 'Planet Minecraft'
    ServiceSite: 'PlanetMinecraft.com'
    VoteURL: 'https://link-to-your-vote-page'
    VoteDelay: 24h
    DisplayItem:
      Material: 'DIAMOND'
      Amount: 1
    Rewards:
      Commands:
        - 'give %player% diamond 3'
      Messages:
        Player: '&aThanks for voting!'
```

Restart your server, or run `/av reload`, to apply the change. Players can then see your vote links with `/vote`.

---

## Testing a Vote

Test in this order. Each step checks a little more than the one before it.

### Step 1: Test Inside the Server

Run this in your server console, with your own Minecraft name and the service name of a list you set up:

```text
votifierplus test YourName PlanetMinecraft.com
```

With NuVotifier, the command is:

```text
testvote YourName serviceName=PlanetMinecraft.com
```

If you get the reward, your vote plugins work together. This test never leaves your server, so it does not check that the port is open.

### Step 2: Test From Outside

Many lists have a "test vote" button next to the Votifier settings. Press it and check that the vote shows in your console. This also proves that the port is open and that the token or key is right.

If the list uses a public key, it may say the vote was sent even when your server did not accept it, so trust your console.

### Step 3: Vote for Real

Vote for your own server on each list once, and check that you get the reward.

---

## Troubleshooting

| What you see | Likely cause | What to do |
|---|---|---|
| Connection refused | The port is closed, or the plugin uses another one | Check that the port in `config.yml` is the one open in [Ports & Connections](/ports-and-connections), then restart the server |
| Connection timed out | The address is wrong, or it goes through a proxy | Use the IP address from Ports & Connections |
| The vote is refused | The token is wrong or incomplete | With VotifierPlus, check that `TokenSupport` is `true`. Then copy the token again from `config.yml` |
| The vote is in the console, but there is no reward | The service name does not match | Copy the name from the console into `ServiceSite` |
| The test inside the server works, but real votes do not arrive | The list has the wrong port, token or key | Check the Votifier settings on the list |
