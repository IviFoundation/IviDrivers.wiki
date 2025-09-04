Agenda:

- Status review

- Action Items and PR Review

- Discussion Item Review

## Actions

- Marcos to review the definition of DRIVER_IDENTIFIER and start discussion if it needs attention. (not available this week)
    - Marcos reviewed, has some concern,posted to discussion #77.

- Brad write up something on C name mangling
     - Nothing new

- Joe - look at creating prototypes for required functions and initializers
     - Done, will look at PR today.

- DONE Joe - start discussion on standard error ranges, and standard error returns.

- DONE Joe - create action item on function naming. Should probably be titled something like "function naming" and also include broader discussion especially re. use of things like nouns/verbs in the function name.

## Discussion

### Status and Process reminder

1. Make a pass through the draft and identify (or close if they are easy) items for discussion items.
2. Work to closure on discussion items on-line and during meetings.  Incorporate in draft using PRs.
3. Second spec review, add new items as needed (go to 2).
4. Propose spec to Technical Committee.

Status:

- Completed a pass through the document, so focusing on Discussion Items

Looking forward:
 - 10 meetings including today before November face-face

### PR Review


### Discussion Items

Status summary:

| Title | Comments | Status | Link |
| ---- | --- | --- | ---|
| Shared C/ANSI-C Source Code |Action not clearly required (?) | **Can we close:** 'No Action' | [47](https://github.com/IviFoundation/IviDrivers/discussions/47)|
| String Encoding | Some discussion.  Seems to be general agreement to recommend (not require) Unicode 8, which should play nice with SCPI instruments (ASCII).  Lean towards recommendation to avoid complicating PXI/AXIe instruments implemented in native Windows which may be Unicode 16.| **Can we do PR?** |[69](https://github.com/IviFoundation/IviDrivers/discussions/69) | 
|Library Load Functions |Some discussion, need to draw to closure.| Discuss Sept 4 | [50](https://github.com/IviFoundation/IviDrivers/discussions/50) |
|Client Allocated Memory #49 | Some discussion - no conclusions | Discuss Sept 4 | [49](https://github.com/IviFoundation/IviDrivers/discussions/49)|
| What doc and debug provisions do we include |Discussion seems to have concluded, someone needs to volunteer to do a PR on spec. Tied into deliverables discussion.| Combine with #76 | [51](https://github.com/IviFoundation/IviDrivers/discussions/51)
| Deliverables from driver||Discuss Sept 4| [76](https://github.com/IviFoundation/IviDrivers/discussions/76)|
| Case of Driver Identifier|| Mostly a matter of what "looks good".  Need some broad attention (off-line?)| [77](https://github.com/IviFoundation/IviDrivers/discussions/77)|
| Function names || Need proposal (?).  Current draft could be used if we agree to it.| [79](https://github.com/IviFoundation/IviDrivers/discussions/79)|
| Error ranges and standard errors|| Technical Question needs resolution. | [80](https://github.com/IviFoundation/IviDrivers/discussions/80)|