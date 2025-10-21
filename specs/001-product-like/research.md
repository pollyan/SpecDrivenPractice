# Phase 0 Research: Authentication & Persistence for Likes

Decision: B — Start with anonymous client-side likes (localStorage) as the default for the training
exercise. Provide an optional migration path and clear notes for upgrading to server-side persistent
likes later.

Rationale:

- The repository is a teaching/training exercise with no existing authentication system documented in
  `README.md`. Adding authentication and server-side persistence significantly increases scope and
  complexity for the current exercise.
- Anonymous local likes deliver the core user value (expressing preference, quick feedback) while
  keeping backend changes minimal and the exercise accessible to learners.
- A hybrid or server-side approach is feasible later; documenting a migration path and API contract
  now keeps options open and aligns with the project's constitution (versioning and migrations).

Alternatives considered:

- A — Require authentication and server-side per-user likes
  - Pros: Durable likes, portable across devices, attributable to users.
  - Cons: Requires integrating authentication or adding a user model, adds DB migrations and tests,
    increases complexity beyond a focused training task.

- C — Hybrid (local likes that migrate to server on sign-up)
  - Pros: Best UX (visitors can like then keep likes after sign-up), incremental implementation
    possible.
  - Cons: Requires client-side storage and merge strategy on sign-up; moderate complexity.

Migration path (if team later chooses server-side):

1. Add `likes` table schema (fields: id, product_id, user_id, created_at) and migration script.
2. Add endpoints: `POST /api/products/:id/like`, `DELETE /api/products/:id/like`, `GET /api/users/:id/likes`.
3. Implement server-side logging and tests for idempotency and error handling.
4. For migration from client-side likes: implement `POST /api/import-likes` that accepts an array of
   product IDs from the client when the user signs up; server-side logic should deduplicate and
   attach likes to the user account.

Tasks generated from research (Phase 0):

- T-R1: Document client-side storage format and UX behavior for anonymous likes (localStorage key,
  optional TTL or clear-on-logout policy).
- T-R2: Add CTA flows for prompting sign-in on critical actions (optional); document UX.
- T-R3: Create migration plan and schema stub for `likes` (only if server-side chosen later).
