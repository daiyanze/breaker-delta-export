# Breaker Delta public data

The content database of Breaker Delta, exported by `bun run export`
(`scripts/export.ts` in the Breaker Delta repository).

- `manifest.json`: the export's format, the migrations its schema comes
  from, and each table's row count.
- `tables/<name>.jsonl`: one JSON object per row.

Rebuild a database from a checkout of this repository with
`bun run restore --from <this folder> --data-dir <dir>`.

Subscribers and anything else from the private database are never here.
Desk editors' ids are replaced by "desk"; error messages are left out.
