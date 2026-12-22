---
id: geysermc
title: GeyserMC
slug: /multiplatform/geysermc
hide_table_of_contents: true
sidebar_label: GeyserMC
description: A bridge between Bedrock Edition and Java Edition.
keywords:
  - Bedrock
  - Java
  - Geyser
  - GeyserMC
  - BungeeCord
  - Fabric
  - NeoForge
  - Spigot
  - Paper
  - Standalone
  - Velocity
  - ViaProxy
  - Pterodactyl Panel
  - Minecraft
  - Nethernet
---

Geyser translates network traffic so Bedrock players can join Java servers. It makes the server think the player is a Java Edition client, allowing Bedrock clients to connect to Java servers running the latest Minecraft versions.

## Installation

[Download the plugin](https://geysermc.org/download) according to your platform and upload the `.jar` into your `plugins` or `mods` folder. Restart the server once to generate the configuration files.

If you need help installing plugins, check out our [plugin installation guide](/installing-plugins).

Once installed, go to the **Ports & Connections** tab in DuckPanel and [open a new port](/ports-and-connections#opening-a-port) using `19132`. While 19132 is the default, you can use any available port assigned to your server. Keep it open on both TCP and UDP.

After opening the port, update the `port:` value in Geyser's `config.yml` to match your new port (if not the default), then [set up NetherNet](#configuring-nethernet) and restart the server.

:::important
Players on consoles must follow the [Geyser console connection instructions](https://wiki.geysermc.org/geyser/using-geyser-with-consoles/) as consoles do not allow joining custom servers by default.
:::

:::note
If you are also using Floodgate, set `auth-type` to `floodgate` in your Geyser `config.yml`.
:::

---

## Configuring NetherNet

Since Bedrock Edition 26.60, Bedrock players connect with the [NetherNet](/nethernet) protocol instead of RakNet, so Geyser has to be set up for it or Bedrock players can't join.

The **Bedrock - GeyserMC** server type (standalone Geyser) comes with NetherNet already set up. If you installed Geyser as a plugin or mod, set it up by following these steps:

1. Open Geyser's `config.yml`, such as `plugins/Geyser-Spigot/config.yml` on Paper or `config/Geyser-Fabric/config.yml` on Fabric.
2. Update the `bedrock` section as shown below, then restart the server.

```yaml title="config.yml"
bedrock:
  address: 0.0.0.0
  # Geyser's port. NetherNet uses it on TCP for signaling
  port: 19132
  # 0 uses the same port on UDP for every player's gameplay
  webrtc-port: 0
  transport: nethernet
  signaling:
    # The server's public IP, without a port
    advertise-addresses: ['<your-server-public-ip>']
```

- `port` is the port you opened for Geyser, with both **TCP** and **UDP** open. Geyser multiplexes, so this one port is enough for every player.
- Replace `<your-server-public-ip>` with your server's IP address, which the [Ports & Connections](/ports-and-connections) tab shows next to each port. Enter only the IP, such as `203.0.113.25`, without the port.

### Connecting With a Domain

iOS requires signaling over HTTPS (TLS), so iOS players can't join a NetherNet server with only an IP address.

Connecting through a domain with HTTPS also removes the "trust on first use" prompt for everyone else.

Our TLS proxy adds HTTPS in front of Geyser's port. To use it, add a connection through the TLS proxy to Geyser's port, such as `19132`, in the **Ports & Connections** tab.

Bedrock players need a domain or subdomain of their own. The one your Java players join with points straight at your server, so it can't also go through the TLS proxy.

#### Using a Free Subdomain

1. Open the **Ports & Connections** tab and press **Add Connection** on Geyser's port.
2. Pick **Players, in a game**, then **Through a TLS proxy** and **A free subdomain**.
3. Enter a name for your server, pick one of our domains and press **Create**. The DNS and the proxy are set up automatically.

![Free subdomain through the TLS proxy for the signaling port](/running_a_server/nethernet/4.png)

Bedrock players can then join using the subdomain and that port, for example `yourserver.minecraft.best` with port `19132`.

#### Using Your Own Domain

1. Open the **Ports & Connections** tab and press **Add Connection** on Geyser's port.
2. Pick **Players, in a game**, then **Through a TLS proxy** and **A third party domain**.
3. At your domain's DNS provider, add the **CNAME** record the panel shows, which points your domain at our proxy. If you use Cloudflare, set it to **DNS only** (grey cloud). Cloudflare's proxy (orange cloud) only passes web ports on, so players could not join through it.
4. Type your domain into the box, and press **Add** once the record is found.

![Own domain through the TLS proxy, with the CNAME record to add](/running_a_server/nethernet/6.png)

Bedrock players can then join using your domain and the port, for example `bedrock.yourserver.tld` with port `19132`.

For more details, see our [Ports & Connections guide](/ports-and-connections#players-through-the-tls-proxy).

### Players' Real IPs

Through the TLS proxy, Geyser sees our proxy's IP address as the address of every Bedrock player, so an antibot or a per-IP limit treats them all as one player. The proxy passes each player's real IP on, and Geyser reads it once it trusts the proxy:

1. Update Geyser to its latest build. Older builds don't have this setting.
2. Add Bloom's Reverse Proxy IP to Geyser's `config.yml`:

   ```yaml title="config.yml"
   advanced:
     bedrock:
       signaling-trusted-proxies:
         - <proxy-ip>
   ```

3. Restart the server.

Replace `<proxy-ip>` with Bloom's Reverse Proxy IP for your server's location:

| Server location | Proxy IP |
| --- | --- |
| Ashburn, Miami, Dallas and Los Angeles | `51.81.83.252` |
| Europe | `135.125.238.61` |
| Singapore | `51.79.147.175` |

Enter the IP address itself, not a domain. Don't add any other IP addresses to this list, as anyone connecting from a listed address can fake their IP.

---

## Geyser Addons & Extensions

There are two ways to extend Geyser. The first is through standard server plugins or mods that interact with the Geyser/Floodgate API. The second is via **Geyser Extensions**, which are platform-agnostic and run directly inside Geyser.

To install an extension, place the `.jar` file into Geyser's `/extensions/` folder and restart the server.

### Some Examples of Addons

* [Junction ↗](https://modrinth.com/plugin/junction) provides automated group assignment using [LuckPerms](https://luckperms.net/), [Vault](https://www.spigotmc.org/resources/vault.34315/), or [VaultUnlocked](https://modrinth.com/plugin/vaultunlocked) to put Bedrock players into specific permission groups upon join.

  You can also configure edition-specific console commands that run separately for Java and Bedrock players when they join or quit, allowing you to tailor the experience for each edition.
* [GeyserReversion ↗](https://modrinth.com/plugin/geyserreversion) is like [ViaBackwards](/plugins/viaversion), but for Geyser! It allows older Bedrock clients that aren't supported natively by Geyser to be supported.
* [GeyserBlockJavaPlayers ↗](https://github.com/Camotoy/GeyserBlockJavaPlayers/releases) is a plugin that prevents Java Edition players from joining your server. This is useful if you want to make a Bedrock-only server but still want to use Geyser for some reason.
* [GeyserPreventServerSwitch ↗](https://github.com/Camotoy/GeyserPreventServerSwitch/releases) prevents Bedrock Edition players from joining specific subservers on your proxy. This is useful if you want to limit Bedrock players from joining certain subservers on your proxy, such as a PvP server.
* [Hurricane ↗](https://github.com/GeyserMC/Hurricane) is a Paper/Spigot plugin, and Fabric mod (unofficial port), that fixes some bugs that otherwise cannot be fixed without server modification, particularly bamboo and dripstone collision.

---

## Additional Resources

* [Official Website](https://geysermc.org/)
* [Wiki](https://geysermc.org/wiki/)
