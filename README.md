# KilnLab Homebrew Tap

Official Homebrew tap for [KilnLab](https://github.com/kilnlab) developer tools.

## Install `ampul`

On Apple Silicon macOS (installs `slp/krun/libkrun` + `ampul` signed with the Hypervisor entitlement):

```sh
brew tap slp/krun
brew install kilnlab/tap/ampul
ampul doctor --smoke
```

On Linux (`x86_64` or `aarch64`):

```sh
brew install kilnlab/tap/ampul
```
