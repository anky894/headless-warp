# Headless Cloudflare WARP on Linux using Hiddify Core

Run Cloudflare WARP from the Linux terminal without keeping the Hiddify GUI open. This guide reuses Hiddify's working WARP configuration and networking engine, runs it as a systemd service, and provides a simple `warp-cli` command to control it.

```bash
warp-cli connect
warp-cli status
warp-cli disconnect
```

> [!NOTE]
> This is an unofficial, Hiddify-powered WARP setup, not the official Cloudflare WARP client. Hiddify must remain installed because the CLI binary depends on its shared library. No paid WARP subscription or VPS is required for the setup described here. Only use VPNs on networks where you are permitted to do so.

## Features

- No Hiddify GUI required after the initial setup.
- System-wide VPN through Hiddify's TUN mode.
- Automatic endpoint and noise scanning, if enabled in the original Hiddify profile.
- Persistent WARP registration and cached connection state.
- Connect, disconnect, restart and check status from the terminal.
- Optional automatic startup using systemd.

## How it works

```text
warp-cli (custom wrapper)
        |
        v
warp-core.service (systemd)
        |
        v
HiddifyCli (Hiddify Core / modified sing-box)
        |
        v
Cloudflare WARP
        |
        v
Internet
```

The wrapper starts or stops a systemd service. The service runs Hiddify's existing networking engine using a local copy of its configuration and cache database. The original Hiddify desktop application is not needed while the service is running.

## Requirements

