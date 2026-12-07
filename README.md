# Kie.ai MCP connector for Claude

A small remote [MCP](https://modelcontextprotocol.io) server that connects Claude to the
[Kie.ai](https://kie.ai) API, so you can generate and edit images straight from a chat
("make a 1200x628 banner with...") instead of copying prompts into another tab.

Kie.ai gives one API for many image models (Flux Kontext, GPT-Image, Nano Banana,
Midjourney, Grok Imagine and more). This server exposes them to Claude as tools.

*Документация на български: [README.bg.md](README.bg.md)*

## Tools

The server speaks MCP over streamable HTTP and exposes 5 tools:

| Tool | What it does |
|---|---|
| `kie_generate_image` | Main tool for banners and ads. Uses `flux1-kontext` by default (text-to-image, or editing a photo via `inputImageUrl`), waits for the result and returns a direct image URL. |
| `kie_generate_image_gpt4o` | Same, via Kie.ai's separate GPT-Image (gpt4o-image) endpoint. Good for photorealistic shots or banners with a lot of text. |
| `kie_create_task` | Generic: starts a task for **any** model in the Kie.ai catalog, given its `model` slug and input fields from [docs.kie.ai](https://docs.kie.ai). |
| `kie_get_task_status` | Checks the status of a task started with `kie_create_task`. |
| `kie_get_gpt4o_task_status` | Checks the status of a task started with `kie_generate_image_gpt4o`. |

## Security

- **Shared secret** (`MCP_SHARED_SECRET`): every request must carry
  `Authorization: Bearer <secret>`, so someone who finds your server URL can't spend your
  Kie.ai credits.
- **Host allowlist** (`ALLOWED_HOSTS`): requests are only accepted for your server's own
  hostname.

## Setup

### 1. Get a Kie.ai API key

Go to https://kie.ai/api-key and copy your key.

### 2. Create a shared secret

Any long random string works, for example:

```
openssl rand -hex 24
```

### 3. Deploy

The easiest option is [Render](https://render.com) (free tier, browser only):

1. Fork this repository (or upload the files to a new GitHub repository).
2. On Render: **New → Web Service** → pick the repository.
3. Settings:
   - **Runtime**: Node
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `npm start`
   - **Instance Type**: Free
4. Under **Environment**, add:
   - `KIE_AI_API_KEY`: your key from step 1
   - `MCP_SHARED_SECRET`: your secret from step 2
   - `ALLOWED_HOSTS`: `<name>.onrender.com`. Render shows the exact address after the
     first deploy; fill it in then and run **Manual Deploy** again.
5. Your MCP endpoint is `https://<name>.onrender.com/mcp`.

It's a plain Node.js app with a `Dockerfile`, so Railway, Fly.io or your own VPS work too.
Just set `KIE_AI_API_KEY`, `MCP_SHARED_SECRET` and `ALLOWED_HOSTS`.

> Note: Render's free tier puts the service to sleep when idle, so the first call after a
> pause can take 30–50 seconds. That's expected.

### 4. Add it to Claude

**Settings → Connectors → Add custom connector**:

- **URL**: `https://<name>.onrender.com/mcp`
- If the UI offers header-based authentication, choose it and set
  `Authorization` = `Bearer <your MCP_SHARED_SECRET>`. If that option isn't available on
  your plan, you can connect without it; security then relies on your URL staying private.

Custom connectors are tied to your account, so the tools work in Claude on the web,
desktop and mobile.

### 5. Try it

Ask Claude something like:

> Generate a 1200x628 banner that says "-30% this week" with a bright gradient, using Kie.ai

## Local development

```
npm install
npm run build
KIE_AI_API_KEY=... MCP_SHARED_SECRET=testsecret npm start
```

The server listens on `http://localhost:3000/mcp`. See `env.example` for all settings.

**Requirements:** Node.js 18+.

## License

[MIT](LICENSE)
