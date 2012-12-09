<big><big>
PLEASE,<br>
PLEASE,<br>
PLEASE `brew doctor` *BEFORE CREATING A TICKET*!</big></big>

<big><big>If you create a ticket please paste your `brew doctor` and `brew --config` output into a [Gist](https://gist.github.com) with your ticket.</big></big>

<big><big>Thank you!</big></big>

## 1) Check for Common Issues
* `brew update` — then try again.
* `brew doctor` — the doctor diagnoses common issues.
* Try using the old environment, e.g. `brew install --env=std graphviz`.
* If you’re installing something Java-related, maybe you need the [Java Developer Update][Apple Connect]?
* Check that *Xcode* and/or the “Command Line Tools for Xcode” (CLT) are up to date*
* If things fail with permissions errors you should check the permissions in `/usr/local`. If you’re unsure what to do, you can:
```sh
sudo chown -R $(whoami) /usr/local
```
But really you should know what you’re doing.
* Read through the [[Common Issues]] page


 \* <sub> `brew --config` will list these versions. If you have Xcode installed, check the App Store for upgrades and in Preferences for CLT upgrades. If you only have the CLT installed, then check [Apple Connect][].</sub>

### Listen to Dr. Brew

* __Update your Xcode and Command Line Tools for Xcode!__ Make sure that Xcode is up-to-date in the App Store. Check the CLT package is up-to-date (either via Xcode, Preferences or at [Apple Connect][]).
* If `brew doctor` warns about unbrewed dylibs, **these seriously cause build trouble**. Yes, we know it’s hard to know what to do with this warning. But it’s hard to advise!

## 2) File a Ticket for the Bug

We’ll fix the bug; if you ticket it. In the following instructions replace *foo* with the name of the formula that failed to build.

1. [Create a new ticket](https://github.com/mxcl/homebrew/issues/new);
2. Title it “Foo failed to build on 10.x”, where 10.x is your version of MacOS;
3. Paste the output from brew. *PLEASE* put the output in a triple-backtick-block, like so:
```
```
Build output goes here!
````
```
4. Create a new [gist](https://gist.github.com), and add (in the same gist!) the following:
  * The contents of the largest numbered log in `~/Library/Logs/Homebrew/foo`, for example: `03.make`;
  * The output from `brew doctor`;
5. Link to the gist in your ticket. Be sure to post the `http:` link from the browser bar and not the `git:` link.

Thank you!

[Apple Connect]:http://connect.apple.com