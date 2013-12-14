If a build has run and passed on `brew test-bot` then it can be used to quickly bottle formulae.

There are three types of Jenkins jobs:

## Homebrew
This job automatically builds anything committed to the master branch. On
failure it sends an email to `brew-test-bot@googlegroups.com`. It tests rather than builds bottles.

## Homebrew Pull Requests

This job automatically builds any pull requests submitted to Homebrew/homebrew. On
success or failure it updates the pull request status (see more details on the
[main Brew Test Bot wiki page](Brew-Test-Bot)). On a successful build it automatically uploads bottles.

## Homebrew Testing

This job is manually triggered to run
[`brew-test-bot.rb`](https://github.com/Homebrew/homebrew/blob/master/Library/Contributions/cmd/brew-test-bot.rb)
on with user-specified parameters. On a successful build it automatically uploads bottles.

You can manually start this job with parameters to run [`brew-test-bot`](https://github.com/Homebrew/homebrew/blob/master/Library/Contributions/cmd/brew-test-bot.rb) with the same parameters. It's often useful to pass a pull request URL, a commit URL, a commit SHA-1 and/or formula names to have `brew-test-bot` test them, report the results and produce bottles.

## Bottling
To bottle a job:

1. Find the job and build number (e.g. "Homebrew Testing" and build number #1735)
2. Ensure the job has already completed successfully
3. Go to the [main Jenkins dashboard on http://bot.brew.sh](http://bot.brew.sh)
4. Click the Bottling tab on the dashboard corresponding to the job (e.g. for "Homebrew Testing" click "Homebrew Testing Bottling"):<br/>![Bottling tabs](brew-test-bot-for-core-contributors-tabs.png)
5. Find the build pipeline corresponding to the build number
6. When the Bottles job finishes click the console button in the bottom right corner:<br>![Bottling console](brew-test-bot-for-core-contributors-console.png)
7. The bottles have been uploaded to SourceForge. The bottle block will be displayed on the console page:<br>![Bottling block](brew-test-bot-for-core-contributors-block.png)
8. Copy and paste the bottle block into the local formula.
9. Run `brew fetch --force-bottle $FORMULA` to check the SHA-1 in the formula matches the uploaded file.
10. Commit and push the formula.
