
Note that version is not 1.0 yet. We may break some stuff and some things may be less than perfect. However generally it works great, we're just setting your expectations a bit lower so you don't troll us. Thanks.

h2. Important Considerations

* Homebrew doesn't install gems, eggs, etc.  If you want them, read: [[Gems, Eggs and Perl Modules]]
* Homebrew doesn’t install most “dupes”, though we do package them separately in "adamv/homebrew-alt":https://github.com/adamv/homebrew-alt. Soon we’ll add tools to make it easier to get at formulae in other repositories.

h2. Reporting Bugs

Your issue may be known or have a common solution. [[Please check here before filing a report|Checklist-before-filing-a-new-issue]]. Otherwise, please report bugs to our "tracker":https://github.com/mxcl/homebrew/issues. Filing amazingly useful bug reports is a skill we should all have, so why not read Alan McRae’s: "“How To File A Bug Report”":http://allanmcrae.com/2011/05/how-to-file-a-bug-report/.

h2. Contributing/Revising Formula

Contributing to Homebrew is easy and encouraged! 

# fork Homebrew
# @brew create http://example.com/foo-0.1.tar.gz@
# @git commit Library/Formula/foo.rb@
# @git push@
# and then "open a pull request":https://github.com/mxcl/homebrew/pulls.

Having said this, please read the [[Formula Cookbook]] before you send the pull request…or kittens may die[1].

If Homebrew doesn’t have the version of the tool you need, @brew edit foo@ and fix it yourself!

fn1. This statement is an empty threat. Homebrew neither engages in nor condones the killing of kittens.

h2. Arenas for Discussion

"IRC":irc://irc.freenode.net/#machomebrew (irc://irc.freenode.net/#machomebrew)
"Mailing List":mailto:homebrew@librelist.com (homebrew@librelist.com)
"Twitter":http://twitter.com/machomebrew (http://twitter.com/machomebrew)

h1. News

* [[Homebrew 0.8]] has been released, including the "refactor" branch and some improved support for Fortran-based software.
