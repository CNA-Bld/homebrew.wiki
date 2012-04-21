If you got timeout error on downloading a formula, like the following:

```
`==> Downloading http://links.twibright.com/download/links-2.2.tar.gz
###                                                                        4,3%
curl: (18) transfer closed with 4006580 bytes remaining to read
Error: Download failed: http://links.twibright.com/download/links-2.2.tar.gz
/usr/local/Library/Homebrew/download_strategy.rb:61:in `fetch'
/usr/local/Library/Homebrew/formula.rb:459:in `fetch'
/usr/local/Library/Homebrew/formula.rb:512:in `stage'
/usr/local/Library/Homebrew/formula.rb:187:in `brew'
/usr/local/Library/Homebrew/build.rb:61:in `install'
/usr/local/Library/Homebrew/build.rb:30
/usr/local/Library/Formula/links.rb:8`
```
Or just already has the file, you can place it on `/Library/Caches/Homebrew` and run `brew install formula` again.