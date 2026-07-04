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