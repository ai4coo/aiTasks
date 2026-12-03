# aiTasks local API and MCP server (v1)

aiTasks can answer read-only questions about the computer it runs on, for scripts, AI agents
(Claude, Grok and others through MCP) and, later, a phone app that watches several computers.
Nothing can be changed through it: there are no writes, no process actions and no settings.

## Turning it on

Settings > API:

- **Local API**: off by default. Turning it on the first time makes a random key (128 bits from the
  OS's secure random source) and a machine id, both saved in `settings.json`.
- **Other computers**: off, it listens on `127.0.0.1` only; on, on every interface (LAN, Tailscale).
  The first time, macOS may show its "accept incoming network connections" popup (Allow) and
  Windows Defender Firewall may ask too (Allow access); until then other computers get no answer.
- **Address**, **MCP connector**, **Key**: copy buttons. **New** replaces the key; the old one stops
  working at once.
- The port is 47123; change it only in `settings.json` (`"api": { "port": ... }`).

The answers come from the newest sample the window already took (every 4 s). A request never
samples, so the API adds no CPU use between requests. It runs while the aiTasks window is open.

## The key

Every request must send the key, from this computer too (a tunnel or proxy on this computer, such
as Tailscale Funnel, makes outside callers look local). Any one of:

- `Authorization: Bearer <key>`
- `X-Api-Key: <key>`
- `?key=<key>` in the URL (claude.ai and Grok custom connectors take only a URL)

A missing or wrong key gets `401` with a JSON `error`. `/.well-known/...` gets a plain `404`, so MCP
clients do not look for an OAuth sign-in. Anyone with the key can read the readings and the top
process names; treat it like a password and use **New** if it leaks.

## Endpoints

| Method and path | Answer |
| --- | --- |
| `GET /api/v1` | What is here: app, version, schema, host, machine_id, endpoints |
| `GET /api/v1/summary` | The main numbers, `alerts`, one line per card (`lines`) and all of it as `text` |
| `GET /api/v1/summary.txt` | The same lines as plain text, ready to forward to a phone |
| `GET /api/v1/readings` | Every reading (below) |
| `GET /api/v1/machines` | This computer and every peer (below), each with its `/api/v1/summary` or an `error` |
| `?machine=<name>` | On readings, summary and summary.txt: the answer of that peer, passed through |
| `POST /mcp` | Model Context Protocol (below) |

`503` means no sample yet (the first few seconds after launch). Responses are JSON (UTF-8) with
`Cache-Control: no-store`, one request per connection.

### `/api/v1/readings`

Units are in the field names. `null` means the system did not report the reading, never zero.
Percentages and °C have one decimal; bytes are whole numbers.

```json
{
  "app": "aiTasks", "version": "0.3.7", "schema": 1,
  "host": "desktop", "machine_id": "9f2c0a7d1e4b8c36", "os": "windows",
  "taken_at_ms": 1763762400000, "age_seconds": 1.2,
  "cpu": { "usage_percent": 12.3, "kernel_percent": 3.0, "temperature_c": 54.3, "hotspot_c": null,
           "watts": 31.0, "frequency_mhz": 4200, "logical_processors": 16, "core_usage_percent": [10.0, 20.0],
           "top_processes": [{ "name": "cargo", "percent": 8.0 }] },
  "gpu": { "name": "AMD Radeon", "integrated": false, "usage_percent": 7.0,
           "engines_percent": { "3d": 7.0, "copy": 0.0, "compute": 0.0, "video_decode": 0.0, "video_encode": 0.0 },
           "temperature_c": 41.0, "watts": 12.0, "memory_name": "AMD Radeon",
           "memory_used_bytes": 1073741824, "memory_total_bytes": 17179869184,
           "top_processes": [{ "name": "dwm", "percent": 3.0 }] },
  "npu": null,
  "memory": { "used_bytes": 8589934592, "total_bytes": 34359738368, "used_percent": 25.0,
              "available_bytes": 0, "cached_bytes": 0, "committed_bytes": 0, "commit_limit_bytes": 0,
              "swap_used_bytes": 0, "swap_total_bytes": 0, "pressure": "Normal",
              "top_processes": [{ "name": "chrome", "bytes": 1234567 }] },
  "network": { "receive_bytes_per_second": 1200, "send_bytes_per_second": 300,
               "adapters": [{ "name": "Ethernet", "receive_bytes_per_second": 1200, "send_bytes_per_second": 300 }] },
  "disks": { "read_bytes_per_second": 0, "write_bytes_per_second": 0, "busiest_percent": 1.0,
             "boot_used_bytes": 0, "boot_total_bytes": 0, "boot_used_percent": 40.0,
             "disks": [{ "name": "0 C:", "read_bytes_per_second": 0, "write_bytes_per_second": 0, "busy_percent": 1.0 }],
             "top_processes": [{ "name": "MsMpEng", "bytes_per_second": 5000 }] },
  "temperatures": { "cpu_c": 54.3, "cpu_hotspot_c": null, "gpu_c": 41.0, "zones": [{ "name": "Package", "celsius": 54.3 }] },
  "power": { "total_watts": 78.0, "total_estimated": true, "other_watts": 35.0, "other_estimated": true,
             "other_note": "Estimate, not a sensor reading: ...", "cpu_watts": 31.0, "gpu_watts": 12.0, "source": "AC",
             "battery_percent": null, "battery_watts": null },
  "top_processes_note": "Up to 3 per list, busiest first; ...",
  "alerts": [{ "reading": "cpu_temperature_c", "value": 94.3, "limit": 90.0, "text": "CPU temperature 94.3 °C" }],
  "cards": [{ "id": "cpu", "title": "CPU", "note": null, "detail": "16 logical processors · 4200 MHz",
              "rows": [{ "label": "Total", "text": "12.3%", "fill": 0.123, "blink": false }] }]
}
```

- `machine_id`: random per install, stable across launches and renames; use it (not `host`) to tell
  computers apart.
- CPU temperature: on Windows and Linux `cpu.temperature_c` / `temperatures.cpu_c` is the package
  (or hottest CPU) zone and `hotspot_c` / `cpu_hotspot_c` is null. On macOS the CPU reading is the
  average of the core sensors and the hotspot is the hottest CPU sensor (the Thermals card's
  Hotspot row). `/api/v1/summary` has `cpu_hotspot_c` too.
- `power.other_watts`: an estimate, not a reading, for the parts no sensor sees (board, RAM, SSD,
  fans, built-in screen), by machine type (desktop 35 W; laptop with a discrete GPU 14 W, 8 W lid
  closed; thin laptop 4 W, 2 W lid closed; mini PC 5 W). Windows and Linux only, and only when
  `total_watts` is a sum of parts that includes CPU watts. When it is set, `total_watts` includes it and `total_estimated`
  (and `/api/v1/summary`'s `power_estimated`) is true. Null on a Mac, with a power supply sensor,
  on virtual machines and unknown hardware.
- `alerts`: readings at or above 90 (percent or °C): CPU, GPU and NPU usage, CPU temperature, CPU
  hotspot and GPU temperature, memory used, boot drive used, busiest disk. Empty when nothing is high.
- `cards`: every card the computer has (hidden ones too), in the window's default order, each row as
  the window shows it: `text` is the reading, `fill` the bar's lit share (0 to 1, on that card's own
  scale: temperatures 0 to 100 °C, network and disk rates logarithmic, Energy to its peak since
  launch), `blink` a temperature over 100 °C.
- `top_processes`: up to 3, busiest first; empty when not reported. macOS lists only the user's own
  processes for CPU, memory and I/O. Disk I/O on Windows and Linux counts all I/O, network included.

New fields can appear in v1; a field that changes meaning or goes away bumps `schema`.

## Several computers through one

One aiTasks can answer for others, so one connector reaches every computer.

**Found by itself** (Settings > API > Find others, on by default; `api.find_others`; only while
"Other computers" is on): on the local network, a UDP broadcast hello on the API's port number
with a random challenge, answered by every aiTasks with "Other computers" on with
HMAC-SHA256(key, "here:" + challenge + ":" + its own address) (private and Tailscale addresses
only). Neither packet carries the key, and a proof counts only from the address it names. And on
Tailscale: once a minute aiTasks runs `tailscale status --json` and asks every online computer of
the same Tailscale user (never other users' devices, devices shared in from elsewhere or tagged
servers) for `/api/v1` on the same port (2 s at most each), and answers for each one that replies
as aiTasks. So computers that share one key (pasted into Settings > API > Key) find each other with
no setup.

**Between aiTasks the key is never sent.** Since 0.3.16 every request one aiTasks makes to another
(finding it, and every answer it passes on) carries a one-time proof instead:
`X-Api-Proof: 1 <unix seconds> <32-hex nonce> <first 16 bytes of HMAC-SHA256(key, "aiTasks request
1\n" + method + "\n" + path and query + "\n" + seconds + "\n" + nonce), hex>`. A proof is good for
that one path, once, within 5 minutes of its time, so someone who sees it pass cannot use it again
or read the key from it, and a proof made before a server (re)started is refused. Computers' clocks
must be within 5 minutes of each other (otherwise the answer says the clocks differ). aiTasks 0.3.15
and older do not take proofs, and still send the key itself to newer ones, so update every computer
together. A computer behind NAT (a VM, WSL2, Docker) is not found by the hello any more, because its
proof names its inner address; add it by address instead. Known limit: a proof is not tied to the
computer it was sent to, so within those 5 minutes someone who sees it on the network could use it
once on another computer with the same key, for that same read-only path.

**Answers are signed.** Since 0.4.3 the answer to a request with a good proof carries
`X-Api-Answer: 1 <machine_id> <first 16 bytes of HMAC-SHA256(key, "aiTasks answer 1\n" + proof
nonce + "\n" + machine_id + "\n" + status + "\n" + hex SHA-256 of the body), hex>`. An aiTasks lists
another computer, and takes its readings, only from answers signed this way, and later answers must
come from the same `machine_id`. Whatever else answers at an address (a reassigned IP, a lapsed
name) is not listed and shows nothing of its own; at most it could pass a first proof on to a real
computer with the key and relay that computer's signed answer (the known limit above). aiTasks 0.4.2 and older do not sign, so 0.4.3 and newer
do not list them: update every computer together.

**Added by address** (Settings > API > Add by address; `api.addresses`, `"host"` or `"host:port"`):
asked the same way (with a proof, never the key), for computers on another VPN. The answers are
plain HTTP, readable on the way, so use a VPN rather than an open port across the internet. Typed
addresses are asked even with "Other computers" off.
Those with another key answer `401` and are left out; this computer (same `machine_id`) is too.

**Listed by hand** in `settings.json`, `api.peers`, for computers off Tailscale or with their own
key (a listed computer wins over a found one with the same name or address):

```json
"api": { "enabled": true, "peers": [
  { "name": "desktop", "url": "http://desktop.<tailnet>.ts.net:47123", "key": "<desktop's key>" },
  { "name": "studio", "url": "http://studio.<tailnet>.ts.net:47123", "key": "<studio's key>" }
] }
```

Each peer runs aiTasks with the API and "Other computers" on. The gateway asks them over plain HTTP
(the tailnet encrypts it) with a proof of their own key, 4 s at most each, all at once. Names match without
case and without the domain (`desktop`, `Desktop`, `desktop.tailnet.ts.net`); `all` means every computer; empty,
`this` or this computer's own name means this one.

## MCP

`POST /mcp` speaks MCP over Streamable HTTP (JSON answers, no server-sent events; `GET /mcp` is
`405`). Protocol versions 2025-06-18, 2025-03-26 and 2024-11-05. Tools, all read-only
(`readOnlyHint: true`). Every reading tool takes an optional `machine` (a name, or `all`); with
`all`, `get_summary` gives one block per computer and the others `{"machines": [{"machine", "answer"
or "error"}]}`.

| Tool | Answer |
| --- | --- |
| `list_machines` | Every computer, whether it answers now, and its summary |
| `get_summary` | The plain-text summary: one line per card, top CPU processes, high readings |
| `get_cpu` | The `cpu` object above |
| `get_temperatures` | The `temperatures` object above |
| `get_top_processes` | The CPU, GPU, memory and disk I/O top 3 lists |
| `get_readings` | Everything in `/api/v1/readings` |

### Claude and Grok (phone and web)

Claude and Grok call connectors from their own servers, so aiTasks needs a public HTTPS address.
With Tailscale Funnel on the computer running aiTasks:

```
tailscale funnel --bg 47123
```

The connector URL is then `https://<machine>.<tailnet>.ts.net/mcp?key=<key>`.

- Claude: Settings > Connectors > Add custom connector; paste the URL; no OAuth. It then works in
  the phone app too.
- Grok: grok.com/connectors > New Connector > Custom; paste the URL.

### Claude Code and other local clients

```
claude mcp add --transport http aitasks http://127.0.0.1:47123/mcp --header "Authorization: Bearer <key>"
```

## Quick checks

```
curl -H "Authorization: Bearer <key>" http://127.0.0.1:47123/api/v1/summary.txt
curl -s -H "X-Api-Key: <key>" http://127.0.0.1:47123/api/v1/readings
```

## Security notes

- Plain HTTP on the LAN or tailnet (Tailscale encrypts the tailnet; Funnel adds HTTPS). aiTasks
  never sends the key to another aiTasks (it sends a one-time proof), but a script or connector
  that sends the key over plain HTTP exposes it to the network, so keep "Other computers" off on
  untrusted networks.
- `settings.json` (it holds the key) and its folder are readable by the owner only on macOS and
  Linux (0600 / 0700, set on every start since 0.3.16).
- At most 128 connections from this computer and 128 from other computers are answered at once,
  at most 8 from any one other address (more get `503`). Requests a tunnel or proxy on this
  computer forwarded (Funnel, cloudflared, nginx: they carry `X-Forwarded-For`, `Forwarded`,
  `Tailscale-Funnel-Request` and the like) move to a pool of their own once their headers are read:
  at most 32 at once and 8 per outside address the proxy names (a caller can make up that address
  when the proxy adds none, but still only within the 32), so outside callers cannot take the
  places of programs on this computer. A tunnel that adds no such header (`ssh -R`) looks like a program on
  this computer. Each connection must send its headers within 1 s and its whole request within
  2 s; request heads are capped at 16 KB and bodies at 64 KB.
