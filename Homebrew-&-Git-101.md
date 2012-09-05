## Intro
This page provides a basic explanation of how brew is working with git, and the relationship between the repository and forks. It’s intended to help understand how to create branches that can easily be used in pull requests. 


## Homebrew & Git
When `brew update` is run for the first time, it converts brew’s local location to a git repository.  (It’s normally `/usr/local`. You can check with `brew --repository`.) This repository has mxcl’s repository as its `origin`. (This can be checked with `git remote -v`.)

When `brew update` is run again, it issues a series of git commands (check with `brew update -v`), including `git pull origin refs/heads/master:refs/remotes/origin/master`. This will fetch all commits from the remote `origin`, then merge the `master` branch into the current `HEAD`.

If you change local formulae, and they are modified in mxcl’s `master`, this will result in conflicts.  (But you knew that already—right?☺)


## Contributing to Homebrew 
In the normal sequence of contributing (see [Formula Cookbook](https://github.com/mxcl/homebrew/wiki/Formula-Cookbook)), one:

* changes a file
* tests it, and 
* commits the change to the local repository’s `master` branch.

When it’s ready, one then: 

* forks mxcl’s repository, and 
* pushes to the fork’s `master` branch (with a command like `git push git@github.com:myname/homebrew.git`). 

This pushes the `master` branch into your forked repository (which is a separate remote repository from mxcl’s). The pull request which is issued refers to this single commit in the forked repository, but it’s still based on mxcl’s `master` branch.


### Pull Requests: Isolating a desired Commit
What if one has performed additional work in the repository? Perhaps creating other branches and commits? How does one isolate a single commit and base it on mxcl’s `master` branch, so that it works easily in a pull request?

There are two important points to remember in this context: 

1. All git repositories are peers. It is only convention which makes mxcl’s `master` the upstream version for other changes. So, commits from another repository, such as a forked repository, can be pulled back into mxcl’s repository. 
1. Every commit in a repository (except the initial one) has one or more parents. 

A commit’s parents can be changed by a `git rebase` command. If the commits are on a branch that’s currently checked out, the following two commands will attempt to rebase them onto mxcl’s master branch (which can be referenced as `origin/master`): 

```bash
    git fetch origin; git rebase origin/master
```

Once this is done, `git push git@github.com:myname/homebrew.git` will push this branch to the forked remote  repository. The pushed branch can be used for a pull request. 


### Squashing Commits for a Pull Request

If there are several commits on the branch, the brew maintainers prefer that they be “squashed” into a single commit. This can be accomplished with:

```bash
    git rebase -i
```

This will open an editor with the commits to be rebased. Each line indicates a commit, and (importantly) how it is to be rebased. The first column indicates whether the commit is to be “picked” (that is, replayed individually), or whether it’s to be “squashed” (indicating it should be combined with the commit preceding it in the list). 