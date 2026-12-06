# jish-server

Self-hosted infrastructure for jish.site and its subdomains.

Each domain serves two things:

- **Client**: a static frontend (built and served by a small web server container).
- **API**: a backend server, reached under `/api/` on the same domain.

| Domain | Client | API |
|---|---|---|
| `jish.site` | `apps/main/client` | `apps/main/api` (at `jish.site/api/`) |
| `craft.jish.site` | `apps/craft/client` | `apps/craft/api` (at `craft.jish.site/api/`) |

Caddy terminates HTTPS, obtains certificates automatically, and routes requests.

## Layout

```
compose.yaml        services, network, volumes
Caddyfile           routing per domain
.env.example        environment variables for the API containers
apps/<name>/client  frontend source + Dockerfile
apps/<name>/api     backend source + Dockerfile (listens on 8080)
```

## Adding a new domain or app

1. Create `apps/<name>/client` and `apps/<name>/api`, each with a Dockerfile.
2. Add `<name>-client` and `<name>-api` services to `compose.yaml`.
3. Add a site block to `Caddyfile` with `/api/*` and a catch-all route.
4. Point the DNS record at the server's public IP.

## Deploy

On the server (Oracle instance):

```bash
cp .env.example .env     # fill in real values, never commit .env
docker compose up -d --build
docker compose logs -f caddy
```

Validate the Caddyfile after editing:

```bash
docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
```

## Notes

- Ports 80, 443 (TCP) and 443 (UDP, HTTP/3) must be open in both the Oracle VCN security list and the instance firewall.
- Never delete the `caddy_data` volume. It holds the certificates.
- Apps are not exposed directly; only Caddy publishes ports.
