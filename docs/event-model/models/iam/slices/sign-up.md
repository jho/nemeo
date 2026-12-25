---
schemaVersion: 1
pattern: translation
swimlane: User → User
status: ready-to-implement
ratifiedBy: jho (backlog export)
ratifiedOn: 2026-10-23
ratifiedHash: sha256:c10be19f291e047c6c8026b8c4b878ee4a6c5451c40cc3940cbb71c1b062ab04
ratifiedSections: (preamble)=c1b854151e182c3b; Alternate and error flows=fad7c445bbb8fced; Application API contract=1c15b792fc5ac0a0; Command fields=98918bcf340841fb; Domain behavior=4bf702feaeef1936; Event facts=79cfb69f8070220e; Intent=6ca3fa86dd44ba48; Invariants=b774961151d9ab16; Open questions=e6c599c152bfadb8; Read models and downstream effects=fcc60c84d4f7e32f; Scenarios=fc2291625eb4b027; Trigger and actor=18e38285a43521f5; UI / interaction design=1cb9984c2c8aae43; Verification notes=03bff40f868a7956
ratifiedHashBaseline: 2026-12-25
version: 1
---
# Slice: Sign Up

![Diagram](./sign-up.svg)

<!-- GENERATED:em-slice-story:start — generated from the model by `em slice sync`; do not hand-edit -->
Step 1 of 9 · the story starts here · before [Authenticate](./authenticate.md) · Translation
<!-- GENERATED:em-slice-story:end -->

## Intent

Create a Nemeo profile for a first-time external identity without creating or managing a Nemeo
password. Google is the only enabled provider for MVP. A successful signup returns an authenticated
browser session and continues directly to household setup; the user does not repeat authentication.

Returning users take the alternative `Authenticate` slice.

## UI / interaction design

- Screen: [Authentication](../../../../design/wireframes/authentication.html)
- MVP copy: **Continue with Google**.
- The screen does not ask the user to choose sign-up versus sign-in; the provider result determines
  which command is processed.

## Trigger and actor

The user selects **Continue with Google** and completes the OIDC flow. Nemeo receives one validated
Google callback. The application checks the `(provider, providerSubject)` identity projection; this
slice is the new-identity branch when no matching user exists. It is not a second OAuth flow.

## Application API contract

- `GET /v1/auth/google/start` begins the browser flow and redirects the user to Google with an
  opaque state/nonce protected by the identity adapter.
- `GET /v1/auth/google/callback` receives the provider response, validates the state and Google
  result, and resolves a normalized provider identity before invoking `Sign Up`.
- OAuth authorization codes, tokens, state/nonce values, client secrets, and raw Google payloads
  remain at the HTTP/identity-adapter boundary. They are never command fields or event facts.
- A successful `User Account Created` event is followed by a revocable secure browser session and
  a redirect to the household setup route. Signup must not require a second authentication step.
- Callback failures, cancelled consent, invalid state, and invalid provider results return a
  recoverable authentication error without recording `User Account Created` or issuing a session.

## Domain behavior

### Command

`Sign Up` accepts a normalized, validated provider identity result. Provider tokens,
authorization codes, client secrets, and raw provider payloads remain in the identity adapter and
must not cross into the domain command or event payload.

The same Google callback is routed to this command only when the provider subject is not already
linked to a Nemeo user. A linked subject follows the `Authenticate` slice instead.

The command creates a profile only when the stable `(provider, providerSubject)` pair is not already
linked. Session issuance is an application result after the event is durably recorded.

### Event

`User Account Created` records the new personal profile and its external identity mapping. It does
not create a household or grant household access.

## Command fields

| Field | Rule |
| --- | --- |
| `provider` | `google` for MVP; explicit for future providers |
| `providerSubject` | Required stable Google subject; never inferred from email |
| `verifiedEmail` | Verified provider email, when supplied; not an identity-linking key |
| `displayName` | Optional provider display name for initial profile presentation |
| `authenticationRequestId` | Required correlation/idempotency identifier |

## Event facts

`User Account Created` contains a new `id`, provider and stable subject mapping, initial verified
email and display name when supplied, and creation timestamp. It contains no password, provider
token, authorization code, raw provider payload, or session secret.

## Scenarios

### First-time Google identity creates a profile

Given a valid verified Google identity whose `(provider, providerSubject)` pair is not linked
When the user completes **Continue with Google**
Then Nemeo creates one profile and records `User Account Created`
And Nemeo establishes a revocable secure browser session
And the user proceeds directly to household setup

### Existing identity is not signed up twice

Given a Google provider subject already linked to a Nemeo profile
When the user attempts signup
Then Nemeo does not create another profile
And the user is directed through the existing authentication path

### Matching email does not merge identities

Given an unlinked Google subject whose email matches an existing profile
When the user attempts signup
Then Nemeo does not create a profile or merge financial data
And the user is directed to complete the existing authentication path

### Invalid, cancelled, or failed provider flow

Given the configured provider cannot complete or validate the OIDC flow
When the signup callback is handled
Then no profile or session is created
And the user receives a recoverable error

### Replayed signup callback is idempotent

Given the same valid signup request is delivered more than once
When Nemeo processes the replay
Then provider-subject uniqueness prevents a duplicate profile
And at most one `User Account Created` event is recorded

## Invariants

- **SIGNUP-001:** A `(provider, providerSubject)` pair maps to at most one Nemeo profile.
- **SIGNUP-002:** A profile is created only from a valid, verified provider result with a stable subject.
- **SIGNUP-003:** Matching email addresses are not sufficient evidence for identity linking or financial-data merging.
- **SIGNUP-004:** Failed, cancelled, invalid, or rejected signup emits no event and establishes no session.
- **SIGNUP-005:** No Nemeo-managed password, provider credential, raw provider payload, or session secret enters the event stream.
- **SIGNUP-006:** A successful signup session is scoped to the new user; household authorization begins only after household creation.

## Alternate and error flows

- Provider-subject uniqueness conflict: do not overwrite or merge; direct the user to the existing sign-in path.
- Database/event write failure: do not issue a browser session; retry only through an idempotent request path.
- Session issuance failure after profile creation: surface a recoverable error and allow safe retry without creating another profile.

## Read models and downstream effects

`User Account Created` feeds `Household Setup Status`, which makes the initial household setup path
available. The profile alone does not create a household.

## Open questions

None for MVP.

## Verification notes

- Use provider contract fixtures; never use real provider credentials in automated tests.
- Cover first-time signup, duplicate subject, email collision, invalid/cancelled callbacks, replay,
  event-write failure, and session-issuance failure.
- PostgreSQL-backed integration tests should verify uniqueness, idempotency, and absence of secrets
  in the event payload.
- A critical-path browser test should verify that signup proceeds directly to household setup.
