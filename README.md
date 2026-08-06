# PickleOps — The Pickleball Social

Club pickleball operations in one product: sessions, ladders, Glicko-2 ratings, and payments — a Next.js web app for organizers plus a React Native iOS client shipped to the App Store and maintained through **21 releases in five months**.

**[Download on the App Store](https://apps.apple.com/us/app/the-pickleball-social/id6759585852)** · **[Live site](https://pickleball.zubairmuwwakil.com)** · **[Full case study](https://zubairmuwwakil.com/projects/pickleops/)**

---

### Why there's no code in this repository

PickleOps is in production with real users, DUPR single sign-on, and payments. The application repository is private and stays that way — its git history contains credentials. Rather than publish a sanitized fork that drifts out of date, this repository documents the architecture, the hard problems, and the decisions behind them. The product itself is on the App Store if you want to see it running.

---

## What it does

Clubs run sessions, ladders, and player ratings on spreadsheets and group chats. Organizers lose evenings to admin, and ratings drift out of date.

PickleOps replaces that with a single workflow an organizer can run live, on a court, in minutes: **create a session → mark attendance → generate groups → generate matches → enter scores → finalize.**

- **Roster management**, including inactive players
- **Attendance** that changes every session and feeds grouping
- **Balanced grouping** — players clustered by rating similarity, which reduces blowouts
- **Match generation** that stays consistent across groups of different sizes
- **Score entry** that works on courts with no signal
- **Ratings with an audit trail** — before, after, and delta for every change

The design goal was a system fast enough to use during a live session that still enforces correctness like a production app.

## Stack

| Layer | Technology |
|---|---|
| Web | Next.js (App Router), React, TypeScript, Tailwind |
| Mobile | React Native, iOS (App Store) |
| Data | PostgreSQL, Prisma |
| Validation | Zod |

## Engineering highlights

### Offline-first sync with version-based conflict resolution

Indoor facilities put concrete and steel between the player and the nearest tower; outdoor courts are often in parks at the edge of coverage. The moment someone needs to record a score is reliably the moment they have the least connectivity. That makes offline capability a correctness requirement, not a nice-to-have — if a score can't be entered without a connection, the organizer writes it on paper and the spreadsheet the app was supposed to replace comes right back.

Offline-first here is a data model decision rather than a caching decision. A cache works for data you only read; it falls apart the moment the offline user is *writing*, because now two sources of truth exist and something has to decide which wins. Two people can both have the app open, both record a result for the same match, and both be offline while doing it.

Last-write-wins is worse than it sounds in that scenario: "last" means whichever device happened to reconnect second, which has nothing to do with which entry is correct. The data never looks obviously broken — it's just quietly wrong until a ladder standing looks off weeks later.

The approach that held up attaches a **version to each record** and requires writes to declare which version they were based on:

```
if incoming.baseVersion == current.version:
    apply, bump version
else:
    conflict — resolve deliberately, don't just overwrite
```

That's optimistic concurrency control moved out to the client. It doesn't buy automatic correctness; it buys the ability to *know* when two edits disagree, which is the prerequisite for handling them sensibly. Detection first, policy second.

The flush queue has to be replay-safe on top of that. Connectivity returns in fits, and a client can't distinguish "the server never got it" from "the server got it and the reply was lost" — so it retries, and any write that isn't safe to apply twice will be applied twice. Every queued operation carries a stable identity assigned **at creation time on the device**, not at send time, so the server can recognize a replay and ignore it. Retries are the normal case in this environment, not the exceptional one.

Longer write-up: [Why scorekeeping had to work with no signal](https://zubairmuwwakil.com/blog/offline-first-sync-on-a-pickleball-court/).

### Atomic match finalization

Finalizing a match is the one irreversible action in the system: it applies rating changes. Applying them twice corrupts every rating downstream, and there are three realistic ways that happens during a live session — an organizer double-taps finalize, a flaky connection retries the request, or two devices finalize the same match at once.

Finalization is therefore treated as a critical section. Verify scores exist, verify the match isn't already finalized, then update ratings, write rating snapshots, and set `finalizedAt` — **all in a single transaction**. Putting the already-finalized check and the rating write inside one transaction boundary is what closes all three failure modes: duplicate finalize clicks, retried requests, and race conditions during a live session.

### Glicko-2 ratings with standings history

Glicko-2 was chosen over plain Elo for a reason specific to drop-in club play: it adds a **rating deviation** (how confident the system is in a rating) and a **volatility** term (how erratic a player's results are). Someone can miss six weeks and come back. Plain Elo treats their stale rating as gospel; Glicko-2 widens the uncertainty and lets the rating correct faster.

The schema was designed for auditability rather than just current state. Instead of storing only a player's rating, the system writes **rating snapshots** — `RatingSnapshot(before, after, delta, matchId?, sessionId)`. That turns "why did my rating change?" into an answerable question, and leaves room for player history, trend charts, and analytics without a migration.

The rating engine itself is a pure function with no I/O, which is what makes it testable and reasonable to explain.

### DUPR single sign-on with opt-in match write-back

DUPR is the external rating system players already have an account in, so PickleOps authenticates against it through a WebView rather than asking them to maintain a second identity. Matches can then be written back to DUPR on an **opt-in** basis, keeping external ratings in sync without manual entry.

Opt-in is the load-bearing word. Write-back mutates a record the player owns on a third-party service, so it's a per-player choice rather than a default — silently pushing club results into someone's public rating isn't a decision the app gets to make for them.

### Bluetooth proximity discovery behind consent gates

The people you want in a match are usually standing on the same court already. Bluetooth proximity discovery surfaces nearby players so they can be invited directly.

Proximity is location-adjacent data, so discovery sits behind **explicit consent gates** before anyone joins a match. Being physically near a court is not consent to be added to it.

## Architecture notes

**Normalized many-to-many modelling for doubles.** Matches and teams use a join table — `MatchTeamMember(matchId, playerId, team)` — rather than `team1Player1Id / team1Player2Id / …` columns. It avoids awkward wide rows and simplifies match generation and querying across any match format.

**Pure business logic separated from I/O.** The Glicko-2 rating engine, the grouping strategy, and the match-generation formats each live in their own module as pure functions. Easier to test, easier to reason about, easier to change independently of the database.

## Production deployment and migrations

Deploying surfaced the class of problem you only hit in production: Prisma schema drift against the production database, required column additions on tables that already had rows, and migration execution at build time.

The sequence that worked: make migration-safe changes first (nullable where needed), apply migrations via `prisma migrate deploy` in the build pipeline, then backfill and tighten constraints once it was safe to do so.

## Screenshots

App Store screenshots go here.

> **Where to add them:** drop the image files in `docs/screenshots/` in this repository, then uncomment the block below and adjust the filenames. Keep them at App Store dimensions (6.7" iPhone) so they render sharp on GitHub.

<!--
| Session dashboard | Match scoring | Ratings history |
|---|---|---|
| ![Session dashboard](docs/screenshots/session-dashboard.png) | ![Match scoring](docs/screenshots/match-scoring.png) | ![Ratings history](docs/screenshots/ratings-history.png) |
-->

## What's next

- Better group balancing — skill clustering first, then equalize group sizes
- Support for group sizes 4/5/6 with correct round-robin templates and consistent ordering by rating
- A session summary dashboard: matches played, rating movers, attendance stats
- Player profile history: rating trend, match history, win/loss over time
- Automated tests for the rating and match-generation logic

---

Built by **[Zubair Muwwakil](https://zubairmuwwakil.com)** — full-stack software engineer.
[Case study](https://zubairmuwwakil.com/projects/pickleops/) · [GitHub](https://github.com/zubairmuwwakil) · [LinkedIn](https://www.linkedin.com/in/zubairmuwwakil/)
