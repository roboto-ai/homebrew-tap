# homebrew-tap
A collection of @Homebrew formula for @roboto-ai

## How the casks are updated
The release workflow of [roboto-python-sdk](https://github.com/roboto-ai/roboto-python-sdk) updates both casks after it
publishes a release: it runs `bump_version.sh` for the new version and pushes the result here.

To repeat that for one version, run the "Update Homebrew casks" workflow in `roboto-python-sdk` with the version.

## Running the version bump script by hand
```bash
./bump_version.sh 0.0.1
```
The version may be given with or without the `v` prefix. The script stops without changing a cask when it cannot
download a release binary.

This script depends on `sha256sum` being available. On macOS, you can install it using `brew install coreutils`.
