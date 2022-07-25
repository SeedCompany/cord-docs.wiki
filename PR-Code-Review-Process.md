# PR Code Review Process

The easiest way to perform a code review is to take a look at things one commit at a time.  The proper way to commit code into a codebase for a single PR is to break each addition/modification/deletion into bite-sized, logical chunks.  An entire user story and/or PR might be accomplishing one thing overall, but can and should be separated into multiple commits for two reasons:

1. It allows the code review process to be much simpler as each logical piece can be reviewed separately
2. It allows the possibility of isolating and/or reverting explicit changes in the future

