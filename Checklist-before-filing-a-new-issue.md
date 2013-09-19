command brew install hg failed with the following log information 


Warning: It appears you have MacPorts or Fink installed.
Software installed with other package managers causes known problems for
Homebrew. If a formula fails to build, uninstall MacPorts/Fink and try again.
==> Downloading http://mercurial.selenic.com/release/mercurial-2.1.1.tar.gz
File already downloaded in /Library/Caches/Homebrew
==> Downloading patches
==> Patching
patching file setup.py
==> make PREFIX=/usr/local/Cellar/mercurial/2.1.1 build
==> Exit Status: 2
http://github.com/mxcl/homebrew/blob/master/Library/Formula/mercurial.rb#L37
==> Environment
HOMEBREW_VERSION: 0.8.1
HEAD: (none)
HOMEBREW_PREFIX: /usr/local
HOMEBREW_CELLAR: /usr/local/Cellar
Hardware: quad-core 64-bit sandybridge
OS X: 10.7.5
Kernel Architecture: x86_64
Xcode: 4.6.3
GCC-4.0: N/A
GCC-4.2: N/A
LLVM: build 2336
Clang: N/A
MacPorts or Fink? /opt/local/bin/port
X11: /usr/X11
System Ruby: 1.8.7-358
/usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
Which Perl:   /usr/bin/perl
Which Python: /Library/Frameworks/Python.framework/Versions/Current/bin/python => /Library/Frameworks/Python.framework/Versions/3.3/bin/python3.3
Which Ruby:   /usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
==> Build Flags
CC: /usr/bin/clang
CXX: /usr/bin/clang++ => /usr/bin/clang
LD: /usr/bin/clang
CFLAGS: -Os -w -pipe
CXXFLAGS: -Os -w -pipe
MAKEFLAGS: -j4

Error: Failed executing: make PREFIX=/usr/local/Cellar/mercurial/2.1.1 build
If `brew doctor' does not help diagnose the issue, please report the bug:
    https://github.com/mxcl/homebrew/wiki/checklist-before-filing-a-new-issue
