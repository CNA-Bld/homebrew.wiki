daliotsMacbookPro15-8:~ daliot$ brew install fluidsynth
==> Downloading http://ftp.gnu.org/pub/gnu/gettext/gettext-0.18.1.1.tar.gz
File already downloaded and cached to /Users/daliot/Library/Caches/Homebrew
==> ./configure --disable-dependency-tracking --disable-debug --prefix=/usr/loca
==> make
Making all in gnulib-local
make[1]: Nothing to be done for `all'.
Making all in gettext-runtime
make  all-recursive
Making all in doc
make[3]: Nothing to be done for `all'.
Making all in intl
sed -e '/IN_LIBGLOCALE/d' \
	    -e 's,@''HAVE_POSIX_PRINTF''@,1,g' \
	    -e 's,@''HAVE_ASPRINTF''@,1,g' \
	    -e 's,@''HAVE_NEWLOCALE''@,1,g' \
	    -e 's,@''HAVE_SNPRINTF''@,1,g' \
	    -e 's,@''HAVE_WPRINTF''@,0,g' \
	  < ./libgnuintl.h.in \
	| if test 'no' = yes; then \
	    sed -e 's/extern \([^()]*\);/extern __declspec (dllimport) \1;/'; \
	  else \
	    cat; \
	  fi \
	| sed -e 's/extern \([^"]\)/extern LIBINTL_DLL_EXPORTED \1/' \
	      -e "/#define _LIBINTL_H/r ./export.h" \
	| sed -e 's,@''HAVE_VISIBILITY''@,1,g' \
	  > libgnuintl.h
sed -e '/IN_LIBGLOCALE/d' \
	    -e 's,@''HAVE_POSIX_PRINTF''@,1,g' \
	    -e 's,@''HAVE_ASPRINTF''@,1,g' \
	    -e 's,@''HAVE_NEWLOCALE''@,1,g' \
	    -e 's,@''HAVE_SNPRINTF''@,1,g' \
	    -e 's,@''HAVE_WPRINTF''@,0,g' \
	  < ./libgnuintl.h.in > libintl.h
/bin/sh ./config.charset 'x86_64-apple-darwin11.4.2' > t-charset.alias
sed -e '/^#/d' -e 's/@''PACKAGE''@/gettext-runtime/g' ./ref-add.sin > t-ref-add.sed
mv t-ref-add.sed ref-add.sed
sed -e '/^#/d' -e 's/@''PACKAGE''@/gettext-runtime/g' ./ref-del.sin > t-ref-del.sed
mv t-charset.alias charset.alias
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./bindtextdom.c
mv t-ref-del.sed ref-del.sed
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./dcgettext.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./bindtextdom.c  -fno-common -DPIC -o .libs/bindtextdom.o
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./dcgettext.c  -fno-common -DPIC -o .libs/dcgettext.o
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./dcgettext.c -o dcgettext.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./bindtextdom.c -o bindtextdom.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./dgettext.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./dgettext.c  -fno-common -DPIC -o .libs/dgettext.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./gettext.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./dgettext.c -o dgettext.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./gettext.c  -fno-common -DPIC -o .libs/gettext.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./finddomain.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./gettext.c -o gettext.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./finddomain.c  -fno-common -DPIC -o .libs/finddomain.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./hash-string.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./hash-string.c  -fno-common -DPIC -o .libs/hash-string.o
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./finddomain.c -o finddomain.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./hash-string.c -o hash-string.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./loadmsgcat.c
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./localealias.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./loadmsgcat.c  -fno-common -DPIC -o .libs/loadmsgcat.o
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./localealias.c  -fno-common -DPIC -o .libs/localealias.o
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./localealias.c -o localealias.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./textdomain.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./textdomain.c  -fno-common -DPIC -o .libs/textdomain.o
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./loadmsgcat.c -o loadmsgcat.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./textdomain.c -o textdomain.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./l10nflist.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./l10nflist.c  -fno-common -DPIC -o .libs/l10nflist.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./explodename.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./l10nflist.c -o l10nflist.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./explodename.c  -fno-common -DPIC -o .libs/explodename.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./dcigettext.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./explodename.c -o explodename.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./dcigettext.c  -fno-common -DPIC -o .libs/dcigettext.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./dcngettext.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./dcngettext.c  -fno-common -DPIC -o .libs/dcngettext.o
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./dcngettext.c -o dcngettext.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./dngettext.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./dcigettext.c -o dcigettext.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./dngettext.c  -fno-common -DPIC -o .libs/dngettext.o
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./dngettext.c -o dngettext.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./ngettext.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./ngettext.c  -fno-common -DPIC -o .libs/ngettext.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./plural.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./ngettext.c -o ngettext.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./plural.c  -fno-common -DPIC -o .libs/plural.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./plural-exp.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./plural-exp.c  -fno-common -DPIC -o .libs/plural-exp.o
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./plural-exp.c -o plural-exp.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./plural.c -o plural.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./localcharset.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./localcharset.c  -fno-common -DPIC -o .libs/localcharset.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./threadlib.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./localcharset.c -o localcharset.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./threadlib.c  -fno-common -DPIC -o .libs/threadlib.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./lock.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./threadlib.c -o threadlib.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./relocatable.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./lock.c  -fno-common -DPIC -o .libs/lock.o
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./lock.c -o lock.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./relocatable.c  -fno-common -DPIC -o .libs/relocatable.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./langprefs.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./relocatable.c -o relocatable.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./langprefs.c  -fno-common -DPIC -o .libs/langprefs.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./localename.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./localename.c  -fno-common -DPIC -o .libs/localename.o
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./langprefs.c -o langprefs.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./localename.c -o localename.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./log.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./log.c  -fno-common -DPIC -o .libs/log.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./printf.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./log.c -o log.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./printf.c  -fno-common -DPIC -o .libs/printf.o
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./printf.c -o printf.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./setlocale.c
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./version.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./setlocale.c  -fno-common -DPIC -o .libs/setlocale.o
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./version.c  -fno-common -DPIC -o .libs/version.o
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./version.c -o version.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./osdep.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./setlocale.c -o setlocale.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./osdep.c  -fno-common -DPIC -o .libs/osdep.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ./intl-compat.c
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./osdep.c -o osdep.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./intl-compat.c  -fno-common -DPIC -o .libs/intl-compat.o
libtool: compile:  /usr/bin/cc -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I. -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ./intl-compat.c -o intl-compat.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=link \
	  /usr/bin/cc  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden   -o libintl.la \
	  bindtextdom.lo dcgettext.lo dgettext.lo gettext.lo finddomain.lo hash-string.lo loadmsgcat.lo localealias.lo textdomain.lo l10nflist.lo explodename.lo dcigettext.lo dcngettext.lo dngettext.lo ngettext.lo plural.lo plural-exp.lo localcharset.lo threadlib.lo lock.lo relocatable.lo langprefs.lo localename.lo log.lo printf.lo setlocale.lo version.lo osdep.lo intl-compat.lo -liconv -Wl,-framework -Wl,CoreFoundation   -lc \
	   \
	  -version-info 9:1:1 \
	  -rpath /usr/local/Cellar/gettext/0.18.1.1/lib \
	  -no-undefined
