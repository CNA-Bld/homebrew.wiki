Homebrew is failing to make gettext

    ==> Exit Status: 2
    http://github.com/mxcl/homebrew/blob/master/Library/Formula/gettext.rb#L44
    ==> Environment
    HOMEBREW_VERSION: 0.8
    HEAD: fbb811b9483ca16142e17687427e0bdeb43d467c
    HOMEBREW_PREFIX: /usr/local
    HOMEBREW_CELLAR: /usr/local/Cellar
    HOMEBREW_REPOSITORY: /usr/local
    HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew
    Hardware: quad-core 64-bit dunno
    OS X: 10.7.1
    Kernel Architecture: x86_64
    Ruby: 1.8.7-249
    /usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
    Xcode: 4.1
    GCC-4.0: N/A 
    GCC-4.2: build 5666 
    LLVM: build 2335 
    MacPorts or Fink? false
    X11 installed? true
    ==> Build Flags
    CC: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
    CXX: /usr/bin/c++ => /usr/llvm-gcc-4.2/bin/llvm-g++-4.2
    LD: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
    CFLAGS:  -w -pipe -I/usr/include/libxml2 -O3
    CXXFLAGS:  -w -pipe -I/usr/include/libxml2 -O3
    MAKEFLAGS: -j4

brew doctor gives me

> We couldn't detect gcc 4.0.x. Some formulae require this compiler.

> /usr/bin is in your PATH before Homebrew's bin. This means that system-
> provided programs will be used before Homebrew-provided ones. This is an
> issue if you install, for instance, Python.

> Consider editing your .bashrc to put:
>   /usr/local/bin
> ahead of /usr/bin in your $PATH.