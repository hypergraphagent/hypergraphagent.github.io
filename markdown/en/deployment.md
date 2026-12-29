# Deployment

When exposing the engine, bind carefully, require an API key, and sit behind an HTTPS reverse proxy.

## Public listen

```bash
export HYPER_ENGINE_API_KEY=$(openssl rand -hex 32)
bash scripts/serve_public.sh

# equivalent:
# HYPER_ENGINE_HOST=0.0.0.0 HYPER_ENGINE_API_KEY=<token> python -m hyper_engine api
```

> **TLS**
> The engine does not terminate TLS. Use a Caddy/Nginx reverse proxy across the public internet, or a cloudflared/ngrok tunnel. Do not expose port 21121 directly. Details: docs/guides/DEPLOYMENT.md.

## Reverse-proxy examples

```caddyfile
hyper.example.com {
    reverse_proxy 127.0.0.1:21121
}
```

```nginx
server {
    listen 443 ssl;
    server_name hyper.example.com;
    ssl_certificate     /etc/ssl/hyper.crt;
    ssl_certificate_key /etc/ssl/hyper.key;
    location / {
        proxy_pass http://127.0.0.1:21121;
        proxy_set_header Host $host;
        proxy_read_timeout 600s;   # training can run long
    }
}
```

Without a public IP: cloudflared tunnel --url http://127.0.0.1:21121 or ngrok http 21121.

## Deploy artifacts

- deploy/Dockerfile and docker-compose.yml
- deploy/hyperagent-engine.service (systemd)
- scripts/serve_public.sh

```bash
cp deploy/.env.example deploy/.env     # set HYPER_ENGINE_API_KEY
docker compose -f deploy/docker-compose.yml up -d --build
docker compose -f deploy/docker-compose.yml logs -f
```

The container runs as uid 10001 with a read-only root filesystem, all capabilities dropped, and no-new-privileges. Data lives in the /data volume; the healthcheck hits /health; the port is published on 127.0.0.1 unless HYPER_ENGINE_BIND is changed.

## systemd and backups

deploy/hyperagent-engine.service documents installation in its header: create the hyperagent user, install under /opt/HypergraphAgent with a venv, write /etc/hyperagent/engine.env (mode 600), and enable the unit. Data is in /var/lib/hyperagent (StateDirectory).

- Persistent data under HYPERAGENT_DATA_ROOT (/data in the container): datasets, model artifacts, and progress.sqlite3.
- progress.sqlite3 uses WAL: stop the service, or copy the -wal and -shm files together with it.

## Production notes

- The token is a password: never commit it or bake it into an image.
- Rate limits and IP allow-lists belong on the reverse proxy.
- One API key covers every tool; there is no per-user auth or quota.
- /health is exempt from authentication by design.
