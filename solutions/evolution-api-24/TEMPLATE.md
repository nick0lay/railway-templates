# Deploy and Host Evolution API 2.4 on Railway

Evolution API is an open-source REST API for WhatsApp. You connect a number by scanning a QR code, like WhatsApp Web, with no Meta Business approval, then send and receive messages, media and group events over HTTP and webhooks. It integrates with n8n, Typebot, Chatwoot, Dify and OpenAI.

## About Hosting Evolution API

Evolution API is a Node.js service that keeps WhatsApp sessions open and exposes them as a REST API with a web manager. It stores instances, sessions, messages and contacts in PostgreSQL and uses Redis as a cache. It needs a public HTTPS URL for its manager and webhook links, and a global API key that protects every endpoint.

From version 2.4, each Evolution API server must be activated with a free license from the Evolution project before its API answers. This template asks for your email at deploy time and uses it to activate the server automatically when that email is already registered. Otherwise you activate it once in the browser after deploy.

## Common Use Cases

- WhatsApp chatbots and AI agents with n8n, Typebot, Dify or OpenAI
- Customer support on WhatsApp through Chatwoot
- Order confirmations, reminders and alerts from your own apps
- Receiving WhatsApp messages in your backend through webhooks
- Running several WhatsApp numbers from one API

## Dependencies for Evolution API Hosting

- PostgreSQL 18
- Redis 8

### Deployment Dependencies

- Evolution API: https://github.com/evolution-foundation/evolution-api
- Documentation: https://doc.evolution-api.com
- Image: https://hub.docker.com/r/evoapicloud/evolution-api

### Implementation Details

**What you set:** `EVOLUTION_OPERATOR_EMAIL`, the email for your free Evolution API license. The API key is generated.

**After deploy:**

1. Activate the license, once:
   - If your email is already registered with Evolution, the server activates itself at start. The log says "License activated automatically via EVOLUTION_OPERATOR_EMAIL".
   - Otherwise open `https://your-domain/manager/login` and sign up with the same email (magic link, Google or GitHub). The license is free, has no limits and is saved in PostgreSQL, so restarts and redeploys stay activated.
   - Until then the API answers `503 LICENSE_REQUIRED`. The service itself is running; check with `https://your-domain/license/status`.
2. Copy `AUTHENTICATION_API_KEY` from the Evolution API service variables.
3. Open `https://your-domain/manager` and log in with your domain and the API key.
4. Create an instance (Baileys), then scan its QR code in WhatsApp under Settings → Linked devices.
5. Send messages with the API, using the `apikey` header:

```bash
curl -X POST "https://your-domain/message/sendText/INSTANCE" \
  -H "apikey: YOUR_API_KEY" -H "content-type: application/json" \
  -d '{"number":"PHONE_WITH_COUNTRY_CODE","text":"Hello from Railway"}'
```

**This template:**

- Pins Evolution API 2.4.0, PostgreSQL 18 and Redis 8.12
- Asks for the license email at deploy and activates headless when the licensing server knows it
- Generates a 64-character global API key; every business endpoint requires it
- Stores WhatsApp sessions in PostgreSQL, not Redis, so a restart doesn't log your numbers out
- Saves messages, message updates, contacts, chats, labels and history (`DATABASE_SAVE_*`), so the find endpoints and the manager's chat view have data
- Keeps instance tokens and integration secrets out of `fetchInstances` (the 2.4 default)
- Sets `SERVER_URL` to your Railway domain for webhook and media links
- Keeps PostgreSQL and Redis private, with volumes for both and for `/evolution/instances`
- Turns usage telemetry off and sets the time zone to UTC
- Checks health on `/` and restarts on failure

**Notes:** the license check sends a heartbeat to the Evolution licensing server every few minutes; this can't be turned off in 2.4. If you want no account and no licensing server, use our Evolution API 2.3 (no activation) template instead. If you add a custom domain, set `SERVER_URL` to it. WhatsApp may ban numbers that send bulk or unsolicited messages. Evolution API is not affiliated with WhatsApp or Meta.

## Why Deploy Evolution API on Railway?

Railway is a singular platform to deploy your infrastructure stack. Railway will host your infrastructure so you don't have to deal with configuration, while allowing you to vertically and horizontally scale it.

By deploying Evolution API on Railway, you are one step closer to supporting a complete full-stack application with minimal burden. Host your servers, databases, AI agents, and more on Railway.
