# Ansi-C Notes 2025-07-10

Agenda Items:

- Review process and state of repo
- Review PR that should align current draft with discussions at triannual IVI meeting.
- Collect issue list (things we need to discuss)

## Discussion

### Process and GitHub usage

We generally agreed to the following process for using GitHub:

- During meetings, Joe will take notes in the spec or in a wiki page for the current meeting.  After meeting, Joe will force a push into the repo to capture corrections and updates in the spec (and check in the wiki page).  Every meeting should contain a meeting summary in the wiki.

  In general, chairperson/lead will force merges that clean-up or facilitate process.  The history is there for everyone to see :).

- Weekly we will work through the issue list, and/or work through the document beginning to end (possibly pushing things into issue list), and/or review PRs.
  We will make some sort of ad hoc decision regarding putting content in a [!NOTE] or putting it in the issue list.

  We agreed we needed to group the issues and identify those that need to be discussed initially and those which can be discussed in parallel with the document review.

- We will always entertain PRs from members, but ideally they should mesh into discussions.  Numerous outstanding PRs with heavy discussions could be nightmarish to merge.  Perhaps PRs should be created that add issues and propose solutions in a way that they can be merged without coming to a complete conclusion??

- When the document is fully reviewed and the issues are all closed, do another complete review.

We agreed to use the GitHub facilities for Discussions and Wikis as follows:

- **Discussions** We will keep our working group issue list here
- **Wiki** We will keep our meeting notes here

### Review PR containing notes from last meeting

No comments, merged it live during meeting.

### Work on issue list

As noted in process discussion, we decided to create two lists and move the discussions to GitHub discussions so we can make better progress between meetings.

ED NOTE: I [JM] have created terse titles for discussion and listed below.
#### Things we need to discuss before digging into the spec:

1. **IVI-C and IVI-ANSI-C** Are there special consideration to ensure an IVI-C and an IVI-AnsiC Core driver can work together? (exist on same machine, be used in same application)
    - If we think about 2014 and 2026 coexisting.  Would a 2014 driver still comply since it is more specific requirement?  How do the specs relate? Expectation that a 2014 driver would still comply.  Expect them to coexist.

2. **Driver Meta-data** Do we want to pursue driver meta-data that would support same use-cases as .SUB and .FP files? (may not be complete before spec review starts, but needs some discussion at least).
3. **Shared Components** Do we need a IVI-AnsiC Core Driver Shared Component? (needs some air time, may not resolve till later).
4. **ABI Compatibility** What provisions do we need to include in the spec for ABI compatibility?  Especially regarding using and permitting use of *int* and *enum*
5. **Strong Typing** Need to discuss typing.  Do we want to permit stronger typing by:
    - Defining some common types such as "ResultType" for errors/warnings
    - We could specify a type for session, or we could  (as written here) either suggest or require driver-defined types.

***ACTION 2025-07-11*** Joe - Put starter discussions in Discussion area for these 5 areas

#### Things to mesh with spec review:

1. **Shared C/ANSI-C Sources** What do we want to do, if anything  to facilitate permitting driver vendors to share source between IVI-C and IVI-AnsiC?
2. **Instrument Classes** Do we want to consider extending IVI-AnsiC to common instrument classes (like IVI-C)?  Are there provisions we should make to enable that?
3. **Client Allocated Memory** Memory management - need to know sizes of things (e.g., arrays etc).  Do you do the "IVI Dance" to call with a null pointer then get the size?  Can we define a way to do this consistently.  Perhaps return the size instead of the error code?
4. **Library load functions** Good practice for libraries to have global initialize/finalize function so you can join worker threads you have in the background.  NI sees a need for this a lot.  Perhaps it could be optional but called out (important when loading the drivers in the background - need a way to clean it up before the process unloads).  Seems like, at least for Windows, these should be called in DLL_PROCESS_ATTACH/DETACH??  would we make that a requirement?
