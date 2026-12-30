# Homebrew Tap (`josuejacobs/homebrew-tap`)

Official Homebrew tap for [`jj-harness`](https://github.com/josuejacobs/jjharness) and related CLI tools.

## Install `jj-harness`

### Stable (Prod)

```bash
brew install josuejacobs/tap/jj-harness
```

### Beta

```bash
brew install josuejacobs/tap/jj-harness-beta
```

The beta formula installs the executable as `jj-harness-beta` so you can run prod and beta side by side without conflicts.

## Upgrade

```bash
brew upgrade jj-harness
# or for the beta channel:
brew upgrade jj-harness-beta
```

## Release Automation

Formulae in `Formula/` are automatically updated by GitHub Actions in [`josuejacobs/jjharness`](https://github.com/josuejacobs/jjharness) whenever a SemVer release tag is pushed:

- `vX.Y.Z` → updates `Formula/jj-harness.rb`
- `vX.Y.Z-beta.N` → updates `Formula/jj-harness-beta.rb`
