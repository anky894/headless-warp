# Headless Cloudflare WARP on Linux using Hiddify Core

Run Cloudflare WARP from the Linux terminal using the standalone Hiddify Core, without installing the Hiddify desktop application or importing configuration files, private keys or registration data from another device.

```bash
warp-cli connect
warp-cli status
warp-cli disconnect
```

Tested on **Ubuntu 26.04 LTS (x86-64)**, using **Hiddify Core v5.9.15** (hiddify-sing-box 1.15.0-alpha.13).

> [!NOTE]
> This is an independent setup using the official Hiddify Core binary, not the official Cloudflare WARP client. The `warp-cli` command in this guide is a custom systemd wrapper. No paid subscription, VPS or Hiddify GUI is required. Use VPNs only where permitted by your network's acceptable-use policy.

## Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [How it works](#how-it-works)
- [Troubleshooting](#troubleshooting)
- [Updating and backups](#updating-and-backups)
- [Uninstalling](#uninstalling)

## Requirements

- Linux with systemd, TUN support and sudo access.
- Ubuntu/Debian on x86-64 (AMD64) with glibc for the exact download below.
- A mobile hotspot or other unrestricted internet connection for initial Cloudflare device registration, if required.
- `curl`, `jq`, `tar` and standard Linux utilities.

```bash
sudo apt update
sudo apt install curl jq ca-certificates tar psmisc
```

This guide is for a **new installation**. If you already have Hiddify Core installed, back up its configuration and working directory before proceeding. Do not overwrite an existing working installation or run multiple VPN clients at the same time.

## Installation

### 1. Install the standalone core

Use your mobile hotspot for the initial installation if campus Wi-Fi prevents the download or registration.

The upstream universal installer normally selects the latest version. To reproduce the tested setup, this guide downloads the official **v5.9.15** archive directly and installs it into the same standard location, rather than running a latest-version installer as root.

Check your architecture:

```bash
uname -m
```

For `x86_64`:

```bash
mkdir -p ~/hiddify-core-download
cd ~/hiddify-core-download

curl -fL --retry 2 \
    https://github.com/hiddify/hiddify-core/releases/download/v5.9.15/hiddify-core-linux-amd64-glibc.tar.gz \
    -o hiddify-core-linux-amd64-glibc.tar.gz
```

Verify the archive against the SHA-256 published on the [upstream release assets page](https://github.com/hiddify/hiddify-core/releases/expanded_assets/v5.9.15):

```bash
printf '%s\n' '0d598dcc10b5baff1bbb4ad114933383424a930cd0c2d04c77a356710997cce8  hiddify-core-linux-amd64-glibc.tar.gz' | sha256sum -c -
```

Continue only if the result is `OK`.

```bash
tar -xzf hiddify-core-linux-amd64-glibc.tar.gz

sudo install -m 755 \
    hiddify-core-linux-amd64-glibc/hiddify-core \
    /usr/bin/hiddify-core

/usr/bin/hiddify-core version
```

Expected version (additional build information will also be printed):

```text
hiddify-core version v5.9.15 hiddify-sing-box version 1.15.0-alpha.13
```

For ARM64 or other supported architectures, select the appropriate asset from the [v5.9.15 release](https://github.com/hiddify/hiddify-core/releases/tag/v5.9.15) and use its corresponding checksum and extracted directory. Those architectures were not tested for this guide.

### 2. Create the configuration and data directories

```bash
sudo install -d -m 700 /etc/hiddify-core
sudo install -d -m 700 /var/lib/hiddify-core
sudo install -d -m 700 /var/lib/hiddify-core/data
```

Create the following WARP-only configuration. It contains no personal credentials. The core will generate its own registration during the next step.

```bash
sudo tee /etc/hiddify-core/config.json >/dev/null <<'JSON'
{
  "log": {
    "level": "info",
    "timestamp": true
  },
  "dns": {
    "servers": [
      {
        "type": "udp",
        "tag": "dns-direct",
        "server": "1.1.1.1"
      },
      {
        "type": "https",
        "tag": "dns-warp",
        "server": "1.1.1.1",
        "detour": "warp"
      }
    ],
    "final": "dns-warp"
  },
  "inbounds": [
    {
      "type": "tun",
      "tag": "tun-in",
      "interface_name": "warp0",
      "address": [
        "172.19.0.1/30"
      ],
      "mtu": 1500,
      "auto_route": true,
      "strict_route": true,
      "stack": "mixed"
    }
  ],
  "endpoints": [
    {
      "type": "warp",
      "tag": "warp",
      "mode": "auto",
      "profile": {
        "detour": "direct"
      },
      "scanner": {
        "enabled": true,
        "search_noise": true
      }
    }
  ],
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    }
  ],
  "route": {
    "auto_detect_interface": true,
    "default_domain_resolver": "dns-direct",
    "rules": [
      {
        "port": 53,
        "action": "hijack-dns"
      }
    ],
    "final": "warp"
  },
  "experimental": {
    "cache_file": {
      "enabled": true,
      "path": "data/clash.db",
      "store_warp_config": true
    }
  }
}
JSON

sudo chmod 600 /etc/hiddify-core/config.json
```

The TUN subnet must not conflict with a local network or Docker subnet. This configuration uses modern DNS syntax and does not require legacy DNS compatibility environment variables.

### 3. Register a fresh WARP device using a mobile hotspot

> [!IMPORTANT]
> Initial registration repeatedly failed on the tested campus network, even though ordinary internet access worked. Registration succeeded using a mobile hotspot. Do this step on your hotspot before attempting to use the TUN VPN on college Wi-Fi.

Disconnect college Wi-Fi, connect to the hotspot and ensure other VPN clients and Hiddify instances are stopped. If another client is installed, use its own disconnect command first.

Generate a temporary bootstrap configuration from the new configuration. The local proxy allows registration and testing without redirecting the whole system through a tunnel that is not ready yet.

```bash
sudo jq '
  .inbounds = [{
    "type": "mixed",
    "tag": "proxy-in",
    "listen": "127.0.0.1",
    "listen_port": 10808
  }] |
  .dns.final = "dns-direct"
' /etc/hiddify-core/config.json | \
    sudo tee /etc/hiddify-core/warp-bootstrap.json >/dev/null

sudo chmod 600 /etc/hiddify-core/warp-bootstrap.json
```

Start a temporary systemd unit:

```bash
sudo systemd-run --collect \
    --unit=hiddify-bootstrap \
    --property=WorkingDirectory=/var/lib/hiddify-core \
    /usr/bin/hiddify-core \
    -D /var/lib/hiddify-core \
    srun -c /etc/hiddify-core/warp-bootstrap.json
```

Follow the logs:

```bash
sudo journalctl -u hiddify-bootstrap -f
```

In the successful hotspot test, Hiddify registered automatically and connected using MASQUE over HTTP/3. The particular protocol may vary. Registration and endpoint selection are asynchronous, so a running process alone does not imply a connected tunnel.

In another terminal, test through the local SOCKS5 proxy:

```bash
curl --proxy socks5h://127.0.0.1:10808 --noproxy '' \
    --max-time 30 https://www.cloudflare.com/cdn-cgi/trace
```

Expected:

```text
warp=on
```

If the proxy is not ready, review the logs and retry after registration and connection complete. If registration fails on the hotspot too, see [Troubleshooting](#troubleshooting) rather than proceeding.

Check that the cache exists:

```bash
sudo ls -lh /var/lib/hiddify-core/data/clash.db
```

Stop the bootstrap service before starting the permanent VPN. Pressing Ctrl+C in `journalctl` only exits the log viewer; it does **not** stop the service.

```bash
sudo systemctl stop hiddify-bootstrap
sudo fuser -v /var/lib/hiddify-core/data/clash.db
```

`fuser` should show no process using the database. Keep this newly generated database: it contains persistent WARP state and registration information. Do not copy someone else's database.

### 4. Create the permanent systemd service

Create the service using the standard Hiddify Core paths. This is a small local service definition equivalent in purpose to the upstream service with the WARP-specific startup override.

```bash
sudo tee /etc/systemd/system/hiddify-core.service >/dev/null <<'INI'
[Unit]
Description=Hiddify Core (Cloudflare WARP)
Wants=network-online.target
After=network-online.target nss-lookup.target

[Service]
Type=simple
WorkingDirectory=/var/lib/hiddify-core
ExecStart=/usr/bin/hiddify-core -D /var/lib/hiddify-core srun -c /etc/hiddify-core/config.json
Restart=on-failure
RestartSec=10s
LimitNOFILE=infinity

[Install]
WantedBy=multi-user.target
INI

sudo systemctl daemon-reload
```

The service runs as root by default to configure the TUN interface and routes. Both `WorkingDirectory` and `-D` point at the same directory so relative cache paths resolve consistently. `srun -c` loads the full JSON configuration.

Switch back to college Wi-Fi. Start the permanent service:

```bash
sudo systemctl start hiddify-core
```

Follow its logs:

```bash
sudo journalctl -u hiddify-core -f
```

The tested campus connection initially failed to establish the tunnel chosen on the hotspot, then recovered automatically after protocol selection and endpoint scanning. Initial failures are not necessarily permanent. If the connection does not recover, stop the service to restore normal network access and troubleshoot.

Verify from another terminal:

```bash
curl --noproxy '*' --max-time 20 \
    https://www.cloudflare.com/cdn-cgi/trace
```

Look for `warp=on` (or `warp=plus` if applicable), and check the service:

```bash
systemctl show hiddify-core \
    -p ActiveState -p SubState -p MainPID -p NRestarts
```

A healthy result is `ActiveState=active`, `SubState=running`, a nonzero PID that stays the same and no increasing restart count. A successful trace alone does not establish which VPN process provided the connection, so ensure only this service is running.

After the successful connection, perform one restart and repeat the checks:

```bash
sudo systemctl restart hiddify-core
```

Automatic startup at boot is optional and is **not enabled** by these installation steps.

### 5. Create the `warp-cli` command

> [!WARNING]
> This is a custom command, not Cloudflare's official CLI. If `/usr/bin/warp-cli` is installed, this wrapper may take precedence in your `PATH`. To avoid a name conflict, use `/usr/local/bin/hiddify-warp-cli` instead and substitute that name in the usage examples. Do not overwrite the official binary.

```bash
sudo install -d -m 755 /usr/local/bin
sudo tee /usr/local/bin/warp-cli >/dev/null <<'SCRIPT'
#!/bin/bash

SERVICE=hiddify-core.service

case "${1:-}" in
    connect)
        sudo systemctl start "$SERVICE"
        ;;
    disconnect)
        sudo systemctl stop "$SERVICE"
        ;;
    restart)
        sudo systemctl restart "$SERVICE"
        ;;
    status)
        state=$(systemctl is-active "$SERVICE")
        printf 'Service: %s\n' "$state"
        if [ "$state" != active ]; then
            exit 1
        fi
        if ! trace=$(curl --noproxy '*' -fsS --max-time 20 \
            https://www.cloudflare.com/cdn-cgi/trace); then
            echo 'WARP: Unable to verify connection'
            exit 1
        fi
        printf '%s\n' "$trace" | grep -E '^(warp|ip|colo)='
        printf '%s\n' "$trace" | grep -Eq '^warp=(on|plus)$'
        ;;
    enable)
        sudo systemctl enable "$SERVICE"
        ;;
    disable)
        sudo systemctl disable "$SERVICE"
        ;;
    logs)
        sudo journalctl -u "$SERVICE" -f
        ;;
    version|--version)
        /usr/bin/hiddify-core version
        ;;
    help|--help|-h)
        echo 'Usage: warp-cli {connect|disconnect|restart|status|enable|disable|logs|version}'
        ;;
    *)
        echo 'Usage: warp-cli {connect|disconnect|restart|status|enable|disable|logs|version}' >&2
        exit 1
        ;;
esac
SCRIPT

sudo chmod 755 /usr/local/bin/warp-cli
hash -r
command -v warp-cli
```

Expected path: `/usr/local/bin/warp-cli`. If using Zsh and the command still points to the old binary, run `rehash` or open a new terminal.

Once the permanent setup works, the bootstrap JSON is no longer required:

```bash
sudo rm -f /etc/hiddify-core/warp-bootstrap.json
```

You may keep the downloaded release archive as a backup. No GUI or previously generated data is required.

## Usage

| Command | Description |
| --- | --- |
| `warp-cli connect` | Start the VPN service. |
| `warp-cli disconnect` | Stop the VPN service and restore normal routing. |
| `warp-cli restart` | Restart the VPN. |
| `warp-cli status` | Check systemd and verify WARP connectivity. |
| `warp-cli logs` | Follow the journal; Ctrl+C exits the viewer. |
| `warp-cli version` | Display the installed core version. |
| `warp-cli enable` | Enable automatic startup at boot. |
| `warp-cli disable` | Disable automatic startup at boot without disconnecting. |

Example:

```text
$ warp-cli connect
$ warp-cli status
Service: active
ip=<Cloudflare-assigned public IP>
colo=MRS
warp=on
```

`connect` returns after systemd starts the process, not after the tunnel becomes ready. Endpoint selection can take tens of seconds or longer on some networks. The public IP and Cloudflare data centre may change between connections.

To disable boot startup and disconnect at the same time, run `warp-cli disable` followed by `warp-cli disconnect`.

## How it works

```text
warp-cli (local wrapper)
        |
        v
hiddify-core.service (systemd)
        |
        v
Standalone Hiddify Core (TUN / warp0)
        |
        v
Cloudflare WARP
        |
        v
Internet
```

Hiddify's WARP endpoint handles device registration and automatic tunnel selection. The registration and connection state are stored locally so they can be reused after a restart. The configuration uses one WARP endpoint instead of a collection of GUI-generated profiles.

The tested configuration worked with MASQUE on the hotspot. On campus Wi-Fi, MASQUE attempts timed out or reset and the core subsequently selected AWG; a later Cloudflare trace confirmed WARP connectivity. The exact successful AWG handshake and the cause of the campus network's interference were not conclusively established.

### File locations

```text
/usr/bin/hiddify-core                    # Upstream standalone executable
/etc/hiddify-core/config.json             # New WARP-only configuration
/var/lib/hiddify-core/data/clash.db       # Locally generated private state
/etc/systemd/system/hiddify-core.service  # Local systemd service
/usr/local/bin/warp-cli                   # Custom command wrapper
```

Logs are written to the systemd journal. No separate `box.log` or GUI-related directory is required by this configuration.

## Troubleshooting

### WARP is not connected yet, registering a device

The device has not completed registration. Stop the TUN service if it is running and use the bootstrap procedure on a mobile hotspot. To diagnose the registration API from a normal connection:

```bash
curl -4 -v --noproxy '*' --max-time 15 https://api.cloudflareclient.com/
resolvectl query api.cloudflareclient.com
```

DNS resolution alone does not establish HTTPS reachability. An HTTP response, even an error response, establishes that TLS/HTTP worked for this request but does not guarantee registration success. A timeout can indicate a network restriction or another connectivity problem.

### Service starts but internet stops working

Check live logs and the trace. While TUN is active, requests can fail until the tunnel is ready. If it does not recover, disconnect:

```bash
warp-cli disconnect
```

Verify normal internet access and consult the network administrator if VPN connections are restricted. The fresh registration can be tested using the local proxy configuration without taking over system routing.

### `initialize cache-file: timeout` or repeated auto-restarts

This was caused by a leftover manual Hiddify Core process in the original testing. The cache database must not be opened by two running instances at once.

```bash
sudo systemctl stop hiddify-core
sudo systemctl stop hiddify-bootstrap
sudo pgrep -ax hiddify-core
sudo fuser -v /var/lib/hiddify-core/data/clash.db
```

If the bootstrap unit has already disappeared, its stop command can report that it is not loaded; that is harmless. Inspect any remaining process and terminate only the confirmed leftover instance with `sudo kill -TERM PID` (replace `PID` with its actual number). Once no process holds the database:

```bash
sudo systemctl reset-failed hiddify-core
sudo systemctl start hiddify-core
```

Do not delete the database to fix a lock: doing so can discard your registration and cached state.

### `starting TUN interface: set routes: add route 0: file exists`

Check that no other VPN service or manual Hiddify process is running. Check for interface or subnet conflicts:

```bash
ip -br addr
ip rule
ip route show table all
```

Do not blindly flush routes or remove unknown interfaces. Stop the conflicting service cleanly.

### Other diagnostics

```bash
systemctl status hiddify-core --no-pager -l
sudo journalctl -u hiddify-core -n 80 --no-pager
systemctl show hiddify-core -p ExecStart -p WorkingDirectory -p NRestarts
sudo journalctl -u hiddify-core --no-pager | \
    grep -Ei 'auto mode|scanner: using|scanner: noise|handshake|connected to|fatal'
```

A monitoring API returning HTTP 429 is usually a rate-limit warning and does not by itself mean the VPN has failed. DNS errors can be a consequence of an unready tunnel. Judge connectivity using the trace and service health, not a single warning.

## Updating and backups

The tested baseline is v5.9.15. Initial testing with v6.0.0 did not establish a working tunnel, but a regression in that version was not conclusively isolated. Do not assume every newer release is incompatible; test upgrades separately and keep a rollback copy.

Stop the service before backing up its database:

```bash
warp-cli disconnect
sudo tar -czf /root/hiddify-core-backup.tar.gz \
    -C / etc/hiddify-core var/lib/hiddify-core
sudo chmod 600 /root/hiddify-core-backup.tar.gz
```

Restart with `warp-cli connect` when needed. Back up the matching binary and service definition separately if you intend to upgrade.

> [!CAUTION]
> Never publish `clash.db`, registration credentials, private keys or unredacted diagnostic logs. The example JSON in this guide does not contain device credentials, but runtime files and logs can reveal sensitive information. Each new user should register their own device.

## Uninstalling

Stop and disable the service, then remove the files installed by this guide:

```bash
sudo systemctl disable --now hiddify-core
sudo rm -f /etc/systemd/system/hiddify-core.service
sudo rm -f /usr/local/bin/warp-cli
sudo rm -f /usr/bin/hiddify-core
sudo systemctl daemon-reload
hash -r
```

Only if you no longer need the configuration and WARP registration, remove the data directories too:

```bash
sudo rm -rf /etc/hiddify-core /var/lib/hiddify-core
```

This permanently removes the local registration and cache. It does not remove any separately installed Cloudflare client. The commands above assume you installed using this guide, not a separate package manager.

## References

- [Hiddify Core](https://github.com/hiddify/hiddify-core)
- [Hiddify Core v5.9.15](https://github.com/hiddify/hiddify-core/releases/tag/v5.9.15)
- [Hiddify Core CLI reference](https://hiddify.com/core/cli/)
- [Hiddify Core guide](https://hiddify.com/core/)
- [sing-box documentation](https://sing-box.sagernet.org/)
- [Cloudflare One client documentation](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/warp/)

This is an independent community guide, not affiliated with Cloudflare or Hiddify. Network conditions and software versions can change; success on every network or Linux distribution is not guaranteed.