libtool: link: /usr/bin/cc -dynamiclib  -o .libs/libintl.8.dylib  .libs/bindtextdom.o .libs/dcgettext.o .libs/dgettext.o .libs/gettext.o .libs/finddomain.o .libs/hash-string.o .libs/loadmsgcat.o .libs/localealias.o .libs/textdomain.o .libs/l10nflist.o .libs/explodename.o .libs/dcigettext.o .libs/dcngettext.o .libs/dngettext.o .libs/ngettext.o .libs/plural.o .libs/plural-exp.o .libs/localcharset.o .libs/threadlib.o .libs/lock.o .libs/relocatable.o .libs/langprefs.o .libs/localename.o .libs/log.o .libs/printf.o .libs/setlocale.o .libs/version.o .libs/osdep.o .libs/intl-compat.o   -liconv -lc  -march=core2 -msse4.1 -Wl,-framework -Wl,CoreFoundation   -install_name  /usr/local/Cellar/gettext/0.18.1.1/lib/libintl.8.dylib -compatibility_version 10 -current_version 10.1 -Wl,-single_module
libtool: link: dsymutil .libs/libintl.8.dylib || :
warning: no debug symbols in executable (-arch x86_64)
libtool: link: (cd ".libs" && rm -f "libintl.dylib" && ln -s "libintl.8.dylib" "libintl.dylib")
libtool: link: ar cru .libs/libintl.a  bindtextdom.o dcgettext.o dgettext.o gettext.o finddomain.o hash-string.o loadmsgcat.o localealias.o textdomain.o l10nflist.o explodename.o dcigettext.o dcngettext.o dngettext.o ngettext.o plural.o plural-exp.o localcharset.o threadlib.o lock.o relocatable.o langprefs.o localename.o log.o printf.o setlocale.o version.o osdep.o intl-compat.o
/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/ranlib: file: .libs/libintl.a(threadlib.o) has no symbols
/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/ranlib: file: .libs/libintl.a(printf.o) has no symbols
/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/ranlib: file: .libs/libintl.a(osdep.o) has no symbols
libtool: link: ranlib .libs/libintl.a
ranlib: file: .libs/libintl.a(threadlib.o) has no symbols
ranlib: file: .libs/libintl.a(printf.o) has no symbols
ranlib: file: .libs/libintl.a(osdep.o) has no symbols
libtool: link: ( cd ".libs" && rm -f "libintl.la" && ln -s "../libintl.la" "libintl.la" )
Making all in intl-java
/bin/sh ../javacomp.sh -d . ./gnu/gettext/GettextResource.java
jar cf libintl.jar gnu/gettext/GettextResource*.class
Making all in intl-csharp
make[3]: Nothing to be done for `all'.
Making all in gnulib-lib
rm -f alloca.h-t alloca.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./alloca.in.h; \
	} > alloca.h-t && \
	mv -f alloca.h-t alloca.h
rm -f arg-nonnull.h-t arg-nonnull.h && \
	sed -n -e '/GL_ARG_NONNULL/,$p' \
	  < ../../build-aux/arg-nonnull.h \
	  > arg-nonnull.h-t && \
	mv arg-nonnull.h-t arg-nonnull.h
rm -f c++defs.h-t c++defs.h && \
	sed -n -e '/_GL_CXXDEFS/,$p' \
	  < ../../build-aux/c++defs.h \
	  > c++defs.h-t && \
	mv c++defs.h-t c++defs.h
rm -f configmake.h-t && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  echo '#define PREFIX "/usr/local/Cellar/gettext/0.18.1.1"'; \
	  echo '#define EXEC_PREFIX "/usr/local/Cellar/gettext/0.18.1.1"'; \
	  echo '#define BINDIR "/usr/local/Cellar/gettext/0.18.1.1/bin"'; \
	  echo '#define SBINDIR "/usr/local/Cellar/gettext/0.18.1.1/sbin"'; \
	  echo '#define LIBEXECDIR "/usr/local/Cellar/gettext/0.18.1.1/libexec"'; \
	  echo '#define DATAROOTDIR "/usr/local/Cellar/gettext/0.18.1.1/share"'; \
	  echo '#define DATADIR "/usr/local/Cellar/gettext/0.18.1.1/share"'; \
	  echo '#define SYSCONFDIR "/usr/local/Cellar/gettext/0.18.1.1/etc"'; \
	  echo '#define SHAREDSTATEDIR "/usr/local/Cellar/gettext/0.18.1.1/com"'; \
	  echo '#define LOCALSTATEDIR "/usr/local/Cellar/gettext/0.18.1.1/var"'; \
	  echo '#define INCLUDEDIR "/usr/local/Cellar/gettext/0.18.1.1/include"'; \
	  echo '#define OLDINCLUDEDIR "/usr/include"'; \
	  echo '#define DOCDIR "/usr/local/Cellar/gettext/0.18.1.1/share/doc/gettext"'; \
	  echo '#define INFODIR "/usr/local/Cellar/gettext/0.18.1.1/share/info"'; \
	  echo '#define HTMLDIR "/usr/local/Cellar/gettext/0.18.1.1/share/doc/gettext"'; \
	  echo '#define DVIDIR "/usr/local/Cellar/gettext/0.18.1.1/share/doc/gettext"'; \
	  echo '#define PDFDIR "/usr/local/Cellar/gettext/0.18.1.1/share/doc/gettext"'; \
	  echo '#define PSDIR "/usr/local/Cellar/gettext/0.18.1.1/share/doc/gettext"'; \
	  echo '#define LIBDIR "/usr/local/Cellar/gettext/0.18.1.1/lib"'; \
	  echo '#define LISPDIR ""'; \
	  echo '#define LOCALEDIR "/usr/local/Cellar/gettext/0.18.1.1/share/locale"'; \
	  echo '#define MANDIR "/usr/local/Cellar/gettext/0.18.1.1/share/man"'; \
	  echo '#define MANEXT ""'; \
	  echo '#define PKGDATADIR "/usr/local/Cellar/gettext/0.18.1.1/share/gettext-runtime"'; \
	  echo '#define PKGINCLUDEDIR "/usr/local/Cellar/gettext/0.18.1.1/include/gettext-runtime"'; \
	  echo '#define PKGLIBDIR "/usr/local/Cellar/gettext/0.18.1.1/lib/gettext-runtime"'; \
	  echo '#define PKGLIBEXECDIR "/usr/local/Cellar/gettext/0.18.1.1/libexec/gettext-runtime"'; \
	} | sed '/""/d' > configmake.h-t && \
	if test -f configmake.h && cmp configmake.h-t configmake.h > /dev/null; then \
	  rm -f configmake.h-t; \
	else \
	  rm -f configmake.h; mv configmake.h-t configmake.h; \
	fi
rm -f getopt.h-t getopt.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's|@''HAVE_GETOPT_H''@|1|g' \
	      -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_GETOPT_H''@|<getopt.h>|g' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      < ./getopt.in.h; \
	} > getopt.h-t && \
	mv -f getopt.h-t getopt.h
rm -f warn-on-use.h-t warn-on-use.h && \
	sed -n -e '/^.ifndef/,$p' \
	  < ../../build-aux/warn-on-use.h \
	  > warn-on-use.h-t && \
	mv warn-on-use.h-t warn-on-use.h
rm -f stdbool.h-t stdbool.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's/@''HAVE__BOOL''@/1/g' < ./stdbool.in.h; \
	} > stdbool.h-t && \
	mv stdbool.h-t stdbool.h
rm -f stdint.h-t stdint.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's/@''HAVE_STDINT_H''@/1/g' \
	      -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_STDINT_H''@|<stdint.h>|g' \
	      -e 's/@''HAVE_SYS_TYPES_H''@/1/g' \
	      -e 's/@''HAVE_INTTYPES_H''@/1/g' \
	      -e 's/@''HAVE_SYS_INTTYPES_H''@/0/g' \
	      -e 's/@''HAVE_SYS_BITYPES_H''@/0/g' \
	      -e 's/@''HAVE_LONG_LONG_INT''@/1/g' \
	      -e 's/@''HAVE_UNSIGNED_LONG_LONG_INT''@/1/g' \
	      -e 's/@''APPLE_UNIVERSAL_BUILD''@/0/g' \
	      -e 's/@''BITSIZEOF_PTRDIFF_T''@/64/g' \
	      -e 's/@''PTRDIFF_T_SUFFIX''@/l/g' \
	      -e 's/@''BITSIZEOF_SIG_ATOMIC_T''@/32/g' \
	      -e 's/@''HAVE_SIGNED_SIG_ATOMIC_T''@/1/g' \
	      -e 's/@''SIG_ATOMIC_T_SUFFIX''@//g' \
	      -e 's/@''BITSIZEOF_SIZE_T''@/64/g' \
	      -e 's/@''SIZE_T_SUFFIX''@/ul/g' \
	      -e 's/@''BITSIZEOF_WCHAR_T''@/32/g' \
	      -e 's/@''HAVE_SIGNED_WCHAR_T''@/1/g' \
	      -e 's/@''WCHAR_T_SUFFIX''@//g' \
	      -e 's/@''BITSIZEOF_WINT_T''@/32/g' \
	      -e 's/@''HAVE_SIGNED_WINT_T''@/1/g' \
	      -e 's/@''WINT_T_SUFFIX''@//g' \
	      < ./stdint.in.h; \
	} > stdint.h-t && \
	mv stdint.h-t stdint.h
rm -f stdio.h-t stdio.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */' && \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_STDIO_H''@|<stdio.h>|g' \
	      -e 's|@''GNULIB_DPRINTF''@|0|g' \
	      -e 's|@''GNULIB_FCLOSE''@|0|g' \
	      -e 's|@''GNULIB_FFLUSH''@|0|g' \
	      -e 's|@''GNULIB_FOPEN''@|0|g' \
	      -e 's|@''GNULIB_FPRINTF''@|1|g' \
	      -e 's|@''GNULIB_FPRINTF_POSIX''@|0|g' \
	      -e 's|@''GNULIB_FPURGE''@|0|g' \
	      -e 's|@''GNULIB_FPUTC''@|1|g' \
	      -e 's|@''GNULIB_FPUTS''@|1|g' \
	      -e 's|@''GNULIB_FREOPEN''@|0|g' \
	      -e 's|@''GNULIB_FSEEK''@|0|g' \
	      -e 's|@''GNULIB_FSEEKO''@|0|g' \
	      -e 's|@''GNULIB_FTELL''@|0|g' \
	      -e 's|@''GNULIB_FTELLO''@|0|g' \
	      -e 's|@''GNULIB_FWRITE''@|1|g' \
	      -e 's|@''GNULIB_GETDELIM''@|0|g' \
	      -e 's|@''GNULIB_GETLINE''@|0|g' \
	      -e 's|@''GNULIB_OBSTACK_PRINTF''@|0|g' \
	      -e 's|@''GNULIB_OBSTACK_PRINTF_POSIX''@|0|g' \
	      -e 's|@''GNULIB_PERROR''@|0|g' \
	      -e 's|@''GNULIB_POPEN''@|0|g' \
	      -e 's|@''GNULIB_PRINTF''@|1|g' \
	      -e 's|@''GNULIB_PRINTF_POSIX''@|0|g' \
	      -e 's|@''GNULIB_PUTC''@|1|g' \
	      -e 's|@''GNULIB_PUTCHAR''@|1|g' \
	      -e 's|@''GNULIB_PUTS''@|1|g' \
	      -e 's|@''GNULIB_REMOVE''@|0|g' \
	      -e 's|@''GNULIB_RENAME''@|0|g' \
	      -e 's|@''GNULIB_RENAMEAT''@|0|g' \
	      -e 's|@''GNULIB_SNPRINTF''@|0|g' \
	      -e 's|@''GNULIB_SPRINTF_POSIX''@|0|g' \
	      -e 's|@''GNULIB_STDIO_H_SIGPIPE''@|1|g' \
	      -e 's|@''GNULIB_TMPFILE''@|0|g' \
	      -e 's|@''GNULIB_VASPRINTF''@|0|g' \
	      -e 's|@''GNULIB_VDPRINTF''@|0|g' \
	      -e 's|@''GNULIB_VFPRINTF''@|1|g' \
	      -e 's|@''GNULIB_VFPRINTF_POSIX''@|0|g' \
	      -e 's|@''GNULIB_VPRINTF''@|1|g' \
	      -e 's|@''GNULIB_VPRINTF_POSIX''@|0|g' \
	      -e 's|@''GNULIB_VSNPRINTF''@|0|g' \
	      -e 's|@''GNULIB_VSPRINTF_POSIX''@|0|g' \
	      < ./stdio.in.h | \
	  sed -e 's|@''HAVE_DECL_FPURGE''@|1|g' \
	      -e 's|@''HAVE_DECL_GETDELIM''@|1|g' \
	      -e 's|@''HAVE_DECL_GETLINE''@|1|g' \
	      -e 's|@''HAVE_DECL_OBSTACK_PRINTF''@|1|g' \
	      -e 's|@''HAVE_DECL_SNPRINTF''@|1|g' \
	      -e 's|@''HAVE_DECL_VSNPRINTF''@|1|g' \
	      -e 's|@''HAVE_DPRINTF''@|1|g' \
	      -e 's|@''HAVE_FSEEKO''@|1|g' \
	      -e 's|@''HAVE_FTELLO''@|1|g' \
	      -e 's|@''HAVE_RENAMEAT''@|1|g' \
	      -e 's|@''HAVE_VASPRINTF''@|1|g' \
	      -e 's|@''HAVE_VDPRINTF''@|1|g' \
	      -e 's|@''REPLACE_DPRINTF''@|0|g' \
	      -e 's|@''REPLACE_FCLOSE''@|0|g' \
	      -e 's|@''REPLACE_FFLUSH''@|0|g' \
	      -e 's|@''REPLACE_FOPEN''@|0|g' \
	      -e 's|@''REPLACE_FPRINTF''@|0|g' \
	      -e 's|@''REPLACE_FPURGE''@|0|g' \
	      -e 's|@''REPLACE_FREOPEN''@|0|g' \
	      -e 's|@''REPLACE_FSEEK''@|0|g' \
	      -e 's|@''REPLACE_FSEEKO''@|0|g' \
	      -e 's|@''REPLACE_FTELL''@|0|g' \
	      -e 's|@''REPLACE_FTELLO''@|0|g' \
	      -e 's|@''REPLACE_GETDELIM''@|0|g' \
	      -e 's|@''REPLACE_GETLINE''@|0|g' \
	      -e 's|@''REPLACE_OBSTACK_PRINTF''@|0|g' \
	      -e 's|@''REPLACE_PERROR''@|0|g' \
	      -e 's|@''REPLACE_POPEN''@|0|g' \
	      -e 's|@''REPLACE_PRINTF''@|0|g' \
	      -e 's|@''REPLACE_REMOVE''@|0|g' \
	      -e 's|@''REPLACE_RENAME''@|0|g' \
	      -e 's|@''REPLACE_RENAMEAT''@|0|g' \
	      -e 's|@''REPLACE_SNPRINTF''@|0|g' \
	      -e 's|@''REPLACE_SPRINTF''@|0|g' \
	      -e 's|@''REPLACE_STDIO_WRITE_FUNCS''@|0|g' \
	      -e 's|@''REPLACE_TMPFILE''@|0|g' \
	      -e 's|@''REPLACE_VASPRINTF''@|0|g' \
	      -e 's|@''REPLACE_VDPRINTF''@|0|g' \
	      -e 's|@''REPLACE_VFPRINTF''@|0|g' \
	      -e 's|@''REPLACE_VPRINTF''@|0|g' \
	      -e 's|@''REPLACE_VSNPRINTF''@|0|g' \
	      -e 's|@''REPLACE_VSPRINTF''@|0|g' \
	      -e 's|@''ASM_SYMBOL_PREFIX''@|"_"|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h'; \
	} > stdio.h-t && \
	mv stdio.h-t stdio.h
rm -f stdlib.h-t stdlib.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */' && \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_STDLIB_H''@|<stdlib.h>|g' \
	      -e 's|@''GNULIB_ATOLL''@|0|g' \
	      -e 's|@''GNULIB_CALLOC_POSIX''@|0|g' \
	      -e 's|@''GNULIB_CANONICALIZE_FILE_NAME''@|1|g' \
	      -e 's|@''GNULIB_GETLOADAVG''@|0|g' \
	      -e 's|@''GNULIB_GETSUBOPT''@|0|g' \
	      -e 's|@''GNULIB_GRANTPT''@|0|g' \
	      -e 's|@''GNULIB_MALLOC_POSIX''@|1|g' \
	      -e 's|@''GNULIB_MKDTEMP''@|0|g' \
	      -e 's|@''GNULIB_MKOSTEMP''@|0|g' \
	      -e 's|@''GNULIB_MKOSTEMPS''@|0|g' \
	      -e 's|@''GNULIB_MKSTEMP''@|0|g' \
	      -e 's|@''GNULIB_MKSTEMPS''@|0|g' \
	      -e 's|@''GNULIB_PTSNAME''@|0|g' \
	      -e 's|@''GNULIB_PUTENV''@|0|g' \
	      -e 's|@''GNULIB_RANDOM_R''@|0|g' \
	      -e 's|@''GNULIB_REALLOC_POSIX''@|0|g' \
	      -e 's|@''GNULIB_REALPATH''@|1|g' \
	      -e 's|@''GNULIB_RPMATCH''@|0|g' \
	      -e 's|@''GNULIB_SETENV''@|0|g' \
	      -e 's|@''GNULIB_STRTOD''@|0|g' \
	      -e 's|@''GNULIB_STRTOLL''@|0|g' \
	      -e 's|@''GNULIB_STRTOULL''@|0|g' \
	      -e 's|@''GNULIB_UNLOCKPT''@|0|g' \
	      -e 's|@''GNULIB_UNSETENV''@|0|g' \
	      -e 's|@''HAVE_ATOLL''@|1|g' \
	      -e 's|@''HAVE_CALLOC_POSIX''@|1|g' \
	      -e 's|@''HAVE_CANONICALIZE_FILE_NAME''@|0|g' \
	      -e 's|@''HAVE_DECL_GETLOADAVG''@|1|g' \
	      -e 's|@''HAVE_GETSUBOPT''@|1|g' \
	      -e 's|@''HAVE_GRANTPT''@|1|g' \
	      -e 's|@''HAVE_MALLOC_POSIX''@|1|g' \
	      -e 's|@''HAVE_MKDTEMP''@|1|g' \
	      -e 's|@''HAVE_MKOSTEMP''@|1|g' \
	      -e 's|@''HAVE_MKOSTEMPS''@|1|g' \
	      -e 's|@''HAVE_MKSTEMP''@|1|g' \
	      -e 's|@''HAVE_MKSTEMPS''@|1|g' \
	      -e 's|@''HAVE_PTSNAME''@|1|g' \
	      -e 's|@''HAVE_RANDOM_H''@|0|g' \
	      -e 's|@''HAVE_RANDOM_R''@|1|g' \
	      -e 's|@''HAVE_REALLOC_POSIX''@|1|g' \
	      -e 's|@''HAVE_REALPATH''@|1|g' \
	      -e 's|@''HAVE_RPMATCH''@|1|g' \
	      -e 's|@''HAVE_SETENV''@|1|g' \
	      -e 's|@''HAVE_STRTOD''@|1|g' \
	      -e 's|@''HAVE_STRTOLL''@|1|g' \
	      -e 's|@''HAVE_STRTOULL''@|1|g' \
	      -e 's|@''HAVE_STRUCT_RANDOM_DATA''@|0|g' \
	      -e 's|@''HAVE_SYS_LOADAVG_H''@|0|g' \
	      -e 's|@''HAVE_UNLOCKPT''@|1|g' \
	      -e 's|@''HAVE_UNSETENV''@|1|g' \
	      -e 's|@''REPLACE_CANONICALIZE_FILE_NAME''@|0|g' \
	      -e 's|@''REPLACE_MKSTEMP''@|0|g' \
	      -e 's|@''REPLACE_PUTENV''@|0|g' \
	      -e 's|@''REPLACE_REALPATH''@|1|g' \
	      -e 's|@''REPLACE_SETENV''@|1|g' \
	      -e 's|@''REPLACE_STRTOD''@|0|g' \
	      -e 's|@''REPLACE_UNSETENV''@|0|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./stdlib.in.h; \
	} > stdlib.h-t && \
	mv stdlib.h-t stdlib.h
rm -f string.h-t string.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */' && \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_STRING_H''@|<string.h>|g' \
	      -e 's|@''GNULIB_MBSLEN''@|1|g' \
	      -e 's|@''GNULIB_MBSNLEN''@|0|g' \
	      -e 's|@''GNULIB_MBSCHR''@|0|g' \
	      -e 's|@''GNULIB_MBSRCHR''@|0|g' \
	      -e 's|@''GNULIB_MBSSTR''@|1|g' \
	      -e 's|@''GNULIB_MBSCASECMP''@|0|g' \
	      -e 's|@''GNULIB_MBSNCASECMP''@|0|g' \
	      -e 's|@''GNULIB_MBSPCASECMP''@|0|g' \
	      -e 's|@''GNULIB_MBSCASESTR''@|0|g' \
	      -e 's|@''GNULIB_MBSCSPN''@|0|g' \
	      -e 's|@''GNULIB_MBSPBRK''@|0|g' \
	      -e 's|@''GNULIB_MBSSPN''@|0|g' \
	      -e 's|@''GNULIB_MBSSEP''@|0|g' \
	      -e 's|@''GNULIB_MBSTOK_R''@|0|g' \
	      -e 's|@''GNULIB_MEMCHR''@|1|g' \
	      -e 's|@''GNULIB_MEMMEM''@|0|g' \
	      -e 's|@''GNULIB_MEMPCPY''@|0|g' \
	      -e 's|@''GNULIB_MEMRCHR''@|0|g' \
	      -e 's|@''GNULIB_RAWMEMCHR''@|0|g' \
	      -e 's|@''GNULIB_STPCPY''@|0|g' \
	      -e 's|@''GNULIB_STPNCPY''@|0|g' \
	      -e 's|@''GNULIB_STRCHRNUL''@|0|g' \
	      -e 's|@''GNULIB_STRDUP''@|0|g' \
	      -e 's|@''GNULIB_STRNCAT''@|0|g' \
	      -e 's|@''GNULIB_STRNDUP''@|0|g' \
	      -e 's|@''GNULIB_STRNLEN''@|1|g' \
	      -e 's|@''GNULIB_STRPBRK''@|0|g' \
	      -e 's|@''GNULIB_STRSEP''@|0|g' \
	      -e 's|@''GNULIB_STRSTR''@|0|g' \
	      -e 's|@''GNULIB_STRCASESTR''@|0|g' \
	      -e 's|@''GNULIB_STRTOK_R''@|0|g' \
	      -e 's|@''GNULIB_STRERROR''@|1|g' \
	      -e 's|@''GNULIB_STRSIGNAL''@|0|g' \
	      -e 's|@''GNULIB_STRVERSCMP''@|0|g' \
	      < ./string.in.h | \
	  sed -e 's|@''HAVE_MBSLEN''@|0|g' \
	      -e 's|@''HAVE_MEMCHR''@|1|g' \
	      -e 's|@''HAVE_DECL_MEMMEM''@|1|g' \
	      -e 's|@''HAVE_MEMPCPY''@|1|g' \
	      -e 's|@''HAVE_DECL_MEMRCHR''@|1|g' \
	      -e 's|@''HAVE_RAWMEMCHR''@|1|g' \
	      -e 's|@''HAVE_STPCPY''@|1|g' \
	      -e 's|@''HAVE_STPNCPY''@|1|g' \
	      -e 's|@''HAVE_STRCHRNUL''@|1|g' \
	      -e 's|@''HAVE_DECL_STRDUP''@|1|g' \
	      -e 's|@''HAVE_DECL_STRNDUP''@|1|g' \
	      -e 's|@''HAVE_DECL_STRNLEN''@|1|g' \
	      -e 's|@''HAVE_STRPBRK''@|1|g' \
	      -e 's|@''HAVE_STRSEP''@|1|g' \
	      -e 's|@''HAVE_STRCASESTR''@|1|g' \
	      -e 's|@''HAVE_DECL_STRTOK_R''@|1|g' \
	      -e 's|@''HAVE_DECL_STRSIGNAL''@|1|g' \
	      -e 's|@''HAVE_STRVERSCMP''@|1|g' \
	      -e 's|@''REPLACE_STPNCPY''@|0|g' \
	      -e 's|@''REPLACE_MEMCHR''@|0|g' \
	      -e 's|@''REPLACE_MEMMEM''@|0|g' \
	      -e 's|@''REPLACE_STRCASESTR''@|0|g' \
	      -e 's|@''REPLACE_STRDUP''@|0|g' \
	      -e 's|@''REPLACE_STRSTR''@|0|g' \
	      -e 's|@''REPLACE_STRERROR''@|0|g' \
	      -e 's|@''REPLACE_STRNCAT''@|0|g' \
	      -e 's|@''REPLACE_STRNDUP''@|0|g' \
	      -e 's|@''REPLACE_STRNLEN''@|0|g' \
	      -e 's|@''REPLACE_STRSIGNAL''@|0|g' \
	      -e 's|@''REPLACE_STRTOK_R''@|0|g' \
	      -e 's|@''UNDEFINE_STRTOK_R''@|0|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h'; \
	      < ./string.in.h; \
	} > string.h-t && \
	mv string.h-t string.h
../../build-aux/install-sh -c -d sys
rm -f time.h-t time.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */' && \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_TIME_H''@|<time.h>|g' \
	      -e 's|@''GNULIB_MKTIME''@|0|g' \
	      -e 's|@''GNULIB_NANOSLEEP''@|0|g' \
	      -e 's|@''GNULIB_STRPTIME''@|0|g' \
	      -e 's|@''GNULIB_TIMEGM''@|0|g' \
	      -e 's|@''GNULIB_TIME_R''@|0|g' \
	      -e 's|@''HAVE_LOCALTIME_R''@|1|g' \
	      -e 's|@''HAVE_NANOSLEEP''@|1|g' \
	      -e 's|@''HAVE_STRPTIME''@|1|g' \
	      -e 's|@''HAVE_TIMEGM''@|1|g' \
	      -e 's|@''REPLACE_LOCALTIME_R''@|GNULIB_PORTCHECK|g' \
	      -e 's|@''REPLACE_MKTIME''@|GNULIB_PORTCHECK|g' \
	      -e 's|@''REPLACE_NANOSLEEP''@|GNULIB_PORTCHECK|g' \
	      -e 's|@''REPLACE_TIMEGM''@|GNULIB_PORTCHECK|g' \
	      -e 's|@''PTHREAD_H_DEFINES_STRUCT_TIMESPEC''@|0|g' \
	      -e 's|@''SYS_TIME_H_DEFINES_STRUCT_TIMESPEC''@|0|g' \
	      -e 's|@''TIME_H_DEFINES_STRUCT_TIMESPEC''@|1|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./time.in.h; \
	} > time.h-t && \
	mv time.h-t time.h
rm -f unistd.h-t unistd.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's|@''HAVE_UNISTD_H''@|1|g' \
	      -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_UNISTD_H''@|<unistd.h>|g' \
	      -e 's|@''GNULIB_CHOWN''@|0|g' \
	      -e 's|@''GNULIB_CLOSE''@|0|g' \
	      -e 's|@''GNULIB_DUP2''@|0|g' \
	      -e 's|@''GNULIB_DUP3''@|0|g' \
	      -e 's|@''GNULIB_ENVIRON''@|1|g' \
	      -e 's|@''GNULIB_EUIDACCESS''@|0|g' \
	      -e 's|@''GNULIB_FACCESSAT''@|0|g' \
	      -e 's|@''GNULIB_FCHDIR''@|0|g' \
	      -e 's|@''GNULIB_FCHOWNAT''@|0|g' \
	      -e 's|@''GNULIB_FSYNC''@|0|g' \
	      -e 's|@''GNULIB_FTRUNCATE''@|0|g' \
	      -e 's|@''GNULIB_GETCWD''@|0|g' \
	      -e 's|@''GNULIB_GETDOMAINNAME''@|0|g' \
	      -e 's|@''GNULIB_GETDTABLESIZE''@|0|g' \
	      -e 's|@''GNULIB_GETGROUPS''@|0|g' \
	      -e 's|@''GNULIB_GETHOSTNAME''@|0|g' \
	      -e 's|@''GNULIB_GETLOGIN''@|0|g' \
	      -e 's|@''GNULIB_GETLOGIN_R''@|0|g' \
	      -e 's|@''GNULIB_GETPAGESIZE''@|0|g' \
	      -e 's|@''GNULIB_GETUSERSHELL''@|0|g' \
	      -e 's|@''GNULIB_LCHOWN''@|0|g' \
	      -e 's|@''GNULIB_LINK''@|0|g' \
	      -e 's|@''GNULIB_LINKAT''@|0|g' \
	      -e 's|@''GNULIB_LSEEK''@|0|g' \
	      -e 's|@''GNULIB_PIPE2''@|0|g' \
	      -e 's|@''GNULIB_PREAD''@|0|g' \
	      -e 's|@''GNULIB_PWRITE''@|0|g' \
	      -e 's|@''GNULIB_READLINK''@|1|g' \
	      -e 's|@''GNULIB_READLINKAT''@|0|g' \
	      -e 's|@''GNULIB_RMDIR''@|0|g' \
	      -e 's|@''GNULIB_SLEEP''@|0|g' \
	      -e 's|@''GNULIB_SYMLINK''@|0|g' \
	      -e 's|@''GNULIB_SYMLINKAT''@|0|g' \
	      -e 's|@''GNULIB_TTYNAME_R''@|0|g' \
	      -e 's|@''GNULIB_UNISTD_H_GETOPT''@|1|g' \
	      -e 's|@''GNULIB_UNISTD_H_SIGPIPE''@|1|g' \
	      -e 's|@''GNULIB_UNLINK''@|0|g' \
	      -e 's|@''GNULIB_UNLINKAT''@|0|g' \
	      -e 's|@''GNULIB_USLEEP''@|0|g' \
	      -e 's|@''GNULIB_WRITE''@|0|g' \
	      < ./unistd.in.h | \
	  sed -e 's|@''HAVE_CHOWN''@|1|g' \
	      -e 's|@''HAVE_DUP2''@|1|g' \
	      -e 's|@''HAVE_DUP3''@|1|g' \
	      -e 's|@''HAVE_EUIDACCESS''@|1|g' \
	      -e 's|@''HAVE_FACCESSAT''@|1|g' \
	      -e 's|@''HAVE_FCHDIR''@|1|g' \
	      -e 's|@''HAVE_FCHOWNAT''@|1|g' \
	      -e 's|@''HAVE_FSYNC''@|1|g' \
	      -e 's|@''HAVE_FTRUNCATE''@|1|g' \
	      -e 's|@''HAVE_GETDOMAINNAME''@|1|g' \
	      -e 's|@''HAVE_GETDTABLESIZE''@|1|g' \
	      -e 's|@''HAVE_GETGROUPS''@|1|g' \
	      -e 's|@''HAVE_GETHOSTNAME''@|1|g' \
	      -e 's|@''HAVE_GETLOGIN''@|1|g' \
	      -e 's|@''HAVE_GETPAGESIZE''@|1|g' \
	      -e 's|@''HAVE_LCHOWN''@|1|g' \
	      -e 's|@''HAVE_LINK''@|1|g' \
	      -e 's|@''HAVE_LINKAT''@|1|g' \
	      -e 's|@''HAVE_PIPE2''@|1|g' \
	      -e 's|@''HAVE_PREAD''@|1|g' \
	      -e 's|@''HAVE_PWRITE''@|1|g' \
	      -e 's|@''HAVE_READLINK''@|1|g' \
	      -e 's|@''HAVE_READLINKAT''@|1|g' \
	      -e 's|@''HAVE_SLEEP''@|1|g' \
	      -e 's|@''HAVE_SYMLINK''@|1|g' \
	      -e 's|@''HAVE_SYMLINKAT''@|1|g' \
	      -e 's|@''HAVE_TTYNAME_R''@|1|g' \
	      -e 's|@''HAVE_UNLINKAT''@|1|g' \
	      -e 's|@''HAVE_USLEEP''@|1|g' \
	      -e 's|@''HAVE_DECL_ENVIRON''@|0|g' \
	      -e 's|@''HAVE_DECL_GETLOGIN_R''@|1|g' \
	      -e 's|@''HAVE_DECL_GETPAGESIZE''@|1|g' \
	      -e 's|@''HAVE_DECL_GETUSERSHELL''@|1|g' \
	      -e 's|@''HAVE_OS_H''@|0|g' \
	      -e 's|@''HAVE_SYS_PARAM_H''@|0|g' \
	      -e 's|@''REPLACE_CHOWN''@|0|g' \
	      -e 's|@''REPLACE_CLOSE''@|0|g' \
	      -e 's|@''REPLACE_DUP''@|0|g' \
	      -e 's|@''REPLACE_DUP2''@|0|g' \
	      -e 's|@''REPLACE_FCHOWNAT''@|0|g' \
	      -e 's|@''REPLACE_GETCWD''@|0|g' \
	      -e 's|@''REPLACE_GETGROUPS''@|0|g' \
	      -e 's|@''REPLACE_GETPAGESIZE''@|0|g' \
	      -e 's|@''REPLACE_LCHOWN''@|0|g' \
	      -e 's|@''REPLACE_LINK''@|0|g' \
	      -e 's|@''REPLACE_LINKAT''@|0|g' \
	      -e 's|@''REPLACE_LSEEK''@|0|g' \
	      -e 's|@''REPLACE_PREAD''@|0|g' \
	      -e 's|@''REPLACE_PWRITE''@|0|g' \
	      -e 's|@''REPLACE_READLINK''@|1|g' \
	      -e 's|@''REPLACE_RMDIR''@|0|g' \
	      -e 's|@''REPLACE_SLEEP''@|0|g' \
	      -e 's|@''REPLACE_SYMLINK''@|0|g' \
	      -e 's|@''REPLACE_TTYNAME_R''@|0|g' \
	      -e 's|@''REPLACE_UNLINK''@|0|g' \
	      -e 's|@''REPLACE_UNLINKAT''@|0|g' \
	      -e 's|@''REPLACE_USLEEP''@|0|g' \
	      -e 's|@''REPLACE_WRITE''@|0|g' \
	      -e 's|@''UNISTD_H_HAVE_WINSOCK2_H''@|0|g' \
	      -e 's|@''UNISTD_H_HAVE_WINSOCK2_H_AND_USE_SOCKETS''@|0|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h'; \
	} > unistd.h-t && \
	mv unistd.h-t unistd.h
rm -f sys/stat.h-t sys/stat.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_SYS_STAT_H''@|<sys/stat.h>|g' \
	      -e 's|@''GNULIB_FCHMODAT''@|0|g' \
	      -e 's|@''GNULIB_FSTATAT''@|0|g' \
	      -e 's|@''GNULIB_FUTIMENS''@|0|g' \
	      -e 's|@''GNULIB_LCHMOD''@|0|g' \
	      -e 's|@''GNULIB_LSTAT''@|1|g' \
	      -e 's|@''GNULIB_MKDIRAT''@|0|g' \
	      -e 's|@''GNULIB_MKFIFO''@|0|g' \
	      -e 's|@''GNULIB_MKFIFOAT''@|0|g' \
	      -e 's|@''GNULIB_MKNOD''@|0|g' \
	      -e 's|@''GNULIB_MKNODAT''@|0|g' \
	      -e 's|@''GNULIB_STAT''@|1|g' \
	      -e 's|@''GNULIB_UTIMENSAT''@|0|g' \
	      -e 's|@''HAVE_FCHMODAT''@|1|g' \
	      -e 's|@''HAVE_FSTATAT''@|1|g' \
	      -e 's|@''HAVE_FUTIMENS''@|1|g' \
	      -e 's|@''HAVE_LCHMOD''@|1|g' \
	      -e 's|@''HAVE_LSTAT''@|1|g' \
	      -e 's|@''HAVE_MKDIRAT''@|1|g' \
	      -e 's|@''HAVE_MKFIFO''@|1|g' \
	      -e 's|@''HAVE_MKFIFOAT''@|1|g' \
	      -e 's|@''HAVE_MKNOD''@|1|g' \
	      -e 's|@''HAVE_MKNODAT''@|1|g' \
	      -e 's|@''HAVE_UTIMENSAT''@|1|g' \
	      -e 's|@''REPLACE_FSTAT''@|0|g' \
	      -e 's|@''REPLACE_FSTATAT''@|0|g' \
	      -e 's|@''REPLACE_FUTIMENS''@|0|g' \
	      -e 's|@''REPLACE_LSTAT''@|1|g' \
	      -e 's|@''REPLACE_MKDIR''@|0|g' \
	      -e 's|@''REPLACE_MKFIFO''@|0|g' \
	      -e 's|@''REPLACE_MKNOD''@|0|g' \
	      -e 's|@''REPLACE_STAT''@|1|g' \
	      -e 's|@''REPLACE_UTIMENSAT''@|0|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./sys_stat.in.h; \
	} > sys/stat.h-t && \
	mv sys/stat.h-t sys/stat.h
rm -f unitypes.h-t unitypes.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./unitypes.in.h; \
	} > unitypes.h-t && \
	mv -f unitypes.h-t unitypes.h
rm -f uniwidth.h-t uniwidth.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./uniwidth.in.h; \
	} > uniwidth.h-t && \
	mv -f uniwidth.h-t uniwidth.h
rm -f wchar.h-t wchar.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_WCHAR_H''@|<wchar.h>|g' \
	      -e 's|@''HAVE_WCHAR_H''@|1|g' \
	      -e 's|@''GNULIB_BTOWC''@|0|g' \
	      -e 's|@''GNULIB_WCTOB''@|0|g' \
	      -e 's|@''GNULIB_MBSINIT''@|1|g' \
	      -e 's|@''GNULIB_MBRTOWC''@|1|g' \
	      -e 's|@''GNULIB_MBRLEN''@|0|g' \
	      -e 's|@''GNULIB_MBSRTOWCS''@|0|g' \
	      -e 's|@''GNULIB_MBSNRTOWCS''@|0|g' \
	      -e 's|@''GNULIB_WCRTOMB''@|0|g' \
	      -e 's|@''GNULIB_WCSRTOMBS''@|0|g' \
	      -e 's|@''GNULIB_WCSNRTOMBS''@|0|g' \
	      -e 's|@''GNULIB_WCWIDTH''@|1|g' \
	      -e 's|@''HAVE_WINT_T''@|1|g' \
	      -e 's|@''HAVE_BTOWC''@|1|g' \
	      -e 's|@''HAVE_MBSINIT''@|1|g' \
	      -e 's|@''HAVE_MBRTOWC''@|1|g' \
	      -e 's|@''HAVE_MBRLEN''@|1|g' \
	      -e 's|@''HAVE_MBSRTOWCS''@|1|g' \
	      -e 's|@''HAVE_MBSNRTOWCS''@|1|g' \
	      -e 's|@''HAVE_WCRTOMB''@|1|g' \
	      -e 's|@''HAVE_WCSRTOMBS''@|1|g' \
	      -e 's|@''HAVE_WCSNRTOMBS''@|1|g' \
	      -e 's|@''HAVE_DECL_WCTOB''@|1|g' \
	      -e 's|@''HAVE_DECL_WCWIDTH''@|1|g' \
	      -e 's|@''REPLACE_MBSTATE_T''@|0|g' \
	      -e 's|@''REPLACE_BTOWC''@|0|g' \
	      -e 's|@''REPLACE_WCTOB''@|0|g' \
	      -e 's|@''REPLACE_MBSINIT''@|0|g' \
	      -e 's|@''REPLACE_MBRTOWC''@|0|g' \
	      -e 's|@''REPLACE_MBRLEN''@|0|g' \
	      -e 's|@''REPLACE_MBSRTOWCS''@|0|g' \
	      -e 's|@''REPLACE_MBSNRTOWCS''@|0|g' \
	      -e 's|@''REPLACE_WCRTOMB''@|0|g' \
	      -e 's|@''REPLACE_WCSRTOMBS''@|0|g' \
	      -e 's|@''REPLACE_WCSNRTOMBS''@|0|g' \
	      -e 's|@''REPLACE_WCWIDTH''@|1|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	    < ./wchar.in.h; \
	} > wchar.h-t && \
	mv wchar.h-t wchar.h
rm -f wctype.h-t wctype.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's/@''HAVE_WCTYPE_H''@/1/g' \
	      -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_WCTYPE_H''@|<wctype.h>|g' \
	      -e 's/@''HAVE_ISWBLANK''@/1/g' \
	      -e 's/@''HAVE_ISWCNTRL''@/1/g' \
	      -e 's/@''HAVE_WINT_T''@/1/g' \
	      -e 's/@''REPLACE_ISWCNTRL''@/0/g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./wctype.in.h; \
	} > wctype.h-t && \
	mv wctype.h-t wctype.h
rm -f iconv.h-t iconv.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */' && \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_ICONV_H''@|<iconv.h>|g' \
	      -e 's|@''ICONV_CONST''@||g' \
	      -e 's|@''REPLACE_ICONV''@|0|g' \
	      -e 's|@''REPLACE_ICONV_OPEN''@|0|g' \
	      -e 's|@''REPLACE_ICONV_UTF''@|0|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./iconv.in.h; \
	} > iconv.h-t && \
	mv iconv.h-t iconv.h
rm -f signal.h-t signal.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */' && \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_SIGNAL_H''@|<signal.h>|g' \
	      -e 's|@''GNULIB_SIGNAL_H_SIGPIPE''@|1|g' \
	      -e 's|@''GNULIB_SIGPROCMASK''@|1|g' \
	      -e 's|@''GNULIB_SIGACTION''@|0|g' \
	      -e 's|@''HAVE_POSIX_SIGNALBLOCKING''@|1|g' \
	      -e 's|@''HAVE_SIGSET_T''@|1|g' \
	      -e 's|@''HAVE_SIGINFO_T''@|1|g' \
	      -e 's|@''HAVE_SIGACTION''@|1|g' \
	      -e 's|@''HAVE_STRUCT_SIGACTION_SA_SIGACTION''@|1|g' \
	      -e 's|@''HAVE_TYPE_VOLATILE_SIG_ATOMIC_T''@|1|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./signal.in.h; \
	} > signal.h-t && \
	mv signal.h-t signal.h
make  all-recursive
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o areadlink.o areadlink.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o basename.o basename.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o c-ctype.o c-ctype.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o c-strcasecmp.o c-strcasecmp.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o c-strncasecmp.o c-strncasecmp.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o closeout.o closeout.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o fwriteerror.o fwriteerror.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o localcharset.o localcharset.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o malloca.o malloca.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o mbchar.o mbchar.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o mbslen.o mbslen.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o mbsstr.o mbsstr.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o progname.o progname.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o propername.o propername.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o striconv.o striconv.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o strnlen1.o strnlen1.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o trim.o trim.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o xmalloc.o xmalloc.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o xstrdup.o xstrdup.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o xreadlink.o xreadlink.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o xstriconv.o xstriconv.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o canonicalize-lgpl.o canonicalize-lgpl.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o error.o error.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o getopt.o getopt.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o getopt1.o getopt1.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o lstat.o lstat.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o readlink.o readlink.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o setenv.o setenv.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o stat.o stat.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o wcwidth.o wcwidth.c
rm -f t-charset.alias charset.alias && \
	/bin/sh ./config.charset 'x86_64-apple-darwin11.4.2' > t-charset.alias && \
	mv t-charset.alias charset.alias
rm -f t-ref-add.sed ref-add.sed && \
	sed -e '/^#/d' -e 's/@''PACKAGE''@/gettext-runtime/g' ref-add.sin > t-ref-add.sed && \
	mv t-ref-add.sed ref-add.sed
rm -f t-ref-del.sed ref-del.sed && \
	sed -e '/^#/d' -e 's/@''PACKAGE''@/gettext-runtime/g' ref-del.sin > t-ref-del.sed && \
	mv t-ref-del.sed ref-del.sed
\
	/usr/bin/cc -DHAVE_CONFIG_H -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o uniwidth/width.o uniwidth/width.c
rm -f libgrt.a
ar cru libgrt.a areadlink.o basename.o c-ctype.o c-strcasecmp.o c-strncasecmp.o closeout.o fwriteerror.o localcharset.o malloca.o mbchar.o mbslen.o mbsstr.o progname.o propername.o striconv.o strnlen1.o trim.o uniwidth/width.o xmalloc.o xstrdup.o xreadlink.o xstriconv.o canonicalize-lgpl.o error.o getopt.o getopt1.o lstat.o readlink.o setenv.o stat.o wcwidth.o
ranlib libgrt.a
Making all in libasprintf
rm -f alloca.h-t alloca.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./alloca.in.h; \
	} > alloca.h-t && \
	mv -f alloca.h-t alloca.h
make  all-am
cp ./autosprintf.h.in autosprintf.h
\
	/bin/sh ./libtool  --tag=CC   --mode=compile /usr/bin/cc -DIN_LIBASPRINTF -DHAVE_CONFIG_H -I.     -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o dummy.lo dummy.c
\
	/bin/sh ./libtool  --tag=CC   --mode=compile /usr/bin/cc -DIN_LIBASPRINTF -DHAVE_CONFIG_H -I.     -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o lib-asprintf.lo lib-asprintf.c
libtool: compile:  /usr/bin/cc -DIN_LIBASPRINTF -DHAVE_CONFIG_H -I. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c lib-asprintf.c  -fno-common -DPIC -o .libs/lib-asprintf.o
libtool: compile:  /usr/bin/cc -DIN_LIBASPRINTF -DHAVE_CONFIG_H -I. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c dummy.c  -fno-common -DPIC -o .libs/dummy.o
libtool: compile:  /usr/bin/cc -DIN_LIBASPRINTF -DHAVE_CONFIG_H -I. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c lib-asprintf.c -o lib-asprintf.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -DIN_LIBASPRINTF -DHAVE_CONFIG_H -I. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c dummy.c -o dummy.o >/dev/null 2>&1
\
	/bin/sh ./libtool  --tag=CXX   --mode=compile /usr/bin/c++ -DIN_LIBASPRINTF -DHAVE_CONFIG_H -I.     -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o autosprintf.lo autosprintf.cc
/bin/sh ./libtool  --tag=CC   --mode=link /usr/bin/cc  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3   -o libgnu.la  dummy.lo   
libtool: compile:  /usr/bin/c++ -DIN_LIBASPRINTF -DHAVE_CONFIG_H -I. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c autosprintf.cc  -fno-common -DPIC -o .libs/autosprintf.o
libtool: link: ar cru .libs/libgnu.a .libs/dummy.o 
/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/ranlib: file: .libs/libgnu.a(dummy.o) has no symbols
libtool: link: ranlib .libs/libgnu.a
ranlib: file: .libs/libgnu.a(dummy.o) has no symbols
ranlib: warning for library: .libs/libgnu.a the table of contents is empty (no object file members in the library define global symbols)
libtool: link: ( cd ".libs" && rm -f "libgnu.la" && ln -s "../libgnu.la" "libgnu.la" )
libtool: compile:  /usr/bin/c++ -DIN_LIBASPRINTF -DHAVE_CONFIG_H -I. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c autosprintf.cc -o autosprintf.o >/dev/null 2>&1
/bin/sh ./libtool  --tag=CXX   --mode=link /usr/bin/c++  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3   -o libasprintf.la -rpath /usr/local/Cellar/gettext/0.18.1.1/lib  lib-asprintf.lo autosprintf.lo   || \
	/bin/sh ./libtool  --tag=CC   --mode=link /usr/bin/cc  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3   -o libasprintf.la -rpath /usr/local/Cellar/gettext/0.18.1.1/lib  lib-asprintf.lo autosprintf.lo  
libtool: link: /usr/bin/c++ -dynamiclib -Wl,-undefined -Wl,dynamic_lookup -o .libs/libasprintf.0.dylib  .libs/lib-asprintf.o .libs/autosprintf.o    -march=core2 -msse4.1   -install_name  /usr/local/Cellar/gettext/0.18.1.1/lib/libasprintf.0.dylib -compatibility_version 1 -current_version 1.0 -Wl,-single_module
libtool: link: dsymutil .libs/libasprintf.0.dylib || :
warning: no debug symbols in executable (-arch x86_64)
libtool: link: (cd ".libs" && rm -f "libasprintf.dylib" && ln -s "libasprintf.0.dylib" "libasprintf.dylib")
libtool: link: ar cru .libs/libasprintf.a  lib-asprintf.o autosprintf.o
/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/ranlib: file: .libs/libasprintf.a(lib-asprintf.o) has no symbols
libtool: link: ranlib .libs/libasprintf.a
ranlib: file: .libs/libasprintf.a(lib-asprintf.o) has no symbols
libtool: link: ( cd ".libs" && rm -f "libasprintf.la" && ln -s "../libasprintf.la" "libasprintf.la" )
Making all in src
\
	/usr/bin/cc -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DHAVE_CONFIG_H -I. -I..  -I. -I. -I.. -I../intl -I./../intl -I../gnulib-lib -I./../gnulib-lib  -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/bin\" -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o gettext-gettext.o `test -f 'gettext.c' || echo './'`gettext.c
\
	/usr/bin/cc -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DHAVE_CONFIG_H -I. -I..  -I. -I. -I.. -I../intl -I./../intl -I../gnulib-lib -I./../gnulib-lib  -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/bin\" -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o ngettext-ngettext.o `test -f 'ngettext.c' || echo './'`ngettext.c
\
	/usr/bin/cc -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DHAVE_CONFIG_H -I. -I..  -I. -I. -I.. -I../intl -I./../intl -I../gnulib-lib -I./../gnulib-lib  -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/bin\" -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o envsubst-envsubst.o `test -f 'envsubst.c' || echo './'`envsubst.c
/bin/sh ../libtool  --tag=CC   --mode=link /usr/bin/cc -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/bin\" -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3   -o gettext gettext-gettext.o ../gnulib-lib/libgrt.a ../intl/libintl.la -liconv  -Wl,-framework -Wl,CoreFoundation -liconv  
/bin/sh ../libtool  --tag=CC   --mode=link /usr/bin/cc -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/bin\" -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3   -o ngettext ngettext-ngettext.o ../gnulib-lib/libgrt.a ../intl/libintl.la -liconv  -Wl,-framework -Wl,CoreFoundation -liconv  
libtool: link: /usr/bin/cc -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/bin\" -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -o .libs/gettext gettext-gettext.o -Wl,-framework -Wl,CoreFoundation  ../gnulib-lib/libgrt.a ../intl/.libs/libintl.dylib -lc -liconv
/bin/sh ../libtool  --tag=CC   --mode=link /usr/bin/cc -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/bin\" -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3   -o envsubst envsubst-envsubst.o ../gnulib-lib/libgrt.a ../intl/libintl.la -liconv  -Wl,-framework -Wl,CoreFoundation -liconv  
libtool: link: /usr/bin/cc -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/bin\" -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -o .libs/ngettext ngettext-ngettext.o -Wl,-framework -Wl,CoreFoundation  ../gnulib-lib/libgrt.a ../intl/.libs/libintl.dylib -lc -liconv
libtool: link: /usr/bin/cc -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/bin\" -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -o .libs/envsubst envsubst-envsubst.o -Wl,-framework -Wl,CoreFoundation  ../gnulib-lib/libgrt.a ../intl/.libs/libintl.dylib -lc -liconv
Making all in po
Making all in man
sed -e 's|@''localedir''@|/usr/local/Cellar/gettext/0.18.1.1/share/locale|g' < `if test -f gettext.1.in; then echo .; else echo .; fi`/gettext.1.in > t-gettext.1
sed -e 's|@''localedir''@|/usr/local/Cellar/gettext/0.18.1.1/share/locale|g' < `if test -f ngettext.1.in; then echo .; else echo .; fi`/ngettext.1.in > t-ngettext.1
mv t-ngettext.1 ngettext.1
mv t-gettext.1 gettext.1
sed -e 's|@''localedir''@|/usr/local/Cellar/gettext/0.18.1.1/share/locale|g' < `if test -f gettext.1.html.in; then echo .; else echo .; fi`/gettext.1.html.in > t-gettext.1.html
sed -e 's|@''localedir''@|/usr/local/Cellar/gettext/0.18.1.1/share/locale|g' < `if test -f ngettext.1.html.in; then echo .; else echo .; fi`/ngettext.1.html.in > t-ngettext.1.html
mv t-gettext.1.html gettext.1.html
mv t-ngettext.1.html ngettext.1.html
Making all in m4
make[3]: Nothing to be done for `all'.
Making all in tests
\
	/usr/bin/cc -DHAVE_CONFIG_H -I. -I..  -I.. -I./../intl   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c test-lock.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -I. -I..  -I.. -I./../intl   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o lock.o `test -f '../intl/lock.c' || echo './'`../intl/lock.c
