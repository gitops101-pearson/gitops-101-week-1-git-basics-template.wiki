# Homework 2

## Join Classroom
1. Visit https://classroom.github.com/a/Bq5nrAdE
2. Select your name from the list if prompted
3. Go to your email and accept the invite to the class
4. Go back to https://classroom.github.com/a/Bq5nrAdE
5. Copy the repository into your clipboard
![accept_invite](./screenshots/accept_week2_assignment.png)
6. Follow the steps in the [Clone Repository](#clone-repository) section in the Homework assignment

## Clone Repository
**On Windows**
1. Open Command Prompt
2. Run the command: `cd Documents`
3. Type `git clone`
4. Add a space after the word **clone**
5. Then right click the command prompt window to paste the URL that you copied from the previous section
6. You should now see something like this: `git clone git@github.com:gitops101-pearson/week-2-introduction-to-automations-<USERNAME>.git`
7. Press **enter**. You should see in Command Prompt cloning your repository
8. Enter the command `dir` and you should see the folder titled `week-2-introduction-to-automations-<USERNAME>` where `<USERNAME>` is the name of your GitHub username
9. Go to the [**Create a new branch**](#create-a-new-branch) section

**On Mac**
1. Open Terminal.app
2. Run the command: `cd ~/Documents`
3. Type `git clone`
4. Add a space after the word **clone**
5. Then click on Edit -> Paste in the menu bar
6. You should now see something like this: `git clone git@github.com:gitops101-pearson/week-2-introduction-to-automations-<USERNAME>.git`
7. Press **enter**. You should see in Command Prompt cloning your repository
8. Enter the command `ls` and you should see the folder titled `week-2-introduction-to-automations-<USERNAME>` where `<USERNAME>` is the name of your GitHub username

> [!NOTE]
> If you need help with this cloning the repo check out the following link for a demo:
> https://drive.google.com/file/d/10H084yb7YikqhbQoQ5WalOGGxg4etWbr/view?usp=drive_link

## Add GitHub Actions
1. Open Visual Studio Code. You can open it directly from the repository in GitHub
![vscode_github](./screenshots/open_vscode_from_repo.png)
2. Click File -> Open Folder then select the repository you clone on your machine from the previous section.
3. Create a folder called `.github` 
![vscode_create_folder](./screenshots/vscode/create_folder.png)
4. Select the `.github` then create a new folder called `workflows`
5. Select the `.github/workflows` folder then create a new file called `checks.yml`
![vscode_create_file](./screenshots/vscode/create_file.png)
6. Copy and paste the following into the `checks.yml` file
```
name: HTML Check

on: [pull_request]

jobs:
  check-html:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Clone Repo
        run: echo "HTML checked!"
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v6
      - name: Check HTML
        run: | 
          npm install -g htmlhint 
          htmlhint *.html
```
7. Click on the Version Control button and stage the `checks.yml`
![vscode_vs](./screenshots/vscode/git_extension.png)
8. Create a message and commit the changes
9. Click on **Sync Changes** button to push up your changes
![vscode_sync_changes](./screenshots/vscode/sync_changes.png)
10. Click **Ok, Dont Show again** if you get the message: *This action will pull and push commits from...*

## Create a Pull Request 
1. Go to your repository in github.com
2. Switch your branch to the branch you created
![github_switch_branch](./screenshots/github_switch_branch.png)
3. Create a pull request
4. Verify that you see two green checkmarks
![github_green_checkmarks](./screenshots/github_green_checks.png)


## Break the build
1. Go back to Visual Studio Code and remove the `<title>Team Website</title>`
![vscode_remove_title](./screenshots/vscode/remove_title.png)
2. Stage, commit and push changes 
3. Go back to your open pull request and notice that one of your checks have failed
![github_failed_check](./screenshots/github_failed_check.png)
4. Click on **HTML Check / lint (pull_request)** link
![github_lint_check](./screenshots/github_lint_build.png)
5. Check to see what the reason it failed. Take a screenshot and post it as a comment in the pull request.
![github_attach_img](./screenshots/github_attach_image_comments.png)

## Fix the build
1. Go back to Visual Studio Code and add `<title>Team Website</title>` 
![vscode_add_title](./screenshots/vscode/add_title.png)
2. Stage, commit and push changes 
3. Go back to your pull request and verify that all checks are green
4. Click on the **Merge Button**
![github_merge_button](./screenshots/github_merge_button.png)

> [!NOTE]
> Review [Homework 1](https://github.com/gitops101-pearson/gitops-101-week-1-git-basics-template/wiki/Week1#stage-a-change) if you need help with how to stage files, commit and push/publish your changes
