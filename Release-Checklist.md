1. Update version number in `protoc-gen-doc.pro`.
2. Update version number in `pkg/*`
3. Add change entries to `pkg/debian.changelog` and `pkg/protoc-gen-doc.spec`.
4. `git tag -a vX.Y`
5. `git push`
6. `git push --tags`
7. Upload new `_service` to [Open Build Service](https://build.opensuse.org/package/show/home:estan:protoc-gen-doc/protoc-gen-doc).
8. Wait for packages to finish building.
9. Build Windows `.zip` in VirtualBox.
10. Create [GitHub Release](https://github.com/estan/protoc-gen-doc/releases) for tag `vX.Y`.

...and if I feel up for it, run

    yum install -y epel-release
    yum install -y protobuf-devel
    yum install -y qt5-qtbase-devel
    yum install -y gcc-c++
    yum install -y make
    yum install -y rpm-build
    mkdir -p /root/rpmbuild/SOURCES
    curl -L -o /root/rpmbuild/SOURCES/vX.Y.tar.gz https://github.com/estan/protoc-gen-doc/archive/vX.Y.tar.gz
    tar xf /root/rpmbuild/SOURCES/vX.Y.tar.gz
    rpmbuild -bb protoc-gen-doc-X.Y/pkg/protoc-gen-doc.spec

in a `centos:7` Docker image, copy `/root/rpmbuild/RPMS/x86_64/protoc-gen-doc-X.Y-1.el7.centos.x86_64.rpm` out of it and attach it to the GitHub release.