---
name: weflow
description: Read and monitor WeChat (微信) data via WeFlow's local HTTP API — sessions, messages, contacts, group members, Moments, media, SSE push. Trigger on any WeFlow or WeChat/微信 request.
---

# WeFlow HTTP API

Local HTTP wrapper around a connected WeChat database. Default base `http://127.0.0.1:5031`; the user can override via `WEFLOW_BASE_URL`.

## Token

`WEFLOW_API_KEY` lives in `.env`. Treat it as a secret:

- Never read, cat, print, or echo `.env` or `$WEFLOW_API_KEY` — that includes `echo`, `printenv`, copying it into a message, or writing it to any file.
- Pass it to curl through the shell only. The substitution happens at exec time and never surfaces.

Standard request pattern:

```bash
set -a; . ./.env; set +a
curl -sS -H "Authorization: Bearer $WEFLOW_API_KEY" \
  "${WEFLOW_BASE_URL:-http://127.0.0.1:5031}/api/v1/<endpoint>"
```

Each `Bash` call is a fresh shell, so include the loader (or chain with `&&`) every time. `set -a; . ./.env; set +a` handles plain `KEY=value` lines; if it chokes on exotic values, fall back to `export $(grep -v '^\s*#' .env | grep -v '^\s*$' | xargs)`.

Don't override the user's `http_proxy` / `https_proxy` settings — they may have configured a proxy precisely because WeFlow lives behind one. Only consider `--noproxy '*'` as a deliberate diagnostic when a misconfigured global proxy is interfering, and only with the user's awareness. Likewise don't use `curl -v` on authenticated endpoints — verbose mode dumps the bearer header into stderr/scrollback. Debug connectivity against `/health` (no auth needed) instead.

On `401`/`403`, do **not** print the token. Confirm `.env` has the key, the WeFlow app's `API 服务` toggle is on, and `WEFLOW_BASE_URL` (if set) points at the right instance.

## Endpoints

Base: `${WEFLOW_BASE_URL:-…}/api/v1`. All require `Authorization: Bearer $WEFLOW_API_KEY` except `/health`.

| Path | Use |
| --- | --- |
| `GET /health` | Connectivity (no auth) |
| `GET /api/v1/push/messages` | New-message SSE push |
| `GET\|POST /api/v1/messages` | Chat history for one talker |
| `GET\|POST /api/v1/sessions` | All sessions (groups + privates) |
| `GET /api/v1/sessions/:id/messages` | ChatLab Pull (paged) |
| `GET\|POST /api/v1/contacts` | Contact list |
| `GET\|POST /api/v1/group-members` | Members of one group |
| `GET /api/v1/sns/timeline` | Moments timeline |
| `POST /api/v1/sns/export` | Export Moments to disk |
| `GET /api/v1/media/{path}` | Download exported media file |

Other Moments routes: `sns/usernames`, `sns/export/stats`, `sns/media/proxy`, `sns/block-delete/{status,install,uninstall}`, `DELETE sns/post/:id`. Full parameter and response schemas in `references/api.md` — read it when you need fields beyond the cheatsheet.

## Recipes

`talker` is the session ID — `wxid_xxx` for privates, `xxx@chatroom` for groups; both work as-is in a quoted curl URL. To pick groups out of `/sessions`, filter by `username` ending in `@chatroom` rather than `type` — the `type` field is dataset-dependent and may report `0` for groups on some WeFlow installs even though the docs describe `2` as the group code.

Add `start=YYYYMMDD`/`end=YYYYMMDD` (or unix timestamps) for date range. `chatlab=1` switches the response to ChatLab format. `media=1` exports image/voice/video/emoji to disk and returns URLs you can fetch from `/api/v1/media/{path}`.

**Last 30 messages from a session**

```bash
curl -sS -H "Authorization: Bearer $WEFLOW_API_KEY" \
  --get "${WEFLOW_BASE_URL:-http://127.0.0.1:5031}/api/v1/messages" \
  --data-urlencode "talker=xxx@chatroom" \
  --data-urlencode "limit=30" | jq
```

**Group members with message counts**

```bash
curl -sS -H "Authorization: Bearer $WEFLOW_API_KEY" \
  --get "${WEFLOW_BASE_URL:-http://127.0.0.1:5031}/api/v1/group-members" \
  --data-urlencode "chatroomId=xxx@chatroom" \
  --data-urlencode "includeMessageCounts=1" | jq
```

**SSE push subscription**

```bash
curl -N -sS -H "Authorization: Bearer $WEFLOW_API_KEY" \
  "${WEFLOW_BASE_URL:-http://127.0.0.1:5031}/api/v1/push/messages" \
  | grep --line-buffered -E '^(event|data):'
```

`-N` disables curl buffering. Server-side requires both `API 服务` and `主动推送` toggles. If the server returns `{"error":"Message push is disabled"}`, the second toggle is off.

**POST body alternative**

For requests with many fields or awkward characters, POST JSON instead of `--get`:

```bash
curl -sS -X POST -H "Authorization: Bearer $WEFLOW_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"talker":"xxx@chatroom","limit":50,"chatlab":true}' \
  "${WEFLOW_BASE_URL:-http://127.0.0.1:5031}/api/v1/messages" | jq
```

## Output handling

For large responses pipe through narrowing `jq` selectors before showing the user — e.g. `jq '.messages[] | {createTime, senderUsername, content}'`. If they want the full payload, `-o response.json` and tell them the path rather than pasting raw JSON.

## Troubleshooting

- **Connection refused** — WeFlow not running, or `API 服务` off, or `WEFLOW_BASE_URL` wrong. Ask before changing the URL.
- **401 / 403** — Token mismatch. Don't print the token; ask the user to verify it in WeFlow settings.
- **404 on `/api/v1/media/...`** — Media not yet exported. Re-run the originating call with `media=1`.
- **SSE silent** — `主动推送` disabled, or no new messages arrived in the window.
- **Token leaked accidentally** — Tell the user, recommend rotating in WeFlow settings, update `.env`.
