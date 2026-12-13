![ChatBox — animated banner](assets/banner.gif)

# ChatBox

> **© 2026 Md. Abir Hossain. All rights reserved.** ChatBox is proprietary software — no copying, modification, rewriting (in any language), hosting, rebranding, redistribution, or commercial use without the prior written permission of Md. Abir Hossain. See [LICENSE](LICENSE).

A real-time messaging PWA that brings together the best of WhatsApp, Messenger, Instagram and Snapchat — and adds what none of them have: 13 games inside your chats, Watch Together, and group games you can spectate live.

**Live demo:** https://chatbox01.pages.dev

## What's new

- Lock sync actually works now — the server table was created without the database permission (GRANT), so every sync request failed with 42501 "permission denied" and the table stayed empty. The GRANT is applied live and verified. On top of that, sync is merge-safe (a fresh device never pushes an empty row, an empty server row never wipes real locks), VISIBLE in Settings → Privacy & lock (last sync time / failure message + a "Sync now" button), and re-syncs when the app comes back to the foreground.

## Why ChatBox?

Most chat apps do one thing: messages. ChatBox is built around a different idea — a chat app should be the place where you talk, call, play and watch together, without ever leaving the conversation.

It takes the messaging ideas people already love — WhatsApp's voice calls, voice notes and disappearing messages; Messenger's reactions, replies and in-chat games; Instagram's stories; Snapchat's view-once photos — and puts them in one app. Then it adds the things the big apps don't have.

## What makes ChatBox different

- **13 games inside your chats.** Chess, Ludo, Uno, Carrom, Quiz and more — play against real people or against offline bots. The bots always try to win and never cheat; they are beatable only through their per-match form, never through mercy.
- **Watch Together.** Watch any video link together with a friend — play, pause and seek stay in exact sync on both sides.
- **Group games with live spectating.** Challenge a group member or throw an open challenge; anyone else in the group can watch the match live.
- **Message yourself, play offline.** A self-chat with bot opponents for Uno and Ludo that works fully offline — no connection needed.
- **Everything in one HTML file.** The whole app — UI, games, calls, realtime — ships as a single `index.html`. No build step, no framework.
- **Engineered for the free tier.** Realtime-first with a bounded polling fallback, so the app stays fast and quiet on Supabase's free plan instead of hammering it.

## Features

### Messaging
- 1-to-1 chats and group chats with replies, reactions, message edits, unsend, forwards, pins and starred messages
- @mentions in groups, message search, per-chat wallpaper, themes and font size
- Read receipts with blue ticks, last seen, typing indicators and online presence
- Message yourself — a personal self-chat for notes, reminders and bot games

### Voice calls
- 1-to-1 voice calls (WebRTC) and group audio calls (Cloudflare Realtime SFU)
- Push notifications for incoming calls and messages when the app is closed
- Call history and missed-call notifications

### Groups & communities
- Groups with admins, member management, group info, polls and shared pins
- Communities that bundle related groups together
- Group polls with live results and a "who voted" view

### Games
Play inside any 1-to-1 or group chat — against real people or offline bots:

**Chess · Ludo · Uno · Carrom · Quiz · Snakes & Ladders · Tic Tac Toe · Rock Paper Scissors · Checkers · Connect 4 · Memory Match · Truth or Dare**

- Group games: directed and open challenges, 10-minute invite expiry, 15-minute no-presence auto-end, max 3 pending invites per group, live spectating for other members
- Solo games: play Uno and Ludo against 3 bots in your self-chat, fully offline
- Game results are posted to the chat as system messages

### Watch Together
- Watch any web video link together — play, pause and seek sync exactly on both sides
- The minimised player keeps playing with sound; if the other person goes offline, sync pauses and your video keeps playing

### Media & privacy
- Photos, videos, documents, audio and voice notes
- Stories, view-once photos and videos, and disappearing messages with a per-chat timer
- Hide messages on this device, per-chat mute, and a notification centre
- Birthday reminders and chat streaks

### Reliability & offline
- Offline message queue — messages sent without a connection go out when you are back online
- Cached first paint — the inbox renders instantly from cache, then syncs live
- Installable PWA with a service worker; updates apply after a full restart or via the Update button

## Tech stack

- **Frontend:** single-file PWA — HTML / CSS / JavaScript, no build step, no framework
- **Backend:** Supabase — Auth, Postgres, Realtime, Storage
- **Hosting:** Cloudflare Pages
- **Calls:** WebRTC (1-to-1) + Cloudflare Realtime SFU (group audio)

