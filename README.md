# Paradise CoreInfrastructure

This repository contains the docker compose project that manages the core components of the ParadiseSS13 infrastructure. This includes:

- ALICE - The discord bot
- Authentik - Authentication and RBAC for backend resources
- BAB - Byond authentication bridge to allow OIDC sign-in with BYOND accounts
- CC Exporter - Exporter that powers the [Centcom Ban DB](https://centcom.melonmesa.com/)
- IP2ASN - Internal tool to get the ASN associated with an IP
- MariaDB - Database for SS13 and other ancilliary services
- MediaWiki - Wiki for the SS13 server
  - Also includes a separate instance for SS14
- Nginx Proxy Manager - Used as webserver ingress for various services and cert renewal
- ParaCron - CRON scheduler for things like DB backups
- PostgreSQL - Used to back Authentik and possibly SS14 in the future
- PRs API - API used for the SS13 PR voting system
- Public API - The public API for round and profiler stats
- Robust.Cdn - Versioned SS14 content distribution system
- SS14.Admin - SS14 game admin panel
- Taskdaemon - Java project that orchestrates various backend tasks within Paradise
- Valkey - Redis fork used as a message broker
- Various NGINX instances
  - Tools NGINX - Webserver to host various tools that use Authentik signin
  - SS14 NGINX - Main landing page for that
  - SS13 NGINX - Main landing page for that
  - Forums NGINX - Dedicated host just for the forums
  - URL Shortener NGINX - Webservice for `paradise13.org` - the URL shortener domain
- YTDLP - Hosted `yt-dlp` API for the ingame "Play Internet Sound" feature

This is a fairly standard docker compose stack, and most generic instructions regarding docker compose should be applicable here.

## Deployment

### Important Note

Some of these projects are internal, or need custom mounts, and will need removing from the stack if you are doing testing. These projects are:

- ALICE (Internal)
- PRS API (This will be public at some point, I am just too ashamed of the code)
- Tools NGINX (Relies on hardcoded `/mnt/espresso_logs` and `/mnt/espresso_assets`)

Simply comment these lines out of the root `docker-compose.yaml` file and you should be able to deploy.

### Deployment Instructions

1. Rename any `.example` files and modify as required
2. Deploy with `docker compose up -d --build`

## Management commands

### Deploying stack

You may specify service names at the end to only start the specified services and their dependencies.

```bash
docker compose up -d --build
```

### Listing containers

```bash
docker compose ps
```

### Restarting a container

*If services is left unspecified, all containers will be restarted.*

```bash
docker compose restart <services...>
```

### Recreating a container

Useful to force docker compose to pick up on changes that it otherwise can't detect. If services is left unspecified, all containers will be recreated.

```bash
docker compose build --no-cache <services...> && docker compose up -d --force-recreate <services...>
```

### Stop a container

*If services is left unspecified, all containers will be stopped.*

```bash
docker compose stop <services...>
```

### Delete a container

This will not delete volumes unless the '-v' switch is added. If services is left unspecified, all containers will be
deleted.

```bash
docker compose down <services...>
```

## License

This project is licensed under AGPL-3. You can find a copy of this license in the file `LICENSE.md`.
