This page explains how FriendlyFire works: what a player does from their first visit to the final podium, what each service is responsible for and how it works inside, and why the system is built this way (the **Architecture Decision Records** at the end).

Read it once before your first story. Use it as a reference whenever you need to know where something happens.

> **Status (Oct 30, 2026):** this describes the **target design** for the Nov 23 demo. Most services are still stubs with `TODO(ff)` comments; the project board lists the story that builds each piece, and [Not built yet](#not-built-yet) lists where the repo still disagrees with this page. When a story changes the design, update this page in the same pull request.

## Not built yet

Where the repo disagrees with this page, this page is the plan. Contract changes need a project manager's approval; the story that makes a change also updates the stubs' `TODO(ff)` comments and the who-calls-whom tables in README.md, AGENTS.md and CONTRIBUTING.md. Delete a row when its change is merged.

Classes and modules that simply haven't been written yet (`SecurityConfig`, `FreshnessPolicy`, `PhaseTimers`, `stats.py`, the frontend's API client, ...) aren't listed: their stubs and stories cover them.

| What | Target (this page) | In the repo today | See |
|---|---|---|---|
| Room storage | `room` schema with Flyway; row locks, `NOTIFY`, stored deadlines | Rooms in memory (`InMemoryRoomRepository`, the `room_service.proto` header); no `room` schema in the init script; room-service has no Postgres in Compose | [ADR-025](#adr-025-rooms-are-stored-in-postgres) |
| Disconnects | The question finishes, then a vote; a `PAUSED` phase; a "Pause 1 minute" vote option; a tie pauses | Pause after 15 seconds; `VOTE_OPTION_WAIT` (30 seconds); a tie means WAIT (`room_service.proto`, `QuizRunner`, `SessionEventsListener`) | [ADR-026](#adr-026-disconnects-finish-the-question-then-vote-on-short-pauses) |
| Readiness | Room asks Account; `Player` carries the data status, the Riot tag and "no recent matches" | Room calls `MatchDataService.GetSyncStatus`; `Player.match_data_ready` | [ADR-010](#adr-010-account-owns-sync-status) |
| Account's sync status | An Account RPC (FF-202) returning `SYNCED` / `SYNCING` + estimate / `NOT_SYNCED` / `NOT_LINKED` / `FAILED`; `GET /api/link/riot/status` calls it | No such RPC; the Gateway's status endpoint calls Match Data | [ADR-010](#adr-010-account-owns-sync-status) |
| Match Data's contract | Full-replace syncs; every participant stored; comparison numbers; estimate and queue position in `GetSyncStatus`; called by Account and Quiz Engine only | `match_data_service.proto`: incremental syncs, linked players only, no estimate; Room and the Gateway listed as callers | [ADR-009](#adr-009-full-replace-syncs-with-24-hour-freshness), [ADR-011](#adr-011-what-match-data-stores-and-shows) |
| Quiz Engine's contract | `GenerateQuiz(…, avoid_keys)`; each question has a `key` | Neither field exists | [2.6](#26-starting-the-quiz) |
| Fields the screens show | `RoomSnapshot.end_reason` and `fastest_answer`; `QuizSummary.host_display_name` and `seconds_per_question`; a 3-second get-ready before every question and a 10-second reveal | None of these fields; FF-417 has the countdown only before the first question and a 5-second reveal | [FF-518](Backlog#ff-518-contract-fields-the-finished-screens-need) |
| Account deletion | `RoomService.RemovePlayer` and `ScoringService.AnonymizePlayer`; Account calls Scoring (client and health check) | Neither RPC exists; Account has no Scoring client | [ADR-027](#adr-027-deleted-accounts-become-deleted-player) |
| Riot link callback | The frontend page `/link/riot/callback`, then `POST /api/link/riot/complete` | `GET /api/link/riot/callback` on the Gateway; the proto's `redirect_uri` example points there | [ADR-007](#adr-007-riot-sign-on-only-links-accounts) |
| Gateway dependencies | account, room, scoring | Also match-data (client and health check) | [ADR-010](#adr-010-account-owns-sync-status) |
| Mock RSO | A page listing test players from a gitignored file | The stub redirects straight back with one test player from env vars | [3.8](#38-mock-rso-service-go) |
| Startup rule | `restart: unless-stopped`; migrations wait about a minute for Postgres | FF-002, in review | [4.4](#44-health-checks) |
| `breaking-change` label | Skips `buf breaking` | In review (the stub-setup PR) | [4.1](#41-contracts-and-generated-code) |
| Code owners | Saswat owns every path | `CODEOWNERS` covers only `/proto/` and `/gen/`; it needs a `* @SaswatM-62` line | [ADR-020](#adr-020-one-reviewer-squash-merges-one-required-check) |

## Contents

1. [The big picture](#1-the-big-picture)
2. [User flow, from scratch](#2-user-flow-from-scratch)
3. [How each service works](#3-how-each-service-works)
4. [Cross-cutting concerns](#4-cross-cutting-concerns)
5. [Architecture Decision Records](#5-architecture-decision-records)
6. [Glossary](#6-glossary)

---

## 1. The big picture

**FriendlyFire** is free, personalized trivia built from friends' own VALORANT matches. A group of friends joins a room with a short code, and the app asks questions like *"Who is most likely to hit the leg of an opponent agent in the game?"*. The answers are always one of the players in the room.

The system is a set of small services that talk to each other over **gRPC**. Browsers only ever talk to the **Gateway**: over HTTP for normal requests, and over a **WebSocket (STOMP)** for everything live in a room. **gRPC inside, HTTP at the edges:** the Gateway translates browser requests into gRPC calls, and services use HTTP only for outside systems (Auth0, Riot Sign-On, HenrikDev/Riot). The one other publicly reachable service is the mock RSO, and only in the deployed dev environment.

```mermaid
flowchart LR
    subgraph Browser
        FE["Frontend<br/>Next.js"]
    end
    A0["Auth0<br/>(sign-in)"]
    FE -- "sign in" --> A0
    FE -- "HTTP /api/*<br/>STOMP /ws" --> GW["gateway-service<br/>Java"]

    GW -- gRPC --> AC["account-service<br/>Java"]
    GW -- gRPC --> RM["room-service<br/>Java"]
    GW -- gRPC --> SC["scoring-service<br/>Python"]

    RM -- gRPC --> QZ["quiz-engine-service<br/>Python"]
    RM -- gRPC --> SC
    RM -- gRPC --> AC
    AC -- gRPC --> SC

    QZ -- gRPC --> MD["match-data-service<br/>Go"]
    AC -- gRPC --> MD
    AC -- "HTTP (OAuth)" --> RSO["mock-rso-service (Go)<br/>→ Riot Sign-On later"]
    MD -- HTTPS --> HD["HenrikDev API<br/>→ Riot API later"]

    AC --- PG[("Postgres<br/>account schema")]
    SC --- PG2[("Postgres<br/>scoring schema")]
    RM --- PG4[("Postgres<br/>room schema")]
    MD --- PG3[("Postgres<br/>matchdata schema")]
```

### Services at a glance

| Service | Language | Port | Owns data | In one sentence |
|---|---|---|---|---|
| **frontend** | Next.js (TypeScript) | 3000 | — | Every screen the player sees; signs in with Auth0 and talks only to the Gateway. |
| **gateway-service** | Java, Spring Boot | 8080 (HTTP + `/ws`) | — | The only public backend: checks sign-in, turns HTTP and STOMP messages into gRPC calls, and relays live room events. |
| **account-service** | Java, Spring Boot | 9091 | `account` schema | Users, Riot account linking, and whether each player's match data is fresh. |
| **room-service** | Java, Spring Boot | 9092 | `room` schema | Runs rooms and quizzes: lobby, settings, timers, answers, grading, disconnects and votes. |
| **quiz-engine-service** | Python, grpc.aio | 9093 | — | Turns players' match stats into "pick the player" questions. Stateless. |
| **scoring-service** | Python, grpc.aio | 9094 | `scoring` schema | Points, scoreboards, and finished quizzes for the history page. |
| **match-data-service** | Go, grpc-go | 9095 | `matchdata` schema | Fetches, stores and serves players' match stats, within the API's rate limit. |
| **mock-rso-service** | Go, net/http | 8090 | — | A fake Riot Sign-On, used until Riot approves our production key. |
| **postgres** | Postgres 16 | 5432 | — | One database, one schema per service that owns tables (`account`, `room`, `scoring`, `matchdata`). |

### Who calls whom

Every caller gets its gRPC clients through **dependency injection** (constructor parameters), so tests can swap in fakes.

| Service | Calls |
|---|---|
| frontend | gateway-service (HTTP and WebSocket), Auth0 |
| gateway-service | account, room, scoring |
| account-service | match-data, scoring (gRPC), postgres, mock-rso (HTTP) |
| room-service | quiz-engine, scoring, account, postgres |
| quiz-engine-service | match-data |
| scoring-service | postgres |
| match-data-service | postgres, HenrikDev (HTTPS) |
| mock-rso-service | nothing |

> Room calls **Account** (not Match Data) to find out whether players are ready, because Account owns sync status ([ADR-010](#adr-010-account-owns-sync-status)). Account calls **Scoring** only to anonymize a player who deletes their account ([ADR-027](#adr-027-deleted-accounts-become-deleted-player)).

---

## 2. User flow, from scratch

Each step has two parts: **what the player sees**, and **what happens behind the scenes**, with the endpoints, RPCs and tables involved.

### 2.1 First visit and sign-in

**The player sees:** the home page explains FriendlyFire and offers **Sign in**. They choose Google or email/password on Auth0's page, and always land back on the **home page**.

**Behind the scenes**

```mermaid
sequenceDiagram
    actor P as Player
    participant FE as Frontend
    participant A0 as Auth0
    participant GW as Gateway
    participant AC as Account
    participant MD as Match Data
    P->>FE: Sign in
    FE->>A0: redirect to Auth0
    A0-->>FE: callback with tokens (stored in an encrypted HttpOnly cookie)
    FE->>GW: GET /api/me (Bearer access token)
    GW->>GW: check token (issuer, audience, expiry, verified email)
    GW->>AC: EnsureUser(auth_subject, email, name)
    AC->>AC: find or create user (users table)
    opt linked and data not fresh
        AC->>MD: SyncPlayer (start a background sync)
    end
    AC-->>GW: user (+ Riot link)
    GW-->>FE: 200 user
    FE-->>P: home page
```

1. The Auth0 Next.js SDK stores the tokens in an encrypted, `HttpOnly` cookie, so browser JavaScript can't read them. See [ADR-022](#adr-022-staying-signed-in).
2. Email/password accounts must **verify their email**. The Gateway refuses unverified accounts with a "verify your email" message.
3. `EnsureUser` turns the Auth0 subject (e.g. `google-oauth2|1234`) into **our own `user_id`** (a UUID). Every service uses `user_id`, never the Auth0 subject.
4. If the player has a linked Riot account whose data is more than 24 hours old, `EnsureUser` starts a sync. Sign-in never fails because Match Data is down.
5. After sign-in the player always lands on the home page; there are no return URLs, so sign-in can't be abused to redirect elsewhere. If they arrived through an invite link, the home page offers **"Join room K7QM2X?"**.
6. **Before Riot approves us**, the live site is invite-only: only verified emails on the tester list get in ([ADR-021](#adr-021-invite-only-live-site-before-riot-approval)).

### 2.2 Linking a Riot account

**The player sees:** on **Profile**, a short panel explains what FriendlyFire uses (their Competitive and Unrated matches from the last 30 days, shown only to people in their room) with a link to the Privacy Policy. They press **Link Riot account**, approve on Riot's sign-on screen (the mock until approval), and come back to Profile with their Riot ID shown and "Syncing your matches · ~2 min" (the sync banner, [2.3](#23-match-sync-and-freshness)).

**Behind the scenes**

```mermaid
sequenceDiagram
    actor P as Player
    participant FE as Frontend
    participant GW as Gateway
    participant AC as Account
    participant RSO as Mock RSO / Riot Sign-On
    participant MD as Match Data
    P->>FE: Link Riot account
    FE->>GW: POST /api/link/riot/start (Bearer token)
    GW->>AC: StartRiotLink(user_id, redirect_uri = app/link/riot/callback)
    AC->>AC: create one-time state (10 min, single use)
    AC-->>GW: authorizeUrl
    GW-->>FE: authorizeUrl
    FE->>RSO: browser goes to /authorize
    P->>RSO: approve (mock: pick a test player)
    RSO-->>FE: redirect to app/link/riot/callback?code=…&state=…
    FE->>GW: POST /api/link/riot/complete {code, state} (Bearer token)
    GW->>AC: CompleteRiotLink(user_id, code, state)
    AC->>RSO: /token (swap code for access token)
    AC->>RSO: /riot/account/v1/accounts/me
    RSO-->>AC: PUUID, game name, tag line, region
    AC->>AC: save riot_links row, then discard the token
    AC->>MD: SyncPlayer(user_id, "valorant", PUUID, region)
    AC-->>GW: Riot link
    GW-->>FE: 200, then show Profile
```

1. **Riot redirects to a frontend page, not the Gateway.** A browser redirect carries no sign-in token, so the frontend's `/link/riot/callback` page reads `code` and `state` and sends them to the Gateway itself, with the player's token. That way the Gateway knows who is finishing the link.
2. `state` protects against forged or hijacked links: it must exist, be unexpired, **belong to the signed-in user**, and is used up once checked.
3. **Riot's token is thrown away** right after looking up the PUUID. Match data is fetched with our API key, so we never need the player's token again ([ADR-007](#adr-007-riot-sign-on-only-links-accounts)).
4. **The PUUID never leaves Account and Match Data.** No Gateway response contains it.
5. Errors are shown on Profile: state invalid or expired, Riot account already linked to someone else, or sign-on unreachable. If the player pressed **Deny**, the callback page shows that without calling the Gateway, and nothing is saved.

### 2.3 Match sync and freshness

**The player sees:** while their sync runs, a **banner on every page** says "Syncing your matches · ~2 min" and counts down, whatever page they're on. When it finishes, the banner disappears. In a lobby, a player whose data isn't ready also shows **"waiting for data to sync · ~N min"**, and the host can't start until everyone's data is fresh.

**Behind the scenes**

1. Match Data queues a **sync job**. Only one sync runs per player; asking again while one is running does nothing.
2. The sync fetches **every Competitive and Unrated match from the last 30 days** from HenrikDev (later Riot's API). Every request goes through a **rate limiter** shared by all syncs (HenrikDev allows 30 requests a minute), so a sync can take minutes.
3. The **estimated time** comes from the player's position in the queue and the average number of requests a sync needs, using the limiter's own estimate.
4. When the fetch finishes, the player's old data is **replaced in one transaction**. If the fetch fails, the old data stays and the status becomes `FAILED` with a short, safe message.
5. Data counts as **fresh for 24 hours**. Account applies the rule: `SYNCED` (fresh), `SYNCING` (with an estimate), `NOT_SYNCED` (over 24 hours old), `NOT_LINKED` or `FAILED`. A player whose data isn't `SYNCED` **can't start or be in a quiz** until the sync finishes.
6. Freshness is checked at **sign-in** (`EnsureUser`) and whenever anyone asks Account for a player's status (the banner, the lobby). **Account starts a sync itself** whenever it finds a linked player's data stale, so a stale player never has to do anything.
7. **The banner:** the frontend's layout asks `GET /api/link/riot/status` when the app loads and every 10 seconds while the status is `SYNCING`, and shows the banner on every page until it's `SYNCED`.
8. **Expect waits.** Friends who meet the next day all have day-old data, and every sync shares HenrikDev's 30-requests-a-minute limit, so at busy times the queue (and the estimate) grows. The banner shows the wait, and syncing at sign-in means data is often ready by the time the room is.

See [ADR-008](#adr-008-henrikdev-now-riots-api-after-approval), [ADR-009](#adr-009-full-replace-syncs-with-24-hour-freshness) and [ADR-011](#adr-011-what-match-data-stores-and-shows).

### 2.4 Creating and joining a room

**The player sees:** **Create room** on the home page gives a 6-character code (e.g. `K7QM2X`) and a **Copy invite link** button. Friends join by typing the code or opening `/room/K7QM2X`.

**Behind the scenes**

1. `POST /api/rooms` → `RoomService.CreateRoom`: new code (no look-alike characters like 0/O or 1/I/L), phase `LOBBY`, default settings (10 questions, 20 seconds each), caller as host.
2. `POST /api/rooms/{code}/join` → `RoomService.JoinRoom`:
   - **2–8 players** per room; a 9th gets "room is full".
   - Once a quiz has started, newcomers can't join.
   - A player who is already in the room (refresh, dropped connection) keeps their place.
   - **One room at a time:** joining a new room makes the player leave the old one.
   - Two players with the same display name are told apart with their Riot tag, e.g. "Sam (NA1)".
3. The browser opens the WebSocket (`/ws`, STOMP) with its access token and subscribes to `/topic/room/K7QM2X`. The first message is a full **snapshot** of the room.

### 2.5 The lobby

**The player sees:** the players list (host crown, sync tags, connection bars), the host's settings (5–20 questions, 10–45 seconds each), and a **Start** button that explains why it's disabled until everyone is ready.

**Behind the scenes**

1. Every change in a room (someone joins, settings change, someone's data becomes ready) is a **room event**. Each event carries the **whole room snapshot**, so the frontend simply replaces its state ([ADR-003](#adr-003-stomp-over-websocket-with-full-snapshots)).
2. Room asks Account for every player's data status when they join and every few seconds in the lobby. When someone becomes `SYNCED`, Room publishes `PLAYER_DATA_READY`.
3. A `SYNCED` player with **no recent matches** gets a "no recent matches" tag: they can play, but can't be the answer to any question.
4. Host-only actions (`/app/room/{code}/settings`, `/kick`, `/start`) are checked on the server; hiding a button is not protection.
5. **Network bars:** the frontend pings the Gateway every 3 seconds (`/app/ping` → `/user/queue/pong`) and turns the round trip into **GOOD** (<150 ms), **FAIR** (150–300 ms) or **POOR** (>300 ms or missed pings). Changes are reported to Room, which shows them to everyone.
6. If the host is disconnected in the lobby for 30 seconds, the next player becomes host.

### 2.6 Starting the quiz

**The player sees:** the host presses **Start**, everyone sees a 3-2-1 countdown.

**Behind the scenes**

```mermaid
sequenceDiagram
    participant GW as Gateway
    participant RM as Room
    participant AC as Account
    participant QZ as Quiz Engine
    participant MD as Match Data
    participant SC as Scoring
    GW->>RM: StartQuiz(code, host user_id)
    RM->>AC: data status of every player
    alt someone isn't SYNCED, or fewer than 2 players
        RM-->>GW: FAILED_PRECONDITION "Sam is still syncing"
    else everyone ready
        RM->>QZ: GenerateQuiz(players, question_count, avoid_keys)
        QZ->>MD: GetPlayerMatchStats(user_ids, last 30 days)
        MD-->>QZ: stats + comparison numbers (room players only)
        QZ-->>RM: all questions WITH answers
        RM->>SC: StartQuiz(quiz_id, players, settings)
        RM->>RM: QuizRunner: phase STARTING (3 s countdown)
    end
```

1. **All questions are generated up front**, in one call. Nothing waits on Match Data during play.
2. The questions include the correct answers. They **stay on the server, in Room's tables**; browsers only get the answer at the reveal ([ADR-014](#adr-014-the-server-decides-time-and-answers)).
3. On **play again**, Room passes the previous quiz's question keys so they aren't repeated.
4. Generating a quiz can take a few seconds, so this call has a longer deadline (about 15 seconds) than other calls (3 seconds).

### 2.7 Playing a round

**The player sees:** the question, the players as big answer buttons, and a timer bar. They tap a name to lock in; avatars light up as others answer. Then the **reveal**: the correct player, an explanation ("Sam hit 9% of his shots in the legs across his last 42 matches"), everyone's picks and points, and the scoreboard animating.

**Behind the scenes**

1. `QuizRunner` moves the room through phases with deadlines from an injected `Clock`:

```mermaid
stateDiagram-v2
    [*] --> LOBBY
    LOBBY --> STARTING: host presses Start
    STARTING --> QUESTION: after 3 s
    QUESTION --> REVEAL: timer ends, or everyone connected answered
    REVEAL --> QUESTION: after 5 s, if questions remain and nobody is disconnected
    REVEAL --> FINISHED: after the last question
    REVEAL --> VOTE: a player is disconnected
    VOTE --> PAUSED: Pause 1 minute (up to 3 minutes in total)
    PAUSED --> QUESTION: the player comes back
    PAUSED --> VOTE: the minute ends and they're still gone
    VOTE --> QUESTION: Continue without them
    VOTE --> FINISHED: End quiz, or fewer than 2 players
    FINISHED --> STARTING: host presses Play again
    FINISHED --> [*]: room closes
```

2. An answer goes `/app/room/{code}/answer` → Gateway → `RoomService.SubmitAnswer`. Room records **the time the answer arrived**, never a time sent by the browser. One answer per player per question; a second one is rejected.
3. Others see *that* a player answered (`PLAYER_ANSWERED`), never *what* they picked.
4. When the round ends, Room grades the answers and calls `ScoringService.RecordRound` **once per round** with everyone's answers. Scoring returns the round's points and the updated scoreboard.
5. **Points:** correct = 500 + 500 × (time left ÷ time limit), rounded; wrong or no answer = 0. Equal totals share a rank (1, 1, 3).
6. The timer bar uses the server's deadline, corrected for the difference between the browser's clock and the server's.

### 2.8 Disconnects, reconnects and votes

**The player sees:** if their connection drops, a "Reconnecting…" banner; the app reconnects by itself and returns them to wherever the quiz is. Others see the player as disconnected, but **the current question carries on** without them. When that question's reveal ends and the player is still gone, everyone else votes: **Pause 1 minute**, **Continue without them**, or **End quiz**.

**Behind the scenes**

1. When a WebSocket closes, the Gateway's `SessionEventsListener` calls `RoomService.ReportDisconnected`.
2. The frontend reconnects with backoff (getting a fresh token first), calls `POST /api/rooms/{code}/join` again and resubscribes. Because every event carries the full snapshot, nothing is lost.
3. **One live connection per player, and the newest wins:** opening the room in a second tab or device takes over, and the old connection is closed with `ALREADY_CONNECTED`. Taking over isn't reported as a drop ([ADR-017](#adr-017-one-live-websocket-per-player)).
4. **The question is never interrupted.** A disconnected player simply doesn't answer it (0 points). The vote happens **between questions**, after the reveal.
5. **Pauses:** each pause lasts **1 minute**, and pauses can add up to **3 minutes** in total per quiz. If the player comes back during a pause, the quiz continues with the next question. If the minute ends and they're still gone, the room **votes again**. Once 3 minutes of pauses have been used, the vote only offers Continue or End.
6. **Votes:** most votes wins. On a tie, the room pauses if pause time is left, otherwise it continues without the player. **Continue** marks the player `SITTING_OUT` (they can still come back). **End quiz** finalizes with the scores so far. If fewer than 2 connected players remain, the quiz ends.
7. **Abandoned rooms** close by themselves: when everyone has been disconnected for 5 minutes, or nothing has happened for 2 hours.

See [ADR-026](#adr-026-disconnects-finish-the-question-then-vote-on-short-pauses).

### 2.9 Final standings, play again and history

**The player sees:** a podium for the top 3 with confetti for the winner, then **Play again** (host) or **Back to home**. The **History** page lists past quizzes (date, players, your rank, winner); opening one shows its final scoreboard.

**Behind the scenes**

1. At the end, Room calls `ScoringService.FinalizeQuiz` with the rounds played and the end reason (`COMPLETED`, `VOTED_TO_END` or `NOT_ENOUGH_PLAYERS`).
2. History: `GET /api/history` → `ScoringService.GetPlayerHistory` (20 per page, up to 50, with page tokens). `GET /api/quizzes/{quizId}` → `GetQuizResult`; players can only open quizzes they played in.
3. Scoring saves each player's display name **as it was in that quiz**, so history doesn't change when someone renames.

### 2.10 Managing the account

| The player… | Endpoint → RPC | What happens |
|---|---|---|
| changes their display name | `PATCH /api/me` → `UpdateDisplayName` | 1–24 characters after trimming. |
| unlinks Riot | `DELETE /api/link/riot` → `UnlinkRiot` | Deletes the link, then `MatchDataService.DeletePlayerData` (the matches synced for them). Status becomes `NOT_LINKED`. Their stats may still exist as a participant in matches synced for friends who consented; they're never shown, because they're no longer linked ([ADR-011](#adr-011-what-match-data-stores-and-shows)). |
| deletes their account | `DELETE /api/me` → `RoomService.RemovePlayer`, then `DeleteAccount` | Takes them out of any room, deletes their match data, link and user, and asks Scoring to show them as **"Deleted player"** in past quizzes ([ADR-027](#adr-027-deleted-accounts-become-deleted-player)). The Gateway drops its cached sign-in for them. Their Auth0 login remains; signing in again starts a fresh account. |
| signs out | Auth0 SDK logout | Clears the app cookie and the Auth0 session; the WebSocket closes. |
| comes back days later | — | Still signed in while the session lasts ([ADR-022](#adr-022-staying-signed-in)); stale match data re-syncs at sign-in. |

---

## 3. How each service works

This section is the reference for working **inside** a service. Each subsection follows the same order:

1. **Responsibilities:** what the service owns, and what it deliberately doesn't do.
2. **Interface:** the RPCs or endpoints it offers, who calls them, and the errors they return.
3. **Data:** the tables it owns.
4. **Inside the service:** the main classes or modules and what each is for.
5. **Key flows:** step by step, the operations you'll most often touch.
6. **Rules:** invariants and concurrency rules that must not break.
7. **When things fail:** what happens when a dependency is down.
8. **Configuration, health and tests.**
9. **Where to start** in the code, and the stories that build it.

### Conventions shared by every backend service

- **Constructor injection only.** Every dependency (gRPC clients, repositories, the `Clock`, HTTP clients) is passed in through a constructor. Wiring happens in one place: `config/` in Java, `bootstrap.py` in Python, `cmd/<svc>/main.go` in Go. Tests build the same objects with fakes.
- **Environment variables only** for configuration (`.env.example` lists them all).
- **An injected `Clock`** wherever time matters (deadlines, expiry, freshness), so tests control time instead of sleeping.
- **gRPC status codes for errors.** Every RPC's comment in the `.proto` lists its errors; implement exactly those. Never put error details in a response message.
- **Two health services:** `grpc.health.v1` (liveness) and `DependencyHealthService` (the dependency tree, [4.4](#44-health-checks)).
- **Logging:** structured JSON with the request ID the Gateway passes in gRPC metadata. Never log tokens, API keys, emails or PUUIDs.
- **Stubs:** every RPC not built yet returns `UNIMPLEMENTED` and carries a `TODO(ff)` comment; the GitHub issue for the story links to it. Remove the comment in the PR that implements it.

---

### 3.1 frontend (Next.js)

#### Responsibilities

- Every screen: home, profile, the room (lobby, question, reveal, vote, pause, podium), history, the status page, and the legal pages.
- Sign-in through Auth0, and holding the player's session.
- Talking to the backend **only through the Gateway**: HTTP for requests, one WebSocket for live room updates.
- **Not** responsible for any rule that matters for fairness or security: timing, scoring, who can do what. The server decides; the frontend displays.

#### Pages

| Route | What it shows | Calls |
|---|---|---|
| `/` | Signed out: what FriendlyFire is, Sign in. Signed in: Create room, Join with a code, a prompt to link Riot, "Join room K7QM2X?" after an invite link | `POST /api/rooms`, `POST /api/rooms/{code}/join` |
| `/profile` | Display name, linked Riot ID or Link button with the "what we use" panel, sync status, Unlink, Delete account | `GET`/`PATCH`/`DELETE /api/me`, `/api/link/riot/*` |
| `/link/riot/callback` | Finishes Riot linking, then goes to Profile | `POST /api/link/riot/complete` |
| `/room/[roomCode]` | The whole room experience: lobby → countdown → question → reveal → vote/pause → podium | `GET /api/rooms/{code}`, WebSocket |
| `/history` | Past quizzes and a quiz's final scoreboard | `GET /api/history`, `GET /api/quizzes/{id}` |
| `/status` | The dependency health tree and realtime ping (admin-only in production) | `GET /api/health/deep`, `/app/ping` |
| `/terms`, `/privacy` | Legal pages; Riot's notice is in the footer of every page | — |

#### Inside the frontend

| Piece | Where | Job |
|---|---|---|
| Auth | Auth0 Next.js SDK | Sign-in, sign-out, the encrypted `HttpOnly` session cookie, and access tokens (refreshed silently) |
| API client | `src/lib/api.ts` | Adds the access token, calls the Gateway, turns the standard error JSON into toasts. Types are **generated** from the Gateway's OpenAPI docs, so they can't drift. |
| Realtime types | `src/lib/api-types.ts` | Typed shapes for every STOMP message (room snapshot, events, errors) |
| `useRoomSocket` | `src/lib/` | Opens the STOMP connection with the token, subscribes to `/topic/room/{code}` and `/user/queue/errors`, sends `/app/room/{code}/*`, reconnects with backoff |
| Room state | the room page | Holds **the latest snapshot**. Every event replaces it; nothing is patched or merged. Screens are a function of `snapshot.phase`. |
| Clock offset | `src/lib/` | Estimates the difference between the browser's clock and the server's (from ping round trips), so timer bars match `phase_deadline` |
| Network bar | header | Pings every 3 seconds, shows GOOD / FAIR / POOR, reports changes to `/app/room/{code}/connection-quality` |
| Sync banner | app layout | Polls `GET /api/link/riot/status` on load and every 10 seconds while syncing; shows "Syncing your matches · ~N min" on every page |
| Sound | `src/lib/sound.ts` | Countdown, lock-in, correct/wrong, reveal, podium. On by default; mute is remembered in `localStorage`; audio unlocks on the first click or tap (browser rule) |
| Fake backend | `src/mocks/` | With `NEXT_PUBLIC_FAKE_BACKEND=true`, MSW fakes REST and a fake room plays a scripted quiz. Never in production builds. |

#### Key flows

**Rendering a room**
1. Load `GET /api/rooms/{code}`. If the player isn't a member, call `POST /api/rooms/{code}/join` first.
2. Connect the WebSocket (if not already connected) and subscribe to the room topic. The first message is a `SNAPSHOT`.
3. On every event, replace the stored snapshot and re-render. Use `event.type` only for effects (a toast when someone joins, a sound on reveal), never to change state.

**Answering**
1. The player taps an option; the button locks immediately (optimistic), and the frontend sends `/app/room/{code}/answer` with `questionId` and `optionId`.
2. If an error arrives on `/user/queue/errors` (time's up, already answered), unlock and show it.
3. The snapshot's `answeredCurrentQuestion` flag for the player confirms it.

**Reconnecting**
1. On a dropped connection, show "Reconnecting…", get a fresh token, and reconnect with backoff (1, 2, 4… seconds, capped).
2. If closed with `ALREADY_CONNECTED` (the room was opened somewhere else), show "You're playing in another tab or on another device" with **Play here** (which reconnects and takes over), and stop retrying. If closed with `ACCOUNT_DELETED`, offer to sign out.
3. After reconnecting, rejoin the room and resubscribe; the new `SNAPSHOT` puts the screen back where the quiz is.

#### Rules

- Never decide anything the server decides: who is host, whether time is up, who is correct.
- Never store tokens in `localStorage`; the SDK's cookie and in-memory tokens only.
- Every screen works at 375 px wide and respects `prefers-reduced-motion`.

#### Configuration, health and tests

- **Env vars:** `NEXT_PUBLIC_GATEWAY_URL`, `NEXT_PUBLIC_WS_URL`, `NEXT_PUBLIC_FAKE_BACKEND`, Auth0 settings.
- **Tests:** Vitest + React Testing Library with MSW (the same fakes as the fake backend); Playwright end-to-end tests in `e2e/`.
- **Hosting:** AWS Amplify at `app.<domain>`.

#### Where to start

`src/app/` (pages), `src/lib/` (API client, types, socket hook), `src/mocks/` (fake backend). Stories: FF-102, FF-502–FF-514, FF-309, FF-310, FF-610.

---

### 3.2 gateway-service (Java, Spring Boot)

#### Responsibilities

- The **only** public backend: everything a browser does goes through it.
- Checking who the caller is (Auth0 tokens) and turning that into our `user_id`.
- Translating HTTP requests and STOMP messages into gRPC calls, and gRPC results back into JSON.
- Relaying live room events from Room to the browsers in that room.
- Protection at the edge: rate limits, CORS, security headers, message size limits, the invite-only list.
- **Not** responsible for business rules or data: it has no database, and every decision (can this player kick? is the room full?) is made by the service it calls.

#### HTTP endpoints

These are the endpoints the **frontend** calls. The Gateway handles each one by calling the service in the second column **over gRPC**; none of those services has HTTP endpoints of its own.

| Endpoint | Calls (over gRPC) | Success | Notes |
|---|---|---|---|
| `GET /api/health` | — | 200 | Public liveness, used by Docker and scripts |
| `GET /api/health/deep` | `CheckDependencies` on account, room, scoring | 200 (always) | The dependency tree; admin-only in production |
| `GET /api/me` | `AccountService.EnsureUser` | 200 user | Creates the user on their first visit |
| `PATCH /api/me` | `UpdateDisplayName` | 200 user | 400 for an empty or too-long name |
| `DELETE /api/me` | `RoomService.RemovePlayer`, then `DeleteAccount` | 204 | Takes the player out of any room first; also drops the cached sign-in |
| `POST /api/link/riot/start` | `StartRiotLink` | 200 `{authorizeUrl}` | `redirect_uri` is the frontend's `/link/riot/callback` |
| `POST /api/link/riot/complete` | `CompleteRiotLink` | 200 Riot link | Body `{code, state}` |
| `DELETE /api/link/riot` | `UnlinkRiot` | 204 | |
| `GET /api/link/riot/status` | Account's sync-status RPC | 200 `{status, estimatedSeconds, lastSyncedAt}` | Feeds the sync banner |
| `POST /api/rooms` | `RoomService.CreateRoom` | 201 snapshot | |
| `POST /api/rooms/{code}/join` | `JoinRoom` | 200 snapshot | 404, 409 (full, already started) |
| `GET /api/rooms/{code}` | `GetRoomSnapshot` | 200 snapshot | 403 if not a member |
| `GET /api/history` | `ScoringService.GetPlayerHistory` | 200 page | `?pageSize=&pageToken=` |
| `GET /api/quizzes/{quizId}` | `GetQuizResult` | 200 summary | 403 if you didn't play in it |
| `/api/docs` | — | — | Generated OpenAPI reference |

#### STOMP destinations (WebSocket at `/ws`)

| Destination | Direction | Becomes |
|---|---|---|
| `/topic/room/{code}` | server → room members | Every `RoomEvent`, as camelCase JSON with a full snapshot |
| `/app/room/{code}/leave` | browser → server | `LeaveRoom` |
| `/app/room/{code}/kick` `{targetUserId}` | browser → server | `KickPlayer` |
| `/app/room/{code}/settings` `{questionCount, secondsPerQuestion}` | browser → server | `UpdateSettings` |
| `/app/room/{code}/start` | browser → server | `StartQuiz` (longer deadline) |
| `/app/room/{code}/answer` `{questionId, optionId}` | browser → server | `SubmitAnswer` |
| `/app/room/{code}/vote` `{option}` | browser → server | `CastVote` |
| `/app/room/{code}/connection-quality` `{quality}` | browser → server | `ReportConnectionQuality` |
| `/user/queue/errors` | server → one player | Errors for that player's actions |
| `/app/ping` → `/user/queue/pong` `{t}` | both | Round-trip time for the network bar |

#### Inside the Gateway

| Package / class | Job |
|---|---|
| `config/GrpcClientsConfig` | Builds one channel and stub per service from the `*_GRPC_ADDR` variables, with default deadlines (3 s; ~15 s for `StartQuiz`) |
| `config/SecurityConfig` | Spring Security resource server: validates Auth0 tokens, requires verified email, decides which routes are public |
| `security/UserResolver` | Auth0 subject → `user_id` via `EnsureUser`, cached for a few minutes; evicts on account deletion |
| `web/*Controller` | `MeController`, `RiotLinkController`, `RoomController`, `HistoryController`: thin translators, no logic |
| `health/DeepHealthController` | `GET /api/health/deep`: the dependency tree. `GET /api/health` is Actuator's simple health group (forwarded by `config/WebConfig`) |
| `web/ErrorHandling` | `@ControllerAdvice` mapping gRPC status → HTTP status and the standard error JSON |
| `config/WebSocketConfig` | STOMP endpoint `/ws`, allowed origin, broker prefixes (`/topic`, `/queue`, `/app`, `/user`), heartbeats, message size limit |
| `realtime/ConnectInterceptor` | Checks the token on `CONNECT`, attaches `user_id`, keeps one live connection per player (the newest wins), checks room membership on `SUBSCRIBE` and `SEND` |
| `realtime/RoomSocketController` | One handler per `/app/room/{code}/*` destination → the matching `RoomService` RPC |
| `realtime/RoomEventRelay` | One `StreamRoomEvents` per room with players connected here; forwards events to `/topic/room/{code}`; reopens after a room-service restart |
| `realtime/SessionEventsListener` | On disconnect: `ReportDisconnected`; frees the player's connection slot |
| `realtime/PingController` | `/app/ping` → `/user/queue/pong` echo |
| `protection/*` | Bucket4j rate limits, security headers, invite-only list (production) |

#### Key flows

**An HTTP request** (`POST /api/rooms`)
1. `SecurityConfig` validates the token (issuer, audience, expiry, signature, verified email); in production, the invite list is checked.
2. `UserResolver` turns the subject into a `user_id`.
3. The rate limiter checks this user and IP.
4. `RoomController` calls `RoomService.CreateRoom(user_id, display_name)` with a 3-second deadline.
5. The Protobuf snapshot is converted to camelCase JSON and returned as `201`. Any gRPC error goes through `ErrorHandling`.

**A WebSocket session**
1. `CONNECT` with the token → `ConnectInterceptor` validates it and attaches `user_id`. If the player already has a live connection, that one is closed with `ALREADY_CONNECTED` and the new one takes over. The token isn't checked again while the connection lasts ([ADR-022](#adr-022-staying-signed-in)).
2. `SUBSCRIBE /topic/room/{code}` → membership is checked with Room; `RoomEventRelay` opens the room's event stream if this Gateway doesn't have one yet.
3. `SEND /app/room/{code}/answer` → `RoomSocketController` calls `SubmitAnswer` with the session's `user_id` (never one from the body); errors go to `/user/queue/errors`.
4. Socket closes → `SessionEventsListener` calls `ReportDisconnected`; when the last player of a room disconnects from this Gateway, the relay closes that room's stream.

#### Rules

- The `user_id` always comes from the validated token or session.
- No business logic: if a check needs room or account state, ask the owning service.
- Nothing internal leaks: no stack traces, internal hostnames or service names in responses.
- Every gRPC call has a deadline.

#### When things fail

| If… | Then… |
|---|---|
| A service is down or slow | That request gets 503 within its deadline; other requests keep working |
| room-service restarts | Open relay streams end; the relay reopens them and browsers receive a fresh `SNAPSHOT` |
| Auth0 is unreachable | Tokens already issued still validate (signing keys are cached); new sign-ins fail at Auth0 |

#### Configuration, health and tests

- **Env vars:** `ACCOUNT_GRPC_ADDR`, `ROOM_GRPC_ADDR`, `SCORING_GRPC_ADDR`, `FRONTEND_ORIGIN`, `APP_ENV`, Auth0 issuer and audience.
- **Health dependencies:** account, room, scoring.
- **Tests:** MockMvc for every controller (including error mapping); a `WebSocketStompClient` test for connect, subscribe, send and ping; in-process fake gRPC servers instead of mocks.

#### Where to start

`web/`, `realtime/`, `config/GrpcClientsConfig.java`. Stories: FF-005, FF-006, FF-103, FF-104, FF-303 (REST), FF-304, FF-305, FF-308 (listener), FF-415 (history), FF-601, FF-602, FF-618, plus the STOMP handlers in FF-306, FF-416, FF-418, FF-419.

---

### 3.3 account-service (Java, Spring Boot)

#### Responsibilities

- FriendlyFire users: creating them on first sign-in, display names, deletion.
- Linking Riot accounts through Riot Sign-On (the mock until approval).
- **Owning the freshness rule:** deciding whether each player's match data is `SYNCED`, and starting syncs when it isn't.
- **Not** responsible for fetching or storing matches (Match Data does that) or for sign-in itself (Auth0).

#### Interface

| RPC | Called by | What it does | Errors |
|---|---|---|---|
| `EnsureUser(auth_subject, email, suggested_display_name)` | Gateway | Finds or creates the user; starts a sync if linked and stale | — |
| `GetUser(user_id)` | Gateway | User + Riot link (never the PUUID) | `NOT_FOUND` |
| `UpdateDisplayName(user_id, display_name)` | Gateway | Trims and saves 1–24 characters | `INVALID_ARGUMENT`, `NOT_FOUND` |
| `StartRiotLink(user_id, redirect_uri)` | Gateway | Creates a one-time state, returns the authorize URL | — |
| `CompleteRiotLink(user_id, code, state, redirect_uri)` | Gateway | Checks state, swaps the code, looks up the Riot account, saves the link, starts a sync | `INVALID_ARGUMENT` (state), `ALREADY_EXISTS` (linked elsewhere), `UNAVAILABLE` (sign-on down) |
| `UnlinkRiot(user_id)` | Gateway | Deletes the link, then Match Data's data for the player | — |
| `DeleteAccount(user_id)` | Gateway | Deletes match data, link and user, anonymizes in Scoring (the Gateway removes the player from rooms first) | — |
| Sync status (FF-202) `(user_ids)` | Gateway, Room | Each player's `SYNCED` / `SYNCING` + estimate / `NOT_SYNCED` / `NOT_LINKED` / `FAILED`; starts syncs for stale players | — |

#### Data (`account` schema, Flyway)

| Table | Columns | Keys and rules |
|---|---|---|
| `users` | `user_id` UUID, `auth_subject`, `email`, `display_name`, `created_at` | PK `user_id`; unique `auth_subject` |
| `riot_links` | `user_id`, `puuid`, `game_name`, `tag_line`, `region`, `linked_at` | PK `user_id` (one link per user); unique `puuid` (one user per Riot account) |
| `link_states` | `state`, `user_id`, `redirect_uri`, `expires_at`, `used_at` | PK `state`; expired and used rows are cleaned up. Stored in Postgres (not memory) so any copy of Account can finish a link |

#### Inside the service

| Class | Job |
|---|---|
| `grpc/AccountGrpcService` | Implements the RPCs; delegates to the classes below |
| `user/UserRepository` | `users` table: find by id or subject, create, rename, delete |
| `riotlink/RiotLinkRepository` | `riot_links` table; translates the unique-PUUID violation into `ALREADY_EXISTS` |
| `riotlink/LinkStateStore` | Creates and consumes one-time states (10 minutes, single use, injected `Clock`) |
| `rso/RsoClient` | Interface: build the authorize URL, swap a code for a token, look up the Riot account |
| `rso/MockRsoClient` / `rso/RiotRsoClient` | Talk to the mock (`MOCK_RSO_URL`) or real Riot Sign-On (after approval); chosen by configuration |
| `freshness/FreshnessPolicy` | The 24-hour rule: given raw sync status and the `Clock`, returns the player's data status |
| Clients | Match Data (sync, status, delete) and Scoring (anonymize), injected |

#### Key flows

**`EnsureUser`** (every sign-in and app load)
1. Look up by `auth_subject`; if missing, insert a user with a new UUID, the email and the suggested name.
2. If the user has a Riot link, ask Match Data for their sync status; if `FreshnessPolicy` says stale, call `SyncPlayer`.
3. If Match Data is unreachable, log it and still return the user: sign-in never fails because of Match Data.

**`CompleteRiotLink`**
1. Consume the state: it must exist, be unexpired, unused and belong to `user_id`; otherwise `INVALID_ARGUMENT`.
2. `RsoClient`: swap the code for a token, then fetch the PUUID, game name, tag line and region.
3. Insert into `riot_links`; a duplicate PUUID → `ALREADY_EXISTS`.
4. Call `MatchDataService.SyncPlayer(user_id, "valorant", puuid, region)`.
5. Drop the token (it's never stored) and return the link without the PUUID.

**Sync status**
1. Ask Match Data for the raw status of every requested player in one call.
2. For each linked player, apply `FreshnessPolicy`: `COMPLETE` and synced under 24 hours ago → `SYNCED`; running → `SYNCING` with Match Data's estimate; otherwise `NOT_SYNCED` (or `FAILED`).
3. For every stale player not already syncing, call `SyncPlayer`.

**`DeleteAccount`** (the Gateway has already called `RoomService.RemovePlayer`; Account never calls Room, because Room calls Account and a cycle would break the health checks)
1. `MatchDataService.DeletePlayerData`, then delete the link and the user.
2. `ScoringService.AnonymizePlayer` so past quizzes show "Deleted player".

#### Rules

- `user_id` is ours; the Auth0 subject is only a lookup key.
- The PUUID never leaves Account and Match Data; Riot tokens are never stored.
- One link per user, one user per Riot account.

#### When things fail

| If… | Then… |
|---|---|
| Match Data is down | Sign-in still works; status shows `FAILED`/unknown and syncs start later |
| Sign-on (mock or Riot) is down | `CompleteRiotLink` returns `UNAVAILABLE`; nothing is saved |
| Scoring is down during deletion | The account is still deleted; the anonymize call is retried |

#### Configuration, health and tests

- **Env vars:** `POSTGRES_*`, `MATCHDATA_GRPC_ADDR`, `SCORING_GRPC_ADDR`, `MOCK_RSO_URL` (later Riot client ID and secret), `APP_ENV`.
- **Health dependencies:** postgres, mock-rso, match-data, scoring.
- **Tests:** unit tests with a fake `Clock` (state expiry, freshness); Testcontainers Postgres for the repositories and migrations; WireMock for the RSO calls.

#### Where to start

`grpc/AccountGrpcService.java`, then `user/`, `riotlink/`, `rso/`. Stories: FF-105, FF-106, FF-109, FF-110, FF-111, FF-112, FF-614 (real Riot Sign-On).

---

### 3.4 room-service (Java, Spring Boot)

#### Responsibilities

- Everything that happens in a room, from creation to closing: players, host, settings, readiness, the quiz's phases and timers, answers and grading, disconnects, votes and pauses.
- The **conductor** of a quiz: asks Quiz Engine for questions, Scoring for points, and Account for readiness.
- Streaming every change to the Gateway as a full snapshot.
- **Not** responsible for building questions, calculating points, or deciding freshness.

#### Interface

| RPC | Who may call it | What it does | Errors |
|---|---|---|---|
| `CreateRoom` | any signed-in player | New room, caller as host, default settings | — |
| `JoinRoom` | any signed-in player | Adds the player (or reconnects them); leaves their previous room | `NOT_FOUND`, `RESOURCE_EXHAUSTED` (8 players), `FAILED_PRECONDITION` (quiz started) |
| `LeaveRoom` | members | Removes the player; hands over host; closes an empty room | `NOT_FOUND`, `PERMISSION_DENIED` |
| `KickPlayer` | host, lobby only | Removes another player | `PERMISSION_DENIED`, `FAILED_PRECONDITION` |
| `UpdateSettings` | host, lobby only | 5–20 questions, 10–45 seconds | `INVALID_ARGUMENT`, `PERMISSION_DENIED`, `FAILED_PRECONDITION` |
| `StartQuiz` | host, lobby or finished | Checks readiness, gets questions, registers the quiz, starts the countdown | `FAILED_PRECONDITION` (with a message for the host) |
| `SubmitAnswer` | members, during a question | Records the answer at the server's time | `FAILED_PRECONDITION`, `ALREADY_EXISTS`, `INVALID_ARGUMENT` |
| `ReportDisconnected` | Gateway | Marks the player disconnected | `NOT_FOUND` |
| `ReportConnectionQuality` | Gateway | Stores GOOD/FAIR/POOR; publishes only on change | `NOT_FOUND` |
| `CastVote` | connected members, during a vote | Pause 1 minute / Continue without them / End quiz | `FAILED_PRECONDITION` |
| `GetRoomSnapshot` | members | The current snapshot | `NOT_FOUND`, `PERMISSION_DENIED` |
| `StreamRoomEvents` | Gateway | `SNAPSHOT`, then every event until `ROOM_CLOSED` | `NOT_FOUND` |
| `RemovePlayer(user_id)` (to add) | Gateway, on account deletion | Takes the player out of whatever room they're in, like `LeaveRoom` | — |

#### Data (`room` schema, Flyway)

| Table | Key columns | Notes |
|---|---|---|
| `rooms` | `code` (PK), `host_user_id`, `phase`, `question_count`, `seconds_per_question`, `quiz_id`, `round_number`, `phase_deadline`, `pause_seconds_used`, `version`, `created_at`, `last_activity_at` | One row per open room; `phase_deadline` drives every timer |
| `room_players` | (`code`, `user_id`) PK, `display_name`, `tag_line`, `status`, `connection_quality`, `data_status`, `join_order` | `status`: CONNECTED, DISCONNECTED, SITTING_OUT. A unique `user_id` enforces one room at a time |
| `room_questions` | (`quiz_id`, `round_number`) PK, `question` (JSON with options **and the correct answer**) | Server-only; deleted with the room |
| `room_answers` | (`quiz_id`, `round_number`, `user_id`) PK, `option_id`, `answered_at` | The primary key enforces one answer per question |
| `room_votes` | `code` (PK, one active vote per room), `about_user_id`, `deadline`, votes per player | The active vote |

#### Inside the service

| Class | Job |
|---|---|
| `grpc/RoomGrpcService` | Implements the RPCs; checks membership and host rights; delegates |
| `room/Room` | One room's state as a Java object; the rules that change it (join, leave, kick, settings); builds the `RoomSnapshot` without the answer before the reveal |
| `room/RoomRepository` | Interface: load a room **locked**, save it, delete it. `PostgresRoomRepository` in the service, `InMemoryRoomRepository` in unit tests |
| `room/RoomCodeGenerator` | 6 characters without look-alikes; retries on a duplicate key; injected random source |
| `quiz/QuizRunner` | Phase transitions, grading, Scoring calls, votes and pauses |
| `quiz/PhaseTimers` | The exact local timer per room, plus the fallback scheduler for missed deadlines |
| `room/RoomEventPublisher` | `NOTIFY` on every change; `LISTEN`s and forwards to the streams open on this copy, in order, with a full snapshot |
| `readiness/ReadinessPoller` | While a room is in the lobby, asks Account for every player's data status every few seconds; publishes `PLAYER_DATA_READY` |
| `cleanup/AbandonedRoomSweeper` | Closes rooms with everyone disconnected for 5 minutes or 2 hours without activity |
| Clients | Quiz Engine, Scoring, Account, injected |

#### Key flows

**Every state-changing RPC** follows the same shape, inside one database transaction:
1. Load the room with `SELECT … FOR UPDATE` (other actions on the same room, on any copy, wait).
2. Check membership, host rights and phase; throw the right status code if not allowed.
3. Apply the change to `Room`, save it, bump `version` and `last_activity_at`.
4. `NOTIFY` the change; after commit, every copy forwards the new snapshot to its streams.

**`StartQuiz`**
1. Lock the room; check host, phase (`LOBBY` or `FINISHED`) and at least 2 connected players.
2. Ask Account for every player's data status; if anyone isn't `SYNCED`, fail with "Sam is still syncing".
3. Call `QuizService.GenerateQuiz` (players, question count, the last quiz's keys to avoid); `FAILED_PRECONDITION` from Quiz Engine is passed to the host.
4. Store the questions in `room_questions`, call `ScoringService.StartQuiz`, set phase `STARTING` with a 3-second deadline, and start the local timer.

**`SubmitAnswer`**
1. Lock the room; check phase `QUESTION`, the right `question_id`, the deadline not passed, and that the option exists.
2. Insert into `room_answers` with `answered_at` from the `Clock` (a duplicate key → `ALREADY_EXISTS`).
3. Publish `PLAYER_ANSWERED` (who, not what). If every connected player has now answered, move straight to `REVEAL`.

**Ending a question** (deadline or everyone answered)
1. Grade every answer against `room_questions`; players who didn't answer score 0.
2. Call `ScoringService.RecordRound` with each player's result and response time; store the returned scoreboard in the snapshot.
3. Set `REVEAL` with a 5-second deadline (the snapshot now includes the answer and everyone's picks).
4. When the reveal ends: if a player is disconnected → `VOTE`; else the next `QUESTION`; after the last one → `FINISHED` and `ScoringService.FinalizeQuiz`.

**Votes and pauses**
1. `VOTE` gets a short deadline; connected players `CastVote`.
2. When everyone has voted or the deadline passes, count: most votes wins; a tie pauses if pause time is left, otherwise continues.
3. **Pause** → `PAUSED` for 60 seconds (`pause_seconds_used` += 60, at most 180). If the player reconnects, go to the next question; if the minute ends and they're still gone, vote again (without the pause option once 180 seconds are used).
4. **Continue** → the player becomes `SITTING_OUT`; next question. **End** → `FinalizeQuiz` with `VOTED_TO_END`. Fewer than 2 connected players → `NOT_ENOUGH_PLAYERS`.

**Timers**
1. Whenever a phase gets a deadline, the copy that set it schedules a local timer for that moment.
2. When it fires, lock the room and check that the phase and `version` are still what the timer expected (another copy or an early reveal may have moved it on); if so, advance.
3. A fallback scheduler on every copy runs every couple of seconds and picks rooms whose deadline passed more than ~2 seconds ago (`FOR UPDATE SKIP LOCKED`), so a crashed copy's rooms keep going.

#### Rules

- The answer never appears in a snapshot before `REVEAL`.
- Answer times come from the server's `Clock`; one answer per player per question (enforced by the primary key).
- Every change happens inside a transaction holding the room's row lock.
- Host-only actions are checked here, not in the browser or the Gateway.

#### When things fail

| If… | Then… |
|---|---|
| Quiz Engine fails during `StartQuiz` | The room stays in the lobby; the host sees the error |
| Scoring is down at the end of a question | `RecordRound` is retried (it's safe to retry); the reveal waits briefly, then shows without the updated scoreboard |
| Account is down in the lobby | Readiness can't be confirmed, so Start stays disabled with a message |
| room-service restarts or crashes | Rooms are in Postgres, so they carry on when it's back: the fallback scheduler advances deadlines that passed meanwhile. With several copies running ([ADR-023](#adr-023-no-load-balancer-yet) starts with one), another copy carries on at once. Streams reconnect and get a fresh snapshot |

#### Configuration, health and tests

- **Env vars:** `POSTGRES_*`, `QUIZ_GRPC_ADDR`, `SCORING_GRPC_ADDR`, `ACCOUNT_GRPC_ADDR`, `APP_ENV`.
- **Health dependencies:** postgres, quiz-engine, scoring, account.
- **Tests:** unit tests on `Room` and `QuizRunner` with `InMemoryRoomRepository` and a fake `Clock` (a full quiz runs in milliseconds); Testcontainers Postgres for locking, `SKIP LOCKED` and `NOTIFY`; a test that two concurrent joins never exceed 8 players.

#### Where to start

`grpc/RoomGrpcService.java`, `room/Room.java`, `quiz/QuizRunner.java`. Stories: FF-301, FF-302, FF-303, FF-306, FF-307, FF-308, FF-310, FF-311, FF-416, FF-417, FF-418, FF-419.

---

### 3.5 quiz-engine-service (Python, grpc.aio)

#### Responsibilities

- Turning players' match stats into "pick the player" questions, all at once, for one quiz.
- Holding the question templates.
- **Not** responsible for storing anything, timing, grading or scoring. It keeps no state between calls.

#### Interface

| RPC | Called by | What it does | Errors |
|---|---|---|---|
| `GenerateQuiz(players, question_count, seed, avoid_keys)` | Room | Returns `question_count` questions, each with text, options (the players), the correct option, an explanation and a key | `INVALID_ARGUMENT` (fewer than 2 players, count outside 5–20), `FAILED_PRECONDITION` (not enough data; says how many were possible) |

#### Templates

A template is a small data object in `templates.py`, transcribed from the question bank Google Doc:

| Field | Example |
|---|---|
| `key` | `leg_shot_rate_highest` |
| `text` | "Who is most likely to hit the leg of an opponent agent in the game?" |
| `explanation` | "{name} hit {value}% of their shots in the legs across their last {matches} matches." |
| `stat` | `legshots` ÷ (`headshots` + `bodyshots` + `legshots`) |
| `rule` | highest / lowest / exact value / only one player did it |
| `scope` | **all recent matches** (most templates) or **one match** (rare) |
| `min_matches` | e.g. 5, so a player with two matches doesn't win "highest rate" |

#### Inside the service

| Module | Job |
|---|---|
| `servicer.py` | The gRPC servicer: validates the request, fetches stats, calls the generator, maps errors |
| `stats.py` | Turns the per-match rows from Match Data into per-player aggregates for the 30-day window: totals, averages, rates, favourites (most-played agent, map) |
| `question_generator.py` | `QuestionGenerator`: evaluates every template for the room's players, keeps facts that single out exactly one player, picks `question_count` of them |
| `templates.py` | The template list; adding a question is one entry plus its test |
| `bootstrap.py` | Wires the Match Data client and the generator; `overrides` lets tests pass fakes |

#### Key flow: `GenerateQuiz`

1. Validate: at least 2 players, 5–20 questions.
2. Call `MatchDataService.GetPlayerMatchStats` for all players' Competitive and Unrated matches from the last 30 days (asking for every match in the window, not the default cap).
3. Build each player's aggregates (`stats.py`). Players with no recent matches are kept as options but can't be answers.
4. For every template not in `avoid_keys`: compute each player's value; skip if there's a tie for the winning value, a stat is missing, or a player is below `min_matches`. What remains are candidate facts.
5. Pick `question_count` facts with a random generator seeded from `seed` (0 = random), never using the same template twice and spreading answers across players.
6. Build each question: text, options (every player in the room), `correct_option_id`, explanation, key. If fewer facts exist than requested → `FAILED_PRECONDITION` with the number possible.

#### Rules

- Every question has **exactly one** correct option, and it's one of the players in the room (a property test checks this).
- Questions never name or describe anyone outside the room, never compare rank or MMR, and use relative time ("in the last 30 days", "3 days ago"), never weekdays.
- Same seed + same data = same questions.

#### When things fail

| If… | Then… |
|---|---|
| Match Data is down | `UNAVAILABLE`; Room keeps the lobby open and tells the host |
| Not enough distinct facts | `FAILED_PRECONDITION` with how many questions were possible, so the host can choose fewer |

#### Configuration, health and tests

- **Env vars:** `GRPC_PORT`, `MATCHDATA_GRPC_ADDR`.
- **Health dependencies:** match-data.
- **Tests:** pytest with a fake Match Data client; `hypothesis` property tests for the generator; one test per template with fixture data (one clear winner; skipped on a tie or missing stat).

#### Where to start

`src/quiz_engine/servicer.py`, `question_generator.py`, `templates.py`. Stories: FF-401 (question doc), FF-402, FF-403, FF-404–FF-411 (question packs).

---

### 3.6 scoring-service (Python, grpc.aio)

#### Responsibilities

- Points for every answer, ranks, and the scoreboard after each round.
- Storing finished quizzes for history, with the names players used at the time.
- Anonymizing players who delete their account.
- **Not** responsible for grading (Room decides correct or not) or timing.

#### Interface

| RPC | Called by | What it does | Errors |
|---|---|---|---|
| `StartQuiz(quiz_id, room_code, players, total_rounds, seconds_per_question)` | Room | Registers the quiz and its players | `ALREADY_EXISTS` |
| `RecordRound(quiz_id, round_number, answers)` | Room | Scores the round; returns round points and the scoreboard. Safe to retry | — |
| `FinalizeQuiz(quiz_id, rounds_played, end_reason)` | Room | Marks it finished; returns the summary | — |
| `GetQuizResult(quiz_id)` | Gateway | One finished quiz | `NOT_FOUND` |
| `GetPlayerHistory(user_id, page_size, page_token)` | Gateway | Past quizzes, newest first (20 by default, 50 max) | — |
| `AnonymizePlayer(user_id)` (to add) | Account | "Deleted player" in every past quiz | — |

#### Data (`scoring` schema, Alembic with raw SQL)

| Table | Key columns | Notes |
|---|---|---|
| `quizzes` | `quiz_id` (PK), `room_code`, `total_rounds`, `seconds_per_question`, `started_at`, `finished_at`, `rounds_played`, `end_reason` | |
| `participants` | (`quiz_id`, `user_id`) PK, `display_name` | The name as it was in that quiz. On anonymization, `user_id` is replaced with a random ID (in this table and `round_results`) and the name becomes "Deleted player" |
| `round_results` | (`quiz_id`, `round_number`, `user_id`) PK, `answered`, `correct`, `response_time_ms`, `points` | The primary key makes `RecordRound` replace, not add |

#### Inside the service

| Module | Job |
|---|---|
| `servicer.py` | The gRPC servicer |
| `score_calculator.py` | Pure functions: points per answer and shared ranks |
| `quiz_repository.py` | All SQL (psycopg connection pool): create, upsert rounds, finalize, history paging, anonymize |
| `bootstrap.py` | Wires the pool and repository; `overrides` for tests |

#### Key flows

**`RecordRound`**
1. For each answer: correct → `round(500 + 500 × (time left ÷ time limit))`, where time left = limit − response time; wrong or unanswered → 0.
2. Upsert every row into `round_results` (same quiz, round and player replaces the old row).
3. Sum each player's points across rounds, rank them (equal totals share a rank: 1, 1, 3), and return the round's points and the scoreboard.

**History paging**
1. Select the player's finished quizzes ordered by `finished_at` descending, then `quiz_id`.
2. The page token encodes the last row's `finished_at` and `quiz_id` (keyset paging), so pages stay stable when new quizzes finish.

#### Rules

- `RecordRound` is idempotent; `StartQuiz` is not (a second call with the same id is `ALREADY_EXISTS`).
- History only returns quizzes the player took part in.

#### Configuration, health and tests

- **Env vars:** `GRPC_PORT`, `POSTGRES_*`.
- **Health dependencies:** postgres.
- **Tests:** table-driven tests for the calculator (instant answer, answer at the deadline, wrong, missing, ties); Testcontainers Postgres for the repository (retried rounds, paging, anonymization).

#### Where to start

`src/scoring/servicer.py`, `score_calculator.py`, `quiz_repository.py`. Stories: FF-412, FF-413, FF-414, FF-415, and the anonymize RPC (FF-111 / FF-202).

---

### 3.7 match-data-service (Go)

#### Responsibilities

- Fetching linked players' Competitive and Unrated matches from the last 30 days, from HenrikDev now and Riot's API after approval.
- Staying within the API's rate limit, for every sync combined.
- Storing matches and serving game-neutral stats (plus comparison numbers) to Quiz Engine.
- Reporting sync status and estimates; deleting a player's data.
- **Not** responsible for deciding freshness (Account) or anything a player sees directly.

#### Interface

| RPC | Called by | What it does |
|---|---|---|
| `SyncPlayer(user_id, game, external_player_id, region)` | Account | Queues a sync and returns at once; does nothing if one is already queued or running |
| `GetSyncStatus(user_ids)` | Account | Per player: status, matches stored, last synced, estimated seconds and queue position, safe error |
| `GetPlayerMatchStats(user_ids, since, max_matches_per_player)` | Quiz Engine | Per-match rows for the requested players, with comparison numbers |
| `DeletePlayerData(user_id)` | Account | Stops a running sync, then deletes the player (their `players`, `sync_jobs` and `player_matches` rows) and, right away, every match no other linked player still has, with all its participants |

#### Data (`matchdata` schema, golang-migrate, SQL embedded in the binary)

| Table | Key columns | Notes |
|---|---|---|
| `players` | `user_id` (PK), `puuid`, `region` | The linked players this service knows |
| `matches` | `match_id` (PK), `game`, `mode`, `map`, `played_at`, `rounds` | Each match stored once, however many linked players were in it |
| `match_participants` | (`match_id`, `puuid`) PK, `team`, `won`, `kills`, `deaths`, `assists`, `labels` (JSON), `numbers` (JSON) | **Every** player in the match, for comparisons |
| `player_matches` | (`user_id`, `match_id`) PK | Which matches were synced for which linked player |
| `sync_jobs` | `user_id` (PK), `status`, `queued_at`, `started_at`, `finished_at`, `requests_used`, `error` | Status, history for estimates, and the queue |

#### Inside the service

| Package | Job |
|---|---|
| `internal/matchdata` | The gRPC server: validates requests, delegates |
| `internal/source` | `MatchSource` interface. `HenrikDevSource` (API key from env, `http.Client` and base URL injected) lists a player's matches page by page and maps each to game-neutral stats; `FixtureSource` reads saved responses (`MATCH_SOURCE=fixtures`); `RiotSource` later |
| `internal/ratelimit` | One limiter for every sync: 30 requests a minute on HenrikDev. Callers wait (respecting cancellation); a 429 pauses everyone until `Retry-After`; estimates how long N requests will take |
| `internal/sync` | `SyncWorker`: takes jobs from the queue one per player, fetches, replaces, records status; shuts down cleanly |
| `internal/store` | `MatchStore`: all SQL, including the one-transaction replace and the stats query |
| `internal/health` | The dependency health check (postgres) |

#### Key flows

**A sync**
1. `SyncPlayer` inserts or updates the player's `sync_jobs` row to `QUEUED` (no-op if queued or running) and returns.
2. The worker takes the next job, marks it `IN_PROGRESS` and asks the source for every Competitive and Unrated match in the last 30 days. Every request waits its turn at the rate limiter.
3. In **one transaction**: upsert the matches and all their participants, replace the player's rows in `player_matches`, and mark the job `COMPLETE` with `finished_at` and `requests_used`.
4. On any error, roll back (old data stays), mark `FAILED` with a short, safe message, and keep the details in the logs.

**The estimate**
1. Queue position = jobs ahead of this one; expected requests per sync = the average `requests_used` of recent syncs.
2. Estimated seconds = the rate limiter's wait for (jobs ahead + 1) × expected requests.

**`GetPlayerMatchStats`**
1. Select the requested players' matches since the given time, newest first, up to the cap per player.
2. For each row, compute comparison numbers from all participants of that match (position on the scoreboard, position in the team, whether the player topped a stat).
3. Return only the requested players' rows. Other participants' identities never leave the service.

#### Rules

- Only Competitive and Unrated matches are stored.
- A replace is all-or-nothing; a failed sync never leaves partial data.
- No RPC returns a player who wasn't requested (tested).
- The API key is never logged or returned.

#### When things fail

| If… | Then… |
|---|---|
| HenrikDev is down or returns errors | Jobs fail with a safe message and old data stays; Account reports `FAILED`, and the next status check queues a retry |
| Rate limited (429) | Every caller pauses until `Retry-After`; estimates grow |
| The service restarts mid-sync | The job is still `IN_PROGRESS` in `sync_jobs`; on startup, unfinished jobs go back to `QUEUED` |

#### Configuration, health and tests

- **Env vars:** `GRPC_PORT`, `POSTGRES_*`, `HENRIKDEV_API_KEY`, `MATCH_SOURCE` (`henrikdev` or `fixtures`).
- **Health dependencies:** postgres.
- **Tests:** `httptest` with saved HenrikDev responses in `testdata/henrikdev/`; a fake clock for the rate limiter; `goleak` for the worker; Testcontainers Postgres for the store (all-or-nothing replace, shared matches stored once).

#### Where to start

`cmd/match-data-service/main.go`, `internal/matchdata/server.go`, then `source/`, `sync/`, `store/`, `ratelimit/`. Stories: FF-203–FF-210, FF-615 (Riot's API).

---

### 3.8 mock-rso-service (Go)

#### Responsibilities

- Behaving like Riot Sign-On so linking can be built, tested and demoed before Riot approves us.
- **Not** a real identity provider: it trusts whoever picks a player on its page, which is why it's only for development and the invite-only demo site.

#### Endpoints

| Endpoint | Behaviour | Errors |
|---|---|---|
| `GET /authorize?client_id&redirect_uri&state&response_type=code` | A small page listing the configured test players; picking one redirects to `redirect_uri?code=…&state=…` | 400 for a missing or unconfigured `redirect_uri` |
| `POST /token` (`grant_type=authorization_code`, `code`, `redirect_uri`) | Swaps a one-time code for `{access_token, token_type: "Bearer", expires_in}` | 400 `{"error": "invalid_grant"}` for an unknown or reused code |
| `GET /userinfo` | `{sub}` for the token | 401 without a valid token |
| `GET /riot/account/v1/accounts/me` | `{puuid, gameName, tagLine}` plus the region, like Riot's account API | 401 without a valid token |
| `GET /healthz` | `200 ok` | — |

#### Inside the service

- `internal/rso`: the handlers, an in-memory store of one-time codes and tokens (short-lived; losing them on restart only means retrying a link), and the test-player list.
- **Test players** come from a gitignored config file of real club members who agreed to have their matches used (an example file is committed).

#### Configuration, health and tests

- **Env vars:** the listen port, allowed redirect URIs, the test-player file path.
- **Tests:** `httptest` for the full round trip (authorize → token → account), a reused code, and an unknown redirect URI.

#### Where to start

`internal/rso/handler.go`. Stories: FF-001, FF-004 (collecting test players).

---

### 3.9 Databases (Postgres)

#### Overview

FriendlyFire uses **one Postgres 16 database**, `friendlyfire`, split into **one schema per service that owns data**. A schema is a namespace inside the database: each service creates and changes only its own tables, through its own migrations, and never reads anyone else's.

| Schema | Owner | Holds | Migration tool | Where migrations live |
|---|---|---|---|---|
| `account` | account-service | Users, Riot links, link states | Flyway (run by Spring Boot at startup) | `src/main/resources/db/migration/` |
| `room` | room-service | Open rooms, players, the current quiz's questions, answers, votes | Flyway (run by Spring Boot at startup) | `src/main/resources/db/migration/` |
| `scoring` | scoring-service | Quizzes, participants, round results | Alembic, raw SQL via `op.execute` (run before the server starts) | `src/scoring/migrations/versions/` |
| `matchdata` | match-data-service | Linked players, matches, every participant's stats, sync jobs | golang-migrate as a library (`go:embed`, applied at startup) | `internal/migrations/sql/` |

How to add a migration to each one: [Creating a new migration](#creating-a-new-migration).

Quiz Engine and the Gateway have no tables.

#### Conventions

- **Names:** `snake_case` tables and columns; plural table names (`users`, `rooms`).
- **IDs:** `user_id` and `quiz_id` are UUIDs generated by the application; `match_id` is the game's own ID; room codes are the 6-character code.
- **Time:** every timestamp is `timestamptz`, stored in UTC. Never store local times.
- **Allowed values:** `text` columns with a `CHECK` constraint instead of Postgres enums, so adding a value is a one-line migration.
- **Flexible stats:** game-specific stats are `jsonb` (`labels` for text, `numbers` for numbers), so a new stat or game doesn't need a new column.
- **Keys:** every table has a primary key. Foreign keys are used **inside** a schema, usually with `ON DELETE CASCADE` where rows share a lifecycle.
- **Across schemas, IDs only:** a `user_id` in `room` or `scoring` refers to Account's user, but there are **no foreign keys between schemas**. Consistency across services comes from RPCs (for example, account deletion calls Match Data and Scoring).

#### `account` schema

```mermaid
erDiagram
    users ||--o| riot_links : "links one"
    users ||--o{ link_states : "starts"
    users {
        uuid user_id PK
        text auth_subject UK "Auth0 subject"
        text email
        text display_name "1-24 chars"
        timestamptz created_at
    }
    riot_links {
        uuid user_id PK, FK
        text puuid UK "never leaves Account and Match Data"
        text game_name
        text tag_line
        text region
        timestamptz linked_at
    }
    link_states {
        text state PK "random, one-time"
        uuid user_id FK
        text redirect_uri
        timestamptz expires_at "10 minutes"
        timestamptz used_at "null until used"
    }
```

| Table | Constraints and indexes | Typical queries |
|---|---|---|
| `users` | PK `user_id`; unique `auth_subject`; `CHECK (length(display_name) BETWEEN 1 AND 24)` | Find by `auth_subject` (every sign-in); find by `user_id` |
| `riot_links` | PK `user_id` (one link per user); unique `puuid` (one user per Riot account); FK → `users` `ON DELETE CASCADE` | Find by `user_id`; a duplicate `puuid` → `ALREADY_EXISTS` |
| `link_states` | PK `state`; FK → `users` `ON DELETE CASCADE`; index on `expires_at` | Consume a state (`UPDATE … SET used_at = now() WHERE state = ? AND used_at IS NULL AND expires_at > now()`); delete expired rows hourly |

#### `room` schema

```mermaid
erDiagram
    rooms ||--o{ room_players : "has"
    rooms ||--o{ room_questions : "current quiz"
    room_questions ||--o{ room_answers : "answered by"
    rooms ||--o| room_votes : "active vote"
    rooms {
        text code PK "6 characters"
        uuid host_user_id
        text phase "LOBBY ... FINISHED"
        smallint question_count "5-20"
        smallint seconds_per_question "10-45"
        uuid quiz_id "null in the lobby"
        smallint round_number
        timestamptz phase_deadline "drives every timer"
        smallint pause_seconds_used "max 180"
        bigint version
        timestamptz created_at
        timestamptz last_activity_at
    }
    room_players {
        text code PK, FK
        uuid user_id PK
        text display_name
        text tag_line
        text status "CONNECTED, DISCONNECTED, SITTING_OUT"
        text connection_quality "GOOD, FAIR, POOR"
        text data_status
        smallint join_order
    }
    room_questions {
        uuid quiz_id PK
        smallint round_number PK
        text code FK
        jsonb question "includes the correct answer"
    }
    room_answers {
        uuid quiz_id PK, FK
        smallint round_number PK, FK
        uuid user_id PK
        text option_id
        timestamptz answered_at "server time"
    }
    room_votes {
        text code PK, FK
        uuid about_user_id
        timestamptz deadline
        jsonb votes "user_id to option"
    }
```

| Table | Constraints and indexes | Why |
|---|---|---|
| `rooms` | PK `code`; `CHECK`s on phase and setting ranges; partial index on `phase_deadline WHERE phase_deadline IS NOT NULL`; index on `last_activity_at` | The fallback scheduler finds due rooms quickly; the sweeper finds idle rooms |
| `room_players` | PK (`code`, `user_id`); **unique `user_id`**; FK → `rooms` `ON DELETE CASCADE` | The unique `user_id` makes "one room at a time" a database guarantee, not just code |
| `room_questions` | PK (`quiz_id`, `round_number`); FK → `rooms` `ON DELETE CASCADE` | Answers never leave the server; questions disappear with the room |
| `room_answers` | PK (`quiz_id`, `round_number`, `user_id`); FK → `room_questions` `ON DELETE CASCADE` | The primary key enforces **one answer per player per question** |
| `room_votes` | PK `code` (one active vote per room); FK → `rooms` `ON DELETE CASCADE` | |

Every state-changing action locks its row in `rooms` with `SELECT … FOR UPDATE` first ([3.4](#34-room-service-java-spring-boot)). Room data is **temporary**: when a room closes, deleting its `rooms` row removes everything else through the cascades. Finished results live in `scoring`.

#### `scoring` schema

```mermaid
erDiagram
    quizzes ||--o{ participants : "played by"
    participants ||--o{ round_results : "scored"
    quizzes {
        uuid quiz_id PK
        text room_code
        smallint total_rounds
        smallint seconds_per_question
        timestamptz started_at
        timestamptz finished_at "null while running"
        smallint rounds_played
        text end_reason "COMPLETED, VOTED_TO_END, NOT_ENOUGH_PLAYERS"
    }
    participants {
        uuid quiz_id PK, FK
        uuid user_id PK "random ID after anonymization"
        text display_name "as it was in that quiz"
    }
    round_results {
        uuid quiz_id PK, FK
        smallint round_number PK
        uuid user_id PK, FK
        boolean answered
        boolean correct
        integer response_time_ms
        integer points
    }
```

| Table | Constraints and indexes | Why |
|---|---|---|
| `quizzes` | PK `quiz_id`; index on (`finished_at` DESC, `quiz_id`) | History is listed newest first with keyset paging |
| `participants` | PK (`quiz_id`, `user_id`); FK → `quizzes` `ON DELETE CASCADE`; index on `user_id` | Finding a player's quizzes for history |
| `round_results` | PK (`quiz_id`, `round_number`, `user_id`); FK (`quiz_id`, `user_id`) → `participants` `ON UPDATE CASCADE` | The primary key makes `RecordRound` safe to retry (upsert); `ON UPDATE CASCADE` lets anonymization swap the `user_id` in one statement |

Scoring data is **kept**: it's the history players come back to. The only change after a quiz finishes is anonymization when a player deletes their account.

#### `matchdata` schema

```mermaid
erDiagram
    players ||--o{ player_matches : "synced"
    matches ||--o{ player_matches : "synced for"
    matches ||--o{ match_participants : "includes"
    players ||--o| sync_jobs : "sync status"
    players {
        uuid user_id PK
        text puuid UK
        text region
    }
    matches {
        text match_id PK
        text game "valorant"
        text mode "competitive or unrated"
        text map
        timestamptz played_at
        smallint rounds
    }
    match_participants {
        text match_id PK, FK
        text puuid PK "every player in the match"
        text team
        boolean won
        smallint kills
        smallint deaths
        smallint assists
        jsonb labels "agent, ..."
        jsonb numbers "headshots, legshots, damage, ..."
    }
    player_matches {
        uuid user_id PK, FK
        text match_id PK, FK
    }
    sync_jobs {
        uuid user_id PK, FK
        text status "QUEUED, IN_PROGRESS, COMPLETE, FAILED"
        timestamptz queued_at
        timestamptz started_at
        timestamptz finished_at
        integer requests_used
        text error "short, safe to show"
    }
```

| Table | Constraints and indexes | Why |
|---|---|---|
| `players` | PK `user_id`; unique `puuid` | Maps our users to their game accounts |
| `matches` | PK `match_id`; `CHECK (mode IN ('competitive', 'unrated'))`; index on `played_at` | Each match stored once, however many linked players were in it |
| `match_participants` | PK (`match_id`, `puuid`); FK → `matches` `ON DELETE CASCADE`; index on `puuid` | **Every** player in the match, for comparisons; only linked, requested players are ever returned ([ADR-011](#adr-011-what-match-data-stores-and-shows)) |
| `player_matches` | PK (`user_id`, `match_id`); FKs → `players` and `matches`; index on `match_id` | Which matches were synced for which linked player; a sync replaces the player's rows here |
| `sync_jobs` | PK `user_id`; FK → `players` `ON DELETE CASCADE`; index on (`status`, `queued_at`) | Status for Account, history for estimates, and the queue the worker takes jobs from |

When a player unlinks or deletes their account, `DeletePlayerData` deletes, right away, every match no other linked player still has. A daily cleanup deletes any other match that no `player_matches` row refers to any more (for example, matches that dropped out of a player's 30-day window at their last sync). Participants go with their match through the cascade.

#### Data lifecycle

| Data | Created | Changed | Deleted |
|---|---|---|---|
| User | First sign-in (`EnsureUser`) | Rename | Account deletion |
| Riot link | Completing a link | — | Unlink or account deletion |
| Link state | Starting a link | Used once | Expired or used rows, hourly |
| Room and everything in it | `CreateRoom` | Every room action | When the room closes (empty, abandoned, or finished and left) |
| Quiz results | `StartQuiz` in Scoring | Each round; finalized at the end | Never; anonymized on account deletion |
| A player's synced matches | Each sync | Replaced in full by the next sync | Unlink or account deletion: their `player_matches` rows and every match no other linked player has, right away; other unreferenced matches, daily |
| Sync job | First sync | Every sync | With the player |

#### Access and connections

- **Each service connects only to its own schema** (its `search_path` is set to that schema). **Recommended for production:** a separate database role per service (`account_svc`, `room_svc`, `scoring_svc`, `matchdata_svc`) with rights on its own schema only, so "never touch another schema" is enforced by Postgres, not just by convention. Locally, one shared user is fine.
- **Connection pools:** Hikari (Java), psycopg's pool (Python) and `pgxpool` (Go). Keep each pool small (about 5–10 connections) so all services together stay well under the database's connection limit.

#### Migrations

- Every schema change is a **migration** in the owning service, applied automatically at startup. Never change a schema by hand.
- Once merged, migrations are **forward-only**: fix a mistake with a new migration, never by editing an old one.
- Each service's integration tests apply its migrations to a fresh Postgres (Testcontainers), so a broken migration fails CI.
- Prefer changes that old and new code can both run against (add a column first, start using it, drop the old one later), so deploys don't need downtime.

#### Creating a new migration

The steps differ by language because each service uses its language's usual tool. The rules are the same everywhere:

1. **One change per migration**, named for what it does (`create_users`, `add_rooms_last_activity_index`).
2. **Version by timestamp** (`yyyyMMddHHmm`), not 1, 2, 3, so two people on different branches don't pick the same number.
3. **Plain SQL**, written for the service's own schema. Don't hard-code another schema's name.
4. **Test from scratch** before opening the PR: `make clean && make up` rebuilds the database and applies every migration in order.
5. **Never edit a migration that has been merged.** Each tool remembers what it applied (Flyway and golang-migrate also checksum or track versions), so editing an old file either fails at startup or silently does nothing on databases that already ran it.

To look at the database while you work:

```bash
docker compose exec postgres psql -U postgres -d friendlyfire
\dt account.*          -- list a schema's tables (account, room, scoring, matchdata)
\d account.users       -- describe one table
```

##### account-service and room-service (Flyway)

Both Java services work the same way; only the schema differs (`account` or `room`).

1. **Create the file** in `services/<service>/src/main/resources/db/migration/`, named `V<timestamp>__<what_it_does>.sql`. Two underscores after the version:
   ```
   V202610302101__create_users.sql
   ```
2. **Write the SQL.** Flyway runs it with the service's schema as the default, so table names need no prefix:
   ```sql
   CREATE TABLE users (
       user_id       uuid        PRIMARY KEY,
       auth_subject  text        NOT NULL UNIQUE,
       email         text        NOT NULL,
       display_name  text        NOT NULL CHECK (length(display_name) BETWEEN 1 AND 24),
       created_at    timestamptz NOT NULL DEFAULT now()
   );
   ```
3. **Apply it:** restart the service (`docker compose restart <service>`); Flyway applies new migrations when it starts.
4. **Check it:** the service log shows `Successfully applied 1 migration`, and the history table lists it:
   ```sql
   SELECT version, description, success FROM account.flyway_schema_history ORDER BY installed_rank;
   ```
5. **Test it:** integration tests (`*IT`, Testcontainers with `@ServiceConnection`) start a fresh Postgres, and Spring Boot runs every migration before the test.

**Settings** (in `application.yml`): `spring.flyway.schemas` and `default-schema` set to the service's schema; `locations` stays at its default, `classpath:db/migration`.

**If it fails:** fix the SQL in the same unmerged file, then `make clean && make up` (locally only) so Flyway forgets the failed attempt. If a merged migration is wrong, add a new one that corrects it.

##### scoring-service (Alembic)

1. **Create the file** in `services/scoring-service/src/scoring/migrations/versions/`: copy the newest migration to `<timestamp>_<what_it_does>.py`, set `revision` to the timestamp and `down_revision` to the previous migration's `revision`:
   ```python
   # 202610302101_create_quizzes.py
   revision = "202610302101"
   down_revision = "202610281500"  # the previous migration's revision
   ```
   There is no `alembic.ini`: the service runs Alembic from `scoring/migrate.py`, so `alembic revision` and the other `alembic` commands don't work.
2. **Write the SQL** in `upgrade()` with `op.execute`, and undo it in `downgrade()`. We use raw SQL, never model autogeneration:
   ```python
   def upgrade() -> None:
       op.execute("""
           CREATE TABLE quizzes (
               quiz_id              uuid        PRIMARY KEY,
               room_code            text        NOT NULL,
               total_rounds         smallint    NOT NULL,
               seconds_per_question smallint    NOT NULL,
               started_at           timestamptz NOT NULL,
               finished_at          timestamptz,
               rounds_played        smallint,
               end_reason           text CHECK (end_reason IN ('COMPLETED', 'VOTED_TO_END', 'NOT_ENOUGH_PLAYERS'))
           )
       """)

   def downgrade() -> None:
       op.execute("DROP TABLE quizzes")
   ```
3. **Apply it:** save the file: `watchfiles` restarts the service, and `upgrade_to_head` (`scoring/migrate.py`) applies new migrations before the gRPC server starts. Or restart it (`docker compose restart scoring-service`).
4. **Check it:**
   ```sql
   SELECT version_num FROM scoring.alembic_version;
   ```
5. **Test it:** the integration tests (`tests/integration/test_migrations.py`) run `upgrade_to_head` against a Testcontainers Postgres.

**Settings** (in `scoring/migrate.py` and `scoring/migrations/env.py`): the connection uses `search_path=scoring`, and `version_table_schema="scoring"` keeps Alembic's `alembic_version` table in the scoring schema.

**If two branches both added a migration** with the same `down_revision`, Alembic ends up with two "heads" and refuses to upgrade: the service won't start and the integration tests fail in CI. Fix it in the branch that isn't merged yet: set its `down_revision` to the other branch's revision.

##### match-data-service (golang-migrate)

1. **Create two files** in `services/match-data-service/internal/migrations/sql/`, one to apply the change and one to undo it:
   ```
   202610302101_create_matches.up.sql
   202610302101_create_matches.down.sql
   ```
   golang-migrate's Docker image can create them with the right timestamp:
   ```bash
   docker run --rm -v "$PWD/services/match-data-service/internal/migrations/sql:/m" \
     migrate/migrate create -ext sql -dir /m -format 200601021504 create_matches
   ```
2. **Write the SQL:**
   ```sql
   -- 202610302101_create_matches.up.sql
   CREATE TABLE matches (
       match_id   text        PRIMARY KEY,
       game       text        NOT NULL,
       mode       text        NOT NULL CHECK (mode IN ('competitive', 'unrated')),
       map        text        NOT NULL,
       played_at  timestamptz NOT NULL,
       rounds     smallint    NOT NULL
   );
   CREATE INDEX matches_played_at_idx ON matches (played_at);

   -- 202610302101_create_matches.down.sql
   DROP TABLE matches;
   ```
3. **Apply it:** the files are built into the binary (`//go:embed sql/*.sql` in `internal/migrations`), and `air` doesn't watch `.sql` files, so restart the service (`docker compose restart match-data-service`) to rebuild it. On startup, it applies every new migration.
4. **Check it:**
   ```sql
   SELECT version, dirty FROM matchdata.schema_migrations;
   ```
5. **Test it:** the integration tests in `internal/migrations` (`//go:build integration`, testcontainers-go) apply the same embedded migrations to a fresh Postgres.

**Settings:** the migration connection uses `search_path=matchdata`, so golang-migrate's history table (`schema_migrations`, its default name) lives in the matchdata schema.

**If it fails halfway,** golang-migrate marks the version **dirty** and refuses to run again (the service won't start). Locally: fix the SQL, then `make clean && make up`. On a shared database: fix the damage by hand, then mark the version clean with the CLI image (`migrate … force <last good version>`) and restart. Ask Saswat before doing this anywhere but your own machine.

##### Quick comparison

| | account / room | scoring | match-data |
|---|---|---|---|
| Tool | Flyway | Alembic | golang-migrate |
| Folder | `src/main/resources/db/migration/` | `src/scoring/migrations/versions/` | `internal/migrations/sql/` |
| File name | `V202610302101__create_users.sql` | `202610302101_create_quizzes.py` (copied from the newest one) | `202610302101_create_matches.up.sql` + `.down.sql` |
| Undo file | — (forward-only) | `downgrade()` in the same file | `.down.sql` |
| Applied by | Spring Boot at startup | `upgrade_to_head` before the server starts | the service at startup (embedded files) |
| Picked up on save? | No: restart the service | Yes (`watchfiles` restarts it) | No: restart the service |
| History table | `<schema>.flyway_schema_history` | `scoring.alembic_version` | `matchdata.schema_migrations` |
| Common trap | Editing a merged file → checksum error at startup | Two heads after a merge | A failed migration leaves the version "dirty" |

#### Environments and backups

- **Locally:** the `postgres:16.15-alpine` container. The init script (`infra/local/postgres/init/`) creates the database and one schema per service that owns tables (`room` isn't there yet: see [Not built yet](#not-built-yet)); data lives in a Docker volume, and `make clean` resets it. The host port comes from `POSTGRES_HOST_PORT`.
- **In AWS:** RDS Postgres in a private subnet, encrypted at rest, reachable only from the services' security groups. Automated backups run while the environment is up; tearing down takes a final snapshot, and rebuilding restores the latest one ([ADR-019](#adr-019-terraform-on-aws-deployed-late-torn-down-when-idle)).
- **Size:** the largest table is `match_participants` (10 rows per stored match). Even a couple of thousand active players with a month of matches each comes to a few million small rows, comfortably within a small RDS instance.

#### Where to start

`infra/local/postgres/init/` and each owning service's migrations folder. Stories: FF-002 (setup and migrations), FF-105 and FF-110 (`account`), FF-301 (`room`), FF-413 (`scoring`), FF-207 and FF-208 (`matchdata`).

---

## 4. Cross-cutting concerns

### 4.1 Contracts and generated code

- All service-to-service APIs are defined in `proto/friendlyfire/<service>/v1/*.proto` and managed with **Buf**.
- `make proto` lints and generates code for Java, Python and Go into `gen/`, which is **committed** and never edited by hand.
- CI checks that `gen/` matches the `.proto` files and runs `buf breaking` against `main`. A deliberate breaking change needs a project manager's approval and the **`breaking-change`** label on the PR, which skips that check.
- Contract rules: package `friendlyfire.<service>.v1`; each RPC has its own `XRequest`/`XResponse`; enums start with `*_UNSPECIFIED = 0`; times are `google.protobuf.Timestamp`; IDs are strings. Every RPC's comment lists the errors it returns.

### 4.2 Realtime messaging

- Live room data flows **Room → Gateway → browsers**: Room streams `RoomEvent`s over gRPC, and the Gateway relays them to the STOMP topic.
- **Every event carries the full snapshot** of the room, so a reconnecting browser never needs to replay missed events.
- Actions flow **browser → Gateway → Room** as STOMP messages to `/app/room/{code}/*`, each mapped to one RPC.
- The exact JSON shapes are documented in `docs/realtime-messages.md` and typed in `frontend/src/lib/api-types.ts`.

### 4.3 Errors and deadlines

- gRPC services return **status codes**, not error fields in responses. The Gateway maps them to HTTP and to the standard error JSON ([3.2](#32-gateway-service-java-spring-boot)).
- Every gRPC call has a deadline. A slow dependency produces a clear 503, never a hung request.

### 4.4 Health checks

Two levels on every service:

- **`grpc.health.v1`** answers "am I running?" and is used by Docker healthchecks.
- **`DependencyHealthService.CheckDependencies`** answers "am I running **and** can I reach everything I call?". Each service checks its database (`SELECT 1`), its HTTP dependencies, and calls `CheckDependencies` on every gRPC service it calls, **using the same clients the real features use**. The result is a tree; a service is `UP` if everything below it is up, `DEGRADED` if something below it is down, or `DOWN`.

`GET /api/health/deep` returns the whole tree, and the frontend status page draws it ("N of N checks passing"). Outside production it's public; in production it's admin-only. **Rule:** when a service starts calling something new, add it to that service's health check.

**Startup rule:** services that own tables apply migrations at startup. If Postgres is unreachable, they wait about a minute for it, then may fail to start (Compose waits for Postgres and restarts them). Once running, **no service may crash** when Postgres or another service goes down: it reports `DOWN` and recovers. The services without tables (Gateway and Quiz Engine) always start, even when the services they call are down.

### 4.5 Security and privacy

| Concern | How it's handled |
|---|---|
| Who is calling | Auth0 tokens checked on every HTTP request and on WebSocket `CONNECT`; verified emails only |
| Acting as someone else | `user_id` always comes from the checked token or session, never from request bodies |
| Room access | Only members can subscribe to or act in a room; host-only actions checked on the server |
| Cheating | Server time for answers, one answer per question, answers never sent before the reveal, scoring only on the server |
| Riot data | Players opt in through Riot Sign-On; PUUIDs never leave Account and Match Data; other players' data is stored for comparisons but never shown; unlink deletes the link and the matches synced for that player |
| Secrets | Env vars locally (`.env` is gitignored), AWS Secrets Manager in production; GitHub secret scanning with push protection |
| Abuse and cost | Rate limits, unguessable room codes, message size limits, invite-only site before approval, AWS budget alert |
| Browser attacks | Strict CORS and WebSocket origin, CSP and other security headers, tokens in `HttpOnly` cookies |

### 4.6 Configuration

All settings come from environment variables. `.env.example` lists the ones in use; a variable is added there by the story that first reads it. The main ones:

| Variable | Used by | Purpose |
|---|---|---|
| `APP_ENV` | all | `local`, `e2e` or `prod`; switches dev-only behaviour |
| `ACCOUNT_GRPC_ADDR`, `ROOM_GRPC_ADDR`, `QUIZ_GRPC_ADDR`, `SCORING_GRPC_ADDR`, `MATCHDATA_GRPC_ADDR` | callers | Where each gRPC service is |
| `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | account, room, scoring, match-data | Database connection |
| `MOCK_RSO_URL` | account | The mock Riot Sign-On |
| `HENRIKDEV_API_KEY`, `MATCH_SOURCE` | match-data | HenrikDev key; `fixtures` for offline mode (`MATCH_SOURCE` isn't in `.env.example` yet) |
| `FRONTEND_ORIGIN` | gateway | CORS and WebSocket origin |
| `NEXT_PUBLIC_GATEWAY_URL`, `NEXT_PUBLIC_WS_URL`, `NEXT_PUBLIC_FAKE_BACKEND` | frontend | Backend addresses; fake backend switch (`NEXT_PUBLIC_FAKE_BACKEND` isn't in `.env.example` yet) |
| Auth0 settings | frontend, gateway | Tenant, client and API audience (added by FF-003) |

### 4.7 Local development

- **Everything runs in Docker Compose:** `cp .env.example .env && make up`, then open http://localhost:3000 (the status page). `make up s="gateway-service room-service"` starts only what you need on a low-memory laptop.
- Code is mounted into the containers with **hot reload** for every language.
- **Editor tools** come from `mise` (pinned in `mise.toml`), installed in your home folder and active only inside the repo.
- `MATCH_SOURCE=fixtures` avoids HenrikDev's rate limit; the frontend's fake backend avoids needing any backend.
- Common commands: `make proto`, `make test`, `make test-integration`, `make lint`, `make e2e`, `make logs s=<service>`.

Setup details for macOS and Windows (WSL) are in the README and CONTRIBUTING.md.

### 4.8 Testing

| Kind | Tools | Runs |
|---|---|---|
| Unit | JUnit 6 + AssertJ + Mockito; pytest + hypothesis; Go testing + testify; Vitest + React Testing Library + MSW | `make test`, every PR |
| Integration | Testcontainers Postgres (all three languages), WireMock, httptest with saved HenrikDev responses | `make test-integration`, every PR |
| End-to-end | Playwright, 3 browsers playing a full quiz with offline match data | Every push to `main`, nightly, and PRs labelled `run-e2e` |

Prefer **fakes over mocks** for our own interfaces. Never call real external APIs in tests.

### 4.9 CI, reviews and merging

- One required check, **`ci-ok`**, combines the Java, Python, Go, frontend, proto and Docker jobs. Docker images are built on both Intel and ARM runners, so Apple Silicon problems show up in CI.
- **Saswat reviews every pull request** (`CODEOWNERS`); `main` requires one code owner approval, `ci-ok`, and resolved conversations.
- Squash merges only; one story per PR; the PR links its issue and removes the `TODO(ff)` comments it covers.

### 4.10 Deployment

Deployment happens in **Sprint 4** with Terraform, and the environment is torn down when not needed to save money.

- **Bootstrap (permanent):** Terraform state bucket, Route 53 zone, GitHub OIDC roles (no stored AWS keys), budget alert.
- **Environment (built and torn down):** VPC and security groups (only the HTTPS host is public), RDS Postgres, Secrets Manager, ECR, EC2 hosts with fixed private IPs, **Caddy** for HTTPS at `api.<domain>`, **Amplify** for the frontend at `app.<domain>`, CloudWatch logs with an error alarm.
- **Tear down** keeps only database snapshots; **rebuild** restores the latest one.
- Each service applies its own migrations when it starts, so deploys have no separate migration step.

---

## 5. Architecture Decision Records

An **ADR** records one important decision: the situation, what was decided, and what follows from it. ADRs are never deleted: when a decision changes, add a new ADR that **supersedes** the old one and update the old one's status.

| ADR | Decision | Status |
|---|---|---|
| [001](#adr-001-microservices-in-three-languages) | Microservices in Java, Python and Go | Accepted |
| [002](#adr-002-grpc-and-protobuf-with-buf-generated-code-committed) | gRPC and Protobuf with Buf; generated code committed | Accepted |
| [003](#adr-003-stomp-over-websocket-with-full-snapshots) | STOMP over WebSocket, full snapshot in every event | Accepted |
| [004](#adr-004-room-is-the-conductor-quiz-engine-is-stateless) | Room is the conductor; Quiz Engine is stateless | Accepted |
| [005](#adr-005-rooms-live-in-memory) | Rooms live in memory | Superseded by 025 |
| [006](#adr-006-auth0-for-sign-in) | Auth0 for sign-in | Accepted |
| [007](#adr-007-riot-sign-on-only-links-accounts) | Riot Sign-On only links accounts; mock until approval | Accepted |
| [008](#adr-008-henrikdev-now-riots-api-after-approval) | HenrikDev now, Riot's API after approval | Accepted |
| [009](#adr-009-full-replace-syncs-with-24-hour-freshness) | Full-replace syncs with 24-hour freshness | Accepted |
| [010](#adr-010-account-owns-sync-status) | Account owns sync status | Accepted |
| [011](#adr-011-what-match-data-stores-and-shows) | Store everyone in a match, show only linked players | Accepted |
| [012](#adr-012-one-database-one-schema-per-service) | One database, one schema per service | Accepted |
| [013](#adr-013-each-service-runs-its-own-migrations) | Each service runs its own migrations | Accepted |
| [014](#adr-014-the-server-decides-time-and-answers) | The server decides time and answers | Accepted |
| [015](#adr-015-hardcoded-question-templates-from-a-shared-doc) | Hardcoded question templates from a shared doc | Accepted |
| [016](#adr-016-two-level-health-checks) | Two-level health checks | Accepted |
| [017](#adr-017-one-live-websocket-per-player) | One live WebSocket per player | Accepted |
| [018](#adr-018-docker-compose-and-mise-for-local-development) | Docker Compose and mise for local development | Accepted |
| [019](#adr-019-terraform-on-aws-deployed-late-torn-down-when-idle) | Terraform on AWS, deployed late, torn down when idle | Accepted |
| [020](#adr-020-one-reviewer-squash-merges-one-required-check) | One reviewer, squash merges, one required check | Accepted |
| [021](#adr-021-invite-only-live-site-before-riot-approval) | Invite-only live site before Riot approval | Accepted |
| [022](#adr-022-staying-signed-in) | Staying signed in | Accepted |
| [023](#adr-023-no-load-balancer-yet) | No load balancer yet | Accepted |
| [024](#adr-024-free-personalized-trivia-no-ads) | Free personalized trivia, no ads | Accepted |
| [025](#adr-025-rooms-are-stored-in-postgres) | Rooms are stored in Postgres | Accepted |
| [026](#adr-026-disconnects-finish-the-question-then-vote-on-short-pauses) | Disconnects: finish the question, then vote on short pauses | Accepted |
| [027](#adr-027-deleted-accounts-become-deleted-player) | Deleted accounts become "Deleted player" | Accepted |

### ADR-001: Microservices in three languages

- **Status:** Accepted · October 2026
- **Context:** FriendlyFire is a club project; a goal is for members to learn how real distributed systems are built, across popular languages.
- **Decision:** separate services in Java (Gateway, Account, Room), Python (Quiz Engine, Scoring) and Go (Match Data, mock RSO), each with its own build, tests and Docker image. All Java services use Spring Boot for consistency.
- **Consequences:** more moving parts than a single app would need: contracts, health checks and Compose matter from day one. In return, each area is small and easy to own, and members get experience in a realistic setup. Auth stays separate from the Gateway so the Gateway holds no business logic.

### ADR-002: gRPC and Protobuf with Buf; generated code committed

- **Status:** Accepted · October 2026
- **Context:** three languages must agree on every message, and the team builds services in parallel.
- **Decision:** gRPC with Protobuf contracts in `proto/`, managed by Buf (lint, breaking-change checks, remote code generation). Generated code in `gen/` is committed. Contract changes need a project manager's approval; deliberate breaks use the `breaking-change` label.
- **Consequences:** contracts are the single source of truth and compile-time checked in every language. Committing `gen/` means nobody needs Buf installed to build a service; CI verifies `gen/` is up to date.

### ADR-003: STOMP over WebSocket, with full snapshots

- **Status:** Accepted · October 2026
- **Context:** rooms need live updates; players drop and reconnect, especially on phones.
- **Decision:** browsers use STOMP over a WebSocket to the Gateway only. Room streams events over gRPC; the Gateway relays them. Every event carries the **full room snapshot** (rooms are small: at most 8 players).
- **Consequences:** the frontend replaces its state on each event, so it can't drift, and reconnecting never needs a replay. Messages are slightly larger than diffs, which doesn't matter at this size.

### ADR-004: Room is the conductor; Quiz Engine is stateless

- **Status:** Accepted · October 2026
- **Context:** a quiz involves questions, timing, grading and scoring; spreading state across services makes it hard to reason about and slows every answer.
- **Decision:** Room owns the quiz's live state and timing. It asks Quiz Engine for **all questions up front** (with answers), grades answers itself, and calls Scoring **once per round**. Quiz Engine keeps no state.
- **Consequences:** an answer costs one internal hop (Gateway → Room). Quiz Engine is a pure "stats in, questions out" function that's easy to test. Room becomes the most complex service and needs careful concurrency (a row lock per room in Postgres; see [ADR-025](#adr-025-rooms-are-stored-in-postgres)).

### ADR-005: Rooms live in memory

- **Status:** Superseded by [ADR-025](#adr-025-rooms-are-stored-in-postgres) · October 2026
- **Context:** rooms last about 10 minutes and we run one Room instance.
- **Decision:** keep rooms in memory behind a `RoomRepository` interface. No Redis.
- **Consequences:** a Room restart ends rooms in progress (acceptable now). Running several Room instances later needs a shared store and an external STOMP broker; the interface makes swapping the store a contained change. Finished results are safe in Scoring.

### ADR-006: Auth0 for sign-in

- **Status:** Accepted · October 2026
- **Context:** players need accounts that aren't tied to Riot, so other games can be added later. Options considered: Amazon Cognito, Auth0, Clerk, Firebase Auth, self-hosted Keycloak.
- **Decision:** Auth0, with Google and email/password (email must be verified). The Gateway validates Auth0 tokens; our own `user_id` is separate from the Auth0 subject.
- **Consequences:** a generous free tier, good Spring Boot and Next.js support, and it lives outside AWS, so tearing down AWS never touches accounts. Deleting a FriendlyFire account doesn't delete the Auth0 login.

### ADR-007: Riot Sign-On only links accounts

- **Status:** Accepted · October 2026
- **Context:** Riot requires players to opt in through Riot Sign-On (RSO), but RSO is only available to apps with a production key, which needs a working app first.
- **Decision:** players sign in with Auth0, then **link** their Riot account through RSO. Until approval, `mock-rso-service` imitates RSO with real, consenting test players. After looking up the PUUID, Riot's token is discarded.
- **Consequences:** the real RSO later is a configuration change (`RiotRsoClient`). Nothing sensitive needs protecting long-term, because we keep no Riot tokens. Riot redirects to a **frontend** page, which completes the link through the Gateway with the player's token (a redirect alone carries no sign-in). The mock must not be open to the public, hence the invite-only site.

### ADR-008: HenrikDev now, Riot's API after approval

- **Status:** Accepted · October 2026
- **Context:** VALORANT has no personal API keys; development needs real match data now.
- **Decision:** use the community HenrikDev API in development behind the `MatchSource` interface; switch to Riot's official API (`RiotSource`) after approval. Only **Competitive and Unrated** matches from the **last 30 days** are in scope.
- **Consequences:** HenrikDev's limit (30 requests a minute) makes syncs slow, so the rate limiter, queue and time estimates matter; offline fixtures keep tests and local work fast. Production uses only Riot's API.

### ADR-009: Full-replace syncs with 24-hour freshness

- **Status:** Accepted · October 2026
- **Context:** questions should reflect recent play, and syncs are slow.
- **Decision:** each sync fetches the full 30-day window and **replaces** the player's data in one transaction; old data stays until a new fetch succeeds. Data is fresh for **24 hours**. Players with stale data are **blocked** from starting a quiz and shown "waiting for data to sync · ~N min".
- **Consequences:** simple and always consistent (no partial merges). Syncs repeat work, which is acceptable at this scale. Friends meeting the next day all need fresh syncs, and every sync shares one rate limit (30 requests a minute on HenrikDev), so rooms can wait at busy times. To keep that visible and short: Account starts syncs automatically at sign-in and whenever it sees stale data, and a **banner on every page** shows "Syncing your matches · ~N min" until the player's data is fresh. Riot's production limits are much higher.

### ADR-010: Account owns sync status

- **Status:** Accepted · October 2026
- **Context:** freshness is part of "is this player ready?", which several places need (sign-in, profile, lobby).
- **Decision:** Account applies the 24-hour rule and exposes each player's data status; Room and the Gateway ask Account, not Match Data. Freshness is checked at sign-in.
- **Consequences:** one place owns the rule. Account depends on Match Data for raw status; Room depends on Account instead of Match Data.

### ADR-011: What Match Data stores and shows

- **Status:** Accepted · October 2026
- **Context:** good questions compare a player with the whole match ("Who topped the scoreboard?"). Storing a match means storing everyone in it. Once the player whose matches are fetched has consented, storing that match data in full is acceptable; this is how established stats sites such as Tracker.gg and Blitz work. What Riot's policies forbid is **showing** data about players who haven't opted in.
- **Decision:** Match Data stores **every player** in a linked player's matches, with full stats, so comparisons can be computed. **Only linked players' rows and computed comparison numbers ever leave Match Data**; other players' names, Riot IDs and PUUIDs are never returned or shown. Unlinking deletes the player's link and the matches synced for them; their stats may remain as a participant in matches synced for friends, but they're never shown because they're no longer linked. The Privacy Policy explains all of this.
- **Consequences:** comparisons stay accurate and new comparison types don't need a re-sync. Match Data carries the responsibility of never leaking other players' data; tests check that no RPC returns a player outside the request.

### ADR-012: One database, one schema per service

- **Status:** Accepted · October 2026
- **Context:** separate databases per service would be costly and slow for a small team.
- **Decision:** one Postgres database; Account, Room, Scoring and Match Data each own a schema and only connect to their own. Other services get data through RPCs.
- **Consequences:** cheap and simple to run; ownership stays clear. Never query another service's schema.

### ADR-013: Each service runs its own migrations

- **Status:** Accepted · October 2026 · supersedes the earlier "one shared migration tool" plan
- **Decision:** Flyway (Account and Room), Alembic with raw SQL (Scoring), golang-migrate embedded in the binary (Match Data). Each applies its migrations at startup.
- **Consequences:** services are self-contained and tests get tables automatically. A service with tables may fail to start without Postgres (see the startup rule in [4.4](#44-health-checks)); once running it must never crash because of Postgres.

### ADR-014: The server decides time and answers

- **Status:** Accepted · October 2026
- **Decision:** answer times are taken when answers arrive at Room; correct answers are never sent to browsers before the reveal; one answer per question; points are calculated only by Scoring.
- **Consequences:** cheating by editing the browser is pointless. Players on slow connections lose a little time, which the network bar makes visible.

### ADR-015: Hardcoded question templates from a shared doc

- **Status:** Accepted · October 2026
- **Decision:** one question type for now, **pick the player**. Questions are written in a shared Google Doc (with content rules and review) and hardcoded as templates in Quiz Engine, at least 10 per developer. Most templates look **across all of a player's recent Competitive and Unrated matches** (rates, totals, favourites); single-match questions are rare.
- **Consequences:** templates are reviewed like code and tested (exactly one correct player; ties skipped). Adding questions needs a deploy, which is fine for now.

### ADR-016: Two-level health checks

- **Status:** Accepted · October 2026
- **Decision:** `grpc.health.v1` for liveness, plus `DependencyHealthService`, which checks every real dependency with the real clients and returns a tree. The deep check is public outside production and admin-only in production.
- **Consequences:** one page shows every connection in the system, which makes setup problems and outages easy to find. Each new dependency must be added to its service's check.

### ADR-017: One live WebSocket per player

- **Status:** Accepted · October 2026
- **Decision:** a player may have one live connection, and the newest wins: a new connection replaces the old one, which is closed with `ALREADY_CONNECTED`. *(Changed November 2026. It used to refuse the new connection unless the old one had missed pings for 10 seconds, which could lock a phone out after a network change.)*
- **Consequences:** no confusing double sessions or duplicate answers, and a phone that changed networks or a half-open socket can never lock a player out. The replaced tab says where the game went and offers **Play here** to take it back.

### ADR-018: Docker Compose and mise for local development

- **Status:** Accepted · October 2026
- **Decision:** the whole system runs in Docker Compose with hot reload, on macOS (Intel and Apple Silicon) and Windows (WSL2). Images support both chip types. Editor tools come from `mise`, installed per user and active only inside the repo. Dev Containers were considered and not adopted.
- **Consequences:** one command starts everything; laptops with 8 GB can start a subset. Tool versions are pinned and match CI.

### ADR-019: Terraform on AWS, deployed late, torn down when idle

- **Status:** Accepted · October 2026
- **Decision:** all AWS infrastructure is Terraform. Deployment happens in the final sprint; the environment is torn down when not in use, keeping database snapshots. Caddy handles HTTPS on EC2; Amplify hosts the frontend.
- **Consequences:** low cost while developing. The final sprint carries deployment risk, so the Terraform bootstrap and the domain are done earlier.

### ADR-020: One reviewer, squash merges, one required check

- **Status:** Accepted · October 2026
- **Decision:** Saswat is the only code owner and reviews every PR; `main` requires a code owner approval and the `ci-ok` check; squash merges only. Saswat's own PRs are merged with the admin override after an informal review.
- **Consequences:** consistent quality and one person who knows the whole codebase. Review time is the bottleneck, so PRs stay small (one story) and must pass CI before review.

### ADR-021: Invite-only live site before Riot approval

- **Status:** Accepted · October 2026
- **Decision:** until Riot approves the production key, the production Gateway admits only verified emails on a tester list (admins always). One setting turns it off after approval.
- **Consequences:** we stay within Riot's policies (no public use without real opt-in) and the public mock RSO can't be abused.

### ADR-022: Staying signed in

- **Status:** Accepted · November 2026
- **Decision:** the Auth0 Next.js SDK keeps tokens in an encrypted `HttpOnly` cookie. Access tokens last 1 hour and are refreshed silently with refresh tokens (rotation on). Refresh tokens and the app session last 7 days idle, 30 days at most. The WebSocket token is checked when connecting; **open connections continue past token expiry**, and reconnecting needs a fresh token.
- **Consequences:** players who play weekly stay signed in for a month. Not closing live connections avoids kicking players out mid-quiz. REST calls still check the token every time, so a stale connection can only keep playing in rooms the player was already in; deleting the account closes it (`ACCOUNT_DELETED`).

### ADR-023: No load balancer yet

- **Status:** Accepted · October 2026
- **Decision:** one instance per service, with Caddy in front of the Gateway. No AWS load balancer.
- **Consequences:** cheaper and simpler, and enough for the expected scale (tens of concurrent players at launch). Rooms are already shared through Postgres ([ADR-025](#adr-025-rooms-are-stored-in-postgres)), so scaling the Gateway past one instance needs a shared record of who is connected (for the one-connection rule) and then a load balancer.

### ADR-024: Free personalized trivia, no ads

- **Status:** Accepted · October 2026
- **Decision:** FriendlyFire is described as **personalized trivia** (not a "game") and is completely free, with no ads or paid features.
- **Consequences:** this is what keeps us within Riot's policy for fan creations that use Riot's material. Adding payments or ads later would need a new ADR and Riot's review.

### ADR-025: Rooms are stored in Postgres

- **Status:** Accepted · October 2026 · supersedes [ADR-005](#adr-005-rooms-live-in-memory)
- **Context:** with rooms in memory, a restart or crash of room-service ends every room in progress, and running a second copy of room-service isn't possible: rooms and timers would exist on only one copy.
- **Decision:** room-service owns a `room` schema (Flyway migrations) and stores rooms, players, the current quiz's questions with answers, answers and votes there. Each action locks its room row (`SELECT … FOR UPDATE`). Phase deadlines are stored: the copy that changes a room runs an exact local timer for the next deadline, and a fallback scheduler on every copy advances rooms whose deadline passed without being handled (`FOR UPDATE SKIP LOCKED`), so phases end on time and survive a crash. Changes are announced with Postgres `NOTIFY`, so every copy can forward events to its own streams. `RoomRepository` stays an interface, with an in-memory version for unit tests.
- **Consequences:** rooms survive restarts and deploys, and room-service can run several copies without Redis or a separate message broker. Every action now writes to Postgres, which is fine at our scale (a few writes per second per room) but makes Room's integration tests important. Room now owns tables, so it follows the startup rule for table-owning services, and its health check includes Postgres.

### ADR-026: Disconnects: finish the question, then vote on short pauses

- **Status:** Accepted · October 2026 · replaces the earlier "pause after 15 seconds, wait 30 seconds" plan
- **Context:** stopping a question the moment someone drops spoils it for everyone who is mid-answer, and waiting forever for one player ruins the quiz.
- **Decision:** the current question always finishes; the disconnected player just doesn't answer it. After its reveal, if they're still gone, the others vote: **Pause 1 minute**, **Continue without them** or **End quiz**. Pauses can add up to **3 minutes** per quiz; when a pause ends with the player still gone, the room votes again; once the 3 minutes are used, only Continue or End remain. Most votes wins; a tie pauses if pause time is left, otherwise continues.
- **Consequences:** no question is ever interrupted, and the longest a room can wait for one player is 3 minutes. Room needs a `PAUSED` phase and a "pause" vote option in the contract (replacing the earlier `WAIT` option).

### ADR-027: Deleted accounts become "Deleted player"

- **Status:** Accepted · October 2026
- **Context:** past quizzes are shared history: deleting one player's rows would change everyone else's scoreboards, but keeping their name breaks the promise that deleting an account removes their data.
- **Decision:** `DeleteAccount` calls `ScoringService.AnonymizePlayer`, which replaces the player's display name with "Deleted player" and removes the link to their `user_id`, keeping their scores.
- **Consequences:** friends' history stays intact, and nothing identifies the deleted player. This adds an Account → Scoring dependency (in who-calls-whom and Account's health check) and a new Scoring RPC.

### Writing a new ADR

Add it to the index table and below, with the next number:

```markdown
### ADR-0NN: Short title

- **Status:** Proposed | Accepted | Superseded by ADR-0MM · Month Year
- **Context:** what situation or problem led to this decision.
- **Decision:** what we decided, in one or two sentences.
- **Consequences:** what becomes easier, what becomes harder, and what we must now do.
```

Propose it in a pull request; it becomes **Accepted** when a project manager approves the PR.

---

## 6. Glossary

| Term | Meaning |
|---|---|
| **gRPC** | How our services call each other: like calling a function on another service, with messages defined in `.proto` files. |
| **Protobuf / `.proto`** | The language for defining gRPC messages and services. |
| **Buf** | The tool that lints `.proto` files, checks for breaking changes and generates code. |
| **STOMP** | A simple messaging protocol on top of WebSockets: browsers subscribe to destinations like `/topic/room/K7QM2X` and send to ones like `/app/room/K7QM2X/answer`. |
| **Snapshot** | The full state of a room, sent with every room event. |
| **PUUID** | A player's permanent Riot ID. Never leaves Account and Match Data. |
| **Riot ID** | The visible name, e.g. `Sam#NA1` (game name + tag line). |
| **RSO** | Riot Sign-On, Riot's OAuth service for players to approve apps. |
| **HenrikDev** | A community API for VALORANT data, used until we have Riot's production key. |
| **Sync** | Fetching a player's last 30 days of matches and replacing their stored data. |
| **Fresh** | Synced less than 24 hours ago. |
| **Auth0 subject** | Auth0's ID for a login (e.g. `google-oauth2|1234`); mapped to our own `user_id`. |
| **Dependency health tree** | The result of `/api/health/deep`: every service and what it can reach. |
| **`TODO(ff)`** | A marker in stub code describing work that a backlog story will do. |
| **ADR** | Architecture Decision Record: a short note explaining one important decision. |