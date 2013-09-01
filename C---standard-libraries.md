# C++ standard libraries

There are two C++ standard libraries supported by Apple compilers. The current default is libstdc++, supported by Apple GCC compilers, GNU GCC compilers, and clang. The other is libc++, which is used only by clang when building in C++11 mode.

There are subtle incompatibilities between several of the C++ standard libraries, so Homebrew will refuse to install software if a dependency was built with an incompatible C++ library. It's recommended that you install the dependency tree using a compatible compiler.