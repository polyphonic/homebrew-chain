# Chain CLI

`polyphonic/chain` is the Homebrew tap for the Chain command-line tools on Apple silicon with macOS 15 or later.

Once the first native release lands, install it with:

```sh
brew install polyphonic/chain/tap
chain --version
```

The first release is a beta. The [Chain release workflow](https://github.com/polyphonic/chain/blob/production/.github/workflows/publish.yml) updates `Formula/tap.rb` after the reviewed package appears on npm's `latest` tag and its SHA-256 matches. Homebrew installs the native CLI without Node.js. Choose one package manager for `chain` so the commands don't conflict.

```sh
brew upgrade polyphonic/chain/tap
brew uninstall polyphonic/chain/tap
```
