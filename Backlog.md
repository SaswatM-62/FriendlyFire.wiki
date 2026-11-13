# FriendlyFire Backlog

All features and stories for FriendlyFire, generated from the backlog JSON (version 2026-10-26). The **GitHub Project board is the source of truth** for status and assignees; this page is the reference for what each story means. Each story's title matches its GitHub issue (e.g. *FF-503 Home page*).

**7 features · 97 stories** · Sprint 1 starts Oct 26; the demo is the day after Sprint 4 ends.

## Contents

- [How to read this page](#how-to-read-this-page)
- [Sprints](#sprints)
- [Features](#features)
- [Sprint plan](#sprint-plan) ([Sprint 1](#sprint-1), [Sprint 2](#sprint-2), [Sprint 3](#sprint-3), [Sprint 4](#sprint-4), [Backlog](#backlog-after-the-demo))
- [Features and stories](#features-and-stories)
  - [F0 Setup](#f0-setup)
  - [F1 Accounts & Riot linking](#f1-accounts--riot-linking)
  - [F2 Match data](#f2-match-data)
  - [F3 Rooms & lobby](#f3-rooms--lobby)
  - [F4 The quiz](#f4-the-quiz)
  - [F5 Game experience](#f5-game-experience)
  - [F6 Launch](#f6-launch)

## How to read this page

| Field | Values |
|---|---|
| **Size** | **S**: About 2 hours with AI help · **M**: About 4 hours · **L**: About 8 hours; split it if it grows |
| **Priority** | **P1**: On the core path: sign in → link → sync → room → quiz → podium. Do these first. · **P2**: Must-have, but not on the core path. · **P3**: Must-have polish. Do last. |
| **Owner** | **anyone**: Any developer can pick it up. · **PM**: A project manager does it; not counted in developer hours. |
| **Cut line** ✂️ | Stories labelled cut-line are the first to drop (or move to the backlog) if a sprint runs over. FF-210 isn't one: the full-quiz end-to-end test (FF-603) needs it. |

**Definition of Done** (every story):

- Tests included: unit tests, plus integration tests when it touches Postgres or an HTTP API.
- CI is green (ci-ok).
- One approving review; contract changes need a project manager's approval.
- The TODO(ff) comments this story covers are removed.
- README or docs updated if setup or behaviour changed.
- Demoed at the sprint review.

## Sprints

| Sprint | Dates | Stories | Dev hours | Goal |
|---|---|---:|---:|---|
| [Sprint 1](#sprint-1) | Oct 26 – Nov 1 | 26 | 86 | Foundations every feature builds on: sign-in, the admin role, the mock RSO, migrations, the updated contracts, fetching and storing matches (plus offline mode), room state, the question engine and the frontend shell, and buying the domain. |
| [Sprint 2](#sprint-2) | Nov 2 – Nov 8 | 25 | 94 | The core loop works without polish: link a Riot account, sync, create and join a room, leave, kick and settings, dropped connections, locked-down room channels, the first 40 questions, and a full quiz from start to final scores. |
| [Sprint 3](#sprint-3) | Nov 9 – Nov 15 | 25 | 100 | Every feature is finished in the browser: lobby, question, reveal, podium, vote, profile and history screens, readiness tags, reconnect, network bar, sound, the polish pass, security basics, legal pages, the last 40 questions, and the full-quiz end-to-end test. Also the Terraform bootstrap, so Sprint 4 can deploy. Feature freeze at the end of this sprint. |
| [Sprint 4](#sprint-4) | Nov 16 – Nov 22 | 11 | 46 | Deploy and rehearse: network and database, servers and HTTPS, frontend hosting, tear down and rebuild, bug bash and fixes, demo rehearsal, and connecting the finished screens to the real servers (FF-515 to FF-517). |
| [Backlog (after the demo)](#backlog-after-the-demo) | After the demo | 10 | 40 | Work for the Riot production key, after launch, and practice bots. |

> **Capacity.** 8 developers at about 6 hours a week, some up to 10; 2 project managers: about 55–65 developer hours a week. Sprints 1–3 plan about 280 developer hours (86, 94 and 100) against an estimated 55–65 a week, so every sprint is over capacity. Work in priority order. If a sprint overruns, the cut-line stories (FF-311, FF-410, FF-411, FF-511, FF-512, FF-514) are the first to drop or move: P3 polish may spill into Sprint 4 next to deployment, the rest goes to the backlog. Everything else is feature-frozen at the end of Sprint 3.

## Features

| Feature | Goal | Stories | Dev hours |
|---|---|---:|---:|
| [F0 Setup](#f0-setup) | Shared pieces every feature needs before real work starts: the mock Riot Sign-On, the database and migrations, the Auth0 tenant, and consenting test players. | 8 | 20 |
| [F1 Accounts & Riot linking](#f1-accounts--riot-linking) | Players can sign in, link their Riot account through Riot Sign-On (the mock until Riot approves us), and manage their account. | 10 | 38 |
| [F2 Match data](#f2-match-data) | Each linked player's last 30 days of matches are fetched, stored and kept fresh (under 24 hours old), within HenrikDev's rate limit. | 10 | 50 |
| [F3 Rooms & lobby](#f3-rooms--lobby) | Players can create and join rooms with a code, see each other live, see who is ready, and recover from dropped connections. | 13 | 54 |
| [F4 The quiz](#f4-the-quiz) | A room can play a full quiz: questions built from players' stats, timed answers, scoring, reveals, votes after disconnects, and history. | 19 | 62 |
| [F5 Game experience](#f5-game-experience) | The app looks and feels like a party game on desktop and phone: dark theme, clear screens for every phase, animations and sound. | 19 | 78 |
| [F6 Launch](#f6-launch) | The app is secure, tested end to end, deployed on AWS with HTTPS, and ready for the Nov 23 demo and the Riot production key application. | 18 | 64 |

## Sprint plan

Stories per sprint in priority order. ✂️ = cut line, 👤 = project manager task.

### Sprint 1

*Oct 26 – Nov 1 · 26 stories · 86 dev hours.* Foundations every feature builds on: sign-in, the admin role, the mock RSO, migrations, the updated contracts, fetching and storing matches (plus offline mode), room state, the question engine and the frontend shell, and buying the domain.

| Story | Feature | Size | Priority | Depends on |
|---|---|:-:|:-:|---|
| [FF-001 Mock Riot Sign-On API](#ff-001-mock-riot-sign-on-api) | F0 | M | P1 | — |
| [FF-002 Database setup and migrations in each service](#ff-002-database-setup-and-migrations-in-each-service) | F0 | M | P1 | — |
| [FF-003 Set up Auth0 for development](#ff-003-set-up-auth0-for-development) | F0 | S | P1 | — |
| [FF-004 Collect test players for development](#ff-004-collect-test-players-for-development) 👤 | F0 | S | P1 | — |
| [FF-005 Gateway API reference for the frontend](#ff-005-gateway-api-reference-for-the-frontend) | F0 | M | P1 | — |
| [FF-006 Consistent API errors and gRPC deadlines](#ff-006-consistent-api-errors-and-grpc-deadlines) | F0 | S | P1 | — |
| [FF-102 Sign in on the frontend](#ff-102-sign-in-on-the-frontend) | F1 | M | P1 | [FF-003](#ff-003-set-up-auth0-for-development) |
| [FF-103 Check sign-in on every Gateway request](#ff-103-check-sign-in-on-every-gateway-request) | F1 | M | P1 | [FF-003](#ff-003-set-up-auth0-for-development), [FF-105](#ff-105-create-users-on-their-first-sign-in) |
| [FF-105 Create users on their first sign-in](#ff-105-create-users-on-their-first-sign-in) | F1 | M | P1 | [FF-002](#ff-002-database-setup-and-migrations-in-each-service) |
| [FF-202 Update contracts for 24-hour freshness and sync status in Account](#ff-202-update-contracts-for-24-hour-freshness-and-sync-status-in-account) | F2 | L | P1 | — |
| [FF-203 Write the stats catalogue](#ff-203-write-the-stats-catalogue) | F2 | S | P1 | [FF-204](#ff-204-save-real-henrikdev-responses-for-tests) |
| [FF-204 Save real HenrikDev responses for tests](#ff-204-save-real-henrikdev-responses-for-tests) | F2 | S | P1 | [FF-004](#ff-004-collect-test-players-for-development) |
| [FF-205 Stay within HenrikDev's rate limit](#ff-205-stay-within-henrikdevs-rate-limit) | F2 | M | P1 | — |
| [FF-206 Fetch matches from HenrikDev](#ff-206-fetch-matches-from-henrikdev) | F2 | L | P1 | [FF-203](#ff-203-write-the-stats-catalogue), [FF-204](#ff-204-save-real-henrikdev-responses-for-tests), [FF-205](#ff-205-stay-within-henrikdevs-rate-limit) |
| [FF-207 Store matches and sync status](#ff-207-store-matches-and-sync-status) | F2 | M | P1 | [FF-002](#ff-002-database-setup-and-migrations-in-each-service) |
| [FF-301 Room state and room codes](#ff-301-room-state-and-room-codes) | F3 | M | P1 | — |
| [FF-401 Set up the question bank Google Doc](#ff-401-set-up-the-question-bank-google-doc) 👤 | F4 | S | P1 | [FF-203](#ff-203-write-the-stats-catalogue) |
| [FF-402 Build the question engine](#ff-402-build-the-question-engine) | F4 | L | P1 | — |
| [FF-412 Calculate points and ranks](#ff-412-calculate-points-and-ranks) | F4 | S | P1 | — |
| [FF-413 Store quiz results](#ff-413-store-quiz-results) | F4 | M | P1 | [FF-002](#ff-002-database-setup-and-migrations-in-each-service) |
| [FF-502 Frontend foundation](#ff-502-frontend-foundation) | F5 | M | P1 | — |
| [FF-604 Buy the domain](#ff-604-buy-the-domain) 👤 | F6 | S | P1 | — |
| [FF-007 Document how FriendlyFire works](#ff-007-document-how-friendlyfire-works) | F0 | S | P2 | — |
| [FF-106 Change your display name](#ff-106-change-your-display-name) | F1 | S | P2 | [FF-103](#ff-103-check-sign-in-on-every-gateway-request), [FF-105](#ff-105-create-users-on-their-first-sign-in) |
| [FF-210 Offline match data from saved responses](#ff-210-offline-match-data-from-saved-responses) | F2 | S | P2 | [FF-206](#ff-206-fetch-matches-from-henrikdev) |
| [FF-602 Admin role and a private status page](#ff-602-admin-role-and-a-private-status-page) | F6 | S | P2 | [FF-103](#ff-103-check-sign-in-on-every-gateway-request) |

### Sprint 2

*Nov 2 – Nov 8 · 25 stories · 94 dev hours.* The core loop works without polish: link a Riot account, sync, create and join a room, leave, kick and settings, dropped connections, locked-down room channels, the first 40 questions, and a full quiz from start to final scores.

| Story | Feature | Size | Priority | Depends on |
|---|---|:-:|:-:|---|
| [FF-104 Check sign-in on WebSocket connections](#ff-104-check-sign-in-on-websocket-connections) | F1 | M | P1 | [FF-103](#ff-103-check-sign-in-on-every-gateway-request) |
| [FF-109 Start linking a Riot account](#ff-109-start-linking-a-riot-account) | F1 | M | P1 | [FF-103](#ff-103-check-sign-in-on-every-gateway-request), [FF-105](#ff-105-create-users-on-their-first-sign-in), [FF-001](#ff-001-mock-riot-sign-on-api) |
| [FF-110 Finish linking a Riot account](#ff-110-finish-linking-a-riot-account) | F1 | M | P1 | [FF-109](#ff-109-start-linking-a-riot-account), [FF-202](#ff-202-update-contracts-for-24-hour-freshness-and-sync-status-in-account) |
| [FF-112 Check match data freshness at sign-in](#ff-112-check-match-data-freshness-at-sign-in) | F1 | M | P1 | [FF-202](#ff-202-update-contracts-for-24-hour-freshness-and-sync-status-in-account), [FF-209](#ff-209-serve-match-data-over-grpc), [FF-110](#ff-110-finish-linking-a-riot-account) |
| [FF-208 Run syncs in the background with an estimated time](#ff-208-run-syncs-in-the-background-with-an-estimated-time) | F2 | L | P1 | [FF-205](#ff-205-stay-within-henrikdevs-rate-limit), [FF-206](#ff-206-fetch-matches-from-henrikdev), [FF-207](#ff-207-store-matches-and-sync-status) |
| [FF-209 Serve match data over gRPC](#ff-209-serve-match-data-over-grpc) | F2 | M | P1 | [FF-202](#ff-202-update-contracts-for-24-hour-freshness-and-sync-status-in-account), [FF-208](#ff-208-run-syncs-in-the-background-with-an-estimated-time) |
| [FF-302 Stream live room events](#ff-302-stream-live-room-events) | F3 | M | P1 | [FF-301](#ff-301-room-state-and-room-codes) |
| [FF-303 Create and join rooms](#ff-303-create-and-join-rooms) | F3 | M | P1 | [FF-301](#ff-301-room-state-and-room-codes), [FF-302](#ff-302-stream-live-room-events), [FF-103](#ff-103-check-sign-in-on-every-gateway-request), [FF-202](#ff-202-update-contracts-for-24-hour-freshness-and-sync-status-in-account) |
| [FF-304 Forward room events to browsers](#ff-304-forward-room-events-to-browsers) | F3 | M | P1 | [FF-302](#ff-302-stream-live-room-events), [FF-104](#ff-104-check-sign-in-on-websocket-connections) |
| [FF-403 Generate a whole quiz in one call](#ff-403-generate-a-whole-quiz-in-one-call) | F4 | M | P1 | [FF-402](#ff-402-build-the-question-engine), [FF-209](#ff-209-serve-match-data-over-grpc) |
| [FF-404 Question pack 1: add at least 10 questions](#ff-404-question-pack-1-add-at-least-10-questions) | F4 | S | P1 | [FF-401](#ff-401-set-up-the-question-bank-google-doc), [FF-402](#ff-402-build-the-question-engine) |
| [FF-405 Question pack 2: add at least 10 questions](#ff-405-question-pack-2-add-at-least-10-questions) | F4 | S | P1 | [FF-401](#ff-401-set-up-the-question-bank-google-doc), [FF-402](#ff-402-build-the-question-engine) |
| [FF-406 Question pack 3: add at least 10 questions](#ff-406-question-pack-3-add-at-least-10-questions) | F4 | S | P1 | [FF-401](#ff-401-set-up-the-question-bank-google-doc), [FF-402](#ff-402-build-the-question-engine) |
| [FF-407 Question pack 4: add at least 10 questions](#ff-407-question-pack-4-add-at-least-10-questions) | F4 | S | P1 | [FF-401](#ff-401-set-up-the-question-bank-google-doc), [FF-402](#ff-402-build-the-question-engine) |
| [FF-414 Score a quiz while it runs](#ff-414-score-a-quiz-while-it-runs) | F4 | M | P1 | [FF-412](#ff-412-calculate-points-and-ranks), [FF-413](#ff-413-store-quiz-results) |
| [FF-416 Start a quiz](#ff-416-start-a-quiz) | F4 | M | P1 | [FF-303](#ff-303-create-and-join-rooms), [FF-403](#ff-403-generate-a-whole-quiz-in-one-call), [FF-414](#ff-414-score-a-quiz-while-it-runs) |
| [FF-417 Run the quiz from countdown to final standings](#ff-417-run-the-quiz-from-countdown-to-final-standings) | F4 | L | P1 | [FF-301](#ff-301-room-state-and-room-codes), [FF-302](#ff-302-stream-live-room-events), [FF-414](#ff-414-score-a-quiz-while-it-runs) |
| [FF-418 Answer questions](#ff-418-answer-questions) | F4 | M | P1 | [FF-417](#ff-417-run-the-quiz-from-countdown-to-final-standings) |
| [FF-503 Home page](#ff-503-home-page) | F5 | M | P1 | [FF-102](#ff-102-sign-in-on-the-frontend), [FF-502](#ff-502-frontend-foundation), [FF-513](#ff-513-fake-backend-for-building-screens) |
| [FF-513 Fake backend for building screens](#ff-513-fake-backend-for-building-screens) | F5 | M | P1 | [FF-005](#ff-005-gateway-api-reference-for-the-frontend), [FF-502](#ff-502-frontend-foundation) |
| [FF-305 Lock down room channels](#ff-305-lock-down-room-channels) | F3 | M | P2 | [FF-104](#ff-104-check-sign-in-on-websocket-connections), [FF-303](#ff-303-create-and-join-rooms) |
| [FF-306 Leave, kick and change settings](#ff-306-leave-kick-and-change-settings) | F3 | M | P2 | [FF-303](#ff-303-create-and-join-rooms), [FF-304](#ff-304-forward-room-events-to-browsers) |
| [FF-308 Handle dropped connections on the server](#ff-308-handle-dropped-connections-on-the-server) | F3 | M | P2 | [FF-304](#ff-304-forward-room-events-to-browsers) |
| [FF-311 Close abandoned rooms](#ff-311-close-abandoned-rooms) ✂️ | F3 | S | P2 | [FF-302](#ff-302-stream-live-room-events), [FF-308](#ff-308-handle-dropped-connections-on-the-server) |
| [FF-501 Design the look with Claude Design](#ff-501-design-the-look-with-claude-design) 👤 | F5 | M | P2 | — |

### Sprint 3

*Nov 9 – Nov 15 · 25 stories · 100 dev hours.* Every feature is finished in the browser: lobby, question, reveal, podium, vote, profile and history screens, readiness tags, reconnect, network bar, sound, the polish pass, security basics, legal pages, the last 40 questions, and the full-quiz end-to-end test. Also the Terraform bootstrap, so Sprint 4 can deploy. Feature freeze at the end of this sprint.

| Story | Feature | Size | Priority | Depends on |
|---|---|:-:|:-:|---|
| [FF-307 Show who's ready to play](#ff-307-show-whos-ready-to-play) | F3 | M | P1 | [FF-112](#ff-112-check-match-data-freshness-at-sign-in), [FF-303](#ff-303-create-and-join-rooms) |
| [FF-408 Question pack 5: add at least 10 questions](#ff-408-question-pack-5-add-at-least-10-questions) | F4 | S | P1 | [FF-401](#ff-401-set-up-the-question-bank-google-doc), [FF-402](#ff-402-build-the-question-engine) |
| [FF-409 Question pack 6: add at least 10 questions](#ff-409-question-pack-6-add-at-least-10-questions) | F4 | S | P1 | [FF-401](#ff-401-set-up-the-question-bank-google-doc), [FF-402](#ff-402-build-the-question-engine) |
| [FF-410 Question pack 7: add at least 10 questions](#ff-410-question-pack-7-add-at-least-10-questions) ✂️ | F4 | S | P1 | [FF-401](#ff-401-set-up-the-question-bank-google-doc), [FF-402](#ff-402-build-the-question-engine) |
| [FF-411 Question pack 8: add at least 10 questions](#ff-411-question-pack-8-add-at-least-10-questions) ✂️ | F4 | S | P1 | [FF-401](#ff-401-set-up-the-question-bank-google-doc), [FF-402](#ff-402-build-the-question-engine) |
| [FF-505 Lobby screen](#ff-505-lobby-screen) | F5 | L | P1 | [FF-503](#ff-503-home-page), [FF-513](#ff-513-fake-backend-for-building-screens) |
| [FF-506 Question screen](#ff-506-question-screen) | F5 | L | P1 | [FF-513](#ff-513-fake-backend-for-building-screens) |
| [FF-507 Reveal and scoreboard](#ff-507-reveal-and-scoreboard) | F5 | M | P1 | [FF-513](#ff-513-fake-backend-for-building-screens) |
| [FF-508 Final standings and play again](#ff-508-final-standings-and-play-again) | F5 | M | P1 | [FF-513](#ff-513-fake-backend-for-building-screens) |
| [FF-603 End-to-end test of a full quiz](#ff-603-end-to-end-test-of-a-full-quiz) | F6 | L | P1 | [FF-210](#ff-210-offline-match-data-from-saved-responses), [FF-416](#ff-416-start-a-quiz), [FF-417](#ff-417-run-the-quiz-from-countdown-to-final-standings), [FF-418](#ff-418-answer-questions), [FF-505](#ff-505-lobby-screen), [FF-506](#ff-506-question-screen) |
| [FF-605 Terraform bootstrap](#ff-605-terraform-bootstrap) | F6 | M | P1 | [FF-604](#ff-604-buy-the-domain) |
| [FF-610 Terms, Privacy Policy and the Riot notice](#ff-610-terms-privacy-policy-and-the-riot-notice) | F6 | M | P1 | [FF-502](#ff-502-frontend-foundation) |
| [FF-518 Contract fields the finished screens need](#ff-518-contract-fields-the-finished-screens-need) | F5 | M | P1 | — |
| [FF-111 Unlink Riot and delete your account](#ff-111-unlink-riot-and-delete-your-account) | F1 | M | P2 | [FF-110](#ff-110-finish-linking-a-riot-account), [FF-209](#ff-209-serve-match-data-over-grpc), [FF-202](#ff-202-update-contracts-for-24-hour-freshness-and-sync-status-in-account) |
| [FF-309 Reconnect automatically in the browser](#ff-309-reconnect-automatically-in-the-browser) | F3 | M | P2 | [FF-502](#ff-502-frontend-foundation), [FF-513](#ff-513-fake-backend-for-building-screens) |
| [FF-310 Network bar and everyone's connection quality](#ff-310-network-bar-and-everyones-connection-quality) | F3 | M | P2 | [FF-304](#ff-304-forward-room-events-to-browsers), [FF-502](#ff-502-frontend-foundation) |
| [FF-415 Quiz history on the server](#ff-415-quiz-history-on-the-server) | F4 | M | P2 | [FF-414](#ff-414-score-a-quiz-while-it-runs) |
| [FF-419 Vote to continue after a disconnect](#ff-419-vote-to-continue-after-a-disconnect) | F4 | M | P2 | [FF-308](#ff-308-handle-dropped-connections-on-the-server), [FF-417](#ff-417-run-the-quiz-from-countdown-to-final-standings) |
| [FF-504 Profile page](#ff-504-profile-page) | F5 | M | P2 | [FF-513](#ff-513-fake-backend-for-building-screens) |
| [FF-509 Vote screen](#ff-509-vote-screen) | F5 | S | P2 | [FF-513](#ff-513-fake-backend-for-building-screens) |
| [FF-510 History page](#ff-510-history-page) | F5 | M | P2 | [FF-513](#ff-513-fake-backend-for-building-screens) |
| [FF-601 Security basics](#ff-601-security-basics) | F6 | M | P2 | [FF-303](#ff-303-create-and-join-rooms), [FF-110](#ff-110-finish-linking-a-riot-account) |
| [FF-511 Sound effects](#ff-511-sound-effects) ✂️ | F5 | M | P3 | [FF-506](#ff-506-question-screen), [FF-507](#ff-507-reveal-and-scoreboard), [FF-508](#ff-508-final-standings-and-play-again) |
| [FF-512 Phone, accessibility and polish pass](#ff-512-phone-accessibility-and-polish-pass) ✂️ | F5 | M | P3 | [FF-501](#ff-501-design-the-look-with-claude-design), [FF-505](#ff-505-lobby-screen), [FF-506](#ff-506-question-screen), [FF-507](#ff-507-reveal-and-scoreboard), [FF-508](#ff-508-final-standings-and-play-again), [FF-510](#ff-510-history-page) |
| [FF-514 Link previews and page titles](#ff-514-link-previews-and-page-titles) ✂️ | F5 | S | P3 | [FF-502](#ff-502-frontend-foundation) |

### Sprint 4

*Nov 16 – Nov 22 · 11 stories · 46 dev hours.* Deploy and rehearse: network and database, servers and HTTPS, frontend hosting, tear down and rebuild, bug bash and fixes, demo rehearsal, and connecting the finished screens to the real servers (FF-515 to FF-517).

| Story | Feature | Size | Priority | Depends on |
|---|---|:-:|:-:|---|
| [FF-606 Terraform: network, database and secrets](#ff-606-terraform-network-database-and-secrets) | F6 | L | P1 | [FF-605](#ff-605-terraform-bootstrap) |
| [FF-607 Terraform: servers, deploys and HTTPS](#ff-607-terraform-servers-deploys-and-https) | F6 | L | P1 | [FF-606](#ff-606-terraform-network-database-and-secrets) |
| [FF-608 Frontend hosting and production sign-in](#ff-608-frontend-hosting-and-production-sign-in) | F6 | M | P1 | [FF-607](#ff-607-terraform-servers-deploys-and-https) |
| [FF-611 Bug bash](#ff-611-bug-bash) | F6 | M | P1 | — |
| [FF-612 Demo script and rehearsal](#ff-612-demo-script-and-rehearsal) 👤 | F6 | S | P1 | — |
| [FF-618 Invite-only live site until Riot approves us](#ff-618-invite-only-live-site-until-riot-approves-us) | F6 | S | P1 | [FF-103](#ff-103-check-sign-in-on-every-gateway-request), [FF-602](#ff-602-admin-role-and-a-private-status-page) |
| [FF-619 Production logs and alerts](#ff-619-production-logs-and-alerts) | F6 | S | P1 | [FF-607](#ff-607-terraform-servers-deploys-and-https) |
| [FF-515 Connect home and profile to the real Gateway](#ff-515-connect-home-and-profile-to-the-real-gateway) | F5 | M | P1 | [FF-102](#ff-102-sign-in-on-the-frontend), [FF-103](#ff-103-check-sign-in-on-every-gateway-request), [FF-105](#ff-105-create-users-on-their-first-sign-in), [FF-106](#ff-106-change-your-display-name), [FF-109](#ff-109-start-linking-a-riot-account), [FF-110](#ff-110-finish-linking-a-riot-account), [FF-111](#ff-111-unlink-riot-and-delete-your-account), [FF-112](#ff-112-check-match-data-freshness-at-sign-in), [FF-303](#ff-303-create-and-join-rooms) |
| [FF-516 Connect the room screens to the live room](#ff-516-connect-the-room-screens-to-the-live-room) | F5 | L | P1 | [FF-104](#ff-104-check-sign-in-on-websocket-connections), [FF-304](#ff-304-forward-room-events-to-browsers), [FF-306](#ff-306-leave-kick-and-change-settings), [FF-307](#ff-307-show-whos-ready-to-play), [FF-308](#ff-308-handle-dropped-connections-on-the-server), [FF-416](#ff-416-start-a-quiz), [FF-417](#ff-417-run-the-quiz-from-countdown-to-final-standings), [FF-418](#ff-418-answer-questions), [FF-419](#ff-419-vote-to-continue-after-a-disconnect), [FF-518](#ff-518-contract-fields-the-finished-screens-need) |
| [FF-609 Tear down and rebuild](#ff-609-tear-down-and-rebuild) | F6 | M | P2 | [FF-607](#ff-607-terraform-servers-deploys-and-https), [FF-608](#ff-608-frontend-hosting-and-production-sign-in) |
| [FF-517 Connect history to the real Gateway](#ff-517-connect-history-to-the-real-gateway) | F5 | S | P2 | [FF-415](#ff-415-quiz-history-on-the-server), [FF-518](#ff-518-contract-fields-the-finished-screens-need) |

### Backlog (after the demo)

*10 stories · 40 dev hours.* Work for the Riot production key, after launch, and practice bots.

| Story | Feature | Size | Priority | Depends on |
|---|---|:-:|:-:|---|
| [FF-314 Practice bots for development](#ff-314-practice-bots-for-development) | F3 | M | P2 | [FF-303](#ff-303-create-and-join-rooms), [FF-417](#ff-417-run-the-quiz-from-countdown-to-final-standings), [FF-418](#ff-418-answer-questions), [FF-210](#ff-210-offline-match-data-from-saved-responses) |
| [FF-613 Apply for Riot's production API key](#ff-613-apply-for-riots-production-api-key) 👤 | F6 | M | P2 | [FF-607](#ff-607-terraform-servers-deploys-and-https), [FF-610](#ff-610-terms-privacy-policy-and-the-riot-notice) |
| [FF-614 Real Riot Sign-On client](#ff-614-real-riot-sign-on-client) | F1 | M | P2 | [FF-613](#ff-613-apply-for-riots-production-api-key) |
| [FF-615 Match data from Riot's API](#ff-615-match-data-from-riots-api) | F2 | L | P2 | [FF-613](#ff-613-apply-for-riots-production-api-key) |
| [FF-315 Room chat that lasts as long as the room](#ff-315-room-chat-that-lasts-as-long-as-the-room) | F3 | L | P2 | [FF-302](#ff-302-stream-live-room-events), [FF-303](#ff-303-create-and-join-rooms), [FF-304](#ff-304-forward-room-events-to-browsers) |
| [FF-616 Admin tools](#ff-616-admin-tools) | F6 | M | P3 | [FF-602](#ff-602-admin-role-and-a-private-status-page) |
| [FF-617 Usage numbers](#ff-617-usage-numbers) | F6 | S | P3 | — |
| [FF-620 Load test with 30 simulated players](#ff-620-load-test-with-30-simulated-players) | F6 | M | P3 | [FF-607](#ff-607-terraform-servers-deploys-and-https) |
| [FF-519 Save your look and use it in rooms](#ff-519-save-your-look-and-use-it-in-rooms) | F5 | M | P3 | [FF-105](#ff-105-create-users-on-their-first-sign-in), [FF-303](#ff-303-create-and-join-rooms), [FF-516](#ff-516-connect-the-room-screens-to-the-live-room) |
| [FF-008 Generate the REST types from the Gateway's OpenAPI docs](#ff-008-generate-the-rest-types-from-the-gateways-openapi-docs) | F0 | S | P3 | [FF-005](#ff-005-gateway-api-reference-for-the-frontend) |

## Features and stories

### F0 Setup

**Goal:** Shared pieces every feature needs before real work starts: the mock Riot Sign-On, the database and migrations, the Auth0 tenant, and consenting test players.

*8 stories · 20 dev hours.*

#### FF-001 Mock Riot Sign-On API

**Sprint 1** · Size **M** · **P1** · Owner: anyone · `mock-rso` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-001%22+in%3Atitle)

> As a developer, I want a fake Riot Sign-On that behaves like the real one so that we can build account linking before Riot approves us.

**What to build**

- /authorize: show a tiny page listing the configured test players; picking one redirects to redirect_uri?code=...&state=... Only redirect URIs from the mock's configuration are allowed (400 otherwise).
- /token: swap a one-time code for an access token; {"error": "invalid_grant"} for an unknown or reused code.
- /userinfo and /riot/account/v1/accounts/me: return the chosen player's sub, PUUID, game name, tag line and region; 401 without a valid token.
- Test players come from a local config file (gitignored) with a committed example file.

**Done when**

- The full code → token → /accounts/me round trip works with curl.
- An unknown redirect URI returns 400 and a reused code returns invalid_grant (tests).

**Code locations** (`TODO(ff)` comments)

- [`handler.go:27`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/mock-rso-service/internal/rso/handler.go#L27) (/authorize) <sub>`services/mock-rso-service/internal/rso/handler.go`</sub>
- [`handler.go:36`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/mock-rso-service/internal/rso/handler.go#L36) (/token) <sub>`services/mock-rso-service/internal/rso/handler.go`</sub>
- [`handler.go:44`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/mock-rso-service/internal/rso/handler.go#L44) (/userinfo) <sub>`services/mock-rso-service/internal/rso/handler.go`</sub>
- [`handler.go:51`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/mock-rso-service/internal/rso/handler.go#L51) (/riot/account/v1/accounts/me) <sub>`services/mock-rso-service/internal/rso/handler.go`</sub>

**Blocks:** [FF-109](#ff-109-start-linking-a-riot-account)

**Notes:** Real club members' details come from FF-004. Keep them out of the repo.

#### FF-002 Database setup and migrations in each service

**Sprint 1** · Size **M** · **P1** · Owner: anyone · `infra` `account` `scoring` `match-data` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-002%22+in%3Atitle)

> As a developer, I want each service to create and update its own tables when it starts so that everyone's database matches without manual steps.

**What to build**

- Postgres in Compose with the account, scoring and matchdata schemas (created by the stub setup); each service connects only to its own schema.
- account-service: Flyway (Spring Boot runs it at startup) with SQL files in src/main/resources/db/migration (V1__....sql), history table in the account schema.
- scoring-service: Alembic, run with 'alembic upgrade head' before the gRPC server starts. Migrations use raw SQL (op.execute), no model autogeneration; SQLAlchemy is only Alembic's connection layer. History table in the scoring schema.
- match-data-service: golang-migrate as a library, with SQL files embedded in the binary (go:embed) and applied at startup. History table in the matchdata schema.
- Each service starts with an empty first migration so the setup is proven before real tables arrive.
- Change the startup rule, and write it down in AGENTS.md and CONTRIBUTING.md: a service may fail to start if Postgres is unreachable (Compose waits for Postgres and restart: unless-stopped retries), but once running it must never crash when Postgres drops; it reports DOWN in the health tree and recovers. Remove the no-fail-at-startup settings that are no longer needed (Hikari initialization-fail-timeout -1, open(wait=False), lazy pgx pool).
- CONTRIBUTING.md: how to add a migration, in the Java, Python and Go sections.

**Done when**

- make up applies each service's migrations automatically; restarting with a new migration file applies it.
- Each service's integration tests (Testcontainers) run its migrations on a fresh Postgres.
- Stopping Postgres while services run crashes nothing; starting it again recovers without restarts.

**Blocks:** [FF-105](#ff-105-create-users-on-their-first-sign-in), [FF-207](#ff-207-store-matches-and-sync-status), [FF-413](#ff-413-store-quiz-results)

**Notes:** Each service owns only its own schema and its own migration history. The tables themselves are added by the stories that use them (users in FF-105, Riot links in FF-110, matches in FF-207, quiz results in FF-413).

#### FF-003 Set up Auth0 for development

**Sprint 1** · Size **S** · **P1** · Owner: anyone · `auth` `infra` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-003%22+in%3Atitle)

> As a developer, I want a shared Auth0 development tenant so that everyone can sign in to the app locally.

**What to build**

- Create a free Auth0 tenant (e.g. friendlyfire-dev) with Google and email/password sign-in.
- Create an application for the frontend (callback and logout URLs on http://localhost:3000) and an API for the Gateway (an audience such as https://api.friendlyfire.dev).
- Add every Auth0 setting to .env.example with empty values, and share the real values in the team password manager.
- Give both project managers admin access to the tenant.
- Require email verification for email/password sign-up.
- Install the post-login Action from infra/auth0/post-login-action.js: it adds the email, email_verified, name and roles to access tokens for the Gateway. Create an "admin" role for the project managers (FF-602).

**Done when**

- Every developer can sign in to the dev tenant with Google.
- .env.example lists every Auth0 setting, and no secret is in Git.
- An unverified email/password account can't use the app until it verifies.
- After signing in, GET /api/me answers 200 (403 EMAIL_NOT_VERIFIED for a verified account means the Action isn't running).

**Blocks:** [FF-102](#ff-102-sign-in-on-the-frontend), [FF-103](#ff-103-check-sign-in-on-every-gateway-request)

#### FF-004 Collect test players for development

**Sprint 1** · Size **S** · **P1** · Owner: **project manager** 👤 · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-004%22+in%3Atitle)

> As a developer, I want real VALORANT players to test with so that development uses real match data.

**What to build**

- Ask 4–8 club members for consent to use their VALORANT matches in development, and record their consent.
- Collect each player's Riot ID (name#tag) and region, and look up their PUUID.
- Share the list in the password manager in the mock RSO's config format.

**Done when**

- At least 4 consenting players are in the shared config.
- Consent is recorded (a form response or message).

**Blocks:** [FF-204](#ff-204-save-real-henrikdev-responses-for-tests)

#### FF-005 Gateway API reference for the frontend

**Sprint 1** · Size **M** · **P1** · Owner: anyone · `gateway` `frontend` `docs` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-005%22+in%3Atitle)

> As a frontend developer, I want the exact shape of every API response and live room message so that I can build screens before the backend is finished.

**What to build**

- Add springdoc-openapi to the Gateway so /api/docs shows every REST endpoint with its request and response bodies, even while they still return 501.
- TypeScript types for every STOMP message: the room snapshot and events on /topic/room/{code}, errors on /user/queue/errors, and the bodies sent to /app/room/{code}/*.
- Put the types in frontend/src/lib/api-types.ts and the JSON field names in docs/realtime-messages.md (camelCase, matching the room contract).
- Generating the REST types from the OpenAPI docs (openapi-typescript, with a CI check) moved to [FF-008](#ff-008-generate-the-rest-types-from-the-gateways-openapi-docs); until then api-types.ts is kept in step by hand.

**Done when**

- /api/docs lists every endpoint from the Gateway controllers.
- The frontend compiles against the shared types.

**Blocks:** [FF-008](#ff-008-generate-the-rest-types-from-the-gateways-openapi-docs), [FF-513](#ff-513-fake-backend-for-building-screens)

#### FF-006 Consistent API errors and gRPC deadlines

**Sprint 1** · Size **S** · **P1** · Owner: anyone · `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-006%22+in%3Atitle)

> As a frontend developer, I want every error in the same format so that the app can show clear messages everywhere.

**What to build**

- One JSON error format for every Gateway response: {"error": {"code": "ROOM_FULL", "message": "..."}}.
- One place (a @ControllerAdvice plus a STOMP error handler) that maps gRPC status codes to HTTP codes: NOT_FOUND → 404, PERMISSION_DENIED → 403, INVALID_ARGUMENT → 400, ALREADY_EXISTS / FAILED_PRECONDITION / RESOURCE_EXHAUSTED → 409, UNAVAILABLE / DEADLINE_EXCEEDED → 503.
- A deadline on every gRPC call (default 3 seconds, set in GrpcClientsConfig), so a slow service can't hang a request.
- Never send stack traces or internal service names to browsers.
- Exception: starting a quiz (/app/room/{code}/start) waits for the whole quiz to be generated, so that call gets a longer deadline (e.g. 15 seconds).

**Done when**

- Each mapping has a test.
- A call to a service that never answers returns 503 within about 3 seconds.

#### FF-007 Document how FriendlyFire works

**Sprint 1** · Size **S** · **P2** · Owner: anyone · `docs` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-007%22+in%3Atitle)

> As a new team member, I want one page that follows a quiz through the system so that I know where each piece of work happens.

**What to build**

- docs/how-it-works.md with a diagram (Mermaid) of the services and who calls whom.
- Walk through one journey step by step: sign in → link Riot → sync → create and join a room → start → answer → reveal → podium, naming the endpoint, RPC and table at each step.
- Link it from README.md, CONTRIBUTING.md and AGENTS.md.

**Done when**

- A teammate who hasn't seen the code can say which service handles each step.

#### FF-008 Generate the REST types from the Gateway's OpenAPI docs

**Backlog** · Size **S** · **P3** · Owner: anyone · `gateway` `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-008%22+in%3Atitle)

> As a frontend developer, I want the REST types generated from the Gateway's OpenAPI docs so that the frontend can't drift from the API.

**What to build**

- Write the Gateway's OpenAPI document to a file at build time (springdoc's Maven plugin, or `/api/docs/openapi.json` from a Gateway started in CI).
- Generate the REST types from it with openapi-typescript into `frontend/src/lib/`, and use them in place of the hand-written REST types in `api-types.ts`. The STOMP message types stay hand-written (`docs/realtime-messages.md`).
- CI fails when the generated file is out of date.

**Done when**

- Changing a Gateway response body without regenerating the types fails CI.
- The frontend compiles against the generated types (`npm run typecheck`).

**Depends on:** [FF-005 Gateway API reference for the frontend](#ff-005-gateway-api-reference-for-the-frontend)

**Notes:** Split out of [FF-005](#ff-005-gateway-api-reference-for-the-frontend) on 13 Nov to keep it out of the feature freeze. Until then `frontend/src/lib/api-types.ts` is kept in step with `/api/docs` by hand.

[↑ Back to contents](#contents)

### F1 Accounts & Riot linking

**Goal:** Players can sign in, link their Riot account through Riot Sign-On (the mock until Riot approves us), and manage their account.

*10 stories · 38 dev hours.*

#### FF-102 Sign in on the frontend

**Sprint 1** · Size **M** · **P1** · Owner: anyone · `frontend` `auth` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-102%22+in%3Atitle)

> As a player, I want to sign in with Google or email so that the app knows who I am.

**What to build**

- Add the Auth0 Next.js SDK with Log in and Log out buttons, and protect pages that need sign-in.
- Get an access token for the Gateway and send it on every API call (Authorization: Bearer) and when connecting to STOMP.
- After sign-in, call GET /api/me (this creates the user on their first visit), then always go to the home page. No return URLs, so sign-in can't be used to send players to another site.

**Done when**

- Signing in and out works with Google and with email.
- Every API call carries the access token.
- Signing in always lands on the home page.

**Code locations** (`TODO(ff)` comments)

- [`page.tsx:1`](https://github.com/SaswatM-62/friendlyfire/blob/main/frontend/src/app/login/page.tsx#L1) (the login page) <sub>`frontend/src/app/login/page.tsx`</sub>

**Depends on:** [FF-003 Set up Auth0 for development](#ff-003-set-up-auth0-for-development)

**Blocks:** [FF-503](#ff-503-home-page), [FF-515](#ff-515-connect-home-and-profile-to-the-real-gateway)

#### FF-103 Check sign-in on every Gateway request

**Sprint 1** · Size **M** · **P1** · Owner: anyone · `gateway` `auth` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-103%22+in%3Atitle)

> As a player, I want my requests tied to my account so that nobody else can act as me.

**What to build**

- Make the Gateway a Spring Security resource server that checks Auth0 tokens (issuer, audience, expiry and signature).
- Keep /api/health public. Outside production (APP_ENV isn't prod), /api/health/deep and the status page also stay public; FF-602 makes them admin-only in production. Every other /api route needs a valid token (401 otherwise).
- Turn the Auth0 subject into our user_id by calling AccountService.EnsureUser, cached per subject for a few minutes.
- Implement GET /api/me: return the user and their Riot link (game name, tag line, region).
- Reject tokens whose email isn't verified with 403 and a "verify your email" message.

**Done when**

- GET /api/me without a token returns 401; with a valid token it returns the user.
- A token for the wrong audience is rejected (test).
- The first visit creates the user; later visits return the same user_id.
- Outside production, the status page and the e2e smoke test still work without signing in.

**Code locations** (`TODO(ff)` comments)

- [`MeController.java:25`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/web/MeController.java#L25) (GET /api/me) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/web/MeController.java`</sub>

**Depends on:** [FF-003 Set up Auth0 for development](#ff-003-set-up-auth0-for-development), [FF-105 Create users on their first sign-in](#ff-105-create-users-on-their-first-sign-in)

**Blocks:** [FF-104](#ff-104-check-sign-in-on-websocket-connections), [FF-106](#ff-106-change-your-display-name), [FF-109](#ff-109-start-linking-a-riot-account), [FF-303](#ff-303-create-and-join-rooms), [FF-515](#ff-515-connect-home-and-profile-to-the-real-gateway), [FF-602](#ff-602-admin-role-and-a-private-status-page), [FF-618](#ff-618-invite-only-live-site-until-riot-approves-us)

#### FF-104 Check sign-in on WebSocket connections

**Sprint 2** · Size **M** · **P1** · Owner: anyone · `gateway` `auth` `security` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-104%22+in%3Atitle)

> As a player, I want the live room connection tied to my account so that nobody can send answers as me.

**What to build**

- Check the Auth0 token sent in the STOMP CONNECT frame (a ChannelInterceptor) and refuse the connection without a valid one.
- Attach the user_id to the WebSocket session so handlers always read it from the session, never from message bodies.
- The token is checked on CONNECT only: a live connection stays open after the token expires (ADR-022).
- One live WebSocket per player, and the newest wins (ADR-017): a new connection replaces the old one, which is closed with an ALREADY_CONNECTED error. Replacing a connection isn't reported to the room as a drop.
- Outside production, a connection without a token is allowed but may only send to /app/ping and receive its pong on /user/queue/pong. Subscribing or sending to any room destination always needs sign-in. In production every connection needs a token.

**Done when**

- Connecting without a token fails; connecting with a valid token works.
- A handler reads the user from the session (test).
- A second tab takes over and the first is closed with ALREADY_CONNECTED (test).
- Outside production, a connection without a token can ping, but subscribing to /topic/room/{code} is refused (test).

**Depends on:** [FF-103 Check sign-in on every Gateway request](#ff-103-check-sign-in-on-every-gateway-request)

**Blocks:** [FF-304](#ff-304-forward-room-events-to-browsers), [FF-305](#ff-305-lock-down-room-channels), [FF-516](#ff-516-connect-the-room-screens-to-the-live-room)

#### FF-105 Create users on their first sign-in

**Sprint 1** · Size **M** · **P1** · Owner: anyone · `account` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-105%22+in%3Atitle)

> As a player, I want an account created automatically the first time I sign in so that I don't have to register separately.

**What to build**

- A Flyway migration (V2__create_users.sql) for the users table in the account schema: user_id (UUID), auth_subject (unique), email, display_name, created_at.
- UserRepository: find by user_id and by Auth0 subject, create, change display name, delete.
- EnsureUser: look up by auth_subject, or create the user with a new UUID and set created = true. (Starting a sync at sign-in comes in FF-112.)
- GetUser: return the user and their Riot link; NOT_FOUND if they don't exist.

**Done when**

- Calling EnsureUser twice with the same subject returns the same user_id.
- Integration tests run against a real Postgres (Testcontainers).

**Code locations** (`TODO(ff)` comments)

- [`AccountGrpcService.java:48`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java#L48) (EnsureUser) <sub>`services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java`</sub>
- [`AccountGrpcService.java:60`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java#L60) (GetUser) <sub>`services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java`</sub>
- [`UserRepository.java:7`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/account-service/src/main/java/com/friendlyfire/account/user/UserRepository.java#L7) <sub>`services/account-service/src/main/java/com/friendlyfire/account/user/UserRepository.java`</sub>

**Depends on:** [FF-002 Database setup and migrations in each service](#ff-002-database-setup-and-migrations-in-each-service)

**Blocks:** [FF-103](#ff-103-check-sign-in-on-every-gateway-request), [FF-106](#ff-106-change-your-display-name), [FF-109](#ff-109-start-linking-a-riot-account), [FF-515](#ff-515-connect-home-and-profile-to-the-real-gateway), [FF-519](#ff-519-save-your-look-and-use-it-in-rooms)

#### FF-106 Change your display name

**Sprint 1** · Size **S** · **P2** · Owner: anyone · `account` `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-106%22+in%3Atitle)

> As a player, I want to choose the name other players see so that my friends recognise me.

**What to build**

- UpdateDisplayName: trim the name; INVALID_ARGUMENT if it's empty or longer than 24 characters; NOT_FOUND if the user doesn't exist.
- PATCH /api/me with {"displayName": "..."}: 200 with the updated user, 400 with a message for an invalid name.

**Done when**

- A valid name is saved and returned.
- An empty name and a 25-character name both return 400 with a message.

**Code locations** (`TODO(ff)` comments)

- [`AccountGrpcService.java:70`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java#L70) (UpdateDisplayName) <sub>`services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java`</sub>
- [`MeController.java:35`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/web/MeController.java#L35) (PATCH /api/me) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/web/MeController.java`</sub>

**Depends on:** [FF-103 Check sign-in on every Gateway request](#ff-103-check-sign-in-on-every-gateway-request), [FF-105 Create users on their first sign-in](#ff-105-create-users-on-their-first-sign-in)

**Blocks:** [FF-515](#ff-515-connect-home-and-profile-to-the-real-gateway)

#### FF-109 Start linking a Riot account

**Sprint 2** · Size **M** · **P1** · Owner: anyone · `account` `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-109%22+in%3Atitle)

> As a player, I want to start linking my Riot account so that my matches can be used in quizzes.

**What to build**

- RsoClient interface with MockRsoClient (calls MOCK_RSO_URL); configuration picks the mock or the real client.
- LinkStateStore: a random one-time state per user, valid for 10 minutes and usable once, using an injected Clock.
- StartRiotLink: create the state and build the authorize URL with it and the redirect_uri.
- POST /api/link/riot/start: return {"authorizeUrl": "..."} using /api/link/riot/callback as the redirect_uri.

**Done when**

- Two calls produce two different states, and an expired state is rejected (test with a fake clock).
- The browser lands on the mock's player picker.

**Code locations** (`TODO(ff)` comments)

- [`AccountGrpcService.java:79`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java#L79) (StartRiotLink) <sub>`services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java`</sub>
- [`LinkStateStore.java:7`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/account-service/src/main/java/com/friendlyfire/account/riotlink/LinkStateStore.java#L7) <sub>`services/account-service/src/main/java/com/friendlyfire/account/riotlink/LinkStateStore.java`</sub>
- [`RsoClient.java:4`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/account-service/src/main/java/com/friendlyfire/account/rso/RsoClient.java#L4) <sub>`services/account-service/src/main/java/com/friendlyfire/account/rso/RsoClient.java`</sub>
- [`MockRsoClient.java:4`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/account-service/src/main/java/com/friendlyfire/account/rso/MockRsoClient.java#L4) <sub>`services/account-service/src/main/java/com/friendlyfire/account/rso/MockRsoClient.java`</sub>
- [`RiotLinkController.java:28`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/web/RiotLinkController.java#L28) (POST /api/link/riot/start) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/web/RiotLinkController.java`</sub>

**Depends on:** [FF-103 Check sign-in on every Gateway request](#ff-103-check-sign-in-on-every-gateway-request), [FF-105 Create users on their first sign-in](#ff-105-create-users-on-their-first-sign-in), [FF-001 Mock Riot Sign-On API](#ff-001-mock-riot-sign-on-api)

**Blocks:** [FF-110](#ff-110-finish-linking-a-riot-account), [FF-515](#ff-515-connect-home-and-profile-to-the-real-gateway)

#### FF-110 Finish linking a Riot account

**Sprint 2** · Size **M** · **P1** · Owner: anyone · `account` `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-110%22+in%3Atitle)

> As a player, I want my Riot account linked after I approve it so that the app can fetch my matches.

**What to build**

- A Flyway migration for the riot_links table: user_id, puuid (unique), game_name, tag_line, region, linked_at.
- CompleteRiotLink: check the state (exists, not expired, belongs to this user) and use it up; swap the code for a token; look up the PUUID and Riot ID; save the link; start a sync (MatchDataService.SyncPlayer); throw the token away.
- Errors: INVALID_ARGUMENT for a bad state, ALREADY_EXISTS if the Riot account belongs to someone else, UNAVAILABLE if sign-on can't be reached.
- GET /api/link/riot/callback: call CompleteRiotLink, then redirect to the frontend (/profile?linked=1 or /profile?error=...). If Riot sends error=access_denied, redirect without calling Account.

**Done when**

- Linking ends on the profile page with the Riot ID shown and a sync started.
- Linking a Riot account that another user already linked shows "already linked".
- No Gateway response ever contains a PUUID (test).

**Code locations** (`TODO(ff)` comments)

- [`AccountGrpcService.java:91`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java#L91) (CompleteRiotLink) <sub>`services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java`</sub>
- [`RiotLinkRepository.java:7`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/account-service/src/main/java/com/friendlyfire/account/riotlink/RiotLinkRepository.java#L7) <sub>`services/account-service/src/main/java/com/friendlyfire/account/riotlink/RiotLinkRepository.java`</sub>
- [`RiotLinkController.java:38`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/web/RiotLinkController.java#L38) (GET /api/link/riot/callback) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/web/RiotLinkController.java`</sub>

**Depends on:** [FF-109 Start linking a Riot account](#ff-109-start-linking-a-riot-account), [FF-202 Update contracts for 24-hour freshness and sync status in Account](#ff-202-update-contracts-for-24-hour-freshness-and-sync-status-in-account)

**Blocks:** [FF-111](#ff-111-unlink-riot-and-delete-your-account), [FF-112](#ff-112-check-match-data-freshness-at-sign-in), [FF-515](#ff-515-connect-home-and-profile-to-the-real-gateway), [FF-601](#ff-601-security-basics)

#### FF-111 Unlink Riot and delete your account

**Sprint 3** · Size **M** · **P2** · Owner: anyone · `account` `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-111%22+in%3Atitle)

> As a player, I want to unlink my Riot account or delete my account so that my data is removed when I leave.

**What to build**

- UnlinkRiot: delete the link, then MatchDataService.DeletePlayerData.
- DeleteAccount: DeletePlayerData, then delete the link and the user.
- DELETE /api/link/riot and DELETE /api/me: 204 when done. DELETE /api/me also closes the player's live WebSocket with ACCOUNT_DELETED (another tab or device), because tokens are only checked when a socket connects (ADR-022).

**Done when**

- After unlinking, the sync status is NOT_LINKED and no match rows remain for that player (integration test).
- After deleting, signing in again creates a brand-new user.

**Code locations** (`TODO(ff)` comments)

- [`AccountGrpcService.java:104`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java#L104) (UnlinkRiot) <sub>`services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java`</sub>
- [`AccountGrpcService.java:113`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java#L113) (DeleteAccount) <sub>`services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java`</sub>
- [`RiotLinkController.java:49`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/web/RiotLinkController.java#L49) (DELETE /api/link/riot) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/web/RiotLinkController.java`</sub>
- [`MeController.java:44`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/web/MeController.java#L44) (DELETE /api/me) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/web/MeController.java`</sub>

**Depends on:** [FF-110 Finish linking a Riot account](#ff-110-finish-linking-a-riot-account), [FF-209 Serve match data over gRPC](#ff-209-serve-match-data-over-grpc), [FF-202 Update contracts for 24-hour freshness and sync status in Account](#ff-202-update-contracts-for-24-hour-freshness-and-sync-status-in-account)

**Blocks:** [FF-515](#ff-515-connect-home-and-profile-to-the-real-gateway)

**Notes:** The Gateway's endpoints are done in the Gateway PR. Taking the player out of any room first (`RoomService.RemovePlayer`, ADR-027) is a `TODO(ff)` in `MeController.deleteAccount()`: the RPC comes with [FF-202](#ff-202-update-contracts-for-24-hour-freshness-and-sync-status-in-account).

#### FF-112 Check match data freshness at sign-in

**Sprint 2** · Size **M** · **P1** · Owner: anyone · `account` `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-112%22+in%3Atitle)

> As a player, I want my match data refreshed automatically when it's more than a day old so that questions are about my recent games.

**What to build**

- Implement the new Account RPC from FF-202 that returns each player's data status: SYNCED (under 24 hours old), SYNCING (with an estimated time), NOT_SYNCED, NOT_LINKED or FAILED. Account asks Match Data and applies the 24-hour rule using an injected Clock.
- EnsureUser (every sign-in and app load): if the player is linked and their data isn't SYNCED, start a sync. Never fail sign-in if Match Data is down.
- GET /api/link/riot/status calls Account (not Match Data) and returns the status and estimated time.

**Done when**

- Data 25 hours old shows NOT_SYNCED, and the next sign-in starts a sync (test with a fake clock).
- While syncing, the status includes an estimated time.

**Code locations** (`TODO(ff)` comments)

- [`AccountGrpcService.java:48`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java#L48) (EnsureUser) <sub>`services/account-service/src/main/java/com/friendlyfire/account/grpc/AccountGrpcService.java`</sub>
- [`RiotLinkController.java:57`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/web/RiotLinkController.java#L57) (GET /api/link/riot/status) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/web/RiotLinkController.java`</sub>

**Depends on:** [FF-202 Update contracts for 24-hour freshness and sync status in Account](#ff-202-update-contracts-for-24-hour-freshness-and-sync-status-in-account), [FF-209 Serve match data over gRPC](#ff-209-serve-match-data-over-grpc), [FF-110 Finish linking a Riot account](#ff-110-finish-linking-a-riot-account)

**Blocks:** [FF-307](#ff-307-show-whos-ready-to-play), [FF-515](#ff-515-connect-home-and-profile-to-the-real-gateway)

**Notes:** The Gateway's `GET /api/link/riot/status` answers 501 until Account's sync-status RPC exists (a `TODO(ff)` in `RiotLinkController.status()`). The Gateway no longer has a Match Data client (ADR-010).

#### FF-614 Real Riot Sign-On client

**Backlog** · Size **M** · **P2** · Owner: anyone · `account` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-614%22+in%3Atitle)

> As a player, I want to link my account through Riot's real sign-on so that linking is official and secure.

**What to build**

- RiotRsoClient with the client ID and secret from environment variables, never from the repo; UNAVAILABLE when sign-on can't be reached.
- Switch configuration from the mock to Riot.

**Done when**

- Linking works with a real Riot account in production.

**Code locations** (`TODO(ff)` comments)

- [`RiotRsoClient.java:4`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/account-service/src/main/java/com/friendlyfire/account/rso/RiotRsoClient.java#L4) <sub>`services/account-service/src/main/java/com/friendlyfire/account/rso/RiotRsoClient.java`</sub>

**Depends on:** [FF-613 Apply for Riot's production API key](#ff-613-apply-for-riots-production-api-key)

[↑ Back to contents](#contents)

### F2 Match data

**Goal:** Each linked player's last 30 days of matches are fetched, stored and kept fresh (under 24 hours old), within HenrikDev's rate limit.

*10 stories · 50 dev hours.*

#### FF-202 Update contracts for 24-hour freshness and sync status in Account

**Sprint 1** · Size **L** · **P1** · Owner: anyone · `contract` `account` `match-data` `room` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-202%22+in%3Atitle)

> As a developer, I want the contracts to describe how fresh data and sync status work so that every service builds the same behaviour.

**What to build**

- match_data_service.proto: a sync fetches every match from the last 30 days and replaces the player's old data completely; old data stays until the new fetch succeeds. Add an estimated time remaining (and queue position) to PlayerSyncStatus.
- account_service.proto: add an RPC returning each player's data status (SYNCED under 24 hours, SYNCING with an estimated time, NOT_SYNCED, NOT_LINKED, FAILED); EnsureUser's comment says it starts a sync when data isn't fresh.
- room_service.proto: Player gets the data status and estimated time (replacing match_data_ready). Room calls Account instead of Match Data: update the who-calls-whom table, Compose dependencies, gRPC clients and health checks.
- Run make proto and update the who-calls-whom tables in README.md and AGENTS.md (and CONTRIBUTING.md where it names callers).
- match_data_service.proto: PlayerMatchStats gains comparison numbers that Match Data works out from everyone in the match (e.g. scoreboard position in the match, position on the team, whether the player topped a stat). Other players' identities and raw rows never leave Match Data.
- match_data_service.proto: only Competitive and Unrated matches are synced.
- quiz_service.proto: GenerateQuiz takes a list of question keys to avoid, so play again doesn't repeat the last quiz's questions.
- match_data_service.proto: change "It only ever holds data for players who linked their account (opted in)" to say that Match Data stores the stats of everyone in a linked player's matches (for comparisons), but only ever shows or generates data about players who linked their account.
- room_service.proto: Player and JoinRoomRequest carry the player's Riot tag line, so the room can tell two players with the same display name apart (used by FF-303).
- room_service.proto: rename the vote's WAIT option to PAUSE (`VOTE_OPTION_PAUSE`, `Vote.pause_votes`) for ADR-026. Until then the Gateway maps the frontend's "PAUSE" vote to `VOTE_OPTION_WAIT` and sends `wait_votes` as `pauseVotes`.
- account_service.proto: fix the `redirect_uri` example. Riot sends the browser to the frontend's `/link/riot/callback` page, which finishes the link through the Gateway (ADR-007), not to `/api/link/riot/callback`.

**Done when**

- buf lint passes; both project managers approve the PR.
- The health tree shows room-service → account-service.
- The status page shows every check passing with the new tree.

**Blocks:** [FF-110](#ff-110-finish-linking-a-riot-account), [FF-111](#ff-111-unlink-riot-and-delete-your-account), [FF-112](#ff-112-check-match-data-freshness-at-sign-in), [FF-209](#ff-209-serve-match-data-over-grpc), [FF-303](#ff-303-create-and-join-rooms)

**Notes:** buf breaking will flag the removed field. That's acceptable before the first release: the PR description says so, and a project manager adds the breaking-change label so CI skips buf breaking for this PR.

#### FF-203 Write the stats catalogue

**Sprint 1** · Size **S** · **P1** · Owner: anyone · `match-data` `quiz-engine` `docs` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-203%22+in%3Atitle)

> As a question writer, I want a list of every stat we store so that I know what questions are possible.

**What to build**

- From the saved HenrikDev responses, list every stat stored per player per match: labels (agent, map, mode, ...) and numbers (kills, headshots, damage dealt, combat score, first bloods, plants, defuses, rounds won, ...).
- Give each stat its exact key name, meaning and source field in the HenrikDev JSON.
- Save it as docs/stats-catalogue.md and link it from the question bank doc.
- Mark which stats are comparisons against the whole match or team (scoreboard position, team position, topped a stat).
- Only Competitive and Unrated matches are in scope for now.

**Done when**

- The catalogue is merged with at least 20 numeric stats.
- Question writers use these key names in the Google Doc.

**Depends on:** [FF-204 Save real HenrikDev responses for tests](#ff-204-save-real-henrikdev-responses-for-tests)

**Blocks:** [FF-206](#ff-206-fetch-matches-from-henrikdev), [FF-401](#ff-401-set-up-the-question-bank-google-doc)

#### FF-204 Save real HenrikDev responses for tests

**Sprint 1** · Size **S** · **P1** · Owner: anyone · `match-data` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-204%22+in%3Atitle)

> As a developer, I want saved HenrikDev responses so that tests never call the real API or use up the rate limit.

**What to build**

- Fetch matches for 2–3 test players with the team's HenrikDev key (shared in the Discord server; never commit it) and save the responses under services/match-data-service/internal/source/testdata/henrikdev/.
- Also save an error response (429, rate limited).
- Note in that folder's README.md (already there) how they were captured; make sure no API key is in them.

**Done when**

- The fixtures are committed.
- FF-206 enables the skipped HenrikDev test using them.

**Code locations** (`TODO(ff)` comments)

- [`henrikdev_test.go:13`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/match-data-service/internal/source/henrikdev_test.go#L13) (enable when fixtures exist) <sub>`services/match-data-service/internal/source/henrikdev_test.go`</sub>

**Depends on:** [FF-004 Collect test players for development](#ff-004-collect-test-players-for-development)

**Blocks:** [FF-203](#ff-203-write-the-stats-catalogue), [FF-206](#ff-206-fetch-matches-from-henrikdev)

#### FF-205 Stay within HenrikDev's rate limit

**Sprint 1** · Size **M** · **P1** · Owner: anyone · `match-data` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-205%22+in%3Atitle)

> As a player, I want syncs to wait their turn instead of failing so that my data arrives even when others are syncing too.

**What to build**

- A limiter allowing 30 requests per minute, shared by every sync; callers wait (respecting the context) instead of failing.
- A way to ask how long N more requests will take, used for the estimated time.
- On a 429 with Retry-After, pause every caller until then.
- Take a clock in the constructor so tests don't sleep.

**Done when**

- With a fake clock, the 31st request in a minute waits, and the estimate is correct (tests).
- No test sleeps for real.

**Code locations** (`TODO(ff)` comments)

- [`ratelimit.go:4`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/match-data-service/internal/ratelimit/ratelimit.go#L4) <sub>`services/match-data-service/internal/ratelimit/ratelimit.go`</sub>

**Blocks:** [FF-206](#ff-206-fetch-matches-from-henrikdev), [FF-208](#ff-208-run-syncs-in-the-background-with-an-estimated-time)

#### FF-206 Fetch matches from HenrikDev

**Sprint 1** · Size **L** · **P1** · Owner: anyone · `match-data` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-206%22+in%3Atitle)

> As a player, I want my last 30 days of matches fetched so that questions can be made from them.

**What to build**

- MatchSource interface: list a player's Competitive and Unrated matches from the last 30 days, page by page.
- HenrikDevSource: API key from HENRIKDEV_API_KEY (never logged or returned); base URL and http.Client injected through the constructor.
- Map each match to game-neutral stats using the stats catalogue (kills, deaths, assists, won, labels and numbers).
- Every request goes through the rate limiter, and the source reports how many requests a sync used.
- Fetch only Competitive and Unrated matches (HenrikDev's mode filter), which also means fewer requests under the rate limit.

**Done when**

- httptest tests against the saved fixtures pass, including the 429 case.
- The API key never appears in logs (test).

**Code locations** (`TODO(ff)` comments)

- [`source.go:7`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/match-data-service/internal/source/source.go#L7) (MatchSource) <sub>`services/match-data-service/internal/source/source.go`</sub>
- [`source.go:17`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/match-data-service/internal/source/source.go#L17) (HenrikDevSource) <sub>`services/match-data-service/internal/source/source.go`</sub>
- [`henrikdev_test.go:13`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/match-data-service/internal/source/henrikdev_test.go#L13) <sub>`services/match-data-service/internal/source/henrikdev_test.go`</sub>

**Depends on:** [FF-203 Write the stats catalogue](#ff-203-write-the-stats-catalogue), [FF-204 Save real HenrikDev responses for tests](#ff-204-save-real-henrikdev-responses-for-tests), [FF-205 Stay within HenrikDev's rate limit](#ff-205-stay-within-henrikdevs-rate-limit)

**Blocks:** [FF-208](#ff-208-run-syncs-in-the-background-with-an-estimated-time), [FF-210](#ff-210-offline-match-data-from-saved-responses)

#### FF-207 Store matches and sync status

**Sprint 1** · Size **M** · **P1** · Owner: anyone · `match-data` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-207%22+in%3Atitle)

> As a developer, I want matches stored so that quizzes can use them without calling HenrikDev again.

**What to build**

- golang-migrate SQL files (embedded in the binary) for the matchdata schema: matches, per-player stats, and each player's sync status (status, last_synced_at, error).
- MatchStore: replace all of a player's data in one transaction; query stats for several players since a time, newest first, capped per player; delete everything for a player.
- A match several linked players played together is stored once, with one stats row per player.
- Store every player's stats in each match (all 10) so that comparisons are possible, but other players' names, Riot IDs and PUUIDs are never returned by any RPC; queries return only the requested players plus comparison numbers.
- Follow FF-202's contract wording: the stats of everyone in the match are stored for comparisons, but only linked players' data is ever returned or used for questions.

**Done when**

- If a replace fails halfway, the old data is untouched (integration test).
- A shared match is stored once (integration test).
- No RPC response contains a player outside the request (test).

**Code locations** (`TODO(ff)` comments)

- [`store.go:6`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/match-data-service/internal/store/store.go#L6) <sub>`services/match-data-service/internal/store/store.go`</sub>

**Depends on:** [FF-002 Database setup and migrations in each service](#ff-002-database-setup-and-migrations-in-each-service)

**Blocks:** [FF-208](#ff-208-run-syncs-in-the-background-with-an-estimated-time)

#### FF-208 Run syncs in the background with an estimated time

**Sprint 2** · Size **L** · **P1** · Owner: anyone · `match-data` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-208%22+in%3Atitle)

> As a player, I want to see how long my sync will take so that I know when I can play.

**What to build**

- A queue of sync jobs: one sync at a time per player; starting a sync while one is running does nothing.
- Fetch every match from the last 30 days, then replace the old data in one step. On failure keep the old data and record FAILED with a short, safe message.
- Estimated time: queue position plus expected requests (the average of past syncs), using the rate limiter's estimate.
- Shut down cleanly; tests check for leaked goroutines with goleak.

**Done when**

- With two players queued, the second shows a longer estimate (test).
- A failed sync keeps the old data (test).
- No goroutines leak (goleak).

**Code locations** (`TODO(ff)` comments)

- [`sync.go:7`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/match-data-service/internal/sync/sync.go#L7) <sub>`services/match-data-service/internal/sync/sync.go`</sub>

**Depends on:** [FF-205 Stay within HenrikDev's rate limit](#ff-205-stay-within-henrikdevs-rate-limit), [FF-206 Fetch matches from HenrikDev](#ff-206-fetch-matches-from-henrikdev), [FF-207 Store matches and sync status](#ff-207-store-matches-and-sync-status)

**Blocks:** [FF-209](#ff-209-serve-match-data-over-grpc)

#### FF-209 Serve match data over gRPC

**Sprint 2** · Size **M** · **P1** · Owner: anyone · `match-data` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-209%22+in%3Atitle)

> As a developer, I want Match Data's RPCs working so that Account and the Quiz Engine can use stored matches.

**What to build**

- SyncPlayer: start a background sync and return the current status at once.
- GetSyncStatus: status, matches stored, last synced time, estimated time remaining, and a safe error message.
- GetPlayerMatchStats: stats since a time, newest first, at most N per player (0 means 50).
- DeletePlayerData: stop a running sync for the player first, then delete everything.
- GetPlayerMatchStats includes the comparison numbers from FF-202 for each returned row.

**Done when**

- Each RPC has a bufconn test.
- A grpcurl round trip works against the running service.

**Code locations** (`TODO(ff)` comments)

- [`server.go:29`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/match-data-service/internal/matchdata/server.go#L29) (SyncPlayer) <sub>`services/match-data-service/internal/matchdata/server.go`</sub>
- [`server.go:42`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/match-data-service/internal/matchdata/server.go#L42) (GetSyncStatus) <sub>`services/match-data-service/internal/matchdata/server.go`</sub>
- [`server.go:55`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/match-data-service/internal/matchdata/server.go#L55) (GetPlayerMatchStats) <sub>`services/match-data-service/internal/matchdata/server.go`</sub>
- [`server.go:69`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/match-data-service/internal/matchdata/server.go#L69) (DeletePlayerData) <sub>`services/match-data-service/internal/matchdata/server.go`</sub>

**Depends on:** [FF-202 Update contracts for 24-hour freshness and sync status in Account](#ff-202-update-contracts-for-24-hour-freshness-and-sync-status-in-account), [FF-208 Run syncs in the background with an estimated time](#ff-208-run-syncs-in-the-background-with-an-estimated-time)

**Blocks:** [FF-111](#ff-111-unlink-riot-and-delete-your-account), [FF-112](#ff-112-check-match-data-freshness-at-sign-in), [FF-403](#ff-403-generate-a-whole-quiz-in-one-call)

#### FF-210 Offline match data from saved responses

**Sprint 1** · Size **S** · **P2** · Owner: anyone · `match-data` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-210%22+in%3Atitle)

> As a developer, I want an offline mode using saved responses so that I can test quizzes without waiting on HenrikDev's rate limit.

**What to build**

- MATCH_SOURCE=fixtures makes Match Data read the saved responses instead of calling HenrikDev (no rate limit).
- The end-to-end tests use this mode; local development defaults to HenrikDev.

**Done when**

- In fixtures mode, linking a test player syncs within seconds.
- The e2e workflow sets MATCH_SOURCE=fixtures.

**Depends on:** [FF-206 Fetch matches from HenrikDev](#ff-206-fetch-matches-from-henrikdev)

**Blocks:** [FF-314](#ff-314-practice-bots-for-development), [FF-603](#ff-603-end-to-end-test-of-a-full-quiz)

#### FF-615 Match data from Riot's API

**Backlog** · Size **L** · **P2** · Owner: anyone · `match-data` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-615%22+in%3Atitle)

> As a player, I want my matches fetched from Riot directly so that data is official and faster.

**What to build**

- RiotSource implementing MatchSource: the match list, then each match, within Riot's rate limits.
- Switch configuration from HenrikDev to Riot.

**Done when**

- Syncs work with the production key.

**Depends on:** [FF-613 Apply for Riot's production API key](#ff-613-apply-for-riots-production-api-key)

[↑ Back to contents](#contents)

### F3 Rooms & lobby

**Goal:** Players can create and join rooms with a code, see each other live, see who is ready, and recover from dropped connections.

*13 stories · 54 dev hours.*

#### FF-301 Room state and room codes

**Sprint 1** · Size **M** · **P1** · Owner: anyone · `room` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-301%22+in%3Atitle)

> As a developer, I want a safe in-memory model of a room so that every room action has one place to change state.

**What to build**

- Room: code, host, phase, settings (5–20 questions, 10–45 seconds), players in join order (2–8), quiz id, round number, scores, active vote. The current question WITH its answer stays here, server-side only.
- Room builds the RoomSnapshot browsers see, never including the answer before the reveal.
- RoomRepository + InMemoryRoomRepository: a ConcurrentHashMap by code; changes to one room must not race (lock per room); remove a room when it closes.
- RoomCodeGenerator: 6 characters without look-alikes (0/O, 1/I/L, 5/S, 2/Z); retry if taken; random source injected for tests.

**Done when**

- A snapshot never contains the answer before the reveal (test).
- Concurrent joins never exceed 8 players (test).
- Generated codes use only the allowed characters (test).

**Code locations** (`TODO(ff)` comments)

- [`Room.java:4`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/room/Room.java#L4) <sub>`services/room-service/src/main/java/com/friendlyfire/room/room/Room.java`</sub>
- [`RoomRepository.java:5`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/room/RoomRepository.java#L5) <sub>`services/room-service/src/main/java/com/friendlyfire/room/room/RoomRepository.java`</sub>
- [`InMemoryRoomRepository.java:7`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/room/InMemoryRoomRepository.java#L7) <sub>`services/room-service/src/main/java/com/friendlyfire/room/room/InMemoryRoomRepository.java`</sub>
- [`RoomCodeGenerator.java:7`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/room/RoomCodeGenerator.java#L7) <sub>`services/room-service/src/main/java/com/friendlyfire/room/room/RoomCodeGenerator.java`</sub>

**Blocks:** [FF-302](#ff-302-stream-live-room-events), [FF-303](#ff-303-create-and-join-rooms), [FF-417](#ff-417-run-the-quiz-from-countdown-to-final-standings)

#### FF-302 Stream live room events

**Sprint 2** · Size **M** · **P1** · Owner: anyone · `room` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-302%22+in%3Atitle)

> As a player, I want everything that happens in my room sent to me live so that my screen is always up to date.

**What to build**

- RoomEventPublisher: keep the open streams per room and send every RoomEvent (with a full snapshot) to each, in order.
- StreamRoomEvents: a new stream gets a SNAPSHOT first; ROOM_CLOSED ends every stream.
- GetRoomSnapshot: the current state; PERMISSION_DENIED if the caller isn't in the room.

**Done when**

- A subscriber gets SNAPSHOT first, then events in order (test).
- Closing a room ends its streams (test).

**Code locations** (`TODO(ff)` comments)

- [`RoomEventPublisher.java:7`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/room/RoomEventPublisher.java#L7) <sub>`services/room-service/src/main/java/com/friendlyfire/room/room/RoomEventPublisher.java`</sub>
- [`RoomGrpcService.java:178`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java#L178) (GetRoomSnapshot) <sub>`services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java`</sub>
- [`RoomGrpcService.java:188`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java#L188) (StreamRoomEvents) <sub>`services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java`</sub>

**Depends on:** [FF-301 Room state and room codes](#ff-301-room-state-and-room-codes)

**Blocks:** [FF-303](#ff-303-create-and-join-rooms), [FF-304](#ff-304-forward-room-events-to-browsers), [FF-311](#ff-311-close-abandoned-rooms), [FF-315](#ff-315-room-chat-that-lasts-as-long-as-the-room), [FF-417](#ff-417-run-the-quiz-from-countdown-to-final-standings)

#### FF-303 Create and join rooms

**Sprint 2** · Size **M** · **P1** · Owner: anyone · `room` `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-303%22+in%3Atitle)

> As a player, I want to create a room or join one with a code so that I can play with my friends.

**What to build**

- CreateRoom: new code, LOBBY phase, default settings (10 questions, 20 seconds), the caller as host.
- JoinRoom: a returning player (refresh, dropped connection) keeps their place; RESOURCE_EXHAUSTED at 8 players; FAILED_PRECONDITION if the quiz started and they weren't in it; publish PLAYER_JOINED or PLAYER_RECONNECTED.
- A player can be in one room at a time: joining another room makes them leave the first one (the usual host hand-over applies).
- Gateway: POST /api/rooms (201), POST /api/rooms/{code}/join (200) and GET /api/rooms/{code}, mapping errors to 404, 409 and 403.
- If two players in a room have the same display name, show a short suffix from their Riot tag so the answer buttons are clear (e.g. "Sam (NA1)"). The Gateway passes the tag line from the player's Riot link in JoinRoom (field added by FF-202).

**Done when**

- Two signed-in users can create and join the same room.
- A 9th player gets 409.
- Refreshing keeps a player in the same position.
- Joining a second room removes the player from the first (test).

**Code locations** (`TODO(ff)` comments)

- [`RoomGrpcService.java:65`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java#L65) (CreateRoom) <sub>`services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java`</sub>
- [`RoomGrpcService.java:76`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java#L76) (JoinRoom) <sub>`services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java`</sub>
- [`RoomController.java:25`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/web/RoomController.java#L25) (POST /api/rooms) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/web/RoomController.java`</sub>
- [`RoomController.java:33`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/web/RoomController.java#L33) (POST /api/rooms/{code}/join) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/web/RoomController.java`</sub>
- [`RoomController.java:43`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/web/RoomController.java#L43) (GET /api/rooms/{code}) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/web/RoomController.java`</sub>

**Depends on:** [FF-301 Room state and room codes](#ff-301-room-state-and-room-codes), [FF-302 Stream live room events](#ff-302-stream-live-room-events), [FF-103 Check sign-in on every Gateway request](#ff-103-check-sign-in-on-every-gateway-request), [FF-202 Update contracts for 24-hour freshness and sync status in Account](#ff-202-update-contracts-for-24-hour-freshness-and-sync-status-in-account)

**Blocks:** [FF-305](#ff-305-lock-down-room-channels), [FF-306](#ff-306-leave-kick-and-change-settings), [FF-307](#ff-307-show-whos-ready-to-play), [FF-314](#ff-314-practice-bots-for-development), [FF-315](#ff-315-room-chat-that-lasts-as-long-as-the-room), [FF-416](#ff-416-start-a-quiz), [FF-515](#ff-515-connect-home-and-profile-to-the-real-gateway), [FF-519](#ff-519-save-your-look-and-use-it-in-rooms), [FF-601](#ff-601-security-basics)

**Notes:** Players show as not ready until FF-307 adds the data status. The Gateway's room endpoints are done in the Gateway PR. Passing the player's Riot tag line to `JoinRoom` is a `TODO(ff)` in `RoomController.join()`: the field comes with [FF-202](#ff-202-update-contracts-for-24-hour-freshness-and-sync-status-in-account).

#### FF-304 Forward room events to browsers

**Sprint 2** · Size **M** · **P1** · Owner: anyone · `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-304%22+in%3Atitle)

> As a player, I want to see other players join and leave instantly so that the lobby feels alive.

**What to build**

- RoomEventRelay: open one StreamRoomEvents per room that has players connected to this Gateway.
- Send every event to /topic/room/{code} as JSON (camelCase).
- Stop after ROOM_CLOSED; reopen the stream if room-service restarts.

**Done when**

- Two browsers in one room see each other join live.
- After room-service restarts, the relay reconnects (test with a fake stream).

**Code locations** (`TODO(ff)` comments)

- [`RoomEventRelay.java:7`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomEventRelay.java#L7) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomEventRelay.java`</sub>

**Depends on:** [FF-302 Stream live room events](#ff-302-stream-live-room-events), [FF-104 Check sign-in on WebSocket connections](#ff-104-check-sign-in-on-websocket-connections)

**Blocks:** [FF-306](#ff-306-leave-kick-and-change-settings), [FF-308](#ff-308-handle-dropped-connections-on-the-server), [FF-310](#ff-310-network-bar-and-everyones-connection-quality), [FF-315](#ff-315-room-chat-that-lasts-as-long-as-the-room), [FF-516](#ff-516-connect-the-room-screens-to-the-live-room)

#### FF-305 Lock down room channels

**Sprint 2** · Size **M** · **P2** · Owner: anyone · `gateway` `security` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-305%22+in%3Atitle)

> As a player, I want only the people in my room to see and act in it so that strangers can't listen in or cheat.

**What to build**

- Allow SUBSCRIBE to /topic/room/{code} only for players in that room (ask Room).
- Allow SEND to /app/room/{code}/* only for players in that room.
- Send errors to the player on /user/queue/errors.
- The user_id always comes from the session, never from the message body.

**Done when**

- A non-member's subscription is rejected (test).
- A userId in a message body is ignored (test).

**Depends on:** [FF-104 Check sign-in on WebSocket connections](#ff-104-check-sign-in-on-websocket-connections), [FF-303 Create and join rooms](#ff-303-create-and-join-rooms)

#### FF-306 Leave, kick and change settings

**Sprint 2** · Size **M** · **P2** · Owner: anyone · `room` `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-306%22+in%3Atitle)

> As a host, I want to change the settings and remove players so that I can set up the room the way we want.

**What to build**

- LeaveRoom: if the host leaves, the next player to have joined becomes host (HOST_CHANGED); the room closes when the last player leaves (ROOM_CLOSED).
- KickPlayer: host only, lobby only; publish PLAYER_KICKED.
- UpdateSettings: host only, lobby only; 5–20 questions and 10–45 seconds (INVALID_ARGUMENT otherwise); publish SETTINGS_CHANGED.
- STOMP handlers /app/room/{code}/leave, /kick and /settings; errors to /user/queue/errors.

**Done when**

- When the host leaves, the next player becomes host (test).
- A non-host's kick is rejected (test).
- 46 seconds per question is rejected (test).

**Code locations** (`TODO(ff)` comments)

- [`RoomGrpcService.java:87`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java#L87) (LeaveRoom) <sub>`services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java`</sub>
- [`RoomGrpcService.java:97`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java#L97) (KickPlayer) <sub>`services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java`</sub>
- [`RoomGrpcService.java:107`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java#L107) (UpdateSettings) <sub>`services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java`</sub>
- [`RoomSocketController.java:23`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomSocketController.java#L23) (/leave) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomSocketController.java`</sub>
- [`RoomSocketController.java:31`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomSocketController.java#L31) (/kick) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomSocketController.java`</sub>
- [`RoomSocketController.java:38`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomSocketController.java#L38) (/settings) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomSocketController.java`</sub>

**Depends on:** [FF-303 Create and join rooms](#ff-303-create-and-join-rooms), [FF-304 Forward room events to browsers](#ff-304-forward-room-events-to-browsers)

**Blocks:** [FF-516](#ff-516-connect-the-room-screens-to-the-live-room)

#### FF-307 Show who's ready to play

**Sprint 3** · Size **M** · **P1** · Owner: anyone · `room` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-307%22+in%3Atitle)

> As a host, I want to see whose match data is still syncing, and how long it will take, so that I know when we can start.

**What to build**

- Room asks Account for each player's data status when they join and every few seconds while in the lobby.
- Publish PLAYER_DATA_READY when a player becomes SYNCED; snapshots carry each player's status and estimated time.
- Players whose data isn't SYNCED are blocked: StartQuiz fails with a message naming who is still syncing.
- A SYNCED player with no Competitive or Unrated matches in the last 30 days gets a "no recent matches" tag; they can still play but won't be the answer to any question.

**Done when**

- A player with day-old data shows "waiting for data to sync · ~2 min" and the estimate counts down.
- The host can't start until every player is SYNCED (test).

**Depends on:** [FF-112 Check match data freshness at sign-in](#ff-112-check-match-data-freshness-at-sign-in), [FF-303 Create and join rooms](#ff-303-create-and-join-rooms)

**Blocks:** [FF-516](#ff-516-connect-the-room-screens-to-the-live-room)

#### FF-308 Handle dropped connections on the server

**Sprint 2** · Size **M** · **P2** · Owner: anyone · `room` `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-308%22+in%3Atitle)

> As a player, I want the room to notice when someone drops so that we aren't left waiting for them silently.

**What to build**

- SessionEventsListener: when a WebSocket closes, find the player's room and call ReportDisconnected.
- ReportDisconnected: mark the player DISCONNECTED and publish PLAYER_DISCONNECTED.
- JoinRoom from the same player marks them connected again (PLAYER_RECONNECTED).
- During a quiz, start the 15-second grace timer (the vote itself is FF-419).
- If the host is disconnected in the lobby for 30 seconds, hand host to the next player (HOST_CHANGED).

**Done when**

- Closing a tab shows that player as disconnected to the others.
- Coming back within 15 seconds restores them without a vote.
- A host who drops in the lobby loses host after 30 seconds (test).

**Code locations** (`TODO(ff)` comments)

- [`SessionEventsListener.java:20`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/SessionEventsListener.java#L20) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/SessionEventsListener.java`</sub>
- [`RoomGrpcService.java:145`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java#L145) (ReportDisconnected) <sub>`services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java`</sub>

**Depends on:** [FF-304 Forward room events to browsers](#ff-304-forward-room-events-to-browsers)

**Blocks:** [FF-311](#ff-311-close-abandoned-rooms), [FF-419](#ff-419-vote-to-continue-after-a-disconnect), [FF-516](#ff-516-connect-the-room-screens-to-the-live-room)

#### FF-309 Reconnect automatically in the browser

**Sprint 3** · Size **M** · **P2** · Owner: anyone · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-309%22+in%3Atitle)

> As a player, I want the app to reconnect by itself after a network blip or refresh so that I don't lose my place in the quiz.

**What to build**

- Reconnect STOMP automatically with backoff, refreshing the access token first.
- After reconnecting or refreshing, rejoin the room (POST /api/rooms/{code}/join) and resubscribe.
- Show a "Reconnecting…" banner while disconnected.
- If the connection is closed with ALREADY_CONNECTED (the room was opened somewhere else), show "You're playing in another tab or on another device" with Play here, instead of retrying.

**Done when**

- With the fake backend's "Drop my connection", the room shows "Reconnecting…", reconnects with backoff (1, 2, 4… seconds, at most 30), rejoins and carries on (backoff test).
- With the fake backend's "Other tab", the room shows "You're playing in another tab or on another device" with Play here, and stops retrying.

"Offline for 10 seconds mid-question" and "refreshing in the lobby" against the real server moved to [FF-516](#ff-516-connect-the-room-screens-to-the-live-room).

**Depends on:** [FF-502 Frontend foundation](#ff-502-frontend-foundation), [FF-513 Fake backend for building screens](#ff-513-fake-backend-for-building-screens)

#### FF-310 Network bar and everyone's connection quality

**Sprint 3** · Size **M** · **P2** · Owner: anyone · `frontend` `gateway` `room` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-310%22+in%3Atitle)

> As a player, I want to see my connection and my friends' connections so that we know who is lagging.

**What to build**

- Frontend: turn /app/ping round trips into GOOD (<150 ms), FAIR (150–300 ms) or POOR (>300 ms or missed pings), shown as bars in the header.
- Report changes to /app/room/{code}/connection-quality; Room stores the level and publishes CONNECTION_QUALITY_CHANGED only when it changes.
- The lobby shows each player's bars.

**Done when**

- Throttling the network in DevTools changes the bars within a few seconds.
- Other players see the change.

**Code locations** (`TODO(ff)` comments)

- [`RoomSocketController.java:68`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomSocketController.java#L68) (/connection-quality) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomSocketController.java`</sub>
- [`RoomGrpcService.java:157`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java#L157) (ReportConnectionQuality) <sub>`services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java`</sub>

**Depends on:** [FF-304 Forward room events to browsers](#ff-304-forward-room-events-to-browsers), [FF-502 Frontend foundation](#ff-502-frontend-foundation)

#### FF-311 Close abandoned rooms

**Sprint 2** · Size **S** · **P2** · Owner: anyone · ✂️ **cut line** · `room` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-311%22+in%3Atitle)

> As the team, we want rooms nobody is using to close by themselves so that the Room service doesn't fill up its memory.

**What to build**

- Close a room when every player has been disconnected for 5 minutes, or when nothing has happened in it for 2 hours.
- An unfinished quiz is finalized (end reason NOT_ENOUGH_PLAYERS) before closing; publish ROOM_CLOSED.
- Check with a scheduled task using the injected Clock.

**Done when**

- With a fake clock, a room whose players all left their tabs closes after 5 minutes (test).
- A room with one connected player stays open (test).

**Depends on:** [FF-302 Stream live room events](#ff-302-stream-live-room-events), [FF-308 Handle dropped connections on the server](#ff-308-handle-dropped-connections-on-the-server)

#### FF-314 Practice bots for development

**Backlog** · Size **M** · **P2** · Owner: anyone · `room` `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-314%22+in%3Atitle)

> As a developer, I want fake players who join and answer so that I can test a whole quiz by myself.

**What to build**

- A dev-only endpoint (POST /api/dev/rooms/{code}/bots) that adds 1–5 bot players with offline match data.
- Bots answer at a random moment with a random option, and always count as connected and SYNCED.
- Only enabled when APP_ENV is local or e2e; the endpoint doesn't exist in production.

**Done when**

- One developer can play a full quiz against 3 bots.
- In prod mode the endpoint returns 404 (test).

**Depends on:** [FF-303 Create and join rooms](#ff-303-create-and-join-rooms), [FF-417 Run the quiz from countdown to final standings](#ff-417-run-the-quiz-from-countdown-to-final-standings), [FF-418 Answer questions](#ff-418-answer-questions), [FF-210 Offline match data from saved responses](#ff-210-offline-match-data-from-saved-responses)

**Notes:** Moved after the demo: it needs a Room contract change (an RPC to add bots) and fixture players under fake user IDs, which makes it bigger than M.

#### FF-315 Room chat that lasts as long as the room

**Backlog** · Size **L** · **P2** · Owner: anyone · `contract` `room` `gateway` `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-315%22+in%3Atitle)

> As a player, I want the room's chat to still be there after a refresh or a dropped connection so that I don't miss what my friends said.

**What to build**

Room chat is built in the frontend and its fake backend only (`docs/realtime-messages.md`, "Room chat (proposed)"); against the real Gateway a message goes nowhere today. A project manager approves the contract first.

- **Contract** (`room_service.proto`): `SendChatMessage(room_code, user_id, text)` and `GetChatHistory(room_code, user_id)`, a `ChatMessage` (`message_id`, `user_id`, `text`, `sent_at`), the `CHAT_MESSAGE` event type and a `chat` field on `RoomEvent`. History stays out of `RoomSnapshot`, which every event carries in full.
- **Room:** keeps the room's last 200 messages with the room (in memory today, in the `room` schema after ADR-025) and drops them when the room closes. Messages are 1–200 characters after trimming, from members only (`PERMISSION_DENIED` otherwise, `INVALID_ARGUMENT` for an empty or long one). Each one goes to everyone as a `CHAT_MESSAGE` event.
- **Gateway:** `/app/room/{code}/chat` calls `SendChatMessage` with the session's player, under a chat rate limit (about 5 messages per 5 seconds per player); `GET /api/rooms/{code}/chat` calls `GetChatHistory`; the event JSON carries `chat`.
- **Frontend:** load the history when the room loads and after a rejoin, then add live messages, skipping any already shown (by `message_id`). A deleted player's messages say "Deleted player" (ADR-027).
- **Decide:** can players chat while a question is open ("it's Sam!")? Either Room refuses messages during `QUESTION` (`FAILED_PRECONDITION`) and the frontend disables the input, or chat stays open.

**Done when**

- A message sent in one browser shows in everyone's chat, and is still there after a refresh or a reconnect.
- A player who isn't in the room can't send to or read the room's chat (test).
- A room's messages are gone once it closes (test).
- The sixth message within 5 seconds is refused with RATE_LIMITED (test).
- A project manager has decided whether chat is open during questions, and Room and the frontend follow it.

**Depends on:** [FF-302 Stream live room events](#ff-302-stream-live-room-events), [FF-303 Create and join rooms](#ff-303-create-and-join-rooms), [FF-304 Forward room events to browsers](#ff-304-forward-room-events-to-browsers)

**Notes:** A contract change, so it needs a project manager's approval; it can share [FF-202](#ff-202-update-contracts-for-24-hour-freshness-and-sync-status-in-account)'s contract PR. Add to the Privacy Policy (FF-610) that chat isn't kept after the room closes. If this isn't built for the demo, hide the chat input against the real Gateway, because messages go nowhere.

[↑ Back to contents](#contents)

### F4 The quiz

**Goal:** A room can play a full quiz: questions built from players' stats, timed answers, scoring, reveals, votes after disconnects, and history.

*19 stories · 62 dev hours.*

#### FF-401 Set up the question bank Google Doc

**Sprint 1** · Size **S** · **P1** · Owner: **project manager** 👤 · `quiz-engine` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-401%22+in%3Atitle)

> As a question writer, I want one shared doc with a clear format so that everyone can add questions without stepping on each other.

**What to build**

- A Google Doc with one entry per question: text with placeholders, explanation, the stat(s) from the catalogue, the rule (highest, lowest, exact value, only one player did it), where it applies (shared match, solo match or either), and a minimum number of matches.
- A claim column (who is implementing it) and a review status column.
- A short contribution guide and 10 reviewed example questions.
- A link from the README.
- Content rules in the doc: questions only name players in the room, never anyone else in the match; no rank or MMR comparisons (Riot policy); only Competitive and Unrated matches; nothing mean-spirited.

**Done when**

- The doc is shared with the team.
- It has 10 reviewed example questions.

**Depends on:** [FF-203 Write the stats catalogue](#ff-203-write-the-stats-catalogue)

**Blocks:** [FF-404](#ff-404-question-pack-1-add-at-least-10-questions), [FF-405](#ff-405-question-pack-2-add-at-least-10-questions), [FF-406](#ff-406-question-pack-3-add-at-least-10-questions), [FF-407](#ff-407-question-pack-4-add-at-least-10-questions), [FF-408](#ff-408-question-pack-5-add-at-least-10-questions), [FF-409](#ff-409-question-pack-6-add-at-least-10-questions), [FF-410](#ff-410-question-pack-7-add-at-least-10-questions), [FF-411](#ff-411-question-pack-8-add-at-least-10-questions)

#### FF-402 Build the question engine

**Sprint 1** · Size **L** · **P1** · Owner: anyone · `quiz-engine` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-402%22+in%3Atitle)

> As a player, I want questions about facts that single out one of my friends so that every question has a clear answer.

**What to build**

- A template structure in code: id, question text, explanation, stat(s), rule, where it applies. Templates are hardcoded and transcribed from the Google Doc.
- QuestionGenerator: from the players' stats, find facts that single out exactly one player (skip ties and missing stats); the options are the room's players; mix shared and solo matches; never repeat a template or fact in one quiz; same seed gives the same questions.
- 3 example templates, and enable the skipped property test.
- A test that fails if any question text or explanation contains data about a player outside the room.
- Use relative times ("3 days ago", "in your last match") instead of weekday names, because the server runs in UTC.
- Accept question keys to avoid (from the last quiz in the room).
- Start with made-up stats in the tests; switch the templates to the catalogue's key names once FF-203 is merged.

**Done when**

- The property test passes: every question has exactly one correct option, and it's among the options.
- The same seed and data produce the same questions (test).

**Code locations** (`TODO(ff)` comments)

- [`question_generator.py:5`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/quiz-engine-service/src/quiz_engine/question_generator.py#L5) <sub>`services/quiz-engine-service/src/quiz_engine/question_generator.py`</sub>
- [`templates.py:3`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/quiz-engine-service/src/quiz_engine/templates.py#L3) <sub>`services/quiz-engine-service/src/quiz_engine/templates.py`</sub>
- [`test_question_generator.py:43`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/quiz-engine-service/tests/unit/test_question_generator.py#L43) (enable) <sub>`services/quiz-engine-service/tests/unit/test_question_generator.py`</sub>

**Blocks:** [FF-403](#ff-403-generate-a-whole-quiz-in-one-call), [FF-404](#ff-404-question-pack-1-add-at-least-10-questions), [FF-405](#ff-405-question-pack-2-add-at-least-10-questions), [FF-406](#ff-406-question-pack-3-add-at-least-10-questions), [FF-407](#ff-407-question-pack-4-add-at-least-10-questions), [FF-408](#ff-408-question-pack-5-add-at-least-10-questions), [FF-409](#ff-409-question-pack-6-add-at-least-10-questions), [FF-410](#ff-410-question-pack-7-add-at-least-10-questions), [FF-411](#ff-411-question-pack-8-add-at-least-10-questions)

**Notes:** Doesn't wait for FF-203: it can start on day one with made-up stats.

#### FF-403 Generate a whole quiz in one call

**Sprint 2** · Size **M** · **P1** · Owner: anyone · `quiz-engine` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-403%22+in%3Atitle)

> As a host, I want all questions ready the moment I press Start so that the quiz never pauses to think.

**What to build**

- GenerateQuiz: INVALID_ARGUMENT for fewer than 2 players or a question count outside 5–20.
- Fetch the players' stats from Match Data (last 30 days), then generate question_count questions.
- FAILED_PRECONDITION if there isn't enough data, saying how many questions could be made.
- Skip the question keys the caller asks to avoid.

**Done when**

- Tests with a fake Match Data client cover success and both errors.

**Code locations** (`TODO(ff)` comments)

- [`servicer.py:18`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/quiz-engine-service/src/quiz_engine/servicer.py#L18) (GenerateQuiz) <sub>`services/quiz-engine-service/src/quiz_engine/servicer.py`</sub>

**Depends on:** [FF-402 Build the question engine](#ff-402-build-the-question-engine), [FF-209 Serve match data over gRPC](#ff-209-serve-match-data-over-grpc)

**Blocks:** [FF-416](#ff-416-start-a-quiz)

#### FF-404 Question pack 1: add at least 10 questions

**Sprint 2** · Size **S** · **P1** · Owner: anyone · `quiz-engine` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-404%22+in%3Atitle)

> As a player, I want lots of different questions so that no two quizzes feel the same.

**What to build**

- Claim at least 10 reviewed questions in the Google Doc (put your name in the claim column).
- Implement each as a template in the Quiz Engine.
- Test each with fixture data: exactly one correct player, and skipped when there's a tie or the stat is missing.
- Mark them done in the doc.

**Done when**

- At least 10 new templates are merged with tests.
- None duplicates an existing template.

**Depends on:** [FF-401 Set up the question bank Google Doc](#ff-401-set-up-the-question-bank-google-doc), [FF-402 Build the question engine](#ff-402-build-the-question-engine)

**Notes:** Every developer takes at least one pack. Anyone can open more pack issues; the more questions, the better.

#### FF-405 Question pack 2: add at least 10 questions

**Sprint 2** · Size **S** · **P1** · Owner: anyone · `quiz-engine` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-405%22+in%3Atitle)

> As a player, I want lots of different questions so that no two quizzes feel the same.

**What to build**

- Claim at least 10 reviewed questions in the Google Doc (put your name in the claim column).
- Implement each as a template in the Quiz Engine.
- Test each with fixture data: exactly one correct player, and skipped when there's a tie or the stat is missing.
- Mark them done in the doc.

**Done when**

- At least 10 new templates are merged with tests.
- None duplicates an existing template.

**Depends on:** [FF-401 Set up the question bank Google Doc](#ff-401-set-up-the-question-bank-google-doc), [FF-402 Build the question engine](#ff-402-build-the-question-engine)

**Notes:** Every developer takes at least one pack. Anyone can open more pack issues; the more questions, the better.

#### FF-406 Question pack 3: add at least 10 questions

**Sprint 2** · Size **S** · **P1** · Owner: anyone · `quiz-engine` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-406%22+in%3Atitle)

> As a player, I want lots of different questions so that no two quizzes feel the same.

**What to build**

- Claim at least 10 reviewed questions in the Google Doc (put your name in the claim column).
- Implement each as a template in the Quiz Engine.
- Test each with fixture data: exactly one correct player, and skipped when there's a tie or the stat is missing.
- Mark them done in the doc.

**Done when**

- At least 10 new templates are merged with tests.
- None duplicates an existing template.

**Depends on:** [FF-401 Set up the question bank Google Doc](#ff-401-set-up-the-question-bank-google-doc), [FF-402 Build the question engine](#ff-402-build-the-question-engine)

**Notes:** Every developer takes at least one pack. Anyone can open more pack issues; the more questions, the better.

#### FF-407 Question pack 4: add at least 10 questions

**Sprint 2** · Size **S** · **P1** · Owner: anyone · `quiz-engine` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-407%22+in%3Atitle)

> As a player, I want lots of different questions so that no two quizzes feel the same.

**What to build**

- Claim at least 10 reviewed questions in the Google Doc (put your name in the claim column).
- Implement each as a template in the Quiz Engine.
- Test each with fixture data: exactly one correct player, and skipped when there's a tie or the stat is missing.
- Mark them done in the doc.

**Done when**

- At least 10 new templates are merged with tests.
- None duplicates an existing template.

**Depends on:** [FF-401 Set up the question bank Google Doc](#ff-401-set-up-the-question-bank-google-doc), [FF-402 Build the question engine](#ff-402-build-the-question-engine)

**Notes:** Every developer takes at least one pack. Anyone can open more pack issues; the more questions, the better.

#### FF-408 Question pack 5: add at least 10 questions

**Sprint 3** · Size **S** · **P1** · Owner: anyone · `quiz-engine` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-408%22+in%3Atitle)

> As a player, I want lots of different questions so that no two quizzes feel the same.

**What to build**

- Claim at least 10 reviewed questions in the Google Doc (put your name in the claim column).
- Implement each as a template in the Quiz Engine.
- Test each with fixture data: exactly one correct player, and skipped when there's a tie or the stat is missing.
- Mark them done in the doc.

**Done when**

- At least 10 new templates are merged with tests.
- None duplicates an existing template.

**Depends on:** [FF-401 Set up the question bank Google Doc](#ff-401-set-up-the-question-bank-google-doc), [FF-402 Build the question engine](#ff-402-build-the-question-engine)

**Notes:** Every developer takes at least one pack. Anyone can open more pack issues; the more questions, the better.

#### FF-409 Question pack 6: add at least 10 questions

**Sprint 3** · Size **S** · **P1** · Owner: anyone · `quiz-engine` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-409%22+in%3Atitle)

> As a player, I want lots of different questions so that no two quizzes feel the same.

**What to build**

- Claim at least 10 reviewed questions in the Google Doc (put your name in the claim column).
- Implement each as a template in the Quiz Engine.
- Test each with fixture data: exactly one correct player, and skipped when there's a tie or the stat is missing.
- Mark them done in the doc.

**Done when**

- At least 10 new templates are merged with tests.
- None duplicates an existing template.

**Depends on:** [FF-401 Set up the question bank Google Doc](#ff-401-set-up-the-question-bank-google-doc), [FF-402 Build the question engine](#ff-402-build-the-question-engine)

**Notes:** Every developer takes at least one pack. Anyone can open more pack issues; the more questions, the better.

#### FF-410 Question pack 7: add at least 10 questions

**Sprint 3** · Size **S** · **P1** · Owner: anyone · ✂️ **cut line** · `quiz-engine` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-410%22+in%3Atitle)

> As a player, I want lots of different questions so that no two quizzes feel the same.

**What to build**

- Claim at least 10 reviewed questions in the Google Doc (put your name in the claim column).
- Implement each as a template in the Quiz Engine.
- Test each with fixture data: exactly one correct player, and skipped when there's a tie or the stat is missing.
- Mark them done in the doc.

**Done when**

- At least 10 new templates are merged with tests.
- None duplicates an existing template.

**Depends on:** [FF-401 Set up the question bank Google Doc](#ff-401-set-up-the-question-bank-google-doc), [FF-402 Build the question engine](#ff-402-build-the-question-engine)

**Notes:** Every developer takes at least one pack. Anyone can open more pack issues; the more questions, the better.

#### FF-411 Question pack 8: add at least 10 questions

**Sprint 3** · Size **S** · **P1** · Owner: anyone · ✂️ **cut line** · `quiz-engine` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-411%22+in%3Atitle)

> As a player, I want lots of different questions so that no two quizzes feel the same.

**What to build**

- Claim at least 10 reviewed questions in the Google Doc (put your name in the claim column).
- Implement each as a template in the Quiz Engine.
- Test each with fixture data: exactly one correct player, and skipped when there's a tie or the stat is missing.
- Mark them done in the doc.

**Done when**

- At least 10 new templates are merged with tests.
- None duplicates an existing template.

**Depends on:** [FF-401 Set up the question bank Google Doc](#ff-401-set-up-the-question-bank-google-doc), [FF-402 Build the question engine](#ff-402-build-the-question-engine)

**Notes:** Every developer takes at least one pack. Anyone can open more pack issues; the more questions, the better.

#### FF-412 Calculate points and ranks

**Sprint 1** · Size **S** · **P1** · Owner: anyone · `scoring` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-412%22+in%3Atitle)

> As a player, I want faster correct answers to score more so that speed matters.

**What to build**

- Correct answer: 500 + 500 × (time left / time limit), rounded; wrong or no answer: 0.
- Players with equal points share a rank (1, 1, 3).
- Pure functions with no I/O.

**Done when**

- Table-driven tests cover answering instantly, at the deadline, wrong, missing, and ties.

**Code locations** (`TODO(ff)` comments)

- [`score_calculator.py:5`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/scoring-service/src/scoring/score_calculator.py#L5) <sub>`services/scoring-service/src/scoring/score_calculator.py`</sub>

**Blocks:** [FF-414](#ff-414-score-a-quiz-while-it-runs)

#### FF-413 Store quiz results

**Sprint 1** · Size **M** · **P1** · Owner: anyone · `scoring` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-413%22+in%3Atitle)

> As a player, I want my quiz results saved so that scores survive and history is possible.

**What to build**

- Alembic migrations (raw SQL) for the scoring schema: quizzes (room code, settings, started/finished, end reason), participants with the display names they used, and round results keyed by quiz, round and player.
- QuizRepository: create a quiz, save a round (saving it again replaces it), finish a quiz, get a quiz, page through a player's finished quizzes newest first.

**Done when**

- Saving the same round twice leaves one result (integration test).
- History paging returns quizzes newest first (integration test).

**Code locations** (`TODO(ff)` comments)

- [`quiz_repository.py:5`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/scoring-service/src/scoring/quiz_repository.py#L5) <sub>`services/scoring-service/src/scoring/quiz_repository.py`</sub>

**Depends on:** [FF-002 Database setup and migrations in each service](#ff-002-database-setup-and-migrations-in-each-service)

**Blocks:** [FF-414](#ff-414-score-a-quiz-while-it-runs)

#### FF-414 Score a quiz while it runs

**Sprint 2** · Size **M** · **P1** · Owner: anyone · `scoring` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-414%22+in%3Atitle)

> As a player, I want my score updated after every round so that I can see where I stand.

**What to build**

- StartQuiz: save the quiz and its players; ALREADY_EXISTS if the quiz_id is already registered.
- RecordRound: score every player's answer and return the round's points and the scoreboard; safe to retry.
- FinalizeQuiz: save rounds played, end reason and finish time; return the summary.

**Done when**

- In-process gRPC tests cover all three RPCs, including a retried round.

**Code locations** (`TODO(ff)` comments)

- [`servicer.py:32`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/scoring-service/src/scoring/servicer.py#L32) (StartQuiz) <sub>`services/scoring-service/src/scoring/servicer.py`</sub>
- [`servicer.py:44`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/scoring-service/src/scoring/servicer.py#L44) (RecordRound) <sub>`services/scoring-service/src/scoring/servicer.py`</sub>
- [`servicer.py:58`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/scoring-service/src/scoring/servicer.py#L58) (FinalizeQuiz) <sub>`services/scoring-service/src/scoring/servicer.py`</sub>

**Depends on:** [FF-412 Calculate points and ranks](#ff-412-calculate-points-and-ranks), [FF-413 Store quiz results](#ff-413-store-quiz-results)

**Blocks:** [FF-415](#ff-415-quiz-history-on-the-server), [FF-416](#ff-416-start-a-quiz), [FF-417](#ff-417-run-the-quiz-from-countdown-to-final-standings)

#### FF-415 Quiz history on the server

**Sprint 3** · Size **M** · **P2** · Owner: anyone · `scoring` `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-415%22+in%3Atitle)

> As a player, I want to look back at quizzes I've played so that I can relive the wins.

**What to build**

- GetQuizResult (NOT_FOUND) and GetPlayerHistory (page size default 20, maximum 50, page tokens).
- GET /api/history?pageSize=&pageToken= and GET /api/quizzes/{quizId} (404; 403 if you didn't play in it).

**Done when**

- Paging through 25 quizzes gives 20, then 5 (test).
- Another player's quiz returns 403 (test).

**Code locations** (`TODO(ff)` comments)

- [`servicer.py:69`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/scoring-service/src/scoring/servicer.py#L69) (GetQuizResult) <sub>`services/scoring-service/src/scoring/servicer.py`</sub>
- [`servicer.py:79`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/scoring-service/src/scoring/servicer.py#L79) (GetPlayerHistory) <sub>`services/scoring-service/src/scoring/servicer.py`</sub>
- [`HistoryController.java:22`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/web/HistoryController.java#L22) (GET /api/history) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/web/HistoryController.java`</sub>
- [`HistoryController.java:31`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/web/HistoryController.java#L31) (GET /api/quizzes/{quizId}) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/web/HistoryController.java`</sub>

**Depends on:** [FF-414 Score a quiz while it runs](#ff-414-score-a-quiz-while-it-runs)

**Blocks:** [FF-517](#ff-517-connect-history-to-the-real-gateway)

#### FF-416 Start a quiz

**Sprint 2** · Size **M** · **P1** · Owner: anyone · `room` `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-416%22+in%3Atitle)

> As a host, I want to press Start and have the quiz begin for everyone so that we can play.

**What to build**

- StartQuiz: host only; allowed in the lobby or after a quiz finishes (play again); at least 2 players; every player SYNCED (once FF-307 exists).
- Get the questions (QuizService.GenerateQuiz), register the quiz (ScoringService.StartQuiz), then hand the room to QuizRunner.
- STOMP /app/room/{code}/start; a FAILED_PRECONDITION message goes back to the host.
- On play again, pass the previous quiz's question keys to GenerateQuiz so questions don't repeat.
- Room's call to QuizService.GenerateQuiz uses a longer deadline than the default (e.g. 15 seconds), because it fetches match data and builds every question.

**Done when**

- Starting with one player shows the host a clear message.
- Starting with two players moves everyone to the countdown.

**Code locations** (`TODO(ff)` comments)

- [`RoomGrpcService.java:118`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java#L118) (StartQuiz) <sub>`services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java`</sub>
- [`RoomSocketController.java:46`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomSocketController.java#L46) (/start) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomSocketController.java`</sub>

**Depends on:** [FF-303 Create and join rooms](#ff-303-create-and-join-rooms), [FF-403 Generate a whole quiz in one call](#ff-403-generate-a-whole-quiz-in-one-call), [FF-414 Score a quiz while it runs](#ff-414-score-a-quiz-while-it-runs)

**Blocks:** [FF-516](#ff-516-connect-the-room-screens-to-the-live-room), [FF-603](#ff-603-end-to-end-test-of-a-full-quiz)

#### FF-417 Run the quiz from countdown to final standings

**Sprint 2** · Size **L** · **P1** · Owner: anyone · `room` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-417%22+in%3Atitle)

> As a player, I want the quiz to move along by itself so that nobody has to press Next.

**What to build**

- QuizRunner phases: STARTING (3-second countdown) → QUESTION (the room's time per question) → REVEAL (5 seconds) → ... → FINISHED, with deadlines from the injected Clock.
- Grade answers, call ScoringService.RecordRound after each round and FinalizeQuiz at the end.
- Publish QUESTION_STARTED, QUESTION_REVEALED and QUIZ_FINISHED; play again starts a new quiz in the same room.

**Done when**

- With a fake clock, a full 5-question quiz runs in a test in milliseconds.
- Scoring is called once per round (test).

**Code locations** (`TODO(ff)` comments)

- [`QuizRunner.java:7`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/quiz/QuizRunner.java#L7) <sub>`services/room-service/src/main/java/com/friendlyfire/room/quiz/QuizRunner.java`</sub>

**Depends on:** [FF-301 Room state and room codes](#ff-301-room-state-and-room-codes), [FF-302 Stream live room events](#ff-302-stream-live-room-events), [FF-414 Score a quiz while it runs](#ff-414-score-a-quiz-while-it-runs)

**Blocks:** [FF-314](#ff-314-practice-bots-for-development), [FF-418](#ff-418-answer-questions), [FF-419](#ff-419-vote-to-continue-after-a-disconnect), [FF-516](#ff-516-connect-the-room-screens-to-the-live-room), [FF-603](#ff-603-end-to-end-test-of-a-full-quiz)

#### FF-418 Answer questions

**Sprint 2** · Size **M** · **P1** · Owner: anyone · `room` `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-418%22+in%3Atitle)

> As a player, I want to lock in my answer before the timer runs out so that I can score points.

**What to build**

- SubmitAnswer: use the time it arrives (the Clock), never a time from the browser; one answer per player per question.
- Errors: FAILED_PRECONDITION if no question is open, it's the wrong question or time is up; ALREADY_EXISTS for a second answer; INVALID_ARGUMENT for an unknown option.
- Publish PLAYER_ANSWERED (that they answered, never what they picked). When every connected player has answered, reveal early.
- STOMP /app/room/{code}/answer.

**Done when**

- A second answer is rejected (test).
- When everyone answers, the reveal happens before the timer ends (test).

**Code locations** (`TODO(ff)` comments)

- [`RoomGrpcService.java:132`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java#L132) (SubmitAnswer) <sub>`services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java`</sub>
- [`RoomSocketController.java:53`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomSocketController.java#L53) (/answer) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomSocketController.java`</sub>

**Depends on:** [FF-417 Run the quiz from countdown to final standings](#ff-417-run-the-quiz-from-countdown-to-final-standings)

**Blocks:** [FF-314](#ff-314-practice-bots-for-development), [FF-516](#ff-516-connect-the-room-screens-to-the-live-room), [FF-603](#ff-603-end-to-end-test-of-a-full-quiz)

#### FF-419 Vote to continue after a disconnect

**Sprint 3** · Size **M** · **P2** · Owner: anyone · `room` `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-419%22+in%3Atitle)

> As a player, I want the room to decide together what to do when someone drops so that one bad connection doesn't ruin the quiz.

**What to build**

- If a player is still disconnected 15 seconds into a quiz, pause the timers and start a vote (VOTE phase, VOTE_STARTED).
- CastVote: connected players only; the vote ends when everyone has voted or the deadline passes; most votes wins, a tie means wait another 30 seconds; publish VOTE_RESOLVED.
- CONTINUE marks the player SITTING_OUT; END_QUIZ finalizes with VOTED_TO_END; fewer than 2 players left ends with NOT_ENOUGH_PLAYERS. A returning player cancels the vote.
- STOMP /app/room/{code}/vote.

**Done when**

- A tie leads to another 30-second wait (test).
- Voting to end shows the final standings with the scores so far.

**Code locations** (`TODO(ff)` comments)

- [`RoomGrpcService.java:166`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java#L166) (CastVote) <sub>`services/room-service/src/main/java/com/friendlyfire/room/grpc/RoomGrpcService.java`</sub>
- [`RoomSocketController.java:60`](https://github.com/SaswatM-62/friendlyfire/blob/main/services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomSocketController.java#L60) (/vote) <sub>`services/gateway-service/src/main/java/com/friendlyfire/gateway/realtime/RoomSocketController.java`</sub>

**Depends on:** [FF-308 Handle dropped connections on the server](#ff-308-handle-dropped-connections-on-the-server), [FF-417 Run the quiz from countdown to final standings](#ff-417-run-the-quiz-from-countdown-to-final-standings)

**Blocks:** [FF-516](#ff-516-connect-the-room-screens-to-the-live-room)

[↑ Back to contents](#contents)

### F5 Game experience

**Goal:** The app looks and feels like a party game on desktop and phone: dark theme, clear screens for every phase, animations and sound.

*19 stories · 78 dev hours.*

#### FF-501 Design the look with Claude Design

**Sprint 2** · Size **M** · **P2** · Owner: **project manager** 👤 · `design` `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-501%22+in%3Atitle)

> As a player, I want the app to look like a polished party game so that it's fun to use.

**What to build**

- Use Claude Design to set a dark theme direction: colors, type, spacing and key components.
- Mock up the key screens: home, lobby, question, reveal and podium.
- Export the design as tokens (CSS variables / Tailwind theme) for FF-512 to apply.

**Done when**

- The tokens file is handed over in a PR or issue.
- The mockups are linked from the README.

**Blocks:** [FF-512](#ff-512-phone-accessibility-and-polish-pass)

#### FF-502 Frontend foundation

**Sprint 1** · Size **M** · **P1** · Owner: anyone · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-502%22+in%3Atitle)

> As a developer, I want shared building blocks so that every screen looks consistent and handles errors the same way.

**What to build**

- shadcn/ui set up with temporary dark theme tokens.
- App layout: header with the user menu and a slot for the network bar, and a footer (for the Riot notice later).
- A typed API client that adds the access token and turns errors into toasts.
- A useRoomSocket hook: connect to STOMP with the token, subscribe, send.
- Shared loading skeleton and error components.

**Done when**

- The status page still works.
- Vitest tests cover the API client's error handling.

**Blocks:** [FF-309](#ff-309-reconnect-automatically-in-the-browser), [FF-310](#ff-310-network-bar-and-everyones-connection-quality), [FF-503](#ff-503-home-page), [FF-513](#ff-513-fake-backend-for-building-screens), [FF-514](#ff-514-link-previews-and-page-titles), [FF-610](#ff-610-terms-privacy-policy-and-the-riot-notice)

#### FF-503 Home page

**Sprint 2** · Size **M** · **P1** · Owner: anyone · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-503%22+in%3Atitle)

> As a player, I want to create a room or join one from the home page so that getting into a quiz takes seconds.

**What to build**

- Signed out: what FriendlyFire is, and a sign-in button.
- Signed in: Create room, and Join with a 6-character code (paste-friendly).
- A prompt to link a Riot account if the player hasn't.
- Invite links (/room/{code}) work directly, signing in first if needed.
- If a signed-out player opens an invite link, remember the room code in the browser; after sign-in the home page shows "Join room K7QM2X?".

**Done when**

- With the fake backend, creating a room lands on the room page (test).
- With the fake backend, a wrong code shows "Room not found" (test).

Checking both against the real Gateway moved to [FF-515](#ff-515-connect-home-and-profile-to-the-real-gateway).

**Depends on:** [FF-102 Sign in on the frontend](#ff-102-sign-in-on-the-frontend), [FF-502 Frontend foundation](#ff-502-frontend-foundation), [FF-513 Fake backend for building screens](#ff-513-fake-backend-for-building-screens)

**Blocks:** [FF-505](#ff-505-lobby-screen)

#### FF-504 Profile page

**Sprint 3** · Size **M** · **P2** · Owner: anyone · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-504%22+in%3Atitle)

> As a player, I want one page for my name, Riot link and data so that I'm in control of my account.

**What to build**

- Display name with an edit field (PATCH /api/me).
- Before the Link button, a short panel explaining what FriendlyFire uses (your Competitive and Unrated matches from the last 30 days), that only people in your room see questions about you, and how to unlink, with a link to the Privacy Policy.
- The linked Riot ID, or a Link Riot account button (POST /api/link/riot/start, then go to the returned URL).
- Sync status with the estimated time, polled while syncing (GET /api/link/riot/status).
- Unlink and Delete account, each with a confirmation dialog.
- Errors returned by the link callback, shown clearly.

**Done when**

- With the fake backend, changing the name, linking, the sync countdown, unlinking and deleting all work from this page (the name, unlinking, deleting and link errors have tests in `components/pages.test.tsx`).

Checking these against the real Gateway moved to [FF-515](#ff-515-connect-home-and-profile-to-the-real-gateway).

**Code locations** (`TODO(ff)` comments)

- [`page.tsx:1`](https://github.com/SaswatM-62/friendlyfire/blob/main/frontend/src/app/profile/page.tsx#L1) <sub>`frontend/src/app/profile/page.tsx`</sub>

**Depends on:** [FF-513 Fake backend for building screens](#ff-513-fake-backend-for-building-screens)

#### FF-505 Lobby screen

**Sprint 3** · Size **L** · **P1** · Owner: anyone · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-505%22+in%3Atitle)

> As a player, I want a lobby that shows who's here and who's ready so that we know when to start.

**What to build**

- Room code with a copy-invite-link button.
- Players list: host crown, "waiting for data to sync · ~N min" tags, connection bars, disconnected state.
- Host controls: number of questions (5–20), seconds per question (10–45), kick.
- A Start button that explains why it's disabled; a Leave button.
- Everything updates live from the room snapshot.
- Build it against the fake backend (FF-513); it shows real data once the server stories are merged.

**Done when**

- With the fake backend, joins, settings changes, readiness and kicks update live.
- Start is disabled with a reason until everyone is ready (test).

The two-browser check against the real server moved to [FF-516](#ff-516-connect-the-room-screens-to-the-live-room).

**Code locations** (`TODO(ff)` comments)

- [`page.tsx:1`](https://github.com/SaswatM-62/friendlyfire/blob/main/frontend/src/app/room/%5BroomCode%5D/page.tsx#L1) <sub>`frontend/src/app/room/[roomCode]/page.tsx`</sub>

**Depends on:** [FF-503 Home page](#ff-503-home-page), [FF-513 Fake backend for building screens](#ff-513-fake-backend-for-building-screens)

**Blocks:** [FF-512](#ff-512-phone-accessibility-and-polish-pass), [FF-603](#ff-603-end-to-end-test-of-a-full-quiz)

#### FF-506 Question screen

**Sprint 3** · Size **L** · **P1** · Owner: anyone · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-506%22+in%3Atitle)

> As a player, I want a clear, fast question screen so that I can answer before time runs out, even on my phone.

**What to build**

- 3-2-1 countdown before the first question.
- Question text and the players as large answer buttons.
- A timer bar driven by the server deadline (correcting for the clock offset).
- Lock-in feedback; the answer can't be changed after locking in; who has answered so far.
- A layout that works at phone width.
- Build it against the fake backend (FF-513); it shows real data once the server stories are merged.

**Done when**

- It works at 375 px wide.
- The timer follows the server's phase deadline, corrected by the clock offset worked out from the ping (tests in `lib/helpers.test.ts`).

Checking the timer against the real server (within half a second) moved to [FF-516](#ff-516-connect-the-room-screens-to-the-live-room).

**Depends on:** [FF-513 Fake backend for building screens](#ff-513-fake-backend-for-building-screens)

**Blocks:** [FF-511](#ff-511-sound-effects), [FF-512](#ff-512-phone-accessibility-and-polish-pass), [FF-603](#ff-603-end-to-end-test-of-a-full-quiz)

#### FF-507 Reveal and scoreboard

**Sprint 3** · Size **M** · **P1** · Owner: anyone · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-507%22+in%3Atitle)

> As a player, I want to see the answer and how everyone did so that each round feels exciting.

**What to build**

- Highlight the correct player and show the explanation.
- Show each player's pick and points.
- Animated score count-up and rank changes on the scoreboard.
- Countdown to the next question.
- Build it against the fake backend (FF-513); it shows real data once the server stories are merged.

**Done when**

- With the fake backend, the reveal shows the right answer, everyone's picks and points, the explanation, the scoreboard with rank changes, and the countdown to the next question (tests).

"Everyone sees the same reveal and scoreboard" moved to [FF-516](#ff-516-connect-the-room-screens-to-the-live-room).

**Depends on:** [FF-513 Fake backend for building screens](#ff-513-fake-backend-for-building-screens)

**Blocks:** [FF-511](#ff-511-sound-effects), [FF-512](#ff-512-phone-accessibility-and-polish-pass)

#### FF-508 Final standings and play again

**Sprint 3** · Size **M** · **P1** · Owner: anyone · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-508%22+in%3Atitle)

> As a player, I want a podium at the end so that the winner gets their moment.

**What to build**

- Animated podium for the top 3, confetti for the winner, and the full standings.
- Play again for the host; Back to home for everyone; a link to history.
- Build it against the fake backend (FF-513); it shows real data once the server stories are merged.

**Done when**

- With the fake backend, the podium, confetti and full standings show, and Play again starts a new quiz in the same room; guests wait for the host (tests).

Checking Play again against the real server moved to [FF-516](#ff-516-connect-the-room-screens-to-the-live-room).

**Depends on:** [FF-513 Fake backend for building screens](#ff-513-fake-backend-for-building-screens)

**Blocks:** [FF-511](#ff-511-sound-effects), [FF-512](#ff-512-phone-accessibility-and-polish-pass)

#### FF-509 Vote screen

**Sprint 3** · Size **S** · **P2** · Owner: anyone · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-509%22+in%3Atitle)

> As a player, I want a simple vote when someone drops so that we can decide quickly.

**What to build**

- A banner saying who disconnected.
- Wait / Continue without them / End quiz buttons, vote counts and a countdown.
- A toast with the result.
- Build it against the fake backend (FF-513); it shows real data once the server stories are merged.

**Done when**

- With the fake backend, all three outcomes work: pause, continue without them, and end the quiz (tests).

The two-browser check against the real server moved to [FF-516](#ff-516-connect-the-room-screens-to-the-live-room).

**Depends on:** [FF-513 Fake backend for building screens](#ff-513-fake-backend-for-building-screens)

**Notes:** The screen follows the Architecture page's ADR-026 (a "Pause 1 minute" option and a paused screen), not the "Wait" option in today's room contract. The contract change is ADR-026's, listed under "Not built yet".

#### FF-510 History page

**Sprint 3** · Size **M** · **P2** · Owner: anyone · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-510%22+in%3Atitle)

> As a player, I want to browse my past quizzes so that I can see how I've done over time.

**What to build**

- A list of past quizzes (date, players, your rank, winner) with Load more.
- A quiz detail view with the final scoreboard.

**Done when**

- With the fake backend, Load more fetches the next page (test).
- With the fake backend, opening a quiz shows its final scoreboard (test).

Checking both against the real Gateway moved to [FF-517](#ff-517-connect-history-to-the-real-gateway).

**Code locations** (`TODO(ff)` comments)

- [`page.tsx:1`](https://github.com/SaswatM-62/friendlyfire/blob/main/frontend/src/app/history/page.tsx#L1) <sub>`frontend/src/app/history/page.tsx`</sub>

**Depends on:** [FF-513 Fake backend for building screens](#ff-513-fake-backend-for-building-screens)

**Blocks:** [FF-512](#ff-512-phone-accessibility-and-polish-pass)

#### FF-511 Sound effects

**Sprint 3** · Size **M** · **P3** · Owner: anyone · ✂️ **cut line** · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-511%22+in%3Atitle)

> As a player, I want sound effects so that the quiz feels like a game.

**What to build**

- Sounds for countdown ticks, lock-in, correct and wrong, the reveal and the podium.
- On by default, with a mute toggle remembered per browser.
- Browsers block sound until the first click or tap, so unlock audio on the first interaction.
- Small, royalty-free files, credited in the README.

**Done when**

- Mute stays on after a reload.
- No autoplay errors in the console.

**Depends on:** [FF-506 Question screen](#ff-506-question-screen), [FF-507 Reveal and scoreboard](#ff-507-reveal-and-scoreboard), [FF-508 Final standings and play again](#ff-508-final-standings-and-play-again)

#### FF-512 Phone, accessibility and polish pass

**Sprint 3** · Size **M** · **P3** · Owner: anyone · ✂️ **cut line** · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-512%22+in%3Atitle)

> As a player on any device, I want every screen to be clear and usable so that nobody is left out.

**What to build**

- Apply the final theme tokens from FF-501.
- Check every screen at 375, 768 and 1280 px.
- Keyboard focus, colour contrast, and prefers-reduced-motion turning off big animations.
- Loading, empty and error states on every screen.

**Done when**

- Every screen passes the checklist at all three widths.

**Depends on:** [FF-501 Design the look with Claude Design](#ff-501-design-the-look-with-claude-design), [FF-505 Lobby screen](#ff-505-lobby-screen), [FF-506 Question screen](#ff-506-question-screen), [FF-507 Reveal and scoreboard](#ff-507-reveal-and-scoreboard), [FF-508 Final standings and play again](#ff-508-final-standings-and-play-again), [FF-510 History page](#ff-510-history-page)

#### FF-513 Fake backend for building screens

**Sprint 2** · Size **M** · **P1** · Owner: anyone · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-513%22+in%3Atitle)

> As a frontend developer, I want a fake backend that plays a scripted quiz so that I can build every screen without waiting for the real services.

**What to build**

- MSW handlers for every REST endpoint, using the shared types from FF-005.
- A fake room that replaces the STOMP connection and plays a scripted quiz: players join, a sync finishes, the countdown, questions, answers, reveals, a disconnect and vote, the podium.
- Switch it on with NEXT_PUBLIC_FAKE_BACKEND=true; it's never included in production builds.
- Reuse the same fakes in Vitest tests.

**Done when**

- With the fake backend on, every screen can be opened and stepped through in the browser with nothing else running.
- A production build contains no fake-backend code (test).

**Depends on:** [FF-005 Gateway API reference for the frontend](#ff-005-gateway-api-reference-for-the-frontend), [FF-502 Frontend foundation](#ff-502-frontend-foundation)

**Blocks:** [FF-309](#ff-309-reconnect-automatically-in-the-browser), [FF-503](#ff-503-home-page), [FF-504](#ff-504-profile-page), [FF-505](#ff-505-lobby-screen), [FF-506](#ff-506-question-screen), [FF-507](#ff-507-reveal-and-scoreboard), [FF-508](#ff-508-final-standings-and-play-again), [FF-509](#ff-509-vote-screen), [FF-510](#ff-510-history-page)

#### FF-514 Link previews and page titles

**Sprint 3** · Size **S** · **P3** · Owner: anyone · ✂️ **cut line** · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-514%22+in%3Atitle)

> As a player sharing an invite in Discord, I want the link to show a proper preview so that my friends trust it.

**What to build**

- Favicon and app icons, a page title per screen, and Open Graph / Twitter meta tags with a preview image.
- Invite links (/room/{code}) preview as "Join my FriendlyFire room" without revealing who is in it.

**Done when**

- Every page has its own title, and the Open Graph and Twitter tags and preview image are served (an invite link's preview says "Join my FriendlyFire room" and names nobody).

Checking the card in Discord needs the live site, so it moved to [FF-608](#ff-608-frontend-hosting-and-production-sign-in).

**Depends on:** [FF-502 Frontend foundation](#ff-502-frontend-foundation)

#### FF-515 Connect home and profile to the real Gateway

**Sprint 4** · Size **M** · **P1** · Owner: anyone · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-515%22+in%3Atitle)

> As a player, I want the home and profile pages to work with my real account so that I can open rooms and link Riot for real.

**What to build**

- Run the frontend against the real Gateway (fake backend off) and fix any difference between its responses and `frontend/src/lib/api-types.ts`.
- After sign-in, `GET /api/me` creates the user and the home page shows them.
- Home: create a room, join with a code, the Link Riot prompt, invite links opened while signed out.
- Profile: change the name, link through the mock RSO, the sync countdown, unlink, delete.
- Update the fake backend's handlers wherever the real responses differ, so building screens with it stays accurate.

**Done when**

- Creating a room lands on the room page (from FF-503).
- A wrong code shows "Room not found" (from FF-503).
- Linking, the sync countdown, unlinking and deleting all work from the profile page (from FF-504).
- A new display name is saved and shows on the home page.

**Depends on:** [FF-102 Sign in on the frontend](#ff-102-sign-in-on-the-frontend), [FF-103 Check sign-in on every Gateway request](#ff-103-check-sign-in-on-every-gateway-request), [FF-105 Create users on their first sign-in](#ff-105-create-users-on-their-first-sign-in), [FF-106 Change your display name](#ff-106-change-your-display-name), [FF-109 Start linking a Riot account](#ff-109-start-linking-a-riot-account), [FF-110 Finish linking a Riot account](#ff-110-finish-linking-a-riot-account), [FF-111 Unlink Riot and delete your account](#ff-111-unlink-riot-and-delete-your-account), [FF-112 Check match data freshness at sign-in](#ff-112-check-match-data-freshness-at-sign-in), [FF-303 Create and join rooms](#ff-303-create-and-join-rooms)

**Notes:** Split out of FF-503 and FF-504, whose screens were built against the fake backend first. Each Done when line can be ticked as soon as its server story is merged. Signing in against the real Gateway needs the Auth0 post-login Action in the dev tenant (`infra/auth0/post-login-action.js`, see FF-003).

#### FF-516 Connect the room screens to the live room

**Sprint 4** · Size **L** · **P1** · Owner: anyone · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-516%22+in%3Atitle)

> As a player, I want the room screens to run on the real server so that my friends and I can play a whole quiz together.

**What to build**

- Turn the fake backend off and play whole quizzes in two or more browsers: lobby, countdown, questions, reveals, a disconnect and vote, the podium, play again.
- Fix any difference between the server's room snapshots and `docs/realtime-messages.md` / `frontend/src/lib/api-types.ts`. Drop "Planned" from the doc for each field that arrives.
- Check that the clock offset from the pong's `serverTime` (the Gateway sends it) keeps the timers on the server's deadlines.
- Update the fake room wherever the real server behaves differently.

**Done when**

- Two browsers see joins, settings changes and readiness live (from FF-505).
- The question timer stays within half a second of the server deadline (from FF-506).
- After each question, everyone sees the same reveal and scoreboard (from FF-507).
- Play again starts a new quiz in the same room (from FF-508).
- All three vote outcomes work in a two-browser test (from FF-509).
- Going offline for 10 seconds mid-question resumes on the same question (from FF-309).
- Refreshing in the lobby keeps you in the room (from FF-309).

**Depends on:** [FF-104 Check sign-in on WebSocket connections](#ff-104-check-sign-in-on-websocket-connections), [FF-304 Forward room events to browsers](#ff-304-forward-room-events-to-browsers), [FF-306 Leave, kick and change settings](#ff-306-leave-kick-and-change-settings), [FF-307 Show who's ready to play](#ff-307-show-whos-ready-to-play), [FF-308 Handle dropped connections on the server](#ff-308-handle-dropped-connections-on-the-server), [FF-416 Start a quiz](#ff-416-start-a-quiz), [FF-417 Run the quiz from countdown to final standings](#ff-417-run-the-quiz-from-countdown-to-final-standings), [FF-418 Answer questions](#ff-418-answer-questions), [FF-419 Vote to continue after a disconnect](#ff-419-vote-to-continue-after-a-disconnect), [FF-518 Contract fields the finished screens need](#ff-518-contract-fields-the-finished-screens-need)

**Blocks:** [FF-519](#ff-519-save-your-look-and-use-it-in-rooms)

**Notes:** Split out of FF-505 to FF-509 and FF-309, whose screens were built against the fake backend first. FF-603's end-to-end test plays the same path, so the two can share their Playwright setup. FF-310 needs the same server work and closes on its own.

#### FF-517 Connect history to the real Gateway

**Sprint 4** · Size **S** · **P2** · Owner: anyone · `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-517%22+in%3Atitle)

> As a player, I want my real past quizzes on the history page so that I can see how I've done over time.

**What to build**

- Turn the fake backend off and check `GET /api/history` (with paging) and `GET /api/quizzes/{quizId}` against `frontend/src/lib/api-types.ts`.
- Show the host's name and the seconds per question once [FF-518](#ff-518-contract-fields-the-finished-screens-need) adds them ("Maya's room", "20 seconds each").
- Update the fake backend's handlers wherever the real responses differ.

**Done when**

- Load more fetches the next page (from FF-510).
- Opening a quiz shows its final scoreboard (from FF-510).
- A quiz you just played is at the top of the history page.

**Depends on:** [FF-415 Quiz history on the server](#ff-415-quiz-history-on-the-server), [FF-518 Contract fields the finished screens need](#ff-518-contract-fields-the-finished-screens-need)

**Notes:** Split out of FF-510, whose page was built against the fake backend first.

#### FF-518 Contract fields the finished screens need

**Sprint 3** · Size **M** · **P1** · Owner: anyone · `gateway` `room` `scoring` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-518%22+in%3Atitle)

> As a developer connecting the screens, I want the contracts to carry everything the screens show so that integration doesn't stall on missing fields.

**What to build**

Add these fields (a project manager approves the list first). Today the screens cope without each one, as the last column says.

| Field | Contract | Filled by | Used for | Without it |
|---|---|---|---|---|
| `RoomSnapshot.end_reason` (`COMPLETED`, `VOTED_TO_END`, `NOT_ENOUGH_PLAYERS`) | `room_service.proto` | Room, when the quiz finishes | "The quiz ended early" instead of the podium | Always shows the podium |
| `RoomSnapshot.fastest_answer` (`user_id`, `seconds`) | `room_service.proto` | Room, from the answer times | The podium's "Fastest answer" chip | The chip is hidden |
| `QuizSummary.host_display_name` and `seconds_per_question` | `scoring_service.proto`, `GET /api/history` | Scoring, from what Room sends when the quiz starts | History: "Maya's room", "20 seconds each" | "Quiz", no seconds |

Also decide, and update FF-417 to match:
- **A get-ready between questions.** The design shows 3 seconds before every question after the first, using the `STARTING` phase with `round_number` still the question just played. FF-417 has the countdown only before the first question.
- **The reveal's length.** The design shows 10 seconds; FF-417 says 5. The staged reveal takes about 4 seconds to appear.

Not in this story, because they're already planned or done elsewhere: data status, Riot tag and "no recent matches" (ADR-010, FF-202, FF-307); the `PAUSED` phase, the pause vote and pause time (ADR-026); players' looks ([FF-519](#ff-519-save-your-look-and-use-it-in-rooms)); `serverTime` in the ping reply (the Gateway sends it since the Gateway PR).

**Done when**

- A project manager has approved the fields and the two timing decisions.
- The protos have the fields (`make proto`, `gen/` committed), the services fill them, and `docs/realtime-messages.md` no longer marks them "Planned".
- Unit tests cover filling each field.

**Blocks:** [FF-516](#ff-516-connect-the-room-screens-to-the-live-room), [FF-517](#ff-517-connect-history-to-the-real-gateway)

**Notes:** The frontend already reads every field here (`frontend/src/lib/api-types.ts`), so nothing changes there except removing the fallbacks.

#### FF-519 Save your look and use it in rooms

**Backlog** · Size **M** · **P3** · Owner: anyone · `account` `room` `gateway` `frontend` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-519%22+in%3Atitle)

> As a player, I want my favourite character, colour and face to follow me into rooms so that my friends recognise me.

**What to build**

- Store the favourite look (icon, colour, expression) on the account; `GET /api/me` returns it and `PATCH /api/me` changes it.
- When a player joins, Room hands out looks: favourite icons and colours are first come, first served (matched separately); anyone who can't have theirs gets a random free one (`random: true`); the expression is always kept, because faces can repeat. The snapshot carries each player's `look`.
- Profile saves the look to the account instead of the browser (remove the `TODO(ff)` in `frontend/src/lib/preferences.ts`); history shows past players with their looks.

**Done when**

- Two players with the same favourite icon: the first to join keeps it, the second gets a random free one, and both keep their faces.
- A look picked on Profile shows in the next room, on another device too.

**Depends on:** [FF-105 Create users on their first sign-in](#ff-105-create-users-on-their-first-sign-in), [FF-303 Create and join rooms](#ff-303-create-and-join-rooms), [FF-516 Connect the room screens to the live room](#ff-516-connect-the-room-screens-to-the-live-room)

**Notes:** The Profile page's look picker and the in-room faces already exist, saved in the browser only; other players get characters by join order. This is a contract change (the `look` field in `docs/realtime-messages.md` is marked "Proposed"), so it needs a project manager's approval.

[↑ Back to contents](#contents)

### F6 Launch

**Goal:** The app is secure, tested end to end, deployed on AWS with HTTPS, and ready for the Nov 23 demo and the Riot production key application.

*18 stories · 64 dev hours.*

#### FF-601 Security basics

**Sprint 3** · Size **M** · **P2** · Owner: anyone · `gateway` `security` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-601%22+in%3Atitle)

> As a player, I want the app protected from abuse so that it stays up and my data stays safe.

**What to build**

- Rate limits per user and per IP (Bucket4j) on creating rooms, joining, starting a Riot link, and answers.
- Security headers: Content-Security-Policy, HSTS, nosniff, frame-ancestors 'none'.
- CORS limited to the exact frontend origin; WebSocket message and request size limits.

**Done when**

- The 21st room creation in a minute returns 429 (test).
- The headers are present (test).
- An OWASP ZAP baseline scan is run and its findings reviewed.

**Depends on:** [FF-303 Create and join rooms](#ff-303-create-and-join-rooms), [FF-110 Finish linking a Riot account](#ff-110-finish-linking-a-riot-account)

#### FF-602 Admin role and a private status page

**Sprint 1** · Size **S** · **P2** · Owner: anyone · `auth` `gateway` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-602%22+in%3Atitle)

> As a project manager, I want internal system details visible only to admins so that attackers can't map our services.

**What to build**

- An Auth0 admin role (given to the project managers) included in the access token.
- In production (APP_ENV=prod), /api/health/deep and the status page are admin-only, and the status page's ping uses the admin's signed-in connection; /api/health stays public. Outside production they stay public (FF-103, FF-104).

**Done when**

- A non-admin gets 403 from /api/health/deep in prod mode (test).

**Depends on:** [FF-103 Check sign-in on every Gateway request](#ff-103-check-sign-in-on-every-gateway-request)

**Blocks:** [FF-616](#ff-616-admin-tools), [FF-618](#ff-618-invite-only-live-site-until-riot-approves-us)

#### FF-603 End-to-end test of a full quiz

**Sprint 3** · Size **L** · **P1** · Owner: anyone · `e2e` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-603%22+in%3Atitle)

> As the team, we want a test that plays a whole quiz so that we know the main path never breaks.

**What to build**

- A Playwright test with 3 browser contexts (3 Auth0 test users, each linked to a mock RSO test player) and offline match data.
- Create a room, join, start, answer every question, and see the podium.
- Runs in the e2e workflow (every push to main); becomes a required PR check once stable.

**Done when**

- The test passes 5 times in a row in CI.

**Depends on:** [FF-210 Offline match data from saved responses](#ff-210-offline-match-data-from-saved-responses), [FF-416 Start a quiz](#ff-416-start-a-quiz), [FF-417 Run the quiz from countdown to final standings](#ff-417-run-the-quiz-from-countdown-to-final-standings), [FF-418 Answer questions](#ff-418-answer-questions), [FF-505 Lobby screen](#ff-505-lobby-screen), [FF-506 Question screen](#ff-506-question-screen)

**Notes:** Auth0 test users need secrets, which aren't available to fork PRs. Keep them as GitHub Actions secrets used only on pushes to main, the nightly run, and PRs labelled run-e2e by members.

#### FF-604 Buy the domain

**Sprint 1** · Size **S** · **P1** · Owner: **project manager** 👤 · `infra` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-604%22+in%3Atitle)

> As the team, we want our own domain so that the app has a real address for players and for Riot.

**What to build**

- Buy the domain and decide the subdomains (app. for the frontend, api. for the Gateway).
- Point it at Route 53 (the zone is created in FF-605).

**Done when**

- The domain is owned by the club account, and its details are in the password manager.

**Blocks:** [FF-605](#ff-605-terraform-bootstrap)

**Notes:** Bought in Sprint 1 so the Terraform bootstrap (FF-605) can run in Sprint 3.

#### FF-605 Terraform bootstrap

**Sprint 3** · Size **M** · **P1** · Owner: anyone · `infra` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-605%22+in%3Atitle)

> As the team, we want the permanent AWS pieces created once so that the rest can be built and torn down safely.

**What to build**

- Terraform state bucket, Route 53 zone, GitHub OIDC roles (deploy and terraform) and a budget alert.
- A project manager runs it once and stores its outputs.

**Done when**

- GitHub Actions can assume the roles without stored AWS keys.

**Depends on:** [FF-604 Buy the domain](#ff-604-buy-the-domain)

**Blocks:** [FF-606](#ff-606-terraform-network-database-and-secrets)

**Notes:** Runs in Sprint 3 so Sprint 4 only has the network, servers and frontend left.

#### FF-606 Terraform: network, database and secrets

**Sprint 4** · Size **L** · **P1** · Owner: anyone · `infra` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-606%22+in%3Atitle)

> As the team, we want the network and database defined in code so that we can build and destroy them on demand.

**What to build**

- VPC, subnets and security groups (only the HTTPS host is public).
- RDS Postgres: private, encrypted, a final snapshot on destroy, restored from the latest snapshot on rebuild.
- Secrets Manager entries for the HenrikDev key, Auth0 settings and the database password.

**Done when**

- terraform apply builds it and terraform destroy removes everything except the snapshots.

**Depends on:** [FF-605 Terraform bootstrap](#ff-605-terraform-bootstrap)

**Blocks:** [FF-607](#ff-607-terraform-servers-deploys-and-https)

#### FF-607 Terraform: servers, deploys and HTTPS

**Sprint 4** · Size **L** · **P1** · Owner: anyone · `infra` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-607%22+in%3Atitle)

> As the team, we want one workflow that deploys every service so that shipping is a button press.

**What to build**

- ECR repositories and the production Docker images.
- EC2 hosts with fixed private IPs; the deploy workflow finds hosts by tag and is gated by DEPLOY_ENABLED.
- Caddy serving HTTPS for api.<domain>.
- Each service applies its own migrations when it starts (FF-002); the mock RSO is reachable publicly until Riot approves us.

**Done when**

- A push to main deploys, and https://api.<domain>/api/health returns UP.

**Depends on:** [FF-606 Terraform: network, database and secrets](#ff-606-terraform-network-database-and-secrets)

**Blocks:** [FF-608](#ff-608-frontend-hosting-and-production-sign-in), [FF-609](#ff-609-tear-down-and-rebuild), [FF-613](#ff-613-apply-for-riots-production-api-key), [FF-619](#ff-619-production-logs-and-alerts), [FF-620](#ff-620-load-test-with-30-simulated-players)

#### FF-608 Frontend hosting and production sign-in

**Sprint 4** · Size **M** · **P1** · Owner: anyone · `infra` `frontend` `auth` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-608%22+in%3Atitle)

> As a player, I want to open the app at its real address and sign in so that I can play from anywhere.

**What to build**

- Amplify app on app.<domain> with the production environment variables.
- Auth0 callback and allowed origins for the production URLs.
- Install the Auth0 post-login Action (`infra/auth0/post-login-action.js`) in the production tenant and give the project managers its "admin" role.

**Done when**

- Signing in and playing a quiz works on the live site.
- Pasting an invite link in Discord shows the preview card (moved from [FF-514](#ff-514-link-previews-and-page-titles)).

**Depends on:** [FF-607 Terraform: servers, deploys and HTTPS](#ff-607-terraform-servers-deploys-and-https)

**Blocks:** [FF-609](#ff-609-tear-down-and-rebuild)

#### FF-609 Tear down and rebuild

**Sprint 4** · Size **M** · **P2** · Owner: anyone · `infra` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-609%22+in%3Atitle)

> As the team, we want to switch the AWS environment off between uses so that it doesn't cost money while idle.

**What to build**

- An infra workflow with plan, up and down; down keeps only database snapshots.
- Rebuild restores the latest snapshot.
- docs/runbook.md with the steps and how long each takes.

**Done when**

- A full down-and-up cycle ends with the same data as before.

**Depends on:** [FF-607 Terraform: servers, deploys and HTTPS](#ff-607-terraform-servers-deploys-and-https), [FF-608 Frontend hosting and production sign-in](#ff-608-frontend-hosting-and-production-sign-in)

#### FF-610 Terms, Privacy Policy and the Riot notice

**Sprint 3** · Size **M** · **P1** · Owner: anyone · `frontend` `docs` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-610%22+in%3Atitle)

> As a player, I want to know how my data is used so that I can trust the app.

**What to build**

- The project managers write the Terms of Service and Privacy Policy: what data is used, opt-in through Riot Sign-On, the 24-hour refresh, deletion, and a contact address.
- A developer builds /terms and /privacy, links them at sign-in, and adds Riot's required notice to the footer of every page.
- The Privacy Policy says that deleting a FriendlyFire account removes all our data about the player, but not their Auth0 sign-in; signing in again starts a fresh account.
- The Privacy Policy explains that FriendlyFire stores the stats of everyone in a linked player's matches to compare players, but only ever shows or generates data about players who linked their account.

**Done when**

- Both pages are live, and the notice appears on every page.

**Depends on:** [FF-502 Frontend foundation](#ff-502-frontend-foundation)

**Blocks:** [FF-613](#ff-613-apply-for-riots-production-api-key)

**Notes:** Riot requires a live site with these pages before reviewing the production key application. Minimum age for the Terms: to be decided by the project managers.

#### FF-611 Bug bash

**Sprint 4** · Size **M** · **P1** · Owner: anyone · `all` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-611%22+in%3Atitle)

> As the team, we want to try to break the app together before the demo so that players don't find the bugs first.

**What to build**

- A one-hour session with everyone playing on phones and laptops.
- File every bug as an issue; fix the critical ones.

**Done when**

- There are no open critical bugs.

#### FF-612 Demo script and rehearsal

**Sprint 4** · Size **S** · **P1** · Owner: **project manager** 👤 · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-612%22+in%3Atitle)

> As the team, we want a rehearsed demo so that Nov 23 goes smoothly.

**What to build**

- A 5-minute script with who presents what.
- Test accounts and a backup plan if the live site or Wi-Fi fails: a laptop running the stack locally with offline match data (FF-210) and several browser windows.
- One full rehearsal.

**Done when**

- The rehearsal runs on time without surprises.

#### FF-613 Apply for Riot's production API key

**Backlog** · Size **M** · **P2** · Owner: **project manager** 👤 · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-613%22+in%3Atitle)

> As the team, we want a production key so that we can use Riot's API and Riot Sign-On for real players.

**What to build**

- Update the application deck with the live site, then submit through the Riot Developer Portal.

**Done when**

- The application is submitted.

**Depends on:** [FF-607 Terraform: servers, deploys and HTTPS](#ff-607-terraform-servers-deploys-and-https), [FF-610 Terms, Privacy Policy and the Riot notice](#ff-610-terms-privacy-policy-and-the-riot-notice)

**Blocks:** [FF-614](#ff-614-real-riot-sign-on-client), [FF-615](#ff-615-match-data-from-riots-api)

#### FF-616 Admin tools

**Backlog** · Size **M** · **P3** · Owner: anyone · `gateway` `auth` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-616%22+in%3Atitle)

> As a project manager, I want to delete a user's data, force a re-sync or block a user so that I can handle requests and abuse.

**What to build**

- Admin-only endpoints under /api/admin that call DeleteAccount and SyncPlayer, plus a blocked flag on users.
- Blocking a player also closes their live WebSocket, as deleting an account does (the Gateway's `SessionCloser.closeUser`).

**Done when**

- Each endpoint works for admins and returns 403 for everyone else.

**Depends on:** [FF-602 Admin role and a private status page](#ff-602-admin-role-and-a-private-status-page)

#### FF-617 Usage numbers

**Backlog** · Size **S** · **P3** · Owner: anyone · `infra` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-617%22+in%3Atitle)

> As a project manager, I want usage numbers so that I can report to the club and to Riot.

**What to build**

- Saved queries or a CloudWatch dashboard: users, linked accounts, quizzes per day, sync failures and Riot 429s.

**Done when**

- The numbers can be pulled in under a minute.

#### FF-618 Invite-only live site until Riot approves us

**Sprint 4** · Size **S** · **P1** · Owner: anyone · `gateway` `auth` `security` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-618%22+in%3Atitle)

> As the team, we want only invited testers on the live site before Riot approves us so that we stay within Riot's policies.

**What to build**

- An allowlist of tester emails (in Secrets Manager or config, not the repo), checked by the Gateway when APP_ENV=prod; everyone else gets a friendly "FriendlyFire is invite-only for now" page.
- Admins can always sign in.
- One setting turns the allowlist off once Riot approves the production key.
- Only verified emails count as on the list.

**Done when**

- An unlisted account sees the invite-only page and can't call any API (test).
- A listed tester can play normally.

**Depends on:** [FF-103 Check sign-in on every Gateway request](#ff-103-check-sign-in-on-every-gateway-request), [FF-602 Admin role and a private status page](#ff-602-admin-role-and-a-private-status-page)

#### FF-619 Production logs and alerts

**Sprint 4** · Size **S** · **P1** · Owner: anyone · `infra` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-619%22+in%3Atitle)

> As the team, we want every service's logs in one place and an alert on errors so that we can fix problems during demo week quickly.

**What to build**

- Every service logs structured JSON with a request ID that the Gateway creates and passes on in gRPC metadata.
- Docker's awslogs driver sends each container's logs to CloudWatch, one log group per service, with 14-day retention.
- A CloudWatch alarm emails the project managers when errors spike.

**Done when**

- One request can be followed across services in CloudWatch by its request ID.
- A forced error triggers the alarm email.

**Depends on:** [FF-607 Terraform: servers, deploys and HTTPS](#ff-607-terraform-servers-deploys-and-https)

#### FF-620 Load test with 30 simulated players

**Backlog** · Size **M** · **P3** · Owner: anyone · `e2e` · [issue](https://github.com/SaswatM-62/friendlyfire/issues?q=is%3Aissue+%22FF-620%22+in%3Atitle)

> As the team, we want to know how many players the app handles so that the Riot application quotes real numbers.

**What to build**

- A k6 script simulating rooms of 4–8 players (sign-in token, join, STOMP answers) up to about 30 concurrent players, using offline match data.
- Record response times, errors and CPU/memory per service.

**Done when**

- A short report in docs/load-test.md with the results.

**Depends on:** [FF-607 Terraform: servers, deploys and HTTPS](#ff-607-terraform-servers-deploys-and-https)

[↑ Back to contents](#contents)
