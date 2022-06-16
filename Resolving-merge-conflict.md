Command to revert main(local) branch to the main(repo) branch:
  - `git reset --hard HEAD^1` => This will revert the main(local) branch to the the previous commit(state) of the main(repo) branch.
  - The previous command is a case specific command that solve the conflict like presented in the videos. After looking at the problem, it was found out that the main(local) and main(repo) branches were diverging from the latest commit. Therefore by reverting the the previous commit , the main(repo) and the main(local) share the same timeline and code and by doing a `git pull origin main` after will bring the main(local) up to date with the main(repo).

You can use the command `git log` and `git log origin/main` to compare the commits history.


- Resolve merge conflict from github:
  * Use the UI on github to resolve the merge conflict

- Resolve the merge conflict locally from your workspace terminal:
  - Rebase the development branch from the main(repo) branch:
    * Change the history of the development branch and add the changes that other developer made before merging.
    * Checkout to your main(local) branch with `git checkout main`
    * Pull the changes from the main(repo)`git pull origin main`
    * Go back to the development branch with `git checkout <name of your branch>` ==> the branch that currently has a merge conflict.
    * `git rebase main` => At this point you will need to merge conflicts locally in the files where the conflicts appear on your workspace.
      * **curent change or HEAD** is what is currently on the main(repo) and **incoming change** is your changes.
    * You need to decide what version to keep: current/HEAD or incoming.
    * Save the file and go back to the terminal
    * `git status` will show that you are in the middle of rebasing your branch
    * You need to add your changes with `git add .` !! DO NOT COMMIT !!
    * You need to rebase with ``git rebase --continue`
    * You need to do a force push with `git push origin <name of your branch> -f`
    * Now you PR should be ready to merge without conflict on Github
    * Review and merge the code !

- Now checkout to your main(local) branch and pull the latest version from the main(repo):
  * `git checkout main`
  * `git pull origin main`

- Create a new branch to work on another functionality !
 