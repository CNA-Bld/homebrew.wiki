    brew install pango
    ==> Downloading http://ftp.gnome.org/pub/GNOME/sources/pango/1.28/pango-1.28.4.tar.bz2
    File already downloaded and cached to /Users/krule/Library/Caches/Homebrew
    ==> ./configure --prefix=/usr/local/Cellar/pango/1.28.4 --with-x
    ==> make install
    Making install in pango
      GEN    s-enum-types-h
      GEN    s-enum-types-c
    make  install-recursive
    Making install in opentype
      CC     libharfbuzz_la-hb-blob.lo
      CC     libharfbuzz_la-hb-buffer.lo
      CXX    libharfbuzz_la-hb-font.lo
      CC     libharfbuzz_la-hb-glib.lo
      CC     libharfbuzz_la-hb-shape.lo
      CC     libharfbuzz_la-hb-unicode.lo
      CXX    libharfbuzz_la-hb-ot-layout.lo
      CXX    main-main.o
      CXXLD  libharfbuzz.la
      CXXLD  main
    make[4]: Nothing to be done for `install-exec-am'.
    make[4]: Nothing to be done for `install-data-am'.
    Making install in mini-fribidi
      CC     fribidi.lo
      CC     fribidi_char_type.lo
      CC     fribidi_types.lo
      CCLD   libmini-fribidi.la
    make[4]: Nothing to be done for `install-exec-am'.
    make[4]: Nothing to be done for `install-data-am'.
      CC     break.lo
      CC     ellipsize.lo
      CC     fonts.lo
      CC     glyphstring.lo
      CC     modules.lo
      CC     pango-attributes.lo
      CC     pango-bidi-type.lo
      CC     pango-color.lo
      CC     pango-context.lo
      CC     pango-coverage.lo
      CC     pango-engine.lo
      CC     pango-fontmap.lo
      CC     pango-fontset.lo
      CC     pango-glyph-item.lo
      CC     pango-gravity.lo
      CC     pango-item.lo
      CC     pango-language.lo
      CC     pango-layout.lo
      CC     pango-markup.lo
      CC     pango-matrix.lo
      CC     pango-renderer.lo
      CC     pango-script.lo
      CC     pango-tabs.lo
      CC     pango-utils.lo
      CC     reorder-items.lo
      CC     shape.lo
      CC     pango-enum-types.lo
      CC     module-defs-lang.lo
      CC     pangox.lo
      CC     module-defs-x.lo
      CC     pangox-fontcache.lo
      CC     pangox-fontmap.lo
      CC     pangofc-font.lo
      CC     pangofc-fontmap.lo
      CC     pangofc-decoder.lo
      CC     pangoft2.lo
      CC     module-defs-fc.lo
      CC     pangoft2-fontmap.lo
      CC     pangoft2-render.lo
      CC     pango-ot-buffer.lo
      CC     pango-ot-info.lo
      CC     pango-ot-ruleset.lo
      CC     pango-ot-tag.lo
      CC     pangoxft-font.lo
      CC     pangoxft-fontmap.lo
      CC     pangoxft-render.lo
      CC     libpangocairo_1_0_la-pangocairo-context.lo
      CC     libpangocairo_1_0_la-pangocairo-font.lo
      CC     libpangocairo_1_0_la-pangocairo-fontmap.lo
      CC     libpangocairo_1_0_la-pangocairo-render.lo
      CC     libpangocairo_1_0_la-pangocairo-fcfont.lo
      CC     libpangocairo_1_0_la-pangocairo-fcfontmap.lo
      CC     querymodules.o
      CCLD   libpango-1.0.la
    warning: no debug symbols in executable (-arch x86_64)
      CCLD   libpangox-1.0.la
      CCLD   libpangoft2-1.0.la
    warning: no debug symbols in executable (-arch x86_64)
    i686-apple-darwin10-gcc-4.2.1: /usr/local/lib/libfreetype.dylib: No such file or directory
    make[3]: *** [libpangoft2-1.0.la] Error 1
    make[2]: *** [install-recursive] Error 1
    make[1]: *** [install] Error 2
    make: *** [install-recursive] Error 1
    ==> Exit Status: 2
    http://github.com/mxcl/homebrew/blob/master/Library/Formula/pango.rb#L20
    ==> Environment
    HOMEBREW_VERSION: 0.8
    HEAD: ac29a63d37b3ff6fc0c19a19c1018fbc6f13adb1
    HOMEBREW_PREFIX: /usr/local
    HOMEBREW_CELLAR: /usr/local/Cellar
    HOMEBREW_REPOSITORY: /usr/local
    HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew
    Hardware: dual-core 64-bit penryn
    OS X: 10.6.7
    Kernel Architecture: x86_64
    Ruby: 1.8.7-174
    /usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
    Xcode: 4.0
    GCC-4.0: build 5494 
    GCC-4.2: build 5666 
    LLVM: build 2335 
    MacPorts or Fink? false
    X11 installed? true
    ==> Build Flags
    CC: /usr/bin/gcc-4.2
    CXX: /usr/bin/g++-4.2
    LD: /usr/bin/gcc-4.2
    CFLAGS:  -march=core2 -msse4.1 -w -pipe -O3
    CXXFLAGS:  -march=core2 -msse4.1 -w -pipe -O3
    MAKEFLAGS: -j2

    Error: Failed executing: make install 
    Please report this bug: https://github.com/mxcl/homebrew/wiki/new-issue