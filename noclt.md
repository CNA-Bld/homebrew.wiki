Using Mac OS without the CLT
============================

brew can be used with just Xcode and without the CLT provided it is installed to /usr/local. This is experimental but it works pretty good.

Follows are tips for making life easier:

Put this in your `~/.bash_profile`:

```sh
which -s git
if [ $? -ne 0 ]; then
	alias git='xcrun git'
	export GIT=`xcrun -find git`
fi
```