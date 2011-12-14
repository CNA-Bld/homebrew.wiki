I'm wanting to set up an older PPC mac mini running 10.5.8 and have installed git via make install. I believe I've successfully installed the PPC port of homebrew on this machine. My first attempt to brew install wget failed noting that I should upgrade xcode to 3.1.4. I've done so and the errors are down to a smaller volume. The only issue brew doctor could find was two git config files that I'm reticent to remove because they may be required by git. Pls confirm I can remove them.

The existing issues mostly seem to be issues because 'wget' is not installed. So I think I've exhausted the simple answers unless I can remove those two git config files: 
/usr/local/git/bin
    git-config git-repo-config

Is there something I'm overlooking?

==> Environment
HOMEBREW_VERSION: 0.7.1
HEAD: (none)
HOMEBREW_PREFIX: /usr/local
HOMEBREW_CELLAR: /usr/local/Cellar
HOMEBREW_REPOSITORY: /usr/local
HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew
Hardware: single-core 32-bit powerpc_7450
OS X: 10.5.8
Kernel Architecture: Power Macintosh
Ruby: 1.8.6-369
/usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
Xcode: 3.1.4
GCC-4.0: build 5493 
GCC-4.2: build 5577 
LLVM: N/A 
MacPorts or Fink? false
X11 installed? true

==> Build Flags
CC: /usr/bin/cc => /usr/bin/gcc-4.0
CXX: /usr/bin/c++ => /usr/bin/c++-4.0
LD: /usr/bin/cc => /usr/bin/gcc-4.0
CFLAGS: -O3 -mcpu=7450 -mtune=7450 -w -pipe
CXXFLAGS: -O3 -mcpu=7450 -mtune=7450 -w -pipe
MAKEFLAGS: -j1
Error: Failure while executing: make install 
