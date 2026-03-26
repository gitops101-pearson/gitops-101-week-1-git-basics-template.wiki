# Week 2 - CI/CD Automation Basics

---
## What CI/CD means

### Continuous Integration
Source code is automatically check when submitted to a remote branch.
- There can be multiple continuous integration running at a time
- There can be one or more checks ran against the branch
- Example: CIs are used in pull request when verify that the files are formatted correctly

### Continuous Delivery
Source code is automatically released to everyone 
- Usually only one CD build at at time

---
## What are pipelines
A workflow for moving code from one place to another

## Example
User opens a pull request to submit a change 

```
~~~graph-easy --as=boxart
digraph CICD_Flow {
    rankdir=LR;
    node [shape=rectangle, style=rounded];

    PR -> CI;
    CI -> Build;
    Build -> Check;
    Check -> Review;

    Decision [shape=diamond, label="Approved?"];

    Review -> Decision;
    Decision -> Merge [label="Yes"];
    Decision -> Change [label="No"];
    Change -> Push
    Push -> CI

    Merge -> CD;
    CD -> Deploy;
}
~~~
```

## CI Demonstration
1. Clone the repository: `git clone git@github.com:gitops101-pearson/week-2-introduction-to-automations-<USERNAME>.git`
2. Change directory to your repository
3. Create two folder: `mkdir ~/.github/workflows`
4. Create the following file `check.yml` and save it in the folder `worflows` folder from step 2:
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
5. Remove `<title></title>`
5. Push and create new PR against master 
6. Check running automation
7. Create a new PR with a broken html and include the following workflow:
```
- name: HTML validation
  run: |
    npm install -g htmlhint
    htmlhint *.html
```
