### Prioritized
* Invent fully qualified names for core formulae.
* Properly refactor `formulary` and `ARGV` to follow the [proposed new behavior](https://github.com/CNA-Bld/homebrew/wiki/Proposed-(New)-Behavior).
* Add a method `fully_qualified_name` to either `formula` or `Pathname`. Need to decide which one is more suitable.
* Let `TapFormulaAmbiguityError` tell the user about priority information (which one will be installed if `brew install` issued, etc.).
* Let the priority finder solve symlinks so `INSTALL_RECEIPT.json` points to real path.



### Others
* Make sure `brew cask` behave properly.
* Write migration in `brew update`.