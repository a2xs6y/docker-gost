# Minimal Docker Compose setup for running GOST (GO Simple Tunnel)

This configuration does NOT enable authentication by default

## Preparation

1. Create a `.env` file next to `docker-compose.yml`:
   ```bash
   cp .env.example .env && chmod 0600 .env
   ```

2. Adjust GOST_BIND_ADDRESS if needed:
- 127.0.0.1 — access only from the host
- 0.0.0.0 — expose GOST to all interfaces

## Usage
Start:
```bash
docker compose up -d
```

Stop:
```bash
docker compose stop
```

Restart:
```bash
docker compose restart
```

## Links

- [GOST on GitHub](https://github.com/go-gost/gost)
- [GOST on Docker Hub](https://hub.docker.com/r/gogost/gost)
- [GOST documentation](https://gost.run/en/getting-started/quick-start/)
