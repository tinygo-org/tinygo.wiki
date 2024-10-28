This is a checklist for how to perform a release of TinyGo.

- [ ] Update CHANGELOG.md
- [ ] Update version
- [ ] Merge `dev` branch to `release` branch
- [ ] Create draft release using Github UI with tag for `release` branch.
- [ ] Upload binaries for Linux - ARM 32bit
    - [tinygo0.31.0.linux-arm.tar.gz](https://github.com/tinygo-org/tinygo/releases/download/v0.31.0/tinygo0.31.0.linux-arm.tar.gz)
    - [tinygo_0.31.0_armhf.deb](https://github.com/tinygo-org/tinygo/releases/download/v0.31.0/tinygo_0.31.0_armhf.deb)
- [ ] Upload binaries for Linux - 64bit
    - [tinygo0.31.0.linux-amd64.tar.gz](https://github.com/tinygo-org/tinygo/releases/download/v0.31.0/tinygo0.31.0.linux-amd64.tar.gz)
    - [tinygo0.31.0.linux-arm64.tar.gz](https://github.com/tinygo-org/tinygo/releases/download/v0.31.0/tinygo0.31.0.linux-arm64.tar.gz)
    - [tinygo_0.31.0_amd64.deb](https://github.com/tinygo-org/tinygo/releases/download/v0.31.0/tinygo_0.31.0_amd64.deb)
    - [tinygo_0.31.0_arm64.deb](https://github.com/tinygo-org/tinygo/releases/download/v0.31.0/tinygo_0.31.0_arm64.deb)
- [ ] Upload binaries for Darwin
    - [tinygo0.31.0.darwin-amd64.tar.gz](https://github.com/tinygo-org/tinygo/releases/download/v0.31.0/tinygo0.31.0.darwin-amd64.tar.gz)
    - [tinygo0.31.0.darwin-arm64.tar.gz](https://github.com/tinygo-org/tinygo/releases/download/v0.31.0/tinygo0.31.0.darwin-arm64.tar.gz)
- [ ] Upload binaries for Windows
    - [tinygo0.31.0.windows-amd64.zip](https://github.com/tinygo-org/tinygo/releases/download/v0.31.0/tinygo0.31.0.windows-amd64.zip)
- [ ] Publish release using Github UI
- [ ] Update Homebrew recipe https://github.com/tinygo-org/homebrew-tools
- [ ] Update Docker container for release build https://github.com/tinygo-org/docker
- [ ] Update documentation to match the latest release following the changelog
- [ ] Update TinyGo Playground https://github.com/tinygo-org/playground
- [ ] Update Fedora package repo https://apps.fedoraproject.org/packages/tinygo update or message @QuLogic
- [ ] Update Nix package
- [ ] Update installation links in the documentation
- [ ] Update Arch package update or message @johanbrandhorst for https://aur.archlinux.org/packages/tinygo-bin/
- [ ] Close all open issues tagged with the label `next-release` and remove the label from each of them when closing.

- Update ecosystem packages
    - [ ] Update drivers
    - [ ] Update bluetooth
    - [ ] Update tinyfs
    - [ ] Update tinyterm
    - [ ] Update tinydraw
    - [ ] Update tinyfont

- After the release
    - [ ] Update goenv/version.go