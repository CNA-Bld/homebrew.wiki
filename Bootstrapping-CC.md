Crisis averted, right?

 * Even if XCode is still free, it would be a good idea to have alternative tools and be able to bootstrap the CC toolchain (ColinHebert)

<strike>Since Xcode is no longer free not updatable for free till Lion, but Homebrew is, we need a way to provide the CC toolchain to Homebrew users without them having to pay (no cost arguments here please).</strike>

Tools we need:

* CC
* GNUMake
* Bison/yacc
* binutils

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


Stealing the relevant PKGs from the Xcode DMG
=============================================
We can remove 5 or 6 of the .pkgs from the Xcode DMG and stick them as a torrent on some torrent sites. Apple prolly don't care, it's not Xcode it's just the unix tools. This is the best option if we don't mind being dirty thieves.

* Not a wise idea, Steve's hobby is suing, remember. (kaste)
* Probably won't work as they switched completely to llvm afaik. (m_schneider)
* No, the XCode 4 install still includes gcc. In fact, it's even the same version as before. For what it's worth, though: (duskwuff)

```
da38f4b894a079f842798d102ed3d3d963925e53  gcc4.2.pkg
1a4e2d982fc07525caaaf830a904cae238c9eebd  llvm-gcc4.2.pkg
```

Distribute binaries compiled from Apple's open source code
==========================================================
Apple distributes the source code used to create their gcc binaries in accordance with the GPL.
For instance, the source of the toolchain included in Xcode 3.2.6 is [available here](http://www.opensource.apple.com/release/developer-tools-326/).

**Update:** Installers have been created! https://github.com/kennethreitz/osx-gcc-installer (Note that you should *not* use this on top of an Xcode install to get gcc back. For that, use the apple-gcc42 formula from [homebrew_alt](https://github.com/adamv/homebrew-alt).