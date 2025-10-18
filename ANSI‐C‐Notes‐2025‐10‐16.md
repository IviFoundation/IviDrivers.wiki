Agenda:

- Status review

- Action Items and PR Review

- Discussion Item Review

  1. [95](https://github.com/IviFoundation/IviDrivers/discussions/95)
Should close w/ PR #101
  2. [49](https://github.com/IviFoundation/IviDrivers/discussions/49) there is a proposal, try to close on approach today so we can write-up for next week.
  3. [90](https://github.com/IviFoundation/IviDrivers/discussions/90) need to discuss. Try for consensus today.
  4. This leaves compiler questions. #91 and #76.  Start with a discussion of [91](https://github.com/IviFoundation/IviDrivers/discussions/91), determine next steps.


### Status and Process reminder

1. Make a pass through the draft and identify (or close if they are easy) items for discussion items.
2. Work to closure on discussion items on-line and during meetings.  Incorporate in draft using PRs.
3. Second spec review, add new items as needed (go to 2).
4. Propose spec to Technical Committee.

Status:

- Completed a pass through the document, so focusing on Discussion Items

Looking forward:
 - 4 meetings including today before November face-face

### PR Review

PR [#101](https://github.com/IviFoundation/IviDrivers/pull/101), update Driver Identifier for different driver vendor and instrument vendor, also corrects typos/formatting errors. Note that 102 was created in error and has been closed.

### Actions

* Marcos/Brad - Do a PR on Library Load functions.  Should be optional - they will propose using either observation or prose making them optional.

* ACTION - Joe need to fix the formatting of \<Driver Identifier\> -- Included in PR [#101](https://github.com/IviFoundation/IviDrivers/pull/101)

* All - think about client allocated memory protocol, need for special cases for strings, please provide source code.

### Discussion

#### Locking functions

Should IVI-ANSI-C require a lock function?

    Makes logical sense however, customers can just use a mutex. We will not put this in the driver (same logic as IVI.NET (Core))


