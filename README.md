# OpenE2EE Homebrew tap

This tap holds the Homebrew formula for `oe`, the command-line tools for
OpenE2EE projects. The source of `oe` is in
[open-e2ee/oe](https://github.com/open-e2ee/oe).

## Install

```bash
brew install open-e2ee/tap/oe
oe version
```

## Upgrade

```bash
brew update
brew upgrade open-e2ee/tap/oe
```

## How the formula changes

The release workflow of `open-e2ee/oe` writes `Formula/oe.rb` for each stable
release. Do not edit the formula by hand. The formula installs the release
archives for macOS and Linux and pins their SHA-256 values. A prerelease does
not change the formula.

Report a problem in the
[open-e2ee/oe issues](https://github.com/open-e2ee/oe/issues).
