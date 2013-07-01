I tried to install gcc4.7 follow command.
---------------------------
brew tap homebrew/versions
brew install gcc47
---------------------------

But, I gave next error.

-------------------------------------------------------
Error: uninitialized constant Hardware::CPU
Please report this bug:
    https://github.com/mxcl/homebrew/wiki/bug-fixing-checklist
/usr/local/Library/Formula/gcc47.rb:5:in `arch'
/usr/local/Library/Formula/gcc47.rb:81:in `install'
/usr/local/Library/Homebrew/build.rb:143:in `install'
/usr/local/Library/Homebrew/formula.rb:221:in `brew'
/usr/local/Library/Homebrew/formula.rb:532:in `stage'
/usr/local/Library/Homebrew/extend/fileutils.rb:21:in `mktemp'
/usr/local/Library/Homebrew/formula.rb:528:in `stage'
/usr/local/Library/Homebrew/formula.rb:216:in `brew'
/usr/local/Library/Homebrew/build.rb:123:in `install'
/usr/local/Library/Homebrew/build.rb:42:in `main'
/usr/local/Library/Homebrew/build.rb:12
/usr/local/Library/Formula/gcc47.rb:52
--------------------------------------------------

Thanks