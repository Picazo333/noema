# NON-REGRESSION GUARDS — W07

- Existing noema tests (pytest) and lint/audit pass.
- spec/00..10, ADRs, schemas/work-order/v1 unchanged.
- Nothing outside `WORK_ORDER.yaml#allowed_writes` changes (check: `git diff --name-only <baseline_sha>..HEAD`).
- Pre-Genesis canonical Divinivid artifacts remain authoritative unless an explicit supersession exists.

Forbidden effects (from WORK_ORDER.yaml):
- changing existing spec/00..10, ADR-0001..0009 or schemas/work-order/v1 semantics (new versions only via noema ADR)
- writes in other repos
- CI that requires credentials for Drive/Obsidian
- write outside allowed_writes
- direct push to main
