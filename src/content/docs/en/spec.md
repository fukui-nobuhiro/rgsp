---
title: Full specification
description: RGSP Public API Specification v0.1 (Draft)
---

## 1. What is RGSP?


RGSP is a **common specification for Renju (and Gomoku) game servers.** Any app can connect to any server that follows it, in the same way.

- **Users choose a game server inside the app.** Matchmaking and ratings happen inside the chosen server.
- **Anyone can run a server.** The specification and a reference implementation (open source) will be published.
- **Anyone can build an app.** No app registration is needed. Users of different apps can play each other as long as they choose the same server.

```
        ┌───────────────┐   fetch list         ┌───────────────────────┐
        │    App A      │ ───────────────────▶ │ Directory             │
        │   (client)    │                      │ list of conformant    │
        └──────┬────────┘                      │ servers               │
               │ to the chosen server (HTTPS)  └───────────────────────┘
               ▼
  ┌──────────────────────────────┐   ┌──────────────────────────────┐
  │ Server X (operator P)        │   │ Server Y (operator Q)        │
  │ accounts, lobby, games,      │   │ accounts, lobby, games,      │
  │ ratings, records             │   │ ratings, records             │
  └──────────────────────────────┘   └──────────────────────────────┘
        ▲
        │ Users of different apps can play each other on the same server
   App B
```

| Term | Meaning |
|---|---|
| Server | One game server (one operation) that follows this spec. The unit of accounts, lobby, games and ratings |
| App | The UI users interact with. It only connects to servers; it holds no accounts or ratings |
| Operator | The person or organization that runs a server |
| Directory | A list of conformant servers (§12) |
| Reference implementation | An open-source server implementation, a starting point for other operators (§16; not yet published) |

**In scope:** rules judging, game flow, account acquisition, lobby, ratings, spectating, records, server discovery and conformance.
**Out of scope (v0.1):** cross-server games, tournaments, and non-game features (tsume-renju puzzles, articles, etc.).

---

## 2. Design principles


1. **Server authority.** Move legality, clocks and game end are decided by the server only. Apps send an *intent*; the server returns the result.
2. **Commands and events are separate.** Operations are HTTP POSTs (commands); changes are received via SSE (events).
3. **Events are totally ordered and resumable.** Each game has a sequence number (`seq`); a dropped connection resumes where it left off.
4. **The move log is the truth.** Board, turn and clock can be derived from it.
5. **Evolve additively.** Unknown fields, events and actions are ignored (§14).
6. **Servers self-declare and are verified.** Features are declared at `/.well-known/` and checked by the conformance suite (§12).
7. **Apps may connect to untrusted servers.** Tokens are kept per server (§4).

---

## 3. Minimal flow (example)


The host is `game.example.com`.

```bash
# 1. Read server info (no auth)
curl https://game.example.com/.well-known/renju-game-server

# 2. Rules judging works without login (rate-limited)
curl -X POST https://game.example.com/v1/rules/judge \
  -H 'Content-Type: application/json' \
  -d '{"rule":"renju.free","moves":[{"x":8,"y":8},{"x":8,"y":9}],"candidate":{"x":7,"y":7}}'

# 3. Get a token (§4; open the server's login page in a browser) -> ACCESS_TOKEN

# 4. Create a game (open seek)
curl -X POST https://game.example.com/v1/games \
  -H "Authorization: Bearer $ACCESS_TOKEN" -H 'Content-Type: application/json' \
  -d '{"rule":"renju.free","clock":{"initial_ms":600000,"increment_ms":0},
       "rated":true,"opponent":{"open":true}}'

# 5. Receive game events (SSE)
curl -N https://game.example.com/v1/games/g_01JABCDEF/stream \
  -H "Authorization: Bearer $ACCESS_TOKEN" -H 'Accept: text/event-stream'

# 6. Play a move
curl -X POST https://game.example.com/v1/games/g_01JABCDEF/actions \
  -H "Authorization: Bearer $ACCESS_TOKEN" -H 'Content-Type: application/json' \
  -d '{"type":"move","x":8,"y":8,"expect_move_number":1}'

# 7. Get the record
curl https://game.example.com/v1/games/g_01JABCDEF/record?format=json
```

---

## 4. Discovery and authentication


### 4.1 Discovery (`/.well-known/renju-game-server`)

A server self-declares at `/.well-known/renju-game-server` on its own domain (JSON, no auth).

```json
{
  "protocol": "rgsp",
  "versions": ["1"],
  "name": "Example Server",
  "operator": { "name": "Example", "url": "https://example.com", "contact": "mailto:ops@example.com" },
  "api_base": "https://game.example.com/v1",
  "rules": ["renju.free", "renju.taraguchi10", "gomoku", "gomoku.swap2"],
  "features": { "guest": true, "rated": true, "lobby": true, "matchmaking": true, "spectate": true, "bots": true },
  "auth": {
    "authorization_endpoint": "https://game.example.com/oauth/authorize",
    "token_endpoint": "https://game.example.com/oauth/token",
    "guest_endpoint": "https://game.example.com/v1/auth/guest",
    "personal_token_url": "https://game.example.com/settings/tokens",
    "scopes": ["game:read", "game:play", "lobby:write", "rating:read"]
  },
  "rating": {
    "algorithm": "glicko2",
    "scope": "server",
    "initial": 1500,
    "uses_rd": true,
    "axes": [
      { "id": "renju.free:realtime", "rule": "renju.free", "format": "realtime" },
      { "id": "gomoku:realtime", "rule": "gomoku", "format": "realtime" }
    ],
    "description_url": "https://game.example.com/docs/rating"
  },
  "limits": { "max_concurrent_games_per_player": 3 },
  "matchmaking": {
    "ticket_ttl_s": 120,
    "bot_after_s": 15,
    "pools": [
      { "rule": "renju.free", "clock_preset": "fischer-5m" },
      { "rule": "renju.free", "clock_preset": "move-60s" }
    ]
  },
  "clocks": {
    "presets": [
      { "id": "fischer-5m", "name": "5 min + 3 s", "clock": { "initial_ms": 300000, "increment_ms": 3000 } },
      { "id": "move-60s", "name": "60 s per move", "clock": { "per_move_ms": 60000 } }
    ],
    "custom": { "allowed": true, "max_initial_ms": 3600000, "max_per_move_ms": 600000 }
  },
  "visibilities": ["public", "unlisted", "private"],
  "terms_url": "https://game.example.com/terms",
  "support": { "url": "https://game.example.com/support", "message": "Please support this server." },
  "conformance": { "level": "play", "suite_version": "0.1.0" },
  "server_time": "2026-11-17T10:00:00.000Z"
}
```

