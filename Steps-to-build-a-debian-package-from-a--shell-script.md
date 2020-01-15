## Requirements
`sudo apt-get install dh-make devscripts`

## Build
### Preparations
`dh_make` must be invoked within a directory containing the source code, which must be named `<packagename>-<version>`. The `<packagename>` must be all lowercase, digits and dashes. If  the  directory  name  does not conform to this scheme, you must rename it before using `dh_make`.

Recommended env vars:
```
DEBEMAIL="person@company.tld"
DEBFULLNAME="Firstname Lastname"
export DEBEMAIL DEBFULLNAME
```
### Build
Run `dh_make --indep --createorig`. Passing the `--indep` flag will tell `dh_make` that we intend to create a binary that can be shared across all cpu architectures. The `--createorig` flag will take the current directory and create an original source archive necessary for building the package. The source archive will be placed in the parent directory.

Create `debian/install` with installation instructions:
```
hydra.sh usr/bin
```

Build the project using `debuild -us -uc`. Using these flags tells `debuild` to proceed without GPG signing any `.changes` or `.dsc` files. However, signatures are required for a release into the APT repositories. See [this post](https://blog.packagecloud.io/eng/2014/10/28/howto-gpg-sign-verify-deb-packages-apt-repositories/) for more information.

