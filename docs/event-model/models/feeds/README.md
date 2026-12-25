# Feeds

Provider connections, account discovery, synchronization, and normalized provider records.

## Storylines

<!-- GENERATED:storylines:start -->
| Storyline | Slices | Implemented | Diagram |
|-----------|--------|-------------|---------|
<!-- GENERATED:storylines:end -->

## Slices

<!-- GENERATED:slices:start -->
| # | Slice | Pattern | Status | Design doc |
|---|-------|---------|--------|------------|
| 1 | Connect SimpleFIN | State Change | no doc yet | — |
| 2 | Prepare Provider Account Discovery | State View | no doc yet | — |
| 3 | Discover Provider Account | Translation | no doc yet | — |
| 4 | Show Discovered Accounts | State View | no doc yet | — |
| 5 | Start Provider Sync | State Change | no doc yet | — |
| 6 | Request SimpleFIN Data | State View | no doc yet | — |
| 7 | Receive Provider Data | Translation | no doc yet | — |
| 8 | Receive Provider Sync Failure | Translation | no doc yet | — |
| 9 | Normalize Provider Data | State View | no doc yet | — |
| 10 | Record Normalized Provider Record | Translation | no doc yet | — |
| 11 | Schedule Recurring Sync | State View | no doc yet | — |
| 12 | Start Scheduled Provider Sync | Automation | no doc yet | — |
| 13 | Retry Failed Sync | State View | no doc yet | — |
| 14 | Retry Provider Sync | Automation | no doc yet | — |
| 15 | Request Manual Sync | State Change | no doc yet | — |
| 16 | Review Sync Status | State View | no doc yet | — |
| 17 | Show Manual Sync Status | State View | continuation of `review-sync-status` | — |
<!-- GENERATED:slices:end -->

## Status

See [`.event-modeling.md`](.event-modeling.md) for current phase, decisions, and open questions.