\
	/usr/bin/cc -DHAVE_CONFIG_H -I. -I..  -I.. -I./../intl   -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o threadlib.o `test -f '../intl/threadlib.c' || echo './'`../intl/threadlib.c
/bin/sh ../libtool  --tag=CC   --mode=link /usr/bin/cc  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3   -o test-lock test-lock.o lock.o threadlib.o -lpthread  
libtool: link: /usr/bin/cc -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -o test-lock test-lock.o lock.o threadlib.o  -lpthread
make[3]: Nothing to be done for `all-am'.
Making all in gettext-tools
make  all-recursive
Making all in doc
make[3]: Nothing to be done for `all'.
Making all in intl
sed -e '/IN_LIBGLOCALE/d' \
	    -e 's,@''HAVE_POSIX_PRINTF''@,1,g' \
	    -e 's,@''HAVE_ASPRINTF''@,1,g' \
	    -e 's,@''HAVE_NEWLOCALE''@,1,g' \
	    -e 's,@''HAVE_SNPRINTF''@,1,g' \
	    -e 's,@''HAVE_WPRINTF''@,0,g' \
	  < ../../gettext-runtime/intl/libgnuintl.h.in \
	| if test 'no' = yes; then \
	    sed -e 's/extern \([^()]*\);/extern __declspec (dllimport) \1;/'; \
	  else \
	    cat; \
	  fi \
	| sed -e 's/extern \([^"]\)/extern LIBINTL_DLL_EXPORTED \1/' \
	      -e "/#define _LIBINTL_H/r ../../gettext-runtime/intl/export.h" \
	| sed -e 's,@''HAVE_VISIBILITY''@,1,g' \
	  > libgnuintl.h
