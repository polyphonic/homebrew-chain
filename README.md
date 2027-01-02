# Chain CLI

For a new installation on Apple silicon with macOS 15 or later, use the [Polyphonic tap](https://github.com/polyphonic/homebrew-tap):

```sh
brew install polyphonic/tap/chain
chain --version
```

If you installed from this original tap, keep using `brew upgrade polyphonic/chain/tap`. Both formulas provide the same `chain` command. To switch taps, remove the old formula first:

```sh
brew uninstall polyphonic/chain/tap
brew install polyphonic/tap/chain
```
