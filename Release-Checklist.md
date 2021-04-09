
One time changes as we make the 1st release:
- Update `autogen-version` to switch the Zeek naming scheme (`prerelease="dev-${commit}"`)
- add source `url` and `sha256` in [Spicy Homebrew formula](https://github.com/zeek/homebrew-zeek/blob/master/Formula/spicy.rb)
- setup [branch protection rules](https://github.com/zeek/spicy/settings/branches) for release branches


General process:
* Update `release` version in `doc/conf.py` (we could put this information somewhere else, too).
* bump version in [Spicy Homebrew formula](https://github.com/zeek/homebrew-zeek/blob/master/Formula/spicy.rb)
