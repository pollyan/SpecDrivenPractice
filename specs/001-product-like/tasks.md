---
description: "Task list for Like Products feature"
---

# Tasks: Like Products (product-like)

**Input**: Design documents from `/specs/001-product-like/`
**Prerequisites**: plan.md (required), spec.md (required), data-model.md, contracts/, research.md

## Summary

This task list implements the Like Products feature with a client-side-first approach
(anonymous localStorage likes by default) and optional server-side persistence tasks.

## Phase 1: Setup (Shared Infrastructure)

Purpose: Project initialization and basic structure

- [ ] T001 Ensure feature directory exists at `specs/001-product-like/` (setup verification)
- [ ] T002 Install project dependencies and verify test command in root `package.json` (`npm install`)
- [ ] T003 [P] Ensure database init script exists at `src/db/init.js` and can be run (`npm run init-db`)
- [ ] T004 [P] Configure linting and formatting (add/verify `.eslintrc` and `prettier` config) at project root

## Phase 2: Foundational (Blocking Prerequisites)

Purpose: Core infra that MUST be ready before user stories

- [ ] T005 Create client-side likes helper in `public/js/likes.js` (API: addLike(productId), removeLike(productId), isLiked(productId), listLikes())
- [ ] T006 Create client-side storage schema documentation in `specs/001-product-like/research.md` (localStorage key `productlist.likes`) (T-R1)
- [ ] T007 [P] Add integration test harness utilities in `tests/helpers/browser-sim.js` to simulate UI actions and localStorage for integration tests
- [ ] T008 Add unit test file for client-side likes logic `tests/unit/likes.test.js` (tests should be written first and fail)
- [ ] T009 Add automated UI test scaffold `tests/integration/anonymous-likes.test.js` (will run in CI) — placeholder that asserts clicking like toggles state
- [ ] T010 Create an API stub file `src/routes/likes.js` (POST /api/products/:id/like, DELETE /api/products/:id/like) that returns 501 Not Implemented by default and logs calls (keeps future server-side option backward-compatible)

**Checkpoint**: Foundational helpers in place; user-story work can begin.

## Phase 3: User Story 1 - Like a product (Priority: P1) 🎯 MVP

Goal: Authenticated flow emulation and core like/unlike UX

Independent Test: Use `tests/helpers/browser-sim.js` to simulate an authenticated user, click like, and verify `public/js/likes.js` state and UI reflect liked status; unit tests must fail first.

- [ ] T011 [US1] Create Like button element in `public/index.html` (add a placeholder element with id `like-button-<productId>`)
- [ ] T012 [US1] Implement Like toggle logic in `public/app.js` to use `public/js/likes.js` and update DOM (file: `public/app.js`)
- [ ] T013 [US1] [P] Add client-side unit tests for the toggle behaviour in `tests/unit/likes-toggle.test.js` (TDD: write tests first)
- [ ] T014 [US1] Add integration test `tests/integration/like-flow.test.js` that simulates an authenticated user (use `tests/helpers/browser-sim.js`) and verifies liked product appears in the Liked collection
- [ ] T015 [US1] Add API contract test scaffold `tests/contract/test_likes_api.js` that expects `POST /api/products/:id/like` to exist (can be skipped if server-side not chosen)
- [ ] T016 [US1] Update product listing rendering to show like indicator in `public/app.js` and `public/index.html` (file paths)

## Phase 4: User Story 2 - Anonymous visitor experience (Priority: P2)

Goal: Allow anonymous visitors to like with local persistence and optional sign-in prompt

Independent Test: As an anonymous user, click like, reload page, and verify that the like persists in localStorage and the UI shows liked

- [ ] T017 [US2] Implement anonymous like storage using `public/js/likes.js` (ensure data stored under `productlist.likes` key)
- [ ] T018 [US2] [P] Show toast/prompt on like when user is anonymous in `public/app.js` (file: `public/app.js`)
- [ ] T019 [US2] Add integration test `tests/integration/anonymous-likes.test.js` verifying local persistence across reloads (use `tests/helpers/browser-sim.js`)
- [ ] T020 [US2] Add accessibility checks for Like button in `tests/unit/like-a11y.test.js` (ARIA attributes present)

## Phase 5: Optional Server-side Persistence (Feature Toggle)

Purpose: Implement server-side likes when team opts in (Clarification Q1:A or C)

- [ ] T021 Create DB migration stub to add `likes` table in `src/db/migrations/001_add_likes.sql` (fields: id, product_id, user_id, created_at)
- [ ] T022 [US1] Implement server-side endpoints in `src/routes/likes.js` to handle `POST /api/products/:id/like` and `DELETE /api/products/:id/like` (update DB)
- [ ] T023 [US1] Implement `GET /api/users/:id/likes` in `src/routes/likes.js` (returns paginated liked products)
- [ ] T024 [US1] Add server-side unit tests `tests/unit/likes-model.test.js` and integration tests `tests/integration/likes-api.test.js`
- [ ] T025 Migrate client local likes on sign-in endpoint `POST /api/import-likes` (server-side) and add `tests/integration/import-likes.test.js`

## Phase N: Polish & Cross-Cutting Concerns

- [ ] T026 Update `README.md` and `specs/001-product-like/quickstart.md` with feature instructions and testing steps
- [ ] T027 [P] Add logging for like actions in `src/routes/likes.js` (structured JSON logs) to satisfy Observability requirement
- [ ] T028 [P] Ensure all new code has unit tests and CI runs them (`npm test`) — add to CI config if needed
- [ ] T029 [P] Accessibility and UX polish: ensure keyboard operability and screen reader labels in `public/index.html` and `public/app.js`
- [ ] T030 [P] Run a manual review and performance smoke test: verify likes operations complete within acceptable time in dev environment

## Dependencies & Execution Order

Phase dependencies:

- **Setup (Phase 1)**: T001-T004 — must be done first (initialize tools, tests, db init)
- **Foundational (Phase 2)**: T005-T010 — blocks all user stories
- **User Stories (Phase 3+)**: US1 tasks (T011-T016) should start after Foundational completes; US2 tasks (T017-T020) can run in parallel once Foundational ready
- **Optional Server-side**: T021-T025 depend on an explicit decision to enable server-side persistence
- **Polish**: T026-T030 can run at the end or in parallel for non-blocking items

User story dependencies:

- [US1] depends on Foundational tasks (T005, T007, T008)
- [US2] depends on Foundational tasks (T005, T007)

## Parallel opportunities

- Tasks marked `[P]` can be executed in parallel: T003, T004, T007, T011 (unit tests), T013, T018, T022 (server-side work separate), T027-T030

## Independent test criteria (per story)

- US1 (T011-T016): Simulate authenticated user, perform like toggle, verify liked appears in `#liked-collection` and DB or localStorage state as applicable
- US2 (T017-T020): Simulate anonymous user, perform like, reload page, verify localStorage persisted like and UI state

## Suggested MVP

- Implement Phases 1-4 minimal client-side flow: T001-T020 (client-side likes, tests, UI). Optional server-side tasks (T021-T025) deferred until required.

## Total task count

- Total tasks listed: 30
- Tasks for US1: 6 (T011-T016)
- Tasks for US2: 4 (T017-T020)

## Notes

- All tests are marked as required by the constitution and spec; write failing tests first (TDD) for each relevant task.
- File paths are exact relative to repo root and ready for LLM-driven implementation.
