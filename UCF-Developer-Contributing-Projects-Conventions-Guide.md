# Creating issues

* Give issue at least two labels
* Milestones: If you know the release milestone it should be under, use that. If it's a wishlist "someday" type of feature assign the "On Hold - Future Release Issues" milestone. Otherwise leave it blank and the project managers will assign it as desired.
* Project: Leave blank

# Working on issues

* Only work on issues in the upcoming release milestone. 
* Exception: If the upcoming release milestone has no unassigned issues you can work on features in the next release milestone.
* Make sure to assign yourself to the issue that you're working on. If you abandon the issue remove yourself as the assignee.
* After working on an issue you must submit one PR review on an issue that doesn't have two approved reviews yet (unless none exist).

# Creating pull requests

* Pull requests should be created from your fork.
* If you know the dev branch it should be under assign the base to that dev branch. Otherwise, leave as master and the project managers will re-assign as desired.
* In the description write "Fixes #IssueNumber" on the first line if this PR will fix an issue.
* Assign "ucfopen/obojobo-next-devs" as the Reviewer

# Re-requesting reviews

* If you've addressed a PR review and are ready for a re-review, hit the rotating circle icon next to the obojobo-next-devs user in the Reviewers column.

# Merging in PRs

* Pull requests typically will only be merged in if all tests pass and they have two approved reviews. 
* Exceptions apply for hot fixes or critical issues.

# Releases

* Releases are held in two week sprints:

| Day |   | Task |
| --- | --- | --- |
| Week 1 - Dev & Review |
| 1 | Monday | Push previous release to prod, begin next release |
| 2 | Tuesday | |
| 3 | Wednesday | Cohort meeting 1 – How is it going? |
| 4 | Thursday | |
| 5 | Friday | |
| Week 2 - Dev & Review |
| 6 | Monday | |
| 7 | Tuesday | |
| 8 | Wednesday | Cohort meeting 2 – How is it going? |
| 9 | Thursday | |
| 10 | Friday | Package up release, create release notes, organize next release |
| Week 3 - Testing, Release, Cleanup Week |
| 11 | Monday | Push to QA, Recover any stale issues, file new issues into milestones |
| 12 | Tuesday | |
| 13 | Wednesday | Bug Safari? Cohort meeting 3 – What do we need to drop?, last minute issues, concerns, etc. Add docs. |
| 14 | Thursday | Bug Safari, cut features as needed. Add docs. |
| 15 | Friday | Package up release, create release notes, organize next release |
