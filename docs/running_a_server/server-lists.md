---
id: server-lists
title: Server Lists and Voting
slug: /server-lists
hide_table_of_contents: false
sidebar_label: Server Lists and Voting
description: Add your Minecraft server to server lists, reward players for voting, and fix votes that don't arrive.
keywords:
  - Server list
  - Voting
  - Vote
  - Votifier
  - VotifierPlus
  - NuVotifier
  - VotingPlugin
  - Minecraft
---

## What are server lists?

Server lists are websites where players look for a new server to join. Players can also vote for your server there, which moves it up the list. With a couple of plugins, you can give them a reward each time they vote.

This guide is for a single Paper or Spigot server. If you run a network with a proxy, the setup is different.

## Installation

You need two plugins:

- [VotifierPlus](https://www.spigotmc.org/resources/votifierplus.74040/) receives the votes from the lists.
- [VotingPlugin](https://www.spigotmc.org/resources/votingplugin.15358/) gives players their reward.

If you already use NuVotifier you can keep it, just don't install VotifierPlus next to it. Set it up with our [NuVotifier guide](/plugins/votifier) and skip to [Adding your server to a list](#adding-your-server-to-a-list).

1. [Upload](/file-manager-controls#uploading-files-without-sftp) both `.jar` files to your server's `plugins` folder and restart your server.
2. Open the [Ports & Connections](/ports-and-connections) tab, click **Open Port**, type in `8192` and click **Open Port** again. If you get a different port, use that one in the next step.
3. In the File Manager, open `plugins/VotifierPlus/config.yml`. VotifierPlus picks a random port the first time it starts, so change it to the one you just opened, and turn on `TokenSupport`:

```yaml
port: 8192
TokenSupport: true
```

4. Save the file and restart your server again.

## Adding your server to a list

Here are some lists you can start with. Three or four are plenty, since most players won't vote on ten sites every day.

| List | Service name |
| --- | --- |
| [Minecraft.Buzz](https://minecraft.buzz) | `Minecraft.Buzz` |
| [Minecraft-MP.com](https://minecraft-mp.com) | `Minecraft-MP.com` |
| [MinecraftServers.org](https://minecraftservers.org) | `MinecraftServers.org` |
| [minecraftserverslist.org](https://minecraftserverslist.org/add-server) | `minecraftserverslist.org` |
| [Planet Minecraft](https://www.planetminecraft.com/servers/) | `PlanetMinecraft.com` |
| [TopG](https://topg.org/minecraft-servers/) | `TopG.org` |

You will need the service name later, for the rewards.

When you add your server, use a domain or a [free subdomain](/ports-and-connections#free-subdomains-for-players) instead of the IP address. That way you won't have to edit every list if your IP changes. Some lists also ask you to put a code in your [MOTD](/motd) to prove the server is yours. You can remove it afterwards.

Then look for the Votifier settings on the list and fill in:

- Your server's address. If the list can't connect with your domain, try the IP address from the Ports & Connections tab.
- The port you opened.
- Your token or public key, whichever the list asks for. The token is in `plugins/VotifierPlus/config.yml`, next to `default` under `tokens`. The public key is everything inside `plugins/VotifierPlus/rsa/public.key`.

With NuVotifier, both files are in `plugins/Votifier` instead.

:::caution
Anyone with your token can send fake votes to your server, so only give it to lists you use. Never share `private.key`.
:::

## Setting up rewards

Open `plugins/VotingPlugin/VoteSites.yml` and add each list under `VoteSites`. This example gives 3 diamonds for a vote on Planet Minecraft:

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

`ServiceSite` has to be exactly the same as the service name of the list, or players won't get anything. Run `av reload` in your console when you are done. Players can now see your links with `/vote`.

## Testing a vote

First, join your server and run this in the console, using your own Minecraft name instead of `Steve`:

```text
votifierplus test Steve PlanetMinecraft.com
```

If you use NuVotifier, run this instead:

```text
testvote Steve serviceName=PlanetMinecraft.com
```

You should get your reward. This only tests your plugins, not your port, so go to the list next and vote for your server like a player would. Many lists also have a button to send a test vote.

## My votes don't arrive

- **The list says the connection was refused or timed out:** check that the port in `config.yml` is the same one you opened in Ports & Connections, and that you restarted your server after opening it.
- **The list says the token is wrong:** copy it again and make sure `TokenSupport` is set to `true`.
- **The vote shows in your console, but you get no reward:** the service name doesn't match. Copy it from your console into `ServiceSite`.
- **The test command works, but real votes don't:** check the address, port and token or public key you gave the list.

If you are still stuck, open a ticket on our [Discord](https://discord.gg/bloom).
