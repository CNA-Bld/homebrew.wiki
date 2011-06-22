    % sudo brew install redcar
    /usr/local/bin/git
    ==> Cloning https://github.com/danlucraft/redcar.git
    Cloning into /Library/Caches/Homebrew/redcar--git...
    remote: Counting objects: 7952, done.
    remote: Compressing objects: 100% (6390/6390), done.
    remote: Total 7952 (delta 2039), reused 6581 (delta 1174)
    [...]
    remote: Counting objects: 4399, done.
    remote: Compressing objects: 100% (1353/1353), done.
    remote: Total 4399 (delta 2287), reused 4353 (delta 2247)
    Receiving objects: 100% (4399/4399), 14.50 MiB | 172 KiB/s, done.
    Resolving deltas: 100% (2287/2287), done.
    Submodule path 'vendor/java-mateview': checked out 'c9ccc5ea7c461a259fd5f24879d4f0ebd9945631'
    Cloning into vendor/spoon...
    remote: Counting objects: 21, done.
    remote: Compressing objects: 100% (11/11), done.
    remote: Total 21 (delta 3), reused 21 (delta 3)
    Unpacking objects: 100% (21/21), done.
    Submodule path 'vendor/spoon': checked out '2514f6a8a1f309d0aac005044c39f53c93b6cc42'
    You need the RSpec gem installed under JRuby or this will not work.
    ==> jruby bin/redcar install
    ==> jruby -S rake build
    (in /private/tmp/homebrew-redcar-HEAD-Qwjs)
    rake aborted!
    no such file to load -- bundler
    /private/tmp/homebrew-redcar-HEAD-Qwjs/Rakefile:1:in `(root)'
    (See full trace by running task with --trace)
    ==> Exit Status: 1
    http://github.com/mxcl/homebrew/blob/master/Library/Formula/redcar.rb#L14
    ==> Environment
    HOMEBREW_VERSION: 0.8
    HEAD: 9ab5ff260a9aab0628395dd6cbfc9e3ee54209c8
    HOMEBREW_PREFIX: /usr/local
    HOMEBREW_CELLAR: /usr/local/Cellar
    HOMEBREW_REPOSITORY: /usr/local
    HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew
    Hardware: dual-core 64-bit penryn
    OS X: 10.6.7
    Kernel Architecture: i386
    Ruby: 1.8.7-174
    /usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
    Xcode: 4.0.2
    GCC-4.0: build 5494 
    GCC-4.2: build 5666 
    LLVM: build 2335 
    MacPorts or Fink? false
    X11 installed? true
    ==> Build Flags
    CC: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
    CXX: /usr/bin/c++ => /usr/bin/c++-4.2
    LD: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
    CFLAGS: -O3 -march=core2 -msse4.1 -w -pipe
    CXXFLAGS: -O3 -march=core2 -msse4.1 -w -pipe
    MAKEFLAGS: -j2
    
    Error: Failed executing: jruby -S rake build 
    Please report this bug: https://github.com/mxcl/homebrew/wiki/new-issue

    % locate "ruby" | egrep "bin/.?ruby$"
    /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
    /usr/bin/ruby
    /usr/local/Cellar/jruby/1.6.2/bin/jruby
    /usr/local/Cellar/jruby/1.6.2/jruby/bin/jruby
    /usr/local/Cellar/ruby/1.9.2-p180/bin/ruby
    /usr/local/bin/jruby
    /usr/local/bin/ruby

    % sudo jruby -S gem install bundler
    % sudo brew install redcar
    /usr/local/bin/git
    ==> Cloning https://github.com/danlucraft/redcar.git
    Updating /Library/Caches/Homebrew/redcar--git
    You need the RSpec gem installed under JRuby or this will not work.
    ==> jruby bin/redcar install
    ==> jruby -S rake build
    (in /private/tmp/homebrew-redcar-HEAD-2wLU)
    rake aborted!
    Could not find RubyGem rspec (< 2.0)
    /private/tmp/homebrew-redcar-HEAD-2wLU/Rakefile:6:in `(root)'
    (See full trace by running task with --trace)
    ==> Exit Status: 1
    http://github.com/mxcl/homebrew/blob/master/Library/Formula/redcar.rb#L14
    ==> Environment
    HOMEBREW_VERSION: 0.8
    HEAD: 9ab5ff260a9aab0628395dd6cbfc9e3ee54209c8
    HOMEBREW_PREFIX: /usr/local
    HOMEBREW_CELLAR: /usr/local/Cellar
    HOMEBREW_REPOSITORY: /usr/local
    HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew
    Hardware: dual-core 64-bit penryn
    OS X: 10.6.7
    Kernel Architecture: i386
    Ruby: 1.8.7-174
    /usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
    Xcode: 4.0.2
    GCC-4.0: build 5494 
    GCC-4.2: build 5666 
    LLVM: build 2335 
    MacPorts or Fink? false
    X11 installed? true
    ==> Build Flags
    CC: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
    CXX: /usr/bin/c++ => /usr/bin/c++-4.2
    LD: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
    CFLAGS: -O3 -march=core2 -msse4.1 -w -pipe
    CXXFLAGS: -O3 -march=core2 -msse4.1 -w -pipe
    MAKEFLAGS: -j2
    
    Error: Failed executing: jruby -S rake build 
    Please report this bug: https://github.com/mxcl/homebrew/wiki/new-issue
    

    % sudo jruby -S gem install rspec  
    Fetching: rspec-core-2.6.4.gem (100%)
    Fetching: rspec-expectations-2.6.0.gem (100%)
    Fetching: rspec-mocks-2.6.0.gem (100%)
    Fetching: rspec-2.6.0.gem (100%)
    Successfully installed rspec-core-2.6.4
    Successfully installed rspec-expectations-2.6.0
    Successfully installed rspec-mocks-2.6.0
    Successfully installed rspec-2.6.0
    4 gems installed
    
    % sudo brew install redcar
    /usr/local/bin/git
    ==> Cloning https://github.com/danlucraft/redcar.git
    Updating /Library/Caches/Homebrew/redcar--git
    You need the RSpec gem installed under JRuby or this will not work.
    ==> jruby bin/redcar install
    ==> jruby -S rake build
    (in /private/tmp/homebrew-redcar-HEAD-Mk33)
    rake aborted!
    RubyGem version error: rspec(2.6.0 not < 2.0)
    /private/tmp/homebrew-redcar-HEAD-Mk33/Rakefile:6:in `(root)'
    (See full trace by running task with --trace)
    ==> Exit Status: 1
    http://github.com/mxcl/homebrew/blob/master/Library/Formula/redcar.rb#L14
    ==> Environment
    HOMEBREW_VERSION: 0.8
    HEAD: 9ab5ff260a9aab0628395dd6cbfc9e3ee54209c8
    HOMEBREW_PREFIX: /usr/local
    HOMEBREW_CELLAR: /usr/local/Cellar
    HOMEBREW_REPOSITORY: /usr/local
    HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew
    Hardware: dual-core 64-bit penryn
    OS X: 10.6.7
    Kernel Architecture: i386
    Ruby: 1.8.7-174
    /usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
    Xcode: 4.0.2
    GCC-4.0: build 5494 
    GCC-4.2: build 5666 
    LLVM: build 2335 
    MacPorts or Fink? false
    X11 installed? true
    ==> Build Flags
    CC: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
    CXX: /usr/bin/c++ => /usr/bin/c++-4.2
    LD: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
    CFLAGS: -O3 -march=core2 -msse4.1 -w -pipe
    CXXFLAGS: -O3 -march=core2 -msse4.1 -w -pipe
    MAKEFLAGS: -j2
    
    Error: Failed executing: jruby -S rake build 
    Please report this bug: https://github.com/mxcl/homebrew/wiki/new-issue
    
    
    % gem query --remote --all -n "^rspec$"
    
    *** REMOTE GEMS ***
    
    rspec (2.6.0, 2.5.0, 2.4.0, 2.3.0, 2.2.0, 2.1.0, 2.0.1, 2.0.0, 1.3.2, 1.3.1, 1.3.0, 1.2.9, 1.2.8, 1.2.7, 1.2.6, 1.2.5, 1.2.4, 1.2.3, 1.2.2, 1.2.1, 1.2.0, 1.1.12, 1.1.11, 1.1.10, 1.1.9, 1.1.8, 1.1.7, 1.1.6, 1.1.5, 1.1.4, 1.1.3, 1.1.2, 1.1.1, 1.1.0, 1.0.8, 1.0.7, 1.0.6, 1.0.5, 1.0.4, 1.0.3, 1.0.2, 1.0.1, 1.0.0, 0.9.4, 0.9.3, 0.9.2, 0.9.1, 0.9.0, 0.8.2, 0.8.1, 0.8.0, 0.7.5.1, 0.7.5, 0.7.4, 0.7.3, 0.7.2, 0.7.1, 0.7.0, 0.6.4, 0.6.3, 0.6.2, 0.6.1, 0.6.0, 0.5.16, 0.5.15, 0.5.14, 0.5.13, 0.5.12, 0.5.11, 0.5.10, 0.5.9, 0.5.8, 0.5.7, 0.5.6, 0.5.5, 0.5.4, 0.5.3, 0.5.2, 0.5.1, 0.5.0, 0.4.0, 0.3.2, 0.3.1, 0.3.0, 0.2.0, 0.1.7, 0.1.6, 0.1.5, 0.1.4, 0.1.3, 0.1.2, 0.1.1, 0.1.0, 0.0.10)
    
    % sudo jgem install rspec -v 1.3.2
    % sudo brew install redcar
    /usr/local/bin/git
    ==> Cloning https://github.com/danlucraft/redcar.git
    Updating /Library/Caches/Homebrew/redcar--git
    You need the RSpec gem installed under JRuby or this will not work.
    ==> jruby bin/redcar install
    ==> jruby -S rake build
    (in /private/tmp/homebrew-redcar-HEAD-dlRM)
    /private/tmp/homebrew-redcar-HEAD-dlRM/Rakefile:198 warning: already initialized constant Spec
    ant jar -f vendor/java-mateview/build.xml
    Buildfile: /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/build.xml
    
    clean:
    
    debug:
         [echo] using platform: [osx64]
         [echo] |-- compile classpath
         [echo] |   |
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/bin
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/bin/test
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/jarjar-1.0.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/jcodings.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/jdom.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/joni.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/junit-4.7.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/org.eclipse.core.commands.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/org.eclipse.core.jobs_3.4.100.v20090429-1800.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/org.eclipse.core.resources.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/org.eclipse.core.runtime.compatibility_3.2.0.v20090413.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/org.eclipse.core.runtime_3.5.0.v20090525.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/org.eclipse.equinox.common.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/org.eclipse.jface.databinding_1.3.0.I20090525-2000.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/org.eclipse.jface.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/org.eclipse.jface.text_3.5.0.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/org.eclipse.osgi.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/org.eclipse.text_3.5.0.v20090513-2000.jar
         [echo] |   |-- /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/lib/osx64/swt.jar
    
    prepare:
        [mkdir] Created dir: /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/bin
        [mkdir] Created dir: /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/bin/test
         [copy] Copying 1 file to /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/bin
    
    compile:
        [javac] /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/build.xml:98: warning: 'includeantruntime' was not set, defaulting to build.sysclasspath=last; set to false for repeatable builds
        [javac] Compiling 49 source files to /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/bin
        [javac] Note: Some input files use or override a deprecated API.
        [javac] Note: Recompile with -Xlint:deprecation for details.
        [javac] Note: Some input files use unchecked or unsafe operations.
        [javac] Note: Recompile with -Xlint:unchecked for details.
    
    jar:
        [mkdir] Created dir: /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/release
       [jarjar] Building jar: /private/tmp/homebrew-redcar-HEAD-dlRM/vendor/java-mateview/release/java-mateview.jar
    
    BUILD SUCCESSFUL
    Total time: 6 seconds
    cp vendor/java-mateview/lib/java-mateview.rb plugins/edit_view_swt/vendor/
    cp vendor/java-mateview/release/java-mateview.jar plugins/edit_view_swt/vendor/
    cd plugins/application_swt
    ant
    Buildfile: /private/tmp/homebrew-redcar-HEAD-dlRM/plugins/application_swt/build.xml
    
    init:
        [mkdir] Created dir: /private/tmp/homebrew-redcar-HEAD-dlRM/plugins/application_swt/build
    
    compile:
        [javac] /private/tmp/homebrew-redcar-HEAD-dlRM/plugins/application_swt/build.xml:59: warning: 'includeantruntime' was not set, defaulting to build.sysclasspath=last; set to false for repeatable builds
        [javac] Compiling 1 source file to /private/tmp/homebrew-redcar-HEAD-dlRM/plugins/application_swt/build
    
    BUILD FAILED
    /private/tmp/homebrew-redcar-HEAD-dlRM/plugins/application_swt/build.xml:59: /private/tmp/homebrew-redcar-HEAD-dlRM/plugins/application_swt/vendor/jface does not exist.
    
    Total time: 0 seconds
    rake aborted!
    Command failed with status (1): [ant...]
    /private/tmp/homebrew-redcar-HEAD-dlRM/Rakefile:165:in `(root)'
    (See full trace by running task with --trace)
    ==> Exit Status: 1
    http://github.com/mxcl/homebrew/blob/master/Library/Formula/redcar.rb#L14
    ==> Environment
    HOMEBREW_VERSION: 0.8
    HEAD: 9ab5ff260a9aab0628395dd6cbfc9e3ee54209c8
    HOMEBREW_PREFIX: /usr/local
    HOMEBREW_CELLAR: /usr/local/Cellar
    HOMEBREW_REPOSITORY: /usr/local
    HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew
    Hardware: dual-core 64-bit penryn
    OS X: 10.6.7
    Kernel Architecture: i386
    Ruby: 1.8.7-174
    /usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
    Xcode: 4.0.2
    GCC-4.0: build 5494 
    GCC-4.2: build 5666 
    LLVM: build 2335 
    MacPorts or Fink? false
    X11 installed? true
    ==> Build Flags
    CC: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
    CXX: /usr/bin/c++ => /usr/bin/c++-4.2
    LD: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
    CFLAGS: -O3 -march=core2 -msse4.1 -w -pipe
    CXXFLAGS: -O3 -march=core2 -msse4.1 -w -pipe
    MAKEFLAGS: -j2
    
    Error: Failed executing: jruby -S rake build 
    Please report this bug: https://github.com/mxcl/homebrew/wiki/new-issue
