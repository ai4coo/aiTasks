# Privacy

aiTasks is a small system monitor that runs on your own computer. It has no account, no server of its own, no
analytics and no crash reporting. **It does not send any information about you or your computer to the author or to
anyone else.**

## What it reads on your computer

The system's own counters and sensors: processor, graphics, memory, network and disk activity, temperatures, power and
battery, and the names of the programs using the most of each. On Windows the **aiTasksHelper** service reads the
processor's temperature and power sensors (through the PawnIO driver) and passes the readings to aiTasks over a local,
read-only pipe that other computers cannot reach.

## What it stores on your computer

Only its own small files in its settings folder (`%APPDATA%\aiTasks` on Windows, `~/Library/Application Support/aiTasks`
on macOS, `~/.config/aiTasks` on Linux):

- `settings.json`: your settings, the API key (when the API is on) and the list of other computers it reached.
- `aitasks.log`: when aiTasks started and why each run ended.
- `instance.lock` and `instance.port`: used so only one aiTasks runs at a time.

aiTasks keeps no history of readings: they live in memory while it runs.

## What it sends over the network

Nothing, unless you turn on **Settings > API** (off by default):

- **Local API:** aiTasks answers read-only questions on `127.0.0.1:47123`. Every request must carry your key.
- **Other computers** (off by default): it also answers on your local network, Tailscale or VPN. With **Find others**
  on, it sends a UDP broadcast on your local network and runs `tailscale status` on this computer to find other
  aiTasks that hold the same key, and asks them for their readings. Addresses you add under **Add by address** are
  asked the same way. These requests carry a one-time proof of the key, never the key itself. The answers travel as
  plain HTTP, so across the internet use a VPN.

Anyone with your key can read your readings and the names of your busiest programs, so treat it like a password.

Links you click (Help, the project page, the PawnIO site, Donate) open in your web browser.

## Updates and contact

aiTasks does not check for updates by itself. Downloads and issues: https://github.com/ai4coo/aiTasks.
