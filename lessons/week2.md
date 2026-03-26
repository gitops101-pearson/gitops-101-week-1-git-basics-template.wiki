# GitHub Actions 

1. Create folder and subfolder: `mkdir .github/workflows`
2. Change directory to `workflows` directory from step 1
```
name: HTML Check

on: [pull_request]

jobs:
  check-html:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Check HTML
        run: echo "HTML checked!"
```
