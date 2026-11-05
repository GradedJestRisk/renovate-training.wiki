## Automerge

Activate automerge on your repository.

Add your workflow to `automerge` group.
```yaml
name: test

on:
  pull_request:
  merge_group:
```

[Reference](https://docs.renovatebot.com/key-concepts/automerge/#if-you-use-github-actions)


In renovate configuration, add `automerge` key to rule.
```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "packageRules": [
    {
      "matchDepTypes": [
        "devDependencies"
      ],
      "matchPackageNames": [
        "oxfmt"
      ],
      "automerge": true
    }
  ]
}
```

[Reference](https://docs.renovatebot.com/key-concepts/automerge/)