sed -e '/IN_LIBGLOCALE/d' \
	    -e 's,@''HAVE_POSIX_PRINTF''@,1,g' \
	    -e 's,@''HAVE_ASPRINTF''@,1,g' \
	    -e 's,@''HAVE_NEWLOCALE''@,1,g' \
	    -e 's,@''HAVE_SNPRINTF''@,1,g' \
	    -e 's,@''HAVE_WPRINTF''@,0,g' \
	  < ../../gettext-runtime/intl/libgnuintl.h.in > libintl.h
/bin/sh ../../gettext-runtime/intl/config.charset 'x86_64-apple-darwin11.4.2' > t-charset.alias
sed -e '/^#/d' -e 's/@''PACKAGE''@/gettext-tools/g' ../../gettext-runtime/intl/ref-add.sin > t-ref-add.sed
mv t-ref-add.sed ref-add.sed
mv t-charset.alias charset.alias
sed -e '/^#/d' -e 's/@''PACKAGE''@/gettext-tools/g' ../../gettext-runtime/intl/ref-del.sin > t-ref-del.sed
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/bindtextdom.c
mv t-ref-del.sed ref-del.sed
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/dcgettext.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/dcgettext.c  -fno-common -DPIC -o .libs/dcgettext.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/bindtextdom.c  -fno-common -DPIC -o .libs/bindtextdom.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/dcgettext.c -o dcgettext.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/dgettext.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/bindtextdom.c -o bindtextdom.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/dgettext.c  -fno-common -DPIC -o .libs/dgettext.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/gettext.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/dgettext.c -o dgettext.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/gettext.c  -fno-common -DPIC -o .libs/gettext.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/finddomain.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/gettext.c -o gettext.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/finddomain.c  -fno-common -DPIC -o .libs/finddomain.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/hash-string.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/finddomain.c -o finddomain.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/hash-string.c  -fno-common -DPIC -o .libs/hash-string.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/hash-string.c -o hash-string.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/loadmsgcat.c
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/localealias.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/loadmsgcat.c  -fno-common -DPIC -o .libs/loadmsgcat.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/localealias.c  -fno-common -DPIC -o .libs/localealias.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/localealias.c -o localealias.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/textdomain.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/loadmsgcat.c -o loadmsgcat.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/textdomain.c  -fno-common -DPIC -o .libs/textdomain.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/textdomain.c -o textdomain.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/l10nflist.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/l10nflist.c  -fno-common -DPIC -o .libs/l10nflist.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/l10nflist.c -o l10nflist.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/explodename.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/explodename.c  -fno-common -DPIC -o .libs/explodename.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/dcigettext.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/dcigettext.c  -fno-common -DPIC -o .libs/dcigettext.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/explodename.c -o explodename.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/dcngettext.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/dcngettext.c  -fno-common -DPIC -o .libs/dcngettext.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/dcngettext.c -o dcngettext.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/dcigettext.c -o dcigettext.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/dngettext.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/dngettext.c  -fno-common -DPIC -o .libs/dngettext.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/dngettext.c -o dngettext.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/ngettext.c
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/plural.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/ngettext.c  -fno-common -DPIC -o .libs/ngettext.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/plural.c  -fno-common -DPIC -o .libs/plural.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/ngettext.c -o ngettext.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/plural-exp.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/plural-exp.c  -fno-common -DPIC -o .libs/plural-exp.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/plural.c -o plural.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/plural-exp.c -o plural-exp.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/localcharset.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/localcharset.c  -fno-common -DPIC -o .libs/localcharset.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/threadlib.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/localcharset.c -o localcharset.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/threadlib.c  -fno-common -DPIC -o .libs/threadlib.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/lock.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/threadlib.c -o threadlib.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/lock.c  -fno-common -DPIC -o .libs/lock.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/relocatable.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/lock.c -o lock.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/relocatable.c  -fno-common -DPIC -o .libs/relocatable.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/langprefs.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/relocatable.c -o relocatable.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/langprefs.c  -fno-common -DPIC -o .libs/langprefs.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/localename.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/langprefs.c -o langprefs.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/localename.c  -fno-common -DPIC -o .libs/localename.o
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/log.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/localename.c -o localename.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/log.c  -fno-common -DPIC -o .libs/log.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/log.c -o log.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/printf.c
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/setlocale.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/printf.c  -fno-common -DPIC -o .libs/printf.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/setlocale.c  -fno-common -DPIC -o .libs/setlocale.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/printf.c -o printf.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/version.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/setlocale.c -o setlocale.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/version.c  -fno-common -DPIC -o .libs/version.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/version.c -o version.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/osdep.c
/bin/sh ../libtool  --tag=CC --mode=compile /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I..  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden  ../../gettext-runtime/intl/intl-compat.c
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/intl-compat.c  -fno-common -DPIC -o .libs/intl-compat.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/osdep.c  -fno-common -DPIC -o .libs/osdep.o
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/osdep.c -o osdep.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -c -DLOCALEDIR=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLOCALE_ALIAS_PATH=\"/usr/local/Cellar/gettext/0.18.1.1/share/locale\" -DLIBDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DBUILDING_LIBINTL -DBUILDING_DLL -DIN_LIBINTL -DENABLE_RELOCATABLE=1 -DIN_LIBRARY -DINSTALLDIR=\"/usr/local/Cellar/gettext/0.18.1.1/lib\" -DNO_XMALLOC -Dset_relocation_prefix=libintl_set_relocation_prefix -Drelocate=libintl_relocate -DDEPENDS_ON_LIBICONV=1 -DHAVE_CONFIG_H -I. -I../../gettext-runtime/intl -I.. -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden ../../gettext-runtime/intl/intl-compat.c -o intl-compat.o >/dev/null 2>&1
/bin/sh ../libtool  --tag=CC --mode=link \
	  /usr/bin/cc -std=gnu99  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -fvisibility=hidden   -o libintl.la \
	  bindtextdom.lo dcgettext.lo dgettext.lo gettext.lo finddomain.lo hash-string.lo loadmsgcat.lo localealias.lo textdomain.lo l10nflist.lo explodename.lo dcigettext.lo dcngettext.lo dngettext.lo ngettext.lo plural.lo plural-exp.lo localcharset.lo threadlib.lo lock.lo relocatable.lo langprefs.lo localename.lo log.lo printf.lo setlocale.lo version.lo osdep.lo intl-compat.lo -liconv -Wl,-framework -Wl,CoreFoundation   -lc \
	   \
	  -version-info 9:1:1 \
	  -rpath /usr/local/Cellar/gettext/0.18.1.1/lib \
	  -no-undefined
libtool: link: /usr/bin/cc -std=gnu99 -dynamiclib  -o .libs/libintl.8.dylib  .libs/bindtextdom.o .libs/dcgettext.o .libs/dgettext.o .libs/gettext.o .libs/finddomain.o .libs/hash-string.o .libs/loadmsgcat.o .libs/localealias.o .libs/textdomain.o .libs/l10nflist.o .libs/explodename.o .libs/dcigettext.o .libs/dcngettext.o .libs/dngettext.o .libs/ngettext.o .libs/plural.o .libs/plural-exp.o .libs/localcharset.o .libs/threadlib.o .libs/lock.o .libs/relocatable.o .libs/langprefs.o .libs/localename.o .libs/log.o .libs/printf.o .libs/setlocale.o .libs/version.o .libs/osdep.o .libs/intl-compat.o   -liconv -lc  -march=core2 -msse4.1 -Wl,-framework -Wl,CoreFoundation   -install_name  /usr/local/Cellar/gettext/0.18.1.1/lib/libintl.8.dylib -compatibility_version 10 -current_version 10.1 -Wl,-single_module
libtool: link: dsymutil .libs/libintl.8.dylib || :
warning: no debug symbols in executable (-arch x86_64)
libtool: link: (cd ".libs" && rm -f "libintl.dylib" && ln -s "libintl.8.dylib" "libintl.dylib")
libtool: link: ar cru .libs/libintl.a  bindtextdom.o dcgettext.o dgettext.o gettext.o finddomain.o hash-string.o loadmsgcat.o localealias.o textdomain.o l10nflist.o explodename.o dcigettext.o dcngettext.o dngettext.o ngettext.o plural.o plural-exp.o localcharset.o threadlib.o lock.o relocatable.o langprefs.o localename.o log.o printf.o setlocale.o version.o osdep.o intl-compat.o
/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/ranlib: file: .libs/libintl.a(threadlib.o) has no symbols
/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/ranlib: file: .libs/libintl.a(printf.o) has no symbols
/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/ranlib: file: .libs/libintl.a(osdep.o) has no symbols
libtool: link: ranlib .libs/libintl.a
ranlib: file: .libs/libintl.a(threadlib.o) has no symbols
ranlib: file: .libs/libintl.a(printf.o) has no symbols
ranlib: file: .libs/libintl.a(osdep.o) has no symbols
libtool: link: ( cd ".libs" && rm -f "libintl.la" && ln -s "../libintl.la" "libintl.la" )
Making all in gnulib-lib
rm -f alloca.h-t alloca.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./alloca.in.h; \
	} > alloca.h-t && \
	mv -f alloca.h-t alloca.h
