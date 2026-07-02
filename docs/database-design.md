# EV Charging Price Tracker — Database Design

Status: v1 schema agreed (2026-07-02). Backend stack: .NET / EF Core / PostgreSQL.

## Decisions log

| Topic | Decision |
|---|---|
| Data sources | Crowdsourced-first, supplemented by scraping/APIs. Station base map imported from NREL AFDC. |
| Price storage | Append-only raw observations + materialized `CurrentPrice` table. Full price history kept forever in a plain table (TimescaleDB/partitioning only if it hurts later). |
| DB engine | PostgreSQL + PostGIS (Npgsql EF Core provider). |
| Granularity | Station (site) → Charger (EVSE) → Connector. Price reports target Charger + optional power tier (`MaxKw`). |
| Price shape | Parent `PriceReport` (the sighting event) → many `PriceLine` rows (one per component: Energy, Session, Idle, …). |
| Users | ASP.NET Core Identity + domain `UserProfile` with a simple trust score. Confirm/flag votes on reports. No gamification in v1. |
| Map pin | Shows current ¢/kWh + session fee for the fastest tier matching the user's connector/speed filter. `CurrentPrice` stays per-tier; rollup happens in the query. TOU display is a later read-time preference. |
| External IDs | `StationExternalId` table `(Source, ExternalId)` — supports AFDC now, OpenChargeMap / network APIs later. |
| User-added stations | Allowed, with a ~150 m proximity check first. New stations start `Unverified`; dedup via `MergedIntoStationId`. |
| Sync conflicts | User edits win. Per-field override markers on Station; the AFDC sync only updates non-overridden fields. |
| Charger status (broken/busy) | Out of scope for v1. |
| Currency/region | US-only, but `Currency` (char 3, default `USD`) stored on every `PriceLine`; `Country` on Station. |

## Entities

### Reference / map data

**Network** — ChargePoint, EVgo, Tesla, Electrify America, independent…
- `Id`, `Name`, `WebsiteUrl?`

**Station** — a physical site.
- `Id`, `NetworkId?`, `Name`
- Address fields, `Country` (default `US`)
- `Location` — PostGIS `geography(Point, 4326)`, GIST index (drives "chargers near me")
- `Status` — `Active | Unverified | Closed | Merged`
- `MergedIntoStationId?` — set when deduped into another station
- `CreatedByUserId?` — null for imported stations
- `OverriddenFields` — `jsonb` array of field names a user has edited; sync skips these
- `CreatedAt`, `UpdatedAt`

**StationExternalId** — maps our stations to source systems for re-sync and dedup.
- `Id`, `StationId`, `Source` (`Afdc | OpenChargeMap | …`), `ExternalId`, `LastSyncedAt`
- Unique index on `(Source, ExternalId)`

**Charger** — one physical EVSE unit at a station.
- `Id`, `StationId`, `NetworkUnitId?` (the network's own label, e.g. "CP-2043-1")

**Connector** — a plug on a charger.
- `Id`, `ChargerId`, `PlugType` (`Nacs | Ccs1 | J1772 | Chademo`), `MaxKw`

### Price data

**PriceReport** — one sighting event (append-only).
- `Id`, `ChargerId`, `MaxKw?` — optional power-tier qualifier (prices usually vary by tier, not by unit)
- `UserId?` — null when `Source` is a scraper/sync
- `Source` — `UserReport | AfdcSync | NetworkApi | …`
- `ObservedAt`, `CreatedAt`
- `ConfirmCount`, `FlagCount` — denormalized from `ReportVote`
- Index: `(ChargerId, ObservedAt DESC)`

**PriceLine** — one price component within a report.
- `Id`, `PriceReportId`
- `Component` — `Energy | Time | Session | Idle | Parking`
- `Unit` — `PerKwh | PerMin | Flat`
- `Amount` — `decimal`, `Currency` — char(3), default `USD`

Example: "$0.43/kWh + $1 session fee, 40¢/min idle" → one `PriceReport` with three `PriceLine` rows.

**CurrentPrice** — materialized "latest trusted price", updated when a trusted report lands.
- Key: `(ChargerId, MaxKw, Component)` — `MaxKw` is `NOT NULL DEFAULT 0`, where 0 means "tier unspecified" (Postgres PKs can't contain nulls)
- `Unit`, `Amount`, `Currency`, `SourceReportId`, `EffectiveAt`

Map query: filter stations by PostGIS radius → join chargers/connectors matching the user's plug/speed filter → pick the fastest matching tier's `Energy` (+ `Session`) rows from `CurrentPrice`.

### Users & trust

**AspNet Identity tables** — standard, via EF. Email+password now; Google/Apple later.

**UserProfile** — domain-side user data, references the Identity user id.
- `UserId`, `DisplayName`, `TrustScore`, `ReportCount`, `CreatedAt`

**ReportVote** — confirm/flag on a whole report (a person confirms the whole sign, not one line).
- `PriceReportId`, `UserId`, `Vote` (`Confirm | Flag`), `CreatedAt`
- Unique on `(PriceReportId, UserId)`

## Deferred (explicitly not v1)

- **RatePlan / time-of-use windows** — derived later by clustering observations by hour/day; `PriceReport.ObservedAt` history is the input, so no schema change needed.
- **Charger operational status** (broken/busy) — natural later fit as an optional field on `PriceReport` + status-only reports.
- **TimescaleDB / partitioning** for `PriceReport` — only when volume demands it.
- **Multi-currency comparison, gamification (points/badges), amenities.**

## Open questions for next session

1. API layer shape (minimal APIs vs controllers), project layout, EF migrations setup.
2. AFDC sync job design: matching rules, how `Unverified` user stations get confirmed by a later sync match.
3. Trust rules: what makes a report "trusted" enough to update `CurrentPrice` (trust score threshold? confirm count?).
