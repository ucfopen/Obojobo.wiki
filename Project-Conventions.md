## This document describes how we run projects and the project boards.

* Work is done in two-week sprints.
***

* Each sprint uses a project board. Issues planned for that sprint are added manually into the **To do** column.
***

* When you start working on a feature assign yourself to the issue and move the issue in the project board to **In progress**. Create an issue branch on your fork of the main repository.
***

* When the feature is ready for review, create a pull request to merge your fork's issue into the main repository's dev branch for that sprint. Remove the issue card from the project board and add a card for the pull request to the **Needs Reviews** column. Make sure to leave a comment referencing the issue on the pull request itself. Preferably using the convention `closes #issueNumber` (https://help.github.com/articles/closing-issues-using-keywords)
***

* Two developers must review and approve a pull request before it's merged in. If the pull request requires changes move the pull request card to the **In Progress** column. If two developers have approved the pull request then tag the pull request with the **needs merge** label.
***

* Once that pull request is merged move the card to **Completed**.
***

* If we decide to not complete an issue or move it to another sprint, move any associated card into the **Won't Do / Abandoned** column.
