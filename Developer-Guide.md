# Contributing to CVC4 #

Contributors to CVC4 are expected to create their own fork of the CVC4 repository.
All changes that should be merged into master should be submitted and reviewed via pull requests. The only exception to that rule are very minor changes (e.g., typos in comments) by developers with write access which may be pushed directly onto master after all Travis builds succeeded.

## Pull Requests ##

1. All changes to be merged should reside on a branch of your fork.
    * If you made major changes, break down your changes into small chunks and submit a pull request for each chunk in order to make reviewing less painful.
    * It is recommended to not commit work in progress. You should always create pull requests for self-contained finished chunks. New features that are too big for one pull request should be split into smaller (self-contained) pull requests.
2. Create a pull request via GitHub and select at least one reviewer.
    * one reviewer for minor changes
    * two or more reviewers for everything that is not a minor change
3. You need approval for your pull request from one (minor changes) or two (more than minor changes) reviewers before you can merge your pull request.
4. Commits pushed to the pull request should only contain fixes and changes related to reviewer comments.
    * If `master` has changed in a significant way since the initial submission of the pull request, you can update your pull request as follows (while you are on the branch of your pull request): merge the current `master` using `git pull origin master` (this creates a merge commit that can be squashed when merging the pull request) and `git push` to update the pull request
5. Merging pull requests:
    * Authors of a pull request are expected to perform the merge if they have write access to the repository (reviewers should not merge pull requests of developers that have privileges to do that themselves).
    * Creating merge commits for pull requests is discouraged (we prefer a linear history) and therefore disabled via the GitHub interface.
    * Squash commits are preferred over rebase commits.
        - if the intermediate commits are not of general interest, do a squash commit
    * In most cases, Github should automatically add the pull request number (`#<number>`) to the title of the commit. Do not remove the number and add it if it is missing (useful for debugging/documentation purposes).

## Coding Style Guidelines ##

- Each `TODO`/`FIXME` *must* link to a GitHub issue.
- Traversing expressions *must not* be done recursively if the data structure can be deeply nested. Recursion *should* be justified by a comment in the code and avoided if possible.

TODO: add more




## Debugging CVC4 ##

### Libtool Wrapper Script ###
By default CVC4 is built as a non-static binary. As a result the executable builds/bin/cvc4 is a wrapper script created by libtool instead of an actual binary. If you want to use gdb with the wrapper script you can use

`libtool --mode=execute gdb builds/bin/cvc4`

This also applies to the executables generated for the unit tests.
