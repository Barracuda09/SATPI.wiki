- If you like (or need) to add a new feature or fix.
  Then create a new branch to start working on this. With this command you will create a
  branch `add-new-feature` and checks it out or switches to this new branch:<br>
  `git checkout -b add-new-feature`

- Check with this command that we are switched to the correct branch:<br>
  `git branch`

- Now you can start working on this feature:<br>
  `git status` -> _This will check the status of changed or added files_<br>
  `git add --all` -> _Will stage(add) all changed (new, modified, and deleted) files_<br>

- When you are finished with the new feature, commit this (with GPG-sign -S) to the new branch:<br>
  `git commit -S -m "Added some cool feature"`

- When you need to work on a different branch, and you are not finished to commit these changes,
  you can stash the changes before checking out this different branch:<br>
  `git stash` -> _Now the changes are stashed(saved)_<br>

  When returning to this branch you can unstash(recall) the changes with and maybe before
  rebase(update) from master:<br>

  `git rebase master` -> _Now this branch is rebase(updated) with master_<br>
  `git stash pop` -> _Now the changes are unstashed(recall changes)_<br>

- Now we need to merge this with master with:<br>
  `git checkout master` -> _Switch back to master_<br>
  `git merge add-new-feature` -> _Merge branch `add-new-feature` with master_<br>
  `git status` -> _Will show the conflicting(unmerged) files (if any occure)_<br>
  `git branch -d add-new-feature` -> _Delete (if not needed anymore) the `add-new-feature` as it is not needed anymore_<br>

- When conflicts occure when merging:<br>
  `git status` -> _Will show the conflicting(unmerged) files_<br>

  Open these file in your editor and resolve the problems by looking for	`<<<<<<< HEAD` etc.<br>

  `git add file.ext` -> _Now stage(add) the resolved file_<br>
  `git status` -> _Check if the merge conflict is correctly resolved_<br>
  `git commit -m "merged with resolved conflicts"` -> _Commit the merge conflicts_<br>
  `git branch -d add-new-feature` -> _Delete the `add-new-feature` as it is not needed anymore_<br>
