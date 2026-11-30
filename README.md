# asdf-swift

Install official stable [Swift](https://www.swift.org/) toolchains with [asdf](https://asdf-vm.com/).

## Requirements

- Install `curl` and `jq`.
- On macOS, install Xcode or the Xcode Command Line Tools for the macOS SDK.
- On Linux, install GnuPG and the system dependencies for your release listed in the [Swift Linux installation guide](https://www.swift.org/install/linux/).

Available versions depend on the operating system and CPU architecture.
On Linux, the distribution and version must have a matching binary in the [Swift release catalog](https://www.swift.org/api/v1/install/releases.json).
Older macOS toolchains may require an older Xcode and SDK.

## Usage

```sh
asdf plugin add swift https://github.com/ririnto/asdf-swift.git
asdf list all swift
asdf install swift latest
asdf set -u swift "$(asdf latest swift)"
swift --version
```

To pin a specific version in the current project, pass it to `asdf install swift` and `asdf set swift`.
