# Mieru Web UI

A web admin panel for the [mieru](https://github.com/enfein/mieru) proxy server
(`mita`), in the spirit of 3x-ui for Xray. Manage users, ports, routing, and
share links from the browser. English and Russian UI.

Single Go binary with the Vue SPA embedded, shipped as one Docker image that
bundles and supervises `mita`.

## Quick start

```bash
git clone https://github.com/FJCrux/mieru-web-ui
cd mieru-web-ui
cp .env.example .env        # edit as needed
docker compose up -d        # pulls ghcr.io/fjcrux/mieru-web-ui:latest
docker compose logs | grep -A4 "Panel admin"   # generated password on first run
```

The default compose publishes the panel on `127.0.0.1:8686`; reach it via an
SSH tunnel or a reverse proxy. For a production setup with a domain, use
`docker-compose.nginx.yml` — see [Reverse proxy and TLS](Reverse-Proxy-and-TLS).

### First-time setup

1. **Settings**: set the Public host (address clients connect to) and, behind a
   proxy, the Panel URL.
2. **Network**: add a port binding (open it in your firewall / `PROXY_PORTS`).
3. **Users**: add a user; the proxy starts once there's a user and a port.
4. **Users → Share**: hand out the link or QR.

## Guides

- [How it works](How-It-Works) — the moving parts: container, ports, paths, request flow.
- [Reverse proxy and TLS](Reverse-Proxy-and-TLS) — dockerized nginx (bundled compose), an existing proxy, host nginx, or built-in TLS.
- [Hardening](Hardening) — secret base path, Host validation, crawler blocking, lockdown.
- [Outbound routing and GeoIP](Outbound-Routing-and-GeoIP) — route by domain, CIDR, or GeoIP category.
- [Advanced mieru tuning](Advanced-Tuning) — traffic obfuscation, DNS, mandatory user hint.
- [Chaining two panels](Chaining-Panels) — route one server's egress through another.
- [Sharing client configs](Sharing-Client-Configs) — links, QR codes, expiring share pages.
- [Metrics](Metrics) — OpenTelemetry (OTLP) and Prometheus.
- [Split deployment](Split-Deployment) — panel and proxy on separate hosts.

## Localization

The UI ships in English and Russian. Adding a language is a single JSON file in
[`web/src/locales`](https://github.com/FJCrux/mieru-web-ui/tree/main/web/src/locales)
— contributions welcome.

## Security

Serve the panel over TLS, keep the `/data` volume private, and treat share
links as secrets. See
[SECURITY.md](https://github.com/FJCrux/mieru-web-ui/blob/main/SECURITY.md).
