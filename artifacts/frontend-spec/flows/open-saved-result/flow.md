# Flow: Open Saved Result

## Goal

User opens a completed result from Library.

## Steps

| Step | Actor | Action | Expected UI |
| --- | --- | --- | --- |
| 1 | user | opens Library | completed result list |
| 2 | user | clicks card/title | workspace route |
| 3 | frontend | loads result API | loading then detail |

## Verification

- Library includes completed results only.
- Card/title click navigates correctly.
- Workspace shows result and evidence.

