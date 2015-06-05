* Invent fully qualified names for core formulae.
* Properly refactor `formulary` and `ARGV` to follow the proposed new behavior.
* Add a method `fully_qualified_name` to either `formula` or `Pathname`. Need to decide which one is more suitable.
* Let `TapFormulaAmbiguityError` tell the user about priority information (which one will be installed if `brew install` issued, etc.).