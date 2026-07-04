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