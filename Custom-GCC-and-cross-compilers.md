Homebrew depends on having a an up-to-date version of Xcode, because it comes with specific versions of `autotools`, `clang`, as well as `llvm-gcc` (`gcc` is just a symlink to `llvm-gcc`, which is just a "gcc"-like frontend for llvm.).

Installing a custom version of GCC or `autotools` into the `$PATH` has the potential to break lots of compiles. So we stick to the Apple-provided compilers.

For cross-compilers based on GCC, these brews will typically be "keg-only", and not linked into the path by default.

Rather than merging in brews for either of these cases at this time, we're listing them on this page. If you come up with a formula for a new version of GCC or cross-compiler suite, please link it in here.

* [[Homebrew-dupes|https://github.com/Homebrew/homebrew-dupes]] provides a binary `gcc-4.2` formula for use with Xcode 4.2+. It can be installed with: `brew tap homebrew/dupes && brew install apple-gcc42`
* [[GCC 4.5.1|http://github.com/mxcl/homebrew/issues/issue/374]]
* [[Homebrew-versions|https://github.com/homebrew/homebrew-versions]] provides an up to date GCC duplicate. 
  `brew tap homebrew/versions && brew install gcc48`
* [[MSP430 development|http://github.com/mxcl/homebrew/issues/issue/2336]]
* [[OS161 development|https://github.com/maxpow4h/homebrew-os161]] Your university probably uses a different version, replacing the URLs with your university's URLs will probably work.
* [[ARM-EABI|https://github.com/paxswill/homebrew-paxswill]] provides an arm-none-eabi toolchain formula.