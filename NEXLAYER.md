# Nexlayer — Crash-Game-Telegram-Mini-App

<!-- nexlayer:meta version=1 analyzed=2026-06-18T21:36:18Z repo=https://github.com/KatieHarris2397/Crash-Game-Telegram-Mini-App branch=fix/nextjs-standalone-deploy -->

> **For AI agents (Claude Code, Cursor, Gemini CLI, Copilot):**
> This file is the **project context** for this Nexlayer deployment — tech stack, env vars, secrets, live URL.
> For full platform detail (nexlayer.yaml schema, Dockerfile rules, CI/CD, task recipes) read **`nexlayer.skills`** in this repo.
>
> **Critical rules (full detail in `nexlayer.skills`):**
> - Inter-pod refs: `${podName:port}` only — never `localhost` or bare hostnames
> - Docker Hub images: prefix with `mirror.gcr.io/library/` — bare tags fail on the cluster
> - Secrets: set in the Nexlayer dashboard — never commit to `nexlayer.yaml` or Dockerfile
>
> **This file:** `agent-managed` sections update automatically. `user-editable` sections (Local Development Setup, Nexlayer Deployment Plan, Build Notes) are yours — preserved across re-analysis.

## Project Summary
<!-- nexlayer:section agent-managed=project_summary -->
A Telegram Mini App crash game (Aviator analog) featuring real-time gameplay via WebSockets, TON wallet integration, and a fair-play server-side logic engine.
<!-- nexlayer:end -->

## Technology Stack
<!-- nexlayer:section agent-managed=tech_stack -->
| Name | Kind | Version | Detected From |
|------|------|---------|---------------|
| Next.js | framework | 15.2.4 | package.json |
| Node.js | language | 18-alpine | Dockerfile |
| PostgreSQL | database | 15 | docker-compose.yml |
| Redis | database | 7 | docker-compose.yml |
| Prisma | tool | 6.9.0 | package.json |
| Phaser 3 | framework | Not specified | README.md |
<!-- nexlayer:end -->

## Repository Structure
<!-- nexlayer:section agent-managed=structure_map -->
- app/ — Next.js App Router frontend and API routes
- server/ — WebSocket game server logic
- prisma/ — Database schema and migrations
- public/ — Static assets and game images
- ws-server.js — Entry point for the WebSocket server
<!-- nexlayer:end -->

## External Services Required
<!-- nexlayer:section agent-managed=external_deps -->
Services that must be configured separately (not deployed by Nexlayer):

- Telegram Bot API (BOT_TOKEN)
- TON Connect API (Blockchain wallet integration)
<!-- nexlayer:end -->

## Local Development Setup
<!-- nexlayer:section user-editable=local_setup -->
### Prerequisites

- Node.js >= 18
- PostgreSQL 15+
- Redis 7+

### Environment variables

Copy `.env.example` to `.env.local` and fill in:

```
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/crashgame
REDIS_URL=redis://localhost:6379
NEXT_PUBLIC_WS_URL=ws://localhost:4001
BOT_TOKEN=your_bot_token
ADMIN_BOT_TOKEN=your_admin_bot_token
```

### Steps

1. `npm install` — Install dependencies
2. `npx prisma migrate dev` — Setup database schema
3. `npm run ws` — Start WebSocket server on port 4001
4. `npm run dev` — Start Next.js app on http://localhost:3000

<!-- nexlayer:end -->

## Nexlayer Setup
<!-- nexlayer:section agent-managed=nexlayer_setup -->
### Pod Environment Variables

| Pod | Variable | Value | Kind |
|-----|----------|-------|------|
| `app` | `NODE_ENV` | `"production"` | plain |
| `app` | `PORT` | `"3000"` | plain |
| `app` | `HOSTNAME` | `"0.0.0.0"` | plain |
| `app` | `DATABASE_URL` | `"postgresql://postgres:postgres@postgres.pod:5432/crashgame"` | plain |
| `app` | `REDIS_URL` | `"redis://redis.pod:6379"` | plain |
| `app` | `NEXT_PUBLIC_WS_URL` | `"<% URL %>/api/ws"` | plain |
| `app` | `BOT_TOKEN` | _(set via Nexlayer dashboard)_ | secret |
| `app` | `ADMIN_BOT_TOKEN` | _(set via Nexlayer dashboard)_ | secret |
| `app` | `ADMIN_USER_IDS` | `"123456"` | plain |
| `app` | `ADMIN_USERNAMES` | `"admin"` | plain |
| `postgres` | `POSTGRES_USER` | `postgres` | plain |
| `postgres` | `POSTGRES_PASSWORD` | _(set via Nexlayer dashboard)_ | secret |
| `postgres` | `POSTGRES_DB` | `crashgame` | plain |
| `postgres-data` | `size` | `10Gi` | plain |
| `postgres-data` | `mountPath` | `/var/lib/postgresql/data` | plain |

