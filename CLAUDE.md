# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A small Node.js / Express web app that tracks shipping packages for a fixed set of users. For each user, it:

1. Reads tracking rows from a local MySQL `packages` table.
2. Drives a real browser (Playwright) against UPS / FedEx / USPS / Amazon tracking pages and scrapes status text via per-carrier CSS selectors.
3. Scans the user's Gmail inbox via the Gmail API for shipping-related messages, regex-extracts tracking numbers, and inserts them as "suggested" packages the user can accept or reject.

There is no test runner, no linter, no build step, and no TypeScript.

## Running it

```bash
npm install
npx nodemon app.js   # or: node app.js
```

The server listens on `appConfig.port` and binds `0.0.0.0`. There is no `npm start` — `package.json` only defines a placeholder `test` script.

### Required local files (all gitignored)

- `config.js` — exports `{ host, user, password, database, port, environment }`. `environment === 'mac'` switches Playwright to WebKit; otherwise it launches Chromium from `/usr/bin/chromium-browser` (see `app.js:192`).
- `credentials.json` — Google OAuth web client credentials (`web.client_id`, `web.client_secret`, `web.redirect_uris`). Loaded by `gmail.js:38`.
- `token.json` — created on first OAuth flow. **Keyed by userName** (`JSON.parse(token)[userName]` at `gmail.js:210`), so the file holds tokens for multiple users at once.

The OAuth redirect lands on `GET /oauthcallback`, which currently just logs the query.

## Database & migrations

MySQL, single table `packages` with composite PK `(userName, trackingId)`. Migrations use the `mysql-migrations` package and live in `migrations/` with `up`/`down` SQL strings.

```bash
node migration.js up      # apply pending migrations
node migration.js down    # roll back the most recent
node migration.js create <name>   # scaffold a new migration file
```

`migrations/1608099500286_create_table_packages.js` seeds two hardcoded `'leo'` packages — be aware when running migrations against a fresh DB.

### `active` column is a state enum, not a boolean

Despite the name, code paths depend on four distinct values:

- `1` — active package, shown on the user's results page.
- `0` — soft-deleted by the user via `/removePackage`.
- `3` — suggestion rejected via `/u/:userName/rejectSuggestedPackage/:trackingId`.
- `NULL` — unprocessed suggestion freshly inserted by the Gmail scan; surfaced on `/u/:userName/suggestedPackages`.

The `1608777556500_make_active_default_null.js` migration intentionally drops the `DEFAULT 1` so that Gmail-suggested rows land as `NULL`.

## Architecture

The whole app is three top-level files plus EJS views.

### `app.js` — Express server, all routes, all scraping

Holds the singleton `mysql.createConnection`, every route handler, and the Playwright scraper. Important pieces:

- `GET /u/:userName` is the main entry. It (a) kicks off `suggestNewPackages(userName)` from `gmail.js` as a fire-and-forget side effect, (b) `SELECT`s active rows, (c) runs `checkPackage` for each in parallel via `Promise.all`, (d) counts `active IS NULL` rows for the "suggested packages" badge, and (e) renders `results.ejs`. The Gmail call and the SELECT race; the rendered count may lag the Gmail scan by one page load.
- `checkPackage(package, carrier)` (`app.js:191`) launches a fresh browser **per package**, navigates, double-`waitForFunction`s on `carrier.readySelector`, then `$$eval`s `carrier.status.selector` and `carrier.details.selector`, picking the indices listed in the carrier config. Amazon is special: its "trackingId" is the full URL from the email, so `url = trackingId` rather than `carrier.url + trackingId`.
- `identifyCarrier(trackingId)` iterates every `carrierConfigs[*].patterns` and returns the last matching carrier name (or `''`). Used by `/addPackage` and the `TrackingInfo` constructor.
- SQL is built with template literals + `mysql.escape(...)` on each interpolated value. Keep that pattern when adding queries — don't concatenate raw user input. `sanitize()` only lowercases.

### `gmail.js` — Gmail scan → DB insert

Exports `suggestNewPackages(userName)`. Maintains its **own** `mysql.createConnection` separate from `app.js`'s. Flow:

1. Read `credentials.json`, build OAuth2 client, load `token.json[userName]`.
2. `gmail.users.messages.list` with `q = SEARCHTERMS` (`'{(tracking order shipped) (amazon.com tracking shipped) (fedex)}'`) and `maxResults = 5`.
3. For each message, `parseMessage` it and run `findTrackingNumber` against the plaintext or HTML body.
4. `findTrackingNumber` reuses `carrierConfigs[*].patterns` but wraps each pattern in `\D...\D` to avoid bookended-digit false matches, then strips the boundary chars. Patterns that match all-letters strings are dropped.
5. De-duplicate, then `INSERT INTO packages (userName, trackingId) VALUES ? ON DUPLICATE KEY UPDATE status = status` — so existing rows are untouched and new rows get `active = NULL`.

A side effect: every scanned email body is appended to a local `parsedEmails` log file (which `.foreverignore` excludes from forever-monitor restarts).

### `carrierConfigs.js` — single source of truth for carriers

Each entry has `name`, `url` (template — concatenated with the tracking ID), `readySelector` (used by Playwright `waitForFunction`), `status` and `details` (`{selector, index[]}` — the index array picks which matched elements to concatenate into the result), and `patterns` (regex bodies, used both for carrier ID and Gmail extraction). Adding a carrier means adding one object here; both `app.js` and `gmail.js` pick it up automatically.

### Views

EJS in `views/`, with a shared `partials/header.ejs`. The home page hardcodes two user buttons (`dana`, `leo`) — there is no general signup flow. `suggestedPackages.ejs` currently renders a hardcoded Amazon email blob inside `.packageInfo` for every row (placeholder content, not dynamic).

## Conventions worth preserving

- All MySQL interpolation goes through `mysql.escape(...)`. The codebase has no ORM and no parameterized-query helper.
- Carrier-specific behavior should stay declarative in `carrierConfigs.js`; avoid `if (carrier === 'ups')` branches in `app.js` / `gmail.js`. The Amazon URL-as-tracking-ID exception is the one existing carve-out.
- Gmail and the Express server each open their own MySQL connection; don't try to share a pool unless you're refactoring both.
- The `active` enum semantics above are load-bearing — don't "fix" the boolean-typed column to true/false without auditing every `WHERE active …` clause.
