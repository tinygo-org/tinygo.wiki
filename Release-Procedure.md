This is a checklist for how to perform a release of TinyGo.

- [ ] Update CHANGELOG.md
- [ ] Update version
- [ ] Create tagged release
- [ ] Merge to `release` branch
- [ ] Upload binaries for 64-bit Linux and Darwin
- [ ] Upload DEB file
- [ ] Update Homebrew recipe https://github.com/tinygo-org/homebrew-tools
- [ ] Update Docker container for release build https://github.com/tinygo-org/docker
- [ ] After merging ^, wait for build to finish on https://cloud.docker.com/u/tinygo/repository/docker/tinygo/tinygo, pull the new build, tag it with the latest release, and push back up
- [ ] Build ARM binary
- [ ] Upload ARM binary
- [ ] Upload ARM DEB file
- [ ] Upload Windows binary file
- [ ] Update TinyGo Playground https://github.com/tinygo-org/playground
- [ ] Update Fedora package repo https://apps.fedoraproject.org/packages/tinygo update or message @QuLogic
- [ ] Update installation links in the documentation
- [ ] Update documentation to match the latest release following the changelog
- [ ] Update Arch package update or message @johanbrandhorst for https://aur.archlinux.org/packages/tinygo-bin/