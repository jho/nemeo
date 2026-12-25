---
schemaVersion: 1
pattern: state-view
swimlane: User → Household
status: ready-to-implement
ratifiedBy: jho
ratifiedOn: 2026-11-09
ratifiedHash: sha256:b8b0a8daac2aed2c6bde85a8ec9b0aaa6faefe79ca31c08fec63d00addd34f33
ratifiedSections: (preamble)=246ca1205b0aac83; Alternate & Error Flows=a560290bc71727ce; Application API contract=e4cf28a4b84159e5; Command / Input=24078dca794c5199; Consumed by=1f4fbdb97aaa0bd1; Dependencies & Read Models Affected=23e7ccb8d6c5d01d; Event(s) Emitted=e0c0cda720047203; Intent=4824aaae2cba2b66; Invariants / Business Rules=f6de21685ef5a50a; Non-Functional Requirements=38a660f3e93de67b; Open Questions=e6c599c152bfadb8; Read Model / View=e083c2e07583709c; Scenarios (Given / When / Then)=6f08a660da7a6d12; Trigger=f1f242abcd6789e9; Trigger & Actor=8c21239448795f7a
meaningConfirmed: true
reviewedBy: jho
reviewedOn: 2026-11-09
version: 1
---
# Slice: View Current Household

![Diagram](./view-current-household.svg)

<!-- GENERATED:em-slice-story:start — generated from the model by `em slice sync`; do not hand-edit -->
Step 5 of 9 · after [Create Initial Household](./create-initial-household.md) · before [Invite Household Viewer](./invite-household-viewer.md) · State View
<!-- GENERATED:em-slice-story:end -->

## Intent

Return the authenticated user’s current household when one exists. This is the resource read used
after authentication and during onboarding; absence of a household tells the application to show
initial household setup.

## Trigger & Actor

The authenticated user or an application client requests the current household.

## Application API contract

- `GET /v1/households` returns the authenticated user’s household collection.
- In MVP the collection contains zero or one household and each item includes the household ID,
  name, and the user’s role.
- If the authenticated user has no household, the route returns an empty collection; this is the
  normal onboarding state, not a domain event.
- An unauthenticated request is rejected or redirected to Google authentication without revealing
  household state.

## Command / Input
<!-- GENERATED:em-slice-command:start — generated from the model by `em slice sync`; do not hand-edit -->
_This slice has no command in the model._
<!-- GENERATED:em-slice-command:end -->

## Trigger

**Triggered by:** authenticated user or API client requesting the current household.

## Event(s) Emitted
<!-- GENERATED:em-slice-event:start — generated from the model by `em slice sync`; do not hand-edit -->
_This slice has no event in the model._
<!-- GENERATED:em-slice-event:end -->

## Read Model / View
<!-- GENERATED:em-slice-view:start — generated from the model by `em slice sync`; do not hand-edit -->
- **View:** `Current Household` built from events: "Household Created"

| Field | Type | Source / Notes |
|-------|------|----------------|
| id | uuid | from event `Household Created` |
| name | string | from event `Household Created` |
| role | string | Derived |
<!-- GENERATED:em-slice-view:end -->

- **Consumed by:** household setup, dashboard, and other authenticated household experiences.
- **Freshness / consistency expectation:** read-after-write for the creating user; current
  membership and role must be authorization-consistent.

## Invariants / Business Rules
<!-- GENERATED:em-slice-invariants:start — generated from the model by `em slice sync`; do not hand-edit -->
_No invariants declared in the model._
<!-- GENERATED:em-slice-invariants:end -->

- The view is scoped to the authenticated user and never accepts a client-supplied user ID.
- A user belongs to at most one household in MVP.
- A missing household is represented by an empty collection; it does not append an event or create
  setup state.

## Scenarios (Given / When / Then)

### Scenario: Existing household is returned

- **Given:**
  - an authenticated user belongs to a household
- **When:**
  - the user requests `GET /v1/households`
- **Then:**
  - the current household and the user’s role are returned
  - no domain event is recorded

### Scenario: New user is directed to setup

- **Given:**
  - an authenticated user does not belong to a household
- **When:**
  - the user requests `GET /v1/households`
- **Then:**
  - the API returns an empty collection
  - no household state or domain event is created
  - the application may present initial household setup

### Scenario: Household data is not disclosed across users

- **Given:**
  - an authenticated user belongs to household A
- **When:**
  - the user requests the current household
- **Then:**
  - only household A is considered
  - the response contains no other household’s data

## Alternate & Error Flows

- A missing or expired session is rejected or redirected to Google authentication without disclosing
  household membership.
- A projection or persistence failure returns a recoverable error and never converts an unknown
  failure into `404 household_not_found`.

## Non-Functional Requirements

- **Security / authz:** resolve the household from the authenticated principal and enforce the same
  household authorization rules used by HTTP, MCP, worker, and scheduled entry points.
- **PII & compliance:** return only the household fields needed by the caller; do not expose provider
  credentials or unrelated member data.
- **Performance / SLA:** ordinary authenticated read latency; no external provider call required.

## Dependencies & Read Models Affected

- **Upstream events this slice relies on:** `Household Created`.
- **Downstream read models / slices affected:** household setup, dashboard, budgets, and transactions
  use the current household identity as their scope.

## Open Questions

None for MVP.
