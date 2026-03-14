# Homework 1

## Setup

### Install Visual Studio Code
1. Go to https://code.visualstudio.com/Download
2. Install the program for your operating system. Below is an image to help you select the correct one
![install_vscode](./screenshots/vscode/install_vscode.png) 

### Install Git
1. Click [here](https://github.com/git-for-windows/git/releases/download/v2.53.0.windows.2/Git-2.53.0.2-64-bit.exe) for Windows
    - Open Command Prompt
    - Enter the command: `git --help`
    - Check to see if you see a bunch of commands listed like below

![windows_git_install_check](./screenshots/windows/git_help_windows.PNG)

2. For Mac you will need to a do a few more things:
    - Open Terminal.app
    - Copy and paste the following command into the terminal: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)`
    - Then copy and paste the following command the terminal: `brew install git`
    - Enter the following to check that git was installed correctly: `git --help`. You should see a bunch of commands listed similar to the following: the 

### Generate SSH Keys

**On Mac**
1. Open Terminal.app
2. Run the following commands. Run each command one after the other:
```
cd ~/.ssh
ssh-keygen -t rsa -b 4096
```
3. You will be asked to enter a name for the key. Click enter
4. You will be asked to enter a passphrase for the key. Click enter
5. Run the following command to copy the public key to your clipboard: 
```
cat id_rsa.pub | pbcopy
```
6. Go to the [**Copy public key to GithHub**](#copy-public-key-to-github) section

**On Windows**

1. Open Command Prompt
2. Run the following commands: Run each command one after the other:
```
cd ~/.ssh
ssh-keygen -t rsa -b 4096
explorer .
```
3. You should see Windows Explorer opened on your screen
4. Right click on the **id_rsa.pub** file. 
![id_rsa_pub_win](./screenshots/windows/id_sa_pub.PNG)
5. Click on **Open With**
6. Navigate and select **Notepad**
7. Select all the content of the file
8. Right click then select copy
9. Go to the [**Copy SSH URL**](#copy-ssh-url) section

### Copy public key to GitHub
1. Open your browser and go to github.com
2. Login into GitHub
3. Click on your **Profile** on the top right corner then click on **Settings**
![gh_profile_settings](./screenshots/github_settings.png)
4. Click on **SSH and GPG keys** on the left panel
![github_ssh_keys_panel](./screenshots/github_ssh.png)
5. Click on the **New SSH key** button
![github_add_key](./screenshots/github_new_ssh.png)
6. Click on the text box labeled **Key**
![github_add_ssh_text_key](./screenshots/git_ssh_new_key_text.png)
7. Paste the public key from the previous section. It should look similar to the image below:
![github_pasted_key](./screenshots/github_ssh_key_pasted.png)
8. Click on the text box labeled **Title**
7. Enter a title (for example: laptop)
![github_ssh_title](./screenshots/github_new_ssh_title.png)
8. Click on the **Add New Key**
![github_add_key](./screenshots/github_add_ssh_key.png)
9. Go to the [**Copy SSH URL**](#copy-ssh-url) section

    
## Copy SSH URL 
1. Go to https://github.com/orgs/gitops101-pearson/repositories
    - Note: You should be logged in already. If not login
2. Look for your repository. It should be called **week-1-git-basics-<USERNAME>** where `<USERNAME>` is the name of your GitHub username
3. Click on the **Code** button then click on the **SSH**, finally click on the copy button
![copy_ssh](./screenshots/copy_ssh_url.png) 
4. Go to the [**Clone Repository**](#clone-repository) section

## Clone Repository

**On Windows**
1. Open Command Prompt
2. Run the command: `cd Documents`
3. Type `git clone`
4. Add a space after the word **clone**
5. Then right click the command prompt window to paste the URL that you copied from the previous section
6. You should now see something like this: `git clone git@github.com:gitops101-pearson/week-1-git-basics-<USERNAME>.git`
7. Press **enter**. You should see in Command Prompt cloning your repository
8. Enter the command `dir` and you should see the folder titled `week-1-git-basics-<USERNAME>` where `<USERNAME>` is the name of your GitHub username
9. Go to the [**Create a new branch**](#create-a-new-branch) section

**On Mac**
1. Open Terminal.app
2. Run the command: `cd ~/Documents`
3. Type `git clone`
4. Add a space after the word **clone**
5. Then click on Edit -> Paste in the menu bar
6. You should now see something like this: `git clone git@github.com:gitops101-pearson/week-1-git-basics-<USERNAME>.git`
7. Press **enter**. You should see in Command Prompt cloning your repository
8. Enter the command `ls` and you should see the folder titled `week-1-git-basics-<USERNAME>` where `<USERNAME>` is the name of your GitHub username
9. Go to the [**Create a new branch**](#create-a-new-branch) section

> [!NOTE]
> If you need help with this cloning the repo check out the following link for a demo:
> https://drive.google.com/file/d/10H084yb7YikqhbQoQ5WalOGGxg4etWbr/view?usp=drive_link

## Create a new branch

1. Open Visual Studio Code
2. Click on **File** -> **Open Folder**
![open_folder](./screenshots/vscode/open_folder.png)
3. Make a change. For example, click on the **index.html** then add the following: `<h2>This is a header</h2>`
4. Click on the **Source Control** button or press **Ctrl-Shift-G**. It should look like branching tree
![vscode_gh_ext](./screenshots/vscode/git_extension.png)
5. Click on the three dots next to the checkmark
![vscode_gh_opts](./screenshots/vscode/git_operation_menu.png)
6. Click on **Branch** then click on  **Create Branch From**
![vscode_gh_create_branch](./screenshots/vscode/create_new_branch.png)
7. You should see a popup on the center of the screen
8. Click on the **origin/master** option at the bottom
![vscode_create_from_origin_master](./screenshots/vscode/create_branch_from_origin_master.png)
9. Enter a new branch name for example, **feat/new-text**
![vscode_gh_new_branch_name](./screenshots/vscode/enter_new_branch_name.png)
10. Go to the [**Stage a change**](#stage-a-change) section

## Stage a change
1. Click on the **Source Control** button from the previous section
2. Click on the file that you have changed
![vscode_file_change](./screenshots/vscode/click_on_change_file_dif.png)
<center><b>(2)</b> is your file looks like before your change. **(3)** is what the file looks like after your change</center>

3. Click on the **+** button on the top next to the file name
![vscode_stage_changes](./screenshots/vscode/stage_changes.png)
4. Go to the [**Commit changes**](#commit-changes) section

## Commit changes
1. Enter a commit message (for example: `feat: added a header`) in the text box below then press the **Commit** button

![vscode_msg_commit](./screenshots/vscode/message_commit.png)

## Push changes to GitHub
1. Click on the **Publish Branch** button

![vscode_publish_branch](./screenshots/vscode/push_change.png)

2. Go to the [**Create a Pull Request**](#create-a-pull-request) section

### Create a Pull Request
1. Go to your repository in GitHub in your browser:
    - Note: Visit https://github.com/orgs/gitops101-pearson/repositories if you can't find it
2.  Click on the **Contribute** button then click on **Open pull request** 
![github_contribute](./screenshots/github_contribute.png)
4. Change the **compare** button then click on the branch you created before
![github_head](./screenshots/github_change_head.png)
5. Enter a new title and add a description. It could be anything but make it so that it explains what you did. Then click on the **Create pull request**
![github_pr_title_desc](./screenshots/github_title_desc_pr.png)


## Bonus/Optional (Review a Pull Request)
1. Go to one of your classmates repositories 
2. Click on the **Pull Requests** tab
![github_pr_tab](./screenshots/github_pull_requests_review.png)
3. Click on the open pull requests. If you don't see one don't worry. You can wait until your classmate creates it.
![github_open_pr](./screenshots/github_open_pr.png)
4. Click on the **File Changes** tab
![github_file_changes](./screenshots/github_pr_file_changes.png)
5. Hover over the line that was changed. You should see a *+* button popup. Click on that *+* button
![github_plus_add_comment](./screenshots/github_plus_add_comment.png)
6. Click on the text area labeled **Write** and add something. Comment on how cool the change is :D (you can type `:` to see the emote options)
![github_emote_comment](./screenshots/gitub_thumbs_up_comment.png)
7. Click on the **Start a review** button
![github_start_review](./screenshots/github_start_review.png)
8. Click on the **Submit review** button then enter a final remarks on the review and select either the **Comment**, **Approve**, **Request Changes** radio button. Read the description to understand what it means when you select **Comment**, **Approve**, or **Request Changes**
9. Finally click on the **Submit review** beside the cancel button. Your done :D 
![github_submit_review](./screenshots/github_submt_review.png)
