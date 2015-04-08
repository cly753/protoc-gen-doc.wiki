1. Update version number in `protoc-gen-doc.pro`.
2. Update version number in `pkg/*`
3. Add `%changelog` entries to `pkg/debian.changelog` and `pkg/protoc-gen-doc.spec`.
4. `git tag -a vX.Y`
5. `git push`
6. `git push --tags`
7. Upload new `_service` to [Open Build Service](https://build.opensuse.org/package/show/home:estan:protoc-gen-doc/protoc-gen-doc).
8. Wait for packages to finish building.
9. Build Windows `.zip` in VirtualBox.
10. Create [GitHub Release](https://github.com/estan/protoc-gen-doc/releases) for tag `vX.Y`.