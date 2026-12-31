# Cloudflare Tunnel (`cloudflared`) CLI Setup Guide

Expose local services or home-server apps over Cloudflare Tunnel using the CLI—no public port forwarding or VPS NAT rules required.

> **Note:** Cloudflare Tunnel works best for HTTP/HTTPS web apps, reverse proxies, SSH/TCP access via `cloudflared access`, and zero-trust routes. For raw UDP game ports (like `45994`, `27015`, `7777`), stick with your WireGuard + `iptables` setup.

## 1. Install `cloudflared` (Home Server / Target Host)

Debian / Ubuntu (`amd64` example; check `uname -m` for `arm64` / `arm`):

```bash
curl -fsSL https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb -o cloudflared.deb
sudo dpkg -i cloudflared.deb
cloudflared -v
```

## 2. Authenticate with Cloudflare

Opens a browser login link (or copy the URL to a browser) and saves `cert.pem` to `~/.cloudflared/`:

```bash
cloudflared tunnel login
```

## 3. Create a Named Tunnel

```bash
cloudflared tunnel create home-tunnel
cloudflared tunnel list
```

Note the `<TUNNEL_UUID>` and credentials file path (`~/.cloudflared/<TUNNEL_UUID>.json`).

## 4. Configure Ingress Rules

Create `~/.cloudflared/config.yml`:

```yaml
tunnel: <TUNNEL_UUID>
credentials-file: /home/<your_user>/.cloudflared/<TUNNEL_UUID>.json

ingress:
  # Reverse proxy / web app
  - hostname: app.example.com
    service: http://localhost:8080

  # Second service (e.g., Jellyfin / Nextcloud / local IP)
  - hostname: media.example.com
    service: http://192.168.1.50:8096

  # Catch-all rule (required)
  - service: http_status:404
```

Validate the config before starting:

```bash
cloudflared tunnel ingress validate
```

## 5. Route DNS Records via CLI

Creates proxied DNS records pointing your hostnames to the tunnel:

```bash
cloudflared tunnel route dns home-tunnel app.example.com
cloudflared tunnel route dns home-tunnel media.example.com
```

## 6. Test & Run as a Systemd Service

Quick foreground test:

```bash
cloudflared tunnel run home-tunnel
```

Install and start as a background service (pass `--config` explicitly if using `sudo` from a non-root user so it copies the right `config.yml` and credentials):

```bash
sudo cloudflared --config /home/<your_user>/.cloudflared/config.yml service install
sudo systemctl enable --now cloudflared
sudo systemctl status cloudflared
```

After editing `/etc/cloudflared/config.yml`:

```bash
sudo systemctl restart cloudflared
sudo journalctl -u cloudflared -f
```

## Optional: Quick Temporary Tunnel (No Domain / No Config)

```bash
cloudflared tunnel --url http://localhost:8080
```
