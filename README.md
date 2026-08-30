# godex

**Drive the Codex CLI on your desktop from your phone.** godex puts a mobile web client in front of the Codex agent running on a Windows host, so a coding session you started at your desk keeps going from the couch, the car, or anywhere Tailscale reaches.

Codex is a terminal tool. That is fine until the useful moment is the one where you are not at the terminal: a long run finishing, a test failing, an idea worth queuing before you forget it. godex closes that gap without exposing anything to the public internet. The host stays on your tailnet, every request carries a bearer token, and the phone is a thin client over the same agent process you already trust.

What makes it more than a chat box:

- **Live run streaming.** Agent output arrives over SSE while it happens, with reconnect handling built for flaky mobile links and Caddy tuned to stop buffering the stream.
- **Real phone ergonomics.** Installable PWA with an offline shell, voice dictation on message inputs, and an Android share target so you can share a URL or a snippet straight into a draft.
- **Workspaces, not just conversations.** Each repo is a profile with its own test command, notification policy, and default thread, plus git status/diff and test runs on demand from the phone.
- **Repo bootstrap from the couch.** `POST /workspaces/bootstrap` scaffolds a new repo from a template, or asks Codex to pick one from a plain-English description.
- **Restartable by design.** The server runs under PM2 and can rebuild and restart itself from a button in the UI, so shipping a change to godex does not mean walking back to the desk.

Built as a pnpm monorepo: a Fastify server that proxies the Codex app-server, a Vite PWA, and a shared TypeScript types package.

## Setup

1) Install dependencies

```
pnpm install
```

2) Create `.env` at repo root

```
SERVER_HOST=0.0.0.0
SERVER_PORT=6969

UI_HOST=0.0.0.0
UI_PORT=5174

CODEX_RELAY_TOKEN=change-me
```

Notes:
- For a single-port entrypoint later, set `SERVER_PORT=7777` and use that in your phone URL.
- `CODEX_RELAY_TOKEN` is required for every API call and SSE stream.

## Dev

Run both apps (server + UI dev server):

```
pnpm dev
```

Open UI:

```
http://central-command:5174/ui?token=YOUR_TOKEN
```

If you changed server port, add `serverPort=7777`:

```
http://central-command:5174/ui?token=YOUR_TOKEN&serverPort=7777
```

## Build + Start

```
pnpm build
pnpm start
```

If the UI has been built, the server will serve it at:

```
http://central-command:SERVER_PORT/ui?token=YOUR_TOKEN
```

If UI assets are not built, use the Vite dev server as described above.

## Run with PM2 (recommended for reliable restarts)

Run the server under PM2 so the UI restart button can rebuild and restart it.

Initial start (after a build):

```
pnpm build
pm2 start "P:\software\godex\apps\server\dist\index.js" --name godex --cwd "P:\software\godex\apps\server"
pm2 save
```

Stop / start / restart:

```
pm2 stop godex
pm2 start godex
pm2 restart godex
```

Restart via API (the UI button uses this):

```
POST /diag/restart
```

Notes:
- The restart endpoint runs `pnpm build` then `pm2 restart godex`.
- Logs go to `.godex/restart.log`.
- The API requires `Authorization: Bearer <CODEX_RELAY_TOKEN>`.

## Caddy (HTTPS + reverse proxy)

`start-caddy.cmd` must be running in a separate terminal during normal use.

## PWA + dictation + share

- Install: open the UI in Chrome (Android) and use the browser menu "Install app".
- Offline: the UI shell loads from cache and shows an "Offline / Server unreachable" banner when the server is down.
- Dictation: tap the mic button next to message inputs (Chrome only; requires mic permission).
- Share sheet: from Android, Share text or a URL to "godex" to create a draft message.

