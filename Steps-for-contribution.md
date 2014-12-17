Necessary components
--------------------

- git
- R
- gcc

### in your .gitignore file

This file lives in your home directory (for mac and unix). In this file, add two lines:

    [alias]
        pupdate = "!make update && git add . && git commit --amend --no-edit"

This will give you a quick git command to update the poppr version without incrementing a commit. This will be explained below.

### adding functionality

If you add functionality to poppr, write a test for it and then commit it once it works.
After you commit, run the command `git pupdate` before you push. This will update the version to however many commits ahead of the last release your modification is.