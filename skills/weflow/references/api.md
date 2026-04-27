# WeFlow API Reference

Detailed parameter and response schemas. The main `SKILL.md` covers the common recipes; consult this file for the full surface area.

## Auth

All `/api/v1/*` endpoints require the token. Three transport options:

1. `Authorization: Bearer <token>` header — preferred.
2. `?access_token=<token>` query string — recommended for SSE.
3. `{"access_token": "<token>"}` in JSON body — POST only.

`/health` and `/api/v1/health` are public.

## 1. Health

`GET /health` → `{"status":"ok"}`. Mirror at `/api/v1/health`.

## 2. SSE push — `GET /api/v1/push/messages`

Long-lived `text/event-stream` connection. Events:

- `message.new` — new received message
- `message.revoke` — sender revoked a message

Event JSON fields: `event`, `sessionId`, `sessionType`, `rawid`, `avatarUrl`, `sourceName`, `groupName` (group only), `content`, `timestamp` (sec).

Dedupe on `event + rawid`. Server-side requires both `API 服务` and `主动推送` toggles.

## 3. Messages — `GET|POST /api/v1/messages`

| Param | Type | Required | Notes |
| --- | --- | --- | --- |
| `talker` | string | yes | Session ID — `wxid_xxx` private, `xxx@chatroom` group |
| `limit` | number | no | Default 100, range 1–10000 |
| `offset` | number | no | Default 0 |
| `start` | string | no | `YYYYMMDD` or unix timestamp |
| `end` | string | no | Same; bare `YYYYMMDD` extends to 23:59:59 |
| `keyword` | string | no | Filter on display text |
| `chatlab` | string | no | `1`/`true` → ChatLab format |
| `format` | string | no | `json` or `chatlab` |
| `media` | string | no | `1`/`true` → export media + return URLs (alias `meiti`) |
| `image` | string | no | When `media=1` (alias `tupian`) |
| `voice` | string | no | When `media=1` (alias `vioce`) |
| `video` | string | no | When `media=1` |
| `emoji` | string | no | When `media=1` |

**JSON response top-level**: `success`, `talker`, `count`, `hasMore`, `media.{enabled,exportPath,count}`, `messages[]`.

**Per-message fields**: `localId`, `serverId`, `localType`, `createTime`, `isSend`, `senderUsername`, `content`, `rawContent`, `parsedContent`, `mediaType`, `mediaFileName`, `mediaUrl`, `mediaLocalPath`.

**ChatLab response**: `chatlab.{version,exportedAt,generator}`, `meta.{name,platform,type,groupId,groupAvatar,ownerId}`, `members[].{platformId,accountName,groupNickname,avatar}`, `messages[].{sender,accountName,groupNickname,timestamp,type,content,platformMessageId,mediaPath}`. Group nickname falls back when source data is missing.

## 4. Sessions — `GET|POST /api/v1/sessions`

Params: `keyword`, `limit` (default 100).

Response: `success`, `count`, `sessions[].{username,displayName,type,lastTimestamp,unreadCount}`. `type` is the WeChat numeric type (2 = group).

### 4.1 ChatLab session list — `?format=chatlab`

Response: `sessions[].{id,name,platform,type,messageCount,lastMessageAt}` where `type` is `group`/`private`. `messageCount` is approximate.

### 4.2 ChatLab pull — `GET /api/v1/sessions/:id/messages`

Path `:id` = session ID. Params:

| Param | Type | Notes |
| --- | --- | --- |
| `since` | number | Sec timestamp lower bound |
| `end` | number | Sec timestamp upper bound |
| `limit` | number | Default & max 5000 |
| `offset` | number | Default 0 |

Response: standard ChatLab JSON plus a `sync` block: `hasMore`, `nextSince`, `nextOffset`, `watermark`. Loop until `hasMore=false`, advancing with `nextSince` + `nextOffset`.

ChatLab integration: in ChatLab settings, set `baseUrl=http://127.0.0.1:5031/api/v1` and use the WeFlow token.

## 5. Contacts — `GET|POST /api/v1/contacts`

