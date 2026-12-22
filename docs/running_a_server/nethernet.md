---
id: nethernet
title: NetherNet
slug: /nethernet
hide_table_of_contents: false
sidebar_label: NetherNet
description: Using NetherNet with supported GeyserMC, Bedrock Dedicated Server and Bedrock - PocketmineMP installs.
keywords:
  - Minecraft
  - Bedrock
  - NetherNet
  - GeyserMC
  - Geyser
  - Bedrock Dedicated Server
  - BDS
  - Axolotl-PM
  - PocketMine
---
Starting with **Minecraft: Bedrock Edition 26.60**, Bedrock players no longer connect to servers over RakNet, the networking protocol Bedrock has used until now. 

Instead, every Bedrock server has to support **NetherNet**, the new connection method Mojang has been rolling out since version 26.40. 

This page covers how NetherNet works on supported Bedrock Dedicated Server, GeyserMC and Bedrock - PocketmineMP installs.

:::warning

- Up-to-date Bedrock clients can't join servers that haven't made the switch.
- Bedrock clients older than 26.40 don't support NetherNet, so players on older versions should update to the latest version of Minecraft.

:::

---

## Supported Server Types

NetherNet is supported on three of our Bedrock server types:

- [**Bedrock - Vanilla**](#bedrock-dedicated-server): Bedrock Dedicated Server, Mojang's official server software
- [**Bedrock - GeyserMC**](#geysermc): [GeyserMC](/multiplatform/geysermc), which lets Bedrock players join a Java Edition server
- [**Bedrock - PocketmineMP**](#bedrock---pocketminemp): [Axolotl-PM](https://axolotl-pm.org), a fork of PocketMine-MP that runs PocketMine plugins

To switch your server to one of them:

1. Open your server in the [DuckPanel](https://mc.bloom.host) and go to the **Settings** tab of the server.
2. Under **Change Server Type**, set the **Server Category** to `Minecraft`.
3. Pick **Bedrock - Vanilla**, **Bedrock - GeyserMC** or **Bedrock - PocketmineMP** as the **Server Type**.
4. The files will automatically be downloaded. Note that file configurations are only applied before the first boot.

![Change Server Type in the Settings tab, with the Bedrock server types listed](/running_a_server/nethernet/1.png)

---

## Bedrock Dedicated Server

BDS now supports multiplexing, so several players share one UDP port, and a single port with both TCP and UDP enabled is sufficient. This is the primary port (`19132` in the example below):

- **TCP**: signaling
- **UDP**: gameplay, for every player

Set the player limit with `max-players` in `server.properties`, as on any other Bedrock server.

`server.properties` is automatically set up based on this. For example:

```properties
server-port=19132
server-udp-ports=203.0.113.25:19132:19132
```

- `server-port` is the TCP signaling port.
- `server-udp-ports` is the UDP gameplay port, the same port number with your server's public IP address in front. The public IP is where players connect for UDP gameplay; the TLS proxy handles the TCP signaling connection.

---

## GeyserMC

You can either use GeyserMC as a plugin on your server or as a standalone server type.

The **Bedrock - GeyserMC** pre-install is for the standalone version which comes with NetherNet support automatically configured. 

GeyserMC supports multiplexing, so a single port such as 19132 with both TCP and UDP enabled is sufficient.

Here is the necessary section for the `config.yml` / `plugins/Geyser-xxxx/config.yml`:

```yaml title="config.yml"
bedrock:
  address: 0.0.0.0
  # The main port of the server. NetherNet uses this for TCP signalling only
  port: 19132
  # Bind to the same port just with UDP for gameplay traffic
  webrtc-port: 0
  transport: nethernet
  signaling:
    # The server's public IPv4 so the clients
    # know what to connect to
    advertise-addresses: ['<your-server-public-ip>']
```

Replace `<your-server-public-ip>` with your server's IP address, which the [Ports & Connections](/ports-and-connections) tab shows next to each port. Enter only the IP, such as `203.0.113.25`, without the port.

For general Geyser plugin setup, see our [GeyserMC guide](/multiplatform/geysermc).

---

## Bedrock - PocketmineMP

The **Bedrock - PocketmineMP** server type supports NetherNet, but it isn't set up automatically. Until you configure it, Bedrock players can't connect.

It needs two ports:

- **The primary port** (`19132` in the example below), with **TCP** and **UDP** open.
- **A second port**, such as `19133`, with **UDP** open.

### Setting It Up

1. Open the [Ports & Connections](/ports-and-connections#opening-a-port) tab and press **Open Port** to add the second port. Make sure **UDP** is open on it. If you get a different port than the one you asked for, use that port number below instead of `19133`.
2. Open `pocketmine.yml` in the **File Manager** and find the `transport` section.
3. If the `transport` section is missing, or doesn't have `ice-udp-mux`, `port-range` and `advertise-addresses` under `nethernet`, your `pocketmine.yml` is from an older version:
   1. Rename it to `pocketmine.yml.old`.
   2. Restart the server, so a new `pocketmine.yml` is created with the new settings.
   3. Copy any settings you changed from `pocketmine.yml.old` into the new file.
4. Update the `transport` section as shown below, then restart the server.

```yaml title="pocketmine.yml"
transport:
  # Run RakNet and NetherNet at the same time
  name: raknet,nethernet
  nethernet:
    # All players share one UDP socket, so a single port is enough
    ice-udp-mux: true
    # The second port. It can't be the primary port, which RakNet
    # and the server list query already use
    port-range: [19133, 19133]
    # The server's public IP, without a port
    advertise-addresses:
      - <your-server-public-ip>
```

- `name` must include nethernet.
- `port-range` contains the second port you opened in the **Ports & Connections** tab, written twice, such as `[19133, 19133]` in the example above.
- Replace `<your-server-public-ip>` with your server's IP address, which the [Ports & Connections](/ports-and-connections) tab shows next to each port. Enter only the IP, such as `203.0.113.25`, without the port.

:::tip

For more detail in the console when players can't connect, set the debug level to `2` in `pocketmine.yml`:

```yaml title="pocketmine.yml"
debug:
  level: 2
```

:::

For more help, see Axolotl-PM's [NetherNet common issues](https://axolotl-pm.org/docs/faq/connecting/nethernet-common-issues#peer-did-not-open-both-data-channels-5-second-timeout-after-answer) page.

---

## Connecting With a Domain

iOS requires signaling over HTTPS (TLS), so iOS players can't join a NetherNet server with only an IP address. 

Connecting through a domain with HTTPS also removes the "trust on first use" prompt for everyone else.

Our TLS proxy adds HTTPS in front of your server's signaling port. To use it, add a connection through the TLS proxy to the **TCP** signaling port in the **Ports & Connections** tab:

- **Bedrock - Vanilla**: the primary port (`19132` above)
- **GeyserMC**: Geyser's port, such as `19132`
- **Axolotl-PM**: the primary port (`19132` above), not the second UDP port

With GeyserMC, Bedrock players need a domain or subdomain of their own. The one your Java players join with points straight at your server, so it can't also go through the TLS proxy.

### Using a Free Subdomain

1. Open the **Ports & Connections** tab and press **Add Connection** on the signaling port.
2. Pick **Players, in a game**, then **Through a TLS proxy** and **A free subdomain**.
3. Enter a name for your server, pick one of our domains and press **Create**. The DNS and the proxy are set up automatically.

![Free subdomain through the TLS proxy for the signaling port](/running_a_server/nethernet/4.png)

Players can then join using the subdomain and that port, for example `yourserver.minecraft.best` with port `19132`.

### Using Your Own Domain

1. Open the **Ports & Connections** tab and press **Add Connection** on the signaling port.
2. Pick **Players, in a game**, then **Through a TLS proxy** and **A third party domain**.
3. At your domain's DNS provider, add the **CNAME** record the panel shows, which points your domain at our proxy. If you use Cloudflare, set it to **DNS only** (grey cloud). Cloudflare's proxy (orange cloud) only passes web ports on, so players could not join through it.
4. Type your domain into the box, and press **Add** once the record is found.

![Own domain through the TLS proxy, with the CNAME record to add](/running_a_server/nethernet/6.png)

Players can then join using your domain and the port, for example `play.yourserver.tld` with port `19132`.

For more details, see our [Ports & Connections guide](/ports-and-connections#players-through-the-tls-proxy).

### Players' Real IPs With GeyserMC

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

## Technical Overview

For those curious about what happens under the hood:

- **Signaling**: Before joining, the client sends an HTTP request over **TCP** to the server's signaling endpoint, asking how to connect. You can check this in your browser as `http(s)://<ip or domain>:<port>/v1/join`  
The server replies with the details needed to set up the connection.  
The MOTD and player count shown in the server list are also fetched through signaling.
- **Gameplay**: The game connection itself runs over **WebRTC**, which uses **UDP**.
- **Ports**: The server needs a TCP port for signaling in addition to a UDP port for gameplay. Both BDS and GeyserMC support multiplexing, so one port number open on both TCP and UDP carries signaling and every player's gameplay. Axolotl-PM also multiplexes every player's gameplay onto one UDP port, but that has to be a second port, since RakNet and the server list query already use UDP on the primary port.
