# GitPod workflow 


## Cretae workspace / Code and create PR

Here are a few explanations on how to proceed about coding, creating a PR and reviewing and merging the code to the main branch.
Youtube videos are availablle from the CI slack (https://code-institute-room.slack.com/archives/C03HR93TATH/p1655295935261189)

1- You should create a workspace from the main repo by clicking on the green Gitpod button on the top-right of the repo under the '<>code' tab.
2- On gitpod in your workspace you should create a branch to work on. You will not be able to create a pull request from the main branch.
  - Before creating a branch type `git pull origin main` in order to make sure that you have the most up to date version of the project.
  - Type this command in the terminal to create a branch `git checkout -b <name of your branch>`. This will create and switch the branch. Note that the name of your branch should include the functionality you are working on for better practice and workflow. If more than one person are working on the same functionality then include your name too so we can differentiate them.
  - It is always good to check your branch and any development on it with the `git status` command.
  - To create a Pull Request (PR) you will need to add / commit and push your work with the following commands:
    * `git add .`
    * `git commit -m "commit message"`
    * `git push origin <name of your branch>`
  - You PR should be created.
  - Your PR needs to be reviewed before merging into the main branch to avoid and fix merge-conflicts.
  - Checkout from your 'working' branch to your main branch and do a `git pull origin main` to make sure you have the latest version and then create a new branch and so on ...
    
## Workflow command

- `git pull origin main`
- `git checkout -b <branch-name>`
- get some coding done
- `git add .`
- `git commit -m "commit message"`
- `git pull origin <branch-name>`
- merge the code from github if no conflicts
- `git checkout main`
- `git pull origin main`
- create new branch and so on ...