rm -f arg-nonnull.h-t arg-nonnull.h && \
	sed -n -e '/GL_ARG_NONNULL/,$p' \
	  < ../../build-aux/arg-nonnull.h \
	  > arg-nonnull.h-t && \
	mv arg-nonnull.h-t arg-nonnull.h
rm -f byteswap.h-t byteswap.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./byteswap.in.h; \
	} > byteswap.h-t && \
	mv -f byteswap.h-t byteswap.h
rm -f c++defs.h-t c++defs.h && \
	sed -n -e '/_GL_CXXDEFS/,$p' \
	  < ../../build-aux/c++defs.h \
	  > c++defs.h-t && \
	mv c++defs.h-t c++defs.h
rm -f configmake.h-t && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  echo '#define PREFIX "/usr/local/Cellar/gettext/0.18.1.1"'; \
	  echo '#define EXEC_PREFIX "/usr/local/Cellar/gettext/0.18.1.1"'; \
	  echo '#define BINDIR "/usr/local/Cellar/gettext/0.18.1.1/bin"'; \
	  echo '#define SBINDIR "/usr/local/Cellar/gettext/0.18.1.1/sbin"'; \
	  echo '#define LIBEXECDIR "/usr/local/Cellar/gettext/0.18.1.1/libexec"'; \
	  echo '#define DATAROOTDIR "/usr/local/Cellar/gettext/0.18.1.1/share"'; \
	  echo '#define DATADIR "/usr/local/Cellar/gettext/0.18.1.1/share"'; \
	  echo '#define SYSCONFDIR "/usr/local/Cellar/gettext/0.18.1.1/etc"'; \
	  echo '#define SHAREDSTATEDIR "/usr/local/Cellar/gettext/0.18.1.1/com"'; \
	  echo '#define LOCALSTATEDIR "/usr/local/Cellar/gettext/0.18.1.1/var"'; \
	  echo '#define INCLUDEDIR "/usr/local/Cellar/gettext/0.18.1.1/include"'; \
	  echo '#define OLDINCLUDEDIR "/usr/include"'; \
	  echo '#define DOCDIR "/usr/local/Cellar/gettext/0.18.1.1/share/doc/gettext"'; \
	  echo '#define INFODIR "/usr/local/Cellar/gettext/0.18.1.1/share/info"'; \
	  echo '#define HTMLDIR "/usr/local/Cellar/gettext/0.18.1.1/share/doc/gettext"'; \
	  echo '#define DVIDIR "/usr/local/Cellar/gettext/0.18.1.1/share/doc/gettext"'; \
	  echo '#define PDFDIR "/usr/local/Cellar/gettext/0.18.1.1/share/doc/gettext"'; \
	  echo '#define PSDIR "/usr/local/Cellar/gettext/0.18.1.1/share/doc/gettext"'; \
	  echo '#define LIBDIR "/usr/local/Cellar/gettext/0.18.1.1/lib"'; \
	  echo '#define LISPDIR "/usr/local/Cellar/gettext/0.18.1.1/share/emacs/site-lisp"'; \
	  echo '#define LOCALEDIR "/usr/local/Cellar/gettext/0.18.1.1/share/locale"'; \
	  echo '#define MANDIR "/usr/local/Cellar/gettext/0.18.1.1/share/man"'; \
	  echo '#define MANEXT ""'; \
	  echo '#define PKGDATADIR "/usr/local/Cellar/gettext/0.18.1.1/share/gettext"'; \
	  echo '#define PKGINCLUDEDIR "/usr/local/Cellar/gettext/0.18.1.1/include/gettext-tools"'; \
	  echo '#define PKGLIBDIR "/usr/local/Cellar/gettext/0.18.1.1/lib/gettext-tools"'; \
	  echo '#define PKGLIBEXECDIR "/usr/local/Cellar/gettext/0.18.1.1/libexec/gettext-tools"'; \
	} | sed '/""/d' > configmake.h-t && \
	if test -f configmake.h && cmp configmake.h-t configmake.h > /dev/null; then \
	  rm -f configmake.h-t; \
	else \
	  rm -f configmake.h; mv configmake.h-t configmake.h; \
	fi
rm -f warn-on-use.h-t warn-on-use.h && \
	sed -n -e '/^.ifndef/,$p' \
	  < ../../build-aux/warn-on-use.h \
	  > warn-on-use.h-t && \
	mv warn-on-use.h-t warn-on-use.h
rm -f getopt.h-t getopt.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's|@''HAVE_GETOPT_H''@|1|g' \
	      -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_GETOPT_H''@|<getopt.h>|g' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      < ./getopt.in.h; \
	} > getopt.h-t && \
	mv -f getopt.h-t getopt.h
rm -f iconv.h-t iconv.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */' && \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_ICONV_H''@|<iconv.h>|g' \
	      -e 's|@''ICONV_CONST''@||g' \
	      -e 's|@''REPLACE_ICONV''@|0|g' \
	      -e 's|@''REPLACE_ICONV_OPEN''@|0|g' \
	      -e 's|@''REPLACE_ICONV_UTF''@|0|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./iconv.in.h; \
	} > iconv.h-t && \
	mv iconv.h-t iconv.h
{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./glib.in.h; \
	} > glib.h-t
{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./glibconfig.in.h; \
	} > glibconfig.h-t
mv -f glibconfig.h-t glibconfig.h
mv -f glib.h-t glib.h
test -d glib || ../../build-aux/install-sh -c -d glib
test -d glib || ../../build-aux/install-sh -c -d glib
{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./glib/glist.in.h; \
	} > glib/glist.h-t
{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./glib/ghash.in.h; \
	} > glib/ghash.h-t
mv -f glib/ghash.h-t glib/ghash.h
mv -f glib/glist.h-t glib/glist.h
test -d glib || ../../build-aux/install-sh -c -d glib
test -d glib || ../../build-aux/install-sh -c -d glib
{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./glib/gprimes.in.h; \
	} > glib/gprimes.h-t
{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./glib/gstrfuncs.in.h; \
	} > glib/gstrfuncs.h-t
mv -f glib/gprimes.h-t glib/gprimes.h
mv -f glib/gstrfuncs.h-t glib/gstrfuncs.h
test -d glib || ../../build-aux/install-sh -c -d glib
test -d glib || ../../build-aux/install-sh -c -d glib
{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./glib/gstring.in.h; \
	} > glib/gstring.h-t
{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./glib/gtypes.in.h; \
	} > glib/gtypes.h-t
mv -f glib/gstring.h-t glib/gstring.h
mv -f glib/gtypes.h-t glib/gtypes.h
rm -f locale.h-t locale.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */' && \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_LOCALE_H''@|<locale.h>|g' \
	      -e 's|@''GNULIB_DUPLOCALE''@|0|g' \
	      -e 's|@''HAVE_DUPLOCALE''@|1|g' \
	      -e 's|@''HAVE_XLOCALE_H''@|1|g' \
	      -e 's|@''REPLACE_DUPLOCALE''@|0|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./locale.in.h; \
	} > locale.h-t && \
	mv locale.h-t locale.h
rm -f signal.h-t signal.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */' && \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_SIGNAL_H''@|<signal.h>|g' \
	      -e 's|@''GNULIB_SIGNAL_H_SIGPIPE''@|1|g' \
	      -e 's|@''GNULIB_SIGPROCMASK''@|1|g' \
	      -e 's|@''GNULIB_SIGACTION''@|1|g' \
	      -e 's|@''HAVE_POSIX_SIGNALBLOCKING''@|1|g' \
	      -e 's|@''HAVE_SIGSET_T''@|1|g' \
	      -e 's|@''HAVE_SIGINFO_T''@|1|g' \
	      -e 's|@''HAVE_SIGACTION''@|1|g' \
	      -e 's|@''HAVE_STRUCT_SIGACTION_SA_SIGACTION''@|1|g' \
	      -e 's|@''HAVE_TYPE_VOLATILE_SIG_ATOMIC_T''@|1|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./signal.in.h; \
	} > signal.h-t && \
	mv signal.h-t signal.h
rm -f spawn.h-t spawn.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's|@''HAVE_SPAWN_H''@|1|g' \
	      -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_SPAWN_H''@|<spawn.h>|g' \
	      -e 's|@''GNULIB_POSIX_SPAWN''@|0|g' \
	      -e 's|@''GNULIB_POSIX_SPAWNP''@|1|g' \
	      -e 's|@''GNULIB_POSIX_SPAWN_FILE_ACTIONS_INIT''@|1|g' \
	      -e 's|@''GNULIB_POSIX_SPAWN_FILE_ACTIONS_ADDCLOSE''@|1|g' \
	      -e 's|@''GNULIB_POSIX_SPAWN_FILE_ACTIONS_ADDDUP2''@|1|g' \
	      -e 's|@''GNULIB_POSIX_SPAWN_FILE_ACTIONS_ADDOPEN''@|1|g' \
	      -e 's|@''GNULIB_POSIX_SPAWN_FILE_ACTIONS_DESTROY''@|1|g' \
	      -e 's|@''GNULIB_POSIX_SPAWNATTR_INIT''@|1|g' \
	      -e 's|@''GNULIB_POSIX_SPAWNATTR_GETFLAGS''@|0|g' \
	      -e 's|@''GNULIB_POSIX_SPAWNATTR_SETFLAGS''@|1|g' \
	      -e 's|@''GNULIB_POSIX_SPAWNATTR_GETPGROUP''@|0|g' \
	      -e 's|@''GNULIB_POSIX_SPAWNATTR_SETPGROUP''@|0|g' \
	      -e 's|@''GNULIB_POSIX_SPAWNATTR_GETSCHEDPARAM''@|0|g' \
	      -e 's|@''GNULIB_POSIX_SPAWNATTR_SETSCHEDPARAM''@|0|g' \
	      -e 's|@''GNULIB_POSIX_SPAWNATTR_GETSCHEDPOLICY''@|0|g' \
	      -e 's|@''GNULIB_POSIX_SPAWNATTR_SETSCHEDPOLICY''@|0|g' \
	      -e 's|@''GNULIB_POSIX_SPAWNATTR_GETSIGDEFAULT''@|0|g' \
	      -e 's|@''GNULIB_POSIX_SPAWNATTR_SETSIGDEFAULT''@|0|g' \
	      -e 's|@''GNULIB_POSIX_SPAWNATTR_GETSIGMASK''@|0|g' \
	      -e 's|@''GNULIB_POSIX_SPAWNATTR_SETSIGMASK''@|1|g' \
	      -e 's|@''GNULIB_POSIX_SPAWNATTR_DESTROY''@|1|g' \
	      -e 's|@''HAVE_POSIX_SPAWN''@|1|g' \
	      -e 's|@''HAVE_POSIX_SPAWNATTR_T''@|1|g' \
	      -e 's|@''HAVE_POSIX_SPAWN_FILE_ACTIONS_T''@|1|g' \
	      -e 's|@''REPLACE_POSIX_SPAWN''@|0|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./spawn.in.h; \
	} > spawn.h-t && \
	mv spawn.h-t spawn.h
rm -f stdbool.h-t stdbool.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's/@''HAVE__BOOL''@/1/g' < ./stdbool.in.h; \
	} > stdbool.h-t && \
	mv stdbool.h-t stdbool.h
rm -f stdint.h-t stdint.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's/@''HAVE_STDINT_H''@/1/g' \
	      -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_STDINT_H''@|<stdint.h>|g' \
	      -e 's/@''HAVE_SYS_TYPES_H''@/1/g' \
	      -e 's/@''HAVE_INTTYPES_H''@/1/g' \
	      -e 's/@''HAVE_SYS_INTTYPES_H''@/0/g' \
	      -e 's/@''HAVE_SYS_BITYPES_H''@/0/g' \
	      -e 's/@''HAVE_LONG_LONG_INT''@/1/g' \
	      -e 's/@''HAVE_UNSIGNED_LONG_LONG_INT''@/1/g' \
	      -e 's/@''APPLE_UNIVERSAL_BUILD''@/0/g' \
	      -e 's/@''BITSIZEOF_PTRDIFF_T''@/64/g' \
	      -e 's/@''PTRDIFF_T_SUFFIX''@/l/g' \
	      -e 's/@''BITSIZEOF_SIG_ATOMIC_T''@/32/g' \
	      -e 's/@''HAVE_SIGNED_SIG_ATOMIC_T''@/1/g' \
	      -e 's/@''SIG_ATOMIC_T_SUFFIX''@//g' \
	      -e 's/@''BITSIZEOF_SIZE_T''@/64/g' \
	      -e 's/@''SIZE_T_SUFFIX''@/ul/g' \
	      -e 's/@''BITSIZEOF_WCHAR_T''@/32/g' \
	      -e 's/@''HAVE_SIGNED_WCHAR_T''@/1/g' \
	      -e 's/@''WCHAR_T_SUFFIX''@//g' \
	      -e 's/@''BITSIZEOF_WINT_T''@/32/g' \
	      -e 's/@''HAVE_SIGNED_WINT_T''@/1/g' \
	      -e 's/@''WINT_T_SUFFIX''@//g' \
	      < ./stdint.in.h; \
	} > stdint.h-t && \
	mv stdint.h-t stdint.h
rm -f stdio.h-t stdio.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */' && \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_STDIO_H''@|<stdio.h>|g' \
	      -e 's|@''GNULIB_DPRINTF''@|0|g' \
	      -e 's|@''GNULIB_FCLOSE''@|0|g' \
	      -e 's|@''GNULIB_FFLUSH''@|0|g' \
	      -e 's|@''GNULIB_FOPEN''@|1|g' \
	      -e 's|@''GNULIB_FPRINTF''@|1|g' \
	      -e 's|@''GNULIB_FPRINTF_POSIX''@|0|g' \
	      -e 's|@''GNULIB_FPURGE''@|0|g' \
	      -e 's|@''GNULIB_FPUTC''@|1|g' \
	      -e 's|@''GNULIB_FPUTS''@|1|g' \
	      -e 's|@''GNULIB_FREOPEN''@|0|g' \
	      -e 's|@''GNULIB_FSEEK''@|0|g' \
	      -e 's|@''GNULIB_FSEEKO''@|0|g' \
	      -e 's|@''GNULIB_FTELL''@|0|g' \
	      -e 's|@''GNULIB_FTELLO''@|0|g' \
	      -e 's|@''GNULIB_FWRITE''@|1|g' \
	      -e 's|@''GNULIB_GETDELIM''@|1|g' \
	      -e 's|@''GNULIB_GETLINE''@|1|g' \
	      -e 's|@''GNULIB_OBSTACK_PRINTF''@|0|g' \
	      -e 's|@''GNULIB_OBSTACK_PRINTF_POSIX''@|0|g' \
	      -e 's|@''GNULIB_PERROR''@|0|g' \
	      -e 's|@''GNULIB_POPEN''@|0|g' \
	      -e 's|@''GNULIB_PRINTF''@|1|g' \
	      -e 's|@''GNULIB_PRINTF_POSIX''@|0|g' \
	      -e 's|@''GNULIB_PUTC''@|1|g' \
	      -e 's|@''GNULIB_PUTCHAR''@|1|g' \
	      -e 's|@''GNULIB_PUTS''@|1|g' \
	      -e 's|@''GNULIB_REMOVE''@|0|g' \
	      -e 's|@''GNULIB_RENAME''@|0|g' \
	      -e 's|@''GNULIB_RENAMEAT''@|0|g' \
	      -e 's|@''GNULIB_SNPRINTF''@|1|g' \
	      -e 's|@''GNULIB_SPRINTF_POSIX''@|0|g' \
	      -e 's|@''GNULIB_STDIO_H_SIGPIPE''@|1|g' \
	      -e 's|@''GNULIB_TMPFILE''@|0|g' \
	      -e 's|@''GNULIB_VASPRINTF''@|1|g' \
	      -e 's|@''GNULIB_VDPRINTF''@|0|g' \
	      -e 's|@''GNULIB_VFPRINTF''@|1|g' \
	      -e 's|@''GNULIB_VFPRINTF_POSIX''@|0|g' \
	      -e 's|@''GNULIB_VPRINTF''@|1|g' \
	      -e 's|@''GNULIB_VPRINTF_POSIX''@|0|g' \
	      -e 's|@''GNULIB_VSNPRINTF''@|1|g' \
	      -e 's|@''GNULIB_VSPRINTF_POSIX''@|0|g' \
	      < ./stdio.in.h | \
	  sed -e 's|@''HAVE_DECL_FPURGE''@|1|g' \
	      -e 's|@''HAVE_DECL_GETDELIM''@|1|g' \
	      -e 's|@''HAVE_DECL_GETLINE''@|1|g' \
	      -e 's|@''HAVE_DECL_OBSTACK_PRINTF''@|1|g' \
	      -e 's|@''HAVE_DECL_SNPRINTF''@|1|g' \
	      -e 's|@''HAVE_DECL_VSNPRINTF''@|1|g' \
	      -e 's|@''HAVE_DPRINTF''@|1|g' \
	      -e 's|@''HAVE_FSEEKO''@|1|g' \
	      -e 's|@''HAVE_FTELLO''@|1|g' \
	      -e 's|@''HAVE_RENAMEAT''@|1|g' \
	      -e 's|@''HAVE_VASPRINTF''@|1|g' \
	      -e 's|@''HAVE_VDPRINTF''@|1|g' \
	      -e 's|@''REPLACE_DPRINTF''@|0|g' \
	      -e 's|@''REPLACE_FCLOSE''@|0|g' \
	      -e 's|@''REPLACE_FFLUSH''@|0|g' \
	      -e 's|@''REPLACE_FOPEN''@|0|g' \
	      -e 's|@''REPLACE_FPRINTF''@|0|g' \
	      -e 's|@''REPLACE_FPURGE''@|0|g' \
	      -e 's|@''REPLACE_FREOPEN''@|0|g' \
	      -e 's|@''REPLACE_FSEEK''@|0|g' \
	      -e 's|@''REPLACE_FSEEKO''@|0|g' \
	      -e 's|@''REPLACE_FTELL''@|0|g' \
	      -e 's|@''REPLACE_FTELLO''@|0|g' \
	      -e 's|@''REPLACE_GETDELIM''@|0|g' \
	      -e 's|@''REPLACE_GETLINE''@|0|g' \
	      -e 's|@''REPLACE_OBSTACK_PRINTF''@|0|g' \
	      -e 's|@''REPLACE_PERROR''@|0|g' \
	      -e 's|@''REPLACE_POPEN''@|0|g' \
	      -e 's|@''REPLACE_PRINTF''@|0|g' \
	      -e 's|@''REPLACE_REMOVE''@|0|g' \
	      -e 's|@''REPLACE_RENAME''@|0|g' \
	      -e 's|@''REPLACE_RENAMEAT''@|0|g' \
	      -e 's|@''REPLACE_SNPRINTF''@|0|g' \
	      -e 's|@''REPLACE_SPRINTF''@|0|g' \
	      -e 's|@''REPLACE_STDIO_WRITE_FUNCS''@|0|g' \
	      -e 's|@''REPLACE_TMPFILE''@|0|g' \
	      -e 's|@''REPLACE_VASPRINTF''@|0|g' \
	      -e 's|@''REPLACE_VDPRINTF''@|0|g' \
	      -e 's|@''REPLACE_VFPRINTF''@|0|g' \
	      -e 's|@''REPLACE_VPRINTF''@|0|g' \
	      -e 's|@''REPLACE_VSNPRINTF''@|0|g' \
	      -e 's|@''REPLACE_VSPRINTF''@|0|g' \
	      -e 's|@''ASM_SYMBOL_PREFIX''@|"_"|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h'; \
	} > stdio.h-t && \
	mv stdio.h-t stdio.h
