# Creating Issues:
* Short title
* Add label
* Add assignee
* Add milestone

# Closing Issues without Pull-Request:
Add a Comment on why and how the Issue was resolved.

# Working on an Issue:
1. Open a new Branch with a name somewhat resembling the Issue title.
    * 'git checkout main' 
    * 'git pull'
    * 'git checkout -b "branch name"'
    * 'git push --set-upstream origin "branch name"'
2. Open a Pull-Request for the Branch and Issue.
3. Do your work, commit your changes with useful Commit messages.
    * Only merge into main or other "bigger" branches.
    * Add "Closes #`ISSUE NUMBER`" in first Comment.
    * Add label of the Issue it closes.
    * Add assignee.
    * Add milestone of the issue it closes.
    * Add a reviewer, when it needs to be reviewed and merged.
4. Test your work, is the problem the issue mentioned solved?
5. Ask for a Merge to the main branch.
6. If the merge was successful, delete the used branch.