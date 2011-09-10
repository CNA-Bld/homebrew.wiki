Some example commands ship with Homebrew and are enabled by default. You can list them by doing

    $ ls `brew --repository`/Library/Contributions/examples

Some commands in the example commands directory are documented in the `brew`(1) man page. For documentation on the `missing`, `server`, and `which` commands, see `man brew`.

## USAGE
`brew command [options] [formula]`

## COMMANDS

### `bottle <formulae>`
>Build a binary package (bottle) from the keg(s) of `<formulae>`.

### `depstree <formulae>`
>Show the (recursive) dependency tree for the given `<formulae>`. 

### `dirty`
>Like `brew list --versions`, but lists only formulae with multiple installed versions.

### `graph [brew-deps-options]`
>Generate a GraphViz DOT file from the Homebrew dependency graph. Options given here are passed on to `brew deps`.

### `grep [grep-options]`
>Grep through Homebrew formulae in `HOMEBREW_REPOSITORY/Library/Formula`. Options given here are passed on to `grep`(1).

### `leaves`
>List all installed formulae that are not dependencies of other installed formulae.

### `linkapps`
>Link any Mac OS X applications (###.app) found in the kegs of installed formulae into ~/Applications.

### `man [--verbose|-v] [--link|-l] [--server|-s]`
>[Re]generate man pages for Homebrew using `ronn`(1).
>
>If `--verbose` is passed, run `man brew` after generating man pages.
>
>If `--link` is passed, symlink generated man pages to `HOMEBREW_PREFIX/share/man`. This is useful when Homebrew is not installed directly into `/usr/local`.
>
>If `--server` is passed, start the `ronn`(1) test server.

### `pull <URLish> [--install]`
>Get a patch from a GitHub commit or pull request and apply it to Homebrew. `<URLish>` may be the URL of a GitHub commit or pull request, or the issue number of a pull request.
>
>If `--install` is passed, installs any formulae added or modified by the patch.

### `readall`
>Import all formulae one by one. This is useful for testing new functionality across all formulae, or to check all formulae for errors.

### `switch <formula> <version>`
>Switch between installed versions of `<formula>`. If you have multiple versions of a formula installed, the standard `brew link` command will fail. `switch` tries to unlink all versions from `HOMEBREW_PREFIX`, then [re]links the requested version.

### `unpack [--destdir=path/to/extract/in] <formulae>`
>Unpack the source code of `<formulae>` for inspection. Formulae archives will be extracted to subdirectories inside the current working directory or a directory specified by `--destdir`.

## SEE ALSO

Homebrew Wiki: <http://wiki.github.com/mxcl/homebrew/>

`brew`(1), `grep`(1), [`ronn`(1)](http://rtomayko.github.com/ronn/)
