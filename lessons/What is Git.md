


# Lesson 1

---
## What is Git?
[Git](https://en.wikipedia.org/wiki/Git) is a distributed version control tool that allows users to organize data as snapshots. Snapshots are can be created both locally on a person machine and remotely. 

### Alternatives:
- [SVN](https://en.wikipedia.org/wiki/Apache_Subversion) -  Centralized, only one remote copy and no local copies. Every push goes through the network 
- [Mercurial](https://en.wikipedia.org/wiki/Mercurial) - Similar to git but more simplier

### Comparisons
| Feature                       | Git                                  | Mercurial                                  | SVN                                                      |
| ----------------------------- | ------------------------------------ | ------------------------------------------ | -------------------------------------------------------- |
| **Type**                      | Distributed VCS                      | Distributed VCS                            | Centralized VCS                                          |
| **Repository Model**          | Every user has full repo copy        | Every user has full repo copy              | Single central repository                                |
| **Speed**                     | Very fast (local operations)         | Fast (designed for performance)            | Slower for many operations (network dependent)           |
| **Branching & Merging**       | Lightweight and very powerful        | Lightweight and simpler model              | Heavier; historically more complex                       |
| **Ease of Use**               | Powerful but steeper learning curve  | Designed to be simpler and more consistent | Easier for beginners familiar with centralized workflows |
| **Offline Work**              | Fully supported                      | Fully supported                            | Limited (needs server for most operations)               |
| **Popularity / Ecosystem**    | Largest ecosystem; widely used       | Smaller but stable community               | Declining usage but still used in legacy systems         |
| **Typical Hosting Platforms** | GitHub, GitLab, Bitbucket            | Heptapod, Bitbucket (earlier), self-hosted | Apache SVN servers, enterprise setups                    |
| **History Model**             | Content-addressable DAG (SHA hashes) | Changeset DAG (similar concept)            | Linear revision numbers                                  |
| **Typical Use Cases**         | Open-source projects, DevOps, CI/CD  | Teams wanting DVCS but simpler UX          | Legacy enterprise or centralized control environments    |


---
## Setting Up

### SSH vs HTTP
To connect to a Git Server you have the option of using SSH or HTTP. SSH is like using keys to authorize a person to push code to a remote location. HTTP is like using a username and password. SSH is better and more secure. Someone can guess your username and password but pretty hard to steal your keys ^^

### Generate SSH key and clone repo
1. Generate an SSH key 
    - Linux / Mac: Open **Terminal**; `ssh-keygen -t rsa -b 4096`
    - Windows: Open **Git Bash**; `ssh-keygen.exe -t rsa -b 4096`
2. Store public key into GitHub
3. `git clone git@github.com:gitops101-pearson/week-1-git-basics-Aerex.git`


[Generate an SSH Key for GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

---
## Git Branches
Branches are snapshots / versions of code / data that you have on your computer and can be share with others on the web

Branches on your machine are called **local** branches and branches on the web are called **remote** branches

1. Create a git branch: `git checkout -b feat/adding-chat`
2. Create a change
3. Add change `git add <file>`
4. Commit change: `git commit -m 'feat: adding a new button'`

---
## Git Pull Request (PR)
Pull Request are when requests by a person to combines / merge changes from one branch to another. 

You have a feature for a piece of software that you want to be included in the software. You will create a request to merge your new changes to the branch that everyone in the world uses. Usually called **main** or **master** branch

Pull requests promote collaboration by giving teams a structured way to review, discuss, and approve code changes before they become part of the software.

1. Set remote branch (aka. upstream): `git push --set-upstream origin feat/adding-chat`
2. Push change: `git push origin feat/add-chat`


### Examples:
- [Add @user-groups support](https://github.com/wee-slack/wee-slack/pull/680)
- [Revert "nfp: abm: fix a memory leak bug](https://www.spinics.net/lists/kernel/msg3913599.html)