rm -f stdlib.h-t stdlib.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */' && \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_STDLIB_H''@|<stdlib.h>|g' \
	      -e 's|@''GNULIB_ATOLL''@|0|g' \
	      -e 's|@''GNULIB_CALLOC_POSIX''@|0|g' \
	      -e 's|@''GNULIB_CANONICALIZE_FILE_NAME''@|1|g' \
	      -e 's|@''GNULIB_GETLOADAVG''@|0|g' \
	      -e 's|@''GNULIB_GETSUBOPT''@|0|g' \
	      -e 's|@''GNULIB_GRANTPT''@|0|g' \
	      -e 's|@''GNULIB_MALLOC_POSIX''@|1|g' \
	      -e 's|@''GNULIB_MKDTEMP''@|1|g' \
	      -e 's|@''GNULIB_MKOSTEMP''@|0|g' \
	      -e 's|@''GNULIB_MKOSTEMPS''@|0|g' \
	      -e 's|@''GNULIB_MKSTEMP''@|0|g' \
	      -e 's|@''GNULIB_MKSTEMPS''@|0|g' \
	      -e 's|@''GNULIB_PTSNAME''@|0|g' \
	      -e 's|@''GNULIB_PUTENV''@|IN_GETTEXT_TOOLS_GNULIB_TESTS|g' \
	      -e 's|@''GNULIB_RANDOM_R''@|0|g' \
	      -e 's|@''GNULIB_REALLOC_POSIX''@|1|g' \
	      -e 's|@''GNULIB_REALPATH''@|1|g' \
	      -e 's|@''GNULIB_RPMATCH''@|0|g' \
	      -e 's|@''GNULIB_SETENV''@|1|g' \
	      -e 's|@''GNULIB_STRTOD''@|0|g' \
	      -e 's|@''GNULIB_STRTOLL''@|0|g' \
	      -e 's|@''GNULIB_STRTOULL''@|0|g' \
	      -e 's|@''GNULIB_UNLOCKPT''@|0|g' \
	      -e 's|@''GNULIB_UNSETENV''@|1|g' \
	      -e 's|@''HAVE_ATOLL''@|1|g' \
	      -e 's|@''HAVE_CALLOC_POSIX''@|1|g' \
	      -e 's|@''HAVE_CANONICALIZE_FILE_NAME''@|0|g' \
	      -e 's|@''HAVE_DECL_GETLOADAVG''@|1|g' \
	      -e 's|@''HAVE_GETSUBOPT''@|1|g' \
	      -e 's|@''HAVE_GRANTPT''@|1|g' \
	      -e 's|@''HAVE_MALLOC_POSIX''@|1|g' \
	      -e 's|@''HAVE_MKDTEMP''@|1|g' \
	      -e 's|@''HAVE_MKOSTEMP''@|1|g' \
	      -e 's|@''HAVE_MKOSTEMPS''@|1|g' \
	      -e 's|@''HAVE_MKSTEMP''@|1|g' \
	      -e 's|@''HAVE_MKSTEMPS''@|1|g' \
	      -e 's|@''HAVE_PTSNAME''@|1|g' \
	      -e 's|@''HAVE_RANDOM_H''@|0|g' \
	      -e 's|@''HAVE_RANDOM_R''@|1|g' \
	      -e 's|@''HAVE_REALLOC_POSIX''@|1|g' \
	      -e 's|@''HAVE_REALPATH''@|1|g' \
	      -e 's|@''HAVE_RPMATCH''@|1|g' \
	      -e 's|@''HAVE_SETENV''@|1|g' \
	      -e 's|@''HAVE_STRTOD''@|1|g' \
	      -e 's|@''HAVE_STRTOLL''@|1|g' \
	      -e 's|@''HAVE_STRTOULL''@|1|g' \
	      -e 's|@''HAVE_STRUCT_RANDOM_DATA''@|0|g' \
	      -e 's|@''HAVE_SYS_LOADAVG_H''@|0|g' \
	      -e 's|@''HAVE_UNLOCKPT''@|1|g' \
	      -e 's|@''HAVE_UNSETENV''@|1|g' \
	      -e 's|@''REPLACE_CANONICALIZE_FILE_NAME''@|0|g' \
	      -e 's|@''REPLACE_MKSTEMP''@|0|g' \
	      -e 's|@''REPLACE_PUTENV''@|1|g' \
	      -e 's|@''REPLACE_REALPATH''@|1|g' \
	      -e 's|@''REPLACE_SETENV''@|1|g' \
	      -e 's|@''REPLACE_STRTOD''@|0|g' \
	      -e 's|@''REPLACE_UNSETENV''@|0|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./stdlib.in.h; \
	} > stdlib.h-t && \
	mv stdlib.h-t stdlib.h
rm -f string.h-t string.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */' && \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_STRING_H''@|<string.h>|g' \
	      -e 's|@''GNULIB_MBSLEN''@|1|g' \
	      -e 's|@''GNULIB_MBSNLEN''@|0|g' \
	      -e 's|@''GNULIB_MBSCHR''@|0|g' \
	      -e 's|@''GNULIB_MBSRCHR''@|0|g' \
	      -e 's|@''GNULIB_MBSSTR''@|1|g' \
	      -e 's|@''GNULIB_MBSCASECMP''@|0|g' \
	      -e 's|@''GNULIB_MBSNCASECMP''@|0|g' \
	      -e 's|@''GNULIB_MBSPCASECMP''@|0|g' \
	      -e 's|@''GNULIB_MBSCASESTR''@|0|g' \
	      -e 's|@''GNULIB_MBSCSPN''@|0|g' \
	      -e 's|@''GNULIB_MBSPBRK''@|0|g' \
	      -e 's|@''GNULIB_MBSSPN''@|0|g' \
	      -e 's|@''GNULIB_MBSSEP''@|0|g' \
	      -e 's|@''GNULIB_MBSTOK_R''@|0|g' \
	      -e 's|@''GNULIB_MEMCHR''@|1|g' \
	      -e 's|@''GNULIB_MEMMEM''@|0|g' \
	      -e 's|@''GNULIB_MEMPCPY''@|0|g' \
	      -e 's|@''GNULIB_MEMRCHR''@|0|g' \
	      -e 's|@''GNULIB_RAWMEMCHR''@|1|g' \
	      -e 's|@''GNULIB_STPCPY''@|1|g' \
	      -e 's|@''GNULIB_STPNCPY''@|1|g' \
	      -e 's|@''GNULIB_STRCHRNUL''@|1|g' \
	      -e 's|@''GNULIB_STRDUP''@|0|g' \
	      -e 's|@''GNULIB_STRNCAT''@|0|g' \
	      -e 's|@''GNULIB_STRNDUP''@|0|g' \
	      -e 's|@''GNULIB_STRNLEN''@|1|g' \
	      -e 's|@''GNULIB_STRPBRK''@|1|g' \
	      -e 's|@''GNULIB_STRSEP''@|0|g' \
	      -e 's|@''GNULIB_STRSTR''@|1|g' \
	      -e 's|@''GNULIB_STRCASESTR''@|0|g' \
	      -e 's|@''GNULIB_STRTOK_R''@|0|g' \
	      -e 's|@''GNULIB_STRERROR''@|1|g' \
	      -e 's|@''GNULIB_STRSIGNAL''@|0|g' \
	      -e 's|@''GNULIB_STRVERSCMP''@|0|g' \
	      < ./string.in.h | \
	  sed -e 's|@''HAVE_MBSLEN''@|0|g' \
	      -e 's|@''HAVE_MEMCHR''@|1|g' \
	      -e 's|@''HAVE_DECL_MEMMEM''@|1|g' \
	      -e 's|@''HAVE_MEMPCPY''@|1|g' \
	      -e 's|@''HAVE_DECL_MEMRCHR''@|1|g' \
	      -e 's|@''HAVE_RAWMEMCHR''@|0|g' \
	      -e 's|@''HAVE_STPCPY''@|1|g' \
	      -e 's|@''HAVE_STPNCPY''@|1|g' \
	      -e 's|@''HAVE_STRCHRNUL''@|0|g' \
	      -e 's|@''HAVE_DECL_STRDUP''@|1|g' \
	      -e 's|@''HAVE_DECL_STRNDUP''@|1|g' \
	      -e 's|@''HAVE_DECL_STRNLEN''@|1|g' \
	      -e 's|@''HAVE_STRPBRK''@|1|g' \
	      -e 's|@''HAVE_STRSEP''@|1|g' \
	      -e 's|@''HAVE_STRCASESTR''@|1|g' \
	      -e 's|@''HAVE_DECL_STRTOK_R''@|1|g' \
	      -e 's|@''HAVE_DECL_STRSIGNAL''@|1|g' \
	      -e 's|@''HAVE_STRVERSCMP''@|1|g' \
	      -e 's|@''REPLACE_STPNCPY''@|1|g' \
	      -e 's|@''REPLACE_MEMCHR''@|0|g' \
	      -e 's|@''REPLACE_MEMMEM''@|0|g' \
	      -e 's|@''REPLACE_STRCASESTR''@|0|g' \
	      -e 's|@''REPLACE_STRDUP''@|0|g' \
	      -e 's|@''REPLACE_STRSTR''@|1|g' \
	      -e 's|@''REPLACE_STRERROR''@|0|g' \
	      -e 's|@''REPLACE_STRNCAT''@|0|g' \
	      -e 's|@''REPLACE_STRNDUP''@|0|g' \
	      -e 's|@''REPLACE_STRNLEN''@|0|g' \
	      -e 's|@''REPLACE_STRSIGNAL''@|0|g' \
	      -e 's|@''REPLACE_STRTOK_R''@|0|g' \
	      -e 's|@''UNDEFINE_STRTOK_R''@|0|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h'; \
	      < ./string.in.h; \
	} > string.h-t && \
	mv string.h-t string.h
../../build-aux/install-sh -c -d sys
../../build-aux/install-sh -c -d sys
mkdir: sys: File exists
rm -f sys/socket.h-t sys/socket.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_SYS_SOCKET_H''@|<sys/socket.h>|g' \
	      -e 's|@''HAVE_SYS_SOCKET_H''@|1|g' \
	      -e 's|@''GNULIB_CLOSE''@|0|g' \
	      -e 's|@''GNULIB_SOCKET''@|0|g' \
	      -e 's|@''GNULIB_CONNECT''@|0|g' \
	      -e 's|@''GNULIB_ACCEPT''@|0|g' \
	      -e 's|@''GNULIB_BIND''@|0|g' \
	      -e 's|@''GNULIB_GETPEERNAME''@|0|g' \
	      -e 's|@''GNULIB_GETSOCKNAME''@|0|g' \
	      -e 's|@''GNULIB_GETSOCKOPT''@|0|g' \
	      -e 's|@''GNULIB_LISTEN''@|0|g' \
	      -e 's|@''GNULIB_RECV''@|0|g' \
	      -e 's|@''GNULIB_SEND''@|0|g' \
	      -e 's|@''GNULIB_RECVFROM''@|0|g' \
	      -e 's|@''GNULIB_SENDTO''@|0|g' \
	      -e 's|@''GNULIB_SETSOCKOPT''@|0|g' \
	      -e 's|@''GNULIB_SHUTDOWN''@|0|g' \
	      -e 's|@''GNULIB_ACCEPT4''@|0|g' \
	      -e 's|@''HAVE_WINSOCK2_H''@|0|g' \
	      -e 's|@''HAVE_WS2TCPIP_H''@|0|g' \
	      -e 's|@''HAVE_STRUCT_SOCKADDR_STORAGE''@|1|g' \
	      -e 's|@''HAVE_SA_FAMILY_T''@|1|g' \
	      -e 's|@''HAVE_ACCEPT4''@|1|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./sys_socket.in.h; \
	} > sys/socket.h-t && \
	mv -f sys/socket.h-t sys/socket.h
rm -f sys/select.h-t sys/select.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_SYS_SELECT_H''@|<sys/select.h>|g' \
	      -e 's|@''HAVE_SYS_SELECT_H''@|1|g' \
	      -e 's|@''GNULIB_SELECT''@|0|g' \
	      -e 's|@''HAVE_WINSOCK2_H''@|0|g' \
	      -e 's|@''REPLACE_SELECT''@|0|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./sys_select.in.h; \
	} > sys/select.h-t && \
	mv sys/select.h-t sys/select.h
../../build-aux/install-sh -c -d sys
../../build-aux/install-sh -c -d sys
rm -f sys/stat.h-t sys/stat.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_SYS_STAT_H''@|<sys/stat.h>|g' \
	      -e 's|@''GNULIB_FCHMODAT''@|0|g' \
	      -e 's|@''GNULIB_FSTATAT''@|0|g' \
	      -e 's|@''GNULIB_FUTIMENS''@|0|g' \
	      -e 's|@''GNULIB_LCHMOD''@|0|g' \
	      -e 's|@''GNULIB_LSTAT''@|1|g' \
	      -e 's|@''GNULIB_MKDIRAT''@|0|g' \
	      -e 's|@''GNULIB_MKFIFO''@|0|g' \
	      -e 's|@''GNULIB_MKFIFOAT''@|0|g' \
	      -e 's|@''GNULIB_MKNOD''@|0|g' \
	      -e 's|@''GNULIB_MKNODAT''@|0|g' \
	      -e 's|@''GNULIB_STAT''@|1|g' \
	      -e 's|@''GNULIB_UTIMENSAT''@|0|g' \
	      -e 's|@''HAVE_FCHMODAT''@|1|g' \
	      -e 's|@''HAVE_FSTATAT''@|1|g' \
	      -e 's|@''HAVE_FUTIMENS''@|1|g' \
	      -e 's|@''HAVE_LCHMOD''@|1|g' \
	      -e 's|@''HAVE_LSTAT''@|1|g' \
	      -e 's|@''HAVE_MKDIRAT''@|1|g' \
	      -e 's|@''HAVE_MKFIFO''@|1|g' \
	      -e 's|@''HAVE_MKFIFOAT''@|1|g' \
	      -e 's|@''HAVE_MKNOD''@|1|g' \
	      -e 's|@''HAVE_MKNODAT''@|1|g' \
	      -e 's|@''HAVE_UTIMENSAT''@|1|g' \
	      -e 's|@''REPLACE_FSTAT''@|0|g' \
	      -e 's|@''REPLACE_FSTATAT''@|0|g' \
	      -e 's|@''REPLACE_FUTIMENS''@|0|g' \
	      -e 's|@''REPLACE_LSTAT''@|1|g' \
	      -e 's|@''REPLACE_MKDIR''@|0|g' \
	      -e 's|@''REPLACE_MKFIFO''@|0|g' \
	      -e 's|@''REPLACE_MKNOD''@|0|g' \
	      -e 's|@''REPLACE_STAT''@|1|g' \
	      -e 's|@''REPLACE_UTIMENSAT''@|0|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./sys_stat.in.h; \
	} > sys/stat.h-t && \
	mv sys/stat.h-t sys/stat.h
rm -f sys/time.h-t sys/time.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's/@''HAVE_SYS_TIME_H''@/1/g' \
	      -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_SYS_TIME_H''@|<sys/time.h>|g' \
	      -e 's/@''GNULIB_GETTIMEOFDAY''@/1/g' \
	      -e 's/@''HAVE_GETTIMEOFDAY''@/1/g' \
	      -e 's/@''HAVE_STRUCT_TIMEVAL''@/1/g' \
	      -e 's/@''REPLACE_GETTIMEOFDAY''@/0/g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./sys_time.in.h; \
	} > sys/time.h-t && \
	mv sys/time.h-t sys/time.h
