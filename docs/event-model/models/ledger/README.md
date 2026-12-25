# Ledger

Provider account intake, transactions, categorization, transfers, and ledger views.

## Storylines

<!-- GENERATED:storylines:start -->
| Storyline | Slices | Implemented | Diagram |
|-----------|--------|-------------|---------|
<!-- GENERATED:storylines:end -->

## Slices

<!-- GENERATED:slices:start -->
| # | Slice | Pattern | Status | Design doc |
|---|-------|---------|--------|------------|
| 1 | Import Provider Account | Translation | no doc yet | — |
| 2 | Receive Provider Records | Translation | no doc yet | — |
| 3 | Prepare Provider Record Import | State View | no doc yet | — |
| 4 | Import Provider Transaction | Automation | no doc yet | — |
| 5 | Select Accounts for Budget | State Change | no doc yet | — |
| 6 | Show Selected Budget Accounts | State View | no doc yet | — |
| 7 | Reconcile Account Balances | State View | no doc yet | — |
| 8 | Record Opening Balance | State Change | no doc yet | — |
| 9 | Review Imported Transactions | State View | no doc yet | — |
| 10 | Find Transactions to Categorize | State View | no doc yet | — |
| 11 | Categorize Transactions Automatically | Automation | no doc yet | — |
| 12 | Find Uncategorized Exceptions | State View | no doc yet | — |
| 13 | Find Transfer Candidates | State View | no doc yet | — |
| 14 | Suggest Transfer Match | Automation | no doc yet | — |
| 15 | Review Transfer Suggestion | State View | no doc yet | — |
| 16 | Confirm Transfer | State Change | no doc yet | — |
| 17 | Reject Transfer Suggestion | State Change | no doc yet | — |
| 18 | Show Transfer Suggestion State | State View | continuation of `review-transfer-suggestion` | — |
| 19 | Correct Transaction Category | State Change | no doc yet | — |
| 20 | Remember Category Correction | State Change | no doc yet | — |
| 21 | Find Applicable Category Rules | State View | no doc yet | — |
| 22 | Apply Category Rule | Automation | no doc yet | — |
| 23 | Edit Transaction Category | State Change | no doc yet | — |
| 24 | Read Transactions Through MCP | State View | no doc yet | — |
| 25 | Change Category Through MCP | Translation | no doc yet | — |
| 26 | Show Applied MCP Change | State View | no doc yet | — |
| 27 | View Shared Transactions | State View | no doc yet | — |
<!-- GENERATED:slices:end -->

## Status

See [`.event-modeling.md`](.event-modeling.md) for current phase, decisions, and open questions.
