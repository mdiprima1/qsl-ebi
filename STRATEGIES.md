# Strategy catalog

**Repository version: 1.6.0** · One row per package. The fingerprint column shows the display form (first 12 hex characters) of the code file's SHA-256; the full hash is in each package's `manifest.json`.

## Live

| ID | Name | Type | Course module | Package version | Code fingerprint |
|---|---|---|---|---|---|
| `BEN-SPY` | SPY Buy and Hold Benchmark | Benchmark | Buy-and-Hold and Asset Allocation | 1.3.0 | `acaec7d77c09` |

## Planned

| ID | Name | Type | Course module |
|---|---|---|---|
| `BEN-6040` | 60/40 Benchmark | Benchmark | Buy-and-Hold and Asset Allocation |
| `S-DM1` | Dual Momentum V1 | Single strategy | Momentum and Rotation |

## Retired

| ID | Note |
|---|---|
| `SPY-BEN1` | Renamed to `BEN-SPY` in v1.3.0 (naming convention adoption). Same strategy; IDs are never reused. |

Course modules are named as in the syllabus of record, `qsl-hq/course/syllabus/SYLLABUS.md` (version 12.12); the 27-unit numbering is retired.

Maintenance rule: this file is updated in the same commit as any package release.
