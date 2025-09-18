Agenda:

- Status review

- Action Items and PR Review

- Discussion Item Review

## Actions

- DONE Marcos to review the definition of DRIVER_IDENTIFIER and start discussion if it needs attention. (not available this week)
    - Marcos reviewed, has some concern, posted to discussion #77.

- DONE Brad write up something on C name mangling
     - See PR

- ALL: Reminder to everyone to review the first 3 discussion items listed below, we will discuss as needed this week, and close if quiet for another week. (47, 69, 77)

## Discussion



### Status and Process reminder

1. Make a pass through the draft and identify (or close if they are easy) items for discussion items.
2. Work to closure on discussion items on-line and during meetings.  Incorporate in draft using PRs.
3. Second spec review, add new items as needed (go to 2).
4. Propose spec to Technical Committee.

Status:

- Completed a pass through the document, so focusing on Discussion Items

Looking forward:
 - 8 meetings including today before November face-face

### PR Review

  - PR #81 Rewrite of required functions (including the new prototypes)
  - PR #87 Prose on ABI compat, name mangling, enums

### Discussion Notes

During discussion of PR on functions two items came up:

1. Should we use the full client allocated memory protocol for all returned strings in this API, or perhaps dictate a size?

2. Marcos is going to start a discussion regarding a possible change to the error message function.  May want two different semantics - 1) to look up the error message for an error code 2) get the message (with contextual information) for the most recent error.  This latter behavior needs to consider how to clear the old errors.

3. (action for Joe) - Regarding stable ABI PR, and the statements about C++ implementation and C++ source:  seems reasonable, accepted the PR, but Joe will start a discussion and check with Keysight marketing about implications of C++ source satisfying the source code requirement for SCPI devices.   We all agree that implementing in C++ is certainly fine if only binary files are distributed as long as they are callable from C99, and are suitably tested.  Brad will update.  Note the nomenclature, we don't talk about binary drivers, we talk about "if source code is required....".


