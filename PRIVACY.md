# GCL — Privacy Policy

**Effective:** 16 December 2026
**Controller:** The operator of the GCL Discord bot and website (contact a moderator/admin in the Discord server, or open an issue on GitHub)

This policy explains what personal data the GCL bot and website collect, why, where it is stored, and your rights. GCL is a community project, not affiliated with the creators of Gilla.

## 1. What we collect — and why

We only collect what the Service needs to run lobbies, leaderboards, and moderation:

| Data | Source | Purpose |
|---|---|---|
| Discord user ID | your Discord account, on every command | identify your linked profile; enforce blacklists/punishments |
| Discord username/tag | your Discord account | shown next to your name on the website leaderboard |
| Gilla in-game name | typed by you in `/link` and in the Join Room form | public leaderboard identity; fairness check that joiners play as themselves |
| Kills, points, matches, rank | referee reports (`/report`, `/addpoints`) | rankings and the public leaderboard; rank is computed from points |
| Lobby records (code, referee, waitlist/check-in user IDs, reported kills, sign-in spot) | lobby commands | run check-ins fairly; show open lobbies on the website |
| Blacklist entries (user ID, reason, issuing moderator, date) | moderators | keep banned users out of linking/joining/check-in |
| Punishment records (user ID, type, reason, duration/expiry, issuer) | moderators | enforce warns/timeouts/bans; timed bans auto-lift at expiry |
| Staff records (user ID, optional note, issuer, date) | admins | grant referee-level permissions |

**We do not collect:** message content, DM content, email addresses, IP addresses (beyond what Discord and any website host inherently process), payment information, or data about anyone other than through their own Discord interactions with the bot.

## 2. What is public

The website is public. Anyone can see, for linked players: your **Gilla name**, your **Discord tag**, kills/points/matches, rank and leaderboard place, plus open-lobby codes, sign-in spots, and waitlist/check-in counts. The player API also accepts a Discord ID or Gilla name as a lookup key. Don't link a name you don't want displayed publicly.

## 3. Where data is stored

All data is stored in a single JSON file (`data/db.json`) on the machine hosting the bot and website, operated by the server owner. It is not sold, rented, or shared with advertisers or data brokers. Corrected/corrupt database backups may be retained briefly next to it for recovery.

## 4. Third parties

- **Discord** processes your account and interactions under [Discord's Privacy Policy](https://discord.com/privacy). Commands, button presses, and form submissions travel through Discord's API.
- **The website host** (if self-hosted, the operator's own server) serves pages and API responses under this policy.
- No other third-party analytics or tracking is used by the bot or website code.

## 5. Retention

- Player records (link, kills, points, matches) are kept while you remain linked, and the underlying stats are retained across an `/unlink` so re-linking the same Gilla name restores your history.
- Lobby records are kept after closing so match history isn't overwritten when a code is reused open/closed cycles; you may request deletion (see §7).
- Blacklist and punishment records are retained for enforcement history; timed punishments are marked lifted on expiry.
- **Deletion:** you can `/unlink` any time to sever the Discord↔Gilla link immediately (your name stops appearing on the leaderboard). For full erasure of your record, boss-level stats, blacklist/punishment history, or lobby appearances, contact a moderator/admin — see §7.

## 6. Security

- The bot token lives only in the operator's `.env` file (git-ignored, never committed).
- Database writes are atomic (write-temp-then-rename). If the database file is found corrupt, it is moved aside rather than silently discarded.
- Access to the host machine is limited to the operator. No system is perfectly secure; report suspected vulnerabilities via [SECURITY.md](SECURITY.md).

## 7. Your rights

Depending on where you live (e.g. GDPR/UK GDPR, CCPA/CPRA), you may have rights to access, correct, export, or delete your personal data, and to object to processing. To exercise any of these:

1. Run `/profile` in Discord to see exactly what's stored about you, or
2. Contact a moderator/admin in the server (or open a GitHub issue) asking for access/deletion.

We will verify the request against the Discord account that owns the record and respond within a reasonable time. Because the record is keyed by Discord ID, requests from a different account cannot be actioned.

## 8. Children

GCL requires users to be at least 13 and to comply with Discord's terms (see the [Terms of Service](TOS.md)). We do not knowingly collect data from children under 13; contact us if you believe otherwise and we will delete it.

## 9. Changes

Material changes to this policy will be announced in Discord and reflected here with a new effective date. Continued use of the Service after a change means you accept it.
