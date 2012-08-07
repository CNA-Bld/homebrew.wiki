Console log follows:

~/projects/athena: brew install freetds                                                          ruby-1.9.3-p125@athena activerecord@561918f
==> Downloading http://mirrors.ibiblio.org/freetds/stable/freetds-0.91.tar.gz
######################################################################## 100.0%
==> ./configure --prefix=/usr/local/Cellar/freetds/0.91 --with-tdsver=7.0 --enable-msdblib --mandir=/usr/local/Cellar/freetds/0.91/share/man
==> make
==> make install
Making install in include
make[2]: Nothing to be done for `install-exec-am'.
test -z "/usr/local/Cellar/freetds/0.91/include" || .././install-sh -c -d "/usr/local/Cellar/freetds/0.91/include"
test -z "/usr/local/Cellar/freetds/0.91/include" || .././install-sh -c -d "/usr/local/Cellar/freetds/0.91/include"
mkdir: /usr/local/Cellar/freetds/0.91/include: File exists
make[2]: *** [install-includeHEADERS] Error 1
make[2]: *** Waiting for unfinished jobs....
 /usr/bin/install -c -m 644 tds_sysdep_public.h '/usr/local/Cellar/freetds/0.91/include'
make[1]: *** [install-am] Error 2
make: *** [install-recursive] Error 1
config.log was copied to /Users/rodneyturnham/Library/Logs/Homebrew
==> Build Environment
CPU: quad-core 64-bit sandybridge
MacOS: 10.7.4-x86_64
Xcode: 4.3.2
CC: /usr/bin/clang
CXX: /usr/bin/clang++ => /usr/bin/clang
LD: /usr/bin/clang
CFLAGS: -Os -w -pipe -march=native -Qunused-arguments
CXXFLAGS: -Os -w -pipe -march=native -Qunused-arguments
MAKEFLAGS: -j4
Error: Failed executing: make install (freetds.rb:16)
If `brew doctor' does not help diagnose the issue, please report the bug:
    https://github.com/mxcl/homebrew/wiki/reporting-bugs
brew install freetds  28.26s user 10.68s system 65% cpu 59.348 total

Before attempting installation, the installation procedure was modified per the following instructions:
http://honoluluhacker.com/2011/01/13/using-tinytds-to-connect-to-sql-server-with-ruby-on-rails-3-for-mac-osx/

Please contact rodney.turnham@tma1.com for additional information and/or when a solution is found. THANK YOU!!!