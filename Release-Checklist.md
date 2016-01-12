1. Build Windows `.zip` from `master` branch in VirtualBox to make sure it'll work.
2. Update version number in `protoc-gen-doc.pro` and `pkg/*`.
3. Add change entries to `pkg/debian.changelog` and `pkg/protoc-gen-doc.spec`.
4. `git commit`
5. `git push`
6. `git tag -a vX.Y`
7. `git push --tags`
8. Upload new `_service` to [Open Build Service](https://build.opensuse.org/package/show/home:estan:protoc-gen-doc/protoc-gen-doc).
9. Build Windows `.zip` from `vX.Y` tag in VirtualBox.
10. Build CentOS 7 x64 `.rpm` in Docker container and update repo:
  1. `git checkout gh-pages`
  2. `make VERSION=X.Y`
  3. `git add repo`
  4. `git commit`
  5. `git push origin gh-pages`
  6. `git checkout master`
11. Create [GitHub Release](https://github.com/estan/protoc-gen-doc/releases) for tag `vX.Y`, attach Windows `.zip`.

## Test the CentOS 7 x64 repo

In a `docker run -t -i centos:7 /bin/bash` shell:

    curl -o /etc/yum.repos.d/protoc-gen-doc.repo https://estan.github.io/protoc-gen-doc/protoc-gen-doc.repo
    yum install -y epel-release
    yum install -y protoc-gen-doc