Params: `keyword` (matches username/nickname/remark/displayName), `limit`.

Response: `contacts[].{username,displayName,remark,nickname,alias,avatarUrl,type}`.

## 6. Group members — `GET|POST /api/v1/group-members`

| Param | Required | Notes |
| --- | --- | --- |
| `chatroomId` | yes | Alias: `talker` |
| `includeMessageCounts` | no | `1`/`true`; alias `withCounts` |
| `forceRefresh` | no | `1`/`true` skips in-memory cache |

Response: `success`, `chatroomId`, `count`, `fromCache`, `updatedAt`, `members[].{wxid,displayName,nickname,remark,alias,groupNickname,avatarUrl,isOwner,isFriend,messageCount}`.

Fields:
- `displayName` — current in-app primary name.
- `groupNickname` — per-group nickname (may be empty).
- `remark` — your remark for the contact.
- `alias` — WeChat ID.

## 7. Moments (SNS)

### 7.1 Timeline — `GET /api/v1/sns/timeline`

| Param | Type | Notes |
| --- | --- | --- |
| `limit` | number | Default 20, range 1–200 |
| `offset` | number | Default 0 |
| `usernames` | string | Comma-separated wxids |
| `keyword` | string | Body keyword filter |
| `start` / `end` | string | `YYYYMMDD` or sec/ms timestamp |
| `media` | number | Default 1 — return resolvable media URLs |
| `replace` | number | Default 1 — overwrite `media[].url/thumb` with resolved URLs |
| `inline` | number | Default 0 — return `data:` URLs (heavy) |

Media object fields when `media=1`:
- `url` / `thumb` — primary; with `replace=1` already resolved.
- `rawUrl` / `rawThumb` — original WeChat URLs.
- `proxyUrl` / `proxyThumbUrl` — proxied via WeFlow.
- `resolvedUrl` / `resolvedThumbUrl` — final usable URL (may be `data:` if `inline=1`).
- `token` / `key` / `encIdx` — decryption params; usually leave alone, only needed if calling `/sns/media/proxy` manually.
- `livePhoto` — live-photo video part with its own `url/thumb/raw*/proxy*/resolved*`.

When `media=0`, only original `url/thumb` plus source fields (`key/token/encIdx`) are returned.

### 7.2 Authors — `GET /api/v1/sns/usernames`

Returns the list of wxids that have posted Moments.

### 7.3 Export stats — `GET /api/v1/sns/export/stats`

Param `fast=1` uses cached counts.

### 7.4 Media proxy — `GET /api/v1/sns/media/proxy`

Params: `url` (required, original media URL), `key` (optional decryption key).

### 7.5 Export — `POST /api/v1/sns/export`

JSON body fields: `outputDir`, `format` (`json` | `html` | `arkmejson`/`arkme-json`), `usernames`, `keyword`, `exportMedia`, `exportImages`, `exportLivePhotos`, `exportVideos`, `start`, `end`.

### 7.6 Anti-delete

- `GET  /api/v1/sns/block-delete/status`
- `POST /api/v1/sns/block-delete/install`
- `POST /api/v1/sns/block-delete/uninstall`

### 7.7 Delete a Moment — `DELETE /api/v1/sns/post/{postId}`

## 8. Media files — `GET /api/v1/media/{relativePath}`

Returns the exported file. Media is only available for messages already exported via `media=1` on `messages` or `sns/timeline`.

| Extension | Content-Type |
| --- | --- |
| `.png` | `image/png` |
| `.jpg`, `.jpeg` | `image/jpeg` |
| `.gif` | `image/gif` |
| `.webp` | `image/webp` |
| `.wav` | `audio/wav` |
| `.mp3` | `audio/mpeg` |
| `.mp4` | `video/mp4` |

Common 404 body: `{"error":"Media not found"}`.

## 9. Misc

- API binds to `127.0.0.1` only.
- WeFlow must have a database connected before requests succeed.
- Times: `YYYYMMDD` end values extend to 23:59:59 of that day.
- Group `groupNickname` depends on WeChat source data; may legitimately be empty.
