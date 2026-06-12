# Nexlayer — Crash-Game-Telegram-Mini-App

<!-- nexlayer:meta version=1 analyzed=2026-06-12T19:47:55Z repo=https://github.com/KatieHarris2397/Crash-Game-Telegram-Mini-App branch=fix/nextjs-standalone-deploy -->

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
A Telegram Mini App featuring a 'Crash' gambling game (Aviator analog) with TON wallet integration, utilizing a real-time WebSocket server for game synchronization and PostgreSQL for user balance and history management.
<!-- nexlayer:end -->

## Technology Stack
<!-- nexlayer:section agent-managed=tech_stack -->
| Name | Kind | Version | Detected From |
|------|------|---------|---------------|
| Next.js | framework | 15.2.4 | package.json |
| Node.js | language | 18 | Dockerfile |
| PostgreSQL | database | 15 | docker-compose.yml |
| Redis | infra | 7 | docker-compose.yml |
| Prisma | tool | 6.9.0 | package.json |
| Phaser 3 | framework | 3 | README.md |
<!-- nexlayer:end -->

## Repository Structure
<!-- nexlayer:section agent-managed=structure_map -->
- app/ — Next.js App Router pages and components
- server/ — WebSocket server implementation
- prisma/ — Database schema and migrations
- public/ — Static assets for the game
- components/ — UI components using Radix UI and Tailwind
<!-- nexlayer:end -->

## External Services Required
<!-- nexlayer:section agent-managed=external_deps -->
Services that must be configured separately (not deployed by Nexlayer):

- Telegram Bot API (BOT_TOKEN)
- TON Connect (Blockchain Wallet)
- Telegram Web App SDK
<!-- nexlayer:end -->

## Local Development Setup
<!-- nexlayer:section user-editable=local_setup -->
### Prerequisites

- Node.js >= 18
- npm
- PostgreSQL
- Redis

### Environment variables

Copy `.env.example` to `.env.local` and fill in:

```
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/crash_game
REDIS_URL=redis://localhost:6379
NEXT_PUBLIC_WS_URL=ws://localhost:4001
BOT_TOKEN=your_bot_token
ADMIN_BOT_TOKEN=your_admin_bot_token
```

### Steps

1. `npm install` — Install project dependencies
2. `npx prisma migrate dev` — Initialize and run database migrations
3. `npm run ws` — Start the WebSocket game server on port 4001
4. `npm run dev` — Start Next.js frontend on http://localhost:3000

<!-- nexlayer:end -->

## Nexlayer Setup
<!-- nexlayer:section agent-managed=nexlayer_setup -->
### Pod Environment Variables

| Pod | Variable | Value | Kind |
|-----|----------|-------|------|
| `web` | `value` | `production` | plain |
| `web` | `value` | `"1"` | plain |
| `web` | `value` | `<postgres-connection-string>` | plain |
| `web` | `value` | `<redis-connection-string>` | plain |

### nexlayer.yaml

```yaml
application:
  name: crash-game-telegram-mini-app
  pods:
    - name: web
      image: <registry>/crash-game-web:latest
      path: /
      servicePorts:
        - 3000
      vars:
        - key: NODE_ENV
          value: production
        - key: NEXT_TELEMETRY_DISABLED
          value: "1"
        - key: DATABASE_URL
          value: <postgres-connection-string>
        - key: REDIS_URL
          value: <redis-connection-string>
```

<!-- nexlayer:end -->

## Nexlayer Deployment Plan
<!-- nexlayer:section user-editable=deployment_plan -->
### Pod Topology

| Pod | Image | Port | Role |
|-----|-------|------|------|
| frontend | mirror.gcr.io/library/node:18-alpine | 3000 | web |
| websocket | mirror.gcr.io/library/node:18-alpine | 4001 | worker |
| postgres | mirror.gcr.io/library/postgres:15-alpine | 5432 | database |
| redis | mirror.gcr.io/library/redis:7-alpine | 6379 | cache |

### Inter-pod environment variables

- `frontend` pod: `DATABASE_URL=${postgres:5432}`
- `frontend` pod: `REDIS_URL=${redis:6379}`
- `frontend` pod: `NEXT_PUBLIC_WS_URL=ws://${websocket:4001}`
- `websocket` pod: `DATABASE_URL=${postgres:5432}`
- `websocket` pod: `REDIS_URL=${redis:6379}`

### Deployment notes

- Separated Next.js frontend and WebSocket server into distinct pods to comply with 'One Service Per Pod' rule.
- All inter-pod communication is handled via ${podName:port} syntax.
- Database and Cache are isolated in their own pods.
- Images are mapped to mirror.gcr.io to avoid Docker Hub namespacing failures.

<!-- nexlayer:end -->

## Build Notes
<!-- nexlayer:section user-editable=build_notes -->
<!-- Add notes for future builds here — preserved across re-analysis -->
<!-- nexlayer:end -->

## Nexlayer Configuration
<!-- nexlayer:section agent-managed=nexlayer_config -->
**Last deployed:** 2026-06-12T19:53:00Z  
**Live URL:** https://crash-game-telegram-mini-app.nexlayer.ai  
**Runtime:**  · **Port:** auto-detected  
**Deploy branch:** fix/nextjs-standalone-deploy  

```yaml
application:
  name: crash-game-telegram-mini-app
  pods:
    - name: web
      image: <registry>/crash-game-web:latest
      path: /
      servicePorts:
        - 3000
      vars:
        - key: NODE_ENV
          value: production
        - key: NEXT_TELEMETRY_DISABLED
          value: "1"
        - key: DATABASE_URL
          value: <postgres-connection-string>
        - key: REDIS_URL
          value: <redis-connection-string>
```
<!-- nexlayer:end -->

## Build History
<!-- nexlayer:section agent-managed=build_history -->
| Date | Status | Notes |
|------|--------|-------|
| 2026-06-12T19:47:55Z | analyzed | initial repo analysis |
| 2026-06-12T19:53:00Z | success | deployed https://crash-game-telegram-mini-app.nexlayer.ai |
<!-- nexlayer:end -->
