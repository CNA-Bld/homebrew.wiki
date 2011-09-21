==> Downloading http://www.thekelleys.org.uk/dnsmasq/dnsmasq-2.55.tar.gz
File already downloaded and cached to /Users/jason/Library/Caches/Homebrew
==> make install PREFIX=/usr/local/Cellar/dnsmasq/2.55
/usr/bin/cc -Wall -W -O2     -c cache.c
/usr/bin/cc -Wall -W -O2     -c rfc1035.c
/usr/bin/cc -Wall -W -O2     -c util.c
/usr/bin/cc -Wall -W -O2     -c option.c
/usr/bin/cc -Wall -W -O2     -c forward.c
/usr/bin/cc -Wall -W -O2     -c network.c
network.c: In function ‘indextoname’:
network.c:39: warning: unused parameter ‘fd’
network.c: In function ‘create_ipv6_listener’:
network.c:337: error: ‘IPV6_PKTINFO’ undeclared (first use in this function)
network.c:337: error: (Each undeclared identifier is reported only once
network.c:337: error: for each function it appears in.)
network.c: In function ‘local_bind’:
network.c:586: warning: unused parameter ‘intname’
make[1]: *** [network.o] Error 1
make: *** [all] Error 2
==> Exit Status: 2
http://github.com/mxcl/homebrew/blob/master/Library/Formula/dnsmasq.rb#L12
==> Environment
HOMEBREW_VERSION: 0.8
HEAD: (none)
HOMEBREW_PREFIX: /usr/local
HOMEBREW_CELLAR: /usr/local/Cellar
HOMEBREW_REPOSITORY: /usr/local
HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew
Hardware: dual-core 64-bit penryn
OS X: 10.7.1
Kernel Architecture: x86_64
Ruby: 1.8.7-249
/usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
Xcode: 4.2
GCC-4.0: N/A 
GCC-4.2: build 5666 
LLVM: build 2335 
MacPorts or Fink? false
X11 installed? true
==> Build Flags
CC: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
CXX: /usr/bin/c++ => /usr/llvm-gcc-4.2/bin/llvm-g++-4.2
LD: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
CFLAGS: -O3 -march=core2 -msse4.1 -w -pipe
CXXFLAGS: -O3 -march=core2 -msse4.1 -w -pipe

Error: Failed executing: make install PREFIX=/usr/local/Cellar/dnsmasq/2.55 
Please report this bug: https://github.com/mxcl/homebrew/wiki/new-issue

Also try:
  `brew doctor` to check your setup for common problems.
  `brew missing` to check installed packages for missing deps.