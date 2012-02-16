the below also happens without the --use-llvm, tried it because brew doctor suggested it

sad because I don't really even need gettext, only msgfmt which is lacking in OS X (Lion in my case)

=====
(various compiling happens here)

    /Developer/usr/bin/llvm-gcc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -w -pipe -I/usr/include/libxml2 -O3 -c stpncpy.c  -fno-common -DPIC -o .libs/stpncpy.o
    stpncpy.c:33: error: expected declaration specifiers or '...' before numeric constant
    stpncpy.c:33: error: expected ')' before '!=' token
    stpncpy.c:33: error: expected ')' before '?' token
    make[4]: *** [stpncpy.lo] Error 1
    make[4]: *** Waiting for unfinished jobs....
     /Developer/usr/bin/llvm-gcc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -w -pipe -I/usr/include/libxml2 -O3 -c tempname.c  -fno-common -DPIC -o .libs/tempname.o
     /Developer/usr/bin/llvm-gcc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -w -pipe -I/usr/include/libxml2 -O3 -c vasnprintf.c  -fno-common -DPIC -o .libs/vasnprintf.o
     /Developer/usr/bin/llvm-gcc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -w -pipe -I/usr/include/libxml2 -O3 -c tempname.c -o tempname.o >/dev/null 2>&1
     /Developer/usr/bin/llvm-gcc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -w -pipe -I/usr/include/libxml2 -O3 -c vasnprintf.c -o vasnprintf.o >/dev/null 2>&1
    make[3]: *** [all] Error 2
    make[2]: *** [all-recursive] Error 1
    make[1]: *** [all] Error 2
    make: *** [all-recursive] Error 1
    Exit status: 2

    http://github.com/mxcl/homebrew/blob/master/Library/Formula/gettext.rb#L29

    ==> Environment
    HOMEBREW_VERSION: 0.7.1
    HEAD: a431d6d3c9643301d2c8425090b901ecb06e38a9
    HOMEBREW_PREFIX: /usr/local
    HOMEBREW_CELLAR: /usr/local/Cellar
    HOMEBREW_REPOSITORY: /usr/local
    HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew
    Hardware: quad-core 64-bit arrandale
    OS X: 10.7.3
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
    "--use-llvm" was specified
    CC: /Developer/usr/bin/llvm-gcc => /Developer/usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
    CXX: /Developer/usr/bin/llvm-g++ => /Developer/usr/llvm-gcc-4.2/bin/llvm-g++-4.2
    LD: /Developer/usr/bin/llvm-gcc => /Developer/usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
    CFLAGS:  -w -pipe  -I/usr/include/libxml2 -O3 
    CXXFLAGS:  -w -pipe  -I/usr/include/libxml2 -O3
    MAKEFLAGS: -j4
    Error: Failure while executing: make 