../../build-aux/install-sh -c -d sys
rm -f time.h-t time.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */' && \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_TIME_H''@|<time.h>|g' \
	      -e 's|@''GNULIB_MKTIME''@|0|g' \
	      -e 's|@''GNULIB_NANOSLEEP''@|0|g' \
	      -e 's|@''GNULIB_STRPTIME''@|0|g' \
	      -e 's|@''GNULIB_TIMEGM''@|0|g' \
	      -e 's|@''GNULIB_TIME_R''@|0|g' \
	      -e 's|@''HAVE_LOCALTIME_R''@|1|g' \
	      -e 's|@''HAVE_NANOSLEEP''@|1|g' \
	      -e 's|@''HAVE_STRPTIME''@|1|g' \
	      -e 's|@''HAVE_TIMEGM''@|1|g' \
	      -e 's|@''REPLACE_LOCALTIME_R''@|GNULIB_PORTCHECK|g' \
	      -e 's|@''REPLACE_MKTIME''@|GNULIB_PORTCHECK|g' \
	      -e 's|@''REPLACE_NANOSLEEP''@|GNULIB_PORTCHECK|g' \
	      -e 's|@''REPLACE_TIMEGM''@|GNULIB_PORTCHECK|g' \
	      -e 's|@''PTHREAD_H_DEFINES_STRUCT_TIMESPEC''@|0|g' \
	      -e 's|@''SYS_TIME_H_DEFINES_STRUCT_TIMESPEC''@|0|g' \
	      -e 's|@''TIME_H_DEFINES_STRUCT_TIMESPEC''@|1|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./time.in.h; \
	} > time.h-t && \
	mv time.h-t time.h
rm -f sys/wait.h-t sys/wait.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_SYS_WAIT_H''@|<sys/wait.h>|g' \
	      < ./sys_wait.in.h; \
	} > sys/wait.h-t && \
	mv sys/wait.h-t sys/wait.h
rm -f uniconv.h-t uniconv.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./uniconv.in.h; \
	} > uniconv.h-t && \
	mv -f uniconv.h-t uniconv.h
rm -f unilbrk.h-t unilbrk.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./unilbrk.in.h; \
	} > unilbrk.h-t && \
	mv -f unilbrk.h-t unilbrk.h
rm -f uniname.h-t uniname.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./uniname.in.h; \
	} > uniname.h-t && \
	mv -f uniname.h-t uniname.h
rm -f unistd.h-t unistd.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's|@''HAVE_UNISTD_H''@|1|g' \
	      -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_UNISTD_H''@|<unistd.h>|g' \
	      -e 's|@''GNULIB_CHOWN''@|0|g' \
	      -e 's|@''GNULIB_CLOSE''@|0|g' \
	      -e 's|@''GNULIB_DUP2''@|1|g' \
	      -e 's|@''GNULIB_DUP3''@|0|g' \
	      -e 's|@''GNULIB_ENVIRON''@|1|g' \
	      -e 's|@''GNULIB_EUIDACCESS''@|0|g' \
	      -e 's|@''GNULIB_FACCESSAT''@|0|g' \
	      -e 's|@''GNULIB_FCHDIR''@|0|g' \
	      -e 's|@''GNULIB_FCHOWNAT''@|0|g' \
	      -e 's|@''GNULIB_FSYNC''@|0|g' \
	      -e 's|@''GNULIB_FTRUNCATE''@|0|g' \
	      -e 's|@''GNULIB_GETCWD''@|0|g' \
	      -e 's|@''GNULIB_GETDOMAINNAME''@|0|g' \
	      -e 's|@''GNULIB_GETDTABLESIZE''@|1|g' \
	      -e 's|@''GNULIB_GETGROUPS''@|0|g' \
	      -e 's|@''GNULIB_GETHOSTNAME''@|0|g' \
	      -e 's|@''GNULIB_GETLOGIN''@|0|g' \
	      -e 's|@''GNULIB_GETLOGIN_R''@|0|g' \
	      -e 's|@''GNULIB_GETPAGESIZE''@|IN_GETTEXT_TOOLS_GNULIB_TESTS|g' \
	      -e 's|@''GNULIB_GETUSERSHELL''@|0|g' \
	      -e 's|@''GNULIB_LCHOWN''@|0|g' \
	      -e 's|@''GNULIB_LINK''@|0|g' \
	      -e 's|@''GNULIB_LINKAT''@|0|g' \
	      -e 's|@''GNULIB_LSEEK''@|0|g' \
	      -e 's|@''GNULIB_PIPE2''@|1|g' \
	      -e 's|@''GNULIB_PREAD''@|0|g' \
	      -e 's|@''GNULIB_PWRITE''@|0|g' \
	      -e 's|@''GNULIB_READLINK''@|1|g' \
	      -e 's|@''GNULIB_READLINKAT''@|0|g' \
	      -e 's|@''GNULIB_RMDIR''@|1|g' \
	      -e 's|@''GNULIB_SLEEP''@|0|g' \
	      -e 's|@''GNULIB_SYMLINK''@|IN_GETTEXT_TOOLS_GNULIB_TESTS|g' \
	      -e 's|@''GNULIB_SYMLINKAT''@|0|g' \
	      -e 's|@''GNULIB_TTYNAME_R''@|0|g' \
	      -e 's|@''GNULIB_UNISTD_H_GETOPT''@|1|g' \
	      -e 's|@''GNULIB_UNISTD_H_SIGPIPE''@|1|g' \
	      -e 's|@''GNULIB_UNLINK''@|0|g' \
	      -e 's|@''GNULIB_UNLINKAT''@|0|g' \
	      -e 's|@''GNULIB_USLEEP''@|0|g' \
	      -e 's|@''GNULIB_WRITE''@|1|g' \
	      < ./unistd.in.h | \
	  sed -e 's|@''HAVE_CHOWN''@|1|g' \
	      -e 's|@''HAVE_DUP2''@|1|g' \
	      -e 's|@''HAVE_DUP3''@|1|g' \
	      -e 's|@''HAVE_EUIDACCESS''@|1|g' \
	      -e 's|@''HAVE_FACCESSAT''@|1|g' \
	      -e 's|@''HAVE_FCHDIR''@|1|g' \
	      -e 's|@''HAVE_FCHOWNAT''@|1|g' \
	      -e 's|@''HAVE_FSYNC''@|1|g' \
	      -e 's|@''HAVE_FTRUNCATE''@|1|g' \
	      -e 's|@''HAVE_GETDOMAINNAME''@|1|g' \
	      -e 's|@''HAVE_GETDTABLESIZE''@|1|g' \
	      -e 's|@''HAVE_GETGROUPS''@|1|g' \
	      -e 's|@''HAVE_GETHOSTNAME''@|1|g' \
	      -e 's|@''HAVE_GETLOGIN''@|1|g' \
	      -e 's|@''HAVE_GETPAGESIZE''@|1|g' \
	      -e 's|@''HAVE_LCHOWN''@|1|g' \
	      -e 's|@''HAVE_LINK''@|1|g' \
	      -e 's|@''HAVE_LINKAT''@|1|g' \
	      -e 's|@''HAVE_PIPE2''@|0|g' \
	      -e 's|@''HAVE_PREAD''@|1|g' \
	      -e 's|@''HAVE_PWRITE''@|1|g' \
	      -e 's|@''HAVE_READLINK''@|1|g' \
	      -e 's|@''HAVE_READLINKAT''@|1|g' \
	      -e 's|@''HAVE_SLEEP''@|1|g' \
	      -e 's|@''HAVE_SYMLINK''@|1|g' \
	      -e 's|@''HAVE_SYMLINKAT''@|1|g' \
	      -e 's|@''HAVE_TTYNAME_R''@|1|g' \
	      -e 's|@''HAVE_UNLINKAT''@|1|g' \
	      -e 's|@''HAVE_USLEEP''@|1|g' \
	      -e 's|@''HAVE_DECL_ENVIRON''@|0|g' \
	      -e 's|@''HAVE_DECL_GETLOGIN_R''@|1|g' \
	      -e 's|@''HAVE_DECL_GETPAGESIZE''@|1|g' \
	      -e 's|@''HAVE_DECL_GETUSERSHELL''@|1|g' \
	      -e 's|@''HAVE_OS_H''@|0|g' \
	      -e 's|@''HAVE_SYS_PARAM_H''@|0|g' \
	      -e 's|@''REPLACE_CHOWN''@|0|g' \
	      -e 's|@''REPLACE_CLOSE''@|0|g' \
	      -e 's|@''REPLACE_DUP''@|0|g' \
	      -e 's|@''REPLACE_DUP2''@|0|g' \
	      -e 's|@''REPLACE_FCHOWNAT''@|0|g' \
	      -e 's|@''REPLACE_GETCWD''@|0|g' \
	      -e 's|@''REPLACE_GETGROUPS''@|0|g' \
	      -e 's|@''REPLACE_GETPAGESIZE''@|0|g' \
	      -e 's|@''REPLACE_LCHOWN''@|0|g' \
	      -e 's|@''REPLACE_LINK''@|0|g' \
	      -e 's|@''REPLACE_LINKAT''@|0|g' \
	      -e 's|@''REPLACE_LSEEK''@|0|g' \
	      -e 's|@''REPLACE_PREAD''@|0|g' \
	      -e 's|@''REPLACE_PWRITE''@|0|g' \
	      -e 's|@''REPLACE_READLINK''@|1|g' \
	      -e 's|@''REPLACE_RMDIR''@|0|g' \
	      -e 's|@''REPLACE_SLEEP''@|0|g' \
	      -e 's|@''REPLACE_SYMLINK''@|1|g' \
	      -e 's|@''REPLACE_TTYNAME_R''@|0|g' \
	      -e 's|@''REPLACE_UNLINK''@|0|g' \
	      -e 's|@''REPLACE_UNLINKAT''@|0|g' \
	      -e 's|@''REPLACE_USLEEP''@|0|g' \
	      -e 's|@''REPLACE_WRITE''@|0|g' \
	      -e 's|@''UNISTD_H_HAVE_WINSOCK2_H''@|0|g' \
	      -e 's|@''UNISTD_H_HAVE_WINSOCK2_H_AND_USE_SOCKETS''@|0|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h'; \
	} > unistd.h-t && \
	mv unistd.h-t unistd.h
rm -f unistr.h-t unistr.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./unistr.in.h; \
	} > unistr.h-t && \
	mv -f unistr.h-t unistr.h
rm -f unitypes.h-t unitypes.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./unitypes.in.h; \
	} > unitypes.h-t && \
	mv -f unitypes.h-t unitypes.h
rm -f uniwidth.h-t uniwidth.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  cat ./uniwidth.in.h; \
	} > uniwidth.h-t && \
	mv -f uniwidth.h-t uniwidth.h
rm -f unused-parameter.h-t unused-parameter.h && \
	sed -n -e '/GL_UNUSED_PARAMETER/,$p' \
	  < ../../build-aux/unused-parameter.h \
	  > unused-parameter.h-t && \
	mv unused-parameter.h-t unused-parameter.h
rm -f wchar.h-t wchar.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_WCHAR_H''@|<wchar.h>|g' \
	      -e 's|@''HAVE_WCHAR_H''@|1|g' \
	      -e 's|@''GNULIB_BTOWC''@|1|g' \
	      -e 's|@''GNULIB_WCTOB''@|IN_GETTEXT_TOOLS_GNULIB_TESTS|g' \
	      -e 's|@''GNULIB_MBSINIT''@|1|g' \
	      -e 's|@''GNULIB_MBRTOWC''@|1|g' \
	      -e 's|@''GNULIB_MBRLEN''@|0|g' \
	      -e 's|@''GNULIB_MBSRTOWCS''@|1|g' \
	      -e 's|@''GNULIB_MBSNRTOWCS''@|0|g' \
	      -e 's|@''GNULIB_WCRTOMB''@|1|g' \
	      -e 's|@''GNULIB_WCSRTOMBS''@|0|g' \
	      -e 's|@''GNULIB_WCSNRTOMBS''@|0|g' \
	      -e 's|@''GNULIB_WCWIDTH''@|1|g' \
	      -e 's|@''HAVE_WINT_T''@|1|g' \
	      -e 's|@''HAVE_BTOWC''@|1|g' \
	      -e 's|@''HAVE_MBSINIT''@|1|g' \
	      -e 's|@''HAVE_MBRTOWC''@|1|g' \
	      -e 's|@''HAVE_MBRLEN''@|1|g' \
	      -e 's|@''HAVE_MBSRTOWCS''@|1|g' \
	      -e 's|@''HAVE_MBSNRTOWCS''@|1|g' \
	      -e 's|@''HAVE_WCRTOMB''@|1|g' \
	      -e 's|@''HAVE_WCSRTOMBS''@|1|g' \
	      -e 's|@''HAVE_WCSNRTOMBS''@|1|g' \
	      -e 's|@''HAVE_DECL_WCTOB''@|1|g' \
	      -e 's|@''HAVE_DECL_WCWIDTH''@|1|g' \
	      -e 's|@''REPLACE_MBSTATE_T''@|0|g' \
	      -e 's|@''REPLACE_BTOWC''@|0|g' \
	      -e 's|@''REPLACE_WCTOB''@|0|g' \
	      -e 's|@''REPLACE_MBSINIT''@|0|g' \
	      -e 's|@''REPLACE_MBRTOWC''@|0|g' \
	      -e 's|@''REPLACE_MBRLEN''@|0|g' \
	      -e 's|@''REPLACE_MBSRTOWCS''@|0|g' \
	      -e 's|@''REPLACE_MBSNRTOWCS''@|0|g' \
	      -e 's|@''REPLACE_WCRTOMB''@|0|g' \
	      -e 's|@''REPLACE_WCSRTOMBS''@|0|g' \
	      -e 's|@''REPLACE_WCSNRTOMBS''@|0|g' \
	      -e 's|@''REPLACE_WCWIDTH''@|1|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	    < ./wchar.in.h; \
	} > wchar.h-t && \
	mv wchar.h-t wchar.h
rm -f wctype.h-t wctype.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's/@''HAVE_WCTYPE_H''@/1/g' \
	      -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_WCTYPE_H''@|<wctype.h>|g' \
	      -e 's/@''HAVE_ISWBLANK''@/1/g' \
	      -e 's/@''HAVE_ISWCNTRL''@/1/g' \
	      -e 's/@''HAVE_WINT_T''@/1/g' \
	      -e 's/@''REPLACE_ISWCNTRL''@/0/g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./wctype.in.h; \
	} > wctype.h-t && \
	mv wctype.h-t wctype.h
rm -f fcntl.h-t fcntl.h && \
	{ echo '/* DO NOT EDIT! GENERATED AUTOMATICALLY! */'; \
	  sed -e 's|@''INCLUDE_NEXT''@|include_next|g' \
	      -e 's|@''PRAGMA_SYSTEM_HEADER''@|#pragma GCC system_header|g' \
	      -e 's|@''NEXT_FCNTL_H''@|<fcntl.h>|g' \
	      -e 's|@''GNULIB_FCNTL''@|1|g' \
	      -e 's|@''GNULIB_OPEN''@|1|g' \
	      -e 's|@''GNULIB_OPENAT''@|0|g' \
	      -e 's|@''HAVE_FCNTL''@|1|g' \
	      -e 's|@''HAVE_OPENAT''@|1|g' \
	      -e 's|@''REPLACE_FCNTL''@|0|g' \
	      -e 's|@''REPLACE_OPEN''@|1|g' \
	      -e 's|@''REPLACE_OPENAT''@|0|g' \
	      -e '/definitions of _GL_FUNCDECL_RPL/r c++defs.h' \
	      -e '/definition of _GL_ARG_NONNULL/r arg-nonnull.h' \
	      -e '/definition of _GL_WARN_ON_USE/r warn-on-use.h' \
	      < ./fcntl.in.h; \
	} > fcntl.h-t && \
	mv fcntl.h-t fcntl.h
