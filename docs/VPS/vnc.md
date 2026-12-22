---
id: vnc
title: Connecting via VNC
hide_table_of_contents: true
sidebar_label: Connecting via VNC
description: This guide will show you how to open the VNC console for your VPS from the VirtFusion panel.
keywords:
  - VNC
  - VPS
  - VirtFusion
  - Console
  - Virtual Private Server
---

Hey Bloomers! In this guide we will be going over how to connect to your VPS via VNC using our VirtFusion panel.

VNC gives you direct access to your VPS screen, just like plugging a monitor and keyboard into it. It's useful when SSH isn't working, for example after a firewall or network config change, or when you need to see the VPS while it boots.

---

## Opening the VNC console

Head over to our [VPS Panel](https://virt.bloom.host/dashboard), sign in, and select your VPS.

Make sure you're on the **Overview** tab. In the box with your server's name, you'll see four icons. The VNC icon is the second one, the one that looks like a small terminal window (`>_`). Hovering over it shows a "VNC" tooltip.

![VirtFusion Overview tab with an arrow pointing to the VNC icon](/VPS/VNC/1.png)

Click the VNC icon and the VNC console will open in a new window.

:::tip Don't see the VNC icon?
VNC may be disabled on your VPS. You can turn it on from the **Options** tab.
:::

---

## Signing in

Once the console loads, you'll see your VPS's login prompt.

![VirtFusion VNC console with an arrow pointing to the login prompt](/VPS/VNC/2.png)

1. Click inside the black console area so your keyboard input goes to the VPS.
2. At the login prompt, type your SSH **username** and press Enter.
3. When it asks for a password, type your SSH **password** and press Enter.

:::important
Use the same password you use to connect through SSH.

Linux doesn't show anything while you type a password, not even dots or asterisks. It still works, so type the password and press Enter.
:::

---

## Pasting text into VNC

VNC sends your key presses to the VPS one at a time, so the usual Ctrl+V paste won't work for long passwords or commands. Instead, use the built-in clipboard:

![VirtFusion VNC clipboard panel with arrows pointing to the clipboard button, the text box and the Type button](/VPS/VNC/3.png)

1. Click the **clipboard** button in the toolbar at the bottom of the console.
2. Paste your text into the box that opens.
3. Click **Type** to have it typed into the VPS for you.

:::tip
**Type** works everywhere, including the login prompt. **Send** only places the text on the VPS's own clipboard, so you'd still need to paste it there yourself, which a plain Linux console can't do.
:::

Once you're signed in, you can manage your VPS exactly like you would over SSH.
