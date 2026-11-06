# Templating

See [here](https://docs.renovatebot.com/templates/) for templating syntax and variables.

See [here](https://docs.renovatebot.com/renovate-schema.json) for default values.

## Pull request

https://docs.mend.io/wsk/how-to-configure-renovate-pull-request-contents

You cannot change [the title](https://docs.renovatebot.com/configuration-templates/#pr-title).

## Branch

Name is `${branchPrefix}${additionalBranchPrefix}${branchTopic}`.

`branchTopic` is 

https://docs.renovatebot.com/configuration-templates/#branch-name

## Commit

https://docs.renovatebot.com/configuration-templates/#commit-message

`commitMessage` is 
`${commitMessagePrefix}${commitMessageAction}${commitMessageTopic}${commitMessageExtra}${commitMessageSuffix}`