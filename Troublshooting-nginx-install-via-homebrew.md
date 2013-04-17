
    $ brew install nginx
    ==> Downloading http://nginx.org/download/nginx-1.2.8.tar.gz
    ######################################################################## 100.0%
    ==> Patching
    patching file conf/nginx.conf
    ==> ./configure --prefix=/usr/local/Cellar/nginx/1.2.8 --with-http_ssl_module --with-pcre
    ==> make
    ==> make install
    Error: undefined method `mkdir_p' for #<Pathname:/usr/local/var>
    Please report this bug:
        https://github.com/mxcl/homebrew/wiki/troubleshooting
    /usr/local/Library/Formula/nginx.rb:80:in `install'
    /usr/local/Library/Homebrew/extend/pathname.rb:238:in `cd'
    /usr/local/Library/Homebrew/extend/pathname.rb:238:in `chdir'
    /usr/local/Library/Homebrew/extend/pathname.rb:238:in `cd'
    /usr/local/Library/Formula/nginx.rb:76:in `install'
    /usr/local/Library/Homebrew/build.rb:142:in `install'
    /usr/local/Library/Homebrew/formula.rb:248:in `brew'
    /usr/local/Library/Homebrew/formula.rb:633:in `stage'
    /usr/local/Library/Homebrew/extend/fileutils.rb:21:in `mktemp'
    /usr/local/Library/Homebrew/formula.rb:629:in `stage'
    /usr/local/Library/Homebrew/formula.rb:243:in `brew'
    /usr/local/Library/Homebrew/build.rb:121:in `install'
    /usr/local/Library/Homebrew/build.rb:43:in `main'
    /usr/local/Library/Homebrew/build.rb:12
    /usr/local/Library/Formula/nginx.rb:101
