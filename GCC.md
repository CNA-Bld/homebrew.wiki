Which GCC?
==========
LLVM or GCC 4.2 or GCC 4.5 or gcc-apple-5666.3?

Homebrew as a policy doesn't dupe, because it's a PITA to support. So deviating from what Apple provides would hurt us. So we should go with LLVM. 

But half of open source software has LLVM compile issues.  So we should go with GCC. 

Not picking the latest GCC seems ridiculous, but open source software is tweaked to build with 4.2 on OS X and may have issues if we go with 4.5

* I'd say deviating on the compiler is not an issue, since we probably have different requirements (first and foremost as you mentioned that apple doesn't care about FOSS packages). I may not be representative but I use gcc-4.6 and used 4.5 before with less issues than 4.2. Does Apple do any customization or special build flags for it's gcc? (kaste)

* Major issue with using a compiler other than Apple's GCC is that `-arch` flags will not be supported which could cause a significant amount of havoc.

* Despite the policy not to duplicate, the source for the [Xcode4 toolchain](http://www.opensource.apple.com/release/developer-tools-40/) _has_ been made available (ttilley)  
  * GCC 4.2.1 as customized by apple [5666.3](http://www.opensource.apple.com/source/gcc/gcc-5666.3/)
  * GNU make 3.81 as customized by apple [126.2](http://www.opensource.apple.com/source/gnumake/gnumake-126.2/)
  * Apple cctools (not binutils) for as/ld/ar/otool [800](http://www.opensource.apple.com/source/cctools/cctools-800/) (the release notes lead to some confusion, however, as they mention xcode 3.2.1 and not 4.0.x)
  * bison 2.3 as customized by apple [13](http://www.opensource.apple.com/source/bison/bison-13/)
  * CoreOSMakefiles [63](http://www.opensource.apple.com/source/CoreOSMakefiles/CoreOSMakefiles-63/) as various apple-patched projects depend on them (like bison). The version for xcode4.0.x, however, doesn't appear to be newer than what is included in [OS X 10.6.8](http://opensource.apple.com/release/mac-os-x-1068/).

Bootstrapping
=============
Build binaries and host them somewhere. You can't build CC without a CC.

* we could utilize the prebuilt gcc from [high performance computing](http://hpc.sourceforge.net) and build our own but that is not the only thing required for bootstrapping, so we'd need to build the smaller ones ourselves (kaste)

Distribute binaries compiled from Apple's open source code
==========================================================
Apple distributes the source code used to create their gcc binaries in accordance with the GPL.
For instance, the source of the toolchain included in Xcode 3.2.6 is [available here](http://www.opensource.apple.com/release/developer-tools-326/).

**Update:** Installers have been created! https://github.com/kennethreitz/osx-gcc-installer (Note that you should *not* use this on top of an Xcode install to get gcc back. For that, use the apple-gcc42 formula from [homebrew_alt](https://github.com/adamv/homebrew-alt).