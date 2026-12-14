# Chain CLI

`polyphonic/chain` is the Homebrew tap for the Chain command-line tools on macOS 15 or later.

Once the first native release lands, install it with:

```sh
brew install polyphonic/chain/tap
chain --version
```

The [Chain release workflow](https://github.com/polyphonic/chain/blob/main/.github/workflows/publish.yml) updates `Formula/tap.rb` after npm publishes the reviewed package on `next`. Homebrew installs the native CLI without Node.js. Choose one package manager for `chain` so the commands don't conflict.

```sh
brew upgrade polyphonic/chain/tap
brew uninstall polyphonic/chain/tap
```
