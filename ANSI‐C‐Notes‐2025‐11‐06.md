### Agenda

- Status review
- Action Items and PR Review

### Process

- Move to detail read-through next week, at that time determine next steps in terms of final review period and updates.

### Status and Discussion

#### Status/Discussion

- Joe merged PRs discussed last week
- Joe created and merged a PR to provide section-level context on hyperlinks into IVI Core specification
- Three new PRs
    - Clarity on Windows Requirement [PR #112](https://github.com/IviFoundation/IviDrivers/pull/112)
    - Change to Driver Identifier per NI request [PR #113](https://github.com/IviFoundation/IviDrivers/pull/113)
    - Additional paragraph with *recommendation* to consider package managers [PR #115](https://github.com/IviFoundation/IviDrivers/pull/115)
- Other work
    - Do we need a PR on Library Load functions (or do we need this?)

#### Discussion 

Agree to PR 115 and 113, want to discuss 112 more so it will be on the agenda for next week.  Impacts both the Python and ANSI-C Specs.

Regarding PR Library Load functions -- nothing in the spec precludes them in anyway.  However, if they are present, if architected carefully they are optionally called by the client to improve performance.  These load/unload functions need to include reference counts so that multiple clients are managed properly (no premature unloads).  If a client does not use the library load functions they should be successful, but it may be inefficient because creating a session may do extra work every time.

Could always add this in the future.  No action for now.

For next week:

1. Joe merge
2. Joe remove double spaces redundant/missing backslashes, check md lint again, OK to merge those "invisible changes"
3. Need to discuss Windows requirement -- Driver Working Group??
4. So next week - do a carefully read-through of the spec.   If no issues, forward to TC for the 45 day review.  If they are issues, we will carry into Thursday meeting or try to resolve next week.




