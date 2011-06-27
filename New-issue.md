Trying to install GDAL with Postgres support. Postgres installed OK, but I get the error report below when I try to run "brew install gdal --with-postgres". 

The error report included a prompt to submit a bug report.

	ld: warning: directory '/usr/local/Cellar/gdal/1.8.0/lib' following -L not found
	ld: library not found for -lpng
	collect2: ld returned 1 exit status
	make[1]: *** [libgdal.la] Error 1
	make: *** [check-lib] Error 2
	==> Exit Status: 2
	http://github.com/mxcl/homebrew/blob/master/Library/Formula/gdal.rb#L159
	==> Environment
	sh: line 1: 59026 Trace/BPT trap          xcodebuild -version 2>&1
	HOMEBREW_VERSION: 0.8
	HEAD: (none)
	HOMEBREW_PREFIX: /usr/local
	HOMEBREW_CELLAR: /usr/local/Cellar
	HOMEBREW_REPOSITORY: /usr/local
	HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew
	Hardware: 8-core 64-bit penryn
	OS X: 10.6.7
	Kernel Architecture: i386
	Ruby: 1.8.7-174
	/usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
	Xcode: 
	GCC-4.0: build 5494 
	GCC-4.2: build 5666 
	LLVM: build 2335 
	MacPorts or Fink? false
	X11 installed? false
	==> Build Flags
	CC: /usr/bin/cc => /usr/bin/gcc-4.2
	CXX: /usr/bin/c++ => /usr/bin/c++-4.2
	LD: /usr/bin/cc => /usr/bin/gcc-4.2
	CFLAGS: -O3 -march=core2 -msse4.1 -w -pipe
	CXXFLAGS: -O3 -march=core2 -msse4.1 -w -pipe
	MAKEFLAGS: -j8