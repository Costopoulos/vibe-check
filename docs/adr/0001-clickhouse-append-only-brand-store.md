# ClickHouse, append-only, is the brand store

Brand home Files, Proposals and Retrieval log events all live in ClickHouse, not in a git repo and not in Postgres. Every edit to a File inserts a new immutable Version row in `file_versions`; the current File is the latest Version per `(brand, path)` (`argMax`). Proposals are recorded as status events in `proposal_events`. Agent reads and brand-police scores go to `events`. Assets (logos, fonts, images) live on local disk under `data/assets/` and move to S3 later; ClickHouse only stores their paths.

## Considered options

- **Git repo per Brand** (the original vision): history for free, but it ties the app to a disk and makes deployment and concurrent writes awkward.
- **Postgres (Neon) for Files + ClickHouse for events**: the textbook split, but two stores for a hackathon and weaker partner-tech story.
- **ClickHouse for everything (chosen)**: Files are tiny and low-volume, and they never need in-place updates if every edit is a new row, which avoids ClickHouse's weak spot (mutations, no transactions). Version history and Change reviews become plain scans.

## Consequences

- Never `UPDATE` or `DELETE` a File; write a new Version (a deletion is a Version with `deleted = 1`).
- Reads must always resolve the latest Version; don't rely on background merges (`ReplacingMergeTree`) for correctness.
- Neon is allowed only as a temporary fallback if ClickHouse provisioning blocks work; the end product must run on ClickHouse.
