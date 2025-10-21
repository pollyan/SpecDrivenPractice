<!--
Sync Impact Report

- Version change: TEMPLATE -> 1.0.0
- Modified principles:
	- [PRINCIPLE_1_NAME] -> Spec-Driven Development (SDD) (NON-NEGOTIABLE)
	- [PRINCIPLE_2_NAME] -> Test-First (TDD) (NON-NEGOTIABLE)
	- [PRINCIPLE_3_NAME] -> Backwards Compatibility & Versioning
	- [PRINCIPLE_4_NAME] -> Observability & Error Transparency
	- [PRINCIPLE_5_NAME] -> Simplicity & Minimal Surface Area (YAGNI)
- Added sections:
	- Additional Constraints
	- Development Workflow
- Removed sections: none
- Templates requiring updates:
	- .specify/templates/plan-template.md ✅ aligned (no structural change needed)
	- .specify/templates/spec-template.md ✅ aligned (no structural change needed)
	- .specify/templates/tasks-template.md ✅ aligned (no structural change needed)
	- .specify/templates/commands/*.md ⚠ none found - verify commands folder when present
- Follow-up TODOs:
	- RATIFICATION_DATE: TODO(RATIFICATION_DATE): original adoption date unknown — please set when constitution is ratified

-- End Sync Impact Report
-->

# ProductList Constitution

## Core Principles

### Spec-Driven Development (SDD) (NON-NEGOTIABLE)
All new features, enhancements, and breaking changes MUST start with a written specification stored in the
`specs/` directory. A valid specification MUST include: prioritized user stories, measurable acceptance
criteria, data model or contract sketches, and the set of tests that will prove the feature works. The
specification is the authoritative source for design and tests; implementation follows only after spec
approval.

Rationale: This project exists to teach and practise spec-driven development. Keeping the spec first
ensures work is reviewable, testable, and independently deliverable.

### Test-First (TDD) (NON-NEGOTIABLE)
Tests MUST be written and observed to fail before implementation begins. For any story included in a
specification, the author MUST provide unit tests and at least one integration or contract test that
demonstrates the expected behaviour. Continuous Integration MUST run all tests; code merges are
prohibited unless the CI is green and required reviews are present.

Rationale: TDD enforces clarity of requirement, reduces regressions, and provides a safety net for
refactoring—critical for a teaching-focused repository.

### Backwards Compatibility & Versioning
Public API changes (including route paths, response shapes, and persistent data migrations) MUST follow
semantic versioning. Breaking changes MUST be accompanied by a migration plan and explicit repository
documentation. Version numbers for releases MUST use MAJOR.MINOR.PATCH; MAJOR increments indicate
backwards-incompatible changes.

Rationale: Clear versioning and migration plans protect consumers (students and exercises) from
unexpected regressions and make grading and exercises reproducible.

### Observability & Error Transparency
All server-side operations MUST emit structured logs (JSON or equivalent) with sufficient context to
reproduce user-facing errors. Error responses MUST be clear and actionable for clients. Instrumentation
for key flows (API errors, DB migrations, and request latency) SHOULD be present and easily runnable in
development mode.

Rationale: Observability shortens debugging cycles for learners and maintainers, and makes failures
traceable during exercises.

### Simplicity & Minimal Surface Area (YAGNI)
Prefer the simplest implementation that satisfies the specification. Avoid adding features or abstractions
"just in case." New modules, services, or tables MUST be justified in the specification; if a simpler
alternative exists, it MUST be chosen unless explicitly documented otherwise.

Rationale: A small, comprehensible codebase is easier to teach from, test, and maintain.

## Additional Constraints

- Technology stack: Node.js + Express (backend), SQLite (sql.js) for zero-setup persistence, native
	HTML/CSS/JavaScript for frontend.
- Testing: Project uses the Node.js testing framework configured in `package.json`. Tests MUST be
	executable via `npm test` and be part of CI checks.
- Security: Do not commit secrets. Sanitize inputs to all DB operations. For exercises, keep minimal
	privileges and avoid external network calls where possible.
- Licensing: MIT.

## Development Workflow

- Feature work MUST follow the Spec → Tests → Implementation cycle:
	1. Create or update `specs/<feature>/spec.md`.
 2. Add failing tests that demonstrate acceptance criteria.
 3. Implement until tests pass; refactor while keeping tests green.
- Pull Request requirements:
	- Include a reference to the feature spec and a short migration/rollout note if applicable.
	- Tests must be present and passing in CI before merge.
	- At least one approving code review is required for routine changes. For governance-level
		amendments (see Governance), two approvals from maintainers or core contributors are required.
- Releases and tagging: Follow semantic versioning and tag releases in Git with `vMAJOR.MINOR.PATCH`.

## Governance

Amendments to this constitution MUST be submitted as a pull request that modifies
`.specify/memory/constitution.md`. An amendment PR MUST include:

- A clear statement of the change and reason (what, why, and migration impact).
- Any spec, tests, or automation required to enforce the change.
- A migration or compatibility plan for affected consumers.

Approval policy:

- PATCH-level clarifications (typos, wording) MAY be approved by a single maintainer with CI green.
- MINOR-level additions or clarifications (new principle, expanded mandatory guidance) REQUIRE two
	approvals from maintainers or core contributors and at least one follow-up verification in a plan or
	checklist.
- MAJOR-level changes (removing or redefining existing non-negotiable principles, or other breaking
	governance changes) REQUIRE a documented migration plan, discussion thread, and a two-step approval
	process (proposal PR → review period → ratification PR) and MUST increment the MAJOR version.

Compliance review: The project SHOULD perform a constitution compliance check at each minor release
and at least annually. Non-compliant changes discovered in reviews MUST be remediated with a PR that
documents the fix and the retrospective.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): original adoption date unknown | **Last Amended**: 2025-10-21
