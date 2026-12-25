---
schemaVersion: 1
ratifiedBy:
ratifiedOn:
---

Feeds implementation constitution
==================================

This model follows the repository constitution in `docs/event-model/constitution.md` and the
architecture decisions it indexes. These are the implementation defaults for Feeds slices.

Stack and architecture
----------------------

- Use strict TypeScript on Node.js with Fastify, PostgreSQL, and the repository's ports.
- Implement slices under `src/features/feeds/<slice>/`; keep transport in `src/interfaces/` and
  replaceable provider adapters in `src/infrastructure/`.
- Preserve Event Model slice boundaries. A translation adapts provider input to a domain command;
  it does not record an event directly.
- Treat generated Event Model contracts and OpenAPI outputs as read-only; regenerate from source.

Testing and operations
----------------------

- Prefer integration tests for provider, persistence, and projection behavior; use unit tests for
  focused rules and algorithms; reserve end-to-end tests for critical paths.
- Do not log provider credentials, tokens, or unnecessary financial data.
- **Test command:** `npm run test:unit && npm run test:integration`

Review and merge
----------------

- A slice PR implements the reviewed, ratified slice and is its lifecycle boundary.
- Validation, contract drift, missing invariant coverage, or unresolved model questions block merge.
- At merge, record implementation with `em slice mark-implemented <model>.em <slice-key> <pr-url>`.
- **Agent models:** implementer=sonnet, validator=sonnet, reviewer=sonnet, critic=opus
