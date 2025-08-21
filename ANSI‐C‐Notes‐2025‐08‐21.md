Agenda Items:

- Quick process and status review

- Action Items and PR Review

- Keysight new topics

- Spec review

## Actions

ACTION: CLOSED - Joe create a PR on typedef casing per discussion today.  NOT CLOSED.  Will re-format the table as noted in the PR.  Also discussion confirmed plan to use upper-case for typedefs and structs.

ACTION: Marcos to review the definition of DRIVER_IDENTIFIER and start discussion if it needs attention. (not available this week)

ACTION: CLOSED - Brad - write up PR on enum approach and ABI.

ACTION: Brad write up something on C name mangling

ACTION: CLOSED - Joe will write-up prose for spec per the IVI-C / IVI ANSI-C Discussion item.

ACTION: CLOSED Joe - organize Discussion items, make sure we have status of each to track.

ACTION: Everyone - please bring any Discussion items forward, and be prepared for spec first pass draft read-through next week.

## Discussion

### Status and Process reminder

1. Make a pass through the draft and identify (or close if they are easy) items for discussion items.
2. Work to closure on discussion items on-line and during meetings.  Incorporate in draft using PRs.
3. Second spec review, add new items as needed (go to 2).
4. Propose spec to Technical Committee.

Status:

- See: <https://github.com/IviFoundation/IviDrivers/wiki/ANSI%E2%80%90C-Discussion-Item-Status>
- Need to complete item 1 (second pass through spec)

Looking forward (2025-08-21):
 - 12 meetings including today before November face-face
 - If we scan draft and generate discussion items for about 2 weeks, leaves 10 weeks to work on technical items
 - Suggests strong draft for face-face

### PR Review

in-line

Brad's PR on enums -- discussed, brad will make a couple of changes, let Joe know and he will merge.

PR #70 -- merge as amended

Discussed PR #73 re. relationship to IVI-C.  Agreed to keep it on the agenda for next week so we can discuss more if we like.


### Keysight new topic

Recommend that IVI require static libraries as well as dynamic, but spec just says "binaries for the compiler".  l

Perhaps we should open a discussion item on what should be included in the driver delivery package.  Similar to debug symbols, do not want to require static libraries all the time do to overall size.  Probably most vendors will have multiple deliverables, might need to suggest conventional naming?  Availability of various bits and pieces.

ACTION: JOE - Start new discussion on the archive content and need for multiple archives.
ACTION: JOE - Create a discussion on use of Driver Identifier in snake case symbols
ACTION: 


### Spec Review
