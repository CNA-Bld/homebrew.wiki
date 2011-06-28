config.log: https://gist.github.com/1052196

Output of 'brew install sshfs' and 'brew install -vd sshfs-fuse':

`sh-3.2# brew install sshfs`
`==> Downloading http://downloads.sourceforge.net/project/fuse/sshfs-fuse/2.2/sshfs-fuse-2.2.tar.gz`
`######################################################################## 100.0%`
`==> Downloading patches`
`######################################################################## 100.0%`
`==> Patching`
`patching file Makefile.in`
`patching file README.MacFUSE`
`patching file cache.c`
`patching file cache.h`
`patching file sshfs.c`
`patching file sshnodelay.c`
`==> ./configure --disable-debug --disable-dependency-tracking --prefix=/usr/local/Cellar/sshfs-fuse/2.2`
`checking for a BSD-compatible install... /usr/bin/install -c`
`checking whether build environment is sane... yes`
`checking for gawk... no`
`checking for mawk... no`
`checking for nawk... no`
`checking for awk... awk`
`checking whether make sets $(MAKE)... yes`
`checking for gcc... /usr/bin/cc`
`checking for C compiler default output file name... a.out`
`checking whether the C compiler works... yes`
`checking whether we are cross compiling... no`
`checking for suffix of executables... `
`checking for suffix of object files... o`
`checking whether we are using the GNU C compiler... yes`
`checking whether /usr/bin/cc accepts -g... yes`
`checking for /usr/bin/cc option to accept ISO C89... none needed`
`checking for style of include used by make... GNU`
`checking dependency style of /usr/bin/cc... none`
`checking whether /usr/bin/cc and cc understand -c and -o together... yes`
`checking for library containing dlsym... none required`
`checking OpenSSH version... 5.2 >= 4.4, disabling NODELAY workaround`
`checking for pkg-config... /usr/local/bin/pkg-config`
`checking pkg-config is at least version 0.9.0... yes`
`checking for SSHFS... configure: error: Package requirements (fuse >= 2.2 glib-2.0 gthread-2.0) were not met:`

`No package 'glib-2.0' found`
`No package 'gthread-2.0' found`

`Consider adjusting the PKG_CONFIG_PATH environment variable if you`
`installed software in a non-standard prefix.`

`Alternatively, you may set the environment variables SSHFS_CFLAGS`
`and SSHFS_LIBS to avoid the need to call pkg-config.`
`See the pkg-config man page for more details.`

`==> Exit Status: 1`
`http://github.com/mxcl/homebrew/blob/master/Library/Formula/sshfs-fuse.rb#L14`
`==> Environment`
`HOMEBREW_VERSION: 0.8`
`HEAD: 314abd2d462a45bbbefb51f47a3276be82267b82`
`HOMEBREW_PREFIX: /usr/local`
`HOMEBREW_CELLAR: /usr/local/Cellar`
`HOMEBREW_REPOSITORY: /usr/local`
`HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew`
`Hardware: quad-core 64-bit arrandale`
`OS X: 10.6.7`
`Kernel Architecture: i386`
`Ruby: 1.8.7-174`
`/usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby`
`Xcode: 3.2.4`
`GCC-4.0: build 5494 `
`GCC-4.2: build 5664 `
`LLVM: build 2326 `
`MacPorts or Fink? false`
`X11 installed? true`
`==> Build Flags`
`CC: /usr/bin/cc => /usr/bin/gcc-4.2`
`CXX: /usr/bin/c++ => /usr/bin/c++-4.2`
`LD: /usr/bin/cc => /usr/bin/gcc-4.2`
`CFLAGS: -O3 -w -pipe -DDARWIN_SEMAPHORE_COMPAT`
`CXXFLAGS: -O3 -w -pipe -DDARWIN_SEMAPHORE_COMPAT`
`CPPFLAGS: -I/usr/local/Cellar/gettext/0.18.1.1/include`
`LDFLAGS: -L/usr/local/Cellar/gettext/0.18.1.1/lib`
`MAKEFLAGS: -j4`
`PKG_CONFIG_PATH: /usr/local/Cellar/gettext/0.18.1.1/lib/pkgconfig`

`Error: Failed executing: ./configure --disable-debug --disable-dependency-tracking --prefix=/usr/local/Cellar/sshfs-fuse/2.2`
`Please report this bug: https://github.com/mxcl/homebrew/wiki/new-issue`
`It looks like an autotools configure failed.`
`Consider re-running the install with '-vd' to keep 'config.log' around:`
`    brew install -vd sshfs-fuse`
`Gist 'config.log' and any error output when reporting an issue.`
`Remember to include your config information: brew --config`

