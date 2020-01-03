## Open versus closed issue

An issue is closed as soon as we check-in the fix in the "master" branch on github. This does not mean that the fix is also in the latest release. If an issue is fixed in the "develop" branch but not yet merged into the "master" branch, it will be tagged with the "fix available" label.

When a issue is closed it should refer to the code commit that contains the fix. To find out whether a fix is released or not, follow this link and see if the commit is included in any releases. This works because github lists any tags that have the commit in their history on top of the commit page. Since we create a tag for each release it is easy to track whether a fix is included in a release or not.

Issues that are labelled by "invalid" or "won't fix" are closed as well, in this case there isn't a fix, but closing the issue means it is removed from the list of pending work.


## Filing a new issue

1. Please report only 1 thing per issue "ticket"
    - For the workflow to work we need to be able to say "fixed" or "not fixed", not "a & c fixed, but not b"
    - issues combining multiple items will be rejected as "invalid"
2. Please search existing issues (open and closed) to see if the issue already exists in the system
    - having many duplicates in the system clogs up the workflow 
    - however, when in doubt whether it is indeed the same, don't "piggy back" on an existing issue, just open new and refer to existing items you think are relevant
3. Please describe what is the problem
    - adding suggestion for the solution is always good, but a solution without a problem description will be rejected
    - for feature requests, describe the "use case" that would benefit from the new feature -- what does it help you doing?

## Labels

[Issues by label](https://github.com/jaap-karssenberg/zim-desktop-wiki/labels)

**Priority**
- `Prio Critical` --> critical priority
- `Bug` --> high priority
- `Regression` --> high priority
- `Accessibility` --> high priority

Issues with none of these labels are considered "normal" priority

**Categories**
- `Bug` --> Crashes, in general with stack trace to a specific line number in the code
- `Regression` --> Things that stopped working compared to previous releases and were not intended to be deprecated
- `Maintenance` --> Improvements of the code base that are generally not seen by the user
- `Enhancement` --> New features requested, new use cases, new plugin ideas etc.
- `Documentation` --> Improvements to the manual and other project documentation
- `Question` --> Not an issue but a question of one kind or another
- `Accessibility` --> Related to functionality for visually impaired users, or otherwise making the application available to all users
- `Usability` --> Annoyances in the normal use, e.g. when behavior deviates from expectation based on other applications, or where features miss an option that would make it much more useful -- these are in fact small "enhancement" items

**Status**
- `Needs info` --> Issue not fully clear, need more information from submitter
- `Needs investigation` --> Issue clear, but unclear root cause or unclear how to solve -- help to detail out the solution appreciated 
- `Needs testing` --> Some fix available, but need to be tested by submitter or anyone suffering the same issue -- typically used why the solver cannot reproduce the issue 
- `Fix available` --> fix available as code either in private repository, or in some other place, once committed to main code base, issue will be closed
- `Won't fix` --> acknowledge there is an issue, but won't be able to fix it
- `Duplicate` --> duplicate of another issue
- `Invalid` --> not a valid issue report, either not an issue, or not reported in a way that we can follow up easily

## Milestones & projects
Both milestones and projects are a way to track a subset of issues. Typically we use a milestone for releases. Also experimenting with projects, but no clear on the usefulness yet.

## Processing ##
- Items without label are considered "new" and should be categorized for proper follow up [list of new issues](https://github.com/jaap-karssenberg/zim-desktop-wiki/issues?q=is%3Aissue%20is%3Aopen%20no%3Alabel)
- Items with on of the "needs ..." labels and no activity for more than several months are candidates for  closing as "expired" (TODO add link to query here)
