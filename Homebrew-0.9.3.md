## Superenv

Superenv is an attempt to improve build-reliability and end-build-quality. It is:

* The user's PATH is ignored. Thus only tools we authorize can be used during builds[^1]. 
* PATH is reconstructed to be (for example): `/usr/local/Library/ENV/4.3:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin`.
* `/usr/local/Library/ENV/4.3` (*superbin*[^2]) contains wrapper-scripts for cc, etc.
* We unset all build-related ENV variables.
* Build systems now pick whichever compilers they like from *superbin*.
* Superbin scripts are smart, they forcibly insert all the include paths and library paths that Homebrew formula need to compile, and remove flags that break builds.

Essentially because we are working with a practically virgin environment, we are giving build-systems the kind of environments that the developers who work them are used to. This makes them more reliable. By inserting ourselves into the toolchain in-between the build-system and the compiler we give ourselves complete control over the toolchain. We can prevent a good deal of breakage, and ensure that Homebrew formula are the ones that the compiler sees and uses over system ones. So:

* We no longer worry about MacPorts/Fink being installed†
* We no longer worry about system duplicates†
* We override common tools and fix them, we no longer have to wait for Apple to do so with workarounds in effected formula until then.
* Builds are forcibly optimized how we want them and debug information forcibly removed.

† (nearly as much anyway)

[^1]: Formula can ask to have the user PATH added again, some formula need this.

[^2]: Indeed, this is selected based on Xcode version.