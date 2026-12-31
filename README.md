# AgentHop

A local proxy daemon for AI coding agents and dev tools — with Cloudflare WARP
hop, an automatic free-limit guard for OpenCode, VPN self-healing and a live
web dashboard.

> This repository distributes the **ready-to-use Windows tool**.
> The source code is open (MIT) at
> [yousefmagdy51/AgentHop-source](https://github.com/yousefmagdy51/AgentHop-source).

AgentHop listens **only on loopback**:

| Endpoint | Purpose |
|---|---|
| `http://127.0.0.1:18080` | HTTP proxy (CONNECT + plain HTTP) |
| `socks5://127.0.0.1:18081` | SOCKS5 proxy |
| `http://127.0.0.1:18082` | Web dashboard |

Any agent that respects `HTTPS_PROXY` / `HTTP_PROXY` / `ALL_PROXY` — OpenCode,
Claude Code, Codex, Cursor, Aider, Continue, curl, git, Python/Node scripts —
can be routed through it. Host rules send specific domains through WARP and
everything else direct, with automatic fallback.

> **Honest note:** the free-limit workaround assumes the free tier counts
> usage per internet address. OpenCode may change how it counts at any time.
> Use at your own risk and respect the providers' terms.

---

## Quick start (Windows 10/11 x64)

**Requirements**

- Windows 10/11 x64
- [Cloudflare WARP](https://1.1.1.1/) installed (free) — this is the VPN that
  makes hopping possible. You do **not** have to connect it manually:
  AgentHop puts it in proxy mode, connects, and repairs it automatically.
- [OpenCode](https://opencode.ai/) desktop installed — only needed for the
  automatic free-limit guard (proxy routing works without it).

**Run it**

1. Download this repository (**Code → Download ZIP**) or the release ZIP from
   the **Releases** page, and extract it to any folder.
2. Double-click **`Start-AgentHop.bat`** (or run `.\start-agenthop.ps1` in
   PowerShell). The daemon starts in the background and the dashboard opens at
   <http://127.0.0.1:18082>.
3. Point your agent at AgentHop (see below).
4. Leave it running. When an OpenCode chat hits the free limit, the guard
   detects it, hops WARP to a fresh IPv6 /64 address, clears the lock and
   sends `continue` to the chat automatically — watch it in **Activity**.

If Windows SmartScreen warns about the unsigned exe: **More info → Run
anyway**.

**Stop / check**

```powershell
.\agenthop.exe status    # daemon + lane probes (direct / warp)
.\agenthop.exe doctor    # full health check incl. VPN (WARP) + opencode CLI
.\agenthop.exe vpn       # VPN (WARP) status;  vpn ensure  repairs & connects
.\agenthop.exe down      # stop the daemon
```

### Point an agent at AgentHop

**Any terminal agent (Claude Code, Codex, Aider, curl, git, …)** — persist the
env vars for new terminals:

```powershell
.\agenthop.exe env set-windows
# HTTPS_PROXY=http://127.0.0.1:18080
# HTTP_PROXY=http://127.0.0.1:18080
# ALL_PROXY=socks5://127.0.0.1:18081
# NO_PROXY=localhost,127.0.0.1,::1
```

Or per session: `.\agenthop.exe env powershell` and paste the lines.

**OpenCode desktop** — point its background service at the proxy, then restart
OpenCode. The CLI lives at
`%LOCALAPPDATA%\Programs\ai.opencode.desktop\opencode-cli.exe`:

```powershell
$oc = "$env:LOCALAPPDATA\Programs\ai.opencode.desktop\opencode-cli.exe"
& $oc service set env HTTPS_PROXY http://127.0.0.1:18080
& $oc service set env HTTP_PROXY  http://127.0.0.1:18080
& $oc service set env NO_PROXY    localhost,127.0.0.1,::1
```

**Cursor** — in `%APPDATA%\Cursor\User\settings.json`:

```json
{
  "http.proxy": "http://127.0.0.1:18080",
  "http.proxySupport": "on"
}
```

**Antigravity (`agy.exe`)** — it honors `HTTPS_PROXY`; set the env vars in the
terminal before launching, or in a shortcut:

```powershell
$env:HTTPS_PROXY='http://127.0.0.1:18080'
$env:HTTP_PROXY='http://127.0.0.1:18080'
$env:NO_PROXY='localhost,127.0.0.1,::1'
agy.exe
```

**Limits, plainly:** the proxy routing + manual **Hop** work with any agent.
The *automatic* guard (detect limit → hop → send `continue`) is OpenCode-only
because it reads OpenCode's database and uses OpenCode's CLI. Grok/xAI, Cursor
and Antigravity/Google limits are tied to the account, not the IP — hopping
changes the egress route there, it does not reset their quota.

---

## Dashboard

Open <http://127.0.0.1:18082> (the launcher opens it for you):

- **Proxy endpoints** — HTTP / SOCKS5 addresses with copy buttons.
- **Actions** — **Hop to new address** (rotate WARP egress), **Probe lanes**,
  and the **Free-limit guard** on/off switch.
- **VPN (WARP)** — live client / service / tunnel / SOCKS status and an
  **Ensure VPN** button that repairs and reconnects WARP if needed.
- **Lanes & routing** — configured lanes, probe results and host routes.
- **Live connections** — every host that actually passed through the proxy,
  via which lane, how many times, last seen.
- **Activity** — guard / hop / resume events, newest first.
- **Connect an agent** — ready env snippets for PowerShell, Bash and cmd.

## VPN (Cloudflare WARP)

Hopping needs the WARP VPN: it is what changes your egress IPv6 /64 address.
AgentHop checks it before every hop and repairs it when needed (starts the
`CloudflareWARP` service, recreates a missing registration, forces proxy mode,
reconnects the tunnel and waits until the SOCKS lane on `127.0.0.1:40000`
actually accepts connections). Other VPNs work too if they expose a local
SOCKS5/HTTP port — add them as a lane in `agenthop.conf`.

## Commands

```text
agenthop up [--config PATH]        start daemon in background
agenthop down                      stop daemon
agenthop run [--config PATH]       run daemon in foreground
agenthop status [--config PATH]    daemon state + per-lane probe
agenthop doctor [--config PATH]    status + VPN/port/env/opencode checks
agenthop hop [--force]             rotate WARP egress to a fresh IPv6 /64
agenthop vpn [ensure]              show VPN (WARP) status / repair & connect
agenthop dashboard                 start daemon if needed, open dashboard
agenthop env <powershell|bash|cmd> print env snippet
agenthop env set-windows           persist user env vars (Windows)
agenthop env unset-windows         remove persisted user env vars
agenthop init                      write example config to the home dir
```

## Config

`agenthop.conf` next to the exe (or `--config PATH`). The included config
routes `opencode.ai`, `x.ai`, `cursor.sh` and Google/Antigravity API hosts
through WARP and keeps everything else direct. See `agenthop.example.conf`
for a commented template.

```ini
listen=127.0.0.1:18080
socks_listen=127.0.0.1:18081
dashboard_listen=127.0.0.1:18082
default_lane=direct
guard=on
auto_continue=on
hop_cooldown_secs=20
max_hops_per_hour=10
route=*.opencode.ai>warp
route=opencode.ai>warp

[lane.direct]
type=direct

[lane.warp]
type=socks5
addr=127.0.0.1:40000
```

Runtime data (pid, log, last-hop) is kept in `data\` next to the exe; override
with `AGENTHOP_HOME`. Config lookup: `--config`, `./agenthop.conf`, next to the
exe, then `%LOCALAPPDATA%\agenthop\agenthop.conf`.

## Files in this package

| File | Role |
|---|---|
| `agenthop.exe` | The tool (Windows x64) |
| `agenthop.conf` | Ready config (guard on, WARP routes) |
| `agenthop.example.conf` | Commented template |
| `Start-AgentHop.bat` / `start-agenthop.ps1` | One-click start + open dashboard |
| `agenthop.ico` | App icon |

## What's new in v0.3.0

- **VPN self-healing** — WARP service, registration, tunnel and SOCKS port are
  verified/repaired automatically before hops; new `vpn ensure` command,
  dashboard VPN card / API and `doctor` VPN health.
- **Batched guard** — one hop serves all chats stuck at the limit; recent hops
  are reused; failed hops back off; fresh attempts after 10 minutes.
- **Proxy retries** — routed lane retried 3× with backoff during WARP
  reconnects before falling back to direct.
- **Reliability** — `up` refuses to start on busy ports, `dashboard` reliably
  opens the browser, full VPN health report in `doctor`.

## Troubleshooting

- **Dashboard doesn't open** — run `.\agenthop.exe dashboard` or visit
  <http://127.0.0.1:18082> manually.
- **VPN says NOT READY** — run `.\agenthop.exe vpn ensure`; if the
  `CloudflareWARP` service is stopped and cannot be started, start it once as
  administrator (or reinstall Cloudflare WARP).
- **Guard doesn't auto-continue** — run `.\agenthop.exe doctor` and make sure
  `opencode cli` is found; check the **Activity** panel for events.
- **`ECONNREFUSED` in your agent** — the AgentHop daemon is not running; start
  it with `Start-AgentHop.bat`.

---

© 2026 yousefmagdy51 — MIT licensed; source code is at
[yousefmagdy51/AgentHop-source](https://github.com/yousefmagdy51/AgentHop-source).
Use at your own risk and follow the providers' terms.
