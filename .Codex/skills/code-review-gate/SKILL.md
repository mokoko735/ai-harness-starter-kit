---
name: code-review-gate
description: Use after feature, bugfix, API, DB, harness, frontend, or infrastructure changes and before claiming completion.
---

# Code Review Gate

## Purpose

Prevent "it seems done" from becoming the completion standard. Review bugs, contract mismatches, missing tests, missing docs, and deleted test coverage.

## Review Order

1. Check changed files.
2. Group changes by area:
   - frontend
   - backend
   - harness
   - worker/scheduler
   - schema
   - docs
   - infra
   - tests
3. Identify behavioral risks.
4. Check test additions, modifications, and deletions.
5. If a test was deleted, record why and what replaces it.
6. List findings by severity.
7. Fix required issues or record why they are deferred.
8. Save review notes under `artifacts/reviews/{date}-{topic}.md` when the change is meaningful.

## Review Questions

- Does the API response match frontend usage?
- Does the DB schema match persistence logic?
- Are raw inputs preserved when preservation matters?
- Are derived outputs traceable to their source inputs?
- Are failed states visible instead of hidden?
- Are AI/tool output errors handled?
- Are retries, timeouts, and stale running jobs considered?
- Does the harness output match backend storage contracts?
- Are tests covering the most important boundary?
- Were any tests deleted?
- Do planning docs need updates?

## Test Preservation Rule

Do not delete these without explicit reason:

- requirement tests
- bug reproduction tests
- API/DB/schema/pipeline contract tests
- regression tests for previous failures
- tests that guard common AI mistakes

Deletable with explanation:

- one-off scratch tests
- tests based on a wrong assumption
- tests replaced by clearer equivalent coverage
- files that were never part of the suite

## Output Template

```md
# Review: {topic}

## Findings

- [severity] file:line - description

## Open Questions

-

## Required Fixes

-

## Test Changes

- Added:
- Modified:
- Deleted:
- Deletion reason:
- Replacement coverage:

## Verification Needed

-
```

