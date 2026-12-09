# Jura Labs Homebrew tap

Install [Jura Trace](https://juralabs.org/download) on a Mac with Apple silicon (macOS 13 or later):

```
brew trust --cask jura-labs/tap/jura-trace
brew install --cask jura-labs/tap/jura-trace
```

Homebrew 7 asks you to trust a cask from outside its own collection before it loads it. The first line trusts this one cask, not the whole tap.

The cask installs the signed, notarised DMG from the [Jura Trace releases](https://github.com/Jura-Labs/jura-trace/releases). The app updates itself after that.

`brew uninstall --zap jura-trace` removes caches and preferences but keeps `~/Library/Application Support/org.juralabs.trace`, which holds your signing keys, watermark register and check history. Delete that folder yourself only if you mean to lose them.

The cask is generated from the Jura Trace source repository (`packaging/homebrew/`) for each release.
