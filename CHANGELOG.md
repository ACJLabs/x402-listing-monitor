# Changelog

Customer-facing release notes for the hosted x402 Bazaar Listing Monitor service.

## 2026-08-08 — only one poll runs at a time

- **`POST /poll` answers `409 {"status":"already_running"}` when a poll is already in progress**, and
  does no work. Previously two overlapping polls could each detect the same change and each send you a
  webhook for it, so a single listing drop could arrive twice. Now it arrives once.
- The six-hourly cron takes the same lock, so a manual poll that overlaps a scheduled one is skipped
  rather than duplicated — and a scheduled poll can no longer overlap the previous one.
- Nothing else changes: the `200` response is the same three counts, and `GET /status` is unaffected.

## 2026-08-08 — `POST /poll` now returns counts only

- **`POST /poll` no longer reports per-seller detail.** It used to return an entry per registered seller
  carrying that seller's `sellerId` and `payTo`. The endpoint is unauthenticated, so that made every
  seller's identifiers readable by anyone. It now answers `{"polled":N,"ok":N,"failed":N}` and nothing
  else. **This is a breaking change if you were reading the `outcomes` array.**
- **Read your own state with `GET /status`**, which is what it is for. Nothing about what the poll does,
  what it records, or which alerts it sends has changed — only what the trigger endpoint reports back.
- Note that `sellerId` + `payTo` was never authentication and is not treated as a secret: `payTo` is a
  public on-chain address that appears in the discovery catalog. `GET /status` returns a diff against
  that public catalog and never echoes your `alertEmail` or `alertWebhookUrl`.

## 2026-08-07 — "still missing" now reaches resources that were already missing

- **The alert is per miss streak, not per counter value.** "Still missing" previously fired only on the
  *third* consecutive miss exactly. A resource that was already past three consecutive misses could
  therefore never raise it — it stayed silent indefinitely rather than alerting late. It now fires on the
  first poll at which a resource has been missing for three **or more** consecutive polls.
- **If your resource has been missing for a while, you get one alert on the next poll.** Once only — it
  still does not repeat every six hours while the resource stays missing.
- **Recovery re-arms it.** If a resource recovers and later drops out of the catalog again, that is a new
  streak and it alerts again.
- `GET /status` continues to report the current status and consecutive-miss count at any time.

## 2026-08-07 — "still missing" is now a free-tier alert

- **"Still missing" moved to the free tier.** If a registered resource is absent from the discovery
  catalog for three consecutive polls, you now get that alert on the free plan. Previously the free plan
  only detected a resource *dropping out* of the catalog and *recovering* — both of which require the
  resource to have been listed at some point, so a resource that was never listed produced no alert at
  all.
- The alert fires **once** per miss streak, not every six hours while the resource stays missing. The
  live count is always readable from `GET /status`.
- As first shipped, it fired on the third consecutive miss specifically, which left resources that were
  already past three misses unable to raise it at all — corrected the same day, see the entry above.
- `payTo` mismatch and catalog quality/rank-drop detection remain paid-tier.

## 2026-08-07 — webhook delivery and a self-serve status endpoint

- **Webhook alert delivery.** Register an `https` `alertWebhookUrl` and alerts on your plan are `POST`ed
  to it as JSON when a check produces one. `GET /status` shows whether each alert was delivered.
  Redirects are not followed and failed deliveries are not retried.
- **`GET /status?sellerId=&payTo=`.** Read your own current status without registering any contact:
  every resource you registered with its status, consecutive-miss count and last-checked timestamp,
  plus your recent alerts. Both parameters must match your registration.
- Webhook targets must be public `https` hosts: IP literals, loopback, `.internal`/`.local`, and URLs
  carrying credentials are rejected at registration.
- Both contact fields remain optional — existing registrations are unaffected.

Still not enabled: email alerts. `alertEmail` is stored and nothing is sent to it.

## 2026-08-02 — first release

- Scheduled listing-health monitoring: register a `payTo` address and up to 200 resource URLs; a poll
  every 6 hours diffs them against Coinbase CDP's public Bazaar discovery catalog.
- Drop and recovery detection on the free tier, with a durable timestamped history of every observed
  state change.
- MCP server at `https://x402-listing-monitor.acjlabs.com/mcp` exposing `check_listing_health` for
  on-demand checks — no signup or API key required.
- HTTP API: `POST /register`, `POST /poll`, `GET /health`, with per-IP rate limiting on the write
  routes.
- Listed on the official MCP registry as `com.acjlabs/x402-listing-monitor`.

Known limitation at the time of this release: outbound alert delivery (email/webhook) was not enabled.
State changes were detected and persisted only. (Webhook delivery shipped 2026-08-07, above.)
