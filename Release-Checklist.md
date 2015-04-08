1. Update version number in `protoc-gen-doc.pro`.
2. Update version number in `README.md`.
3. Update version number in and add `%changelog` entry in `pkg/protoc-gen-doc.spec`.
4. Update version number in `pkg/_service`.
5. `git tag -a vX.Y`
6. `git push`
7. `git push --tags`
8. Update `_contents` on [Open Build Service](https://build.opensuse.org/package/show/home:estan:protoc-gen-doc/protoc-gen-doc).
9. Wait for packages to finish building.
10. Create a new [GitHub Release](https://github.com/estan/protoc-gen-doc/releases) for tag `vX.Y`.