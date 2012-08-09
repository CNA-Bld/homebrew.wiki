This page provides a basic explanation of how brew is working with git and the relationship between the repository and forks. It is intended to help understand how to create branches which can readily be used in pull requests. 

When brew update is run the first time, it converts the local location for brew (normally /usr/local - can be checked with `brew --prefix`) to a git repository. This repository has as its origin mxcl's repository. This can be checked with `git remote -v`.

When brew update is run again, it issues a series of git commands (can be checked with `brew update -v`), including `git pull origin refs/heads/master:refs/remotes/origin/master`. This will first fetch all the commits from the remote origin, then merge the master branch into the current HEAD.

If you have changes in files in your local formulas which have been modified in mxcl's master, this will of course result in conflicts. 

In the normal sequence of contributing, described on [Formula Cookbook](https://github.com/mxcl/homebrew/wiki/Formula-Cookbook), one makes a change in a file, tests it, and commits the change to the local repository, still on the master branch. When it is ready, one then forks mxcl's repository, and pushes the changes to the master branch in the fork with a command like `git push git@github.com:myname/homebrew.git`. This is pushing the master branch to the forked repository, which is a separate remote repository from mxcl's. The pull request which is issued refers to this single commit in the forked repository, but is based on the master branch of mxcl's repository.

What if one has performed additional work in the repository however? Perhaps creating other branches and commits? How does one isolate a single commit and base it on the master branch of mxcl's repository so that it will work easily in a pull request?

There are two important points to remember in this context. Firstly, all git repositories are peers, it is only convention which makes mxcl's master the upstream version for other changes. So commits from another repository, such as a forked repository, can be pulled back into mxcl's repository. The second point is every commit except the initial one in a repository has one or more parents. 

The parents of a commit can be changed by performing a rebase command.

(still under construction -- the exact commands necessary to rebase onto the origin master are needed here)