- Linux with systemd (this guide was tested on Ubuntu, x86-64).
- [Hiddify](https://github.com/hiddify/hiddify-app/releases) installed as a native Linux package, with its CLI at `/opt/hiddify/HiddifyCli`.
- A working WARP profile in Hiddify, using TUN/VPN mode.
- `sudo` access, `curl` and `jq`.

The tested versions were **Hiddify Core v5.9.15** and **hiddify-sing-box 1.15.0-alpha.13**. Paths and configuration formats may differ in other versions or installation methods.

Install the command-line utilities if necessary:

```bash
sudo apt install curl jq
```

Check that Hiddify's core is available:

```bash
/opt/hiddify/HiddifyCli version
```

## Installation

### 1. Connect to WARP using Hiddify

Open the Hiddify desktop application, select a working WARP profile and enable TUN/VPN mode. Connect and verify that terminal traffic passes through WARP:

```bash
curl --max-time 20 https://www.cloudflare.com/cdn-cgi/trace
```

Look for:

```text
warp=on
```

If this does not work, resolve the issue in Hiddify before continuing. This guide reuses a known-working configuration; it does not create a working WARP profile from scratch.

### 2. Copy the working configuration

While Hiddify is still connected, create a private directory for the standalone service and copy its generated configuration:

```bash
sudo install -d -m 700 /etc/warp-core /etc/warp-core/data

sudo install -m 600 \
    /var/lib/hiddify-admin-bgservice/core/work/data/current-config.json \
    /etc/warp-core/config.json
```

Check the cache path used by the configuration:

```bash
sudo jq '.experimental.cache_file' /etc/warp-core/config.json
```

Expected output in the tested setup:

```json
{
  "enabled": true,
  "path": "data/clash.db"
}
```

If your configuration uses a different path, adjust the cache-copy step and working directory accordingly. Do not assume the paths are identical on every Hiddify installation.

### 3. Copy the WARP cache database

Disconnect Hiddify and exit the GUI (including the system tray). Ensure the original connection and any manually started core are stopped before copying the database. This avoids copying it during a write.

```bash
sudo install -m 600 \
    /var/lib/hiddify-admin-bgservice/core/work/data/clash.db \
    /etc/warp-core/data/clash.db
```

**Do not skip this step.** In the tested setup, copying only the configuration resulted in repeated `WARP is not connected yet, registering a device` errors. Copying the existing cache database resolved the problem.

The configuration and database may contain private keys, registration credentials and other sensitive data. Keep them local with root-only permissions. Never commit either file to GitHub.

### 4. Test the standalone core

Keep the Hiddify GUI disconnected. If the official Cloudflare WARP client is installed, disconnect it too (use `/usr/bin/warp-cli disconnect` if that is its executable path).

Start Hiddify Core directly:

```bash
sudo env \
    ENABLE_DEPRECATED_INDEPENDENT_DNS_CACHE=true \
    ENABLE_DEPRECATED_LEGACY_DNS_RULE_STRATEGY=true \
    /opt/hiddify/HiddifyCli \
    -D /etc/warp-core \
    srun -c /etc/warp-core/config.json
```

- `-D` sets the working directory, including the location of the `data` subdirectory.
- `srun -c` runs the existing full configuration rather than generating a new one.
- The two environment variables allow legacy DNS settings used by the tested version of Hiddify.

Leave this terminal running. Open another terminal and test:

```bash
curl --max-time 20 https://www.cloudflare.com/cdn-cgi/trace
```

If the output contains `warp=on` (or `warp=plus`), the standalone connection works. To watch the connection logs:

```bash
sudo tail -f /etc/warp-core/data/box.log
```

Press `Ctrl+C` in the terminal running the core to stop it before proceeding.

### 5. Create the systemd service

Create a service file:

```bash
sudo nano /etc/systemd/system/warp-core.service
```

Paste the following configuration:

```ini
[Unit]
Description=Standalone Cloudflare WARP
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=root
WorkingDirectory=/etc/warp-core
Environment=ENABLE_DEPRECATED_INDEPENDENT_DNS_CACHE=true
Environment=ENABLE_DEPRECATED_LEGACY_DNS_RULE_STRATEGY=true
ExecStart=/opt/hiddify/HiddifyCli -D /etc/warp-core srun -c /etc/warp-core/config.json
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Save the file (`Ctrl+O`, Enter, `Ctrl+X` in nano), then reload systemd and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl start warp-core
```

Check both the service and the tunnel:

```bash
systemctl status warp-core --no-pager
curl --max-time 20 https://www.cloudflare.com/cdn-cgi/trace
```

A running service does not necessarily mean that WARP has finished connecting. Verify `warp=on` or `warp=plus` before proceeding.

### 6. Create the `warp-cli` wrapper

To control the service with short commands, create a shell script:

```bash
sudo nano /usr/local/bin/warp-cli
```

> [!IMPORTANT]
> This name is also used by Cloudflare's official CLI. On systems where `/usr/local/bin` precedes `/usr/bin` in `PATH`, this wrapper takes priority without replacing the official binary. If you want to avoid the name conflict, save it as `/usr/local/bin/warp-core-cli` instead and use that name in the following commands.

Paste this script:

```bash
#!/bin/bash

case "${1:-}" in
    connect)
        sudo systemctl start warp-core
        ;;
    disconnect)
        sudo systemctl stop warp-core
        ;;
    restart)
        sudo systemctl restart warp-core
        ;;
    status)
        if ! systemctl is-active --quiet warp-core; then
            echo "Service: Disconnected"
            exit 0
        fi

        echo "Service: Running"
        if ! trace=$(curl -fsS --max-time 20 \
            https://www.cloudflare.com/cdn-cgi/trace); then
            echo "WARP: Unable to verify connection"
            exit 1
        fi

        printf '%s\n' "$trace" | grep -E '^(warp|ip|colo)='
        if ! printf '%s\n' "$trace" | grep -Eq '^warp=(on|plus)$'; then
            echo "WARP: Not connected"
            exit 1
        fi
        ;;
    enable)
        sudo systemctl enable warp-core
        ;;
    disable)
        sudo systemctl disable warp-core
        ;;
    logs)
        sudo tail -f /etc/warp-core/data/box.log
        ;;
    *)
        echo "Usage: warp-cli {connect|disconnect|restart|status|enable|disable|logs}"
        exit 1
        ;;
esac
```

Make the script executable and refresh the shell command cache:

```bash
sudo chmod 755 /usr/local/bin/warp-cli
hash -r
command -v warp-cli
```

Expected path: `/usr/local/bin/warp-cli`. Use `rehash` in Zsh if needed, or open a new terminal.

## Usage

| Command | Description |
| --- | --- |
| `warp-cli connect` | Start the VPN service. |
| `warp-cli disconnect` | Stop the VPN service. |
| `warp-cli status` | Check service state, public IP, Cloudflare data centre and WARP status. |
| `warp-cli restart` | Restart the VPN service. |
| `warp-cli logs` | Follow the VPN log file. Press `Ctrl+C` to stop viewing it. |
| `warp-cli enable` | Enable automatic service startup at boot. |
| `warp-cli disable` | Disable automatic startup (does not stop a running service). |

Example:

```text
$ warp-cli connect
$ warp-cli status
Service: Running
ip=<Cloudflare-assigned public IP>
colo=SIN
warp=on
```

The service may take a few seconds to establish its tunnel after `connect`. The public IP and data centre can vary. Connecting and disconnecting may require your sudo password.

Do not run the Hiddify GUI's VPN connection, the official WARP client and the custom service simultaneously, as their routing and TUN interfaces may conflict.

## Configuration and files

```text
/opt/hiddify/
    HiddifyCli                  # Original Hiddify CLI (keep installed)
    ...                         # Hiddify libraries and application files
/etc/warp-core/
    config.json                 # Copied working configuration (private)
    data/
        clash.db                # Persistent cache and WARP state (private)
        box.log                 # Connection log (generated at runtime)
/etc/systemd/system/
    warp-core.service           # Service definition
/usr/local/bin/
    warp-cli                    # Custom command-line wrapper
```

### Are the WARP IP and port fixed?

Not necessarily. The tested Hiddify configuration used automatic WARP mode, empty `server` fields and endpoint scanning. To inspect your own profiles without displaying private keys:

```bash
sudo jq '.. | objects | select(.type? == "warp") |
{tag, mode, server, server_port, scanner, rotate_ports, detour}' \
/etc/warp-core/config.json
```

A scanner with `enabled: true` and `search_noise: true` indicates that these features are enabled for that profile. Cached results can be reused across restarts. Profiles with a `detour` may use another WARP profile as an intermediate tunnel. Which profile is actually selected depends on the runtime configuration and state.

The WARP server endpoint and your public exit IP are different addresses. A public IP that stays the same across connections is not a guarantee of a static or dedicated IP.

## Troubleshooting

| Error / symptom | Solution |
| --- | --- |
| `independent_cache` is deprecated | Keep `ENABLE_DEPRECATED_INDEPENDENT_DNS_CACHE=true` in the service environment. |
| Legacy DNS `strategy` is deprecated | Keep `ENABLE_DEPRECATED_LEGACY_DNS_RULE_STRATEGY=true` in the service environment. |
| `open data/box.log: no such file or directory` | Create `/etc/warp-core/data` with `sudo install -d -m 700 /etc/warp-core/data`. |
| `WARP is not connected yet, registering a device` | Verify the cache path and copy the working `clash.db` again with both clients stopped. |
| `Service: Running` but no `warp=on` | Allow time for initialization, check logs, and run the Cloudflare trace test again. |
| `hiddify-core.so: cannot open shared object file` | Use the original `/opt/hiddify/HiddifyCli` executable. Do not move only the binary to another directory. |
| `Unit warp-core.service not loaded` when resetting failed state | Check that the service file exists, reload systemd, and start it. Resetting the failed state is not required for a normally stopped service. |

Useful diagnostic commands:

```bash
systemctl status warp-core --no-pager
sudo journalctl -u warp-core -n 50 --no-pager
sudo tail -n 50 /etc/warp-core/data/box.log
systemctl show warp-core -p ExecStart
```

If the service fails repeatedly, stop it with `warp-cli disconnect` before troubleshooting. Do not run the original Hiddify VPN and the standalone service together.

### Updating Hiddify

Keep Hiddify installed. Its package manages the CLI and required shared libraries, including `hiddify-core.so`. Simply copying `HiddifyCli` elsewhere is not sufficient.

After an update, verify that the CLI still supports `srun`, test the service again, and refresh the copied configuration/cache if necessary. The legacy DNS compatibility flags are version-specific and may stop working when the deprecated settings are removed.

## Uninstalling the custom setup

To remove the custom service and wrapper while keeping Hiddify itself:

```bash
sudo systemctl disable --now warp-core
sudo rm /etc/systemd/system/warp-core.service
sudo rm /usr/local/bin/warp-cli
sudo systemctl daemon-reload
hash -r
```

If you no longer need the copied configuration or WARP state, you may also delete `/etc/warp-core`:

```bash
sudo rm -rf /etc/warp-core
```

**Warning:** This last command permanently deletes the copied configuration, cache and logs. It does not delete Hiddify's original application data. If you used the alternate wrapper name, remove that file instead.

## Background

This setup was developed after the official WARP client failed to connect on a restricted Wi-Fi network, while Hiddify's WARP profile worked. An alternative client, Warp-Plus, completed WireGuard handshakes but failed its connectivity tests even on a mobile hotspot. Reusing the original Hiddify configuration and its persistent cache proved successful. The exact cause of the original network restriction was not established.

## References

- [Hiddify App](https://github.com/hiddify/hiddify-app)
- [Hiddify Core](https://github.com/hiddify/hiddify-core)
- [Hiddify Core CLI documentation](https://hiddify.com/core/cli/)
- [sing-box documentation](https://sing-box.sagernet.org/)
- [Cloudflare WARP / Cloudflare One client documentation](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/warp/)

This is an independent guide and is not affiliated with Cloudflare or Hiddify.
