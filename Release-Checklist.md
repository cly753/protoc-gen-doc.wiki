1. Update version number in `protoc-gen-doc.pro`.
2. Update version number in `README.md`.
3. Update version number in `pkg/*`
4. Add `%changelog` entries to `pkg/debian.changelog` and `pkg/protoc-gen-doc.spec`.
5. `git tag -a vX.Y`
6. `git push`
7. `git push --tags`
8. Upload new `_service` to [Open Build Service](https://build.opensuse.org/package/show/home:estan:protoc-gen-doc/protoc-gen-doc).
9. Wait for packages to finish building.
10. Build Windows `.zip` in VirtualBox.
11. Create [GitHub Release](https://github.com/estan/protoc-gen-doc/releases) for tag `vX.Y`.