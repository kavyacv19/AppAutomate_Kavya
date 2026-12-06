# SimpleAndroidApp CI with GitHub Actions and BrowserStack

A sample Android and iOS application project with GitHub Actions workflows for building the apps and running Maestro tests on BrowserStack.

## Start as a new GitHub repository

This project package intentionally contains **no existing Git history, author identity, commit metadata, or remote configuration**. Create a new, empty repository on GitHub, then run these commands from this project directory:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_NEW_REPOSITORY.git
git push -u origin main
```

Replace the remote URL with the URL of your newly created GitHub repository.

## Configure BrowserStack secrets

In the new GitHub repository, open **Settings → Secrets and variables → Actions** and add:

- `BROWSERSTACK_USERNAME`
- `BROWSERSTACK_ACCESS_KEY`

Do not commit BrowserStack credentials or other secrets to the repository.

## Workflow

The GitHub Actions workflow is located in `.github/workflows/android-build.yml`. It builds the Android and iOS apps, uploads the app packages and Maestro test suite to BrowserStack, starts the test runs, and checks their results.
