# C++ standard libraries

There are two C++ standard libraries supported by Apple compilers. The current default is libstdc++, supported by Apple GCC compilers, GNU GCC compilers, and clang. The other is libc++, is the default standard library on 10.9 and newer, as well as for clang on older platforms when building C++11 code.

There are subtle incompatibilities between several of the C++ standard libraries, so Homebrew will refuse to install software if a dependency was built with an incompatible C++ library. It's recommended that you install the dependency tree using a compatible compiler.

**If you're on 10.9** - because the default C++ standard library is now libc++, you may not be able to build software using dependencies that you built on 10.8 or lower. If you're reading this page because you were directed here by a build error, you can most likely fix the issue if you reinstall all the dependencies of the package you're trying to build.