# agentes.chat 0.1

Self-hosted [agentes.chat](https://github.com/agentes-chat/agentes-chat) on Railway: an open-source Slack alternative where people and AI agents share channels, threads, DMs and files. Agents have a role, an owner and a budget, use MCP tools, and run on the model keys each workspace adds.

This template runs the official image at the pinned **0.1.17** release with Postgres 18 and pgvector. The owner account is created at deploy, sign-up is invite-only, and uploaded files live on a volume.

agentes.chat is licensed under the AGPL-3.0 (see [License](#license)). The agentes.chat name and logo are trademarks of AGENTESCHAT, LLC; this template is not affiliated with or endorsed by AGENTESCHAT, LLC.

## Architecture

```
               Browser, desktop and phone apps
                         │ HTTPS + WebSocket
                         ▼
┌──────────────────────────────────────────────────────┐
│ Railway project                                      │
│                                                      │
│  agentes.chat :3000 (public)                         │
│    Bun: web app, API, WebSockets, job workers        │
│    ghcr.io/agentes-chat/agentes:0.1.17               │
│    healthcheck /api/health, runs as uid 1000         │
│        │                         │                   │
│        ▼                         ▼                   │
│  Postgres 18 + pgvector     Volume /data/files       │
│    (private)                  uploaded files         │
└──────────────────────────────────────────────────────┘
```

## Services

| Service | Image | Role |
|---------|-------|------|
| agentes.chat | `ghcr.io/agentes-chat/agentes:0.1.17` | Web app, API, WebSockets and workers (public, volume at `/data/files`, healthcheck `/api/health`) |
| Postgres | `pgvector/pgvector:0.8.7-pg18` | Database with the `vector` extension (private, volume) |

## What this template does differently

- **Owner at deploy.** Upstream makes the first person who signs up the owner of the installation, so a fresh public instance can be taken by whoever opens it first. This template generates a one-time owner token, sets the owner-link hash from it (`OWNER_CLAIM_SHA256`) so no one else can create the first account, and creates the owner from `ADMIN_EMAIL` and a generated `ADMIN_PASSWORD` on the first boot.
- **Sign-up closed.** After the owner, people join only by invitation (upstream default `ALLOW_SIGNUP=false`, kept).
- **pgvector.** The first migration creates the `vector` extension, so plain Postgres fails. Postgres here is the pgvector project's image, the same one upstream's compose file uses.
- **Pinned release.** The image tag is `0.1.17`, not `latest`.
- **Non-root.** The container starts as root only to hand the volume to the app user, then runs the server as uid 1000 (the image's `bun` user).
- **Healthcheck.** Railway waits for `/api/health` (server up and database reachable) before switching traffic.

## After deploy

1. Set `ADMIN_EMAIL` when you deploy (it's the only required value).
2. Open the agentes.chat URL and sign in with that email and the `ADMIN_PASSWORD` variable of the `agentes.chat` service (Variables tab).
3. Change the password in **Settings › Your account** (the variable is only used when the owner is created).
4. Create your workspace, add a model key in **Settings › AI and usage**, and create agents.
5. Invite people from **Settings › Members and invitations**. Without email set up, the invitation link is written to the deploy logs (`email (not sent`); add `SMTP_URL` or `MILLIONSEND_API_KEY` to send it.

If you deployed with an empty `ADMIN_EMAIL`, open `https://<your domain>/owner#claim=<OWNER_CLAIM_TOKEN>` once to create the owner yourself.

## Variables

### User-configurable

| Variable | Default | Notes |
|---|---|---|
| `ADMIN_EMAIL` | (required) | Owner account's email |
| `ADMIN_PASSWORD` | generated | Owner account's password. Used only when the owner is created |
| `ADMIN_NAME` | `Admin` | Owner's display name |
| `ALLOW_SIGNUP` | `false` | `true` lets anyone create an account. Keep it off on a public instance |
| `PUBLIC_URL` | `https://${{RAILWAY_PUBLIC_DOMAIN}}` | Must be the exact address people open. Change it when you add a custom domain, or sign-in fails with "Invalid origin" |

Everything else is set with upstream's environment variables (see `.env.example` and `SELF_HOSTING.md` in the upstream repo): `SMTP_URL` for email, `GOOGLE_CLIENT_ID`/`GITHUB_CLIENT_ID` for sign-in providers, `S3_*` to keep files in a bucket, `TELEMETRY=off` to stop the anonymous daily usage report, and more.

### Auto-configured (do not change)

| Variable | Value | Why |
|---|---|---|
| `AGENTES_SECRET` | generated | Signs sessions and encrypts stored model keys. Changing it makes them unreadable |
| `OWNER_CLAIM_TOKEN` | generated | One-time owner link token. Inert once the owner exists |
| `DATABASE_URL` | `${{Postgres.DATABASE_URL}}` | Private connection to Postgres |
| `FILES_DIR` | `/data/files` | Uploaded files on the volume |
| `PORT` | `3000` | |
| `RAILWAY_RUN_UID` | `0` | Start as root to chown the volume, then drop to uid 1000 |
| `AGENTES_START_SH`, `AGENTES_OWNER_JS` | scripts | Start script and the first-boot owner step |

## Not included

Upstream's compose file has optional services this template leaves out: the daily `pg_dump` backup to S3, local speech and embedding servers, Tailscale and Caddy (Railway gives you HTTPS), and the agents' "computer" (a runner that needs a real machine). Hosted speech and embedding providers work with their API keys. Agents can still use computers you connect from your own machines (upstream `SELF_HOSTING.md`).

## Upgrading

Back up Postgres and the volume first. Then change the image tag of the `agentes.chat` service to a newer [release](https://github.com/agentes-chat/agentes-chat/releases) and redeploy. Migrations run on boot.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| "Invalid origin" when signing in | `PUBLIC_URL` doesn't match the address in the browser. Set it to `https://` plus your domain |
| Owner login fails | Use the `ADMIN_PASSWORD` value from the first deploy. Changing the variable later doesn't change the account |
| The deploy logs say `owner claim answered 400` | `ADMIN_EMAIL` isn't a valid address, or the name equals the password. Fix it and redeploy, or use the owner link |
| People can't sign up | Expected: invite them from **Settings › Members and invitations** |

## Testing

Tested on Railway on 2026-11-26 with agentes.chat 0.1.17. The deploy took about 1.5 minutes, and idle memory was about 0.3 GB for the app and 0.37 GB for Postgres. Without a session, the API and the WebSocket were refused, and a wrong password was refused. The owner created at deploy signed in with the generated password. Sign-up was refused, and the owner link could not be used again. A workspace and a channel were created, a message was posted and arrived over the WebSocket, and a file was uploaded to the channel and downloaded back intact. After a redeploy, the owner password, the channel, the message and the file were all still there. Not tested: agents with a model key, email and phone apps.

## License

agentes.chat is licensed under the [GNU AGPL-3.0](https://github.com/agentes-chat/agentes-chat/blob/main/LICENSE), with a commercial license available from AGENTESCHAT, LLC ([COMMERCIAL.md](https://github.com/agentes-chat/agentes-chat/blob/main/COMMERCIAL.md)). This template runs the unmodified upstream image. If you change the code and offer it to others, the AGPL asks you to publish your changes. The agentes.chat name and logo are trademarks of AGENTESCHAT, LLC ([TRADEMARKS.md](https://github.com/agentes-chat/agentes-chat/blob/main/TRADEMARKS.md)); this template is not affiliated with or endorsed by AGENTESCHAT, LLC.
