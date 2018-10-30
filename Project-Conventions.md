This document describes how we run projects and the project boards.

* Work is done in two-week sprints.
* Each sprint uses a project board. Issues planned for that sprint are added manually into the **To do** column.
* When you start working on a feature assign yourself to the issue and move the issue in the project board to **In progress**. Create an issue branch on your fork of the main repository.
* When the feature is ready for review create a pull request to merge your fork's issue into the main repository's dev branch for that sprint. Remove the issue card from the project board and add a card for the pull request to the **Needs Reviews** column.
* Two developers must review and approve each pull request before it's merged in. If the issue requires changes move the card to the **In Progress** column. If two developers have approved the pull request then tag the pull request with the **needs merge** label.
* Once that pull request is merged move the card to **Completed**.
* If we decide against completing an issue or an issue is moved to another sprint then move any associated card into the **Won't Do / Abandoned** column.


It's strongly recommended that at least one of those reviewers has not been involved with the issue (who may be able to catch a problem that the issue developers may have overlooked)
