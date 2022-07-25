# General

## Concerning Pull Requests (PRs)
Each PR should deal with one very specific change or piece of functionality.  One user story will typically align with a single PR, however it is possible that it may make more sense for multiple PRs if the story is larger.  One way to determine the number of PRs is to think about whether ALL of your changes have to be deployed at once, or if there is opportunity/reasoning/need for certain changes to be deployed in isolation.  If so, then multiple PRs may be warranted.

## Concerning Commits
The proper way to commit code into a codebase for a single PR is to break each addition/modification/deletion into bite-sized, logical chunks.  An entire user story and/or PR might be accomplishing one thing overall, but can and should be separated into multiple commits for two reasons:

1. It allows the code review process to be much simpler as each logical piece can be reviewed separately
2. It allows the possibility of isolating and/or reverting explicit changes in the future
