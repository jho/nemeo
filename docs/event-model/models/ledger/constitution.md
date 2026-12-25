---
schemaVersion: 1
ratifiedBy:
ratifiedOn:
---

Ledger implementation constitution
==================================

This model follows the repository constitution in `docs/event-model/constitution.md` and the
architecture decisions it indexes. These are the implementation defaults for Ledger slices.

Stack and architecture
----------------------

- Use strict TypeScript on Node.js with Fastify, PostgreSQL, and the repository's event-storage,
  projection, and provider ports.
- Implement slices under `src/features/ledger/<slice>/`; keep transport in `src/interfaces/` and
  replaceable adapters in `src/infrastructure/`.
- Preserve Event Model slice boundaries and keep provider vocabulary at the translation boundary.
- Treat generated Event Model contracts and OpenAPI outputs as read-only; regenerate from source.

Testing and operations
----------------------

- Prefer integration tests for domain, persistence, and projection behavior; use unit tests for
  focused rules and algorithms; reserve end-to-end tests for critical paths.
- Do not log provider credentials, tokens, or unnecessary financial data.
- **Test command:** `npm run test:unit && npm run test:integration`

Review and merge
----------------

- A slice PR implements the reviewed, ratified slice and is its lifecycle boundary.
- Validation, contract drift, missing invariant coverage, or unresolved model questions block merge.
- At merge, record implementation with `em slice mark-implemented <model>.em <slice-key> <pr-url>`.
- **Agent models:** implementer=sonnet, validator=sonnet, reviewer=sonnet, critic=opus
