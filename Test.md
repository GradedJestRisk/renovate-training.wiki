# Test

## Dry-run

Invoke CLI with `renovate --platform=local`

Will list the dependencies found, here:
- 1 github action, with 4 dependencies;
- 1 npm package with 6 dependencies;
- 1 nvm.

```text
 INFO: Dependency extraction complete (repository=local, baseBranch=)
       "stats": {
         "managers": {
           "github-actions": {"fileCount": 1, "depCount": 4},
           "npm": {"fileCount": 1, "depCount": 6},
           "nvm": {"fileCount": 1, "depCount": 1}
         },
         "total": {"fileCount": 3, "depCount": 11}
       }
```

## Debug

```shell
LOG_LEVEL=DEBUG npm run dry-run
```

From least severe to most severe:
- DEBUG
- INFO
- WARN
- ERROR
- FATAL

[Reference](https://docs.renovatebot.com/modules/platform/local/)