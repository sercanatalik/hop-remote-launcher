<p align="center">
  <img src="icon/AppIcon.png" width="128" height="128" alt="Hop app icon">
</p>

<h1 align="center">Hop</h1>

<p align="center">A tiny macOS menu-bar launcher for your remote computers.<br>
One click, or a few keys, to Screen Share, SSH or open files on any of your Macs,<br>
with the ones on your network and on your Tailscale network found automatically, Windows PCs and Linux machines too,<br>
a sleeping Mac woken first, wherever you are,<br>
plus your Herdr workspaces and agents.</p>

<p align="center">
  <a href="https://github.com/sercanatalik/hop-remote-launcher/releases/latest/download/Hop.zip"><b>Download</b></a> ·
  <a href="https://sercanatalik.github.io/hop-remote-launcher/"><b>Website</b></a> ·
  <a href="#install"><b>Install</b></a> ·
  <a href="#set-up-your-remote-computers"><b>Set up your remote computers</b></a> ·
  <a href="https://github.com/sercanatalik/hop-remote-launcher/releases/latest"><b>Release notes</b></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/popover-dark.png">
    <img src="docs/screenshots/popover-light.png" width="380" alt="The Hop panel: a banner for a waiting agent, then the Studio Mac as a card with Screen Share, SSH and Files buttons and its Herdr workspaces, each with its agent status and a plus button for a new tab. Two more saved Macs are tiles below it, then one Tailscale computer. Manage Macs and Quit Hop are at the bottom">
  </picture>
  &nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/mac-detail-dark.png">
    <img src="docs/screenshots/mac-detail-light.png" width="380" alt="A Mac's detail view: its name, status and response time, a large Screen Share button, then SSH, Files and a More menu, its Herdr workspaces with one line per agent, and the Mac's address with a Copy Address button">
  </picture>
</p>

---

## What it does

Click the Hop icon in the menu bar. A panel lists every Mac you use, each with a status mark: a green dot for online, a hollow ring for offline, a dashed ring while Hop is still checking.

The first Mac you saved, and any with Herdr workspaces, is a card with three labelled buttons for the things you do most. Your other saved Macs are smaller tiles with the same three as symbols, and for a nearby or Tailscale computer they appear when you point at its row:

- **Screen Share**: opens macOS's built-in Screen Sharing (`vnc://`)
- **SSH**: opens a terminal session (`ssh://`)
- **Files**: connects in Finder (`smb://`)

A button is dimmed when the Mac is online but that service appears to be off there. It still works if you click it, since the check can be a few seconds old.

Click a Mac's name for everything else: its response time, **Copy Address**, and **Wake**, which sends a Wake-on-LAN packet. Wake is offered once Hop knows the computer's MAC address. It finds that by itself the first time the computer is awake on the same network as your Mac, for saved and Tailscale computers alike, and shows it in Manage Macs as "Found automatically". You can also type one: `aa:bb:cc:dd:ee:ff`, `AA-BB-CC-DD-EE-FF`, `aabb.ccdd.eeff` or `aabbccddeeff`. Found addresses are kept on your Mac only.

