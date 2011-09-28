h2. How do I update my local packages?

First update the formula and Homebrew itself:
<pre>brew update</pre>

You can now find out what is outdated with:
<pre>brew outdated</pre>

Upgrade everything with:
<pre>brew upgrade</pre>

Or upgrade a specific formula with:
<pre>brew upgrade foo</pre>

h2. How do I uninstall Homebrew?

Homebrew doesn't write files outside its prefix. So generally you can just `rm -rf` the folder you installed it in.

If you installed to @/usr/local@ then you may prefer the script in "this gist":https://gist.github.com/1173223 because it will only remove Homebrew and the stuff Homebrew installed leaving anything else in @/usr/local@ alone.

You will probably also want to wipe the cache: @rm -r ~/Library/Caches/Homebrew@

h2. Where does stuff get downloaded?

<pre>`brew --cache`</pre>

Which is usually: @~/Library/Caches/Homebrew@

h2. My GUI .apps don't find /usr/local/bin utilities!

GUI apps on OS X don't have @/usr/local/bin@ in their @PATH@ by default. You fix this by following these instructions: [[http://developer.apple.com/library/mac/#qa/qa1067/_index.html]].

*Note* that you should put @/usr/local/bin@ *after* @/usr/bin@ because some programs will expect to get the system version of eg. @ruby@, and break if they get the newer Homebrew version.

h2. How do I contribute to Homebrew?

See the [[Formula Cookbook]].

h2. bad interpreter: /usr/bin/ruby^M: no such file or directory

You cloned with git, and your git configuration is set to use Windows line endings. Don't do that.

h2. bad interpreter: /usr/bin/ruby

You don't have a @/usr/bin/ruby@ or it is not executable. It's not recommended to let this persist, you'd be surprised how many .apps, tools and scripts expect your OS X provided files and directories to be *unmodified* since OS X was installed.

h2. Why are you compiling everything?

Projects distribute source tarballs, generally, but if they provide a good binary, we’ll use it. Though we don’t always, because Homebrew is about *homebrewing*, it’s half the point that you can just @brew edit foo@ and change how the formula is compiled to your own specification.

Homebrew does provide pre-compiled versions for some formula that take a long time to compile (such as Qt which can take many hours to build). These pre-compiled versions are referred to as *bottles* and are available at:

<pre><code>https://sourceforge.net/projects/machomebrew/files</code></pre>

If available, bottled binaries will be used by default except under the following conditions:

  * Options were passed to the the install command. I.E. <code>brew install foo</code> will use a bottled version of foo, but <code>brew install foo --enable-bar</code> will trigger a source build.

  * The <code>--build-from-source</code> option is invoked.

  * The environment variable <code>HOMEBREW_BUILD_FROM_SOURCE</code> is set.

  * The machine is not running OS X 10.7.x as all bottled builds are generated on Lion.

In order to completely disable bottled builds, simply add a value for the environment variable <code>HOMEBREW_BUILD_FROM_SOURCE</code> to your profile.


h2. How do I get a formula from someone else's branch?

<pre>sudo gem install github
brew update
cd $(brew --repository)
github pull someone_else</pre>

@someone_else@ is the github username. It assumes a branch named master, if you want a different branch then do @github pull someone_else/branch_name@.

h2(#usrlocal). Why does Homebrew insist I install to @/usr/local@ with such vehemence?

# *It's easier*<br><code>/usr/local/bin</code> is already in your <code>PATH</code>.
# *It's easier*<br>Tons of build scripts break if their dependencies aren't in either <code>/usr</code> or <code>/usr/local</code>. We fix this for Homebrew formulae (although we don't always test for it), but you'll find that many RubyGems and Python setup scripts break which is something outside our control.
# *It's safe*<br>Apple has conformed to POSIX and left this directory for us. Which means there is no <code>/usr/local</code> directory by default, so there is no need to worry about messing up existing tools.

<center><big style='color:red'><b>If you plan to install gems that depend on brews then save yourself a bunch of hassle and install to <code>/usr/local</code>!</b></big></center>

It is not trivial to tell gem to look in non-standard directories for headers and dylibs. If you choose <code>/usr/local</code>, everything “just works!”

h2(#sudo). Why does Homebrew say sudo is bad?

*tl;dr* Sudo is dangerous, and you installed TextMate.app without sudo anyway.

Homebrew is designed to work without using sudo. You can decide to use it but we strongly recommend not to do so. If you have used sudo and run into a bug then it is likely to be the cause. Please don't file a bug report unless you can reproduce it after reinstalling Homebrew from scratch without using sudo.

You should only ever sudo a tool you trust. Of course, you can trust Homebrew ;) But do you trust the multi-megabyte Makefile that Homebrew runs? Developers often understand C++ far better than they understand make syntax. It's too high a risk to sudo such stuff. It could break your base system, or alter it subtly.

And indeed, we’ve seen some build scripts try to modify <code>/usr</code> even when the prefix was specified as something else entirely.

Did you <code>chown root /Applications/TextMate.app</code>? Probably not. So is it that important to <code>chown root wget</code>?

h2. Why isn't the ___ command documented?

If it's not in `man brew`, it's probably an external command. These are documented "here":https://github.com/mxcl/homebrew/wiki/External-Commands.

h2. Why haven't you pulled my pull request?

If it's been a while, bump it with a "bump" comment. Sometimes we miss requests and there are plenty of them. Maybe we were thinking on something. It will encourage consideration. In the meantime if you could rebase the pull request so that it can be cherry-picked more easily we will love you long time.