make  all-am
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o set-mode-acl.lo set-mode-acl.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o copy-acl.lo copy-acl.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c copy-acl.c  -fno-common -DPIC -o .libs/copy-acl.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c set-mode-acl.c  -fno-common -DPIC -o .libs/set-mode-acl.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c set-mode-acl.c -o set-mode-acl.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c copy-acl.c -o copy-acl.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o file-has-acl.lo file-has-acl.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o areadlink.lo areadlink.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c areadlink.c  -fno-common -DPIC -o .libs/areadlink.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c file-has-acl.c  -fno-common -DPIC -o .libs/file-has-acl.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c file-has-acl.c -o file-has-acl.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c areadlink.c -o areadlink.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o gl_array_list.lo gl_array_list.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o backupfile.lo backupfile.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c gl_array_list.c  -fno-common -DPIC -o .libs/gl_array_list.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c backupfile.c  -fno-common -DPIC -o .libs/backupfile.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c backupfile.c -o backupfile.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c gl_array_list.c -o gl_array_list.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o addext.lo addext.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c addext.c  -fno-common -DPIC -o .libs/addext.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c addext.c -o addext.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o basename.lo basename.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o c-ctype.lo c-ctype.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c basename.c  -fno-common -DPIC -o .libs/basename.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c c-ctype.c  -fno-common -DPIC -o .libs/c-ctype.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c c-ctype.c -o c-ctype.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c basename.c -o basename.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o c-strcasecmp.lo c-strcasecmp.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o c-strncasecmp.lo c-strncasecmp.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c c-strcasecmp.c  -fno-common -DPIC -o .libs/c-strcasecmp.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c c-strncasecmp.c  -fno-common -DPIC -o .libs/c-strncasecmp.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c c-strcasecmp.c -o c-strcasecmp.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c c-strncasecmp.c -o c-strncasecmp.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o c-strcasestr.lo c-strcasestr.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o c-strstr.lo c-strstr.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c c-strcasestr.c  -fno-common -DPIC -o .libs/c-strcasestr.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c c-strstr.c  -fno-common -DPIC -o .libs/c-strstr.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c c-strstr.c -o c-strstr.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o classpath.lo classpath.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c c-strcasestr.c -o c-strcasestr.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c classpath.c  -fno-common -DPIC -o .libs/classpath.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c classpath.c -o classpath.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o clean-temp.lo clean-temp.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o closeout.lo closeout.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c clean-temp.c  -fno-common -DPIC -o .libs/clean-temp.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c closeout.c  -fno-common -DPIC -o .libs/closeout.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c closeout.c -o closeout.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o concat-filename.lo concat-filename.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c clean-temp.c -o clean-temp.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c concat-filename.c  -fno-common -DPIC -o .libs/concat-filename.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c concat-filename.c -o concat-filename.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o copy-file.lo copy-file.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o csharpcomp.lo csharpcomp.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c copy-file.c  -fno-common -DPIC -o .libs/copy-file.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c csharpcomp.c  -fno-common -DPIC -o .libs/csharpcomp.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c copy-file.c -o copy-file.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o csharpexec.lo csharpexec.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c csharpexec.c  -fno-common -DPIC -o .libs/csharpexec.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c csharpcomp.c -o csharpcomp.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c csharpexec.c -o csharpexec.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o error-progname.lo error-progname.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o execute.lo execute.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c error-progname.c  -fno-common -DPIC -o .libs/error-progname.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c error-progname.c -o error-progname.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c execute.c  -fno-common -DPIC -o .libs/execute.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o exitfail.lo exitfail.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c execute.c -o execute.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c exitfail.c  -fno-common -DPIC -o .libs/exitfail.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c exitfail.c -o exitfail.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o fatal-signal.lo fatal-signal.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o fd-ostream.lo fd-ostream.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c fatal-signal.c  -fno-common -DPIC -o .libs/fatal-signal.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c fd-ostream.c  -fno-common -DPIC -o .libs/fd-ostream.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c fd-ostream.c -o fd-ostream.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c fatal-signal.c -o fatal-signal.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o fd-safer-flag.lo fd-safer-flag.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o dup-safer-flag.lo dup-safer-flag.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c fd-safer-flag.c  -fno-common -DPIC -o .libs/fd-safer-flag.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c dup-safer-flag.c  -fno-common -DPIC -o .libs/dup-safer-flag.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c fd-safer-flag.c -o fd-safer-flag.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c dup-safer-flag.c -o dup-safer-flag.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o file-ostream.lo file-ostream.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c file-ostream.c  -fno-common -DPIC -o .libs/file-ostream.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o findprog.lo findprog.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c file-ostream.c -o file-ostream.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c findprog.c  -fno-common -DPIC -o .libs/findprog.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o fstrcmp.lo fstrcmp.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c findprog.c -o findprog.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c fstrcmp.c  -fno-common -DPIC -o .libs/fstrcmp.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o full-write.lo full-write.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c full-write.c  -fno-common -DPIC -o .libs/full-write.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c full-write.c -o full-write.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o fwriteerror.lo fwriteerror.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c fstrcmp.c -o fstrcmp.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c fwriteerror.c  -fno-common -DPIC -o .libs/fwriteerror.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c fwriteerror.c -o fwriteerror.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o gcd.lo gcd.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c gcd.c  -fno-common -DPIC -o .libs/gcd.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o hash.lo hash.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c gcd.c -o gcd.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c hash.c  -fno-common -DPIC -o .libs/hash.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o html-ostream.lo html-ostream.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c html-ostream.c  -fno-common -DPIC -o .libs/html-ostream.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c hash.c -o hash.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c html-ostream.c -o html-ostream.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o html-styled-ostream.lo html-styled-ostream.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c html-styled-ostream.c  -fno-common -DPIC -o .libs/html-styled-ostream.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o javacomp.lo javacomp.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c javacomp.c  -fno-common -DPIC -o .libs/javacomp.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c html-styled-ostream.c -o html-styled-ostream.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o javaexec.lo javaexec.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c javaexec.c  -fno-common -DPIC -o .libs/javaexec.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c javaexec.c -o javaexec.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o javaversion.lo javaversion.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c javaversion.c  -fno-common -DPIC -o .libs/javaversion.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c javaversion.c -o javaversion.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c javacomp.c -o javacomp.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o gl_linkedhash_list.lo gl_linkedhash_list.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c gl_linkedhash_list.c  -fno-common -DPIC -o .libs/gl_linkedhash_list.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c gl_linkedhash_list.c -o gl_linkedhash_list.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o gl_list.lo gl_list.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o localcharset.lo localcharset.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c gl_list.c  -fno-common -DPIC -o .libs/gl_list.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c gl_list.c -o gl_list.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c localcharset.c  -fno-common -DPIC -o .libs/localcharset.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o localename.lo localename.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c localcharset.c -o localcharset.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c localename.c  -fno-common -DPIC -o .libs/localename.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o malloca.lo malloca.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c localename.c -o localename.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c malloca.c  -fno-common -DPIC -o .libs/malloca.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c malloca.c -o malloca.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o mbchar.lo mbchar.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o mbslen.lo mbslen.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c mbchar.c  -fno-common -DPIC -o .libs/mbchar.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c mbslen.c  -fno-common -DPIC -o .libs/mbslen.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c mbchar.c -o mbchar.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c mbslen.c -o mbslen.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o mbsstr.lo mbsstr.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c mbsstr.c  -fno-common -DPIC -o .libs/mbsstr.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o mbswidth.lo mbswidth.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c mbswidth.c  -fno-common -DPIC -o .libs/mbswidth.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c mbswidth.c -o mbswidth.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c mbsstr.c -o mbsstr.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o ostream.lo ostream.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c ostream.c  -fno-common -DPIC -o .libs/ostream.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c ostream.c -o ostream.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o pipe.lo pipe.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o pipe-filter-ii.lo pipe-filter-ii.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c pipe.c  -fno-common -DPIC -o .libs/pipe.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c pipe-filter-ii.c  -fno-common -DPIC -o .libs/pipe-filter-ii.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c pipe.c -o pipe.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c pipe-filter-ii.c -o pipe-filter-ii.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o pipe2.lo pipe2.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o pipe2-safer.lo pipe2-safer.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c pipe2.c  -fno-common -DPIC -o .libs/pipe2.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c pipe2-safer.c  -fno-common -DPIC -o .libs/pipe2-safer.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c pipe2-safer.c -o pipe2-safer.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c pipe2.c -o pipe2.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o progname.lo progname.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o propername.lo propername.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c progname.c  -fno-common -DPIC -o .libs/progname.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c propername.c  -fno-common -DPIC -o .libs/propername.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c progname.c -o progname.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o quote.lo quote.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c propername.c -o propername.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c quote.c  -fno-common -DPIC -o .libs/quote.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c quote.c -o quote.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o quotearg.lo quotearg.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c quotearg.c  -fno-common -DPIC -o .libs/quotearg.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o sh-quote.lo sh-quote.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c sh-quote.c  -fno-common -DPIC -o .libs/sh-quote.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c sh-quote.c -o sh-quote.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o striconv.lo striconv.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c quotearg.c -o quotearg.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c striconv.c  -fno-common -DPIC -o .libs/striconv.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c striconv.c -o striconv.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o striconveh.lo striconveh.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o striconveha.lo striconveha.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c striconveh.c  -fno-common -DPIC -o .libs/striconveh.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c striconveha.c  -fno-common -DPIC -o .libs/striconveha.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c striconveha.c -o striconveha.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o strnlen1.lo strnlen1.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c striconveh.c -o striconveh.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c strnlen1.c  -fno-common -DPIC -o .libs/strnlen1.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c strnlen1.c -o strnlen1.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o styled-ostream.lo styled-ostream.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c styled-ostream.c  -fno-common -DPIC -o .libs/styled-ostream.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c styled-ostream.c -o styled-ostream.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o term-ostream.lo term-ostream.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o term-styled-ostream.lo term-styled-ostream.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c term-ostream.c  -fno-common -DPIC -o .libs/term-ostream.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c term-styled-ostream.c  -fno-common -DPIC -o .libs/term-styled-ostream.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c term-styled-ostream.c -o term-styled-ostream.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c term-ostream.c -o term-ostream.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o glthread/threadlib.lo glthread/threadlib.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c glthread/threadlib.c  -fno-common -DPIC -o glthread/.libs/threadlib.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c glthread/threadlib.c -o glthread/threadlib.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o glthread/tls.lo glthread/tls.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o tmpdir.lo tmpdir.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c glthread/tls.c  -fno-common -DPIC -o glthread/.libs/tls.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c glthread/tls.c -o glthread/tls.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c tmpdir.c  -fno-common -DPIC -o .libs/tmpdir.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o trim.lo trim.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c tmpdir.c -o tmpdir.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c trim.c  -fno-common -DPIC -o .libs/trim.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o wait-process.lo wait-process.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c trim.c -o trim.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c wait-process.c  -fno-common -DPIC -o .libs/wait-process.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o xmalloc.lo xmalloc.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c wait-process.c -o wait-process.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xmalloc.c  -fno-common -DPIC -o .libs/xmalloc.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o xstrdup.lo xstrdup.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xmalloc.c -o xmalloc.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xstrdup.c  -fno-common -DPIC -o .libs/xstrdup.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o xconcat-filename.lo xconcat-filename.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xstrdup.c -o xstrdup.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o xerror.lo xerror.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xconcat-filename.c  -fno-common -DPIC -o .libs/xconcat-filename.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xconcat-filename.c -o xconcat-filename.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xerror.c  -fno-common -DPIC -o .libs/xerror.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o gl_xlist.lo gl_xlist.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xerror.c -o xerror.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c gl_xlist.c  -fno-common -DPIC -o .libs/gl_xlist.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c gl_xlist.c -o gl_xlist.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o xmalloca.lo xmalloca.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o xreadlink.lo xreadlink.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xreadlink.c  -fno-common -DPIC -o .libs/xreadlink.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xmalloca.c  -fno-common -DPIC -o .libs/xmalloca.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xreadlink.c -o xreadlink.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xmalloca.c -o xmalloca.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o xsetenv.lo xsetenv.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o xstriconv.lo xstriconv.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xsetenv.c  -fno-common -DPIC -o .libs/xsetenv.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xstriconv.c  -fno-common -DPIC -o .libs/xstriconv.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xsetenv.c -o xsetenv.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xstriconv.c -o xstriconv.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o xstriconveh.lo xstriconveh.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o xvasprintf.lo xvasprintf.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xstriconveh.c  -fno-common -DPIC -o .libs/xstriconveh.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xvasprintf.c  -fno-common -DPIC -o .libs/xvasprintf.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xstriconveh.c -o xstriconveh.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xvasprintf.c -o xvasprintf.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o xasprintf.lo xasprintf.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o acl_entries.lo acl_entries.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xasprintf.c  -fno-common -DPIC -o .libs/xasprintf.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c xasprintf.c -o xasprintf.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c acl_entries.c  -fno-common -DPIC -o .libs/acl_entries.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o argmatch.lo argmatch.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c acl_entries.c -o acl_entries.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c argmatch.c  -fno-common -DPIC -o .libs/argmatch.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o asnprintf.lo asnprintf.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c argmatch.c -o argmatch.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c asnprintf.c  -fno-common -DPIC -o .libs/asnprintf.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c asnprintf.c -o asnprintf.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o canonicalize-lgpl.lo canonicalize-lgpl.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o cloexec.lo cloexec.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c canonicalize-lgpl.c  -fno-common -DPIC -o .libs/canonicalize-lgpl.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c cloexec.c  -fno-common -DPIC -o .libs/cloexec.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c cloexec.c -o cloexec.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c canonicalize-lgpl.c -o canonicalize-lgpl.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o dup-safer.lo dup-safer.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c dup-safer.c  -fno-common -DPIC -o .libs/dup-safer.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o error.lo error.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c dup-safer.c -o dup-safer.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c error.c  -fno-common -DPIC -o .libs/error.o
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o fd-safer.lo fd-safer.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c error.c -o error.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c fd-safer.c  -fno-common -DPIC -o .libs/fd-safer.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c fd-safer.c -o fd-safer.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o getopt.lo getopt.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o getopt1.lo getopt1.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c getopt.c  -fno-common -DPIC -o .libs/getopt.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c getopt1.c  -fno-common -DPIC -o .libs/getopt1.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c getopt1.c -o getopt1.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o lstat.lo lstat.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c getopt.c -o getopt.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c lstat.c  -fno-common -DPIC -o .libs/lstat.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c lstat.c -o lstat.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o obstack.lo obstack.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o open.lo open.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c obstack.c  -fno-common -DPIC -o .libs/obstack.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c open.c  -fno-common -DPIC -o .libs/open.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c obstack.c -o obstack.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c open.c -o open.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o pipe-safer.lo pipe-safer.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o printf-args.lo printf-args.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c pipe-safer.c  -fno-common -DPIC -o .libs/pipe-safer.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c printf-args.c  -fno-common -DPIC -o .libs/printf-args.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c pipe-safer.c -o pipe-safer.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c printf-args.c -o printf-args.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o printf-parse.lo printf-parse.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o rawmemchr.lo rawmemchr.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c printf-parse.c  -fno-common -DPIC -o .libs/printf-parse.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c rawmemchr.c  -fno-common -DPIC -o .libs/rawmemchr.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c rawmemchr.c -o rawmemchr.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c printf-parse.c -o printf-parse.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o readlink.lo readlink.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c readlink.c  -fno-common -DPIC -o .libs/readlink.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c readlink.c -o readlink.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o safe-read.lo safe-read.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o safe-write.lo safe-write.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c safe-read.c  -fno-common -DPIC -o .libs/safe-read.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c safe-write.c  -fno-common -DPIC -o .libs/safe-write.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c safe-read.c -o safe-read.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c safe-write.c -o safe-write.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o setenv.lo setenv.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o stat.lo stat.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c setenv.c  -fno-common -DPIC -o .libs/setenv.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c stat.c  -fno-common -DPIC -o .libs/stat.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c stat.c -o stat.o >/dev/null 2>&1
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c setenv.c -o setenv.o >/dev/null 2>&1
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o stpncpy.lo stpncpy.c
\
	/bin/sh ../libtool  --tag=CC   --mode=compile /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I..  -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1  -I../intl    -I./libcroco    -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c -o strchrnul.lo strchrnul.c
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c stpncpy.c  -fno-common -DPIC -o .libs/stpncpy.o
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c strchrnul.c  -fno-common -DPIC -o .libs/strchrnul.o
stpncpy.c:34: error: expected declaration specifiers or ‘...’ before numeric constant
stpncpy.c:34: error: expected ‘)’ before ‘!=’ token
stpncpy.c:34: error: expected ‘)’ before ‘?’ token
make[4]: *** [stpncpy.lo] Error 1
make[4]: *** Waiting for unfinished jobs....
libtool: compile:  /usr/bin/cc -std=gnu99 -DHAVE_CONFIG_H -DEXEEXT=\"\" -DEXEEXT=\"\" -DEXEEXT=\"\" -I. -I.. -I../intl -I../intl -I.. -I.. -DDEPENDS_ON_LIBICONV=1 -DDEPENDS_ON_LIBINTL=1 -I../intl -I./libcroco -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3 -c strchrnul.c -o strchrnul.o >/dev/null 2>&1
make[3]: *** [all] Error 2
make[2]: *** [all-recursive] Error 1
make[1]: *** [all] Error 2
make: *** [all-recursive] Error 1
==> Exit Status: 2
http://github.com/mxcl/homebrew/blob/master/Library/Formula/gettext.rb#L25
==> Environment
/Applications/Xcode.app/Contents/Developer/usr/bin/gcc
HOMEBREW_VERSION: 0.8
HEAD: (none)
HOMEBREW_PREFIX: /usr/local
HOMEBREW_CELLAR: /usr/local/Cellar
HOMEBREW_REPOSITORY: /usr/local
HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew
Hardware: dual-core 64-bit penryn
OS X: 10.7.5
Kernel Architecture: x86_64
Ruby: 1.8.7-358
/usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
Xcode: 4.6
GCC-4.0: N/A 
GCC-4.2: build 401 (5664 or newer recommended)
LLVM: build 2336 
MacPorts or Fink? false
X11 installed? true
==> Build Flags
CC: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
CXX: /usr/bin/c++ => /usr/llvm-gcc-4.2/bin/llvm-g++-4.2
LD: /usr/bin/cc => /usr/llvm-gcc-4.2/bin/llvm-gcc-4.2
CFLAGS:  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3
CXXFLAGS:  -march=core2 -msse4.1 -w -pipe -I/usr/include/libxml2 -O3
MAKEFLAGS: -j2

Error: Failed executing: make 
Please report this bug: https://github.com/mxcl/homebrew/wiki/new-issue

Also try:
  `brew doctor` to check your setup for common problems.
  `brew missing` to check installed packages for missing deps.

daliotsMacbookPro15-8:~ daliot$ brew doctor
/Applications/Xcode.app/Contents/Developer/usr/bin/gcc
Your gcc 4.2.x version is older than the recommended version. It may be advisable
to upgrade to the latest release of Xcode.

We couldn't detect gcc 4.0.x. Some formulae require this compiler.

/Applications/Xcode.app/Contents/Developer/usr/bin/gcc
daliotsMacbookPro15-8:~ daliot$ brew missing fluidsynth
daliotsMacbookPro15-8:~ daliot$ 