You rarely need Wake itself. Choose Screen Share, SSH or Files for a computer that is offline and Hop wakes it first, shows **Waking…**, and opens the connection as soon as the computer answers. **Cancel** stops the wait; after 30 seconds Hop gives up and says **Did not wake**. This works away from home too: Hop asks another computer on that network to send the packet, and the row reads **Waking through** and its name. See [Waking from elsewhere](#waking-from-elsewhere).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/waking-dark.png">
    <img src="docs/screenshots/waking-light.png" width="380" alt="The Hop panel. MacBook Air is offline and its tile reads Waking through Studio, with a Cancel button">
  </picture>
</p>

**When a computer cannot be reached**, click its name. Hop lists what it knows and ends with the most likely reason:

```
Tailscale      offline, last seen 2 hours ago
Local network  answering at Mac-mini.local
Services       Screen Sharing off · SSH on · File Sharing off
Wake           ready

Tailscale is not running on it. It may have restarted and be waiting for someone to log in.
```

The same appears when a service is off, when a wake did not work, and when Hop reaches a computer only over the local network. It uses what the regular checks already found and connects to nothing, so opening it never wakes a computer. Hop sees whether a computer answers, not what happens after you connect: it cannot tell you why a password was refused.

A computer is marked **Asleep** in place of Offline when Hop has evidence for it: on networks with an Apple TV or HomePod, that device answers for sleeping Macs, and Hop notices. It then leaves the Mac alone until you connect, so listing it does not wake it. This holds for nearby computers too.

A Mac on Ethernet sleeps differently: nothing answers for it, and a connection to one of its services half wakes it for a few seconds, so to Hop it looks awake. Hop therefore connects to local-network addresses by itself only once every five minutes, and at once when you open the panel. With the panel closed, the status of a computer saved by a local name or IP address, and **Online · Local network**, can be up to five minutes old. Tailscale addresses are still checked every 30 seconds.

**Sleep** is in a computer's **…** menu, for Macs and Linux computers that are online with SSH on. Hop asks over SSH, the row reads **Going to sleep…** and then **Asleep**. It needs SSH that works without a question, the same as [waking from elsewhere](#waking-from-elsewhere): test with `ssh <name>` in Terminal. Hop runs `pmset sleepnow` on a Mac and `systemctl suspend` on Linux, and nothing else. If Hop would have no way to wake the computer again, it asks before putting it to sleep. Windows is not covered.

A computer you put to sleep from Hop is then left completely alone: Hop does not check it, so nothing Hop does can disturb its sleep, and no alert is sent for it. It stays marked Asleep until you connect to it, which wakes it, or press Refresh. If someone wakes it at its own keyboard meanwhile, Hop still says Asleep until then.

**Links** are buttons you add to a saved computer for whatever else it offers: a NAS's web page, a second screen. In Manage Macs, under **Links**, give each a name and an address, up to eight. Write `{host}` where the computer's address goes, for example `http://{host}:5000`, and the link keeps working when Hop reaches the computer over the local network or Tailscale renames it. An address without `http://` in front is taken as a web address. A link with `{host}` wakes a sleeping computer first, like the other buttons; any other link, such as your router's page at `192.168.1.1`, opens at once.

Macs live in three groups:

- **My Macs** are the ones you add yourself, by Bonjour name, IP address or Tailscale name. The group is shown once you have saved one.
- **Nearby** lists the computers on your local network that have Screen Sharing, Remote Login or File Sharing turned on. They appear and leave by themselves, and the group is shown only while there is one. A nearby computer is reached by its local name, such as `studio.local`, which works only on the same network.
- **Tailscale** lists every Mac on your tailnet automatically, with live online status. Hop reads it from the Tailscale app already on your Mac, so no API key is needed. An offline one says when it was last seen. Devices that other people shared with your tailnet and Mullvad exit nodes are left out.

When an online computer runs [TailRemote](https://github.com/LewisOrton/tailremote), click **TailRemote** on its row or **Connect with TailRemote** in its details to open the desktop in your browser. Hop checks the device API over HTTPS on port 7443 using the computer’s MagicDNS name. This also works for saved computers listed by short name or Tailscale IP. You only need TailRemote installed on the remote computer. To see Windows and Linux hosts, turn off **Only Macs** under **Discovery**.

Click a nearby or Tailscale computer and choose **Add to My Macs** from its **…** menu to save it, where you can rename it or set a user name. A computer is listed once: under My Macs if you saved it, otherwise under Tailscale if it is on your tailnet, otherwise under Nearby. For a computer you also reach from elsewhere, save the Tailscale one.

A saved or Tailscale computer whose own address is not answering, but which is on the same network as your Mac, is still shown as online. Its status reads **Online · Local network** and its buttons connect over the local network until its own address works again. This needs **Show nearby computers** to be on.

Saved Tailscale computers keep up with your tailnet. If a device is registered again and Tailscale gives it a new name, such as `studio-1` in place of `studio`, the saved computer follows it and keeps its name, user and MAC address. If a device has left your tailnet, Hop removes the saved computer after three checks in a row, about a minute and a half. Computers saved by a local name or an IP address are never changed.

Both kinds of discovery are under **Discovery** in the Manage Macs toolbar: **Show nearby computers**, **Show Tailscale devices** and **Only Macs**. **Wake through other computers** is there too.

**Manage Macs…** and **Quit Hop** are at the bottom of the panel. The **More** menu at the top has agent status, Open Screen Sharing, GitHub, Report an Issue and About. ⌘R refreshes, ⌘, opens Manage Macs and ⌘Q quits while the panel is open.

Hop is a single Swift file with no dependencies, no account and no telemetry, and it talks only to your own computers. Your list and its links stay in `~/Library/Application Support/Hop/hosts.json`, and the MAC addresses Hop finds in `learned.json` beside it.

### Keyboard

Set a global shortcut under **Shortcut** in the Manage Macs toolbar (⌃⌥Space, ⌃⌥H or ⌥⌘H; off by default) to open the panel from any app. Press it again to close.

With the panel open, just type to filter the list by name or address. While you type:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/keyboard-dark.png">
    <img src="docs/screenshots/keyboard-light.png" width="380" alt="The Hop panel filtered by the typed text mac: MacBook Air is outlined with its three buttons showing, and a line at the bottom names the keys">
  </picture>
</p>

| Key | Does |
|---|---|
| ↑ ↓ | Move the highlight |
| ↩ | Open the highlighted Mac's details |
| ⌘1, ⌘2, ⌘3 | Screen Share, SSH, Files on the highlighted Mac |
| esc | Clear what you typed; press again to close the panel |

### Alerts

Hop can tell you when a saved Mac goes offline or comes back, without the panel being open. Turn on **Alerts** in the Manage Macs toolbar; macOS asks once for permission to show notifications. A Mac is reported after it misses two checks, about a minute, and nothing is reported when your own Mac loses its network or has just woken. Nearby computers and Macs listed only from Tailscale are not reported until you add them to My Macs.

### Windows and Linux computers

Hop also reaches computers that are not Macs. Turn off **Only Macs** in the Manage Macs toolbar's Discovery menu to list the Windows and Linux computers on your tailnet, or add one yourself and set its **Platform** in Manage Macs. A nearby computer that is not a Mac is listed when it offers SSH or screen sharing, and is treated as a Linux machine until you save it and change its Platform.

- A **Windows** PC gets **Remote Desktop** in place of Screen Share. Hop hands the connection to a remote desktop app on your Mac, such as Microsoft's free [Windows App](https://apps.apple.com/app/id1295203466); if none is installed, the button is dimmed and takes you to it.
- A **Linux** machine keeps Screen Share, for a VNC server.

Phones, tablets and TVs on your tailnet are never listed.

### Hosts from your SSH config

If you keep machines in `~/.ssh/config`, Manage Macs lists them under **From SSH config**; click the **+** beside one to add it to My Macs with its name, address and user filled in. SSH to a Mac added this way goes through its entry in the file, so its port, key and jump host apply. Hop only reads the file.

### Share this Mac

Hop can also let your other devices reach the Mac it runs on. It does this through [TailRemote](https://github.com/LewisOrton/tailremote), a separate app that shows this Mac's screen in a browser; Hop can start it, stop it and read its state.

Choose **Share This Mac…** in the panel's **More** menu. Once TailRemote is installed, **Share this Mac** is also at the bottom of the panel, marked **Shared** or **Off**.

- **Share this Mac** starts TailRemote without its window, or stops it. While it is on, Hop shows the address to open on another device, with a copy button, and who is connected.
- Below that is what TailRemote needs: Screen Recording, Accessibility and an address from Tailscale, which takes HTTPS certificates turned on for your tailnet. TailRemote asks for the two permissions in its own window; **Open TailRemote** shows it.
- **Direct link** turns on TailRemote's listener for a network where Tailscale is not available. Anyone with one of its addresses can connect, so each carries a token; **New Token** replaces it and the addresses copied before stop working.

Hop asks TailRemote for its state only while this view is open, and when you press Refresh. Without TailRemote installed, the view says so and links to its download.

## Herdr workspaces

If you use [Herdr](https://herdr.dev) to run coding agents on your Macs, Hop shows the workspaces on each one and gets you into them. Nothing here appears unless Herdr is installed.

A Mac shows its Herdr workspaces when the Herdr desktop app has it as a machine (**Settings → Machines** in Herdr) under the same host name Hop uses. Each workspace has:

- **Open**: shows that workspace in the Herdr desktop app. In the panel, click the workspace's name.
- **New Tab**: adds a tab with a new terminal to it, in the workspace's own folder. In the panel, click its **+**.
- **Rename**: in a Mac's detail view, point at a workspace and click the pencil beside its name. Return saves, Esc cancels, and an empty name puts back the one Herdr takes from the folder. Hop stays in front.

**New Workspace** creates a workspace on that Mac in one click. It is named after the Mac, starts in the home folder there, and asks nothing first. Close workspaces in Herdr.

**Open Herdr in Terminal** attaches the Herdr terminal app (`herdr --remote`) to the Mac in a terminal window. It is in the **…** menu of a Mac's detail view, for every Mac, when the `herdr` command is installed.

Workspaces are listed while the Herdr desktop app is open. With Herdr closed, New Workspace still works and starts Herdr first.

### Agent status

Hop also shows what the agents in those workspaces are doing:

- the menu-bar icon shows how many agents are **blocked**, waiting for you
- a banner at the top of the panel names each workspace with a blocked agent, with an **Open** button
- each workspace shows counts, such as "1 working, 1 done"; a Mac's detail view lists every agent with its tab and state

The states are working, blocked, done and idle. Status updates every 30 seconds and when you refresh.

### Agent notifications

Hop posts a macOS notification when an agent starts waiting for you. Click it, or its **Open Workspace** button, to show that workspace in Herdr; **Mute for 8 Hours** mutes agent status. When several agents start waiting at once you get one notification that counts them, and clicking it opens the Hop panel. A waiting notification leaves Notification Center once the agent is no longer waiting.

The choices are in **Alerts** in the Manage Macs toolbar:

- **Notify when an agent is waiting for you**: on by default
- **Notify when an agent finishes**: off by default
- **Stay quiet for the workspace open in Herdr**: off by default. When on, the workspace Herdr is showing does not notify while Herdr is in front, since you can already see that agent; every other workspace still does

Agent notifications follow agent status: while it is muted or off there are none, and nothing is reported afterwards for what happened in the meantime. An agent that is already waiting when Hop or Herdr starts is not reported either. Hop learns about agents from the Herdr desktop app, so Herdr must be open, and a notification can arrive up to 30 seconds after the agent stopped. macOS asks whether Hop may send notifications the first time there is one to show.

Agent status is on by default. Use **Agent status** in the panel's **More** menu, or in the Manage Macs toolbar, to **mute it for 8 hours or 1 week**, or turn it **off**. A mute ends by itself; off stays off until you turn it back on. While muted or off, Hop shows no agent status anywhere, a crossed-out bell at the top of the panel turns it back on, and workspaces and their buttons stay.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/muted-dark.png">
    <img src="docs/screenshots/muted-light.png" width="380" alt="The Hop panel with agent status muted: workspaces stay listed without agent status, and a crossed-out bell in the header turns it back on">
  </picture>
</p>

## Install

Hop needs macOS 13 or later. It runs on Apple silicon and Intel Macs.

### Homebrew

Add this repository as a tap, then install from it:

```bash
brew tap sercanatalik/hop-remote-launcher https://github.com/sercanatalik/hop-remote-launcher
brew trust sercanatalik/hop-remote-launcher
brew install --cask sercanatalik/hop-remote-launcher/hop
```

The first line is needed because the cask lives in this repository. The second is for Homebrew 7 and later, which loads a cask from a tap only after you trust the tap; leave it out on an older Homebrew.

Always use the full name. The short name `hop` belongs to a different app in Homebrew's own catalog, so `brew install --cask hop` does not install this one. To update: `brew upgrade --cask sercanatalik/hop-remote-launcher/hop`.

### Download the app

1. Download [`Hop.zip`](https://github.com/sercanatalik/hop-remote-launcher/releases/latest/download/Hop.zip), the latest release, and unzip it. Older versions are on the [releases page](https://github.com/sercanatalik/hop-remote-launcher/releases).
2. Move **Hop.app** to Applications.
3. Hop isn't notarised by Apple yet, so macOS blocks it the first time. Try to open it once, then go to **System Settings → Privacy & Security** and click **Open Anyway**. Or run this:

   ```bash
   xattr -dr com.apple.quarantine /Applications/Hop.app
   ```

### Build from source

1. Install the Xcode Command Line Tools, if you haven't:

   ```bash
   xcode-select --install
   ```

2. Get the code, build Hop and copy it to Applications:

   ```bash
   git clone https://github.com/sercanatalik/hop-remote-launcher.git
   cd hop-remote-launcher
   ./build.sh --install
   ```

Hop is copied to Applications and starts by itself. Its icon appears in the menu bar.

`./build.sh` alone builds `build/Hop.app` without installing it. `UNIVERSAL=1 ./build.sh` builds one app for both Apple silicon and Intel.

`./test.sh` runs the checks for Hop's logic. They need nothing but the two source files and finish in a few seconds; every build on GitHub runs them first.

### Update or remove

To update, download the newer `Hop.zip` and replace the app, or pull the latest code and run `./build.sh --install` again. To remove Hop, quit it, delete **Hop.app** from Applications, and delete `~/Library/Application Support/Hop` if you also want your Mac list gone.

## Set up your remote computers

On each remote Mac, open **System Settings → General → Sharing** and turn on:

| Feature in Hop | Turn on |
| --- | --- |
| Screen Share | **Screen Sharing** |
| SSH, Open Herdr in Terminal | **Remote Login** |
| Files | **File Sharing** |

On a Windows PC, turn on **Remote Desktop** (Settings → System → Remote Desktop; Windows Home does not offer it) for Remote Desktop, the **OpenSSH Server** optional feature for SSH, and share a folder for Files. On Linux, run an SSH server, and a VNC or Samba server if you want Screen Share or Files.

**Away from home:** install [Tailscale](https://tailscale.com) on every computer, and they show up in Hop wherever you are, with no port forwarding. When MagicDNS is turned off for your tailnet, Hop connects to a device's Tailscale IP address in place of its name.

**Wake-on-LAN** is a packet that only travels on the local network. When your Mac is somewhere else, Hop asks another computer on the sleeping computer's network to send it, and the row reads **Waking through** and that computer's name. See [Waking from elsewhere](#waking-from-elsewhere). Hop sends the packet on every network your Mac is attached to, Ethernet and Wi-Fi alike, and to every MAC address it knows for the computer, so it also works while Tailscale or another VPN is connected. It also needs "Wake for network access" turned on in the remote Mac's Battery or Energy settings, and MacBooks usually only wake this way when plugged in.

### Waking from elsewhere

Hop can wake a computer at home while your Mac is on another network, by asking a computer that is still awake there to send the wake-up packet.

- **Which computer is asked.** One that Hop lists, saved or from Tailscale, and has itself seen on the same network as the sleeping one. Hop notes this while your Mac is at home, so it has to have been there once with both computers awake. Manage Macs shows the result as "Can be woken through". An always-on Linux box or NAS counts only if Hop lists it: save it, or turn off **Only Macs**.
- **What it needs.** The helper must be online and accept SSH from your Mac without asking anything: a key, an agent or Tailscale SSH. Test it with `ssh <name>` in Terminal; if that asks for a password or about a host key, Hop skips the helper. Hop never types a password and never accepts a new host key by itself.
- **What Hop runs there.** A short script that sends the wake-up packet three times with Perl, Python or a wake tool already on the helper. Nothing is installed and nothing else is done. Mac and Linux helpers work.
- **Turning it off.** Untick **Wake through other computers** under Discovery in Manage Macs. Hop then never signs in to another computer by itself.

Hop cannot tell whether the packet reached the sleeping computer, only that the helper sent it.

### First launch

The first time Hop starts, macOS may ask for **Local Network** access. Allow it, or every Mac stays marked offline and nothing is listed under Nearby.

## Troubleshooting

| You see | What to do |
| --- | --- |
| "Tailscale isn't running" while Tailscale is running | Update Hop. Versions before 1.1.1 showed this whenever Hop was opened from Finder or at login. |
| Every Mac is marked offline, or Nearby never appears | Allow Hop under **System Settings → Privacy & Security → Local Network**. Nearby also needs **Show nearby computers** on, under Discovery in Manage Macs. |
| "Tailscale isn't responding" | The Tailscale app did not answer within 5 seconds. Open Tailscale, or quit and reopen it; Hop checks again every 30 seconds. |
| A Mac is listed under both Nearby and Tailscale | Its name on your network differs from its Tailscale name. Save one of them to My Macs. |
| A Mac is awake but shown as offline | It has not rejoined Tailscale yet, which on a Mac can wait until someone logs in. On the same network Hop shows it as **Online · Local network** and connects that way; turn on **Show nearby computers** if it does not. |
| "Did not wake" | The computer did not answer within 30 seconds, or 45 when it was woken through another computer. It may be shut down rather than asleep, have "Wake for network access" turned off, or be on another network with no computer there that Hop can ask. |
| Away from home, the row says "Waking…" and never "Waking through…" | No computer could send the packet. Manage Macs shows "Can be woken through" for the computer when Hop knows one; that computer also has to be online, and `ssh` to it from Terminal has to work without asking anything. |
| A computer says "Asleep" | You put it to sleep from Hop, or another device on your network, usually an Apple TV or HomePod, is answering for it while it sleeps. Connect and it wakes. If it is awake and still says Asleep, press Refresh. |
| "Did not sleep" | Hop could not sign in over SSH without a question, or the computer refused the request. Click the computer's name to see which. For the first, make `ssh <name>` in Terminal work without a password. |
| Sleep is missing from the … menu | The computer is offline, SSH is off on it, or it is a Windows PC. |
| A link button is missing | Its address cannot be opened. Manage Macs says so under the address. |
| A button is dimmed | That service appears to be off on that computer. Turn it on there (see the table above); the button still tries if you click it. |
| Remote Desktop is dimmed on every Windows PC | No remote desktop app is installed on your Mac. Click the button to get Windows App. |
| A host from your SSH config shows as offline | It is probably only reachable through a jump host. SSH still works; Screen Share and Files won't. |
| The global shortcut does nothing, or Manage Macs says it is unavailable | Another app holds that shortcut. Choose a different one. |

Remote Desktop to a Windows PC has not been tested against a real PC yet. If it doesn't connect for you, please [report it](https://github.com/sercanatalik/hop-remote-launcher/issues/new).

## Contributing

Issues and pull requests are welcome. Use **Report an Issue…** in Hop's **More** menu, or [open one here](https://github.com/sercanatalik/hop-remote-launcher/issues/new).

Hop is deliberately small: one Swift file (`Hop.swift`) and a build script, with no Xcode project. Every push is built on a real Mac by GitHub Actions. To publish a release, push a tag like `v1.1.1`, and the workflow attaches a universal `Hop.zip`.

## License

[MIT](LICENSE) © 2026 Sercan Atalik
