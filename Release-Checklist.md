1. Build Windows `.zip` from `master` branch in VirtualBox to make sure it'll work.
2. Update version number in `protoc-gen-doc.pro`.
3. Update version number in `pkg/*`
4. Add change entries to `pkg/debian.changelog` and `pkg/protoc-gen-doc.spec`.
5. `git tag -a vX.Y`
6. `git push`
7. `git push --tags`
8. Upload new `_service` to [Open Build Service](https://build.opensuse.org/package/show/home:estan:protoc-gen-doc/protoc-gen-doc).
9. Wait for packages to finish building.
10. Build Windows `.zip` from `vX.Y` tag in VirtualBox.
11. Build CentOS 7 x64 `.rpm` in Docker container (see below).
12. Create [GitHub Release](https://github.com/estan/protoc-gen-doc/releases) for tag `vX.Y`.
  1. Attach Windows `.zip`.
  2. Attach CentOS 7 x64 `.rpm`.

## CentOS 7 RPM

OBS doesn't have the EPEL repositories, so do

```
[root@10635c41c547 /]# cat > mkrpm.sh
yum install -y epel-release
yum install -y protobuf-devel
yum install -y qt5-qtbase-devel
yum install -y gcc-c++
yum install -y make
yum install -y rpm-build
mkdir -p /root/rpmbuild/SOURCES
curl -L -o /root/rpmbuild/SOURCES/v${1}.tar.gz https://github.com/estan/protoc-gen-doc/archive/v${1}.tar.gz
tar xf /root/rpmbuild/SOURCES/v${1}.tar.gz
rpmbuild -bb protoc-gen-doc-${1}/pkg/protoc-gen-doc.spec
```
followed by `bash mkrpm.sh X.Y` in a `centos:7` Docker image and then copy `/root/rpmbuild/RPMS/x86_64/protoc-gen-doc-X.Y-1.el7.centos.x86_64.rpm` out of it.