Necessary components
--------------------

- git
- R
- gcc

### Versioning in poppr

Poppr is versioned by incrementing on the latest release with each git commit. For example:

    v.1.1.2.99.40

is 40 commits ahead of version 1.1.2.

### in your home directory

You should have a file called [`.gitconfig`](http://git-scm.com/docs/git-config). This file contains configurations for your copy of git. It allows you to set colors, user names, and emails. It also allows you to set aliases (or shortcuts). 

    [alias]
        pupdate = "!make update && git add . && git commit --amend --no-edit"

This will give you a quick git command to update the poppr version without incrementing a commit. This will be explained below.

### adding functionality

If you add functionality to poppr, write a test for it and then commit it once it works.
After you commit, run the command `git pupdate` before you push. This will update the version to however many commits ahead of the last release your modification is.