I am getting an unexpected error while trying to use homebrew to install a gem (hub).

Below are the output from my console

==> Downloading https://github.com/defunkt/hub/tarball/v1.6.0
File already downloaded and cached to /Users/berinle/Library/Caches/Homebrew
==> rake install prefix=/usr/local/Cellar/hub/1.6.0
/Library/Ruby/Site/1.8/rubygems/dependency.rb:247:in `to_specs': Could not find rake (>= 0) amongst [addressable-2.2.5, bson-1.3.0, bson_ext-1.3.0, configuration-1.1.0, defunkt-github-0.3.4, faraday-0.6.1, faraday_middleware-0.6.3, github-0.4.3, hashie-1.0.0, highline-1.5.2, json-1.4.3, json_pure-1.2.0, launchy-0.3.5, mongo-1.3.0, mongo-1.3.0, multi_json-1.0.0, multi_xml-0.2.2, multipart-post-1.1.0, rack-1.2.2, rash-0.3.0, rubygems-update-1.8.5, rubygems-update-1.8.3, rubygems-update-1.7.2, simple_oauth-0.1.4, sinatra-1.2.6, text-format-1.0.0, text-hyphen-1.0.0, tilt-1.3, twitter-1.4.1] (Gem::LoadError)
	from /Library/Ruby/Site/1.8/rubygems/dependency.rb:256:in `to_spec'
	from /Library/Ruby/Site/1.8/rubygems.rb:1182:in `gem'
	from /usr/bin/rake:18
==> Exit Status: 1
http://github.com/mxcl/homebrew/blob/master/Library/Formula/hub.rb#L10
==> Environment
HOMEBREW_VERSION: 0.8
HEAD: (none)
HOMEBREW_PREFIX: /usr/local
HOMEBREW_CELLAR: /usr/local/Cellar
HOMEBREW_REPOSITORY: /usr/local
HOMEBREW_LIBRARY_PATH: /usr/local/Library/Homebrew
Hardware: 8-core 64-bit dunno
OS X: 10.6.7
Kernel Architecture: x86_64
Ruby: 1.8.7-174
/usr/bin/ruby => /System/Library/Frameworks/Ruby.framework/Versions/1.8/usr/bin/ruby
Xcode: 
GCC-4.0: N/A 
GCC-4.2: N/A 
LLVM: build 2206 (2326 or newer recommended)
MacPorts or Fink? false
X11 installed? true
==> Build Flags
CC: /usr/bin/cc
CXX: /usr/bin/c++
LD: /usr/bin/cc
CFLAGS: -O3 -w -pipe
CXXFLAGS: -O3 -w -pipe
MAKEFLAGS: -j8

Error: Failed executing: rake install prefix=/usr/local/Cellar/hub/1.6.0
Please report this bug: https://github.com/mxcl/homebrew/wiki/new-issue
