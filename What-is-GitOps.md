# Week 3 - GitOps

---
## What is GitOps

GitOps is using git to managing and deploying applications and infrastructure using only code.

### For application 
1. Writing Code
2. Pushing Code to GitHub
3. GitHub checks and builds code in an application
4. GitHub deploy application to a server for people to use (eg. website)

### For infrastructure 
1. Writing Code
2. Pushing code up to GitHub
3. GitHub check and tells another program to build this machine for me

---
## Example

```
- name: Create /var/www/ directory if it does not exist
  ansible.builtin.file:
    path: /var/www/
    state: file
    modification_time: now
    access_time: now

- name: Clone baikal
  git: 
    repo: https://github.com/sabre-io/Baikal.git
    dest: /var/www/baikal 
    version: {{baikal_version}}
    accept_hostkey: yes
```

You could use code to create a GitHub repository, setup your SSH keys, etc.  

## Why ?
- Scalability 
    - Imagine how long it will take to build a new game server for every new 1000 players using the mouse
    - Duplication is easy when you run one thing many times
- Historical Data
    - You will be able to check your work and know why there is no enough memory on a machine to run Minecraft or something like that. 

---
## Environments
- In gaming we have PTS or player test servers. There are many different types of environments such as production, development and staging environments

