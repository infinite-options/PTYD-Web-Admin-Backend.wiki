This workflow will follow a procedure using `git rebase`. No contributors should directly work on the master branch, and no two contributors should work on the same local branch. When work on a local branch is complete, all commits of that branch will be squashed to 1 commit and the contributor will open a pull request on GitHub.
### Verify master is up to date
Before beginning work on a new feature or issue, always make sure your master is up to date.
1. Run `git fetch origin` to fetch all updates on the whole project
2. Run `git checkout master && git pull` to make sure your local master is up to date.
### Create a local branch
Each new feature, bugfix, etc. will be done in a new local branch. Each commit to the branch will only be pushed to the forked repository.
1. Create a new local branch on your repository: `git checkout -b feature/Feature-Name`
2. Run `git status` to highlight untracked or unsaved changes in red and tell you what local branch you are on
3. Use `git add` to add files you wish to track.
    - You can add a single file with `git add <filename>`
    - Add everything with `git add *` or `git add .`
    - Discard changes on a file with `git checkout -- <filename>`
4. When you are sure of your changes, run `git commit -m "Commit Message"`, with a brief summary of your changes
5. Synchronize your changes with the remote repository on GitHub by running `git push -u origin feature/Feature-Name`.
### Finalize changes
Once you are ready to finalize your branch to the master copy of the project, you will squash your branch's commit history to 1 commit, rebase the branch, and then open a pull request.
1. First, make sure your local master is up to date by running `git checkout master && git pull`. Your local master will now contain any new commits added to the remote repository's master branch.
2. Return to your branch: `git checkout feature/Feature-Name`
3. Run `git rebase -i master` to start the rebase process. An editor will open a log of commits.
4. Squash all commits to 1 commit. `pick` only the first commit and `squash` every other commit. Save and exit the editor.
5. You may need to fix some merge conflicts. Simply run `git status` to see which files need to be manually fixed and then add them with `git add`. Finish with `git rebase --continue`
6. Another editor will appear asking for a commit message for your new single, consolidated commit. Write a description of the branch's work as a whole, save, and exit the editor.
7. Push to your forked repository by running `git push -u origin feature/Feature-Name`, or `git push --force origin feature/Feature-Name` if you've already pushed to the fork previously.
8. Open a Pull Request using GitHub's UI to notify the maintainer of the original repository that your rebased branch is ready to be merged.
## Questions
- If you need help with any of these, contact jpark3@scu.edu