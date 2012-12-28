I can't compile htop on my macbook pro.

what I do :

    % brew update
    % brew install htop-osx

error messages :

    You should install the latest version from: http://connect.apple.com
    ==> Downloading https://github.com/max-horvath/htop-osx/tarball/0.8.2.1-2012-04-18
    ######################################################################## 100.0%
    ==> ./autogen.sh
    ==> ./configure --prefix=/usr/local/Cellar/htop-osx/0.8.2
    ==> make install DEFAULT_INCLUDES='-iquote .'
    CategoriesPanel.c:119: error: expected declaration specifiers before 'CategoriesPanel'
    CategoriesPanel.c:134: error: old-style parameter declarations in prototyped function definition
    CategoriesPanel.c:134: error: expected '{' at end of input
    make[1]: *** [htop-CategoriesPanel.o] Error 1
    make: *** [install] Error 2

Do you have any ideas ?

Best regards from cloudy Tokyo.