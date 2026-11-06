# Home

## Setup

Check you've got out-of-date dependencies.

Install the Renovate application on Github.

Select the repository to run renovate on. 

Add `renovate.json` file to the default branch.
```yaml
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:recommended"],
```

Browse repository page on [developer.mend.io](https://developer.mend.io/github/GradedJestRisk/renovate-training).

You should see jobs, and a section `Detected Dependencies`.

Check if pull request get created.

Merge one of them.

## Dependency dashboard

Activate Issue in GitHub.

Activate [Dependency Dashboard](https://docs.renovatebot.com/key-concepts/dashboard/#how-to-enable-the-dashboard)
