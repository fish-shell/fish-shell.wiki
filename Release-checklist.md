# Before the release
 * Write the release notes.

# Run the release script:
 * `set -g VERSION A.B.C`
 * `build_tools/release.sh $VERSION` - this script bumps the version, creates a Git tag, pushes the tag, kicks off the release GitHub workflow (which builds a source tarball, signs it, builds the Linux and macOS binary packages, and creates a draft release on GitHub), GPG-signs the source tarball from the workflow, builds the documentation, updates the website, and sets up a new release the release notes.
 * While `release.sh` is running, publish the draft release with `gh release edit --draft=false (git describe)` and wait for `release.sh` to finish.

# Build the Linux source packages.
```shell
build_tools/make_linux_packages.sh $VERSION
```

# Upload the Ubuntu packages
 * `cd ~/fish_built/release/dpkgs`
 * `for i in fish_$VERSION-1\~*.changes; dput fish-release-4 $i; end` (or other appropriate PPA defined in `~/.dput.cf`)

# Prep the OBS repository

OBS builds do not use dput for the Debian builds.

```fish
mkdir ~/fish_built/obs/; cd ~/fish_built/obs;
osc checkout shells:fish:release:4/fish; cd shells:fish:release:4/fish
rm *.tar.* *.dsc
ln -s ~/fish_built/release/dpkgs/fish_$VERSION.orig.tar.xz .
ln -s ~/fish_built/release/dpkgs/fish_$VERSION.orig-cargo-vendor.tar.xz .
ln -s ~/fish_built/release/dpkgs/fish_$VERSION-1.debian.tar.xz .
ln -s ~/fish_built/release/dpkgs/fish_$VERSION-1.dsc .
set RPMVERSION (echo $VERSION |sed -e 's/-/+/' -e 's/-/./g')
sed -e "s/@VERSION@/$VERSION/g" -e "s/@RPMVERSION@/$RPMVERSION/g" < ~/fish_built/release/fish-$VERSION/fish.spec.in > fish.spec
osc addremove
osc commit -m "New release: $VERSION"
```

# Send a release announcement
 * Email the fish-users mailing list. The `build_tools/list_committers_since.fish` script can be used to generate a list of new and returning committers, which helps to recognise the contribution they have made (an idea pinched from the Git release announcements).
 * Consider cc:ing the various distribution maintainers if you have their address to hand

# After the release
There are a handful of maintenance things that can be done at almost any time, but right before the release is definitely the wrong time. Any manual linting/formatting/refactoring and updating dependencies could be done now.