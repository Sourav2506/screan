# ADR Master Document

**Project:** Screan\
**Version:** Phase 2 -- Session 1\
**Date:** 2026-07-04

This document is the master reference for the Architecture Decision
Records (ADRs) created during Phase 2 -- Session 1.

## ADR Index

-   ADR-0001 Root Project Structure
-   ADR-0002 Version Control
-   ADR-0003 Repository Hygiene
-   ADR-0004 Documentation Strategy
-   ADR-0005 License Strategy
-   ADR-0006 GitHub Flow
-   ADR-0007 Conventional Commits
-   ADR-0008 Documentation Separation
-   ADR-0009 Pre-Commit Verification
-   ADR-0010 Staging Workflow
-   ADR-0011 GitKeep Strategy
-   ADR-0012 Initial Project Commit

------------------------------------------------------------------------

# ADR-0001: Root Project Structure

**Status:** Accepted

## Context

A scalable project requires a clear separation of responsibilities from
the beginning.

## Decision

Adopt the root structure: - backend - frontend - docs - scripts - data -
tests - infrastructure

## Consequences

**Advantages** - Clear organization - Easy scaling - Easier onboarding

**Trade-offs** - More folders initially.

## Alternatives Considered

-   Flat structure
-   Technology-only structure

## Future Impact

Provides a stable foundation.

## Review Trigger

If the project is split into multiple repositories.

## Related Session

Phase 2 → Session 1

------------------------------------------------------------------------

# ADR-0002: Version Control

**Status:** Accepted

## Context

Development history should exist from day one.

## Decision

Initialize Git before application code.

## Consequences

**Advantages** - Complete history - Safe rollback - Professional
workflow

**Trade-offs** - Requires discipline.

## Alternatives Considered

-   Initialize Git later

## Future Impact

Supports collaboration.

## Review Trigger

None.

## Related Session

Phase 2 → Session 1

------------------------------------------------------------------------

# ADR-0003: Repository Hygiene

**Status:** Accepted

## Context

Repositories should only contain source code and required assets.

## Decision

Use .gitignore to exclude secrets, caches, virtual environments and
generated files.

## Consequences

**Advantages** - Better security - Smaller repository - Cleaner commits

**Trade-offs** - .gitignore must evolve.

## Alternatives Considered

-   Track everything

## Future Impact

Protects repository quality.

## Review Trigger

When new tooling is introduced.

## Related Session

Phase 2 → Session 1

------------------------------------------------------------------------

# ADR-0004: Documentation Strategy

**Status:** Accepted

## Context

Architecture knowledge should be documented.

## Decision

Maintain documentation alongside development.

## Consequences

**Advantages** - Easier onboarding - Better maintainability

**Trade-offs** - Documentation requires maintenance.

## Alternatives Considered

-   Minimal documentation

## Future Impact

Documentation becomes a first-class artifact.

## Review Trigger

If documentation becomes difficult to maintain.

## Related Session

Phase 2 → Session 1

------------------------------------------------------------------------

# ADR-0005: License Strategy

**Status:** Accepted

## Context

The release model is not finalized.

## Decision

Create LICENSE now and choose the license before public release.

## Consequences

**Advantages** - Avoids premature legal commitment.

**Trade-offs** - Repository temporarily has no active license.

## Alternatives Considered

-   MIT immediately
-   Apache immediately

## Future Impact

Allows selecting the most suitable license later.

## Review Trigger

Before v1.0.

## Related Session

Phase 2 → Session 1

------------------------------------------------------------------------

# ADR-0006: GitHub Flow

**Status:** Accepted

## Context

A lightweight branching strategy best suits Screan.

## Decision

Use: - main - feature/* - hotfix/*

## Consequences

**Advantages** - Simple - Scalable

**Trade-offs** - Requires disciplined feature branches.

## Alternatives Considered

-   Git Flow
-   Main only

## Future Impact

Supports future collaboration.

## Review Trigger

If the team grows.

## Related Session

Phase 2 → Session 1

------------------------------------------------------------------------

# ADR-0007: Conventional Commits

**Status:** Accepted

## Context

Commit history should remain readable.

## Decision

Use Conventional Commits.

## Consequences

**Advantages** - Consistent history - Easier releases

**Trade-offs** - Small learning curve.

## Alternatives Considered

-   Free-form commits

## Future Impact

Improves maintainability.

## Review Trigger

None.

## Related Session

Phase 2 → Session 1

------------------------------------------------------------------------

# ADR-0008: Documentation Separation

**Status:** Accepted

## Context

Different documents serve different purposes.

## Decision

Separate README, ROADMAP and ADRs.

## Consequences

**Advantages** - Better organization

**Trade-offs** - More files.

## Alternatives Considered

-   Single documentation file

## Future Impact

Documentation scales cleanly.

## Review Trigger

If restructuring is required.

## Related Session

Phase 2 → Session 1

------------------------------------------------------------------------

# ADR-0009: Pre-Commit Verification

**Status:** Accepted

## Context

Accidental commits should be avoided.

## Decision

Run git status before every commit.

## Consequences

**Advantages** - Safer commits

**Trade-offs** - Minor extra step.

## Alternatives Considered

-   Commit directly

## Future Impact

Encourages disciplined workflow.

## Review Trigger

None.

## Related Session

Phase 2 → Session 1

------------------------------------------------------------------------

# ADR-0010: Staging Workflow

**Status:** Accepted

## Context

Changes should be reviewed before committing.

## Decision

Follow: 1. git status 2. git add 3. git status 4. git commit

## Consequences

**Advantages** - Intentional commits

**Trade-offs** - Slightly slower.

## Alternatives Considered

-   Direct commit

## Future Impact

Higher quality history.

## Review Trigger

None.

## Related Session

Phase 2 → Session 1

------------------------------------------------------------------------

# ADR-0011: GitKeep Strategy

**Status:** Accepted

## Context

Git ignores empty directories.

## Decision

Use .gitkeep until real files exist.

## Consequences

**Advantages** - Repository reflects architecture

**Trade-offs** - Placeholder files later removed.

## Alternatives Considered

-   Ignore empty folders

## Future Impact

Improves onboarding.

## Review Trigger

When directories contain source code.

## Related Session

Phase 2 → Session 1

------------------------------------------------------------------------

# ADR-0012: Initial Project Commit

**Status:** Accepted

## Context

The first commit establishes the project's baseline.

## Decision

Create a meaningful first commit with project structure and
documentation.

## Consequences

**Advantages** - Professional history - Clear baseline

**Trade-offs** - Slightly more setup work.

## Alternatives Considered

-   Empty initial commit

## Future Impact

Provides a reliable starting point.

## Review Trigger

None.

## Related Session

Phase 2 → Session 1