- `conformance` is self-declared. **The "conformant" mark is granted by the directory side** (§12).
- `GET {api_base}/meta` returns the same information (plus current limits and server time).
- `support` is an optional donation notice (§13).
- `visibilities` (optional) lists the visibility values that can be chosen when creating a casual game. If it is absent, visibility cannot be chosen (§6.6).

### 4.2 Obtaining a token (OAuth 2.0 authorization code + PKCE)

An app obtains a token **from the chosen server** using the RFC 6749 authorization code flow with PKCE (RFC 7636). The login screen and method (password, external login) are up to the server. **The user's password and external-account details never pass through the app.**

- **App registration is not required.** `client_id` is an arbitrary string chosen by the app (recommended: the app's identifying URL). A server MUST NOT reject an unknown `client_id`.
- Security rests on two things: **`redirect_uri` is verified by exact match**, and **PKCE (`S256`) is required.** Operators who want to prevent app impersonation may optionally add client metadata documents (a URL used as `client_id`).
- Allowed `redirect_uri` forms: an `https://` URL owned by the app (recommended), `http://127.0.0.1:<port>` (loopback), or an app-specific scheme (mobile).
- `scope`: `game:read` (spectate, fetch records), `game:play` (play), `lobby:write` (seeks, accepts), `rating:read` (own ratings). Default is minimal; the user approves on a consent screen.
- Access tokens are short-lived (15 min–1 h); refresh tokens longer (30–90 days). The server decides. A token is **valid only for that server** and MUST NOT be sent to other servers.
- Authentication uses `Authorization: Bearer <token>` (RFC 6750). Invalid or expired: `401` + `WWW-Authenticate: Bearer error="invalid_token"`.

Accounts are **per server.** Login methods (email, external login, etc.) are each server's choice. A shared ID may later be added as one login method (no spec change).

### 4.3 Guests (optional)

A server with `features.guest = true` can create guest players via `POST {api_base}/auth/guest` (unrated, expire after a few hours). Guests play casual games only. Before starting as a guest, the app SHOULD make clear to the user that they are continuing as a guest.

### 4.4 Notes for apps (SHOULD)

- Keep tokens in a separate store per server (use the device's secure storage).
- Show the server's name, operator and terms to the user before connecting.
- Warn before connecting to a server not in the directory.

### 4.5 Personal tokens (optional)

A server may optionally offer a page where a logged-in user can create **a personal access token for themselves** (`auth.personal_token_url`). It lets users reach the server from their own scripts or bots without going through OAuth.

- It is used like an OAuth token (`Authorization: Bearer`). The user chooses the `scope` when creating it.
- The token is shown only at creation and the user can revoke it at any time. The server decides any expiry.
- **A personal token MUST NOT be embedded in an app distributed to other people.** Apps use OAuth, and SHOULD NOT ask users to paste a token.
- Bots are encouraged to use personal tokens with a bot account (`kind: "bot"`) (§11).

### 4.6 App identification (`User-Agent`)

- **Non-browser apps MUST put the site URL, the app name, or a contact email in the `User-Agent` of every request.** Example: `User-Agent: https://myrenjuapp.example.com/`. This lets operators contact the authors of problematic apps and announce breaking changes.
- Browser apps cannot set `User-Agent` and are identified by `Origin` instead.
- A server MAY reject or rate-limit requests without a `User-Agent`.

---

## 5. Vocabulary


### 5.1 Rule names

| Rule | Meaning |
|---|---|
| `renju` | Forbidden moves for Black: 3-3, 4-4, overline. White wins with 5 or more. No opening restriction |
| `renju.free` | `renju` plus: 1st move at center, 2nd move inside 3×3, 3rd move inside 5×5 |
| `renju.<opening>` | `renju` with an opening rule (table below) |
| `gomoku` | No forbidden moves; exactly 5 in a row wins |
| `gomoku.<opening>` | `gomoku` with an opening rule (table below) |

**Opening rules** follow the rule list of renju.net. Each name and definition matches the renju.net rule with the same ID. The procedures are in §7.2.

| Rule | renju.net ID | renju.net name | In short |
|---|---|---|---|
| `renju.classic` | 1 | Classic | 26 openings, one swap, two candidates for the 5th move. The opening of the 1996 RIF rules |
| `renju.taraguchi` | 2 | Taraguchi | Swaps up to the 4th move; the 5th is inside 9×9 or one of 5 candidates |
| `renju.sakata` | 3 | Sakata | After the 26 openings the opponent places moves 4 and 5, then one swap |
| `renju.tarannikov` | 4 | Tarannikov | Moves 1–5 have fixed areas, with a swap allowed after each |
| `renju.yamaguchi` | 5 | Yamaguchi | The number of 5th-move candidates is declared together with the opening |
| `renju.jonsson` | 6 | Jonsson | Same procedure as Soosyrv-8, declaring 1–3 |
| `renju.soosyrv` | 10 | Soosyrv | Same, 1–4 |
| `renju.soosyrv5` | 18 | Soosyrv-5 | Same, 1–5 |
| `renju.soosyrv7` | 20 | Soosyrv-7 | Same, 1–7 |
| `renju.soosyrv8` | 24 | Soosyrv-8 | 26 openings, swap, 4th move with a declared number of candidates (1–8), swap |
| `renju.soosyrv10` | 13 | Soosyrv-10 | Same, 1–10 |
| `renju.soosyrv8_indulgence` | 23 | Soosyrv-8 (with indulgence) | Soosyrv-8 plus the "indulgence" branch |
| `renju.yamasyrv5` | 19 | Yamasyrv-5 | Yamaguchi if the first player declares, otherwise Soosyrv-5 |
| `renju.yamasyrv7` | 21 | Yamasyrv-7 | Same, otherwise Soosyrv-7 |
| `renju.yamasyrv8` | 22 | Yamasyrv-8 | Same, otherwise Soosyrv-8 |
| `renju.taraguchi7` | 16 | Taraguchi-7 | Taraguchi with 7 candidates |
| `renju.taraguchi10` | 25 | Taraguchi-10 | Taraguchi with 10 candidates |
| `renju.super_taraguchi10` | 29 | Super Taraguchi-10 | Taraguchi-10 with moves 2–4 widened to 5×5, 7×7 and 9×9 |
| `renju.super_sakata` | 17 | Super Sakata | After Sakata, choose a color or add 2 stones and let the opponent choose |
| `renju.swap5_free` | 27 | Swap-5 free | Moves 1–5 anywhere, with a swap allowed after each |
| `gomoku.pro` | 7 | Gomoku - Pro | 1st move at center, 3rd move outside 5×5 |
| `gomoku.swap` | 28 | Gomoku - Swap | 3 stones are placed, then the opponent may swap |
| `gomoku.swap2` | 11 | Gomoku - Swap 2 | 3 stones are placed, then the opponent picks one of three options |

- These IDs cannot be played as a single rule and have no rule name: 8 (Rejection, a procedure for choosing a rule by elimination), 9 and 15 (Experimental, umbrella terms for assorted rules), 26 (mixed renju and gomoku events).
- The descriptions of 12 (LianHuan) and 14 (LianHuan-5) do not settle a single procedure. Only the names `renju.lianhuan` and `renju.lianhuan5` are reserved; they are not used until the procedure is settled.
- `renju`, `renju.free` and `gomoku` have no corresponding ID in the renju.net list.

- A server lists the rules it supports in `rules`. **Support for `renju.free` and `gomoku` is required for conformance.**
- The name `freestyle` is not used in this spec (Gomocup's freestyle means "no forbidden moves, 5 or more", which differs from Renju's free opening).
- Extension rules are named `x.<operator domain>.<name>` (e.g. `x.example.com.rapid`). Apps treat unknown rule names as "unsupported".

### 5.2 Coordinates, colors, board

- The board is 15×15. Coordinates are 1-based: `x` is 1–15 (A–O from the left), `y` is 1–15 (**from the top**). The center is `(8, 8)`.
- Colors are `black` / `white` (lowercase). Black plays first.
- A move: `{ "n": 12, "x": 8, "y": 8, "color": "black", "t_ms": 3200 }`. `t_ms` is the time spent on that move in milliseconds.
- **A pass** also counts as a move: `{ "n": 12, "pass": true, "color": "white", "t_ms": 1500 }`. It has no `x` or `y`. Apps MUST be able to read moves without `x` and `y`.
- The color of a stone follows from the move number (odd is black, even is white). This holds when one player places both colors in an opening, and after a pass.
- Timestamps are UTC ISO 8601 (to milliseconds). Time controls are integer milliseconds.

**Conversion to other formats**

| Format | Conversion | Pass |
|---|---|---|
| Renju notation (`H8`) | column = `x` as A–O, row = `16 - y`. `(8,8) → H8` | `pass` |
| SGF (`GM[4]`, `SZ[15]`) | `x-1`, `y-1` as letters `a`–`o`. `(8,8) → hh` (x then y) | an empty value (`B[]`, `W[]`) |
| Gomocup/Piskvork | `(x-1, y-1)` (0-based, top-left is `0,0`) | cannot be expressed (§8) |

### 5.3 Results

Split into `winner` (`black` / `white` / `draw` / `none`) and `reason`.

| `winner` | `reason` | Meaning |
|---|---|---|
| black / white | `five` | Five in a row (White: 5 or more under Renju rules) |
| black / white | `resign` | Opponent resigned |
| black / white | `timeout` | Opponent ran out of time |
| black / white | `forfeit` | Opponent forfeited |
| black / white | `disconnect` | Opponent disconnected (§7.4) |
| `draw` | `agreement` / `board_full` / `double_pass` | Agreed / board full / both players passed in a row (§7.5) |
| `none` | `aborted` | Void game (not rated) |

---

## 6. Game API


The base URL is `api_base`. All bodies are JSON. See [openapi.yaml](/openapi.yaml) for details.

### 6.1 Endpoints

| Method and path | Purpose | Auth | Level |
|---|---|---|---|
| `GET /meta` | Server info, limits, server time | none | Core |
| `POST /rules/judge` | Stateless rules judging (§6.2) | none (rate-limited) | Core |
| `POST /auth/guest` | Create a guest | none | optional |
| `GET /players/me` | Own player info and ratings | `game:read` | Play |
| `GET /players/{id}` | Public profile and ratings | none | Play |
| `POST /games` | Create a game (invite a player / open seek / link) | `game:play` | Play |
| `GET /games/{id}` | Game snapshot | none if public | Play |
| `POST /games/{id}/actions` | Move, opening actions, resign, draw, etc. (§6.3) | `game:play` | Play |
| `GET /games/{id}/stream` | Events (SSE; NDJSON optional, §6.4) | none if public | Play |
| `GET /games/{id}/record?format=` | Export the record (§8) | none if public | Play |
| `GET /games?status=live` | Live games to spectate (cursor paging) | none | Play (`spectate`) |
| `POST /challenges` / `GET /challenges` / `POST /challenges/{id}/accept` | Lobby style: seeks — create, list, accept (§6.5) | `lobby:write` | Lobby (`features.lobby`) |
| `POST /matchmaking` / `GET /matchmaking/{id}` / `DELETE /matchmaking/{id}` | Auto-matching: join the queue, status, cancel (§6.5) | `lobby:write` | Lobby (`features.matchmaking`) |
| `GET /stream/events` | Events for me (challenge received, game started) | `game:read` | Lobby |
| `GET /ratings?rule=&format=` | Server leaderboard | none | Lobby (optional) |

**Conformance levels:** **Core** (`meta`, `rules/judge`, record retrieval) / **Play** (Core + games, SSE, spectating) / **Lobby** (Play + at least one of lobby-style seeks or auto-matching; every advertised feature — `features.lobby`, `features.matchmaking` — must be implemented and pass the tests).

### 6.2 Rules judging `POST /rules/judge`

```json
// request
{ "rule": "renju.free", "moves": [ { "x": 8, "y": 8 }, { "x": 8, "y": 9 } ],
  "candidate": { "x": 7, "y": 7 } }
// response
{ "legal": true, "reason": null, "next_color": "black", "phase": "move_3",
  "forbidden_points": [ { "x": 5, "y": 5, "kind": "double_three" } ],
  "winner": null }
```

- `moves` is the move sequence (colors follow from the order; for rules where colors change, such as swaps, also pass `opening_actions`). A pass is written `{ "pass": true }`. `candidate` is an optional point to test.
- **All forbidden points** (`forbidden_points`) are returned at once, so apps can mark them on the board. `kind`: `double_three`, `double_four`, `overline`.

### 6.3 Actions `POST /games/{id}/actions`

The body is discriminated by `type`.

```json
{ "type": "move", "x": 8, "y": 8, "expect_move_number": 12 }
{ "type": "pass", "expect_move_number": 12 }
{ "type": "swap_decision", "decision": "swap" }
{ "type": "declare_count", "count": 5 }
{ "type": "choose_color", "color": "black" }
{ "type": "choose_branch", "branch": "candidates" }
{ "type": "submit_candidates", "points": [ { "x": 5, "y": 5 } ] }
{ "type": "select_candidate", "index": 2 }
{ "type": "swap2_choice", "route": "A" }
{ "type": "resign" }
{ "type": "draw_offer" }   { "type": "draw_accept" }   { "type": "draw_decline" }
{ "type": "takeback_offer" }   { "type": "takeback_accept" }   { "type": "takeback_decline" }
{ "type": "claim_disconnect_win" }
```

- Response: `200 { "state": <snapshot>, "seq": 13 }`.
- `expect_move_number`: the expected next move number. A mismatch gives `409` (`stale_move`). SHOULD be sent with moves and passes.
- **Idempotency:** on receiving an `Idempotency-Key` header, return the same response for a retry with the same key (SHOULD).
- Which actions are valid in which phase is defined by the table in §7.2.

### 6.4 Event stream (SSE)

`GET /games/{id}/stream` (`Accept: text/event-stream`), following WHATWG Server-Sent Events. **Immediately after connecting, the server MUST send one full-state event**, then deltas.

```
event: game.state
id: 0
data: {"v":1,"game_id":"g_1","seq":0,"state":{...snapshot...},"server_time":"2026-11-17T10:00:00.123Z"}

event: move
id: 12
data: {"v":1,"seq":12,"move":{"n":12,"x":8,"y":8,"color":"black","t_ms":3200},"turn":"white","phase":"playing","clock":{"black_ms":412300,"white_ms":398800,"running":"white","as_of":"2026-11-17T10:05:01.000Z"}}

event: game.end
id: 31
data: {"v":1,"seq":31,"result":{"winner":"black","reason":"five"},"rating":{"black":{"before":1620,"after":1634},"white":{"before":1588,"after":1575}}}
```

| Event | Content |
|---|---|
| `game.state` | Full state (on connect / resume) |
| `move` | A move or a pass (turn, phase and clock piggybacked) |
| `opening` | An opening action (swap, declared number of candidates, candidates, color choice, Swap2) |
| `offer` | Draw / takeback offers and responses |
| `presence` | Opponent connection state (`online` / `offline`) |
| `game.end` | Game end (result, rating changes) |

- Every event carries turn, phase and clock so that a receiver can sync from a single event.
- `seq` is consecutive from 0. **On a gap, the app refetches `GET /games/{id}`.** On reconnecting with `Last-Event-ID`, the server resends the missed events (or, if it cannot retain them, starts with a `game.state`).
- Send a `: ping` comment line every 15–30 seconds (SHOULD).
- `GET /stream/events` streams player-addressed events (`challenge.received`, `challenge.accepted`, `game.start`) in the same format.

#### NDJSON (optional)

A server MAY also serve the same URL as NDJSON. **SSE is required; NDJSON is optional.**

- Return NDJSON only when the client sends `Accept: application/x-ndjson`. Otherwise (no `Accept`, `text/event-stream`, or `*/*`) return SSE.
- A server that does not implement NDJSON MAY answer `Accept: application/x-ndjson` with SSE. **Clients MUST decide the format from the response `Content-Type`.**
- One line is one event, with the same JSON as the SSE `data`. **The event name goes in a `type` field** (e.g. `{"type":"move","v":1,"seq":12,...}`).
- A `game.state` line comes first, `seq` means the same, and gap handling is the same as SSE.
- Resume with the `Last-Event-ID` header or a `since=<seq>` query (the last `seq` received).
- Send a blank line as a heartbeat every 15–30 seconds (SHOULD). Receivers ignore blank lines.

### 6.5 Finding a game (lobby style and auto-matching)

**Both are optional.** A server advertises what it offers in `features.lobby` and `features.matchmaking` (either or both). Apps show screens that match the advertised features. Which style is preferred differs by country and community, so the spec provides both and each server decides.

#### Lobby style (`features.lobby`)

Create a seek with `POST /challenges`, browse with `GET /challenges`, and accept with `POST /challenges/{id}/accept`. A seek states the rule, the time setting and whether it is rated. A casual seek can also set its `visibility` (§6.6). When someone accepts, a game is created and the seeker receives `challenge.accepted` and `game.start`.

#### Auto-matching (`features.matchmaking`)

The player joins a queue and the server picks an opponent.

- `POST /matchmaking`: send `{ "rule", "clock_preset", "rated" }`. **`clock_preset` is an `id` from `meta.clocks.presets`** (so that players with the same setting are paired; custom time settings are not allowed here). Returns `202` with `{ "ticket_id", "status": "queued", "expires_at" }`.
- When an opponent is found, `/stream/events` delivers `game.start` (with `game_id`). `GET /matchmaking/{ticket_id}` also returns `status` (`queued`, `matched`, `cancelled`, `expired`) and the resulting `game_id`.
- `DELETE /matchmaking/{ticket_id}` cancels the ticket.
- A player may hold one ticket at a time (a second one gets `409` `already_queued`). A ticket expires after `meta.matchmaking.ticket_ttl_s` seconds.
- **How opponents are chosen (rating proximity, waiting time, …) is up to the server.** `meta.matchmaking` publishes `ticket_ttl_s` and the supported pools (`pools`: `rule`, `clock_preset`).
- Guests cannot join rated queues (`rated: false` only).

**Whether to accept bots (`accept_bots`)**

- `POST /matchmaking` may include `"accept_bots": true` (boolean, optional, default `false`). **A server MUST NOT pair a ticket with a bot (`kind: "bot"`) unless the ticket has `accept_bots: true`.** With `true`, the server MAY pair it with a bot; this is not a promise that it will.
- **People come first.** Even for a ticket with `true`, the server SHOULD pair it with a person when one is available. `meta.matchmaking.bot_after_s` (integer) publishes how many seconds the server looks for a person before pairing with a bot. **A server without this field never pairs with bots in matchmaking** (`accept_bots` is ignored).
- `bot_after_s` is approximate and may run a few seconds over. A server may also keep looking for a person after it, for example because of its own limits. Apps SHOULD keep showing the waiting screen until the game starts.
- Apps can tell that the opponent is a bot from `players.*.kind` in the resulting game (§11.3), and whether the game counts for rating from its `rated` (each server decides whether games with bots are rated).

### 6.6 Visibility (`visibility`)

Each game states who can see its board and record.

| Value | Who can see it | Listed in `GET /games` |
|---|---|---|
| `public` | Anyone | Yes |
| `unlisted` | Anyone who knows the game ID | No |
| `private` | The two players only | No |

- **It is set when the game is created**, with `visibility` in `POST /games` or `POST /challenges`. The default is `public`. For a seek, the seeker's value applies. No operation changes it during or after the game, and the same visibility applies after the game ends.
- **Only casual games (`rated: false`) can choose.** Rated games are always `public` and have no visibility setting. If a request sends `visibility` together with `rated: true` (even with the value `public`), the server MUST reject it with `422` (`visibility_not_allowed`).
- **The server publishes the values it accepts in `meta.visibilities`**, which always includes `public`. The server MUST reject any other value with `422` (`visibility_not_allowed`) and MUST NOT silently fall back to `public`. If a server has no `meta.visibilities`, visibility cannot be chosen (always `public`).
- **Players can tell before accepting.** Servers MUST return `visibility` in each seek (`Challenge`) and game (`Game`). Apps SHOULD show it on seeks that are not `public`. The seek itself is listed in `GET /challenges` whatever its `visibility`.
- **Beware of older servers.** A server that does not know this field ignores it as unknown (§14). Apps SHOULD check `meta.visibilities` before sending it, and check that the returned `visibility` is the one they asked for.
- **What is closed:** for a `private` game, `GET /games/{id}`, `/stream` and `/record` MUST all return `404` (`not_found`) to anyone but the players (a `403` would reveal that the game exists). Players read it with their own token.

```json
// POST /challenges
{ "rule": "renju.free", "clock": { "initial_ms": 300000, "increment_ms": 3000 }, "rated": false,
  "visibility": "private", "opponent": { "open": true } }
```

---

## 7. Clock, opening, forbidden moves, disconnection


### 7.1 Clock

- Time is measured **by the server clock only.** There is no network-lag compensation (time is counted at the moment a move reaches the server).
- **Configuration** (`clock_config`) combines three fields freely. **At least one of `initial_ms` and `per_move_ms` is required.**
  - `initial_ms`: main time for the whole game. Omit for no total limit.
  - `increment_ms`: time added after each move (Fischer). Default 0. Meaningful only with main time.
  - `per_move_ms`: the limit for a single move. Resets every turn. Omit for no per-move limit.
- A player loses on time when **main time reaches 0 or a single move exceeds `per_move_ms`**, whichever comes first.
- Examples: 5 min + 3 s increment → `{"initial_ms":300000,"increment_ms":3000}`; 60 s per move only → `{"per_move_ms":60000}`; 10 min main with at most 30 s per move → `{"initial_ms":600000,"per_move_ms":30000}`.
- Representation: `{ "black_ms", "white_ms", "move_ms", "running": "black"|"white"|null, "as_of" }`. `black_ms` / `white_ms` are the remaining main time (`null` without `initial_ms`); `move_ms` is the mover's remaining time for the current move (`null` without `per_move_ms`). Apps display `remaining = ms − (server time − as_of)` on their own. Servers need not send updates every 0.5 s.
- **A server publishes the time settings it offers in `meta.clocks`.** `presets` are the settings the server recommends (`id`, display name, config); apps show them as choices. `custom` says whether values outside the presets are accepted (`allowed`) and their upper bounds. Servers may choose presets to suit their country and community. Out-of-range values get `422` (`clock_not_allowed`).
- A timeout is judged once by the server at the deadline and ends the game. After a restart, the server MUST scan for expired games at startup and process them.

### 7.2 Opening phases

**Opening flow** (`26 openings` is a `place_3` with move 1 at the center, move 2 inside 3×3 and move 3 inside 5×5. `candidates N` is the stage under "Candidates for the 5th move" below.)

| Rule | Phase flow |
|---|---|
| `renju`, `gomoku` | `playing` |
| `renju.free` | `move_1` (center) → `move_2` (inside 3×3) → `move_3` (inside 5×5) → `playing` |
| `renju.classic` | `place_3` (26 openings) → `swap_3` → `move_4` → candidates 2 |
| `renju.yamaguchi` | `place_3` (26 openings) → `declare_count` (1 or more) → `swap_3` → `move_4` → candidates N |
| `renju.jonsson`, `renju.soosyrv`, `renju.soosyrv5`, `7`, `8`, `10` | `place_3` (26 openings) → `swap_3` → `move_4` → `declare_count` (1 to the maximum) → `swap_4` → candidates N |
| `renju.soosyrv8_indulgence` | Same as `renju.soosyrv8`, but choosing `indulgence` in `swap_4` leads to `move_5_regular` → `swap_5` → `move_6` → `playing` |
| `renju.yamasyrv5`, `7`, `8` | `place_3` (26 openings) → `declare_count` (1 or more, or no declaration) → from `swap_3` of `renju.yamaguchi` if declared, otherwise from `swap_3` of `renju.soosyrv5`, `7`, `8` |
| `renju.taraguchi`, `renju.taraguchi7`, `10` | `move_1` (center) → `swap_1` → `move_2` (inside 3×3) → `swap_2` → `move_3` (inside 5×5) → `swap_3` → `move_4` (inside 7×7) → `swap_4` → [`swap`] `move_5_regular` / [`stay`] `move_5_choice` → [`regular`] `move_5_regular` / [`candidates`] candidates 5, 7, 10. After `move_5_regular` (inside 9×9) → `swap_5` → `move_6` → `playing` |
| `renju.super_taraguchi10` | Same as `renju.taraguchi10`, with `move_2` inside 5×5, `move_3` inside 7×7, `move_4` and `move_5_regular` inside 9×9 |
| `renju.tarannikov` | `move_1` (center) → `swap_1` → `move_2` (inside 3×3) → `swap_2` → `move_3` (inside 5×5) → `swap_3` → `move_4` (inside 7×7) → `swap_4` → `move_5_regular` (inside 9×9) → `swap_5` → `move_6` → `playing` |
| `renju.swap5_free` | Same as `renju.tarannikov`, with no area limits |
| `renju.sakata` | `place_3` (26 openings) → `place_2` (move 4 inside 7×7, move 5 inside 9×9) → `swap_5` → `move_6` → `playing` |
| `renju.super_sakata` | `place_3` (26 openings) → `place_2` (move 4 inside 7×7, move 5 inside 9×9) → `color_or_place` → [choose a color] `playing` / [`place_2`] `place_2` (anywhere) → `color_or_place` → … (until a color is chosen) |
| `gomoku.pro` | `move_1` (center) → `move_2` → `move_3` (outside 5×5) → `playing` |
| `gomoku.swap` | `place_3` → `swap_3` → `playing` |
| `gomoku.swap2` | `place_3` → `swap2_choice` → (`place_2` → `color_choice`) → `playing` |

A move with no area stated may be played anywhere. "Inside N×N" means the square centered on the center point.

**Actions per phase**

| Phase | Who acts | Valid actions |
|---|---|---|
| `move_1`–`move_6`, `move_5_regular` | The player of that move's color | `move` |
| `place_3` | The player who starts (tentative Black) | `move`, 3 times |
| `place_2` | The player who did not place the preceding `place_3` or `place_2` | `move`, 2 times |
| `swap_1`–`swap_5` | The player who did not place the last stone | `swap_decision` (`swap`, `stay`). In `swap_4` of `renju.soosyrv8_indulgence`, also `choose_branch` (`indulgence`) |
| `declare_count` | The player who placed the last stone | `declare_count` |
| `move_5_choice` | Black | `choose_branch` (`regular`, `candidates`) |
| `candidates_input` | Black | `submit_candidates` |
| `candidate_select` | White | `select_candidate` |
| `color_or_place` | The player who did not place the last 2 stones | `choose_color`, or `choose_branch` (`place_2`) |
| `swap2_choice` / `color_choice` | The second player / the player who started | `swap2_choice` / `choose_color` |
| `playing` | The player to move | `move`, `pass` (§7.5) |

- During the opening, `turn` is the current color of the player who acts next, not the color of the stone to place (in `place_3` and `place_2` one player places both colors).
- A move outside the allowed area gets `422` (`illegal_move`). An action that is not valid in the current phase gets `422` (`invalid_action_for_phase`).
- In the Taraguchi family (`renju.taraguchi`, `renju.taraguchi7`, `renju.taraguchi10`, `renju.super_taraguchi10`), the candidates branch is available only after `stay` in `swap_4`. After `swap`, the game skips `move_5_choice` and goes straight to `move_5_regular`.

**Declaring the number of candidates**

- `{ "type": "declare_count", "count": 5 }`. The server publishes the range in the snapshot as `candidate_count_range` (`min`, `max`). A value outside it gets `422` (`illegal_move`).
- renju.net states no upper limit for Yamaguchi. A server MAY set `max`.
- Only in the first declaration of Yamasyrv, `"count": null` means "no declaration".

**Candidates for the 5th move**

- The flow is `candidates_input` → `candidate_select` → `move_6` → `playing`. Black offers N points and White picks one, which becomes Black's 5th stone. N is `candidate_count` in the snapshot.
- Exactly N points are required. Occupied points, repeated points and **symmetrical points** are rejected (`422`, `illegal_move`). Two points are symmetrical if a rotation or reflection that leaves the current position unchanged maps one onto the other.
- If N is 1, the offered point becomes the 5th move at once and `candidate_select` is skipped.

**Branches that reassign colors**

- **Indulgence:** in `swap_4`, send `{ "type": "choose_branch", "branch": "indulgence" }`. The player who declared the number becomes Black and plays a single 5th move anywhere. The player who asked then decides in `swap_5` whether to swap.
- **Super Sakata:** in `color_or_place`, `choose_color` starts the game with that color. `{ "type": "choose_branch", "branch": "place_2" }` means the same player adds 2 stones, white then black, and the opponent gets the same choice. In `place_2`, a stone that makes five in a row is rejected (`422`, `illegal_move`).

### 7.3 Forbidden moves

**A move on a forbidden point is rejected** (`422`, `forbidden_point`). A "lose if played" mode may be added by a server as an extension rule (`x.…`).

### 7.4 Disconnection

The server judges the opponent's `presence` from the SSE connection and the time of the last API call. If the opponent stays offline for a set time (default 60 s + 60 s; published in `meta`), the player may use `claim_disconnect_win`.

### 7.5 Pass

The player to move may pass instead of placing a stone. A server that supports a rule with forbidden moves (`renju` and `renju.…`) MUST support passes.

- Send `{ "type": "pass", "expect_move_number": 12 }` to `POST /games/{id}/actions`. The server announces it with the same `move` event as a move (`"pass": true`).
- **A pass is valid in the `playing` phase from move 7 on.** Earlier, and in `gomoku` and `gomoku.…`, it gets `422` (`invalid_action_for_phase`).
- **If both players pass in a row, the game ends in a draw** (`winner: "draw"`, `reason: "double_pass"`). A move in between resets the count.
- A pass counts as one move. The move number advances, and the clock, increment, draw offers and takebacks work as they do for a move.
- Black can also pass when only forbidden points are left.

---

## 8. Records


```json
{
  "v": 1,
  "id": "g_01JABCDEF",
  "server": "https://game.example.com",
  "rule": "renju.taraguchi10",
  "board_size": 15,
  "clock": { "initial_ms": 600000, "increment_ms": 0 },
  "players": {
    "black": { "id": "p_1", "name": "Alice", "rating": 1620 },
    "white": { "id": "p_2", "name": "Bob",   "rating": 1588 }
  },
  "moves": [ { "n": 1, "x": 8, "y": 8, "color": "black", "t_ms": 2100 } ],
  "opening_actions": [
    { "after_move": 1, "type": "swap_decision", "decision": "stay" },
    { "after_move": 4, "type": "candidates", "points": [ { "x": 5, "y": 5 } ], "selected": 0 }
  ],
  "result": { "winner": "black", "reason": "five" },
  "rated": true,
  "started_at": "2026-11-17T10:00:00.000Z",
  "ended_at": "2026-11-17T10:17:42.000Z"
}
```

- Each move carries `color` so that the stone color stays unambiguous even when the "Black player" changes through a swap.
- `opening_actions` keeps swap decisions, candidate moves and Swap2 choices (information that common record formats drop). `type` is the action name, except that `submit_candidates` and `select_candidate` are combined into one `candidates` entry. Example: `{ "after_move": 4, "type": "declare_count", "count": 5 }`.
- Export formats (`format=`): `json` (canonical, MUST); `text` (space-separated Renju notation), `sgf`, `psq` (Piskvork) are MAY. §5.2 shows how a pass is written. `psq` cannot express a pass, so a `psq` export of a game with a pass gets `404` (`not_found`).
- In v0.1 records are not signed. An optional signature field may be added later without breaking compatibility.

---

## 9. Ratings


- **A rating is a per-server value** and is not comparable across servers. Apps MUST display it together with the server name.
- **The method is up to each server** (Glicko-2, Elo, dan/kyu ranks, …). The spec does not fix a method; it fixes **only how values are returned**. The method is published in `meta.rating`.
  - `algorithm`: the method's name (free-form, e.g. `glicko2`, `elo`, `dan-kyu`).
  - `initial`: the starting value (optional). `uses_rd`: whether `rd` is returned.
  - `axes`: the list of axes (`id`, `rule`, `format`). **How axes are cut is also the server's choice** (per rule, per format, a single one, …).
  - `description_url`: a page explaining the method (optional, SHOULD).
- **`rating` is returned as a number (integer)** (MUST), so apps can sort and compare by it. **A larger value means stronger.**
- Optional: `rd` (when `uses_rd` is true), `provisional`, `games_played`, and **`label`**, a human-readable name such as a dan/kyu rank (e.g. `"3-dan"`). **Apps SHOULD show `label` when present**, and the number otherwise.
- Values are per axis. `GET /players/{id}` returns `axis`, `rating` and, optionally, `rd`, `games_played`, `provisional` and `label` per axis. The rating change in `game.end` carries `before` and `after` (numbers) plus optional `before_label` and `after_label`.
- A server without ratings sets `features.rated` to false and need not return rating fields.
- On the same server, users of different apps are matched using that server's ratings.
- Casual games (`rated: false`) do not change ratings.

---

## 10. Errors


Errors use `application/problem+json` (RFC 9457).

```json
{ "type": "https://rgsp.renjuportal.com/errors/stale-move", "title": "Stale move",
  "status": 409, "code": "stale_move", "detail": "expected move 13, got 12" }
```

| `code` | status | Meaning |
|---|---|---|
| `invalid_token` | 401 | Token invalid or expired |
| `forbidden` | 403 | No permission (not a participant / missing scope) |
| `not_found` | 404 | Does not exist (may also be returned for things that should stay hidden) |
| `not_your_turn` | 409 | Not your turn |
| `stale_move` | 409 | `expect_move_number` mismatch |
| `illegal_move` | 422 | Not allowed by the rules |
| `forbidden_point` | 422 | Forbidden point |
| `invalid_action_for_phase` | 422 | Action not valid in the current phase |
| `game_over` | 409 | Game already ended |
| `rate_limited` | 429 | Limit exceeded (`Retry-After`) |
| `unsupported_rule` | 422 | Rule not supported by this server |
| `already_queued` | 409 | Already in the matchmaking queue |

`detail` is for humans. **Apps decide by `code`** and display text in their own language.

---

## 11. Authentication, limits and security

### 11.1 What needs an identity and what does not

| Kind | Examples | Identity (token) | How it is limited |
|---|---|---|---|
| Public reads | `meta`, the spectate list, public records, `GET /players/{id}`, `GET /ratings` | **Not required** | CDN caching (e.g. Cloudflare) and **per-IP rate limits** |
| Writes and play | creating games, moves, seeks, accepts, personal events | **Required** (Bearer token) | **Per-token** limits |
| Heavy operations such as solution trees | reading/writing a solution tree (servers that implement it) | **Required** | **Per-token** limits (may be stricter than reads) |

- **Public reads work without an identity** (MUST). Servers SHOULD make responses cache-friendly (`Cache-Control`, `ETag`).
- **No app registration is required** (§4.2). Instead, **a self-identifying `User-Agent` is mandatory** (§4.6) and **limits are per token**. An abusive token can be **revoked individually** (MUST).
- Servers provide a way to revoke a token (e.g. an operator screen) and reject a revoked token with `401` (`invalid_token`). A single bad token can be stopped before any whole app or user is blocked.
- The table above is the minimum. **A server MAY require a token for public reads too** (MAY); if it does, it says so in `meta`.

### 11.2 Limits

- **Limits are at the server's discretion.** Exceeding them gives `429` + `Retry-After` (MUST); `RateLimit-*` headers are SHOULD. Limits are published in `meta.limits`.
- **On `429`, an app MUST wait for `Retry-After` (about 1 minute if absent) before resuming.** Apps SHOULD keep to **one request in flight at a time** by default — the same etiquette as Lichess.
- Limits are counted per IP for public reads and per token for authenticated operations.

### 11.3 Other security

- **CORS:** return `Access-Control-Allow-Origin` appropriately so browser apps can use the API (allow `Authorization`). Tokens are sent as Bearer rather than cookies, so servers are not exposed to CSRF.
- **Prevent token confusion:** a token is accepted only by the server that issued it (`aud` is the server's `api_base`).
- **Server authority:** colors, move numbers and times claimed by the app are ignored.
- **Visibility of spectating/records:** each game has `visibility` (`private` / `unlisted` / `public`; see §6.6). The server MUST check it on every API call.
- **Bots:** a bot MUST identify itself with `kind: "bot"` and be shown to opponents. A server may forbid bots (`features.bots`). Engines run on the app side (or in a bridge); servers are not required to run third-party executables.
- **Personal data:** keep personal data minimal, and operators SHOULD publish their policy on age. Display names, ratings and server affiliation may be visible to other apps and spectators. Servers SHOULD provide per-player hiding and deletion (anonymization). Age verification and parental consent mechanisms are not required by the spec (each operator's responsibility).

---

## 12. Server directory and conformance checks


The **directory** is a list of conformant servers, managed by the protocol's steward (Fukufuku).

- Format: a static `servers.json` (an API may be added if needed).
- Application: an operator registers the URL of their own server. The steward reads `/.well-known/` and keeps a public record of the check in the repository.

The **conformance suite** has three parts.

- **Golden tests:** fixed data of rules-judging inputs and outputs (about 700 positions including forbidden moves, winners, opening procedures and symmetry, passes, coordinate/record conversion); checks that `POST /rules/judge` returns the same answers.
- **Protocol tests:** two test players run the real flow: create game → move → receive SSE (order, resume) → resign / timeout / draw → export record → errors (`problem+json`, `code`).
- **Security checks:** reads of private games without auth, moves in someone else's game, authorization without PKCE, and `redirect_uri` mismatches must be rejected.

The operator runs the suite themselves when applying. The steward re-runs it at application time, on spec updates, and once a year. Results are expressed as a conformance level (Core / Play / Lobby) and a suite version.

| State | Meaning |
|---|---|
| `listed` | Application received and listed (before or during conformance check) |
| `conformant` | Passed the suite. The "conformant" mark is shown with level and suite version |
| `suspended` | A problem was found; not shown in the list (operator is notified of the reason) |

> **Note:** the directory and the suite do not exist yet. See §16.

---

## 13. Donations and badges


### 13.1 Donation notice (`support`)

- A server may optionally include a donation notice as `support` (`url`, `message`) in `meta` and `/.well-known/`. The recipient is **that server's operator.**
- **Apps are encouraged (SHOULD) to display the `support` of the server the user chose.** It is not mandatory. Placement and frequency are up to the app (avoid disrupting play).
- `url` is an `https` URL controlled by the operator. An app MUST NOT replace it with another URL without the operator's approval.
- How donations are received and used is up to the operator and is not covered by this spec.

### 13.2 Supporter badge

A server can attach **badges** to players, returned in `badges` of the player info (`PlayerRef`).

```json
{ "id": "p_1", "name": "Alice", "badges": [
  { "id": "supporter", "label": "Supporter", "since": "2026-11-01T00:00:00.000Z" } ] }
```

- The standard ID is **`supporter`** (someone who supported this server's operation). Server-specific badges start with `x.` (e.g. `x.tournament-winner-2026`).
- Deciding who is a supporter, and how badges are granted or removed, is the operator's business and is not defined by the spec.
- Apps SHOULD display badges. For an unknown ID, show `label` if present; otherwise it may be ignored.
- **Badges are display-only.** They MUST NOT affect game permissions, matchmaking, ratings or time handling.
- A badge is valid only within that server and is not carried over to others (accounts are per server).

---

## 14. Versioning


| Rule | Content |
|---|---|
| Major version in the URL | `api_base` ends with `/v1`. The major version is raised only for breaking changes |
| Additive changes do not bump the version | Adding fields, events, actions, rules. **Apps and servers MUST ignore unknown ones** |
| `versions` | `/.well-known/` lists the supported major versions. Apps use the newest common one |
| Support for old majors | After a new major is released, the old major runs for **at least 6 months**, with notice before shutdown (`Deprecation`, `Sunset` headers). A MUST for the reference implementation, a SHOULD for other servers |
| Extensions | Custom fields, events, rules use the `x.` prefix (fields: `x_`). Drop the prefix when standardized |
| During v0.x | **No compatibility is guaranteed while this is a draft.** Changes may land without notice |

**Change process:** anyone can submit proposals (Issue / PR) and discussion is public. The protocol steward (Fukufuku) decides acceptance. Changes ship together with updates to the conformance suite. A move to consensus-based decisions will be considered as operators increase.

**Future extensions** (out of scope for v0.1): tournaments, WebSocket (same message format), shared ID (as a login method), record signing, cross-server games, sharing of reports/bans across servers.

---

## 15. Comparison with other APIs (Lichess)


Lichess (chess) publishes an API so that third-party apps can use it. This section compares against the OpenAPI that Lichess publishes on GitHub (version 2.0.180, fetched 2026-11-17; `lichess-org/api`). The ideas are close, but there are differences.

| | Lichess | RGSP |
|---|---|---|
| Number of servers | One (`https://lichess.org`) | **A specification. Anyone can run a server; apps let users choose** |
| Accounts and ratings | One pool at Lichess | **Per server** |
| Domain | Chess and variants | **Renju / Gomoku (forbidden moves and opening rules are part of the spec)** |
| Streaming | HTTP NDJSON (`application/x-ndjson`). The first line is `gameFull`, then `gameState`, `chatLine`, `opponentGone` | SSE (required). A `game.state` comes first; resume via `Last-Event-ID`. NDJSON is optional on the same URL, chosen by `Accept` (WebSocket later) |
| Authentication | OAuth 2.0 authorization code + PKCE. **No app registration (any client id)**, `S256` only. Access tokens are long-lived (about a year); no refresh tokens. **Personal access tokens** also exist | OAuth 2.0 authorization code + PKCE; no app registration. Tokens are short-lived with refresh tokens. **Personal tokens** may optionally be offered (§4.5) |
| App identification | **`User-Agent` must carry the site URL, app name or a contact email** (so they can contact developers and announce breaking changes) | **Also required** (browser apps use `Origin`) (§4.6) |
| Sending a move | `POST /api/board/game/{id}/move/{move}` (UCI notation; draw offers via `offeringDraw`) | `POST /games/{id}/actions` (JSON coordinates; `expect_move_number` detects conflicts) |
| Board vs Bot | A Board API for humans and a Bot API that allows engines, separated by endpoint and account type | Distinguished by declaring `kind: "bot"` (no separate endpoints) |
| Limits | One request at a time; wait a minute after a `429` | `429` + `Retry-After`; limits published in `meta.limits` |
| Form of the docs | OpenAPI 3.1, plus a demo app and a list of client libraries | OpenAPI 3.1 (no demo or clients yet) |
| Conformance checks | None (a single implementation) | **Conformance suite and a "conformant" mark** |

In short, Lichess is "one service's API", while RGSP is "**a common spec for many services that speak the same API**": an ordinary API spec plus Renju rules (forbidden moves, openings) and the mechanisms for choosing a server (discovery, directory, conformance).

**Adopted from Lichess:** a required `User-Agent` for apps (§4.6) and personal access tokens (§4.5). Publishing a demo app and client libraries is work outside the spec and has not started.

---

## 16. Current status and open items


**Decided**

| Item | Content |
|---|---|
| Name | RGSP (Renju Game Server Protocol) |
| Structure | Federated: anyone can run a server, apps let users choose. Accounts and ratings are per server |
| Transport | REST + SSE (NDJSON optional; WebSocket later) |
| Rules | `renju.free` and `gomoku` are required. Opening rules follow the renju.net definitions. Forbidden moves are rejected. Renju games allow passes, and two in a row is a draw |
| Clock | No lag compensation |
| Auth | OAuth 2.0 + PKCE; no app registration. Personal tokens are optional. Non-browser apps MUST send a `User-Agent` |
| License | Spec: CC0. Implementations (conformance suite, reference implementation): MIT |
| Change process | Anyone may propose; Fukufuku decides |
| English version | The Japanese version is the source of truth; this English translation sits alongside it |

**Open (does not exist yet / no date set)**

| Item | Current state |
|---|---|
| **Distribution of `renju-core`** | The implementation of forbidden-move detection, winner detection and ratings (TypeScript). The policy is "publish it under MIT together with the reference implementation", but **the timing and repository are undecided.** Until it is published, other operators must implement rules judging themselves |
| **Reference implementation (server)** | **Not started.** Only design direction exists (independent service, dedicated DB) |
| **Directory (server list)** | The steward is Fukufuku and the format is `servers.json`, but **the public URL and the application contact are undecided.** No list exists yet |
| **Conformance suite** | The process is decided (operator self-runs; steward re-runs), but **the suite is not written.** The golden-test fixtures are not written either |
| **Specification repository** | Decided to publish as an independent repository, but **not created.** Whether the spec and the suite share a repository is undecided |
| Load measurements | Not done |

---

## Appendix: OpenAPI


The machine-readable definition is [openapi.yaml](/openapi.yaml) (OpenAPI 3.1): 16 paths and 29 schemas. The YAML syntax and schema references were checked, but it has **not been tried against a real server.**
