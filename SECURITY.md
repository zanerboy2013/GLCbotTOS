# Security Policy

## Reporting a vulnerability

Please report security issues **privately** — open a GitHub issue marked as a security
report, or message an admin in the Discord server. Please do **not** open a public issue
with exploit details, and do not test exploits against other players' accounts.

Include: what you found, how to reproduce it, and the impact you believe it has
(e.g. point/rank manipulation, privilege escalation to staff commands, data exposure).

## Scope notes

- The bot token in `.env` is the crown jewel: never commit it, paste it in issues, or share it. If it ever leaks, reset it in the developer portal immediately.
- The website/API is read-only over the shared database; write access happens only through bot commands. Reports about being able to write data without Discord auth are especially welcome.
- Referee/mod permission bypasses (running a restricted command without the role/staff grant) are in scope.

We aim to acknowledge reports within a few days and fix confirmed issues promptly.
