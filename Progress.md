# What Works Now

### `brew tap` & `brew untap` & `brew tap-info`

`brew tap` now supports an additional argument `--priority=xx` where `xx` is the assigned priority index. The priority index has an allowed range from 00 to 99 (both inclusive) and the core formulae always have an index of 50. If `brew tap` is called on an already tapped tap, its priority index will be updated. By default (if tapped without the argument), the priority index will be set to 99.

If two or more taps have same priority indexes, users will be warned when the index is set. (This also applies if the user attempts to set the index to 50, which will be the same with core formulae.)

Output of `brew tap` with no arguments as well as `brew tap-info` now includes priority indexes of the taps.

### `brew install`

`brew install` will find the formula to install following the priority indexes set by the user. If some formula exists but is not installed because there is some other formula with higher priority, a warning message will be printed out to let the user know.

If two or more formulae with same priority index exist, user will be asked to make a selection between them. However, if fully qualified name is used, priority is never followed. (Core formulae now have fully qualified names like `core/xxx`)

### `brew upgrade` and related

When installing, the behavior is kept the same with the current installing from tap so the relevant commands still work as usual.

### `brew info` and `brew audit`

These two commands need the user to ensure that only one available formula exists. If more than one formulae are found (even if they are of different priority indexes), `TapFormulaAmbiguityError` is thrown. Similarly, message of this error is extended to include the priority index info.

# What Works but Major Improvements Needed

### `brew search`

This command is working and it now displays priority indexes of taps. However, a new behavior is proposed so the formulae with same name are grouped together. So the user can have a direct sense of what will be installed if a `brew install` command is issued.

# What does not work properly

### `brew deps`, `brew edit`, `brew uses` and `brew postinstall` (and many other)

They now share the logic with `brew install`, which should not be the case.

# Not Tested and Likely to Have Problems

Taps with commands, including `brew cask`
