Agenda Items:

- Review process and form, are things going OK?
  - Status of distribution list and official invitation for these meetings (Joe's will expire next week)
  - OK for Joe to change the branch name from Ansi-C to ANSI-C, it will break branches!!
  - Strategy for combing out other issues and getting to closure

- Discuss the Discussion Items marked 'urgent'

  - ABI Compatibility
  - Strong Typing (marked as closed :)
  - Driver Metadata
  - Shared Components
  - IVI-C and IVI-ANSI-C

- Review other discussion items or spec

## Discussion

### Getting to "complete the spec"

1. Handful of discussion items to close first (listed above)
2. In the weekly meeting make a pass through the draft and identify (or close if they are easy) items for more discussion.  And Create discussion items.
3. Work to closure on discussion items on-line and during meetings.  Includes incorporating in the draft.
4. When all known discussion items are closed, fully review spec in weekly meeting, capture in-line changes and issues.
5. Have a draft to move forward with.

### Process on GitHub discussions Open -> Answered -> Closed (??)

Case in point: Joe had an action to update return values to be int32_t in draft spec. Recorded in Discussion item.  Generated PR and closed (maybe a mistake?).

Do we use the discussion status?

- Open - under discussion
  - Identify the progress appropriately in the discussed, but do not close till PR merged.
- After PR is merged


ACTION: Joe create a PR on typedef casing per discussion today.

ACTION: Marcos to review the definition of DRIVER_IDENTIFIER and start discussion if it needs attention.

### Question about 2-functions per property (get/set) (related to typing)

NI has drivers with 100s of properties.  They may want to get/set/reset/get with flags such as coerced or user.  They are worried about bloating the API.  grpc for remoting could get awkward.

So, advantages to type safety with get/set (strong typing, editor command completion, extend property model in parallel with OO languages such as Python/.NET).  What about dynamic use cases, such as exporting to a file.

We do not see any limitation in the spec to having a driver also provide VXIp&p style get/set functions. That is, a generic ID based scheme. If/when we define class drivers will need to consider if the  ID based scheme is provided.


