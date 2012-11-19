I had to edit the mysql file with

<brew edit mysql>

to get it not to have a 404 when I ran

<brew install mysql>

Then it failed. Here's the log output:

* ==> Downloading http://downloads.mysql.com/archives/mysql-5.5/mysql-5.5.27.tar.g
* File already downloaded and cached to /Users/macbookpro/Library/Caches/Homebrew
* ==> Downloading patches
* ==> Patching
* patching file scripts/mysqld_safe.sh
* Hunk #1 succeeded at 558 (offset 175 lines).
* patching file scripts/mysql_config.sh
* Hunk #1 succeeded at 137 (offset 5 lines).
* ==> cmake . -DCMAKE_INSTALL_PREFIX='/usr/local/Cellar/mysql/5.5.27' -DMYSQL_DATA
* ==> make
* CMake Error: Parse error in cache file /tmp/homebrew-mysql-5.5.27-XoiU/mysql-5.5.27/CMakeCache.txt. Offending entry: /SDKs/MacOSX10.7.sdk
* -- MySQL 5.5.27
* -- Packaging as: mysql-5.5.27-osx10.7-
* -- Configuring incomplete, errors occurred!
* make: *** [cmake_check_build_system] Error 1
* ==> Exit Status: 2
* http://github.com/mxcl/homebrew/blob/master/Library/Formula/mysql.rb#L47
* ==> Environment
* /usr/bin/gcc
* HOMEBREW_VERSION: 0.8
* HEAD: (none)
* HOMEBREW_PREFIX: /usr/local
* HOMEBREW_CELLAR: /usr/local/Cellar
* HOMEBREW_REPOSITORY: /usr/local
* HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew
* Hardware: dual-core 64-bit penryn
* OS X: 10.7.5
* Kernel Architecture: x86_64
* Ruby: 1.8.7-358
* /usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
* Xcode: 4.5.2
* GCC-4.0: N/A 
* GCC-4.2: build 401 (5664 or newer recommended)
* LLVM: build 2336 
* MacPorts or Fink? false
* X11 installed? true
* ==> Build Flags
* CC: /usr/bin/cc => /usr/bin/clang
* CXX: /usr/bin/c++ => /usr/bin/clang
* LD: /usr/bin/cc => /usr/bin/clang
* CFLAGS: -O3 -march=core2 -msse4.1 -w -pipe
* CXXFLAGS: -O3 -march=core2 -msse4.1 -w -pipe
* CPPFLAGS: -I/usr/local/Cellar/readline/6.1/include
* LDFLAGS: -L/usr/local/Cellar/readline/6.1/lib
* MAKEFLAGS: -j2
* PKG_CONFIG_PATH: /usr/local/Cellar/readline/6.1/lib/pkgconfig

* Error: Failed executing: make 
* Please report this bug: https://github.com/mxcl/homebrew/wiki/new-issue

* Also try:
*   `brew doctor` to check your setup for common problems.
*   `brew missing` to check installed packages for missing deps.