# 04. Frontend Living Spec

## Purpose

Frontend work must preserve user intent and visual consistency. Do not rely only on reading code and imagining the screen.

Use `artifacts/frontend-spec/` for:

- page specs
- component specs
- flow specs
- baseline screenshots
- state screenshots
- Browser verification checklists

## Required Pages

Adjust names for the project domain.

```text
home
queue
dashboard
library
workspace/result
```

## Baseline Rule

A screenshot becomes a baseline only after the screen is verified.

When a baseline changes, record:

- date
- file
- reason
- whether the change was intentional

## Browser Verification Rule

After frontend changes, verify:

- route opens
- sidebar/topbar layout is preserved
- key actions work
- loading/empty/error states exist
- data from API renders correctly
- removed buttons/text did not reappear
- screenshot roughly matches the baseline

## Regression Examples

Avoid:

- re-adding buttons the user removed
- showing fake data as completed real results
- changing layout during framework migration without intent
- using internal UUID fragments as user-facing citations
- hiding failed jobs in a "completed" surface

