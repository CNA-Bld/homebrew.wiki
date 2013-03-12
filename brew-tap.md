# brew tap

The `brew tap` command is powerful, but has a few subtleties worth
describing.

tl;dr `brew tap` allows you to add unofficial Github repos to the list of
formulas that `brew` tracks, updates and installs from. When naming tap
repos and formulas, however, there are a few gotchas to beware of.

## The command

+ If you run `brew tap` with no arguments, it will list the currently
  tapped repositories. Example:

        $ brew tap
        homebrew/dupes
        telemachus/desc
        telemachus/vim

+ If you run `brew tap` with a single argument, `brew` will attempt to
  parse the argument into a valid 'username/repo' combination. If the
  argument is a valid name, then `brew tap` will attempt to clone the
  repository and symlink all its formulae. (See below for what it means to
  be a 'valid name'.) After that, `brew` will be able to work on those
  formulae as if there were in mxcl's canonical Homebrew repository. You
  can install and uninstall them with `brew [un]install`, and the formulae
  are automatically updated when you run `brew update`. (See below for
  a few exceptions on names and installation.)

+ In you run `brew tap --repair`, then `brew` will check for dead symlinks
  and relink all valid formulae across all your taps.

## Naming conventions and limitations

`brew tap username/repo` employs some shortcuts and has some limitations.

+ On Github, your repository can be named `homebrew-something`. The prefix 'homebrew-' is now optional. 
  (In previous versions of `brew tap`, the name *had to be* 'homebrew-something', but this is changed as
  of [this commit](https://github.com/mxcl/homebrew/commit/d72901f92b7385d44d8c980976db6a4336572e7e).
  Update `brew` if your version of `brew tap` still requires the prefix.)

+ When you use `brew tap` on the command line, you can leave out the 'homebrew-' prefix in commands.

  That is, `brew tap username/foobar` is functionally equivalent
  to `brew tap username/homebrew-foobar` on the command line. The command will automatically
  add back the 'homebrew-' prefix. You ask to tap `username/foobar`, but `brew`
  attempts to find `username/homebrew-foobar`.

  In the current version of `brew tap`, the command will *first* check for 'username/repo', and *if*
  that doesn't work, then 'username/homebrew-repo' will be checked. If neither repo exists, the tap
  will fail.

+ The name of the repository (other than the 'homebrew-' prefix) is
  checked against a regular expression. The details of the regular
  expression don't matter, but what does matter is that it creates some
  limitations on what `brew tap` considers a legal name.

  In a nutshell, your repository name can only contain letters, numbers,
  underscores and hyphens. (In older versions of `brew tap`, hyphens could
  not appear in the names of tapped repos. But this limitation has been
  removed. If an attempt to tap 'username/foo-bar' fails, please update
  with `brew update` to get the latest version of the `brew tap` command.

## Formula duplicate names

If your tap contains a formula that is also present in master, that's fine,
but it means that you must install it explicitly.

For example, you can create a tap for an alternative `vim` formula, but in
that case when you install from there you must run the command with a more
explicit installation target:

    brew install vim                 # installs from mxcl master
    brew install username/repo/vim   # installs from your custom repo
