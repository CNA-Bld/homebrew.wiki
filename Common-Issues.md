This is a list of commonly encountered problems, known issues, and their solutions.

## `brew update` complains about untracked working tree files
After running `brew update`, you receive a git error warning about untracked files or local changes that would be overwritten by a checkout or merge, followed by a list of files inside your Homebrew installation.

This is caused by an old bug in in the `update` code that has long since been fixed. However, the nature of the bug requires that you do the following:

```bash
cd $(brew --prefix)
git reset --hard FETCH_HEAD
```

## `launchctl` refuses to load launchd plist files
When trying to load a plist file into launchctl, you receive an error that resembles

```bash
Bug: launchctl.c:2325 (23930):13: (dbfd = open(g_job_overrides_db_path, [...]
launch_msg(): Socket is not connected
```

This is likely due to one of two issues.  Either:

1. You are using iTerm. The solution is to use Terminal.app when interacting with `launchctl`.
1. You are attempting to run `launchctl` while logged in remotely.  You should enable screen sharing on the remote machine and issue the command using Terminal.app running on that machine. 