Notes:
- Start the backend before using the UI: run `pnpm start`.
- If using HTTPS via Caddy, run `caddy run --config P:\software\godex\caddy\Caddyfile` in a separate terminal.
- For SSE stability, add no-buffer headers in Caddy (example below).
- The app still needs a valid token in localStorage. If you have not set one, open the UI once with `?token=...` first.
- Share drafts are stored locally and survive refresh until sent or cleared.

Caddy SSE headers example:
```
central-command:443 {
  tls internal

  @sse path /runs/*/stream
  header @sse {
    Cache-Control "no-cache"
    X-Accel-Buffering "no"
  }

  reverse_proxy 127.0.0.1:7777
}

http://central-command {
  redir https://{host}{uri}
}
```

## Concepts

- **Workspaces**: repo profiles (not conversations). Fields include `title`, `repo_path`, `notify_policy`, `default_thread_id`, and `test_command_override`.
- **Threads**: Codex app-server conversations. We store local metadata (title override, pinned, archived) and attachments to workspaces.

## API requirements

- Auth: `Authorization: Bearer <CODEX_RELAY_TOKEN>` on every request.
- SSE: `/runs/:id/stream` accepts `?token=<CODEX_RELAY_TOKEN>` (EventSource cannot send headers).

## Workspaces API

- `GET /workspaces`
- `POST /workspaces` `{ repo_path, title? }`
- `GET /workspaces/:id`
- `PATCH /workspaces/:id` `{ title?, notify_policy?, default_thread_id?, test_command_override? }`
- `DELETE /workspaces/:id`
- `POST /workspaces/:id/threads` `{ thread_id }`
- `DELETE /workspaces/:id/threads/:thread_id`
- `POST /workspaces/:id/git/status`
- `POST /workspaces/:id/git/diff`
- `POST /workspaces/:id/test`
- `POST /workspaces/:id/runs/clear`
- `POST /workspaces/:id/open-folder`
- `POST /workspaces/:id/open-code`

## New Repo bootstrap

- Requires `strap` on PATH.
- Optional env: `GODEX_DEFAULT_REPO_ROOT` sets the default repo root used by the bootstrap endpoint.
- When `template` is `auto`, the server asks Codex (strap-bootstrapper skill) to suggest a template.
- If suggestions are ambiguous, you can choose `blank` to create an empty repo (folder + git init).

Endpoint:

```
POST /workspaces/bootstrap
```

Body:

```
{
  "name": "my-new-repo",
  "path": "P:\software",
  "template": "mono" | "service" | "web" | "python" | "blank" | "auto",
  "description": "optional description used for auto",
  "start": false
}
```

Example:

```
curl -X POST http://central-command:7777/workspaces/bootstrap   -H "Authorization: Bearer YOUR_TOKEN"   -H "Content-Type: application/json"   -d '{"name":"demo","template":"mono","path":"P:\software"}'
```

## Threads (Codex app-server)

- `GET /threads` (merged list: remote threads + local meta + attached workspace ids)
- `GET /threads/:thread_id`
- `POST /threads/:thread_id/message` `{ text, workspace_id? }`
- `POST /threads/create` (best-effort thread/create)
- `GET /threads/meta`
- `PATCH /threads/:thread_id/meta` `{ title_override?, pinned?, archived? }`

Notes:
- The server spawns `codex app-server` automatically (requires `codex` on PATH).
- Optional: set `CODEX_BIN` to override the binary used for spawning codex.
- Optional: set `GODEX_APP_SERVER_CWD` to control the app-server working directory.
- Thread detail view: `/ui/t/:thread_id`.

Diagnostics:
- `GET /diag/codex` shows the spawn config and `codex --version` output.
- `GET /health` includes workspace/thread counts and app-server state.
- `pnpm smoke` calls `/diag/codex` and fails if codex cannot execute.

## Optional notifications

Set both `NTFY_URL` and `NTFY_TOPIC` to send a short notification when a run ends in `failed` or `needs_input`.

```
NTFY_URL=https://ntfy.sh
NTFY_TOPIC=godex
```
