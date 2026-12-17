<div align="center">

# 🏆 GCL — Gilla Comp Leagues

**Referee-run competitive Gilla, scored in Discord. Kill → Rank Up → Repeat.**

A Discord bot + companion website that tracks competitive Gilla matches: referee-opened lobbies,
verified check-ins, kill reporting, an escalating rank ladder, and a live public leaderboard.

[![Node](https://img.shields.io/badge/Node-%3E%3D18-339933?logo=node.js&logoColor=white)](#)
[![Discord.js](https://img.shields.io/badge/discord.js-v14-5865F2?logo=discord&logoColor=white)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[How to play](#-how-it-works) · [Commands](#-commands) · [Setup](#-setup) · [Terms of Service](TOS.md) · [Privacy Policy](PRIVACY.md)

</div>

> ℹ️ GCL is a community project and is **not affiliated with the creators of Gilla**.

---

## ✨ Features

- **Referee-run lobbies** — referees open a room with a sign-in spot and ping role; the bot announces the code in the assigned channel with a **Join Room** button
- **Verified joins** — pressing *Join Room* opens a form asking for your in-game username, which must match your linked Gilla name (no playing under someone else's name), then sends you to the referee's sign-in spot
- **Live website** — open-lobby count, live servers, searchable/sortable leaderboard, rank ladder, and per-player cards update seconds after Discord reports land
- **Escalating ranks** — every tier costs roughly double the last, from Bronze (50) to Champion (6,500 points), auto-calculated from referee-reported kills
- **Full moderation suite** — blacklist, timed timeouts/bans (auto-lifting), kicks, warns, rank resets, staff management
- **Zero in-game bot required** — everything runs through Discord slash commands, buttons and forms

## 🎮 How it works

1. **Link** — `/link username:<your exact Gilla name>` links your Discord account to your Gilla profile instantly.
2. **Lobby opens** — a referee runs `/lobby action:open` with a room code, a sign-in spot, and a role to ping. The bot announces it in the assigned channel (and on the website, which shows how many lobbies are open).
3. **Join & sign in** — press **Join Room**, type your in-game username in the pop-up (must match your linked name), then stand at the sign-in spot the bot tells you and wait.
4. **Check-in** — the referee runs `/checkin`. Head to the centre of the lobby and **always vote for 1 monster**.
5. **Play & climb** — the referee reports your kills *and how long they took* with `/report`. Points are pace-scaled: kills landed in ≤10s each earn **3×**, ≤20s **2×**, ≤45s **1×**, slower **0** — the killer has to kill quick. Re-running `/report` corrects the previous total. Points land instantly on the website.
6. **Close** — `/lobby action:close` finalises the match and banks a match played for everyone checked in.

## 🤖 Commands

**Players:** `/link` · `/unlink` · `/join` · `/profile` · `/leaderboard` · `/servers` · `/rank`

**Referees:** `/lobby open|close|list` · `/setstand` · `/waitlist` · `/checkin` · `/report` · `/removewaitlist` · `/transferref`

**Moderators:** `/blacklist` · `/punish` (timeout / timed ban / kick / warn) · `/unpunish` · `/announce`

**Admins:** `/resetrank` · `/addpoints` · `/addstaff` · `/removestaff` · `/stafflist`

Full list with options: see the [Commands page](public/commands.html) on the website (`npm run web`).

## ⭐ Rank ladder

Points are pace-scaled from referee-verified kills (fast kills earn up to 3×, slow kills 0 — see [How it works](#-how-it-works)). Higher tiers cost far more than the ones below:

| Rank | Points | | Rank | Points |
|---|---|---|---|---|
| Unranked | 0 | | Diamond | 1,500 |
| Bronze | 50 | | Master | 2,600 |
| Silver | 150 | | Grandmaster | 4,200 |
| Gold | 400 | | **Champion** | **6,500** |
| Platinum | 800 | | | |

Edit thresholds any time in `RANKS` in [`src/store.js`](src/store.js) — the bot and website both read them live.

## 🚀 Setup

**Requirements:** Node.js 18+, a Discord application/bot.

```powershell
npm install
copy .env.example .env   # fill in your values (see below)
npm run bot              # terminal 1 — the Discord bot
npm run web              # terminal 2 — website on http://localhost:3000
```

1. Create the bot at [discord.com/developers](https://discord.com/developers/versions) → **Bot**
   → reset/copy the token, and enable the **Server Members intent**.
2. Invite it with the `bot` and `applications.commands` scopes. It needs *View/Send Messages*,
   *Embed Links*, and *Manage Roles* (bot role above the linked/staff roles) in your server.
3. Fill in `.env`:

| Variable | What it is |
|---|---|
| `DISCORD_TOKEN` | Your bot token (never commit this) |
| `GUILD_ID` | Server the commands register in (instant, vs. up-to-an-hour globally) |
| `ANNOUNCE_CHANNEL_ID` | Channel lobby announcements are posted to |
| `SERVER_PING_ROLE_ID` | Default role pinged when a lobby opens |
| `LINKED_ROLE_ID` / `REFEREE_ROLE_ID` / `STAFF_ROLE_ID` | Roles granted by linking / referee access / staff |
| `REFEREE_IDS` / `ADMIN_IDS` | Comma-separated Discord user IDs as a fallback/extra grant |
| `DISCORD_INVITE_URL` | Shown on the website's Discord buttons |
| `PORT` | Website port (default 3000) |

> The bot and website must run on the same machine/host — they share `data/db.json`, which is
> how kills reported in Discord appear on the site instantly. Keep the bot process running
> 24/7: lobby announcements, join forms and timed-ban lifts only happen while it's online.

## 🌐 Website & API

Pages: Front page · Leaderboard · Servers (live lobbies + sign-in spots) · Rank ladder ·
How to play · Commands · Player cards. No build step and no extra dependencies.

```text
GET /api/stats                          totals + open-lobby count + current leader
GET /api/servers                        open lobbies (code, sign-in spot, counts)
GET /api/leaderboard?q=&rank=&sort=&page=&limit=
GET /api/player/<discordId|gillaName>   full player card incl. rank progress
GET /api/ranks                          the ladder
GET /api/config                         public config (Discord invite)
```

Deploy `src/web.js` behind any reverse proxy (or serve `public/` anywhere that can reach the
same host). For real scale, swap the JSON store in `src/store.js` for SQLite/Postgres keeping
the same function signatures.

## 🛡️ Moderation & fairness

Referee and moderator decisions are final during an event, but appealable afterwards — see the
[Terms of Service](TOS.md). Blacklisted users cannot link, join, or be checked in. Timed bans
lift automatically; punishments and blacklist entries record a reason and the issuing moderator.

## 🧪 Tests

```powershell
npm test   # store smoke test + full bot flow test (mocked Discord interactions)
```

## 📁 Project layout

```text
src/bot.js      Discord bot — all commands, lobby flow, moderation, punishments
src/store.js    shared JSON store + rank ladder (used by bot and website)
src/web.js      website server + public API
public/         the website (multi-page, no build step)
test/           smoke + bot flow tests
data/db.json    runtime data (git-ignored — created on first run)
```

## 📄 Legal

- [Terms of Service](TOS.md) — rules for playing, referee authority, bans & appeals
- [Privacy Policy](PRIVACY.md) — what data the bot stores, why, and how to get it deleted
- [Security Policy](SECURITY.md) — how to report a vulnerability
- [MIT License](LICENSE)

Questions or appeals: open an issue or contact a moderator in the Discord server.