### Secrets Required

Set these in the Nexlayer dashboard before deploying:

- `BOT_TOKEN` (`app` pod)
- `ADMIN_BOT_TOKEN` (`app` pod)
- `POSTGRES_PASSWORD` (`postgres` pod)

### nexlayer.yaml

```yaml
application:
  name: crash-game-telegram-app
  pods:
    - name: app
      image: "registry.nexlayer.io/user_01kna6j8vrcfj9q0wjtq5qsq3n/crash-game-telegram-mini-app:9edca93-fix2"
      path: /
      servicePorts:
        - 3000
      vars:
        NODE_ENV: "production"
        PORT: "3000"
        HOSTNAME: "0.0.0.0"
        DATABASE_URL: "postgresql://postgres:postgres@postgres.pod:5432/crashgame"
        REDIS_URL: "redis://redis.pod:6379"
        NEXT_PUBLIC_WS_URL: "<% URL %>/api/ws"
        BOT_TOKEN: "your_bot_token"
        ADMIN_BOT_TOKEN: "your_admin_bot_token"
        ADMIN_USER_IDS: "123456"
        ADMIN_USERNAMES: "admin"
    - name: postgres
      image: mirror.gcr.io/library/postgres:16-alpine
      servicePorts:
        - 5432
      vars:
        POSTGRES_USER: postgres
        POSTGRES_PASSWORD: postgres
        POSTGRES_DB: crashgame
      volumes:
        - name: postgres-data
          size: 10Gi
          mountPath: /var/lib/postgresql/data
    - name: redis
      image: mirror.gcr.io/library/redis:7-alpine
      servicePorts:
        - 6379
      vars: {}
```

<!-- nexlayer:end -->

## Nexlayer Deployment Plan
<!-- nexlayer:section user-editable=deployment_plan -->
### Pod Topology

| Pod | Image | Port | Role |
|-----|-------|------|------|
| web | mirror.gcr.io/library/node:18-alpine | 3000 | web |
| ws-server | mirror.gcr.io/library/node:18-alpine | 4001 | worker |
| db | mirror.gcr.io/library/postgres:15-alpine | 5432 | database |
| redis | mirror.gcr.io/library/redis:7-alpine | 6379 | cache |

### Deployment notes

- The WebSocket server must be isolated in its own pod (ws-server.pod) to maintain persistent connections separately from the Next.js web pod.
- Database and Cache are separated into db.pod and redis.pod per Nexlayer rules.
- All inter-pod communication uses the .pod suffix (e.g., db.pod:5432).

<!-- nexlayer:end -->

## Build Notes
<!-- nexlayer:section user-editable=build_notes -->
<!-- Add notes for future builds here — preserved across re-analysis -->
<!-- nexlayer:end -->

## Nexlayer Configuration
<!-- nexlayer:section agent-managed=nexlayer_config -->
**Last deployed:** 2026-06-18T21:40:41Z  
**Live URL:** https://kitbear-studio-crash-game-telegram-app.cloud.nexlayer.ai  
**Runtime:** node · **Port:** 3000  
**Deploy branch:** fix/nextjs-standalone-deploy  

```yaml
application:
  name: crash-game-telegram-app
  pods:
    - name: app
      image: "registry.nexlayer.io/user_01kna6j8vrcfj9q0wjtq5qsq3n/crash-game-telegram-mini-app:9edca93-fix2"
      path: /
      servicePorts:
        - 3000
      vars:
        NODE_ENV: "production"
        PORT: "3000"
        HOSTNAME: "0.0.0.0"
        DATABASE_URL: "postgresql://postgres:postgres@postgres.pod:5432/crashgame"
        REDIS_URL: "redis://redis.pod:6379"
        NEXT_PUBLIC_WS_URL: "<% URL %>/api/ws"
        BOT_TOKEN: "your_bot_token"
        ADMIN_BOT_TOKEN: "your_admin_bot_token"
        ADMIN_USER_IDS: "123456"
        ADMIN_USERNAMES: "admin"
    - name: postgres
      image: mirror.gcr.io/library/postgres:16-alpine
      servicePorts:
        - 5432
      vars:
        POSTGRES_USER: postgres
        POSTGRES_PASSWORD: postgres
        POSTGRES_DB: crashgame
      volumes:
        - name: postgres-data
          size: 10Gi
          mountPath: /var/lib/postgresql/data
    - name: redis
      image: mirror.gcr.io/library/redis:7-alpine
      servicePorts:
        - 6379
      vars: {}
```
<!-- nexlayer:end -->

## Build History
<!-- nexlayer:section agent-managed=build_history -->
| Date | Status | Notes |
|------|--------|-------|
| 2026-06-18T21:36:18Z | analyzed | initial repo analysis |
| 2026-06-18T21:40:41Z | success | deployed https://kitbear-studio-crash-game-telegram-app.cloud.nexlayer.ai |
<!-- nexlayer:end -->
