---
schemaVersion: 1
pattern: translation
swimlane: User → User
status: ready-to-implement
ratifiedBy: jho (backlog export)
ratifiedOn: 2026-10-23
ratifiedHash: sha256:a7ef9c970c80a973d2e22a78d819e8853594b1accedd9500bb48ff9f8e975130
ratifiedSections: (preamble)=502a326d75303148; Alternate and error flows=ec5edcf4e090e09d; Application API contract=c22723f40e6de5c0; Command fields=a05c8e6f8da1978a; Domain behavior=604aadab1c2615bb; Event facts=80a4ca588b2a04ee; Intent=58c4e5cb07980986; Invariants=dc23b25411f6d649; Open questions=e6c599c152bfadb8; Read models and downstream effects=57baa6e5cfddbda2; Scenarios=977f18b0b509cc72; Trigger and actor=0e494aa0e8d0c45f; UI / interaction design=1cb9984c2c8aae43; Verification notes=430e147a16a40029
ratifiedHashBaseline: 2026-12-25
version: 1
---
# Slice: Authenticate

![Diagram](./authenticate.svg)

<!-- GENERATED:em-slice-story:start — generated from the model by `em slice sync`; do not hand-edit -->
Step 2 of 9 · after [Sign Up](./sign-up.md) · before [View Current User](./view-current-user.md) · Translation
<!-- GENERATED:em-slice-story:end -->

## Intent

Authenticate a user whose external provider subject is already linked to a Nemeo profile. Google is
the only enabled provider for MVP. This is the alternative path from the same authentication screen
used for signup; it is not a second step after signup.

## UI / interaction design

- Screen: [Authentication](../../../../design/wireframes/authentication.html)
- MVP copy: **Continue with Google**.
- The screen does not ask the user to choose sign-up versus sign-in; the provider result determines
  which command is processed.

## Trigger and actor

The user selects **Continue with Google** and completes the OIDC flow. Nemeo receives one validated
Google callback. The application checks the `(provider, providerSubject)` identity projection; this
slice is the existing-identity branch when a matching user exists. It is not a second OAuth flow.

## Application API contract

- `GET /v1/auth/google/start` begins the browser flow and redirects the user to Google with an
  opaque state/nonce protected by the identity adapter.
- `GET /v1/auth/google/callback` receives the provider response, validates the state and Google
  result, and resolves a normalized provider identity before invoking `Authenticate`.
- OAuth authorization codes, tokens, state/nonce values, client secrets, and raw Google payloads
  remain at the HTTP/identity-adapter boundary. They are never command fields or event facts.
- A successful `User Authenticated` event is followed by a revocable secure browser session and a
  redirect to the appropriate household route. Authentication must not require a second sign-in
  screen.
- Callback failures, cancelled consent, invalid state, and invalid provider results return a
  recoverable authentication error without recording `User Authenticated` or issuing a session.

## Domain behavior

### Command

`Authenticate` accepts a normalized, validated provider identity result. Provider tokens,
authorization codes, client secrets, and raw provider payloads remain in the identity adapter.

The same Google callback is routed to this command only when the provider subject is already linked
to a Nemeo user. An unknown subject follows the `Sign Up` slice instead.

The command resolves an existing identity by the stable `(provider, providerSubject)` pair. It does
not create profiles, link identities, or merge users.

### Event

`User Authenticated` records the successful resolution of an existing Nemeo identity. The
application establishes a revocable opaque browser session after the event is durably recorded;
the session secret is not part of the event stream.

## Command fields

| Field | Rule |
| --- | --- |
| `provider` | `google` for MVP; explicit for future providers |
| `providerSubject` | Required stable Google subject; used for lookup and never inferred from email |
| `authenticationRequestId` | Required correlation/idempotency identifier |

## Event facts

`User Authenticated` contains the resolved `id`, provider, authentication timestamp, and
correlation identifier. It contains no browser session token, provider credential, or raw provider
payload.

## Scenarios

### Existing Google identity is authenticated

Given a valid verified Google identity whose `(provider, providerSubject)` pair is linked
When the user completes **Continue with Google**
Then Nemeo records `User Authenticated`
And Nemeo establishes a new revocable secure browser session
And the user proceeds to the appropriate household experience

### Unknown Google subject does not create an account

Given a valid Google identity whose subject is not linked
When the user completes the authentication path
Then Nemeo does not create a profile
And the user is directed to the signup path
And no authenticated session is established by this slice

### Matching email does not authorize access

Given an unlinked Google subject whose email matches an existing profile
When the user attempts authentication
Then Nemeo does not authenticate the unlinked identity
And Nemeo does not merge or link profiles
And the user receives guidance to use the already-linked Google identity

### Invalid, cancelled, or failed provider flow

Given the configured provider cannot complete or validate the OIDC flow
When the authentication callback is handled
Then no `User Authenticated` event is recorded
And no browser session is established
And the user receives a recoverable error

### Replayed authentication callback

Given the same valid authentication request is delivered more than once
When Nemeo processes the replay
Then the request is handled idempotently
And Nemeo does not create a profile or broaden authorization

## Invariants

- **AUTH-001:** Authentication requires an existing exact `(provider, providerSubject)` mapping.
- **AUTH-002:** Matching email addresses are not sufficient evidence for identity linking or access.
- **AUTH-003:** Authentication never creates a profile or household.
- **AUTH-004:** Failed, cancelled, invalid, or rejected authentication emits no event and establishes no session.
- **AUTH-005:** No provider credential, raw provider payload, or session secret enters the event stream.
- **AUTH-006:** The resulting session resolves to the same user principal used by HTTP, MCP, worker, and scheduled entry points.

## Alternate and error flows

- Provider-subject lookup failure: return a recoverable error without creating or modifying identity data.
- Database/event write failure: do not issue a browser session; retry only through an idempotent request path.
- Session issuance failure: surface a recoverable error and allow safe retry without changing identity mappings.

## Read models and downstream effects

`User Authenticated` feeds `Household Setup Status`, which makes the initial household setup path
available for a user who has not yet created a household.

## Open questions

None for MVP.

## Verification notes

- Use provider contract fixtures; never use real provider credentials in automated tests.
- Cover existing identity, unknown subject, email collision, invalid/cancelled callbacks, replay,
  event-write failure, and session-issuance failure.
- PostgreSQL-backed integration tests should verify exact-subject lookup, idempotency, and absence of
  secrets in the event payload.
- A critical-path browser test should verify that returning users go from Google completion to their
  household experience without a second authentication screen.
