/usr/bin/cc -c -O3 -march=core2 -msse4.1 -w -pipe -I/usr/X11/include -Xarch_x86_64 -mmacosx-version-min=10.5 -fconstant-cfstrings -O2 -arch x86_64 -Xarch_x86_64 -mmacosx-version-min=10.5 -fvisibility=hidden -fvisibility-inlines-hidden -Wall -W -DQT_SHARED -DQT_BUILD_GUI_LIB -DQT_NO_USING_NAMESPACE -DQT_NO_CAST_TO_ASCII -DQT_ASCII_CAST_WARNINGS -DQT_MOC_COMPAT -DQT_USE_FAST_OPERATOR_PLUS -DQT_USE_FAST_CONCATENATION -DQT_NO_CUPS -DQT_NO_LPR -DQT_NO_OPENTYPE -DQT_NO_STYLE_WINDOWSVISTA -DQT_NO_STYLE_WINDOWSXP -DQT_NO_STYLE_GTK -DQT_NO_STYLE_WINDOWSCE -DQT_NO_STYLE_WINDOWSMOBILE -DQT_NO_STYLE_S60 -DQ_INTERNAL_QAPP_SRC -DQT_NO_DEBUG -DQT_CORE_LIB -DQT_HAVE_MMX -DQT_HAVE_3DNOW -DQT_HAVE_SSE -DQT_HAVE_MMXEXT -DQT_HAVE_SSE2 -DQT_HAVE_SSE3 -DQT_HAVE_SSSE3 -DQT_HAVE_SSE4_1 -DQT_HAVE_SSE4_2 -D_LARGEFILE64_SOURCE -D_LARGEFILE_SOURCE -I../../mkspecs/macx-g++ -I. -I../../include/QtCore -I../../include -I../../include/QtGui -I.rcc/release-shared -Iimage -I../3rdparty/harfbuzz/src -Idialogs -I.moc/release-shared -I.uic/release-shared -F/private/tmp/homebrew-qt-4.7.3-ZYZM/qt-everywhere-opensource-src-4.7.3/lib kernel/qcocoaview_mac.mm -o .obj/release-shared/qcocoaview_mac.o
In file included from kernel/qcocoapanel_mac.mm:66:
kernel/qcocoasharedwindowmethods_mac_p.h: In function ‘NSDragOperation -[QCocoaPanel draggingEntered:](QCocoaPanel*, _message_ref_t*, objc_object*)’:
kernel/qcocoasharedwindowmethods_mac_p.h:312: error: invalid conversion from ‘objc_object*’ to ‘NSDragOperation’
kernel/qcocoasharedwindowmethods_mac_p.h: In function ‘NSDragOperation -[QCocoaPanel draggingUpdated:](QCocoaPanel*, _message_ref_t*, objc_object*)’:
kernel/qcocoasharedwindowmethods_mac_p.h:324: error: invalid conversion from ‘objc_object*’ to ‘NSDragOperation’
kernel/qcocoasharedwindowmethods_mac_p.h: In function ‘void -[QCocoaPanel draggingExited:](QCocoaPanel*, _message_ref_t*, objc_object*)’:
kernel/qcocoasharedwindowmethods_mac_p.h:348: error: return-statement with a value, in function returning 'void'
kernel/qcocoasharedwindowmethods_mac_p.h: In function ‘BOOL -[QCocoaPanel performDragOperation:](QCocoaPanel*, _message_ref_t*, objc_object*)’:
kernel/qcocoasharedwindowmethods_mac_p.h:360: error: invalid conversion from ‘objc_object*’ to ‘BOOL’
make[2]: *** [.obj/release-shared/qcocoapanel_mac.o] Error 1
make[2]: *** Waiting for unfinished jobs....
make[1]: *** [release] Error 2
make: *** [sub-gui-make_default-ordered] Error 2

==> Exit Status: 2
http://github.com/mxcl/homebrew/blob/master/Library/Formula/qt.rb#L69

==> Environment
HOMEBREW_VERSION: 0.8
HEAD: 670a84d5f88efd5b18882052d0a342b6ef1107a2
HOMEBREW_PREFIX: /usr/local
HOMEBREW_CELLAR: /usr/local/Cellar
HOMEBREW_REPOSITORY: /usr/local
HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew
Hardware: dual-core 64-bit penryn
OS X: 10.7.1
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
CC: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
CXX: /usr/bin/c++ => /usr/llvm-gcc-4.2/bin/llvm-g++-4.2
LD: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
CFLAGS: -O3 -march=core2 -msse4.1 -w -pipe
CXXFLAGS: -O3 -march=core2 -msse4.1 -w -pipe -fvisibility=hidden
CPPFLAGS: -I/usr/X11/include
LDFLAGS: -L/usr/X11/lib
MAKEFLAGS: -j2

Error: Failed executing: make 