## Architecture

One static file (`index.html`) talks directly to Supabase from the browser.
Realtime channels push new messages, game moves, and presence; every table is
gated by Row Level Security, so a client can only read what it is allowed to
see. When Realtime degrades, the app falls back to a bounded poll (60 s
healthy / 5 s degraded) so chats keep working without hammering the free-tier
quota. The Supabase **anon key in `index.html` is public by design** — it is
scoped by RLS; real secrets (service_role, TURN, VAPID, Brevo, Realtime app
secret) live only in the Supabase / Cloudflare dashboards, never in this repo.

The single-file shape is deliberate: zero build step, one file to deploy. As
the file grows (41,098 lines), the plan is to split it into ES modules
— app shell, chats, calls, games — behind a small build step that still ships
one deployable file, so the deploy story does not change.

## Setup

> For the owner and anyone with prior written permission only. These steps grant no right to copy, host, or reuse ChatBox — see [LICENSE](LICENSE).

```bash
git clone https://github.com/hossainabirdev/ChatBox.git
cd ChatBox
# serve statically — any static server works, e.g.:
npx serve .
# open http://localhost:3000
```

Backend (one-time, in your own Supabase project):

1. Create a Supabase project; note the project URL and anon key.
2. **No new SQL for the database record.** `supabase-v175.sql` is prepared, not applied — it records the database state and the two Edge Function redeploys (verify-and-reset REQUIRED for PIN reset, request-recovery-code optional). If you are setting the backend up from scratch,
   run the check-first queries in `supabase-v172.sql` first, then run one
   section at a time — the file's header notes which sections are done,
   stopped, or must not be run.
3. Set the server secrets listed in `.env.example` — in the dashboards, not
   in the repo (see `DEPLOY_GUIDE.md`).
4. In `index.html`, replace the Supabase project URL / anon key with yours.

## Folder structure

```
.
├── index.html            # the whole app
├── sw.js                 # service worker — offline shell + push
├── manifest.json         # PWA manifest
├── logo.png  icon-*.png  # app icons
├── favicon.svg
├── chatbox-call-doodle-bg.jpg
├── _headers              # Cloudflare Pages headers
├── supabase-v172.sql     # backend migration (partially run live 20 Nov 2026 — see its header for done/stopped/must-not-run)
├── supabase-v175.sql     # database record — PREPARED, not applied; no new SQL (see its §2); Edge Function redeploys in §3
├── supabase-v179.sql     # lock sync table (chatbox_lock_state, RLS owner-only)
├── supabase-v180.sql     # GRANT fix for the lock sync table
├── assets/banner.gif     # README banner
├── README.md
├── DEPLOY_GUIDE.md       # Cloudflare deploy + GitHub push steps
├── .env.example          # secret names only — never real values
├── LICENSE               # ChatBox Proprietary License — all rights reserved
└── COPYRIGHT             # Copyright (c) 2026 Md. Abir Hossain
```

## License

ChatBox is designed, built and owned by **Md. Abir Hossain**. **Copyright © 2026 Md. Abir Hossain — all rights reserved.**

ChatBox is **proprietary software; no open-source license is granted.** Viewing this repository on GitHub, or using the official hosted app as an end user, grants no right to reuse the code. Without the prior written permission of Md. Abir Hossain, you may **not**:

- copy, reproduce, or clone-for-reuse this software or any part of it;
- modify, adapt, translate, port, or rewrite it — including rewriting it in another programming language, framework, or platform, or recreating it as a derivative or clone;
- host, deploy, publish, mirror, distribute, or redistribute it, free or paid;
- rebrand or rename it, or present it (or any derivative) as your own work;
- remove or alter any copyright notice, attribution, watermark, or fingerprint;
- sell it, charge for it, or use it commercially or to generate revenue in any way;
- use it to train, fine-tune, or evaluate any machine-learning or AI model.

ChatBox is protected under the **Copyright Act, 2023 of Bangladesh (Act No. 34 of 2023)** and the **Berne Convention**. Unauthorized use is copyright infringement and may lead to takedown notices and legal action. Full terms: [LICENSE](LICENSE) and [COPYRIGHT](COPYRIGHT). Permission requests: [github.com/hossainabirdev](https://github.com/hossainabirdev) · hossainabirdev@gmail.com.