`Also try:`
`  `brew doctor` to check your setup for common problems.`
`  `brew missing` to check installed packages for missing deps.`
`sh-3.2#  brew install -vd sshfs-fuse`
`==> Downloading http://downloads.sourceforge.net/project/fuse/sshfs-fuse/2.2/sshfs-fuse-2.2.tar.gz`
`File already downloaded and cached to /Library/Caches/Homebrew`
`/usr/bin/tar xf /Library/Caches/Homebrew/sshfs-fuse-2.2.tar.gz`
`==> Downloading patches`
`/usr/bin/curl -f#LA Homebrew 0.8 (Ruby 1.8.7-174; Mac OS X 10.6.7) http://macfuse.googlecode.com/svn/trunk/filesystems/sshfs/sshfs-fuse-2.2-macosx.patch -o 001-homebrew.diff`
`######################################################################## 100.0%`
`==> Patching`
`/usr/bin/patch -f -p1 -i 001-homebrew.diff`
`patching file Makefile.in`
`patching file README.MacFUSE`
`patching file cache.c`
`patching file cache.h`
`patching file sshfs.c`
`patching file sshnodelay.c`
`==> ./configure --disable-debug --disable-dependency-tracking --prefix=/usr/local/Cellar/sshfs-fuse/2.2`
`./configure --disable-debug --disable-dependency-tracking --prefix=/usr/local/Cellar/sshfs-fuse/2.2`
`checking for a BSD-compatible install... /usr/bin/install -c`
`checking whether build environment is sane... yes`
`checking for gawk... no`
`checking for mawk... no`
`checking for nawk... no`
`checking for awk... awk`
`checking whether make sets $(MAKE)... yes`
`checking for gcc... /usr/bin/cc`
`checking for C compiler default output file name... a.out`
`checking whether the C compiler works... yes`
`checking whether we are cross compiling... no`
`checking for suffix of executables... `
`checking for suffix of object files... o`
`checking whether we are using the GNU C compiler... yes`
`checking whether /usr/bin/cc accepts -g... yes`
`checking for /usr/bin/cc option to accept ISO C89... none needed`
`checking for style of include used by make... GNU`
`checking dependency style of /usr/bin/cc... none`
`checking whether /usr/bin/cc and cc understand -c and -o together... yes`
`checking for library containing dlsym... none required`
`checking OpenSSH version... 5.2 >= 4.4, disabling NODELAY workaround`
`checking for pkg-config... /usr/local/bin/pkg-config`
`checking pkg-config is at least version 0.9.0... yes`
`checking for SSHFS... configure: error: Package requirements (fuse >= 2.2 glib-2.0 gthread-2.0) were not met:`

`No package 'glib-2.0' found`
`No package 'gthread-2.0' found`

`Consider adjusting the PKG_CONFIG_PATH environment variable if you`
`installed software in a non-standard prefix.`

`Alternatively, you may set the environment variables SSHFS_CFLAGS`
`and SSHFS_LIBS to avoid the need to call pkg-config.`
`See the pkg-config man page for more details.`

`Error: #<BuildError: Failed executing: ./configure --disable-debug --disable-dependency-tracking --prefix=/usr/local/Cellar/sshfs-fuse/2.2>`
`/usr/local/Library/Homebrew/formula.rb:469:in `system'`
`/usr/local/Library/Formula/sshfs-fuse.rb:14:in `install'`
`/usr/local/Library/Homebrew/install.rb:92:in `install'`
`/usr/local/Library/Homebrew/formula.rb:246:in `brew'`
`/usr/local/Library/Homebrew/formula.rb:530:in `stage'`
`/usr/local/Library/Homebrew/formula.rb:489:in `mktemp'`
`/usr/local/Library/Homebrew/formula.rb:528:in `stage'`
`/usr/local/Library/Homebrew/formula.rb:241:in `brew'`
`/usr/local/Library/Homebrew/install.rb:70:in `install'`
`/usr/local/Library/Homebrew/install.rb:34`
`/usr/local/Library/Formula/sshfs-fuse.rb:23`
`==> Rescuing build...`
`It looks like an autotools configure failed.`
`Gist 'config.log' and any error output when reporting an issue.`

`When you exit this shell Homebrew will attempt to finalise the installation.`
`If nothing is installed or the shell exits with a non-zero error code,`
`Homebrew will abort. The installation prefix is:`
`/usr/local/Cellar/sshfs-fuse/2.2`

