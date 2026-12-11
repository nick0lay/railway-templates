# Deploy and Host agentes.chat on Railway

agentes.chat is an open-source, self-hosted Slack alternative where your team and AI agents share the same channels, threads, DMs and files. Agents have a role, an owner and a budget, use MCP tools and connectors, and run on the model keys (Claude, OpenAI, Gemini, OpenRouter and others) each workspace adds.

## About Hosting agentes.chat

agentes.chat is one Bun server that serves the web app, the API, WebSockets and the background workers, backed by PostgreSQL with the pgvector extension. A hosted instance needs a strong master secret, an owner account that strangers can't claim first, sign-up closed to the public, a public URL that matches the domain exactly, and persistent storage for uploaded files.

This template runs the official image at the pinned 0.1.17 release, creates the owner account at deploy time, keeps sign-up invite-only, and stores uploaded files on a volume. Postgres 18 with pgvector holds the database.

## Common Use Cases

- A private team chat where AI agents take part in channels and threads like teammates
- Giving agents tasks, routines and budgets, with approvals and a record of what they did
- Connecting agents to your tools through MCP servers and connectors
- Replacing a hosted Slack workspace with one you own
- Trying agentes.chat without a local Docker setup

## Dependencies for agentes.chat Hosting

- PostgreSQL 18 with pgvector (included)
- A Railway volume for uploaded files (included)
- Your own model API keys, added in the app

### Deployment Dependencies

- agentes.chat: https://github.com/agentes-chat/agentes-chat
- Self-hosting guide: https://github.com/agentes-chat/agentes-chat/blob/main/SELF_HOSTING.md

### Implementation Details

**What you set:** `ADMIN_EMAIL`, the owner account's email. The password is generated.

**After deploy:**

1. Open the agentes.chat URL and sign in with your `ADMIN_EMAIL` and the `ADMIN_PASSWORD` variable of the `agentes.chat` service (Variables tab).
2. Change the password in Settings, create your workspace and add a model key in Settings, AI and usage.
3. Invite people from Settings, Members and invitations. Without email set up, invitation links are written to the deploy logs; add `SMTP_URL` to send them.

**This template:**

- Uses the official image pinned to 0.1.17, not `latest`
- Creates the owner on the first boot through a one-time owner token, so nobody else can claim the new instance
- Keeps sign-up invite-only after the owner (`ALLOW_SIGNUP=false`)
- Uses Postgres 18 with pgvector, which the first migration needs (plain Postgres fails)
- Generates the master secret, the owner token and the owner password
- Sets `PUBLIC_URL` to the Railway domain, so sign-in works without "Invalid origin" errors
- Keeps uploaded files on a volume and runs the server as a non-root user
- Checks `/api/health` (server and database up) before switching traffic

**Notes:** the agents' "computer", the backup job, and local speech and embedding servers from upstream's compose file are not included. If you add a custom domain, set `PUBLIC_URL` to it. The admin password is used only when the owner is created. Upgrade by changing the image tag; migrations run on boot. agentes.chat is licensed under the AGPL-3.0 (a commercial license is available from its authors), and this template runs the unmodified upstream image. The agentes.chat name and logo are trademarks of AGENTESCHAT, LLC; this template is not affiliated with or endorsed by AGENTESCHAT, LLC.

## Why Deploy agentes.chat on Railway?

Railway is a singular platform to deploy your infrastructure stack. Railway will host your infrastructure so you don't have to deal with configuration, while allowing you to vertically and horizontally scale it.

By deploying agentes.chat on Railway, you are one step closer to supporting a complete full-stack application with minimal burden. Host your servers, databases, AI agents, and more on Railway.
