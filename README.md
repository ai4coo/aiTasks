# aiTasks

aiTasks is a small, native system monitor. One narrow window shows what your computer is doing right now: processor and graphics load, memory, network and disk traffic, temperatures and power draw, each on its own card with glowing LED-segment bars. It is written in Rust, starts quickly, and draws itself on the processor, so watching your system does not load your graphics card.

aiTasks runs on Windows, macOS and Linux.

<p align="center"><img src="docs/img/main-window.png" alt="The aiTasks window with the CPU, GPU, NPU, Memory, Network, Disks, Thermals and Energy cards" width="300"></p>

## Contents

- [Install](#install)
- [The window](#the-window)
- [The cards](#the-cards)
- [Arranging the cards](#arranging-the-cards)
- [Small window](#small-window)
- [Machines](#machines)
- [Settings](#settings)
- [Ask AI assistants about your computers (MCP)](#ask-ai-assistants-about-your-computers-mcp)
- [Donate](#donate)
- [Readings and limits](#readings-and-limits)
- [License](#license)

## Install

Download the latest version from the [Releases](https://github.com/ai4coo/aiTasks/releases/latest) page. `SHA256SUMS` on each release lists the checksum of every file; [CODE-SIGNING-POLICY.md](CODE-SIGNING-POLICY.md) shows how to check a download.

### Windows

Windows 10 or 11, 64-bit.

| File | What it is |
|---|---|
| `aiTasks-Setup-<version>-win-x64.exe` | The installer most people want. Installs the free PawnIO driver first if it is missing (you click through PawnIO's own setup), then aiTasks for all users with Start menu and desktop shortcuts and the sensor helper (see below). |
| `aiTasks-Setup-<version>-win-x64.msi` | aiTasks on its own, without PawnIO. Installs for all users, adds Start menu and desktop shortcuts, and sets up the sensor helper if PawnIO is already installed. |
| `aiTasks-Setup-<version>-win-x64-msi.zip` | The same installer in a zip, for browsers that block `.msi` downloads. |
| `aiTasks-<version>-win-x64.zip` | Portable: no installer. Unzip it anywhere and run `aitasks.exe`. |

To remove aiTasks, use Settings > Apps > Installed apps > aiTasks > Uninstall. This also removes the helper.

#### CPU temperature and power on Windows

Windows lets a program read the processor's temperature and power sensors only with administrator rights. aiTasks itself always runs as a normal program. A small helper service, **aiTasksHelper**, reads those sensors and passes the readings to aiTasks. It only publishes readings and accepts no commands from other programs. It supports AMD Ryzen and Intel Core processors; on Intel it also reads the power of the integrated graphics.

The helper needs the free **PawnIO** driver:

1. **With `aiTasks-Setup-<version>-win-x64.exe`:** nothing to do. If PawnIO is not installed yet, its own setup window opens first; click Install there, close it, and aiTasks setup continues and sets up the helper. Uninstalling aiTasks leaves PawnIO, because other programs use it too; remove it on its own in Settings > Apps > Installed apps if you want.
2. **With the MSI:** install PawnIO from [pawnio.eu](https://pawnio.eu) first; setup then installs the helper for you. If you install PawnIO after aiTasks, open Settings > Apps > Installed apps, choose aiTasks > Modify > Repair, and the helper is set up.
3. **With the portable zip:** install PawnIO from [pawnio.eu](https://pawnio.eu), then open PowerShell with "Run as administrator", go to the unzipped folder, and run `.\aitasks-helper.exe install`. Run it again after each update so the helper matches the new version. `.\aitasks-helper.exe uninstall` removes it.

Without the helper, aiTasks still runs and shows every other reading; the CPU temperature row shows whatever thermal zones Windows provides (often none on desktops), and the CPU watts row stays empty. NVIDIA and AMD graphics temperatures and NVIDIA graphics power need no helper.

### Linux

Ubuntu 22.04 or newer (or another Debian-based distribution), 64-bit x86. On GNOME with Wayland, aiTasks runs through XWayland so it reopens where you left it (set `AITASKS_WAYLAND=1` for native Wayland, where the window cannot place itself). Each launch notes in `~/.config/aiTasks/aitasks.log` which display it got and where it put the window.

Download `aitasks_<version>_amd64.deb` and install it, for example:

```
sudo apt install ./aitasks_<version>_amd64.deb
```

For a beta version the file name has a `~` before `beta` (for example `aitasks_0.3.0~beta_amd64.deb`). aiTasks then appears in your applications menu.

CPU power is read from the processor's energy counters, which recent Linux kernels let only the administrator read. The package creates an **aitasks** group that may read them and adds the user who ran `sudo` to it. **Log out and back in once** after installing so the new group takes effect. If you installed the package another way (for example with a graphical software installer), add yourself to the group, then log out and back in:

```
sudo usermod -aG aitasks $USER
```

Temperatures need no setup on Linux: they come from the standard kernel sensors (`coretemp` or `k10temp` for the CPU, `amdgpu` or the NVIDIA driver for the GPU).

To remove aiTasks and the `aitasks` group:

```
sudo apt purge aitasks
```

### macOS

A Mac with Apple Silicon (M1 or later).

Download `aiTasks-<version>-macos-arm64.dmg`, open it and drag **aiTasks** to Applications (or unzip `aiTasks-<version>-macos-arm64.zip` and move `aiTasks.app` there). The app is signed with an Apple Developer ID and notarized by Apple, so it opens normally.

## The window

<p align="center"><img src="docs/img/header.png" alt="The aiTasks header with the Small window, Donate and Settings buttons" width="300"></p>

- **Header:** the aiTasks name, and four buttons on the right: **Small window** (two arrows pointing in), **Machines** (a PC), **Donate** (heart) and **Settings** (sliders).
- **Cards:** one card per kind of reading, stacked in a column (or side by side, see [Layout](#appearance)).
- **Footer:** a green dot and "Last sample 0 s ago · live" while readings arrive; the dot turns gray if no reading has come in for a few seconds. The line under it shows the version, build number and date.

Readings refresh every 4 seconds by default (see [General](#general)). Between readings aiTasks does not redraw, so it stays nearly idle.

Hover over a card to see more detail, such as the processor's clock speed, the network adapter's name or which disk is busiest.

Only one aiTasks runs at a time: opening it again brings the open window forward. If aiTasks ever crashes or loses its window (for example while a remote desktop session hands over the screen), it starts itself again, up to 3 times in a row. Each start and the reason each run ended are written to `aitasks.log` in the settings folder (`%APPDATA%\aiTasks` on Windows, `~/Library/Application Support/aiTasks` on macOS, `~/.config/aiTasks` on Linux). A "started" line with no "ended" line after it means something outside aiTasks stopped it.

## The cards

Each card has a colored stripe on its left edge, an icon, a title and one row per reading. Every row has a label, an LED bar and the value.

### CPU (blue)

| Row | Shows |
|---|---|
| Total | How busy the processor is, across all cores. |
| Kernel | The part of that time spent in the operating system itself (red). |

Hover: the number of logical processors, the current clock speed and the three processes using the most CPU (as a share of the whole machine). On a Mac the CPU, memory and disk lists include only your own processes, because macOS keeps other users' process figures private.

### GPU (orange)

| Row | Shows |
|---|---|
| Utilization | How busy the graphics processor is. |
| Memory | The graphics card's own memory in use (for example 5.2 GB); the bar shows how full it is. Hidden for integrated graphics and on Macs, which share system memory. |

The card names the graphics card, and marks integrated graphics as such. Hover: the graphics memory in use and its total, and the three processes using the graphics card most. On Linux the per-process list needs an Intel graphics card for now. On a computer without a readable graphics processor, the card stays hidden.

### NPU (pink)

| Row | Shows |
|---|---|
| Utilization | How busy the neural processing unit (AI accelerator) is. |

The card appears only on computers that have an NPU.

### Memory (purple)

The title line shows the total physical memory, for example `45.9 GB total`.

| Row | Shows |
|---|---|
| Used | Physical memory in use (for example 6.3 GB); the bar shows how full physical memory is. |
| Swap | Swap space in use: the page file on Windows, swap on Linux and macOS; the bar shows how full it is. The row is hidden on a system without swap. |
| Commit | Memory promised to programs (including what can go to the page file or swap); the bar shows how much of the commit limit is in use. |

Hover: cached memory, commit used and limit, and the three processes holding the most memory.

### Network (green and yellow)

| Row | Shows |
|---|---|
| Receive | Data coming in, in bits per second (green). |
| Send | Data going out, in bits per second (yellow). |

The bars use a logarithmic scale from 1 kbps to 5 Gbps, so both a slow trickle and a fast download are visible. Above 5 Gbps the bar stays full. Hover: the adapter's name, or how many adapters are added together.

### Disks (teal)

| Row | Shows |
|---|---|
| Read | Data read from all disks together, per second. |
| Write | Data written to all disks together, per second. |
| Busy | How busy the busiest disk is. |

Read and Write use a logarithmic scale from 1 KB/s to 5 GB/s; Busy runs from 0 to 100%. Hover: each disk and how busy it is (or the busiest one, when there are many), and the three processes reading and writing the most. On Windows and Linux that count includes all of a process's input and output, network included; on a Mac it is disk only.

### Thermals

| Row | Shows |
|---|---|
| GPU | Graphics card temperature (orange). |
| CPU | Processor temperature (blue). On Windows this is the hottest of the processor's own sensors. On a Mac it is the average of the CPU core sensors (or of the die sensors next to the cores when the Mac lists no core sensor); before 0.3.12 it was the hottest sensor, so older recordings read higher. |
| Hotspot | Mac only: the hottest CPU sensor (blue). |

The bars run from 0 to 100 °C (32 to 212 °F). Above 100 °C a bar stays full and blinks about once a second, so it catches your eye. The readings show in °C or °F, as chosen in [General](#general).

<p align="center"><img src="docs/img/hot-temperature.png" alt="A GPU temperature row above 100 °C, shown full" width="300"></p>

Hover: which sensor the CPU reading comes from and the lowest zone, or why a row is empty (for example "CPU temperature needs the aiTasks helper" on Windows without the helper).

### Energy (yellow)

The title line shows the power source: `AC power`, or `Battery` with the charge or discharge rate.

| Row | Shows |
|---|---|
| CPU | Processor power. |
| GPU | Graphics power (all graphics processors added together). |
| Other | Windows and Linux only: an estimate, shown with `~`, for the parts no sensor reads (board, RAM, SSD, fans, built-in screen). |
| Total | The sum of the power sensors that report, plus Other when it is shown (then also marked `~`). |

**Other** is sized by machine type, read from the firmware's chassis type, the battery and the graphics: desktop 35 W, laptop with a discrete GPU 14 W (8 W with the lid closed), thin laptop 4 W (2 W with the lid closed), mini PC or all-in-one 5 W. It is left out on a Mac (which measures the whole system), when a power supply reports its output, when CPU watts are not read, and on virtual machines or unknown hardware.

Each bar is full at the highest value its row has shown since aiTasks started (at least 20 W), so the bars use their whole length on any machine. Total adds up what the sensors report; it is not the power drawn from the wall outlet. On a laptop with no power sensors, Total shows the battery's discharge rate instead. Hover: how each value is made and why a row is empty.

A value the system does not report shows as `--`, never as zero.

## Arranging the cards

Hold **Ctrl** and drag a card to a new place. A blue line shows where it will land. Release to drop it. Press **Esc**, or release outside the cards, to cancel. The order is saved, and the Show switches in Settings follow it. This works in the small window too.

Turn cards on or off with the **Show** switches in [Settings > Display](#display). **Settings > Appearance > Card order > Reset** puts the default order back.

## Small window

<p align="center"><img src="docs/img/small-window.png" alt="The small window: only the cards, no title bar" width="280"></p>

The small window shows only the cards: no title bar, buttons or footer. It floats above other windows.

- **Open it:** click the **Small window** button in the header.
- **Move it:** press anywhere on it and drag.
- **Go back:** double-click it to return to the full window, in the same place. A single click does nothing.
- **Next start:** aiTasks opens in the mode it was in when you quit.
- With the Horizontal layout, its cards sit side by side too.

## Machines

The **Machines** button (a PC) lists the computers this aiTasks reaches through the API (see [Ask AI assistants about your computers](#ask-ai-assistants-about-your-computers-mcp)):

- **Connected:** this computer and every other aiTasks that answered in the last minute, with its address.
- **Not connected:** computers that answered before but not now, with when they were last seen. Click **−** to remove one from the list. A removed computer that answers again moves back to **Connected** by itself.

The list is kept in `settings.json`, so it survives restarts.

## Headless mode was removed

`aitasks --headless` was removed in 0.4.3. aiTasks now runs only with its window; started with `--headless` it says so in `aitasks.log` and ends. If you set up a service for it, remove it:

| System | Remove it |
|---|---|
| Linux | `systemctl --user disable --now aitasks`, then delete `~/.config/systemd/user/aitasks.service` and run `systemctl --user daemon-reload` |
| macOS | `launchctl unload ~/Library/LaunchAgents/com.aitasks.headless.plist`, then delete that file |
| Windows | In PowerShell: `Unregister-ScheduledTask "aiTasks headless" -Confirm:$false` |

## Settings

Click the **Settings** button (sliders) in the header. Each section folds open and closed with a click on its title. **Back** at the bottom returns to the cards, and **Help** opens this page. Click the version line to copy it.

<p align="center"><img src="docs/img/settings.png" alt="Settings: General, Appearance and Display" width="300"> <img src="docs/img/settings-more.png" alt="Settings: Notifications, Data and Diagnostics" width="300"></p>

### General

- **Refresh:** how often aiTasks takes a new reading: every 1, 2, 4 (the default) or 10 seconds. Faster refresh uses a little more processor time.
- **Temperature:** show temperatures in °C (the default) or °F. This changes the numbers on the Thermals card, its hover, and the texts the local API returns; the bars and the blink above 100 °C stay the same, and the API's number fields (the ones ending in `_c`) stay in Celsius. Answers about other computers (`machine: "all"` or a peer) come in each computer's own setting.

### Appearance

- **Layout:** **Vertical** stacks the cards in a column; **Horizontal** puts them side by side, for a wide window along the top or bottom of the screen.

  <img src="docs/img/horizontal.png" alt="The Horizontal layout: cards side by side">

- **Card order:** **Reset** puts the cards back in the default order.
- **Theme:** **System** follows your system's light or dark setting; **Dark** and **Light** pick one. Both change the whole window, not just the text.

  <p align="center"><img src="docs/img/light-theme.png" alt="The light theme" width="300"></p>

- **Logos:** the look of the header logo and card icons: **Auto**, **Filled**, **Dark** or **Light**.

### Display

- **Window position:** aiTasks reopens where you left it. **Reset** moves it back to the default place.
- **Always on top:** keeps the window above other windows. Not available on native Wayland sessions on Linux.
- **Show CPU, Show GPU, Show NPU, Show Memory, Show Network, Show Disks, Show Thermals, Show Energy:** turn each card on or off. The switches are listed in the same order as the cards. **Show NPU** appears only on computers with an NPU.

### Notifications

- **Alerts:** desktop notifications for warnings and limits. The switch is saved; the alerts themselves arrive in a later version.
- **Alert sounds:** plays a sound with warning and limit notifications. Your system must also allow notification sounds (hover the switch to see where).
- **Send a test toast:** **Info**, **Warning** and **Limit** send a sample notification so you can see how each looks.

### Data

aiTasks stores no history: readings live in memory while the window is open. The only file it keeps is `settings.json`, and this section shows its size. It lives in:

- Windows: `%APPDATA%\aiTasks`
- Linux: `~/.config/aiTasks`
- macOS: `~/Library/Application Support/aiTasks`

### Diagnostics

A short log of what aiTasks noticed, such as a sensor becoming available or unavailable. **Copy log** copies it to the clipboard, which helps when you report a problem.

### API

Lets scripts and AI assistants read what aiTasks shows. It is read-only: nothing on the computer can be changed through it. Off by default.

- **Local API:** turns it on.
- **Other computers:** off, only this computer can ask; on, other computers on your network, Tailscale or VPN can ask too (for example another aiTasks gathering several computers, below).
  The first time you turn it on, expect a popup: macOS may ask whether aiTasks may accept incoming network connections (click **Allow**), and Windows Defender Firewall may ask whether aiTasks may use networks (click **Allow access**). Until you do, other computers cannot reach this one; aiTasks on this computer still works.
- **Address**, **MCP connector:** copy buttons.
- **Key:** made on the first launch and shown in the field under it. **Copy** copies it; paste another computer's key into the field to use that one instead, so all your computers share one key. **New** makes a new key; the old one stops working at once.
- **Find others:** also answer for every other aiTasks with the same key on your local network or your own Tailscale devices. On by default; it looks only while **Other computers** is on.
- **Add by address:** computers on another VPN, as `host` or `host:port` (they need the same key).
- **Also answers for:** the other computers this aiTasks found or was given.

Every request must carry the key. Anyone with the key can read your readings and the names of your busiest programs, so treat it like a password. Details for developers: [docs/API.md](docs/API.md).

### About

A link to the project, **Support aiTasks** with the donation QR code and a **Donate** link, and the license.

## Ask AI assistants about your computers (MCP)

aiTasks speaks MCP (Model Context Protocol), so you can add it to Claude, Grok, ChatGPT, Codex, Gemini CLI or Antigravity and ask, even from your phone, things like "how much memory is my laptop using?" or "is anything running hot?".

### 1. Turn on the API

On the computer that will answer, open **Settings > API** and turn on **Local API**. Click **Copy** next to **Key** and keep the key somewhere safe.

### 2. Gather your other computers (optional)

One aiTasks can answer for all the others, so a single connector covers every computer. Any aiTasks can do this, not only one special computer.

1. On the computer from step 1, click **Copy** next to **Key**.
2. On each other computer, open **Settings > API**, turn on **Local API** and **Other computers**, and paste that key into the **Key** field. Allow the firewall popup if one appears (see **Other computers** above), or the computer stays invisible to the others.

Then pick how they reach each other; these can be mixed:

| Your computers are | What to do |
| --- | --- |
| On the same home or office network | Nothing more: with **Find others** on (the default), each aiTasks finds the others there by itself. |
| On [Tailscale](https://tailscale.com) | Nothing more: **Find others** also looks at your own Tailscale devices, wherever they are. |
| On another VPN (WireGuard, OpenVPN, ZeroTier and so on) or reachable across the internet | Add each one under **Add by address** on the gathering computer, as `host` or `host:port` (its VPN address or name). |

Found computers show up in **Settings > API** under **Also answers for** within about a minute. A new computer joins the same way. Requests between computers never carry the key itself (each carries a one-time proof of it), but the readings travel as plain HTTP, so across the internet use a VPN (which encrypts), not open ports. Update all your computers to the same version: from 0.3.16 they no longer reach versions 0.3.15 and older, and the older ones still send the key itself until they are updated.

### 3. Give it a public address

Claude, Grok and ChatGPT call connectors from their own servers, so the gathering computer needs an HTTPS address on the internet. aiTasks only answers on `127.0.0.1:47123` (and your network, with **Other computers** on); any tunnel that forwards HTTPS to that port works. Two common ones:

- **[Tailscale Funnel](https://tailscale.com/kb/1223/funnel)** (Funnel must be allowed for your devices in your Tailscale settings):

  ```
  tailscale funnel --bg 47123
  ```

  The connector address is `https://<computer>.<your-tailnet>.ts.net/mcp?key=<key>`. To turn it off: `tailscale funnel --https=443 off`.

- **[Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)** (no Tailscale needed). A quick test address, which changes each time:

  ```
  cloudflared tunnel --url http://127.0.0.1:47123
  ```

  It prints an address like `https://<random>.trycloudflare.com`; the connector address is that plus `/mcp?key=<key>`. For a lasting address on your own domain, create a named tunnel in the Cloudflare dashboard that points a hostname at `http://127.0.0.1:47123`.

Keep the key secret: anyone with the connector address can read your readings.

### 4. Add the connector

Apps that run on their own servers (Claude, Grok, ChatGPT) need the public address from step 3. Tools that run on your computer (Claude Code, Codex, Gemini CLI, Antigravity) can use the public address too, or `http://127.0.0.1:47123/mcp` on the computer running aiTasks. Those tools can send the key as a header instead of in the address. aiTasks has no sign-in, so choose "no authentication" wherever you are asked. Menu names in these apps change from time to time.

- **Claude** (web, desktop and phone): **Settings > Connectors > Add custom connector**. Give it a name such as aiTasks, paste the connector address, leave the sign-in (OAuth) fields empty, and click **Add**. It then works in the phone app too.
- **Grok:** on grok.com open **Connectors > New Connector > Custom** and paste the connector address.
- **ChatGPT** (Plus, Pro, Business, Enterprise and Edu): first turn on **Settings > Apps & Connectors > Advanced settings > Developer mode** (in a work account an admin may need to allow it). Then **Create** a connector, give it a name, paste the connector address and pick **No authentication**. In each chat, add aiTasks from the **+** menu before asking.
- **Claude Code:**

  ```
  claude mcp add --transport http aitasks http://127.0.0.1:47123/mcp --header "X-Api-Key: <key>"
  ```

- **Codex** (CLI, app and IDE extension): add to `~/.codex/config.toml`, then type `/mcp` in Codex to check it:

  ```toml
  [mcp_servers.aitasks]
  url = "http://127.0.0.1:47123/mcp"
  http_headers = { "X-Api-Key" = "<key>" }
  ```

- **Gemini CLI:** add to `~/.gemini/settings.json`, restart Gemini CLI and type `/mcp` to check it:

  ```json
  { "mcpServers": { "aitasks": { "httpUrl": "http://127.0.0.1:47123/mcp", "headers": { "X-Api-Key": "<key>" } } } }
  ```

- **Antigravity:** in the agent panel open the **...** menu > **MCP Servers** > **Manage MCP Servers** > **View raw config**, and add:

  ```json
  { "mcpServers": { "aitasks": { "serverUrl": "http://127.0.0.1:47123/mcp", "headers": { "X-Api-Key": "<key>" } } } }
  ```

On another computer, replace `http://127.0.0.1:47123/mcp` with the public address without `?key=...` (the header carries the key), or with `http://<computer>.<your-tailnet>.ts.net:47123/mcp` when **Other computers** is on.

The address carries the key, so do not share it. If it leaks, click **New** in **Settings > API** and update the connector.

### What it can answer

The tools are `list_machines`, `get_summary`, `get_cpu`, `get_temperatures`, `get_top_processes` and `get_readings`. Each takes an optional computer name, or `all` for every computer. aiTasks must be open on each computer for it to answer.

## Donate

aiTasks is free. If you find it useful, you can support it: click the heart button in the header, scan the QR code, or click **Donate**.

<p align="center"><img src="docs/img/donate.png" alt="The Donate page with a QR code" width="300"></p>

## Readings and limits

- CPU Total is a share of the whole machine: all logical processors together are 100%, like Task Manager.
- aiTasks gathers its numbers from the system's own counters and sensors: performance counters and the helper on Windows; `/proc`, `/sys`, the kernel's hardware sensors, the processor's energy counters and the graphics drivers on Linux.
- A value the system does not report is shown as `--`, never as zero.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE), [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

See also [PRIVACY.md](PRIVACY.md) and [CODE-SIGNING-POLICY.md](CODE-SIGNING-POLICY.md).
